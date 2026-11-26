# NS-07-LS1 — IPsec Configuration

**Czas:** 45–60 min. **Środowisko:** Windows Server 2012 OVA, Windows 10, VirtualBox. PPTP i demonstracyjne ustawienia L2TP/IPsec używaj tylko w izolacji.

## Zadanie 1 — Maszyny i adresacja

1. VirtualBox → File > Import Appliance, wskaż OVA Windows Server 2012, zaakceptuj konfigurację. Uruchom serwer i Windows 10 w tej samej sieci testowej.
2. Skonfiguruj statyczne IPv4: serwer `192.168.143.123/24`, klient `192.168.143.124/24`. W Network Connections > Ethernet Properties > Internet Protocol Version 4 wpisz adres i maskę `255.255.255.0`. Sprawdź adresy i ping w obu kierunkach.

## Zadanie 2 — Remote Access / RRAS

1. Server Manager → Manage > Add Roles and Features. Wybierz Role-based or feature-based installation, lokalny serwer, Remote Access.
2. W Role Services zaznacz DirectAccess and VPN (RAS) oraz Routing, zaakceptuj wymagane funkcje. Install; po zakończeniu Close.
3. Tools > Routing and Remote Access; kliknij serwer prawym, Configure and Enable Routing and Remote Access. Custom configuration → VPN access → Finish → Start service. W Properties sprawdź Security, IPv4 i uprawnienia konta do remote access. Jeżeli potrzebny jest pool, ustaw adresację zgodną z topologią.

## Zadanie 3 — PPTP

Na Windows 10 Settings > Network & Internet > VPN > Add a VPN connection:

| Ustawienie | Wartość |
|---|---|
| Provider | Windows (built-in) |
| Connection name | VPN-PPTP |
| Server address | 192.168.143.123 |
| VPN type | Point to Point Tunneling Protocol (PPTP) |
| Sign-in | Username and password |
| Username | Administrator |
| Password | Aa123456 |

Save, wybierz VPN i Connect. Sprawdź Connected, `ipconfig /all`, ping do adresu tunelu. Rozłącz przed przejściem dalej. PPTP nie jest bezpiecznym VPN produkcyjnym.

## Zadanie 4 — L2TP/IPsec

1. W RRAS zatrzymaj poprzednią konfigurację lub Disable Routing and Remote Access. Uruchom kreator ponownie, wybierz odpowiednią konfigurację VPN access + NAT; wskaż właściwy interfejs sieciowy.
2. Server Properties > Security: zaznacz `Allow custom IPsec policy for L2TP/IKEv2`; PSK: `draco.dormiens.nunquam.titillandus` (publiczna demonstracyjna wartość).
3. IPv4 > Static address pool > Add: Start `10.10.10.1`, End `10.10.10.100`. Brak serwera DHCP dla puli jest przyczyną wyboru statycznego zakresu. Zastosuj i zrestartuj RRAS, jeśli wymagane.
4. Windows 10 → Add VPN: nazwa VPN-L2TP, serwer `192.168.143.123`, typ L2TP/IPsec with pre-shared key, ten sam PSK, konto Administrator. W `Change adapter options > VPN Properties > Security` ustaw L2TP/IPsec i wymagany laboratoryjny MS-CHAP v2. Zapisz i połącz.
5. Oczekiwany status Connected. Sprawdź adres z puli 10.10.10.1–100, stan sesji w RRAS i dostęp do usługi. Rozłącz i usuń demonstracyjne poświadczenia.

## Diagnostyka

PPTP potrzebuje TCP 1723 i GRE; IPsec IKE UDP 500, NAT-T UDP 4500 i ESP, L2TP UDP 1701 w tunelu. Sprawdź PSK, przydział IP, politykę konta, zgodność metod, logi RRAS i zaporę. W produkcji używaj nowoczesnego VPN i MFA.

## Powiązane zagadnienia

- [VPN Technologies](../07-vpn/index.md)
- [Indeks laboratoriów](index.md)
