# SNMP

Simple Network Management Protocol jest protokołem zarządzania urządzeniami. Manager pyta agenta, agent udostępnia obiekty MIB (Management Information Base), każdy identyfikowany przez hierarchiczny OID (Object Identifier, liczby oddzielone kropkami). Get odczytuje obiekt, GetNext kolejny obiekt, GetBulk zbiera wiele, Set zmienia wartość, Response odpowiada, Trap wysyła zdarzenie asynchronicznie, Inform wymaga potwierdzenia. UDP 161 dla zapytań i 162 dla trapów/inform. SNMPv1 i v2c używają community string (bez silnego szyfrowania); v2c poprawia wydajność i obsługę błędów, SNMPv3 wprowadza uwierzytelnianie i prywatność (noAuthNoPriv, authNoPriv, authPriv). Preferuj v3 authPriv i ogranicz dostęp do managera. Read-only nie pozwala modyfikować obiektów, read-write stanowi większe ryzyko.

```text
snmp-server community p@nd@ ro
snmp-server community ko@l@ rw
```

Przykład historyczny v2c w Packet Tracerze. OID i MIB można badać w MIB Browserze lub Wiresharku (`snmp`). Capture `SNMPv2c_get_requests.cap` pokazuje zapytania. W Windows opcjonalne komponenty instaluje się w PowerShell (administrator):

```powershell
Add-WindowsCapability -Online -Name "SNMP.Client~~~~0.0.1.0"
Add-WindowsCapability -Online -Name "WMI-SNMP-Provider.Client~~~~0.0.1.0"
```

[← Dział Network Monitoring](index.md)
