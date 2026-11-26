# Identyfikacja, uwierzytelnianie, autoryzacja i rozliczalność

Identyfikacja to deklaracja tożsamości (np. nazwa konta). Uwierzytelnianie (authentication) weryfikuje tę deklarację za pomocą hasła, tokena, karty, biometrii lub innych metod. Autoryzacja przyznaje konkretne uprawnienia do zasobów po uwierzytelnieniu. Accounting rejestruje działania i wykorzystanie zasobów, np. czas połączenia, transfer, wykonane komendy. Auditing analizuje te rekordy i zgodność z polityką. MFA wymaga co najmniej dwóch różnych kategorii czynników.

AAA (Authentication, Authorization, Accounting) jest modelem skalowalnej kontroli dostępu. Lokalna autentykacja przechowuje dane na każdym urządzeniu (np. Windows SAM, Cisco local user); zdalna wykorzystuje wspólny serwer, np. Active Directory. SAM jest lokalną bazą kont, `ntds.dit` bazą AD DS, `lsass.exe` procesem Local Security Authority, realizującym funkcje bezpieczeństwa i uwierzytelniania. Centralizacja ułatwia zarządzanie i audyt wielu urządzeń. Lokalny fallback jest przydatny przy niedostępności serwera AAA; nie powinien omijać świadomego odrzucenia przez działający serwer.

[← Dział Secure Management & Access](index.md)
