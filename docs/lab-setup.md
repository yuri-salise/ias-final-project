# Lab Setup Guide (VMware Workstation Pro)

Goal: two VMs on a private network `10.10.10.0/24`.

| VM | OS | IP | Adapters |
|---|---|---|---|
| Server VM | Ubuntu Server 24.04 LTS | 10.10.10.10 | VMnet1 (host-only) + NAT (temporary, for updates) |
| Analyst VM | Kali Linux | 10.10.10.20 | VMnet1 (host-only) + NAT (temporary, for updates) |

> Both VMs must be on the **same PC**. A host-only network only exists inside one computer.

> **Do not harden anything yet.** After this guide, take the **"before" scan and
> traffic capture** first. The rubric needs a before/after comparison.

---

## Step 1 – Set up the host-only network (VMnet1)

1. VMware: **Edit → Virtual Network Editor**.
2. Click **Change Settings** (needs admin).
3. Select **VMnet1 (Host-only)**.
4. Set:
   - Subnet IP: `10.10.10.0`
   - Subnet mask: `255.255.255.0`
   - **Uncheck** "Use local DHCP service" (we use fixed IPs).
5. Click **Apply → OK**.

Note: your Windows PC also gets an IP on VMnet1 (usually `10.10.10.1`).
Write this down for the architecture diagram.

**Evidence:** screenshot of the VMnet1 settings.

---

## Step 2 – Download Ubuntu Server

Download **Ubuntu Server 24.04 LTS** ISO from <https://ubuntu.com/download/server>.

---

## Step 3 – Create the Server VM

1. **File → New Virtual Machine → Typical**.
2. **Installer disc image file (iso)** → pick the Ubuntu Server ISO.
3. Name: `IAS-Server`. Location: e.g. `D:\VM\IAS-Server`.
4. Disk: **20 GB**, "Store as a single file".
5. Click **Customize Hardware**:
   - Memory: **2 GB**
   - Processors: **2**
   - Network Adapter (1): **Custom → VMnet1 (Host-only)**
   - Click **Add → Network Adapter** (2): **NAT**
   - Remove **Sound Card** and **Printer** (not needed, less attack surface)
6. Finish. If VMware tries "Easy Install", turn it off so you control the install.

---

## Step 4 – Install Ubuntu Server

Power on and follow the installer. Key choices:

| Screen | Choose |
|---|---|
| Language / keyboard | English / your layout |
| Type of install | **Ubuntu Server** (not "minimized") |
| Network | See below |
| Proxy / mirror | Leave default |
| Storage | Use entire disk (default) |
| Profile | Your name, server name `warehouse-srv`, username e.g. `itadmin`, **strong password** |
| Ubuntu Pro | Skip |
| SSH | **Check "Install OpenSSH server"**. Do **not** import keys yet |
| Featured snaps | **Select none** |

### Network screen

You will see two interfaces (usually `ens33` and `ens37`).

- The **NAT** one gets an IP like `192.168.x.x` automatically (DHCP). Leave it.
- The **host-only** one shows no IP. Select it → **Edit IPv4 → Manual**:
  - Subnet: `10.10.10.0/24`
  - Address: `10.10.10.10`
  - Gateway: *(leave blank)*
  - Name servers: *(leave blank)*
  - Search domains: *(leave blank)*

Finish the install and **reboot**. Remove the ISO when asked
(or VM Settings → CD/DVD → uncheck "Connected").

---

## Step 5 – First boot on the Server VM

Log in, then run:

```bash
ip -br a
```

Check: one interface has `10.10.10.10/24`, the other has a NAT IP.

Update and install Apache:

```bash
sudo apt update && sudo apt full-upgrade -y
```

```bash
sudo apt install -y apache2
```

```bash
sudo systemctl status apache2 ssh --no-pager
```

Create the inventory folder (permissions are set later during hardening):

```bash
sudo mkdir -p /srv/inventory
```

### If the static IP did not stick

Edit the netplan file (name may differ, check with `ls /etc/netplan/`):

```bash
sudo nano /etc/netplan/50-cloud-init.yaml
```

Example (replace interface names with yours):

```yaml
network:
  version: 2
  ethernets:
    ens33:            # host-only (VMnet1)
      dhcp4: false
      addresses: [10.10.10.10/24]
    ens37:            # NAT (temporary)
      dhcp4: true
```

```bash
sudo chmod 600 /etc/netplan/*.yaml
```

```bash
sudo netplan apply
```

---

## Step 6 – Set up the Kali VM (Analyst)

1. Kali VM **Settings**:
   - Processors: **2–4** (not 8, leave room for the server)
   - CD/DVD: uncheck **Connected** (if Kali is already installed)
   - Network Adapter (1): **Custom → VMnet1 (Host-only)**
   - **Add → Network Adapter** (2): **NAT** (for updates)
2. Boot Kali and check interfaces:

```bash
ip -br a
```

3. Give the host-only interface (usually `eth0`) a fixed IP:

```bash
sudo nmcli con add type ethernet ifname eth0 con-name labnet ipv4.method manual ipv4.addresses 10.10.10.20/24 ipv6.method disabled
```

```bash
sudo nmcli con up labnet
```

4. Update Kali (through the NAT adapter):

```bash
sudo apt update && sudo apt full-upgrade -y
```

---

## Step 7 – Test the network

From Kali:

```bash
ping -c 4 10.10.10.10
```

```bash
curl -I http://10.10.10.10
```

```bash
ssh itadmin@10.10.10.10
```

From the server:

```bash
ping -c 4 10.10.10.20
```

All should work. **Evidence:** screenshot of each.

---

## Step 8 – Snapshots

Take a snapshot of **both** VMs: **VM → Snapshot → Take Snapshot**.

- Name: `baseline-unhardened`
- This is your "before" state. You can always come back to it.

---

## Step 9 – Disconnect NAT (after setup and updates)

The lab must be private. When updates and installs are done:

- VM Settings → Network Adapter (NAT) → **uncheck "Connected"** on both VMs.
- Reconnect only when you need updates again, then disconnect.
- Write this in the doc as part of the **update process**.

---

## Environment record (fill in for Section III)

| Item | Value |
|---|---|
| Host PC OS | |
| VMware version | |
| Server VM OS / kernel (`uname -r`) | |
| Server VM RAM / CPU / disk | 2 GB / 2 / 20 GB |
| Kali version (`cat /etc/os-release`) | |
| Host IP on VMnet1 | 10.10.10.1 |
| Server IP | 10.10.10.10 |
| Analyst IP | 10.10.10.20 |
| Setup date | |
| Built by | |

---

## Next

1. **Before scan** from Kali (Nmap) and **traffic capture** (Wireshark: HTTP + SSH).
2. Then start hardening.
