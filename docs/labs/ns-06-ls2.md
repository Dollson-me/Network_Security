# NS-06-LS2 — pfSense Installation

**Czas:** 10–15 min. **Środowisko:** VirtualBox, `pfSense-CE-2.7.0-RELEASE-amd64.iso`, Windows 10.

## Zadanie 1 — VM

1. Pobierz obraz ISO pfSense. VirtualBox → Machine > New. Nazwa pfSense, typ BSD/FreeBSD 64-bit. Utwórz dysk VDI, dynamicznie alokowany, 32 GB lub więcej; przydziel RAM adekwatny do hosta.
2. Settings > Network: Adapter 1 Bridged Adapter (WAN), Adapter 2 Internal Network, nazwa `pfsense Network`, Promiscuous Mode `Allow VMs`. Dla bezpiecznych testów zamiast rzeczywistego bridged WAN użyj odizolowanej sieci laboratoryjnej.
3. Podłącz ISO jako napęd optyczny/start-up disk.

## Zadanie 2 — Instalacja

1. Uruchom maszynę z ISO. Zaakceptuj copyright, wybierz Install, domyślną mapę klawiatury, automatyczny układ partycji na dysku VM. Potwierdź wyłącznie dysk wirtualny. Gdy kreator zapyta o manual configuration, wybierz No. Po instalacji uruchom ponownie i odłącz ISO.
2. Przypisz WAN do pierwszego adaptera, LAN do drugiego; sprawdź adresy na konsoli. Domyślna sieć LAN `192.168.1.1/24` w ćwiczeniu.
3. Windows 10 → Settings > Network > Internal Network `pfsense Network`. Włącz automatyczne uzyskiwanie IP lub użyj odpowiedniej konfiguracji statycznej. Sprawdź `ipconfig`, `ping 192.168.1.1`.
4. W przeglądarce Windows otwórz `https://192.168.1.1`; zweryfikuj samopodpisany certyfikat w odizolowanej sieci. Zaloguj się `admin / pfsense`, przejdź kreator, ustaw nowe hasło. Sprawdź Dashboard i oba interfejsy.

## Powiązane zagadnienia

- [Firewall Fundamentals](../06-firewalls/index.md)
- [Indeks laboratoriów](index.md)
