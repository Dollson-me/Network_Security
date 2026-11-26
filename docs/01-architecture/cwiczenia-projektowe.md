# Ćwiczenia projektowe

### Load balancer (5–10 min)

W diagrams.net zaprojektuj centrum danych, którego jeden web server zwalnia w godzinach szczytu. Dodaj drugi web server i umieść load balancer przed nimi. Połącz klientów WAN z balancerem przez firewall; przewidź kontrolę stanu backendów. Wynik: oba serwery obsługują klientów, a ruch może być przeniesiony przy awarii.

### Secure Network Design (10–20 min)

Zaprojektuj dwa routery, jeden switch, dwa firewalle, DMZ, segmentację LAN na serwery i stacje robocze, ACL w odpowiednim miejscu, trzy serwery WWW HA, bazę danych i kontroler domeny. Umieść publiczne usługi w DMZ i ogranicz dostęp do LAN do potrzebnych przepływów.

```mermaid
flowchart LR
 WAN --> FW1[Firewall zewnętrzny] --> R1[Router DMZ]
 R1 --> LB[Load balancer]
 LB --> W1[WWW 1]
 LB --> W2[WWW 2]
 LB --> W3[WWW 3]
 R1 --> FW2[Firewall wewnętrzny / ACL] --> R2[Router LAN] --> SW[Switch]
 SW --> DB[Baza danych]
 SW --> DC[Domain Controller]
 SW --> PC[Stacje robocze]
```

[Lab: Traffic Investigation](../labs/ns-01-ls1.md)

[← Dział Network Security Systems & Architecture](index.md)
