# Systemy ochronne

Firewall filtruje ruch przychodzący/wychodzący między zaufanymi i niezaufanymi strefami. Stateless ocenia pojedyncze pakiety; stateful śledzi stan sesji, w tym inicjatora połączenia. IDS (Intrusion Detection System) wykrywa i raportuje podejrzany ruch; IPS (Intrusion Prevention System) może go blokować. TAP/SPAN dostarcza kopię ruchu do pasywnego IDS; inline IPS znajduje się na ścieżce transmisji. HIDS/HIPS monitoruje host, NIDS/NIPS sieć. Detekcja sygnaturowa rozpoznaje znane wzorce; anomalie jakościowe/ilościowe oznaczają odstępstwa od linii bazowej. WAF (Web Application Firewall) filtruje HTTP/HTTPS, np. próby XSS i SQL injection. OWASP (Open Worldwide Application Security Project) i CWE (Common Weakness Enumeration) porządkują wiedzę o zagrożeniach. QUIC jest protokołem transportowym wykorzystującym UDP, m.in. dla HTTP/3; inspekcja wymaga odpowiedniej obsługi szyfrowania.

[← Dział Network Security Systems & Architecture](index.md)
