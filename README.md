# Ubuntu Server Network Configuration (Headless / Server)

This guide documents a **clean, reliable way to configure networking on Ubuntu Server** in headless environments (no GUI), based on real-world recovery and troubleshooting.

It covers:
- DHCP and Static IP
- NetworkManager vs Netplan
- Recovering from broken network state
- Verifying connectivity without a monitor

---

## 1. Know Your Networking Stack

Ubuntu Server can use **either**:

- **NetworkManager** (recommended for servers you may reconfigure often)
- **netplan + systemd-networkd** (default on minimal installs)

> ⚠️ Do **not** mix tools (ifconfig, manual `ip addr add`, old `/etc/network/interfaces`) with NetworkManager — they cause unmanaged devices.

This guide assumes **NetworkManager**.

---

## 2. Install Required Tools (Once Internet Is Available)

```bash
sudo apt update
sudo apt install -y network-manager iproute2 net-tools dnsutils
```

Enable and start NetworkManager:

```bash
sudo systemctl enable NetworkManager
sudo systemctl start NetworkManager
```

Verify:

```bash
nmcli general status
```

---

## 3. Clean Up Legacy / Conflicting Configuration

Remove old configs that make interfaces *unmanaged*:

```bash
sudo rm -f /etc/network/interfaces
sudo rm -rf /etc/network/interfaces.d/*
```

Ensure nothing marks interfaces unmanaged:

```bash
grep -R unmanaged /etc/NetworkManager/
```

If found, remove those files.

Restart NetworkManager:

```bash
sudo systemctl restart NetworkManager
```

---

## 4. Identify Network Interfaces

```bash
ip link
```

Typical names:
- `eno1` → physical Ethernet (server NIC)
- `enx*` → USB Ethernet / phone tethering
- `lo` → loopback (ignore)

Check NetworkManager view:

```bash
nmcli device status
```

Expected states:
- `unavailable` → no cable
- `disconnected` → cable present, no IP
- `connected` → active

---

## 5. DHCP Configuration (Automatic IP)

### Create DHCP connection for eno1

```bash
sudo nmcli con add type ethernet ifname eno1 con-name eno1-dhcp ipv4.method auto ipv6.method ignore
```

Activate **after cable is plugged in**:

```bash
sudo nmcli con up eno1-dhcp
```

Verify:

```bash
ip addr show eno1
ip route
```

---

## 6. Static IP Configuration (Recommended for Servers)

Example:
- IP: `192.168.1.21/24`
- Gateway: `192.168.1.1`
- DNS: `192.168.1.1`, `8.8.8.8`

### Create static connection

```bash
sudo nmcli con add \
  type ethernet \
  ifname eno1 \
  con-name eno1-static \
  ipv4.method manual \
  ipv4.addresses 192.168.1.21/24 \
  ipv4.gateway 192.168.1.1 \
  ipv4.dns "192.168.1.1 8.8.8.8" \
  ipv6.method ignore
```

Bring it up **after cable is connected**:

```bash
sudo nmcli con up eno1-static
```

---

## 7. Important: Cable State Matters

If **no Ethernet cable is connected**:
- Interface will show `unavailable`
- IP **will not appear**
- This is normal

Once cable is plugged:

```bash
nmcli device status
```

State should become `connected`.

---

## 8. Verify Networking Without a Monitor

### Check IP

```bash
ip addr show eno1
```

### Check routing

```bash
ip route
```

### Test connectivity

```bash
ping -c 3 192.168.1.1
ping -c 3 8.8.8.8
ping -c 3 google.com
```

---

## 9. Finding the Server on the Network

From another machine:

```bash
nmap -sn 192.168.1.0/24
```

or:

```bash
arp -a
```

---

## 10. SSH Host Key Warning (After Reinstall)

If SSH shows:

> WARNING: REMOTE HOST IDENTIFICATION HAS CHANGED

Fix **on the client**:

```bash
ssh-keygen -R 192.168.1.21
```

Reconnect and accept the new key.

---

## 11. What *Not* To Do

❌ `ifconfig eno1 192.168.1.21`
❌ `ip addr add` for permanent config
❌ Editing `/etc/network/interfaces`
❌ Mixing netplan + NetworkManager

These cause:
- Unmanaged devices
- No auto-connect
- Lost network after reboot

---

## 12. Final Checklist (Rack-Ready)

- [ ] Static IP configured
- [ ] NetworkManager enabled
- [ ] SSH working
- [ ] No legacy configs
- [ ] Reboots cleanly

Reboot test:

```bash
sudo reboot
```

After reboot, network should come up **without login**.

---

## 13. Recommended Next Steps

- Install `openssh-server` (if not installed)
- Set up SSH keys
- Enable UFW firewall
- Install `fail2ban`

---

**End of guide**
