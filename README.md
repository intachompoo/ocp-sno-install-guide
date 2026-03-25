# OpenShift Single-Node (SNO) Installation Guide on vSphere

**Rocky Linux 9 + BIND/named + Assisted Installer**

---

## Lab Architecture Overview

```
┌──────────────────────────┐       ┌──────────────────────────────┐
│     Helper Machine        │       │        SNO Node (VM)          │
│     192.168.0.10          │       │        192.168.0.111          │
│                           │       │                               │
│  - Rocky Linux 9          │       │  - RHCOS (Red Hat CoreOS)     │
│  - DNS Server (named)     │       │  - Control Plane (master)     │
│  - oc / kubectl CLI       │       │  - Worker                     │
│  - SSH key                │       │  - etcd                       │
│  - Pull Secret            │       │  - Ingress Router             │
│                           │       │  - OVNKubernetes              │
└──────────────────────────┘       └──────────────────────────────┘
```

**รวม VM ทั้งหมด: 2 เครื่อง**

---

## 1. สเปกเครื่อง

### Helper Machine

| Resource | Spec            |
|----------|-----------------|
| vCPU     | 2               |
| RAM      | 4 GB            |
| Disk     | 50 GB           |
| NIC      | 1 (Static IP)   |
| OS       | Rocky Linux 9   |
| IP       | 192.168.0.10    |

### SNO Node

| Resource      | Spec                                 |
|---------------|--------------------------------------|
| vCPU          | 8                                    |
| RAM           | 32 GB (แนะนำ 64 GB)                 |
| Disk          | 120 GB                               |
| NIC           | 1 (Static IP)                        |
| OS            | RHCOS (ติดตั้งผ่าน ISO อัตโนมัติ)   |
| IP            | 192.168.0.111                        |
| Guest OS type | Red Hat Enterprise Linux 9 (64-bit)  |
| HW version    | 15+ (compatible vSphere 7+)         |

---

## 2. วางแผน Network & Domain

| Parameter      | Value              |
|----------------|--------------------|
| Base Domain    | pts.lab            |
| Cluster Name   | sno                |
| SNO Node IP    | 192.168.0.111      |
| Helper IP      | 192.168.0.10       |
| Gateway        | 192.168.0.1        |
| Subnet Mask    | 255.255.255.0 (/24)|
| DNS Server     | 192.168.0.10       |
| Upstream DNS   | 8.8.8.8            |

---

## 3. Firewall — Disable สำหรับ Lab

### Helper Machine (Rocky Linux 9)

```bash
sudo systemctl disable --now firewalld
sudo systemctl status firewalld
# inactive (dead)
```

### SNO Node (RHCOS)

ไม่ต้องทำอะไร — OpenShift จัดการ iptables/nftables เองผ่าน OVNKubernetes

### Port Reference (สำหรับ Production)

**Helper → SNO Node:**

| Port       | Protocol | ใช้ทำอะไร                 |
|------------|----------|---------------------------|
| 6443       | TCP      | Kubernetes API            |
| 22623      | TCP      | Machine Config Server     |
| 443        | TCP      | HTTPS (Web Console/Routes)|
| 80         | TCP      | HTTP (Routes)             |
| 22         | TCP      | SSH to CoreOS             |

**SNO Node → Helper:**

| Port | Protocol | ใช้ทำอะไร    |
|------|----------|--------------|
| 53   | TCP/UDP  | DNS (named)  |

**SNO Node → Internet:**

| Port | Protocol | ใช้ทำอะไร                                          |
|------|----------|----------------------------------------------------|
| 443  | TCP      | Pull container images (quay.io, registry.redhat.io) |

---

## 4. ติดตั้งและคอนฟิก Helper Machine (Rocky Linux 9)

### 4.1 ติดตั้ง OS & ตั้ง Static IP

```bash
nmcli device status

sudo nmcli con mod ens192 ipv4.addresses 192.168.0.10/24
sudo nmcli con mod ens192 ipv4.gateway 192.168.0.1
sudo nmcli con mod ens192 ipv4.dns "8.8.8.8"
sudo nmcli con mod ens192 ipv4.method manual
sudo nmcli con mod ens192 connection.autoconnect yes
sudo nmcli con up ens192

sudo dnf update -y
```

### 4.2 ปิด SELinux (Optional สำหรับ Lab)

```bash
sudo setenforce 0
sudo sed -i 's/^SELINUX=enforcing/SELINUX=permissive/' /etc/selinux/config
```

### 4.3 ติดตั้ง BIND (named)

```bash
sudo dnf install bind bind-utils -y
```

**แก้ไฟล์ `/etc/named.conf`:**

```bash
sudo cp /etc/named.conf /etc/named.conf.bak
```

```conf
options {
    listen-on port 53 { any; };
    listen-on-v6 port 53 { none; };
    directory       "/var/named";
    dump-file       "/var/named/data/cache_dump.db";
    statistics-file "/var/named/data/named_stats.txt";
    allow-query     { any; };
    recursion yes;

    forwarders {
        8.8.8.8;
        8.8.4.4;
    };

    dnssec-validation no;
};

zone "pts.lab" IN {
    type master;
    file "pts.lab.zone";
    allow-update { none; };
};

zone "sno.pts.lab" IN {
    type master;
    file "sno.pts.lab.zone";
    allow-update { none; };
};

zone "0.168.192.in-addr.arpa" IN {
    type master;
    file "192.168.0.rev";
    allow-update { none; };
};
```

**สร้าง `/var/named/pts.lab.zone`:**

```dns
$TTL 86400
@   IN  SOA  helper.pts.lab. admin.pts.lab. (
            2024010101  ; Serial
            3600        ; Refresh
            1800        ; Retry
            604800      ; Expire
            86400       ; Minimum TTL
)
@           IN  NS      helper.pts.lab.
helper      IN  A       192.168.0.10
```

**สร้าง `/var/named/sno.pts.lab.zone`:**

```dns
$TTL 86400
@   IN  SOA  helper.pts.lab. admin.pts.lab. (
            2024010101  ; Serial
            3600        ; Refresh
            1800        ; Retry
            604800      ; Expire
            86400       ; Minimum TTL
)
@           IN  NS      helper.pts.lab.
api         IN  A       192.168.0.111
api-int     IN  A       192.168.0.111
*.apps      IN  A       192.168.0.111
sno-node    IN  A       192.168.0.111
```

**สร้าง `/var/named/192.168.0.rev`:**

```dns
$TTL 86400
@   IN  SOA  helper.pts.lab. admin.pts.lab. (
            2024010101  ; Serial
            3600        ; Refresh
            1800        ; Retry
            604800      ; Expire
            86400       ; Minimum TTL
)
@           IN  NS      helper.pts.lab.
10          IN  PTR     helper.pts.lab.
111         IN  PTR     sno-node.sno.pts.lab.
```

**Validate & Start:**

```bash
sudo chown root:named /var/named/pts.lab.zone
sudo chown root:named /var/named/sno.pts.lab.zone
sudo chown root:named /var/named/192.168.0.rev

sudo named-checkconf /etc/named.conf
sudo named-checkzone pts.lab /var/named/pts.lab.zone
sudo named-checkzone sno.pts.lab /var/named/sno.pts.lab.zone
sudo named-checkzone 0.168.192.in-addr.arpa /var/named/192.168.0.rev

sudo systemctl enable --now named

sudo nmcli con mod ens192 ipv4.dns "127.0.0.1"
sudo nmcli con up ens192
```

**ทดสอบ DNS:**

```bash
dig api.sno.pts.lab @192.168.0.10       # ต้องได้ 192.168.0.111
dig api-int.sno.pts.lab @192.168.0.10   # ต้องได้ 192.168.0.111
dig test.apps.sno.pts.lab @192.168.0.10 # ต้องได้ 192.168.0.111 (wildcard)
dig -x 192.168.0.111 @192.168.0.10      # ต้องได้ sno-node.sno.pts.lab
dig google.com @192.168.0.10             # ต้อง resolve ได้
```

### 4.4 สร้าง SSH Key

```bash
ssh-keygen -t ed25519 -N '' -f ~/.ssh/id_ed25519
cat ~/.ssh/id_ed25519.pub
```

### 4.5 ดึง Pull Secret

1. ไปที่ https://console.redhat.com/openshift/install/pull-secret
2. Login ด้วย Red Hat account (สมัครฟรีได้)
3. Copy pull secret เก็บไว้

---

## 5. สร้าง SNO VM บน vSphere (ยังไม่ต้อง Power On)

| Setting          | Value                              |
|------------------|------------------------------------|
| Name             | sno-node                           |
| Guest OS Family  | Linux                              |
| Guest OS Version | Red Hat Enterprise Linux 9 (64-bit)|
| CPU              | 8 vCPU                             |
| Memory           | 32 GB (หรือ 64 GB)                 |
| Disk             | 120 GB, Thin Provision             |
| Network          | Port Group ใน subnet 192.168.0.0/24|
| CD/DVD           | ยังไม่ต้อง mount                   |

> **จด MAC Address ของ NIC ไว้** — ดูจาก VM Settings → Network Adapter

---

## 6. ติดตั้ง SNO ผ่าน Assisted Installer

### 6.1 Create Cluster

เปิด browser ไปที่ https://console.redhat.com/openshift → Click **Create cluster**

<img src="images/01-openshift-overview-create-cluster.png" width="700">

เลือก **Datacenter** tab → Click **Create cluster** (Assisted Installer)

<img src="images/02-select-datacenter-assisted-installer.png" width="700">

### 6.2 Cluster Details

กรอก Cluster name: `sno`, Base domain: `pts.lab`, เลือก OpenShift version

<img src="images/03-cluster-details-name-domain.png" width="700">

เลือก **1 (Single Node OpenShift)**, Hosts' network: **Static IP, bridges, and bonds** → Click **Next**

<img src="images/04-cluster-details-sno-static-ip.png" width="700">

### 6.3 Static Network Configurations

กรอก Network-wide configurations — DNS: `192.168.0.10`, Subnet: `192.168.0.0/23`, Gateway: `192.168.0.1`

<img src="images/05-network-wide-dns-subnet-gateway.png" width="700">

กรอก Host specific configurations — MAC Address, IP: `192.168.0.111` → Click **Next**

<img src="images/06-host-specific-mac-ip.png" width="700">

### 6.4 Operators

เลือก Operator ที่ต้องการ (optional) → Click **Next**

<img src="images/07-operators.png" width="700">

### 6.5 Host Discovery

Click **Add host** เพื่อสร้าง Discovery ISO

<img src="images/08-host-discovery-add-host.png" width="700">

วาง SSH public key → Click **Generate Discovery ISO**

<img src="images/09-add-host-ssh-key-generate-iso.png" width="500">

Click **Download Discovery ISO**

<img src="images/10-download-discovery-iso.png" width="500">

### 6.6 Boot VM จาก Discovery ISO

Upload ISO ไป vSphere Datastore → Mount ให้ VM → Power On

VM จะ boot จาก ISO และตั้งค่า static network อัตโนมัติ

<img src="images/11-vm-console-boot-iso.png" width="700">

กลับมาที่ Assisted Installer — Host แสดงสถานะ **Ready** → Click **Next**

<img src="images/12-host-discovered-ready.png" width="700">

### 6.7 Storage

ตรวจสอบ disk สำหรับติดตั้ง → Click **Next**

<img src="images/13-storage.png" width="700">

### 6.8 Networking

ตรวจสอบ Networking settings

<img src="images/14-networking.png" width="700">

ตรวจสอบ Networking (ต่อ) → Click **Next**

<img src="images/15-networking-continued.png" width="700">

### 6.9 Review & Install

ตรวจสอบข้อมูลทั้งหมด → Click **Install cluster**

<img src="images/16-review-install-cluster.png" width="700">

### 6.10 Installation Progress

Eject ISO Image and Reboot the VM.

<img src="images/17-installation-progress.png" width="700">

Installation finalizing...

<img src="images/18-installation-finalizing.png" width="700">

Installation complete — Login with kubeadmin user.

<img src="images/19-installation-complete.png" width="700">

Login with OC CLI: `oc login https://api.sno.pts.lab:6443 -u kubeadmin`

<img src="images/20-oc-login-cli.png" width="700">

---

## 7. ตรวจสอบและเข้าใช้งาน Cluster

### 7.1 ติดตั้ง oc CLI บน Helper

```bash
mkdir -p ~/ocp-tools && cd ~/ocp-tools

wget https://mirror.openshift.com/pub/openshift-v4/clients/ocp/stable/openshift-client-linux.tar.gz
tar xvf openshift-client-linux.tar.gz

sudo mv oc kubectl /usr/local/bin/
oc version --client
```

### 7.2 ใช้ CLI

```bash
export KUBECONFIG=~/sno-install/auth/kubeconfig

oc get nodes
oc get co
oc get clusterversion
```

### 7.3 เข้า Web Console

1. ตั้ง DNS ของเครื่องที่จะเปิด browser ให้ชี้ไป `192.168.0.10`
2. เปิด browser: `https://console-openshift-console.apps.sno.pts.lab`
3. Login: `kubeadmin` / password จาก Assisted Installer UI

---

## 8. Post-Install (Optional)

### 8.1 ถอด ISO ออก

vSphere Client → VM Settings → CD/DVD → Disconnect

### 8.2 ตั้ง NTP

```bash
cat << 'EOF' | oc apply -f -
apiVersion: machineconfiguration.openshift.io/v1
kind: MachineConfig
metadata:
  labels:
    machineconfiguration.openshift.io/role: master
  name: 99-master-chrony
spec:
  config:
    ignition:
      version: 3.2.0
    storage:
      files:
      - contents:
          source: data:text/plain;charset=utf-8;base64,c2VydmVyIHBvb2wubnRwLm9yZyBpYnVyc3QKZHJpZnRmaWxlIC92YXIvbGliL2Nocm9ueS9kcmlmdApydGNzeW5jCm1ha2VzdGVwIDEuMCAzCmxvZ2RpciAvdmFyL2xvZy9jaHJvbnk=
        mode: 0644
        overwrite: true
        path: /etc/chrony.conf
EOF
```

### 8.3 สร้าง htpasswd user (แทน kubeadmin)

```bash
sudo dnf install httpd-tools -y
htpasswd -c -B -b users.htpasswd admin P@ssw0rd123

oc create secret generic htpass-secret \
  --from-file=htpasswd=users.htpasswd \
  -n openshift-config

cat << 'EOF' | oc apply -f -
apiVersion: config.openshift.io/v1
kind: OAuth
metadata:
  name: cluster
spec:
  identityProviders:
  - name: htpasswd
    mappingMethod: claim
    type: HTPasswd
    htpasswd:
      fileData:
        name: htpass-secret
EOF

oc adm policy add-cluster-role-to-user cluster-admin admin
```

---

## Troubleshooting

### DNS ไม่ resolve

```bash
sudo systemctl status named
sudo named-checkconf /etc/named.conf
sudo named-checkzone sno.pts.lab /var/named/sno.pts.lab.zone
sudo journalctl -u named -f
```

### Host ไม่ปรากฏใน Assisted Installer

- ตรวจว่า VM boot จาก ISO สำเร็จ
- ตรวจว่า VM มี internet access
- ตรวจ DNS resolve ถูกต้อง

### Cluster Operator ไม่ Available

```bash
oc describe co <operator-name>
oc get pods -A | grep -v Running | grep -v Completed
ssh core@192.168.0.111
sudo journalctl -u kubelet -f
```

---

## Quick Reference

| Item               | Value                                                    |
|--------------------|----------------------------------------------------------|
| Web Console URL    | https://console-openshift-console.apps.sno.pts.lab       |
| API URL            | https://api.sno.pts.lab:6443                             |
| SSH to node        | ssh core@192.168.0.111                                   |
| DNS Server         | 192.168.0.10 (helper/named)                              |
| Helper OS          | Rocky Linux 9                                            |
| DNS Software       | BIND (named)                                             |
| Install Method     | Assisted Installer (console.redhat.com)                  |
