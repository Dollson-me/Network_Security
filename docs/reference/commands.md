# Komendy, konfiguracje i filtry

Bloki są przykładami do odpowiednich ćwiczeń. Sprawdź interfejsy, adresację, wersję oprogramowania i kontekst polecenia przed użyciem.

## Redundancja, HA i SLA

[Instrukcja](../01-architecture/redundancja-ha-i-sla.md)

```bash
nslookup c.root-servers.net
dig MX ii.pw.edu.pl
uptime
top
htop
```

## IEEE 802.1X / EAP / EAPOL

[Instrukcja](../02-access-control/ieee-802-1x-eap-eapol.md)

```text
aaa new-model
radius-server host 10.0.0.1 key Zebra1
dot1x system-auth-control
aaa authentication dot1x default group radius
interface fastEthernet 0/1
 switchport mode access
 authentication port-control auto
 dot1x pae authenticator
```

## TACACS+

[Instrukcja](../02-access-control/tacacs.md)

```text
configure terminal
aaa new-model
radius-server host 10.0.0.1 key Zebra1
aaa authentication login default group radius local
aaa authentication enable default group radius local
```

## ARP, MAC spoofing i ARP poisoning

[Instrukcja](../03-attacks-mitigation/arp-mac-spoofing-i-arp-poisoning.md)

```bash
arp -a
arp -n
```

## Bezpieczeństwo dynamicznego routingu

[Instrukcja](../03-attacks-mitigation/bezpieczenstwo-dynamicznego-routingu.md)

```text
interface serial 0/0/0
 ip ospf message-digest-key 1 md5 Panda
 ip ospf authentication message-digest
exit
show ip ospf neighbor
show ip route
```

## CDP i LLDP reconnaissance

[Instrukcja](../03-attacks-mitigation/cdp-i-lldp-reconnaissance.md)

```text
show cdp neighbors
show cdp neighbors detail
show cdp interface
interface range fastEthernet 0/1-24
 no cdp enable
exit
```

## DHCP attacks / DHCP snooping

[Instrukcja](../03-attacks-mitigation/dhcp-attacks-dhcp-snooping.md)

```text
ip dhcp snooping
ip dhcp snooping vlan 1
interface <uplink-do-serwera>
 ip dhcp snooping trust
exit
interface <port-klienta>
 ip dhcp snooping limit rate 10
exit
show ip dhcp snooping
show ip dhcp snooping binding
```

## NTP attacks

[Instrukcja](../03-attacks-mitigation/ntp-attacks.md)

```text
ntp authenticate
ntp authentication-key 1 md5 Zebra
ntp trusted-key 1
ntp server 192.168.0.2 key 1
show clock
show ntp status
show ntp associations
```

## Port security

[Instrukcja](../03-attacks-mitigation/port-security.md)

```text
interface range fastEthernet 0/1-3
 switchport mode access
 switchport port-security
 switchport port-security maximum 1
 switchport port-security mac-address sticky
 switchport port-security violation restrict
exit
show port-security
show port-security interface fastEthernet 0/1
show port-security address
```

## VLAN hopping i DTP

[Instrukcja](../03-attacks-mitigation/vlan-hopping-i-dtp.md)

```text
interface range fastEthernet 0/1-3
 switchport mode access
 switchport nonegotiate
exit
vlan 100
 name native
exit
interface gigabitethernet 0/1
 switchport mode trunk
 switchport trunk native vlan 100
exit
show vlan brief
show interfaces trunk
show interfaces switchport
```

## Wireshark, przechwytywanie i analiza

[Instrukcja](../04-traffic-analysis/wireshark-przechwytywanie-i-analiza.md)

```text
tcp port http && host 10.0.2.15
host 192.168.0.205
port 53
```

## Wireshark, przechwytywanie i analiza

[Instrukcja](../04-traffic-analysis/wireshark-przechwytywanie-i-analiza.md)

```wireshark
ftp
arp
dns
tcp.port == 80
ip.addr == 192.168.0.205
!(tcp.stream eq 20)
arp.dst.proto_ipv4 == 192.168.0.205
arp.dst.proto_ipv4 == 192.168.0.205 && arp.opcode == 1
((arp.dst.proto_ipv4 == 192.168.0.205) && (arp.opcode == 1)) || ((arp.src.proto_ipv4 == 192.168.0.205) && (arp.opcode == 2))
((arp.dst.proto_ipv4 == 192.168.0.205) && (arp.opcode == 1)) || ((arp.src.proto_ipv4 == 192.168.0.205) && (arp.opcode == 2)) || ip.src == 192.168.0.179
((arp.dst.proto_ipv4 == 192.168.0.205) && (arp.opcode == 1)) || ((arp.src.proto_ipv4 == 192.168.0.205) && (arp.opcode == 2)) || ((ip.src == 192.168.0.179) && (ip.dst == 192.168.0.205))
(((arp.dst.proto_ipv4 == 192.168.0.205) && (arp.opcode == 1)) || ((arp.src.proto_ipv4 == 192.168.0.205) && (arp.opcode == 2)) || ((ip.src == 192.168.0.179) && (ip.dst == 192.168.0.205)) || ((ip.src == 192.168.0.205) && (ip.dst == 192.168.0.179))) && (tcp || arp)
(((arp.dst.proto_ipv4 == 192.168.0.205) && (arp.opcode == 1)) || ((arp.src.proto_ipv4 == 192.168.0.205) && (arp.opcode == 2)) || ((ip.src == 192.168.0.179) && (ip.dst == 192.168.0.205)) || ((ip.src == 192.168.0.205) && (ip.dst == 192.168.0.179))) && tcp
```

## ASCII, binary, hex i Base64

[Instrukcja](../05-cryptography/ascii-binary-hex-i-base64.md)

```python
import base64

data = input('Podaj tekst: ')
encoded_bytes = base64.b64encode(data.encode('utf-8'))
encoded_str = encoded_bytes.decode('utf-8')
print(encoded_str)
decoded_bytes = base64.b64decode(encoded_str)
print(decoded_bytes.decode('utf-8'))
```

## SNMP

[Instrukcja](../08-monitoring/snmp.md)

```text
snmp-server community p@nd@ ro
snmp-server community ko@l@ rw
```

## SNMP

[Instrukcja](../08-monitoring/snmp.md)

```powershell
Add-WindowsCapability -Online -Name "SNMP.Client~~~~0.0.1.0"
Add-WindowsCapability -Online -Name "WMI-SNMP-Provider.Client~~~~0.0.1.0"
```

## Składnia reguł

[Instrukcja](../09-ids-ips/skladnia-regul.md)

```text
alert tcp any any -> any ![80,8080] (msg:"SURICATA HTTP but not tcp port 80, 8080"; flow:to_server; app-layer-protocol:http; sid:2271001; rev:1;)
```

## NS-01-LS1 — Traffic Investigation

[Instrukcja](../labs/ns-01-ls1.md)

```wireshark
ftp
ftp.response.code == 331
ftp.response.code == 230
```

## NS-02-LS1 — Configure & Verify AAA

[Instrukcja](../labs/ns-02-ls1.md)

```text
enable
configure terminal
username localadmin password letmein
service password-encryption
ip domain-name cyber.local
crypto key generate rsa
```

## NS-02-LS1 — Configure & Verify AAA

[Instrukcja](../labs/ns-02-ls1.md)

```text
enable
configure terminal
aaa new-model
radius-server host 10.3.0.150 key c!sc0
aaa authentication login default group radius local
aaa authentication enable default group radius local
end
```

## NS-02-LS1 — Configure & Verify AAA

[Instrukcja](../labs/ns-02-ls1.md)

```text
enable
configure terminal
aaa new-model
tacacs-server host 10.3.0.150 key c!sc0
aaa authentication login default group tacacs+ local
aaa authentication enable default group tacacs+ local
end
```

## NS-02-LS1 — Configure & Verify AAA

[Instrukcja](../labs/ns-02-ls1.md)

```text
show running-config
copy running-config startup-config
reload
```

## NS-02-LS1 — Configure & Verify AAA

[Instrukcja](../labs/ns-02-ls1.md)

```text
ssh -l lily 10.1.0.1
```

## NS-02-LS2 — 802.1X Authentication

[Instrukcja](../labs/ns-02-ls2.md)

```text
enable
configure terminal
aaa new-model
radius-server host 10.3.0.150 key c!sc0
aaa authentication dot1x default group radius
dot1x system-auth-control
interface range fastEthernet 0/1-2
 switchport mode access
 authentication port-control auto
 dot1x pae authenticator
exit
end
show running-config
copy running-config startup-config
reload
```

## NS-03-LS1 — Layer 2 Mitigation

[Instrukcja](../labs/ns-03-ls1.md)

```text
enable
configure terminal
vlan 10
 name management
exit
vlan 20
 name sales
exit
vlan 30
 name HR
exit
interface fastEthernet 0/1
 switchport mode access
 switchport access vlan 10
exit
interface fastEthernet 0/2
 switchport mode access
 switchport access vlan 20
exit
interface fastEthernet 0/3
 switchport mode access
 switchport access vlan 30
exit
interface gigabitethernet 0/1
 switchport mode trunk
exit
end
show vlan brief
show interfaces trunk
```

## NS-03-LS1 — Layer 2 Mitigation

[Instrukcja](../labs/ns-03-ls1.md)

```text
configure terminal
interface range fastEthernet 0/1-3
 switchport nonegotiate
exit
vlan 100
 name native
exit
interface gigabitethernet 0/1
 switchport trunk native vlan 100
exit
end
show interfaces switchport
show interfaces trunk
```

## NS-03-LS1 — Layer 2 Mitigation

[Instrukcja](../labs/ns-03-ls1.md)

```text
configure terminal
interface range fastEthernet 0/1-3
 switchport port-security
 switchport port-security violation restrict
 switchport port-security mac-address sticky
exit
end
```

## NS-03-LS1 — Layer 2 Mitigation

[Instrukcja](../labs/ns-03-ls1.md)

```text
show port-security
show port-security interface fastEthernet 0/1
show port-security interface fastEthernet 0/2
show port-security interface fastEthernet 0/3
show port-security address
```

## NS-03-LS1 — Layer 2 Mitigation

[Instrukcja](../labs/ns-03-ls1.md)

```text
configure terminal
interface range fastEthernet 0/4-24
 shutdown
exit
end
```

## NS-03-LS1 — Layer 2 Mitigation

[Instrukcja](../labs/ns-03-ls1.md)

```text
configure terminal
interface range fastEthernet 0/1-24
 no cdp enable
exit
end
show cdp neighbors
show cdp interface
copy running-config startup-config
```

## NS-03-LS2 — Layer 3 Mitigation

[Instrukcja](../labs/ns-03-ls2.md)

```text
enable
configure terminal
ntp server 192.168.0.2
end
show clock
```

## NS-03-LS2 — Layer 3 Mitigation

[Instrukcja](../labs/ns-03-ls2.md)

```text
configure terminal
ntp authenticate
ntp authentication-key 1 md5 Zebra
ntp trusted-key 1
ntp server 192.168.0.2 key 1
end
show clock
show ntp status
```

## NS-03-LS2 — Layer 3 Mitigation

[Instrukcja](../labs/ns-03-ls2.md)

```text
enable
configure terminal
ip dhcp snooping
ip dhcp snooping vlan 1
interface gigabitethernet 0/1
 ip dhcp snooping trust
exit
interface range fastEthernet 0/1-24, gigabitethernet 0/2
 ip dhcp snooping limit rate 3
exit
end
```

## NS-03-LS2 — Layer 3 Mitigation

[Instrukcja](../labs/ns-03-ls2.md)

```text
show ip dhcp snooping
show ip dhcp snooping binding
```

## NS-03-LS2 — Layer 3 Mitigation

[Instrukcja](../labs/ns-03-ls2.md)

```text
configure terminal
interface serial 0/0/0
 ip ospf message-digest-key 1 md5 Panda
 ip ospf authentication message-digest
exit
end
show ip ospf neighbor
show ip route
```

## NS-05-LS1 — Base64 Manual Encoding

[Instrukcja](../labs/ns-05-ls1.md)

```bash
printf '%s' John | base64
printf '%s' Sm9obg== | base64 -d
```

## NS-05-LS2 — Rainbow Table Hash Cracking

[Instrukcja](../labs/ns-05-ls2.md)

```bash
sudo apt install rainbowcrack
```

## NS-05-LS2 — Rainbow Table Hash Cracking

[Instrukcja](../labs/ns-05-ls2.md)

```bash
rtgen md5 numeric 1 6 0 1000 4000 0
rtsort .
rcrack . -h 74765968c67007219b197f4d9aafb4e2
```

## NS-07-LS3 — OpenVPN Configuration

[Instrukcja](../labs/ns-07-ls3.md)

```bash
cd ~/Downloads
ls
unzip VPNBook.com-OpenVPN-US1.zip
ls
sudo openvpn --config vpnbook-us1-tcp443.ovpn
```

## NS-08-LS1 — Configure SNMP

[Instrukcja](../labs/ns-08-ls1.md)

```text
enable
configure terminal
snmp-server community p@nd@ ro
snmp-server community ko@l@ rw
end
show running-config | include community
```

## NS-08-LS2 — Nagios Installation & Configuration

[Instrukcja](../labs/ns-08-ls2.md)

```powershell
Add-WindowsCapability -Online -Name "SNMP.Client~~~~0.0.1.0"
Add-WindowsCapability -Online -Name "WMI-SNMP-Provider.Client~~~~0.0.1.0"
```

## NS-09-LS2 — Anomaly Detection

[Instrukcja](../labs/ns-09-ls2.md)

```text
alert tcp any any -> any [20,21] (msg:"SURICATA TCP port 21 but not FTP"; flow:to_server; app-layer-protocol:!ftp; sid:2271009; rev:1;)
```

## NS-09-LS2 — Anomaly Detection

[Instrukcja](../labs/ns-09-ls2.md)

```bash
telnet 10.1.20.3 21
```

## NS-09-LS2 — Anomaly Detection

[Instrukcja](../labs/ns-09-ls2.md)

```text
alert tcp any any -> any ![80,8080] (msg:"SURICATA HTTP but not tcp port 80, 8080"; flow:to_server; app-layer-protocol:http; sid:2271001; rev:1;)
```

## NS-09-LS2 — Anomaly Detection

[Instrukcja](../labs/ns-09-ls2.md)

```bash
# Historyczny Python 2:
python -m SimpleHTTPServer 5555
# Python 3:
python3 -m http.server 5555
```

## Final Project — pfSense, NAT i Suricata

[Instrukcja](../projects/pfsense-suricata.md)

```bash
ping -c 4 172.16.77.1
ping -c 4 172.16.77.110
ping -c 4 4.2.2.2
ping -c 4 8.8.8.8
```

## Final Project — pfSense, NAT i Suricata

[Instrukcja](../projects/pfsense-suricata.md)

```bash
sudo systemctl status ssh
sudo systemctl status apache2
```

## Final Project — pfSense, NAT i Suricata

[Instrukcja](../projects/pfsense-suricata.md)

```bash
sudo apt update
sudo apt install openssh-server apache2
sudo systemctl enable --now ssh apache2
```

## Final Project — pfSense, NAT i Suricata

[Instrukcja](../projects/pfsense-suricata.md)

```bash
ping -c 4 172.16.77.110
wget -qO- http://172.16.77.110/
ssh ubuntu@172.16.77.110 -p 22
```

## Final Project — pfSense, NAT i Suricata

[Instrukcja](../projects/pfsense-suricata.md)

```bash
ssh ubuntu@192.168.1.253 -p 22
curl http://192.168.1.253/
```

## Final Project — pfSense, NAT i Suricata

[Instrukcja](../projects/pfsense-suricata.md)

```text
alert tcp any any -> $HOME_NET 22 (msg:"LAB repeated SSH SYN"; flags:S; threshold:type both, track by_src, count 5, seconds 60; sid:9000001; rev:1;)
```
