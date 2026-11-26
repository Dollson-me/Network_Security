# Protokoły i porty

| Protokół | Transport / port | Zastosowanie |
|---|---|---|
| ARP | EtherType 0x0806 | Mapowanie IPv4 → MAC |
| 802.1Q | EtherType 0x8100 | VLAN tag |
| EAPOL | EtherType 0x888E | 802.1X |
| ICMP | IP 1 | Diagnostyka IPv4 |
| TCP / UDP | IP 6 / 17 | Transport |
| FTP | TCP 21, 20 (active data) | Transfer plików |
| SSH/SFTP/SCP | TCP 22 | Zdalny dostęp / transfer |
| Telnet | TCP 23 | Nieszyfrowany dostęp |
| SMTP | TCP 25, 587, 465 (TLS) | Poczta |
| DNS | UDP/TCP 53 | Rozwiązywanie nazw |
| DHCPv4 | UDP 67/68 | Adresacja |
| TFTP | UDP 69 (initial) | Prosty transfer |
| HTTP | TCP 80, 8080 (alternatywny) | WWW |
| POP3 | TCP 110/995 | Pobieranie poczty |
| NTP | UDP 123 | Czas |
| IMAP | TCP 143/993 | Dostęp do poczty |
| SNMP | UDP 161/162 | Monitoring |
| BGP | TCP 179 | Routing między AS |
| HTTPS | TCP 443 | TLS/WWW |
| QUIC | UDP, zwykle 443 | Transport HTTP/3 |
| SMB | TCP 445 | Udziały |
| RIP | UDP 520 | Routing |
| OSPF | IP 89 | Routing link-state |
| TACACS+ | TCP 49 | AAA |
| RADIUS | UDP 1812/1813; 1645/1646 | AAA |
| Diameter | TCP/SCTP 3868 | AAA |
| PPTP | TCP 1723 + GRE (IP 47) | Tunel historyczny |
| L2TP | UDP 1701 | Tunel |
| IPsec AH / ESP | IP 51 / 50 | Ochrona pakietów |
| IKE / NAT-T | UDP 500 / 4500 | Negocjacja IPsec |
| OpenVPN | UDP/TCP, często 1194 | VPN |
| WireGuard | UDP, często 51820 | VPN |
| RDP | TCP/UDP 3389 | Zdalny pulpit |
| Oracle SQL / MSSQL | TCP 1521 / 1433 | Bazy danych |
| VNC | TCP 5900+ | Zdalny pulpit |

Port jest wskazówką, nie dowodem protokołu aplikacyjnego. Numery IP protocol i EtherType nie są portami.
