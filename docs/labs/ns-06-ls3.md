# NS-06-LS3 — pfSense Rule Configuration

**Czas:** 15–20 min. **Wymagania:** działające pfSense i Windows 10 z poprzedniego laba.

## Zadanie 1 — Środowisko

Sprawdź WAN (Bridged) i LAN (Internal Network) pfSense oraz Windows w tej samej sieci wewnętrznej. Uruchom oba systemy. `ipconfig` pokazuje adres i bramę Windows; ping do LAN pfSense ma się udać. Otwórz web GUI z Windows, używając `admin / pfsense` wyłącznie jeśli hasło jeszcze nie zmienione.

## Zadanie 2 — Polityka ICMP

1. `Interfaces > WAN`: na prywatnym WAN labu odznacz Block private networks and loopback addresses oraz Block bogon networks zgodnie z konfiguracją środowiska; Save / Apply Changes. Na publicznym WAN nie rób tego bez uzasadnienia.
2. `Firewall > Rules > LAN` → Add. Action Block, IPv4, ICMP, ICMP subtype Any, Source Any, Destination Single host `8.8.8.8`, Log packets. Save / Apply Changes. Reguła ma znajdować się nad ogólnym pass dla LAN.
3. Z Windows wykonaj `ping 8.8.8.8`. Oczekiwane `Request timed out`, 100% utraty.
4. Dodaj nową regułę o identycznych polach, lecz akcji Pass. Nie edytuj istniejącego bloku. Przeciągnij Pass powyżej Block, Save / Apply Changes.
5. Powtórz `ping 8.8.8.8`: odpowiedzi przychodzą, ponieważ wcześniejszy Pass wygrywa.
6. Przeciągnij Block nad Pass, zapisz i zastosuj. Sprawdź efekt pingiem i logami. W razie utrzymujących się stanów ICMP poczekaj na ich wygaśnięcie. Usuń reguły demonstracyjne po zakończeniu.

## Powiązane zagadnienia

- [Firewall Fundamentals](../06-firewalls/index.md)
- [Indeks laboratoriów](index.md)
