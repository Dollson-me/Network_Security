# NS-08-LS2 — Nagios Installation & Configuration

**Środowisko:** Windows 10, Nagios XI OVA, VirtualBox, SNMP.

## Zadanie 1 — Windows SNMP

1. Ustaw Windows na Host-only Adapter i sprawdź `ipconfig`. W Optional Features dodaj Simple Network Management Protocol i WMI SNMP Provider, lub uruchom PowerShell jako administrator:

```powershell
Add-WindowsCapability -Online -Name "SNMP.Client~~~~0.0.1.0"
Add-WindowsCapability -Online -Name "WMI-SNMP-Provider.Client~~~~0.0.1.0"
```

2. `services.msc` → SNMP Service → Properties > Security. Dodaj community `SNMPcommunityPASS`, READ ONLY. Ogranicz Accept SNMP packets from these hosts do IP managera Nagios. Zastosuj i uruchom usługę. Sprawdź zaporę Windows (UDP 161 tylko z managera).

## Zadanie 2 — Nagios XI

1. Zaimportuj Nagios OVA (File > Import Appliance), nazwij NagiosXI. Ustaw adapter Host-only w tej samej sieci co Windows. Uruchom. Historyczny ekran VM pokazywał adres `http://192.168.56.187` i hasło root `nagiosxi` — zmień w środowisku użytkowym.
2. W Windows otwórz adres Nagios z ekranu konsoli. Kliknij Access Nagios XI. Uzupełnij kreator inicjalizacyjny, skonfiguruj konto administratora i zaakceptuj warunki; zaloguj się.
3. `Configure > Configuration Wizards > Windows SNMP`. Wprowadź IP Windows, np. `192.168.56.106`, wersję SNMP oraz `SNMPcommunityPASS`. Wybierz monitorowane parametry: uptime, CPU, pamięć, dyski, interfejsy, usługi zgodnie z potrzebami.
4. Przejdź dalsze etapy kreatora, ustaw progi/alerty, Apply Configuration. Na Home/Host Status/Service Status sprawdź, czy host jest UP i usługi zgłaszają stan OK. Jeśli nie, sprawdź community, zaporę, adresację, start usługi i logi.

LibreNMS to alternatywne środowisko pokazowe: import obrazu z [LibreNMS packer builds](https://github.com/librenms/packer-builds/releases/tag/23.11.0), ustawienie sieci zarządzającej i dodanie urządzenia przez SNMP. Nie publikuj poświadczeń administratora rzeczywistej instancji.

## Powiązane zagadnienia

- [Network Monitoring](../08-monitoring/index.md)
- [Indeks laboratoriów](index.md)
