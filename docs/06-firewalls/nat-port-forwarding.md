# NAT / Port forwarding

NAT (Network Address Translation) modyfikuje adresy IP, PAT może też modyfikować porty. SNAT zmienia źródło, DNAT cel. Port forwarding mapuje zewnętrzny adres i port na wewnętrzny host/port. Nie zastępuje polityki firewalla. Przykład translacji z ćwiczeń: oryginał `192.168.10.100:<port źródłowy> → 192.168.10.126:8080`; po translacji `10.0.0.1:<port źródłowy> → 10.0.0.100:80` (tu pokazano zmianę obu adresów). Do HTTP klasycznie używa się TCP, nie UDP. Regułę NAT tworzy się przez `Firewall > NAT > Port Forward`: Interface WAN, Protocol TCP, Destination WAN address, Destination port (np. 8080), Redirect target IP, Redirect target port (np. 80), Filter rule association. Zapisz i zastosuj, potwierdź odpowiadającą regułę WAN, przetestuj z hosta WAN i sprawdź logi. NAT reflection dotyczy dostępu od wewnątrz przez adres zewnętrzny; nie zastępuje testu z WAN.

[← Dział Firewall Fundamentals](index.md)
