# NS-06-LS4 — Port Forwarding

**Czas:** 15–20 min. **Środowisko:** pfSense, Windows 10, XAMPP, host po stronie WAN.

## Zadanie 1 — XAMPP

1. Pobierz [XAMPP](https://www.apachefriends.org/pl/download.html), uruchom instalator w Windows, wybierz Apache i FileZilla (potrzebny w późniejszym labie). Uruchom XAMPP Control Panel i kliknij Start przy Apache.
2. Sprawdź porty w panelu. Jeśli port 80 jest zajęty, skonfiguruj Apache na 8080 w `httpd.conf` (`Listen` oraz odpowiedni `ServerName`), zapisz i uruchom ponownie. Przejdź do `http://localhost:8080` i potwierdź stronę Apache/XAMPP.
3. Ustal IP Windows (`ipconfig`), np. `192.168.1.100`, i sprawdź osiągalność z LAN.

## Zadanie 2 — NAT

Przykład konfiguracji wykorzystuje zewnętrzny port 10000 i wewnętrzny 8080. `Firewall > NAT > Port Forward > Add`:

| Pole | Wartość |
|---|---|
| Interface | WAN |
| Protocol | TCP |
| Source | WAN net (lub ograniczony host testowy) |
| Destination | WAN address |
| Destination port | 10000 |
| Redirect target IP | 192.168.1.100 (IP Windows) |
| Redirect target port | 8080 |
| Description | Webserver |
| Filter rule association | Add associated filter rule |

Save → Apply Changes. Sprawdź `Firewall > Rules > WAN`. Z hosta WAN otwórz `http://<WAN_IP>:10000`. Powinna wyświetlić się ta sama strona. Jeżeli nie: sprawdź IP, Apache, zaporę Windows, regułę WAN, kolejność i logi. Usuń przekierowanie po ćwiczeniu.

## Powiązane zagadnienia

- [Firewall Fundamentals](../06-firewalls/index.md)
- [Indeks laboratoriów](index.md)
