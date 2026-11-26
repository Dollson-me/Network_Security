# RADIUS

Remote Authentication Dial-In User Service jest otwartym standardem IETF, działającym w modelu klient–serwer; klasyczny transport UDP 1812 (authentication/authorization), 1813 (accounting), historyczne 1645/1646. Używany przez ISP, sieci przewodowe, Wi-Fi i 802.1X; może integrować się z AD i różnymi metodami EAP. Authentication i authorization są powiązane. W klasycznym RADIUS hasło User-Password jest ukrywane za pomocą mechanizmu MD5 i współdzielonego sekretu; pozostałe atrybuty nie są całościowo szyfrowane.

Pakiet: Code (typ), Identifier, Length, Authenticator (weryfikacja odpowiedzi / udział w ukrywaniu hasła) oraz AVP (Attribute–Value Pair); VSA (Vendor-Specific Attributes) rozszerzają zestaw atrybutów producenta. Serwer może przyznawać VLAN i kontrolować dostęp zależnie od czasu, polityk, użytkownika; accounting mierzy sesje i transfer.

```mermaid
sequenceDiagram
 participant C as NAS / klient RADIUS
 participant S as Serwer AAA
 C->>S: Access-Request + AVP
 alt Poprawne dane
 S-->>C: Access-Accept
 else Odrzucone
 S-->>C: Access-Reject
 else Potrzebne dodatkowe dane
 S-->>C: Access-Challenge
 end
```

Diameter to protokół AAA wykorzystujący TCP/SCTP, port 3868. IETF publikuje RFC; historyczny RFC 2058 opisuje RADIUS.

[← Dział Secure Management & Access](index.md)
