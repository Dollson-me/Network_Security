# NS-07-LS3 — OpenVPN Configuration

**Czas:** 10–20 min. **Środowisko:** Kali Linux, OpenVPN, VPNBook (przykładowy operator).

## Zadanie 1 — Profil

Sprawdź IP publiczne w `https://whatismyip.com/`. Na `https://www.vpnbook.com/` odszukaj OpenVPN, pobierz archiwum US1 i odczytaj bieżące demonstracyjne dane logowania. Nie zakładaj, że historyczna usługa lub profil są nadal dostępne; do rzeczywistych danych korzystaj z zaufanego VPN.

## Zadanie 2 — Zestawienie tunelu

```bash
cd ~/Downloads
ls
unzip VPNBook.com-OpenVPN-US1.zip
ls
sudo openvpn --config vpnbook-us1-tcp443.ovpn
```

Archiwum zawierało warianty `vpnbook-us1-tcp80.ovpn`, `vpnbook-us1-tcp443.ovpn`, `vpnbook-us1-udp53.ovpn`, `vpnbook-us1-udp25000.ovpn`. Podaj aktualny username/password z usługi, poczekaj na `Initialization Sequence Completed`. Nie zamykaj terminala podczas testu.

Ponownie sprawdź adres publiczny w przeglądarce; powinien zmienić się na adres wyjścia VPN. Sprawdź `ip addr`, `ip route` i obecność tunelu. Zakończ Ctrl+C; potwierdź przywrócenie trasy i adresu publicznego.

## Powiązane zagadnienia

- [VPN Technologies](../07-vpn/index.md)
- [Indeks laboratoriów](index.md)
