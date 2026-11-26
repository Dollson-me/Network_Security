# NTP attacks

Network Time Protocol synchronizuje czas (UDP 123). Błędne źródło czasu zaburza korelację logów, uwierzytelnianie i analizę incydentów. NTP może być nadużywany do odbicia/amplifikacji ruchu. Stosuj zaufane serwery, ogranicz dostęp i skonfiguruj uwierzytelnianie; sprawdzaj offset i źródło synchronizacji.

```text
ntp authenticate
ntp authentication-key 1 md5 Zebra
ntp trusted-key 1
ntp server 192.168.0.2 key 1
show clock
show ntp status
show ntp associations
```

[← Dział Network Attacks & Mitigation](index.md)
