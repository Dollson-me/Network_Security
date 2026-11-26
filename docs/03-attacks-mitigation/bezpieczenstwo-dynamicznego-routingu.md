# Bezpieczeństwo dynamicznego routingu

Fałszywe aktualizacje routingu mogą zmienić next-hop, przekierować lub odciąć ruch. RIP, OSPF i EIGRP wymagają odpowiedniej kontroli sąsiadów i aktualizacji. Uwierzytelnianie komunikatów, passive-interface, filtrowanie tras, segmentacja i monitoring zmian ograniczają zagrożenie. BCP38 (RFC 2827) dotyczy filtrowania spoofowanych źródłowych adresów IP na brzegu sieci. Przykładowe capture: `RIPv1_subnet_down.cap`, `OSPF_Down-Bit.cap`.

```text
interface serial 0/0/0
 ip ospf message-digest-key 1 md5 Panda
 ip ospf authentication message-digest
exit
show ip ospf neighbor
show ip route
```

MD5 to mechanizm historycznego laboratorium, a nie zalecany współczesny algorytm.

[← Dział Network Attacks & Mitigation](index.md)
