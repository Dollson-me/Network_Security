# VLAN hopping i DTP

VLAN hopping oznacza uzyskanie dostępu do ruchu VLAN-u nieprzypisanego do danego portu. Switch spoofing wykorzystuje negocjację trunku DTP (Dynamic Trunking Protocol). Dynamic auto jest pasywny; dynamic desirable aktywnie próbuje zestawić trunk. ISL i 802.1Q to różne mechanizmy trunkingu, wsparcie zależy od modelu. Double tagging wykorzystuje dwa tagi VLAN i sposób przetwarzania native VLAN; pierwszy przełącznik może usunąć zewnętrzny tag, a drugi zinterpretować wewnętrzny. Ochrona: ręczne określenie portów access i trunk, `switchport nonegotiate`, osobny nieużywany native VLAN, ograniczona lista dozwolonych VLAN-ów, nieużywanie VLAN 1 dla użytkowników. Native VLAN musi być identyczny na obu końcach.

```text
interface range fastEthernet 0/1-3
 switchport mode access
 switchport nonegotiate
exit
vlan 100
 name native
exit
interface gigabitethernet 0/1
 switchport mode trunk
 switchport trunk native vlan 100
exit
show vlan brief
show interfaces trunk
show interfaces switchport
```

[← Dział Network Attacks & Mitigation](index.md)
