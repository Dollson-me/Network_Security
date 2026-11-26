# DHCP attacks / DHCP snooping

DHCP automatycznie przydziela IP, maskę, bramę, DNS i czas dzierżawy; DHCPv4 wykorzystuje UDP 67/68. DORA: Discover, Offer, Request, Acknowledge. Starvation zużywa pulę adresów przez nadmiar żądań, rogue DHCP rozdaje fałszywe ustawienia (np. złośliwą bramę). DHCP snooping oznacza porty trusted (do prawdziwego serwera/uplinku) i untrusted (do hostów); filtruje odpowiedzi serwerowe z niezaufanych portów, ogranicza tempo, buduje binding table IP/MAC/VLAN/port/lease. DAI i IP Source Guard mogą korzystać z tej bazy.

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

Nazwy interfejsów oraz limit w tym bloku są przykładowe, nie należy wklejać nawiasów dosłownie. [Layer 2 Mitigation](../labs/ns-03-ls1.md) • [Layer 3 Mitigation](../labs/ns-03-ls2.md).

[← Dział Network Attacks & Mitigation](index.md)
