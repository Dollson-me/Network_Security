# Szyfrowanie symetryczne i asymetryczne

Szyfrowanie symetryczne używa wspólnego tajnego klucza do szyfrowania/odszyfrowania; szybkie dla dużych danych. DES jest historycznym szyfrem 56-bitowym, 3DES stosuje wielokrotnie DES, AES ma klucze 128/192/256 bitów. Key whitening (np. DES-X) dodaje operacje z kluczem przed/po właściwym szyfrze. Szyfrowanie asymetryczne wykorzystuje klucz publiczny i prywatny; RSA może służyć do szyfrowania lub podpisu w odpowiednim schemacie, ECC oznacza rodzinę metod eliptycznych, DSA służy do podpisów, nie do szyfrowania. W szyfrowaniu hybrydowym mechanizm asymetryczny ustanawia tajemnicę, a szybki symetryczny chroni właściwe dane.

Diffie–Hellman to uzgodnienie wspólnego sekretu przez niezaufany kanał na podstawie publicznych parametrów i prywatnych wartości; sam DH nie uwierzytelnia rozmówcy, dlatego wymaga ochrony przed MITM. Dla TLS stosuje się m.in. efemeryczne DHE/ECDHE.

[← Dział Practical Cryptography](index.md)
