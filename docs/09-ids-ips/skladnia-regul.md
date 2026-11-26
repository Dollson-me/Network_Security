# Składnia reguł

Nagłówek: action, protocol, source IP, source port, kierunek, destination IP, destination port. Opcje w nawiasach oddzielone średnikami: `msg` tekst alertu, `flow` kierunek/stan sesji, `content` wzorzec, `app-layer-protocol` rozpoznany protokół, `sid` unikalny ID, `rev` rewizja, `classtype` typ, `threshold` ograniczenie częstości/warunek liczby zdarzeń zależnie od konfiguracji. `any` oznacza dowolną wartość, `!` negację, `->` kierunek, `<>` oba kierunki. `$HOME_NET` i `$EXTERNAL_NET` są zmiennymi sieci. `alert` generuje alarm; `drop` w IPS odrzuca ruch; `pass` pomija dopasowany ruch; `reject` może wysłać odpowiedź odmowy.

```text
alert tcp any any -> any ![80,8080] (msg:"SURICATA HTTP but not tcp port 80, 8080"; flow:to_server; app-layer-protocol:http; sid:2271001; rev:1;)
```

Reguła wykrywa rozpoznany HTTP na portach innych niż 80 i 8080. Nie blokuje sama w sobie (akcja alert). Custom rules umieść w odpowiedniej instancji WAN/LAN, nadaj unikalne SID, zapisz i przeładuj silnik; sprawdź alert, interfejs, timestamp, źródło, cel, protokół i SID.

[← Dział IPS & IDS Concepts](index.md)
