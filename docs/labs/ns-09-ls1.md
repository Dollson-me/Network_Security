# NS-09-LS1 — Suricata Installation

**Czas:** 20–30 min. **Środowisko:** pfSense, Windows 10, Kali, prywatny lab WAN/LAN.

## Zadanie 1 — Sieć

pfSense Adapter 1 WAN (w demonstracji Bridged; użyj odizolowanego segmentu WAN), Adapter 2 Internal Network `pfsense`. Windows 10 w tej samej Internal Network. Kali po stronie testowego WAN. Sprawdź IP na konsoli pfSense, w Windows `ipconfig`, `ping <LAN_IP_pfSense>`. Na konsoli pfSense sprawdź osiągalność Kali.

## Zadanie 2 — Instalacja

Windows → przeglądarka → adres LAN pfSense. Zaloguj się, `System > Package Manager > Available Packages`, wyszukaj Suricata, Install → Confirm. Poczekaj na `installation successfully complete` i przejdź do Services > Suricata.

## Zadanie 3 — Reguły i interfejs

1. `Global Settings` → włącz Emerging Threats Open, jeżeli jest dostępny. Historyczna paczka: `https://rules.emergingthreats.net/open/suricata-5.0/emerging.rules.tar.gz`. Dopasuj ruleset do wersji silnika, nie instaluj bez weryfikacji. Zapisz. W `Updates` wykonaj aktualizację i sprawdź status/sygnaturę MD5, jeśli UI ją prezentuje.
2. Interfaces > Add, Enable, wybierz WAN, opis WAN, Save. WAN Categories: wybierz właściwe kategorie; sprawdź HOME_NET/EXTERNAL_NET oraz pass lists; rozpocznij monitorowanie (Start).
3. Nie włączaj automatycznego blokowania bez sprawdzenia false positives i dostępu administracyjnego.

## Zadanie 4 — Log generation

W izolowanym labie wygeneruj dozwolony testowy ruch skanujący do własnego pfSense WAN lub odtwórz przykładowy PCAP. W Services > Suricata > Alerts wybierz WAN. Odszukaj komunikaty o próbach dostępu do Oracle SQL (1521), MSSQL (1433) i VNC (5900–5920). Zapisz SID, source/destination, port i timestamp. Brak alertu: sprawdź położenie sensora, reguły, stan procesu i interfejs.

## Powiązane zagadnienia

- [IPS & IDS Concepts](../09-ids-ips/index.md)
- [Indeks laboratoriów](index.md)
