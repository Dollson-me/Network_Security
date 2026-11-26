# Adresacja, VLAN i ACL

Subnetting to podział puli adresów na mniejsze podsieci. Ułatwia dystrybucję polityk bezpieczeństwa i ogranicza domeny rozgłoszeniowe. Klasy historyczne IPv4: A, B, C (unicast), D (multicast), E (zarezerwowane/eksperymentalne). CIDR zastępuje klasy prefiksem o zmiennej długości; blok ma liczbę adresów będącą potęgą 2. Przykład podziału 192.168.1.0/24 na bloki /27: 192.168.1.0/27, 192.168.1.32/27, 192.168.1.64/27; każdy blok ma 32 adresy, zwykle 30 dla hostów.

VLAN (Virtual Local Area Network) jest logiczną domeną rozgłoszeniową niezależną od fizycznego rozmieszczenia hostów. Port access przypisuje host do VLAN; trunk przenosi wiele VLAN-ów. 802.1Q dodaje tag zawierający TPID (Tag Protocol Identifier, zwykle 0x8100) i TCI (Tag Control Information: PCP, DEI, VLAN ID). Native VLAN jest zwykle przesyłany bez tagu. Domyślny VLAN 1 nie powinien pełnić roli ogólnodostępnej sieci zarządzania. Komunikacja między VLAN wymaga routingu L3.

ACL (Access Control List) to uporządkowana lista ACE (Access Control Entries) zezwalających lub odrzucających ruch na podstawie adresów, protokołu, portu i kierunku. Pierwsze dopasowanie kończy ocenę; brak dopasowania w typowej Cisco ACL oznacza implicit deny. ACL działa po przypisaniu do interfejsu inbound lub outbound; obsługuje IPv4 i IPv6. W Wiresharku `Tools > Firewall ACL Rules` umożliwia generowanie przykładowych reguł z zaznaczonego pakietu.

[← Dział Network Security Systems & Architecture](index.md)
