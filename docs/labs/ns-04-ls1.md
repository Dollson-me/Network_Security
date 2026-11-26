# NS-04-LS1 — Installing Wireshark

**Czas:** 40–50 min. **Środowisko:** Windows 10 VM, VirtualBox, Wireshark i Npcap.

## Zadanie 1 — Windows VM

Jeśli nie masz maszyny Windows 10, utwórz ją z legalnego obrazu instalacyjnego, uruchom i skonfiguruj konto oraz sieć NAT. Zainstaluj Guest Additions, jeśli potrzebujesz transferu plików. Historyczne ćwiczenie wyłącza automatyczne aktualizacje w odizolowanej VM: `Win+R > gpedit.msc > Computer Configuration > Administrative Templates > Windows Components > Windows Update > Configure Automatic Updates > Disabled`. Nie stosuj tego jako hardeningu na systemie produkcyjnym. Zrób snapshot.

## Zadanie 2 — Instalacja analizatora

1. Pobierz Wireshark ze strony [Download](https://www.wireshark.org/download.htm). Otwórz instalator w Windows.
2. Zaakceptuj licencję, wybierz standardowe komponenty i lokalizację, pozostaw Npcap do instalacji, jeżeli potrzebujesz przechwytywania. Zainstaluj Npcap zgodnie z kreatorem. Dodatkowy USBPcap nie jest potrzebny do zwykłego przechwytywania Ethernet.
3. Zakończ instalację i otwórz Wireshark. Wybierz aktywny Ethernet, rozpocznij capture, otwórz stronę WWW lub wykonaj ping, zatrzymaj capture. Sprawdź, czy pakiety są widoczne.

## Powiązane zagadnienia

- [Network Traffic Analysis](../04-traffic-analysis/index.md)
- [Indeks laboratoriów](index.md)
