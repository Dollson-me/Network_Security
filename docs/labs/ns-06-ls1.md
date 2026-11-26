# NS-06-LS1 — Pass or Block

**Czas:** 10–20 min. **Cel:** ustalenie decyzji firewalla według kolejności reguł.

## Polityka

| Nr | Source | Destination | Port | Action |
|---|---|---|---|---|
| 1 | Any | 192.168.8.50 | 80 | Accept |
| 2 | 192.168.7.1 | 192.168.8.1 | 80/443 | Accept |
| 3 | 192.168.7.1 | Any | Any | Reject |
| 4 | 192.168.7.3 | 192.168.8.0/24 | Any | Accept |
| 5 | 192.168.7.8 | 192.168.8.0/24 | Any | Reject |
| 6 | 192.168.7.0/24 | 192.168.8.0/24 | 23 | Reject |
| 7 | 192.168.8.0/24 | 192.168.7.0/24 | 21 | Accept |
| 8 | 10.0.0.0/16 | 192.168.8.0/24 | Any | Reject |
| 9 | 10.0.10.5 | 192.168.8.1 | 443 | Accept |
| 10 | Any | Any | Any | Accept (błędna cleanup rule) |

## Rozwiązanie

Czytaj od reguły 1 w dół. Zaznacz pierwszą spełniającą jednocześnie source, destination i port. Przykładowo HTTP do 192.168.8.50 pasuje do 1; host 192.168.7.1 ma dostęp HTTP/HTTPS do 192.168.8.1 przez 2, ale inny ruch tego hosta, który nie pasuje do 1–2, jest odrzucany przez 3. Host 192.168.7.3 może korzystać z usług podsieci 192.168.8.0/24 przez 4; 192.168.7.8 jest blokowany przez 5, o ile nie pasuje wcześniej do 1. Telnet z pozostałych hostów 192.168.7.0/24 do 192.168.8.0/24 odrzuca 6.

- HTTPS z `10.0.10.5` do `192.168.8.1`: **Block**, reguła 8 przesłania regułę 9.
- HTTP z `135.112.45.182` do `192.168.8.1`: **Allow**, reguła 10 jest błędnie dopuszczająca. Prawidłowa polityka powinna mieć deny na końcu.

Pozostałe pytania i odpowiedzi:

- Problem reguł 8 i 9: reguła 9 jest przesłonięta przez 8; reguła 10 powinna być `Any Any Any Reject`.
- Telnet `192.168.8.126 → 192.168.7.2`: **Allow**, reguła 7 dotyczy portu 21, nie 23, a ostatnia dopuszcza wszystko.
- HTTP `192.168.150.1 → 192.168.8.50:80`: **Allow**, reguła 1.
- Telnet `192.168.7.45 → 192.168.8.19`: **Block**, reguła 6.
- SMTP `192.168.7.3 → 192.168.8.144`: **Allow**, reguła 4.


## Powiązane zagadnienia

- [Firewall Fundamentals](../06-firewalls/index.md)
- [Indeks laboratoriów](index.md)
