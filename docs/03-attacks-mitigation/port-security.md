# Port security

Ogranicza liczbę i zestaw źródłowych MAC akceptowanych na porcie. Adresy secure mogą być statyczne, dynamiczne lub sticky (wyuczone i umieszczone w running-config). Tryby violation: protect odrzuca nieznane ramki; restrict odrzuca i zwiększa licznik naruszeń oraz może generować log; shutdown przełącza port w err-disabled. Zapis konfiguracji utrwala sticky MAC. Wyłącz nieużywane porty. Monitoruj licznik violation i nie traktuj port security jako pełnego zastępstwa 802.1X/DAI.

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

[← Dział Network Attacks & Mitigation](index.md)
