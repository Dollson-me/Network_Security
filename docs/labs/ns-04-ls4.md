# NS-04-LS4 — Network Monitor

**Czas:** 10–15 min. **Środowisko:** odizolowana Windows 10 VM, `NM34_x64.exe`, `Suspicious.exe`.

1. Przenieś oba pliki do maszyny, odłącz od rzeczywistej sieci i zrób snapshot. Uruchom instalator Network Monitor 3.4. Jeżeli zgłasza błąd .NET, użyj [Microsoft .NET Framework 4.5](https://www.microsoft.com/en-us/download/details.aspx?id=30653).
2. Uruchom Network Monitor jako administrator. Start Page → Create: New capture tab → Start.
3. W izolacji uruchom demonstracyjny `Suspicious.exe` (nie wykonuj nieznanej binarki na hoście). Obserwuj ruch przez 60 sekund, zatrzymaj capture. W drzewie Network Conversations zidentyfikuj aplikację/proces i przypisane połączenia.
4. Zapisz nazwę procesu, adresy, porty, czas i protokół; porównaj z oczekiwanym zachowaniem systemu. Wróć do snapshotu.

Wynik: proces `Suspicious.exe` nawiązuje połączenie FTP z demonstracyjną nazwą użytkownika `demo` i hasłem `password`, widocznymi w Frame Summary. Jest to przykład identyfikacji procesu oraz ryzyka nieszyfrowanego FTP. Pełnych pakietów nie odtwarzano bez capture.

## Powiązane zagadnienia

- [Network Traffic Analysis](../04-traffic-analysis/index.md)
- [Indeks laboratoriów](index.md)
