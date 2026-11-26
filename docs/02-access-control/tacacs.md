# TACACS+

Terminal Access Controller Access-Control System Plus: protokół używany przede wszystkim do administracji urządzeniami, TCP 49. Historyczny TACACS został opracowany w latach 80. przez BBN, Cisco rozwinęło XTACACS i TACACS+; wersje nie są wzajemnie kompatybilne. TACACS+ rozdziela trzy funkcje AAA, obsługuje autoryzację i rejestrowanie komend, chroni treść pakietu (nie nagłówek) mechanizmem opartym na współdzielonym sekrecie.

| Cecha | RADIUS | TACACS+ |
|---|---|---|
| Transport | UDP | TCP |
| AAA | Authentication + authorization połączone | Trzy osobne funkcje |
| Ochrona danych | Ukrywanie hasła, nie całego pakietu | Ochrona treści pakietu |
| Autoryzacja poleceń | Nie jest standardowym mechanizmem per-command | Tak |
| Typowe zastosowanie | Dostęp do sieci | Zarządzanie urządzeniami |

### Cisco IOS — konfiguracja

```text
configure terminal
aaa new-model
radius-server host 10.0.0.1 key Zebra1
aaa authentication login default group radius local
aaa authentication enable default group radius local
```

`aaa new-model` uruchamia AAA globalnie. `radius-server host` ustala serwer i sekret, `aaa authentication login` określa listę metod logowania, `aaa authentication enable` listę dla privileged EXEC. Składnia jest historyczna i zależy od IOS. Alternatywa TACACS+ znajduje się w [labie AAA](../labs/ns-02-ls1.md).

[← Dział Secure Management & Access](index.md)
