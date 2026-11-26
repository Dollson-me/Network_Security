# Urządzenia i przepływ danych

| Element | Definicja i funkcja |
|---|---|
| NIC (Network Interface Card) | Interfejs zapewniający urządzeniu dostęp do sieci przewodowej lub bezprzewodowej. |
| Switch | Przełącznik warstwy 2 przekazujący ramki na podstawie tablicy adresów MAC. |
| Router | Urządzenie warstwy 3 przekazujące pakiety między sieciami w oparciu o tablicę routingu. |
| Firewall | Sprzętowy lub programowy mechanizm kontroli ruchu według polityki bezpieczeństwa. |
| End device | Host będący źródłem lub celem komunikacji. |
| Access Point | Urządzenie udostępniające bezprzewodową sieć lokalną WLAN. |

Urządzenia pośredniczące (intermediary devices) łączą hosty i kontrolują przepływ danych. Router wybiera trasę do sieci docelowej; sieci bezpośrednio podłączone są obecne w tablicy routingu. Protokoły distance-vector (np. RIP) wymieniają informacje o osiągalności i metrykach; link-state (OSPF, IS-IS) budują obraz topologii. BGP obsługuje routing między systemami autonomicznymi. AS to zbiór sieci pod wspólną polityką administracyjną i routingową. OSPF dzieli domenę na obszary, RIP nie ma tego mechanizmu.

[← Dział Network Security Systems & Architecture](index.md)
