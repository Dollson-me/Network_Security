# NS-08-LS1 — Configure SNMP

**Czas:** 15–25 min. **Środowisko:** Cisco Packet Tracer, router, switche, PC z MIB Browserem.

## Zadanie 1 — Agent

Otwórz topologię SNMP; odczytaj adresy `show ip interface brief` i `ipconfig`, sprawdź ping. Na R1 włącz SNMPv2 i community:

```text
enable
configure terminal
snmp-server community p@nd@ ro
snmp-server community ko@l@ rw
end
show running-config | include community
```

`ro` zezwala na odczyt, `rw` również na zmianę wspieranych obiektów. Przykładowe community są przeznaczone tylko do symulatora.

## Zadanie 2 — Manager / MIB Browser

Admin PC > Desktop > MIB Browser > Advanced. Address `192.168.10.1` (IP R1), port 161, Read Community `p@nd@`, Write Community `ko@l@`. Demonstracyjny interfejs Packet Tracera wskazuje SNMP version 3 pomimo konfiguracji community SNMPv2; w rzeczywistym środowisku dobierz spójną wersję (v2c dla community, v3 z użytkownikiem i odpowiednim auth/priv). Rozwiń `router_std MIBs > iso > org > dod > internet > mgmt > mib-2 > system > sysName`. Wybierz Get i Go; OID `1.3.6.1.2.1.1.5.0`, wynik to hostname. Wybierz Set, Data Type `OctetString`, Value `R1GW`, OK i Go. Otwórz CLI R1 i potwierdź prompt `R1GW>`. Aby zarządzać innym switchem, wpisz jego IP. Nie stosuj publicznych community na produkcji.

## Powiązane zagadnienia

- [Network Monitoring](../08-monitoring/index.md)
- [Indeks laboratoriów](index.md)
