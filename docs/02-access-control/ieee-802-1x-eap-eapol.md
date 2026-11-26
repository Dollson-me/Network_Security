# IEEE 802.1X / EAP / EAPOL

802.1X to standard kontroli dostępu do sieci na podstawie portu. Supplicant (klient z oprogramowaniem 802.1X) przekazuje poświadczenia; authenticator (switch/AP) kontroluje dostęp i przekazuje komunikaty do authentication servera; serwer sprawdza tożsamość oraz decyduje o dostępie. EAP (Extensible Authentication Protocol) to framework wymiany danych uwierzytelniających; metody obejmują EAP-MD5 oraz EAP-TLS. EAPOL (EAP over LAN) przenosi EAP między supplicantem a authenticatorem. RADIUS często przenosi EAP od authenticatora do serwera.

Proces: authenticator wysyła EAP Request/Identity; klient odpowiada EAP Response/Identity; serwer przekazuje challenge przez authenticator; klient odpowiada; serwer akceptuje lub odrzuca dostęp. Port nieautoryzowany blokuje normalny ruch danych do czasu sukcesu. W Packet Tracerze pomarańczowy port przechodzi na zielony po zaakceptowaniu poświadczeń.

```text
aaa new-model
radius-server host 10.0.0.1 key Zebra1
dot1x system-auth-control
aaa authentication dot1x default group radius
interface fastEthernet 0/1
 switchport mode access
 authentication port-control auto
 dot1x pae authenticator
```

Port musi mieć odpowiednio określony tryb access/trunk obsługiwany przez platformę. `dot1x pae authenticator` przypisuje rolę Port Access Entity. W praktyce preferuj bezpieczne metody EAP, np. EAP-TLS, zamiast demonstracyjnego MD5.

[← Dział Secure Management & Access](index.md)
