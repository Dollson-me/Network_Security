# NS-03-LS2 — Layer 3 Mitigation

**Czas:** 20–30 min. **Środowisko:** Packet Tracer, `NS-03-L2.pkt`. Nie zmieniaj gotowych pul DHCP ani konfiguracji OSPF.

## Zadanie 1 — NTP Authentication

Na wszystkich trzech routerach skonfiguruj synchronizację z `192.168.0.2`. Sprawdź aktualny czas.

```text
enable
configure terminal
ntp server 192.168.0.2
end
show clock
```

Na serwerze: `Services > NTP`, włącz usługę i authentication, ustaw Key ID `1`, hasło `Zebra`, bieżącą datę/czas. Na każdym routerze:

```text
configure terminal
ntp authenticate
ntp authentication-key 1 md5 Zebra
ntp trusted-key 1
ntp server 192.168.0.2 key 1
end
show clock
show ntp status
```

Jeżeli czas się nie zmienił, kliknij kilkakrotnie Fast Forward i ponownie wykonaj show. Czas powinien być zsynchronizowany.

## Zadanie 2 — DHCP Snooping

Sprawdź, czy PC uzyskały IP z DHCP. Na S1 i S2 zastosuj ustawienia dla VLAN 1; port Gi0/1 prowadzi do zaufanej infrastruktury, inne są ograniczone do 3 komunikatów DHCP/s.

```text
enable
configure terminal
ip dhcp snooping
ip dhcp snooping vlan 1
interface gigabitethernet 0/1
 ip dhcp snooping trust
exit
interface range fastEthernet 0/1-24, gigabitethernet 0/2
 ip dhcp snooping limit rate 3
exit
end
```

Na PC1–PC6: `Desktop > Command Prompt` → `ipconfig /renew`. Na obu switchach:

```text
show ip dhcp snooping
show ip dhcp snooping binding
```

Binding table ma zawierać dynamiczne dzierżawy MAC, IP, lease (np. 86400 s), typ, VLAN 1 i port FastEthernet odpowiedniego PC.

## Zadanie 3 — OSPF Authentication

Ustaw na wszystkich szeregowych interfejsach sąsiadujących routerów R1/R2/R3 klucz MD5 o ID 1 i wartość `Panda`. Przykład dla Serial0/0/0 (powtórz dla pozostałych po sprawdzeniu `show ip interface brief`):

```text
configure terminal
interface serial 0/0/0
 ip ospf message-digest-key 1 md5 Panda
 ip ospf authentication message-digest
exit
end
show ip ospf neighbor
show ip route
```

Sprawdź stan sąsiadów po zmianie obu końców każdego łącza oraz łączność między PC. Niedopasowanie kluczy powoduje utratę sąsiedztwa. Zapisz konfiguracje.

## Powiązane zagadnienia

- [Network Attacks & Mitigation](../03-attacks-mitigation/index.md)
- [Indeks laboratoriów](index.md)
