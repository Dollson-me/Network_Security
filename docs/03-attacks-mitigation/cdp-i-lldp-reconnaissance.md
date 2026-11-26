# CDP i LLDP reconnaissance

CDP (Cisco Discovery Protocol) i LLDP (Link Layer Discovery Protocol, IEEE 802.1AB) przekazują informacje o sąsiadach warstwy 2, np. nazwie, porcie, urządzeniu i adresie zarządzającym. CDP jest technologią Cisco, LLDP standardem wieloproducentowym. Niepotrzebna ekspozycja pomaga rozpoznaniu topologii. Zalecenie: wyłącz discovery na portach końcowych, pozostaw na zaufanych łączach tylko jeśli potrzebne. Narzędzia omawiane: cdp/IRPAS, Yersinia, Wireshark. Capture `LLDP_and_CDP.cap` umożliwia analizę bez generowania ataku.

```text
show cdp neighbors
show cdp neighbors detail
show cdp interface
interface range fastEthernet 0/1-24
 no cdp enable
exit
```

Globalne `no cdp run` wyłącza CDP; `no lldp transmit` i `no lldp receive` ograniczają LLDP per port, zależnie od IOS.

[← Dział Network Attacks & Mitigation](index.md)
