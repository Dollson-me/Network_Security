# Wireshark, przechwytywanie i analiza

Wireshark jest analizatorem protokołów pozwalającym przechwytywać i dekodować ramki oraz analizować pliki PCAP/PCAPNG. Capture filter jest stosowany przed zapisem pakietu (składnia libpcap/BPF); display filter działa na już przechwyconych pakietach, nie usuwa ich z pliku. Promiscuous mode pozwala odbierać ramki widoczne na interfejsie nieprzeznaczone dla jego MAC; nie daje automatycznie wglądu w cały ruch przełączanej sieci. Na Windows sterownik Npcap umożliwia przechwytywanie. Okna Wiresharka: packet list, packet details, packet bytes. Kolumny można konfigurować i sortować; `View > Time Display Format` wybiera sposób prezentacji czasu, w tym UTC. `Edit > Preferences > Appearance > Columns` pozwala tworzyć własne kolumny. `Apply as Filter` z pola protokołu tworzy filtr; `Prepare as Filter` przygotowuje go do edycji. `Follow > TCP Stream` rekonstruuje dane sesji.

Plik `ethers` mapuje MAC na lokalne nazwy, np. wpis `00:11:22:33:44:55 HOME`; lokalizacja w Windows: `%APPDATA%\Wireshark\ethers`. Włącz odpowiednie name resolution. Nie traktuj nazw rozwiązywanych przez DNS jako niepodważalnych dowodów tożsamości.

### Warstwy i PDU

OSI: 1 physical (bity), 2 data link (ramki, MAC, LLC), 3 network (pakiety, IP), 4 transport (segment TCP/datagram UDP), 5 session, 6 presentation, 7 application. TCP/IP: application (HTTP, FTP, DNS, RDP), transport (TCP/UDP), internet (IP), network access (MAC). PDU = Protocol Data Unit. Enkapsulacja dodaje informacje nagłówków przy schodzeniu w dół stosu, dekapsulacja usuwa je przy odbiorze. LLC (Logical Link Control) stanowi podwarstwę L2. TCP ustanawia połączenie SYN → SYN/ACK → ACK, śledzi numery sekwencyjne, potwierdzenia, retransmisje, okno; UDP nie ustanawia sesji w ten sposób.

### Filtry przechwytywania (BPF)

```text
tcp port http && host 10.0.2.15
host 192.168.0.205
port 53
```

### Filtry wyświetlania

```wireshark
ftp
arp
dns
tcp.port == 80
ip.addr == 192.168.0.205
!(tcp.stream eq 20)
arp.dst.proto_ipv4 == 192.168.0.205
arp.dst.proto_ipv4 == 192.168.0.205 && arp.opcode == 1
((arp.dst.proto_ipv4 == 192.168.0.205) && (arp.opcode == 1)) || ((arp.src.proto_ipv4 == 192.168.0.205) && (arp.opcode == 2))
((arp.dst.proto_ipv4 == 192.168.0.205) && (arp.opcode == 1)) || ((arp.src.proto_ipv4 == 192.168.0.205) && (arp.opcode == 2)) || ip.src == 192.168.0.179
((arp.dst.proto_ipv4 == 192.168.0.205) && (arp.opcode == 1)) || ((arp.src.proto_ipv4 == 192.168.0.205) && (arp.opcode == 2)) || ((ip.src == 192.168.0.179) && (ip.dst == 192.168.0.205))
(((arp.dst.proto_ipv4 == 192.168.0.205) && (arp.opcode == 1)) || ((arp.src.proto_ipv4 == 192.168.0.205) && (arp.opcode == 2)) || ((ip.src == 192.168.0.179) && (ip.dst == 192.168.0.205)) || ((ip.src == 192.168.0.205) && (ip.dst == 192.168.0.179))) && (tcp || arp)
(((arp.dst.proto_ipv4 == 192.168.0.205) && (arp.opcode == 1)) || ((arp.src.proto_ipv4 == 192.168.0.205) && (arp.opcode == 2)) || ((ip.src == 192.168.0.179) && (ip.dst == 192.168.0.205)) || ((ip.src == 192.168.0.205) && (ip.dst == 192.168.0.179))) && tcp
```

Pierwsze wyrażenia ARP ograniczają się do żądań/odpowiedzi dla jednego IP; kolejne dodają źródło, cel, a następnie komunikację dwukierunkową. Ostatnie ogranicza do TCP, więc ramki ARP nie zostaną wyświetlone. `&&`/`and`, `||`/`or`, `!`/`not` to operatory logiczne, nawiasy ustalają kolejność. `eq` oznacza równość, `ne` nierówność, `contains` wyszukiwanie zawartości.

[← Dział Network Traffic Analysis](index.md)
