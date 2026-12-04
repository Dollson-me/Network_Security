# Network Security | Blue Team Knowledge Base

Baza wiedzy o bezpieczeństwie sieci, administracji i analizie incydentów. 

## Learning Path

- [Learning Path](LEARNING-PATH.md)

## Knowledge Base 

1. [Network Security Systems & Architecture](docs/01-architecture/index.md)
2. [Secure Management & Access](docs/02-access-control/index.md)
3. [Network Attacks & Mitigation](docs/03-attacks-mitigation/index.md)
4. [Network Traffic Analysis](docs/04-traffic-analysis/index.md)
5. [Practical Cryptography](docs/05-cryptography/index.md)
6. [Firewall Fundamentals](docs/06-firewalls/index.md)
7. [VPN Technologies](docs/07-vpn/index.md)
8. [Network Monitoring](docs/08-monitoring/index.md)
9. [IPS & IDS Concepts](docs/09-ids-ips/index.md)

## [Laboratories](docs/labs/index.md)

- [NS-01-LS1 — Traffic Investigation](ns-01-ls1.md)
- [NS-02-LS1 — Configure & Verify AAA](ns-02-ls1.md)
- [NS-02-LS2 — 802.1X Authentication](ns-02-ls2.md)
- [NS-03-LS1 — Layer 2 Mitigation](ns-03-ls1.md)
- [NS-03-LS2 — Layer 3 Mitigation](ns-03-ls2.md)
- [NS-04-LS1 — Installing Wireshark](ns-04-ls1.md)
- [NS-04-LS2 — Advanced Analysis](ns-04-ls2.md)
- [NS-04-LS3 — Extracting Files](ns-04-ls3.md)
- [NS-04-LS4 — Network Monitor](ns-04-ls4.md)
- [NS-05-LS1 — Base64 Manual Encoding](ns-05-ls1.md)
- [NS-05-LS2 — Rainbow Table Hash Cracking](ns-05-ls2.md)
- [NS-05-LS3 — Encryption Games](ns-05-ls3.md)
- [NS-06-LS1 — Pass or Block](ns-06-ls1.md)
- [NS-06-LS2 — pfSense Installation](ns-06-ls2.md)
- [NS-06-LS3 — pfSense Rule Configuration](ns-06-ls3.md)
- [NS-06-LS4 — Port Forwarding](ns-06-ls4.md)
- [NS-07-LS1 — IPsec Configuration](ns-07-ls1.md)
- [NS-07-LS2 — Installing and Configuring the TOR Browser](ns-07-ls2.md)
- [NS-07-LS3 — OpenVPN Configuration](ns-07-ls3.md)
- [NS-08-LS1 — Configure SNMP](ns-08-ls1.md)
- [NS-08-LS2 — Nagios Installation & Configuration](ns-08-ls2.md)
- [NS-08-LS3 — NW Investigator Challenge](ns-08-ls3.md)
- [NS-09-LS1 — Suricata Installation](ns-09-ls1.md)
- [NS-09-LS2 — Anomaly Detection](ns-09-ls2.md)
- [NS-09-LS3 — IP Investigation](ns-09-ls3.md)


## Final Project

[Network Security Project](docs/projects)

## References

- [Commands Reference](docs/reference/commands.md)
- [Protocols & Ports](docs/reference/protocols-ports.md)
- [Tools & Software](docs/reference/tools.md)
- [Resources](docs/reference/resources.md)

## Programy i narzędzia

| Program / technologia | Zastosowanie |
|---|---|
| Cisco Packet Tracer | Symulacja sieci i konfiguracja IOS, AAA, 802.1X, VLAN, SNMP |
| GNS3 | Emulacja/symulacja infrastruktury sieciowej |
| VirtualBox | Maszyny Windows, Kali, pfSense, Nagios; NAT/Internal/Host-only/Bridged |
| VirtualBox Guest Additions | Integracja VM i transfer plików |
| Kali Linux, Debian, Ubuntu, Windows 10, Windows Server 2012 | Systemy laboratoryjne |
| Wireshark, tshark, Npcap | Przechwytywanie, filtry, statystyki, dekodowanie; Npcap to sterownik |
| NetworkMiner | NFAT, rekonstrukcja plików i hostów |
| Microsoft Network Monitor 3.4, .NET Framework 4.5 | Analiza procesów i ruchu na Windows |
| Chrome, Firefox, przeglądarki WWW | Obsługa GUI i testy HTTP |
| Draw.io / diagrams.net | Diagramy i topologie |
| Apache HTTP Server, mod_proxy_balancer, Nginx, HAProxy | Serwery WWW i load balancing |
| F5 BIG-IP ADC/LTM/Link Controller, Cisco ACE/CSS/CSM, Citrix ADC, Barracuda Load Balancer, Kemp LoadMaster | Balancery sprzętowe i aplikacyjne |
| Cisco IOS, RADIUS, TACACS+, Active Directory | Zarządzanie i uwierzytelnianie |
| Yersinia, macof, dsniff, arpspoof, Scapy/Python, IRPAS/cdp, Etherweasel | Demonstracje i analiza zagrożeń L2 w prywatnym labie |
| RainbowCrack: rtgen, rtsort, rcrack | Tablice tęczowe dla syntetycznych hashy |
| Python base64 | Kodowanie/dekodowanie danych |
| RapidTables, ASCII Table, Base64 Decode, MD5Decrypt, 10015, dCode, ROT13, PasswordMonster | Demonstracje reprezentacji i kryptografii; nigdy nie podawaj rzeczywistych haseł |
| pfSense CE, FreeBSD | Firewall, router, NAT, VPN, pakiety |
| Fortinet, Cisco, Palo Alto, Check Point | Komercyjne firewalle |
| XAMPP, Apache, FileZilla | Usługi HTTP i FTP w labie |
| OpenSSH, wget, curl, ping, Telnet | Diagnostyka i testy usług |
| RRAS, Windows VPN client | PPTP i L2TP/IPsec (historyczne demonstracje) |
| Tor Browser, OpenVPN, VPNBook, WireGuard | Tunelowanie i prywatność |
| Nagios Core/XI, OP5, LibreNMS | Monitoring infrastruktury |
| MIB Browser, Windows SNMP, WMI SNMP Provider | Zarządzanie przez SNMP |
| SolarWinds NPM, ManageEngine NetFlow Analyzer, Paessler PRTG, LiveAction Omnipeek | Monitoring, NetFlow i inspekcja pakietów |
| NetWitness Investigator | Analiza sesji i metadanych |
| Snort, Suricata, Emerging Threats | IDS/IPS i sygnatury |
| Nmap, Ncrack, hping3 | Kontrolowane testy detekcji w labie |
| WHOIS, IPVoid, WhatIsMyIP | Informacje o IP i reputacji |
| KQL, MustLearnKQL, DFIRDiva | Dodatkowa nauka analizy zdarzeń |
| TryHackMe, Hack The Box, Hackampus, Cywar | Platformy ćwiczeń |
| PacketLife, CloudShark, RFC Editor, root-servers.org | Capture, protokoły i infrastruktura DNS |
| uptime, top, htop, nslookup, dig | Diagnostyka systemu i DNS |
| Snorpy, Suricata Threat-Hunting Rules | Tworzenie i analiza sygnatur |

## Linki i materiały dodatkowe

### Platformy, pliki ćwiczeń i dostęp

- <https://beyond.hackampus.com/canvas/general/general-cRf58-2022.01.24.04.42.10-Extra%20Files.rar>
- <https://beyond.hackampus.com/canvas/general/general-Veygu-2022.01.24.04.44.34-Extra%20Files.rar>
- <https://drive.google.com/drive/folders/1xr-xxTLUxpOV4S3jHrWBmL57BKZEMad4?usp=sharing>
- <https://drive.google.com/drive/folders/1xr-xxTLUxpOV4S3jHrWBmL57BKZEMad4?usp=drive_link>
- <https://drive.google.com/drive/folders/1xr-xxTLUxpOV4S3jHrWBmL57BKZEMad4>
- <https://tryhackme.com/classrooms>
- <https://app.hackthebox.com/starting-point>
- <https://tryhackme.com/hacktivities>
- <https://tryhackme.com/path/outline/blueteam>
- <https://beyond.hackampus.com/canvas/general/general-hdTsE-2022.01.24.04.47.35-Extra%20Files.rar>
- <https://beyond.hackampus.com/canvas/general/general-B3wJw-2023.08.08.07.55.03-NS-04-L1%20Installing%20Wireshark.pdf>
- <https://ln5.sync.com/dl/6590efdb0/5cqptub9-t7apvd3u-6987ncj3-kc8gzasq?sync_id=11201546600007>
- <https://hackerusa-my.sharepoint.com/:u:/p/ed/EdWk05eyZZpBm03FAoe79WIBwV9zWD7PbegB3K2DP-cc6Q>


### Sieci, architektura i Cisco

- <https://www.packettracernetwork.com/download/download-packet-tracer.html>
- <https://app.diagrams.net/>
- <https://www.cisco.com/c/en/us/td/docs/switches/lan/catalyst4500/12-2/31sg/configuration/guide/conf/dot1x.html>
- <https://www.cisco.com/c/en/us/training-events/training-certifications/certifications/associate/cyberops-associate.html>
- <https://root-servers.org/>
- <https://www.datera.pl/blog/czym-polega-redundancja-dlaczego-warto-miec-system-zapasowy/>
- <https://innasiec.pl/protokoly-fhrp-hsrp-vrrp-i-glbp/>
- <http://nginx.org/en/docs/http/load_balancing.html>
- <https://www.citrix.com/content/dam/citrix61/en_us/images/photos/netscaler-mpx-500x250.png>
- <https://www.appdeliveryworks.com/images/Hardware/BIG-IP-Series/BIGIP-5000-series.png>
- <https://d0.awsstatic.com/whitepapers/AWS_Serverless_Multi-Tier_Architectures.pdf>
- <https://rioco.pl/komendy/komendy-ciscoios/>
- <https://github.com/jarpoole/etherweasel>
- <https://doc.lagout.org/network/Cisco/>
- <https://cyberwiedza.pl/atak-typu-arp-poisoning/>
- <https://pasja-informatyki.pl/sieci-komputerowe/model-tcp-ip-iso-osi/>
- <https://www.soisk-me.pl/klasa-iv-sieci/model-iso-osi-i-tcp-ip>
- <https://www.techtarget.com/searchnetworking/definition/protocol-data-unit-PDU>
- <https://3.bp.blogspot.com/-cK_CU2qSR_E/W-sDAS9P3XI/AAAAAAAAACQ/DGCowo93ygkAhTk3ozlEz5UmcEbLe8GjACPcBGAYYCw/s640/modelosi1.jpg>
- <https://edu.pjwstk.edu.pl/wyklady/sko/scb/modelosi.jpg>
- <https://pl.wikipedia.org/wiki/Model_TCP/IP>
- <https://pasja-informatyki.pl/pliki/naglowek-tcp.jpg>
- <https://en.wikipedia.org/wiki/List_of_TCP_and_UDP_port_numbers>
- <https://www.tonitrus.com/media/image/68/f4/1c/10237768__3_1_600x600.jpg>
- <https://www.tonitrus.com/pl/sprz-281-t-sieciowy/akcesoria/others/10128709-003-cisco-n9k-c9372tx-e-nexus-9372tx-e-switch-l3/?number=10128709-014>
- <https://fibermarkt.com/pl/qsfp28-100g/1339-lo-qsp28-sr4.html>
- <https://i2.wp.com/ipwithease.com/wp-content/uploads/2020/09/DTP-20.jpg?w=800&ssl=1>
- <https://ipwithease.com/dynamic-trunking-protocol-dtp-detailed-description/>
- <http://www.bcp38.info/index.php/Main_Page>
- <https://www.rfc-editor.org/info/bcp38>
- <https://www.cisco.com/c/en/us/training-events/training-certifications/certifications/associate/ccna.html>
- <https://www.guru99.com/routing-protocol-types.html>
- <https://service.snom.com/display/wiki/802.1Q?preview=/17370591/17370593/image2018-7-25_10-50-18.png>
- <https://uptime.is>
- <https://www.rfc-editor.org/search/rfc_search.php>
- <https://www.rfc-editor.org/rfc/rfc2058.html>
- <https://www.practicalnetworking.net/series/arp/gratuitous-arp/>
- <https://sid-500.com/2017/10/31/cyber-security-vlan-double-tagging-hopping-attacks-explained/>
- <https://en.wikipedia.org/wiki/Common_Address_Redundancy_Protocol>
- <https://draw.io/>

### Wireshark, PCAP i analiza

- <https://weberblog.net/wp-content/uploads/2020/02/The-Ultimate-PCAP.7z>
- <https://www.cloudshark.org/captures/3ab30ee32c91?filter=tcp>
- <https://www.wireshark.org/>
- <https://www.wireshark.org/download.htm>
- <https://pliki.wiki/blog/jak-korzystac-z-wireshark-kompletny-samouczek/>
- <https://wiki.wireshark.org/CaptureFilters>
- <https://www.varonis.com/blog/how-to-use-wireshark>
- <https://packetlife.net/media/captures/LLDP_and_CDP.cap>
- <https://packetlife.net/media/library/13/Wireshark_Display_Filters.pdf>
- <https://kisi.pcz.pl/Robert_Nowicki/psk-d/Lab8.pdf>
- <https://packetlife.net>
- <https://packetlife.net/>
- <https://wiki.wireshark.org/gollum/search?q=radius>
- <https://packetlife.net/captures/protocol/eapol/>
- <https://packetlife.net/captures/category/cisco-proprietary/>
- <https://packetlife.net/captures/category>
- <https://www.wireshark.org/docs/>
- <https://www.varonis.com/blog/how-to-use-wireshark/>
- <https://www.thefastcode.com/pl-pln/article/how-to-use-wireshark-to-capture-filter-and-inspect-packets>
- <https://www.techwalla.com/articles/how-to-get-images-from-wireshark>
- <https://www.howtogeek.com/104278/how-to-use-wireshark-to-capture-filter-and-inspect-packets/>
- <https://gaia.cs.umass.edu/kurose_ross/wireshark.php>
- <https://www.wireshark.org/#learnWS>
- <https://bugs.wireshark.org/bugzilla/attachment.cgi?id=11612>
- <https://packetlife.net/captures/>
- <https://www.wireshark.org/docs/wsug_html_chunked/>
- <https://gitlab.com/wireshark/wireshark/-/wikis/CaptureFilters>

### Kryptografia

- <https://pl.wikipedia.org/wiki/ASCII>
- <https://en.wikipedia.org/wiki/Base64>
- <https://10015.io/tools/md5-encrypt-decrypt>
- <https://niebezpiecznik.pl/post/donald-tusk-kod-blokady-telefonu/>
- <https://www.sttmedia.com/characterfrequency-polish>
- <https://pl.wikipedia.org/wiki/Mikrokropka>
- <https://www.rapidtables.com/convert/number/ascii-to-binary.html>
- <https://www.asciitable.com/>
- <https://pl.wikipedia.org/wiki/Alan_Turing>
- <https://www.passwordmonster.com/>
- <https://ipsec.pl/key-whitening-des-x.html>
- <https://tls12.xargs.org/>
- <https://www.base64decode.org/>
- <https://md5decrypt.net/en/Xor/>
- <https://www.rapidtables.com/convert/number/hex-to-ascii.html>
- <https://www.dcode.fr/rail-fence-cipher>
- <https://rot13.com/>
- <https://cryptii.com/pipes/caesar-cipher>

### Firewalle i VPN

- <https://www.pfsense.org/download/>
- <https://www.apachefriends.org/pl/download.html>
- <https://www.torproject.org/dist/torbrowser/13.0.5/tor-browser-windows-x86_64-portable-13.0.5.exe>
- <https://www.whatismyip.com>
- <https://www.whatismyip.com/>
- <https://www.vpnbook.com>
- <https://www.vpnbook.com/>
- <https://openvpn.net>
- <https://openvpn.net/>
- <https://marvel-b1-cdn.bc0a.com/f00000000216283/www.fortinet.com/content/dam/fortinet/images/diagrams/gartner-network-firewalls-mq-thumb.png>
- <https://www.wireguard.com/>
- <https://cdn.networklessons.com/wp-content/uploads/2015/08/ipsec-framework-protocols.png>
- <https://www.twingate.com/static/8690c1d6814e87231a0902b9e5e46a76/d00b9/ipsec-mode-diagram.webp>
- <https://cdn.networklessons.com/wp-content/uploads/2015/08/ipsec-ah-transport-tunnel-mode-headers.png>
- <https://networklessons.com/cisco/ccie-routing-switching/ipsec-internet-protocol-security>
- <https://www.greyson.com/wp-content/uploads/2020/03/remote-access-vpn-1.png>
- <https://resilia.pl/wp-content/uploads/2021/02/Co-to-jest-Dark-Web-Deep-Web-Surface-Web.jpg>
- <https://www.torproject.org/download/>
- <https://check.torproject.org/>

### Monitoring i IDS/IPS

- <https://github.com/librenms/packer-builds/releases/tag/23.11.0>
- <https://rules.emergingthreats.net/open/suricata-5.0/emerging.rules.tar.gz>
- <https://nmap.org/download.html>
- <https://www.auvik.com/franklyit/blog/difference-between-snmp-v2-v3/>
- <https://www.pythonstudio.us/system-administration/introduction-to-snmp.html>
- <https://ipwithease.com/netflow-v5-vs-v9/>
- <https://upload.wikimedia.org/wikipedia/commons/9/9e/NetFlow_Architecture_2012.png>
- <https://www.solarwinds.com/network-performance-monitor/use-cases/deep-packet-inspection>
- <https://www.manageengine.com/products/netflow/>
- <https://www.paessler.com/packet_capture>
- <https://www.liveaction.com/products/omnipeek/>
- <https://paginas.fe.up.pt/~mgi98020/pgr/writing_snort_rules.htm#rule_actions>
- <https://docs.suricata.io/en/suricata-6.0.0/rules/intro.html>
- <https://docs.suricata.io/en/suricata-6.0.0/rules/>
- <https://www.digitalocean.com/community/tutorials/understanding-suricata-signatures>
- <https://github.com/Truvis/Suricata_Threat-Hunting-Rules>
- <https://coralogix.com/blog/writing-effective-suricata-rules-for-the-sta/>
- <http://snorpy.cyb3rs3c.net/>
- <https://hackcontrol.org/OSINT/IP_addres.html>
- <https://rules.emergingthreats.net/>
- <https://nmap.org/>
- <https://who.is/>
- <https://www.ipvoid.com/ip-blacklist-check/>

### Pozostałe zasoby

- <https://www.netacad.com/courses/packet-tracer>
- <https://www.youtube.com/watch?v=w0lyx7fqrpA>
- <https://www.imperva.com/blog/wp-content/uploads/sites/9/2021/09/2021-WaaP-GMQ-hp1.jpg>
- <https://www.youtube.com/watch?v=TK0TTOAR--U>
- <https://jumpcloud.com//wp-content/uploads/2022/05/802.1x-Authentication.png>
- <https://www.gns3.com/software>
- <https://sieci.infopl.info/>
- <https://miroslawzelent.pl/nauka/the-slight-edge-jeff-olson/>
- <http://oprogramowaniu.pl/czym-jest-enkapsulacja/>
- <https://en.wikipedia.org/wiki/Logical_link_control>
- <https://pasja-informatyki.pl/sieci-komputerowe/uzgadnianie-trojetapowe/>
- <https://dfirdiva.com/>
- <https://github.com/rod-trent/MustLearnKQL>
- <https://rodtrent.substack.com/p/must-learn-kql-part-1-tools-and-resources>
- <https://www.linkedin.com/company/nastykusieci/>
- <https://helpdeskgeek.com/help-desk/6-ways-to-fix-virtualbox-result-code-e_fail-0x80004005-error-in-windows/>
- <https://www.cnblogs.com/geeklove01/p/9735047.html>
- <https://www.anandsoft.com/blog/?p=553>
- <https://owl.wf/strona_www/quic-protokol-nowej-generacji/>
- <https://www.ijrte.org/wp-content/uploads/papers/v8i5/E6763018520.pdf>
- <https://getlabsdone.com/wp-content/uploads/2022/01/image-136-768x441.png.webp>
- <https://en.wikipedia.org/wiki/Internet>
- <https://en.wikipedia.org/wiki/Diameter_(protocol)>
- <https://www.microsoft.com/en-us/download/details.aspx?id=30653>
- <http://pdf995.com/>
- <https://192.168.1.253>
