# NS-04-LS2 — Advanced Analysis

**Czas:** 25–30 min. **Środowisko:** Windows 10, Wireshark, `Advanced Analysis.pcap`.

## Zadanie 1 — Capture filter

1. Uruchom Wireshark, `Capture > Options` (Ctrl+K). Wybierz Ethernet. Ustal IP VM przez `ipconfig`.
2. Wpisz filtr przechwytywania `tcp port http && host 10.0.2.15` (zmień IP, jeśli VM ma inne). Rozpocznij capture.
3. Otwórz `http://pdf995.com/` w przeglądarce. Oczekiwane: tylko TCP/80 z udziałem VM. Jeżeli strona przekieruje na HTTPS, do testu użyj lokalnego serwera HTTP.

## Zadanie 2 — Kolumny i filtry

1. W `Edit > Preferences > Appearance > Columns` ustaw Time na UTC. Dodaj kolumnę `TCP Port`, type `Custom`, field `tcp.port`. Zatwierdź.
2. Zatrzymaj przechwytywanie, usuń capture filter i uruchom nowe, aby widzieć także DNS.
3. Wybierz odpowiedź DNS, rozwiń Domain Name System, kliknij prawym na `Answer RRs`, wybierz `Apply as Filter > Selected`. Zaobserwuj, że Wireshark wstawia warunek dopasowany do pola. Wyczyść display filter.

## Zadanie 3 — Analiza pliku

Przenieś `Advanced Analysis.pcap` do VM (np. przez Guest Additions) i otwórz `File > Open`.

1. `Statistics > Protocol Hierarchy`: ustal odsetek ruchu HTTP. Odpowiedź: **2,1%**.
2. `Statistics > Conversations > IPv4`: posortuj po Duration, aby ustalić najdłuższą rozmowę i liczbę pakietów. Odpowiedź: `192.117.235.237` i `10.21.0.144`, **96 pakietów**.
3. Kliknij tę parę prawym przyciskiem, `Apply as Filter > Selected > A ↔ B`. Przejrzyj pakiety: protokół to **DNS**. Wyczyść filtr.
4. `Statistics > Endpoints > UDP`: ustal IP korzystające z portu 53.

**Odpowiedź:** `103.86.96.100` i `192.117.235.237` używają UDP/53. Dane statystyczne należy odczytać z konkretnego pliku; sam port nie stanowi dowodu, że cała komunikacja jest DNS.

## Powiązane zagadnienia

- [Network Traffic Analysis](../04-traffic-analysis/index.md)
- [Indeks laboratoriów](index.md)
