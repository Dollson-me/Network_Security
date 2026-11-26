# pfSense

pfSense to system firewall/router oparty na FreeBSD, zarządzany przez web GUI i konsolę. WAN łączy sieć zewnętrzną, LAN sieć wewnętrzną; dodatkowe interfejsy mogą obsługiwać DMZ/VLAN. Funkcje: routing, filtrowanie stateful, NAT, DHCP, DNS, VPN, logi, instalacja pakietów (np. Suricata). Instalację wykonuje się w VM z co najmniej dwoma adapterami. W VirtualBox Bridged Adapter łączy WAN z siecią hosta, Internal Network oddziela LAN. W VMware odpowiednik LAN to odizolowana sieć VM; dla testów bezpieczeństwa nie wystawiaj WAN labu do rzeczywistej sieci publicznej. Domyślne `admin / pfsense` zmień przed użyciem poza jednorazową izolowaną VM.

### Reguły i logi

`Firewall > Rules > LAN/WAN` definiuje politykę na interfejsie, na którym ruch wchodzi. `Add` tworzy regułę, `Save`, `Apply Changes` aktywują konfigurację. `Log packets that are handled by this rule` zapisuje dopasowane pakiety. `Status > System Logs > Firewall` pozwala sprawdzić akcję, interfejs, czas, protokół, source/destination. `Diagnostics` umożliwia ping i przegląd stanów. Jeśli WAN laboratorium ma adres RFC1918, opcja `Block private networks and loopback addresses` może blokować prawidłowy ruch labowy; odznaczenie dotyczy wyłącznie takiej prywatnej topologii. Nie zmieniaj tego automatycznie na produkcji.

[← Dział Firewall Fundamentals](index.md)
