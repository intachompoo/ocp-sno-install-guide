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



