# Redundancja, HA i SLA

Redundancja (fizyczna lub logiczna) usuwa pojedyncze punkty awarii. Virtual IP (VIP) to logiczny adres usługi lub bramy współdzielony przez urządzenia. FHRP (First Hop Redundancy Protocol) umożliwia przejęcie roli bramy i wirtualnego IP/MAC bez zmiany konfiguracji klientów. CARP i VRRP to przykłady otwartych rozwiązań/specyfikacji, HSRP i GLBP to technologie Cisco. Failover cluster (HA cluster) składa się z co najmniej dwóch węzłów świadczących usługę jako logiczna całość; synchronizacja stanu pozwala przetrwać awarię. Przykład architektury: trzy klienty → VIP → cztery synchronizowane serwery. Systemy mission-critical stosują redundantne obliczenia, aby ograniczyć skutki pojedynczej awarii.

SLA (Service Level Agreement) określa uzgodniony poziom usługi, np. dostępność w roku. Dostępność = czas działania / czas całkowity × 100%. 99,9999% oznacza około 31,5 sekundy niedostępności w roku 365-dniowym; 97% to około 10,95 dnia. Większa dostępność zwykle wymaga większych nakładów. Kalkulator: [uptime.is](https://uptime.is/).

Load balancing rozdziela żądania między serwery, ogranicza przeciążenie i umożliwia kierowanie ruchu do dostępnych instancji. Rozwiązania sprzętowe, programowe i wirtualne: Apache `mod_proxy_balancer`, Nginx, HAProxy, F5 BIG-IP ADC/LTM/Link Controller, Cisco ACE/CSS/Catalyst 6500 CSM, Citrix ADC, Barracuda Load Balancer, Kemp LoadMaster. DNS może rozdzielać zapytania pomiędzy adresy usług, lecz nie gwarantuje równomiernego obciążenia. Root DNS wykorzystuje m.in. anycast.

```bash
nslookup c.root-servers.net
dig MX ii.pw.edu.pl
uptime
top
htop
```

`uptime` pokazuje czas działania i load average, `top` oraz `htop` monitorują procesy i zasoby. Zapytanie MX pokazuje serwery obsługi poczty i ich priorytety.

[← Dział Network Security Systems & Architecture](index.md)
