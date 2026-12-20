# Final Project — pfSense, NAT i Suricata

## Polecenie

Task 1: Blocking Unwanted Traffic

A primary complaint of GoodCorp's HR is that some emplovees spend time with apps they should not use. For example, an employee was caught several times playing online games when he should have been placing orders on supplier websites. The HR manager has requested that you block the games and get the employee to focus more on his job.
You know HTTP is important for GoodCorp's business and should be accessible. Web traffic is your company's most common communication with its customers and suppliers. It definitely should not be blocked. For this project, the IMP protocol is used for gaming.

Tip: In real life, port numbers, destination addresses, and source addresses can be different, but the concept of blocking one traffic type (or destination) while allowing others is the same. Therefore, you only need to create a firewall rule that disables traffic other than
HTTP in this project.

These are the steps you need to follow:
1. On your Debian VM, test that traffic is allowed.
- a. Use a terminal to run pings to different LAN addresses (the VMs).
- b. Test ping 4.2.2.2
- c. Test ping 8.8.8.8
2. On the pfSense management webpage, configure the WAN interface, allowing traffic (deselect the block) for private networks and loopback addresses.
3. For the LAN interface, create a firewall rule blocking traffic not allowed for a specific destination.
- a. Use 8.8.8.8 as the destination to be blocked for IMP.
- b. Another request: Set pfSense to log packets that match the rule.
4. Ping both WAN addresses again.


Task 2: Quick Solution for Remote Access

During the COVID-19 outbreak, some services needed to be performed remotely. An employee requires access to systems running on the web server at the HQ office and the ability to manage the web server that runs on the Ubuntu VM via SSH.
The warehouse manager requested VPN access for the employees. Still, while the firewall is not licensed and configured to work as needed, he wants the employee to have temporary access via other means. He asks you to make the web server and SSH service available for connection from remote networks, and you need to come up with a logical solution for the issue. What would that solution be?

Tip: Think about a solution to forward traffic from the WAN to the LAN web server. Remember that you will need to ensure the web server and SSH service (on the Ubuntu VM) are functioning.

1. Test access to your web server from the host machine. What is the issue in accessing the web server from your host machine?
2. Test access to the web server from the Debian VM to verify its functionality.
3. Test access to the SSH service from the Debian VM to verify its functionality. Use the Ubuntu user credentials username: Ubuntu, password: ubuntu123
4. In pfSense, create a NAT port forwarding rule to translate your external requests (SSH and HTTP) to internal addresses.
Note: Set the NAT rule to automatically create a firewall rule on the WAN port to authorize the traffic. Test access to vour web server from your physical host by accessing the website.

Task 3: The All-Seeing Eye 

The company's CISO decided to implement a detection and prevention system against potential known network attacks. She put you in charge of the implementation. You were asked to set up a mechanism capable of detecting DoS and Brute-force attacks and verifying that they function correctly.
Tip: Search for a service compatible with pfSense that can provide the requirements specified by the CISO.

Questions and tasks:
1. Which service can provide a solution to the CISO's requirements?
2. Check pfSense's current version and update it if it is below 2.4.5. (already done it)
3. Install the Suricata package required to accomplish the detection and prevention tasks. (Also I’ve done it)
4. Configure custom rules to detect abnormal traffic received by the WAN interface.

Use the following rules:

- alert tcp any any -> any 22 (msg: "SSH Brute-Force Detected"; flags: S+; threshold: type both, track by_sc, count 5, seconds 30; sid:5551; rev: 1;)
- alert tcp any any -> any 80 (msg: "HTTP DoS Detected"; flags: S; threshold: type both, track by_dst, count 500, seconds 5; classtype:misc-activity; sid:5;)

5. Start the Kali Linux machine, execute the following command for 30 seconds, and then press Ctri+C to stop: ncrack -p 22 --user ubuntu -P /usr/share/wordlists/rockyou.txt [pfsense WAN address]
Note: The command will run a Brute-force attack, explained in detail in later courses. Press Ctr/+C to stop the attack.

When the attack ends, run the following command for 30 seconds and then press CtrI+C to stop: hping3 -S - flood -V -p 80 [pfsense WAN address]
Note: The command will run a DoS attack. Press Ctri+C to stop the attack.

6. What evidence can you provide to show that everything works as expected and that the attacks were detected?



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
