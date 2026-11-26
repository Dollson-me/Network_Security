# NS-05-LS1 — Base64 Manual Encoding

**Czas:** 15–30 min. **Cel:** ręczna konwersja imienia do Base64 i weryfikacja.

1. Ustal kody ASCII liter za pomocą tabeli ASCII lub [ASCII to Binary](https://www.rapidtables.com/convert/number/ascii-to-binary.html).
2. Dla `John`: J = 74 = `01001010`, o = 111 = `01101111`, h = 104 = `01101000`, n = 110 = `01101110`.
3. Połącz bity, podziel na grupy po 6, ostatnią uzupełnij zerami: `010010 100110 111101 101000 011011 100000`.
4. Zamień grupy na liczby 18, 38, 61, 40, 27, 32, a następnie na znaki alfabetu Base64: S, m, 9, o, b, g. Dodaj dwa znaki `=` dla niepełnego bloku: `Sm9obg==`.
5. Wklej wynik do [Base64 Decode](https://www.base64decode.org/) i potwierdź `John`. Powtórz dla własnego imienia.

```bash
printf '%s' John | base64
printf '%s' Sm9obg== | base64 -d
```

## Powiązane zagadnienia

- [Practical Cryptography](../05-cryptography/index.md)
- [Indeks laboratoriów](index.md)
