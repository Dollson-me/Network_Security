# Digital signature, PKI i TLS

Podpis cyfrowy wiąże skrót wiadomości z kluczem prywatnym podpisującego. Odbiorca sprawdza podpis kluczem publicznym, co daje integralność i weryfikację pochodzenia. Certyfikat X.509 wiąże klucz publiczny z tożsamością; CA (Certificate Authority) podpisuje certyfikat, zaufany root i intermediate CA tworzą łańcuch zaufania. CSR zawiera żądanie wydania certyfikatu, CRL/OCSP służą do kontroli unieważnień. Certyfikat ma m.in. subject/SAN, issuer, okres ważności, klucz publiczny i podpis. Self-signed certyfikat wymaga osobnego ustanowienia zaufania.

TLS (Transport Layer Security, następca SSL) chroni komunikację. W klasycznym handshake TLS 1.2 klient wysyła ClientHello (wersje, cipher suites, random), serwer ServerHello i certyfikat, zależnie od wybranej metody następuje wymiana klucza, weryfikacja certyfikatu oraz ChangeCipherSpec/Finished, po czym dane aplikacyjne są chronione kluczami sesji. TLS 1.3 zmienia kolejność i redukuje liczbę rund. Capture `dump.pcapng` i [TLS 1.2 walkthrough](https://tls12.xargs.org/) służą do analizy każdej wiadomości handshake.

[← Dział Practical Cryptography](index.md)
