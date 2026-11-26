# NS-03-LS1 — Layer 2 Mitigation

**Czas:** 20–30 min. **Środowisko:** Packet Tracer, `NS-03-L1.pkt`. R1 i adresacja są gotowe.

## Zadanie 1 — VLAN i trunk

Na S1 i S2 utwórz VLAN-y, skonfiguruj porty access i ręcznie trunk Gi0/1:

```text
enable
configure terminal
vlan 10
 name management
exit
vlan 20
 name sales
exit
vlan 30
 name HR
exit
interface fastEthernet 0/1
 switchport mode access
 switchport access vlan 10
exit
interface fastEthernet 0/2
 switchport mode access
 switchport access vlan 20
exit
interface fastEthernet 0/3
 switchport mode access
 switchport access vlan 30
exit
interface gigabitethernet 0/1
 switchport mode trunk
exit
end
show vlan brief
show interfaces trunk
```

Następnie na obu switchach:

```text
configure terminal
interface range fastEthernet 0/1-3
 switchport nonegotiate
exit
vlan 100
 name native
exit
interface gigabitethernet 0/1
 switchport trunk native vlan 100
exit
end
show interfaces switchport
show interfaces trunk
```

Po zmianie tylko jednego końca trunku może wystąpić native VLAN mismatch. Dokończ obie strony i zweryfikuj VLAN 100.

## Zadanie 2 — Port Security

Na obu switchach:

```text
configure terminal
interface range fastEthernet 0/1-3
 switchport port-security
 switchport port-security violation restrict
 switchport port-security mac-address sticky
exit
end
```

Wyślij ping z każdego PC do innego w tym samym VLAN-ie (np. PC1 → `192.168.10.20`); użyj `show vlan brief`, jeśli nie pamiętasz przypisania. Sticky MAC zostanie wyuczony dopiero po ruchu. Sprawdź:

```text
show port-security
show port-security interface fastEthernet 0/1
show port-security interface fastEthernet 0/2
show port-security interface fastEthernet 0/3
show port-security address
```

Oczekiwane: Secure-up, Restrict, 1 sticky MAC, 0 naruszeń przy prawidłowym ruchu. Wyłącz nieużywane porty obu switchy:

```text
configure terminal
interface range fastEthernet 0/4-24
 shutdown
exit
end
```

## Zadanie 3 — CDP

Na obu switchach wyłącz CDP na portach końcowych i sprawdź, że discovery pozostało na uplinkach:

```text
configure terminal
interface range fastEthernet 0/1-24
 no cdp enable
exit
end
show cdp neighbors
show cdp interface
copy running-config startup-config
```

Gi0/1 i Gi0/2 mogą pozostać aktywne dla CDP zależnie od topologii; typowy interwał 60 s i holdtime 180 s.

## Powiązane zagadnienia

- [Network Attacks & Mitigation](../03-attacks-mitigation/index.md)
- [Indeks laboratoriów](index.md)
