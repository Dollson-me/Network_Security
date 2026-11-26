# NS-02-LS1 — Configure & Verify AAA

**Czas:** 60–90 min. **Środowisko:** Cisco Packet Tracer 7.2.2 lub późniejszy, `NS-02-L1.pkt`. Hasła poniżej są fikcyjnymi wartościami laboratoryjnymi, nie używaj ich w produkcji.

## Zadanie 1 — Weryfikacja łączności i SSH

1. Otwórz Packet Tracer, `File > Open`, wybierz `NS-02-L1.pkt`. Nie zmieniaj istniejącej adresacji. Dwuklik pliku może nie działać w niektórych wersjach.
2. Na S1, S2, S3 i R1 wykonaj `show ip interface brief`; na PC w `Desktop > Command Prompt` wykonaj `ipconfig`. Z PC1 pinguj pozostałe PC, adresy zarządzania switchy i router. Oczekiwane: wszystkie osiągalne.
3. Na S1 utwórz lokalne konto awaryjne `localadmin` z hasłem `letmein`, włącz maskowanie haseł, ustaw domenę `cyber.local`, wygeneruj RSA 1024 (historyczny wymóg symulatora). Nie konfiguruj jeszcze VTY.

```text
enable
configure terminal
username localadmin password letmein
service password-encryption
ip domain-name cyber.local
crypto key generate rsa
```

Na pytanie `How many bits in the modulus [512]` odpowiedz `1024`. Powtórz konfigurację na S2, S3, R1. `service password-encryption` nie jest silnym zabezpieczeniem haseł; w rzeczywistym IOS stosuj odpowiednie `secret` i nowsze klucze.

## Zadanie 2 — Serwer AAA

1. Kliknij serwer AAA, `Services > AAA`, wybierz On. Port RADIUS w symulatorze: 1645.
2. Dodaj client device dla każdego urządzenia: Client Name = hostname, Client IP = IP urządzenia, Server Type = RADIUS dla S1/S2/S3, TACACS+ dla R1; wspólny klucz `c!sc0`. Adres serwera: `10.3.0.150`. Odczytaj IP z wcześniej sprawdzonej topologii.
3. W User Setup dodaj konta i zatwierdź Add.

| Username | Password |
|---|---|
| ted | 1111 |
| robin | 2222 |
| lily | 3333 |
| marshall | 4444 |

## Zadanie 3 — AAA na urządzeniach

Na każdym switchu S1/S2/S3 wykonaj:

```text
enable
configure terminal
aaa new-model
radius-server host 10.3.0.150 key c!sc0
aaa authentication login default group radius local
aaa authentication enable default group radius local
end
```

Na R1 wykonaj:

```text
enable
configure terminal
aaa new-model
tacacs-server host 10.3.0.150 key c!sc0
aaa authentication login default group tacacs+ local
aaa authentication enable default group tacacs+ local
end
```

`default` jest domyślną listą metod dla linii; `local` zapewnia zapasową metodę, gdy serwer nie odpowiada. Użycie nazwanej listy zamiast `default` wymagałoby przypisania do linii. Zostaw aktywną sesję konsolową przy zmianie metod logowania.

## Zadanie 4 — Weryfikacja

Na każdym urządzeniu sprawdź konfigurację i zapisz:

```text
show running-config
copy running-config startup-config
reload
```

Potwierdź domyślną nazwę pliku oraz restart. Po uruchomieniu zaloguj się na S1 jako ted, na S2 jako robin. Przyspiesz czas przyciskiem Fast Forward. Z PC1 połącz się SSH do R1 jako lily, z PC2 do S3 jako marshall. Przykład PC1:

```text
ssh -l lily 10.1.0.1
```

Możesz również użyć Desktop > Telnet/SSH Client. Sprawdź, że serwer AAA akceptuje poświadczenia. `show running-config` na S1 powinien zawierać AAA, `interface Vlan1` z `10.1.0.25 255.255.255.0`, bramę `10.1.0.1`, konfigurację RADIUS z `auth-port 1645`.

## Powiązane zagadnienia

- [Secure Management & Access](../02-access-control/index.md)
- [Indeks laboratoriów](index.md)
