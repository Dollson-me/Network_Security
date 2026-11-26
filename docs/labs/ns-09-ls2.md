# NS-09-LS2 — Anomaly Detection

**Czas:** 15–30 min. **Środowisko:** Windows 10 z XAMPP, pfSense z Suricata, Kali po stronie testowej.

## Zadanie 1 — Usługi i przekierowanie

1. Windows: XAMPP Control Panel → Start Apache i FileZilla. Sprawdź Apache na 8080/443, FileZilla na 21 i 14147 (administracja, nie przekierowuj tego portu). Ustal IP Windows, np. `192.168.1.100`.
2. pfSense: Firewall > NAT > Port Forward > Add. WAN, TCP, WAN address, destination 21, redirect target IP Windows, redirect port 21, powiązana reguła firewall. Save / Apply Changes. Ogranicz źródła do labu.

## Zadanie 2 — Detekcja niezgodności protokołu FTP

Services > Suricata > Interfaces > WAN > WAN Rules > custom.rules. Dodaj regułę wykrywającą ruch TCP do 20/21, w którym protokół aplikacyjny nie jest FTP. Reguła:

```text
alert tcp any any -> any [20,21] (msg:"SURICATA TCP port 21 but not FTP"; flow:to_server; app-layer-protocol:!ftp; sid:2271009; rev:1;)
```

Save. Status > Services → restart Suricata. Zweryfikuj, że reguła jest poprawnie wczytana. SID 2271009 identyfikuje regułę FTP.

## Zadanie 3 — Test FTP

Z konsoli pfSense sprawdź ping do Kali. Z Kali połącz się klientem Telnet z własnym laboratoryjnym WAN, w przykładzie `10.1.20.3`:

```bash
telnet 10.1.20.3 21
```

W sesji wpisz `HELP` trzy razy, obserwuj odpowiedź FileZilla (220 banner, 214 lista komend). Zamknij `QUIT`. W Services > Suricata > Alerts wybierz WAN i odszukaj custom alert. Uwaga: HELP jest legalną komendą FTP; sam jej trzykrotny zapis nie gwarantuje alertu nie-FTP. Jeśli silnik klasyfikuje prawidłowy FTP, wykorzystaj kontrolowany ruch nie-FTP i sprawdź rzeczywiste zachowanie zamiast deklarować sukces bez dowodu.

## Zadanie 4 — Detekcja HTTP na nietypowych portach

Services > Suricata > Interfaces > Add → LAN, Enable, Save. LAN Rules > custom.rules:

```text
alert tcp any any -> any ![80,8080] (msg:"SURICATA HTTP but not tcp port 80, 8080"; flow:to_server; app-layer-protocol:http; sid:2271001; rev:1;)
```

Save, Status > Services, restart. W terminalu Kali uruchom serwer HTTP na porcie 5555 (wyłącznie w katalogu z fikcyjnymi plikami testowymi):

```bash
# Historyczny Python 2:
python -m SimpleHTTPServer 5555
# Python 3:
python3 -m http.server 5555
```

W Windows otwórz `http://<IP_Kali>:5555`, np. `http://10.1.20.3:5555` jeśli jest to adres Kali (sprawdź `ip addr`). Zobaczysz listing katalogu. W Alerts wybierz LAN i odszukaj SID 2271001. Upewnij się, że HTTP na 80/8080 nie dopasowuje się do tej reguły. Usuń zbędne NAT i reguły demonstracyjne.

## Powiązane zagadnienia

- [IPS & IDS Concepts](../09-ids-ips/index.md)
- [Indeks laboratoriów](index.md)
