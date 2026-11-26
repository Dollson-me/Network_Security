# ARP, MAC spoofing i ARP poisoning

ARP (Address Resolution Protocol) mapuje adres IPv4 na MAC w lokalnym segmencie. Host wysyła ARP Request (opcode 1) i odbiera ARP Reply (opcode 2), następnie zapisuje powiązanie w cache. Gratuitous ARP jest niezamówionym ogłoszeniem własnego adresu IP/MAC, np. po zmianie urządzenia lub przejęciu VIP. ARP nie zapewnia wbudowanego uwierzytelniania odpowiedzi. ARP poisoning wprowadza fałszywe powiązania IP–MAC; skutkiem może być on-path/MITM, modyfikacja lub podsłuchiwanie danych, podszywanie się i DoS. Szyfrowanie nie zapobiega samemu poisoningowi, ale może chronić zawartość komunikacji.

```bash
arp -a
arp -n
```

Windows (administrator): `arp -d` usuwa wpisy z cache zależnie od parametrów; `arp -d *` usuwa wszystkie dynamiczne wpisy. W Wiresharku filtr `arp` pozwala obserwować nieoczekiwane odpowiedzi, powtarzające się MAC dla różnych IP oraz zmiany powiązań. Ochrona: monitoring ARP, statyczne wpisy dla wybranych zasobów, segmentacja, port security, DHCP snooping i DAI (Dynamic ARP Inspection), który sprawdza powiązania na niezaufanych portach względem zaufanej bazy. Używaj szyfrowanych protokołów.

[← Dział Network Attacks & Mitigation](index.md)
