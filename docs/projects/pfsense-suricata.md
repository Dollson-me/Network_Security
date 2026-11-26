# Final Project — pfSense, NAT i Suricata

## Topologia i adresacja

| Urządzenie | IP | Rola |
|---|---|---|
| pfSense LAN | 172.16.77.1 | Brama LAN |
| pfSense WAN | 192.168.1.253 | Brama od strony testowej sieci zewnętrznej |
| Debian | 172.16.77.109 | Klient LAN |
| Ubuntu | 172.16.77.100 / 172.16.77.110 | Serwer Apache i SSH (testy końcowe: .110) |
| Kali/Linux | 192.168.1.33 | Host testowy WAN |

Wybierz adres Ubuntu zgodny z rzeczywistym interfejsem; do przekierowań użyj `.110`. Wszystkie testy wykonuj wyłącznie w prywatnym, kontrolowanym labie. WAN nie oznacza tu publicznego Internetu.

## Task 1 — Firewall i łączność

1. Z Debiana sprawdź bramę i serwer Ubuntu, następnie łączność zgodnie z polityką labu:

```bash
ping -c 4 172.16.77.1
ping -c 4 172.16.77.110
ping -c 4 4.2.2.2
ping -c 4 8.8.8.8
```

2. Z uprawnionego hosta otwórz `https://192.168.1.253`, zaloguj się do pfSense. Interfaces > WAN: odznacz Block private networks and loopback addresses wyłącznie dlatego, że WAN jest prywatny. Save, Apply Changes.
3. Firewall > Rules > LAN > Add (na górze). Action Block, Interface LAN, Address Family IPv4, Protocol ICMP, Source Any, Destination Single host `8.8.8.8`; zaznacz Log packets that are handled by this rule. Save, Apply Changes.
4. Z Debiana powtórz ping `4.2.2.2` i `8.8.8.8`. Pierwszy powinien przejść, drugi zostać odrzucony. Status > System Logs > Firewall: odszukaj zablokowany ICMP do 8.8.8.8. Jeśli poprzednie stany pozostają aktywne, sprawdź tablicę stanów i poczekaj na zakończenie sesji.

## Task 2 — Apache, SSH i NAT

Na Ubuntu sprawdź usługi:

```bash
sudo systemctl status ssh
sudo systemctl status apache2
```

Jeżeli brak pakietów, na jednorazowej VM zainstaluj je z zaufanego repozytorium i uruchom:

```bash
sudo apt update
sudo apt install openssh-server apache2
sudo systemctl enable --now ssh apache2
```

Z hosta WAN próba otwarcia prywatnego serwera `172.16.77.110` początkowo nie działa, ponieważ brakuje trasy/zezwolenia/przekierowania. Z Debiana w LAN sprawdź:

```bash
ping -c 4 172.16.77.110
wget -qO- http://172.16.77.110/
ssh ubuntu@172.16.77.110 -p 22
```

W przypadku `Permission denied` sprawdź nazwę konta, hasło lub klucz, a nie samo IP. Oczekiwany HTML domyślnej strony Apache i udane logowanie do Ubuntu.

Firewall > NAT > Port Forward > Add, utwórz dwie reguły:

| Pole | SSH | HTTP |
|---|---|---|
| Interface | WAN | WAN |
| Protocol | TCP | TCP |
| Destination | WAN address | WAN address |
| Destination port | 22 | 80 |
| Redirect target IP | 172.16.77.110 | 172.16.77.110 |
| Redirect target port | 22 | 80 |
| Filter rule association | Add associated filter rule | Add associated filter rule |

HTTP na porcie 80 w Apache wykorzystuje TCP. Wariant UDP nie zrealizuje tego testu. Save, Apply Changes, sprawdź Firewall > Rules > WAN. Z hosta laboratoryjnego WAN:

```bash
ssh ubuntu@192.168.1.253 -p 22
curl http://192.168.1.253/
```

Oczekiwane: dostęp do wewnętrznego Ubuntu przez adres WAN. Sprawdź konflikt portu GUI pfSense i ogranicz źródła reguł do uprawnionego hosta testowego. Po projekcie usuń reguły i wyłącz zbędne usługi.

## Task 3 — Suricata

Suricata spełnia wymaganie monitorowania i wykrywania podejrzanego ruchu; w trybie IPS może również blokować. System > Update: sprawdź wspieraną wersję i aktualizacje (projekt wykorzystywał CE 2.7.x). System > Package Manager > Available Packages > Suricata > Install > Confirm. Services > Suricata > Interfaces > Add, wybierz WAN i Enable, opis WAN, Save. Global Settings: skonfiguruj odpowiednie źródła reguł, np. Emerging Threats Open, ustaw parametry logowania i blokowania zgodnie z polityką, Save. Updates: pobierz reguły i zweryfikuj sukces. WAN Rules > custom.rules: skonfiguruj reguły wykrywające serię prób SSH i nietypowy wolumen ruchu HTTP; unikalne SID, komunikaty, kontrola liczby zdarzeń i przedziału czasu. Przykład bezpiecznej detekcji nowych prób połączenia, nie samego nieudanego logowania:

```text
alert tcp any any -> $HOME_NET 22 (msg:"LAB repeated SSH SYN"; flags:S; threshold:type both, track by_src, count 5, seconds 60; sid:9000001; rev:1;)
```

Takie reguły wymagają dopasowania HOME_NET do miejsca sensora oraz testu. Na zaszyfrowanym SSH sam SYN nie dowodzi brute force — koreluj z logami `journalctl -u ssh`. Wykorzystaj symulowane lub zarejestrowane zdarzenia powtarzanych prób i wzmożonego ruchu; narzędzia demonstracyjne omawiane przy projekcie to Ncrack i hping3. Nie kieruj testów DoS do cudzych lub produkcyjnych sieci. W Alerts wybierz WAN, sprawdź komunikaty, SID, IP i porty; w Blocks sprawdź działanie blokad (jeśli włączone), w Suppress ewentualne wyjątki. Porównaj stan przed i po, udokumentuj alerty i przywróć normalną konfigurację. Dokładne parametry reguł i polecenia ze wszystkich zrzutów testowych nie są potwierdzone; powyższa reguła jest własnym przykładem, nie zapisem oryginalnego testu.
