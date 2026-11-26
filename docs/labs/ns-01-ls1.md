# NS-01-LS1 — Traffic Investigation

**Czas:** 25–30 min. **Środowisko:** Wireshark, przeglądarka, diagrams.net, `Attack.pcapng`. Wymagana znajomość filtrowania i podstaw sieci.

## Zadanie 1 — Locate the Attacker

1. Otwórz `Attack.pcapng` przez `File > Open`. Obejrzyj rozmowy TCP i zastosuj filtr `ftp`. Zidentyfikuj protokół atakowany oraz numer pierwszego pakietu ataku. Kliknij pakiet prawym przyciskiem, `Follow > TCP Stream`.
2. Odszukaj nazwę konta, na które wykonywano próby logowania. Zapisz numer pakietu potwierdzającego żądanie hasła.
3. Wskaż adres źródłowy inicjatora poleceń FTP. Porównaj kierunki Request/Response.
4. Sprawdź, czy serwer zwrócił komunikat udanego logowania (np. 230), a nie jedynie żądanie hasła i odmowy.

```wireshark
ftp
ftp.response.code == 331
ftp.response.code == 230
```

### Odpowiedzi

| Pytanie | Wynik analizy |
|---|---|
| Protokół | FTP |
| Początek ataku | Pakiet 148 |
| Konto | `janed` |
| Pierwszy pakiet żądający hasła tego konta | 254 |
| Źródło ataku | `212.179.252.98` |
| Czy logowanie się powiodło? | Nie znaleziono pakietu wskazującego udane logowanie. |

## Zadanie 2 — Secure the Architecture

Utwórz diagram w diagrams.net, umieszczając IPS między WAN a serwerem FTP. IPS ma wykrywać dużą liczbę nieudanych prób i umożliwiać czasowe lub trwałe zablokowanie źródła, zgodnie z polityką. Jako dodatkowe zabezpieczenie wskaż MFA dla usług, które ją obsługują. Zamiast publicznego nieszyfrowanego FTP stosuj bezpieczny transfer.

```mermaid
flowchart TD
 C[Client] --> W[WAN] --> I[IPS] --> F[FTP server]
```

## Powiązane zagadnienia

- [Network Security Systems & Architecture](../01-architecture/index.md)
- [Indeks laboratoriów](index.md)
