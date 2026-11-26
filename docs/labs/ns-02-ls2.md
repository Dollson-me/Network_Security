# NS-02-LS2 — 802.1X Authentication

**Czas:** 30–40 min. **Środowisko:** Packet Tracer 7.2.2+, `NS-02-L2.pkt`, dwa biura.

## Zadanie 1 — Sprawdzenie topologii

Otwórz plik przez File > Open. Na switchach i routerach wykonaj `show ip interface brief`; na każdym PC `ipconfig`. Z PC1 pinguj pozostałe urządzenia. Przed włączeniem 802.1X ruch powinien działać.

## Zadanie 2 — RADIUS

Na serwerze `Services > AAA > On`; w `Services > RADIUS EAP` włącz EAP. W AAA dodaj S1/S2 (hostname, IP zarządzania, RADIUS, sekret `c!sc0`). S1 to authenticator Office 1, S2 Office 2. Utwórz cztery konta: ted/1111, robin/2222, lily/3333, marshall/4444.

## Zadanie 3 — Konfiguracja S1 i S2

```text
enable
configure terminal
aaa new-model
radius-server host 10.3.0.150 key c!sc0
aaa authentication dot1x default group radius
dot1x system-auth-control
interface range fastEthernet 0/1-2
 switchport mode access
 authentication port-control auto
 dot1x pae authenticator
exit
end
show running-config
copy running-config startup-config
reload
```

Wykonaj na obu switchach. Porty Fa0/1–2 są do PC; nie zmieniaj uplinków. Na S1 sprawdź IP Vlan1 `10.1.0.25/24`, bramę `10.1.0.1` i port RADIUS 1645. Pomarańczowe porty oznaczają brak autoryzacji PC. Przed logowaniem z PC1 ping `10.1.0.1` powinien się nie udać.

## Zadanie 4 — Uwierzytelnianie stacji

1. PC1 → `Desktop > IP Configuration` → `Use 802.1X Security`, Authentication MD5 (wyłącznie w symulatorze), ted/1111.
2. Poczekaj na zielony port lub użyj Fast Forward. Ponownie pinguj `10.1.0.1` albo RADIUS `10.3.0.150`.
3. Powtórz na PC2 jako robin/2222, PC3 lily/3333, PC4 marshall/4444.
4. Z PC1 pinguj wszystkie pozostałe PC, np. `10.1.0.11`, `10.2.0.10`, `10.2.0.11`. Po autoryzacji ruch powinien działać, pierwszy pakiet może zginąć podczas rozwiązywania ARP.

## Powiązane zagadnienia

- [Secure Management & Access](../02-access-control/index.md)
- [Indeks laboratoriów](index.md)
