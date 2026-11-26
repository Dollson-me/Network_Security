# Funkcje skrótu

Funkcja hash mapuje dane dowolnej długości na skrót o ustalonej długości; ma być deterministyczna, trudna do odwrócenia oraz odporna na kolizje (dwa różne wejścia z tym samym skrótem) i second preimage. Avalanche effect oznacza dużą zmianę skrótu po małej zmianie wejścia. MD5: 128 bitów, 32 cyfry hex; SHA-1: 160 bitów; SHA-256: 256 bitów; SHA-512: 512 bitów. MD5 i SHA-1 mają znane problemy z odpornością na kolizje. Skróty wykorzystuje się do weryfikacji plików, podpisów i przechowywania weryfikatorów haseł. HMAC łączy tajny klucz z funkcją hash do weryfikacji integralności i autentyczności.

Hash hasła nie jest tajnym szyfrogramem. Słownik, brute-force i rainbow tables testują kandydatów. Rainbow table przechowuje skompresowane łańcuchy hash–reduction, które pozwalają odtworzyć część wcześniej obliczonych wartości. Salt to losowa wartość związana z konkretnym hasłem, ogranicza przydatność gotowych tablic; do haseł stosuje się kosztowne funkcje wyprowadzania klucza, np. Argon2id, bcrypt, scrypt lub PBKDF2. Czas odgadywania zależy od długości, entropii i algorytmu; długie losowe hasło jest lepsze od krótkiego przewidywalnego. Nie wpisuj własnych haseł do publicznych kalkulatorów siły.

[← Dział Practical Cryptography](index.md)
