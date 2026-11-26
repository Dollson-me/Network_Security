# CAM table overflow / MAC flooding

CAM (Content-Addressable Memory) przechowuje mapowanie MAC → port/VLAN. Zapełnienie tablicy wieloma adresami może powodować flooding nieznanego unicastu na porty danego VLAN-u (nie oznacza to, że każdy switch zamienia się w hub dla całego ruchu). Narzędzia demonstracyjne: macof z dsniff, Yersinia, Scapy/Python. Yersinia obejmuje STP, CDP, DTP, DHCP, HSRP, 802.1X, 802.1Q, ISL i VTP. Testy wyłącznie w odizolowanym środowisku.

[← Dział Network Attacks & Mitigation](index.md)
