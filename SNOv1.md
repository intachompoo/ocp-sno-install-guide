# OpenShift Single Node (SNO) Installation Guide on vSphere

## Lab Architecture Overview

```
┌──────────────────────────┐       ┌──────────────────────────────┐
│     Helper Machine        │       │        SNO Node (VM)          │
│     192.168.1.10          │       │        192.168.1.100          │
│                           │       │                               │
│  - DNS Server (dnsmasq)   │       │  - RHCOS (Red Hat CoreOS)     │
│  - openshift-install CLI  │       │  - Control Plane (master)     │
│  - oc / kubectl CLI       │       │  - Worker                     │
│  - SSH key                │       │  - etcd                       │
│  - Pull Secret            │       │  - Ingress Router             │
│  - Agent ISO              │       │  - OVNKubernetes              │
└──────────────────────────┘       └──────────────────────────────┘
```

**รวม VM ทั้งหมด: 2 เครื่อง**

---

## 1. สเปกเครื่อง

### Helper Machine

|Resource|Spec|
|---|---|
|vCPU|2|
|RAM|4 GB|
|Disk|50 GB|
|NIC|1 (Static IP)|
|OS|Ubuntu 22.04/24.04 หรือ RHEL 9|
|IP|192.168.1.10|

### SNO Node

|Resource|Spec|
|---|---|
|vCPU|8|
|RAM|32 GB (แนะนำ 64 GB)|
|Disk|120 GB|
|NIC|1 (Static IP)|
|OS|RHCOS (ติดตั้งผ่าน ISO อัตโนมัติ)|
|IP|192.168.1.100|
|Guest OS type|Red Hat Enterprise Linux 9 (64-bit)|
|HW version|15+ (compatible vSphere 7+)|

---

## 2. วางแผน Network & Domain

กำหนดค่าต่อไปนี้ก่อนเริ่มติดตั้ง:

|Parameter|Value|
|---|---|
|Base Domain|lab.local|
|Cluster Name|sno|
|SNO Node IP|192.168.1.100|
|Helper IP|192.168.1.10|
|Gateway|192.168.1.1|
|Subnet Mask|255.255.255.0 (/24)|
|DNS Server|192.168.1.10|
|Upstream DNS|8.8.8.8|

---

## 3. Firewall — Disable สำหรับ Lab

เนื่องจากเป็น lab ส่วนตัว ปิด firewall ทิ้งทั้ง 2 เครื่องให้หมดปัญหา:

### Helper Machine

**Ubuntu (ufw):**

```bash
sudo ufw disable
sudo ufw status
# Status: inactive
```

**RHEL/Fedora (firewalld):**

```bash
sudo systemctl disable --now firewalld
sudo systemctl status firewalld
# inactive (dead)
```

### SNO Node (RHCOS)

SNO ใช้ RHCOS ซึ่งไม่ได้เปิด firewalld by default — ตัว OpenShift จัดการ iptables/nftables เองผ่าน OVNKubernetes ไม่ต้องไปยุ่ง

### Port Reference (สำหรับ Production ที่ต้องเปิด FW)

ถ้าเป็น production ที่ปิด firewall ไม่ได้ ต้องเปิด port เหล่านี้:

**Helper → SNO Node:**

|Port|Protocol|ใช้ทำอะไร|
|---|---|---|
|6443|TCP|Kubernetes API|
|22623|TCP|Machine Config Server|
|443|TCP|HTTPS (Web Console/Routes)|
|80|TCP|HTTP (Routes)|
|22|TCP|SSH to CoreOS|

**SNO Node → Helper:**

|Port|Protocol|ใช้ทำอะไร|
|---|---|---|
|53|TCP/UDP|DNS (dnsmasq)|

**SNO Node → Internet:**

|Port|Protocol|ใช้ทำอะไร|
|---|---|---|
|443|TCP|Pull container images (quay.io, registry.redhat.io)|

---

## 4. ติดตั้งและคอนฟิก Helper Machine

### 4.1 ติดตั้ง OS

ติดตั้ง Ubuntu 22.04/24.04 หรือ RHEL 9 บน VM แล้วตั้ง Static IP:

**Ubuntu — แก้ไฟล์ `/etc/netplan/00-installer-config.yaml`:**

```yaml
network:
  version: 2
  ethernets:
    ens192:
      addresses:
        - 192.168.1.10/24
      routes:
        - to: default
          via: 192.168.1.1
      nameservers:
        addresses:
          - 8.8.8.8
```

```bash
sudo netplan apply
```

### 4.2 ติดตั้ง dnsmasq (DNS Server)

```bash
# Ubuntu
sudo apt update && sudo apt install dnsmasq -y

# RHEL/Fedora
# sudo dnf install dnsmasq -y
```

**ปิด systemd-resolved (Ubuntu เท่านั้น) เพื่อไม่ให้ชน port 53:**

```bash
sudo systemctl disable --now systemd-resolved
sudo rm /etc/resolv.conf
echo "nameserver 127.0.0.1" | sudo tee /etc/resolv.conf
```

**แก้ไฟล์ `/etc/dnsmasq.conf`:**

```ini
# Upstream DNS
server=8.8.8.8

# Local domain
domain=lab.local
local=/lab.local/

# OpenShift SNO DNS Records
# api & api-int ชี้ไป SNO Node
address=/api.sno.lab.local/192.168.1.100
address=/api-int.sno.lab.local/192.168.1.100

# Wildcard *.apps ชี้ไป SNO Node
# จุดนำหน้า .apps หมายถึง wildcard ทุก subdomain
address=/.apps.sno.lab.local/192.168.1.100

# PTR Record (Reverse DNS)
ptr-record=100.1.168.192.in-addr.arpa,sno-node.sno.lab.local

# Listen on all interfaces
listen-address=0.0.0.0

# Log queries (optional, debug)
# log-queries
```

**เปิด service:**

```bash
sudo systemctl enable --now dnsmasq
```

**ทดสอบ DNS:**

```bash
dig api.sno.lab.local @192.168.1.10
# ต้องได้ 192.168.1.100

dig api-int.sno.lab.local @192.168.1.10
# ต้องได้ 192.168.1.100

dig random-app.apps.sno.lab.local @192.168.1.10
# ต้องได้ 192.168.1.100 (wildcard)

dig -x 192.168.1.100 @192.168.1.10
# ต้องได้ sno-node.sno.lab.local (PTR)
```

### 4.3 ติดตั้ง OpenShift CLI Tools

```bash
# สร้างโฟลเดอร์ทำงาน
mkdir -p ~/ocp-tools && cd ~/ocp-tools

# Download openshift-install
wget https://mirror.openshift.com/pub/openshift-v4/clients/ocp/stable/openshift-install-linux.tar.gz
tar xvf openshift-install-linux.tar.gz

# Download oc & kubectl
wget https://mirror.openshift.com/pub/openshift-v4/clients/ocp/stable/openshift-client-linux.tar.gz
tar xvf openshift-client-linux.tar.gz

# ย้ายไปที่ PATH
sudo mv openshift-install oc kubectl /usr/local/bin/

# ตรวจสอบ
openshift-install version
oc version --client
```

### 4.4 สร้าง SSH Key

```bash
ssh-keygen -t ed25519 -N '' -f ~/.ssh/id_ed25519

# เก็บ public key ไว้ใช้ใน install-config.yaml
cat ~/.ssh/id_ed25519.pub
```

### 4.5 ดึง Pull Secret

1. ไปที่ https://console.redhat.com/openshift/install/pull-secret
2. Login ด้วย Red Hat account (สมัครฟรีได้)
3. Copy pull secret มาเก็บไว้:

```bash
cat > ~/pull-secret.json << 'EOF'
{"auths":{...วางข้อมูลที่ copy มา...}}
EOF
```

---

## 5. สร้าง SNO VM บน vSphere (ยังไม่ต้อง Power On)

เข้า vSphere Client สร้าง VM ใหม่:

|Setting|Value|
|---|---|
|Name|sno-node|
|Guest OS Family|Linux|
|Guest OS Version|Red Hat Enterprise Linux 9 (64-bit)|
|CPU|8 vCPU|
|Memory|32 GB (หรือ 64 GB)|
|Disk|120 GB, Thin Provision|
|Network|Port Group ที่อยู่ใน subnet 192.168.1.0/24|
|CD/DVD|ยังไม่ต้อง mount (จะ mount ISO ทีหลัง)|

**สำคัญ — จด MAC Address ของ NIC ไว้:**

> ดูได้จาก VM Settings → Network Adapter → MAC Address เช่น `00:50:56:ab:cd:ef`

---

## 6. สร้าง Agent ISO บน Helper Machine

### 6.1 สร้าง install-config.yaml

```bash
mkdir -p ~/sno-install && cd ~/sno-install
```

สร้างไฟล์ `install-config.yaml`:

```yaml
apiVersion: v1
baseDomain: lab.local
metadata:
  name: sno
networking:
  networkType: OVNKubernetes
  machineNetwork:
  - cidr: 192.168.1.0/24
compute:
- name: worker
  replicas: 0
controlPlane:
  name: master
  replicas: 1
platform:
  none: {}
pullSecret: '<วาง pull secret ทั้งก้อนจาก ~/pull-secret.json>'
sshKey: '<วาง public key จาก ~/.ssh/id_ed25519.pub>'
```

> **หมายเหตุ:**
> 
> - `replicas: 0` สำหรับ worker เพราะ SNO ไม่มี worker แยก
> - `replicas: 1` สำหรับ control plane เพราะ SNO มี master เครื่องเดียว
> - `platform: none: {}` ใช้สำหรับ lab ง่ายๆ ไม่ต้อง integrate vSphere API

### 6.2 สร้าง agent-config.yaml

สร้างไฟล์ `agent-config.yaml` ใน directory เดียวกัน:

```yaml
apiVersion: v1beta1
kind: AgentConfig
rendezvousIP: 192.168.1.100
hosts:
  - hostname: sno-node
    role: master
    interfaces:
      - name: ens192
        macAddress: "00:50:56:ab:cd:ef"   # ← ใส่ MAC จริงของ VM จาก Step 4
    networkConfig:
      interfaces:
        - name: ens192
          type: ethernet
          state: up
          ipv4:
            enabled: true
            address:
              - ip: 192.168.1.100
                prefix-length: 24
            dhcp: false
      dns-resolver:
        config:
          server:
            - 192.168.1.10
      routes:
        config:
          - destination: 0.0.0.0/0
            next-hop-address: 192.168.1.1
            next-hop-interface: ens192
```

### 6.3 Generate ISO

```bash
cd ~/sno-install
openshift-install agent create image --dir .
```

สำเร็จจะได้ไฟล์ `agent.x86_64.iso` ในโฟลเดอร์ `~/sno-install/`

---

## 7. Upload ISO & Boot SNO

### 7.1 Upload ISO ไป vSphere Datastore

**วิธีที่ 1 — ผ่าน vSphere Client:**

1. ไปที่ Storage → Datastore → Browse
2. สร้างโฟลเดอร์ `iso`
3. Upload ไฟล์ `agent.x86_64.iso`

**วิธีที่ 2 — ผ่าน govc CLI (optional):**

```bash
# ติดตั้ง govc
# https://github.com/vmware/govmomi/releases

export GOVC_URL=vcenter.example.com
export GOVC_USERNAME=administrator@vsphere.local
export GOVC_PASSWORD=your-password
export GOVC_INSECURE=true

govc datastore.upload agent.x86_64.iso iso/agent.x86_64.iso
```

### 7.2 Mount ISO ให้ VM

1. เข้า vSphere Client → VM `sno-node` → Edit Settings
2. CD/DVD Drive → Datastore ISO File → เลือก `agent.x86_64.iso`
3. ติ๊ก **Connect At Power On**
4. ตั้ง **Boot Options** → Boot order CD-ROM first

### 7.3 Power On VM

Power on VM — จะ boot จาก ISO อัตโนมัติ

---

## 8. Monitor การติดตั้ง

กลับไปที่ helper machine:

```bash
cd ~/sno-install

# รอ Bootstrap Complete (~15-20 นาที)
openshift-install agent wait-for bootstrap-complete --dir . --log-level=info

# รอ Install Complete (~20-30 นาที)
openshift-install agent wait-for install-complete --dir . --log-level=info
```

ถ้าสำเร็จจะเห็น:

```
INFO Install complete!
INFO To access the cluster as the system:admin user...
INFO   export KUBECONFIG=/root/sno-install/auth/kubeconfig
INFO Access the OpenShift web console here:
INFO   https://console-openshift-console.apps.sno.lab.local
INFO Login to the console with user: kubeadmin, password: xxxxx-xxxxx-xxxxx-xxxxx
```

---

## 9. ตรวจสอบและเข้าใช้งาน Cluster

### 9.1 ใช้ CLI

```bash
export KUBECONFIG=~/sno-install/auth/kubeconfig

# ตรวจสอบ Node
oc get nodes
# NAME       STATUS   ROLES                         AGE   VERSION
# sno-node   Ready    control-plane,master,worker    5m    v1.xx.x

# ตรวจสอบ Cluster Operators (ต้อง Available = True หมด)
oc get co

# ตรวจสอบ Cluster Version
oc get clusterversion
```

### 9.2 เข้า Web Console

1. ตั้ง DNS ของเครื่องที่จะเปิด browser ให้ชี้ไป `192.168.1.10` (helper/dnsmasq)
2. เปิด browser ไปที่: `https://console-openshift-console.apps.sno.lab.local`
3. Login ด้วย:
    - Username: `kubeadmin`
    - Password: ดูจาก `cat ~/sno-install/auth/kubeadmin-password`

---

## 10. Post-Install (Optional แต่แนะนำ)

### 10.1 ถอด ISO ออก

กลับไป vSphere Client → VM Settings → CD/DVD → Disconnect

### 10.2 ตั้ง NTP (สำคัญ)

ถ้า cluster time ไม่ sync อาจมีปัญหา certificate:

```bash
# สร้าง MachineConfig สำหรับ chrony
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

### 10.3 สร้าง htpasswd user (แทน kubeadmin)

```bash
# ติดตั้ง htpasswd
sudo apt install apache2-utils -y

# สร้าง user
htpasswd -c -B -b users.htpasswd admin P@ssw0rd123

# สร้าง Secret
oc create secret generic htpass-secret \
  --from-file=htpasswd=users.htpasswd \
  -n openshift-config

# สร้าง OAuth Provider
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

# ให้สิทธิ์ cluster-admin
oc adm policy add-cluster-role-to-user cluster-admin admin
```

---

## Troubleshooting

### DNS ไม่ resolve

```bash
# ตรวจ dnsmasq status
sudo systemctl status dnsmasq

# ตรวจ config syntax
dnsmasq --test

# ดู log
sudo journalctl -u dnsmasq -f
```

### Node ไม่ boot / ไม่ได้ IP

- ตรวจว่า MAC Address ใน `agent-config.yaml` ตรงกับ VM จริง
- ตรวจว่า ISO mount ถูกต้องและ boot จาก CD-ROM
- ดู VM console ใน vSphere Client ว่ามี error อะไร

### Cluster Operator ไม่ Available

```bash
# ดูรายละเอียด operator ที่มีปัญหา
oc describe co <operator-name>

# ดู pods ที่ fail
oc get pods -A | grep -v Running | grep -v Completed

# SSH เข้า node เพื่อดู log
ssh core@192.168.1.100
sudo crictl ps
sudo journalctl -u kubelet -f
```

### Bootstrap ไม่ผ่าน

```bash
# SSH เข้า node ดู bootstrap log
ssh core@192.168.1.100
sudo journalctl -b -f -u bootkube.service
```

---

## Quick Reference

|Item|Value|
|---|---|
|Web Console URL|https://console-openshift-console.apps.sno.lab.local|
|API URL|https://api.sno.lab.local:6443|
|kubeconfig|~/sno-install/auth/kubeconfig|
|kubeadmin password|~/sno-install/auth/kubeadmin-password|
|SSH to node|ssh core@192.168.1.100|
|DNS Server|192.168.1.10 (helper/dnsmasq)|
