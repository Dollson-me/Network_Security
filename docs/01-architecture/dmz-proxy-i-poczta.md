# DMZ, proxy i poczta

DMZ (Demilitarized Zone) jest wydzieloną strefą dla usług dostępnych z zewnątrz, np. publicznych serwerów WWW. Chroni LAN z bazami danych, kontrolerami domeny, storage i pocztą wewnętrzną. Klienci są w WAN. Firewall zewnętrzny kontroluje WAN–DMZ, wewnętrzny DMZ–LAN. Serwer WWW nie musi być urządzeniem tranzytowym z dwoma kartami sieciowymi: powinien być endpointem w strefie DMZ.

Forward proxy reprezentuje klienta i może filtrować ruch wychodzący oraz ukrywać adres klienta przed serwerem. Reverse proxy reprezentuje serwer, przyjmuje żądania, kieruje je do backendu, może terminować TLS, równoważyć obciążenie i wspomagać ochronę DDoS. WAF analizujący HTTPS potrzebuje dostępu do odszyfrowanej treści, np. po terminacji TLS.

Mail relay przyjmuje i przekazuje wiadomości SMTP (store-and-forward), może stosować antyspam, allowlist i blocklist. MUA (Mail User Agent) jest klientem pocztowym, MTA (Mail Transfer Agent) przekazuje pocztę, MDA (Mail Delivery Agent) dostarcza ją do skrzynki. SMTP służy do przesyłania, IMAP do synchronizacji skrzynek, POP3 do pobierania; warianty TLS chronią transport.

[← Dział Network Security Systems & Architecture](index.md)
