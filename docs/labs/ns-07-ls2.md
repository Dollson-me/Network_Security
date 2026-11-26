# NS-07-LS2 — Installing and Configuring the TOR Browser

**Czas:** 10–15 min. **Środowisko:** Windows 10 VM, NAT, Tor Browser.

1. Ustaw kartę Windows na NAT i dynamiczny IPv4; sprawdź `ipconfig`. Zanotuj adres publiczny przez [WhatIsMyIP](https://www.whatismyip.com/).
2. Pobierz Tor Browser z [Tor Project](https://www.torproject.org/download/). Uruchom instalator, wybierz język i katalog, zakończ kreator.
3. Uruchom Tor Browser. W `Connect to Tor` kliknij Connect, poczekaj na zestawienie obwodu. Nie konfiguruj exit relay. Użyj aktualizowanej wersji, historyczny instalator 13.0.5 nie jest zaleceniem aktualnej wersji.
4. Otwórz `https://check.torproject.org/` w Tor Browserze. Oczekiwany komunikat: przeglądarka używa Tor. Porównaj IP z adresem zanotowanym w pierwszym kroku. Sprawdź informacje o circuit dla strony, pamiętaj o ograniczeniach anonimowości.

## Powiązane zagadnienia

- [VPN Technologies](../07-vpn/index.md)
- [Indeks laboratoriów](index.md)
