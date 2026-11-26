# OpenVPN i WireGuard

OpenVPN to rozwiązanie VPN korzystające z TLS i interfejsu TUN/TAP, może pracować przez UDP/TCP (często 1194). Profil `.ovpn` opisuje serwer, transport, certyfikaty i opcje. TUN przenosi pakiety IP, TAP ramki Ethernet. WireGuard to protokół VPN wykorzystujący nowoczesną kryptografię, klucze publiczne i konfigurację AllowedIPs; używa UDP (często 51820). Wybieraj zaufanego operatora i bezpiecznie przechowuj klucze. `telnet <host> <port>` może sprawdzić osiągalność portu TCP (nie jest to bezpieczna sesja administracyjna); na Linuxie użyj np. `nc -vz`.

[← Dział VPN Technologies](index.md)
