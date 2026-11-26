# NS-05-LS2 — Rainbow Table Hash Cracking

**Czas:** 30–45 min. **Środowisko:** Kali Linux (historycznie 2019.3), RainbowCrack. Pracuj wyłącznie na syntetycznym skrócie z ćwiczenia.

## Zadanie 1 — Przygotowanie

Utwórz Kali VM i skonfiguruj współdzielony schowek lub bezpieczny transfer tekstu. Zainstaluj RainbowCrack.

```bash
sudo apt install rainbowcrack
```

## Zadanie 2 — Tablica i weryfikacja

```bash
rtgen md5 numeric 1 6 0 1000 4000 0
rtsort .
rcrack . -h 74765968c67007219b197f4d9aafb4e2
```

`rtgen` generuje tablicę dla MD5, charset numeric, długość 1–6, table index/reduction 0, chain length 1000, chain count 4000, part index 0. `rtsort .` sortuje pliki w bieżącym katalogu. `rcrack` przeszukuje posortowaną tablicę; niektóre wersje używają składni `rcrack -h HASH`. Zajęciowy wariant zwiększał max length do 7: `rtgen md5 numeric 1 7 0 1000 4000 0`. Pokrycie tablicy nie jest gwarantowane.

Porównaj otrzymany plaintext z MD5 i zapisz czas. Nie wykorzystuj obcych hashy; ćwiczenie pokazuje, dlaczego szybki, niesolony hash jest niewłaściwy do przechowywania haseł.

## Powiązane zagadnienia

- [Practical Cryptography](../05-cryptography/index.md)
- [Indeks laboratoriów](index.md)
