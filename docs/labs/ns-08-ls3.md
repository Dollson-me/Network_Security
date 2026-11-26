# NS-08-LS3 — NW Investigator Challenge

**Czas:** 20–30 min. **Środowisko:** Windows 10, `NwiInvestigatorSetup-10.6.1.1.696.x64.msi`, `Anns.pcap`.

## Zadanie 1 — Narzędzie i kolekcja

Zainstaluj NetWitness Investigator. Historyczna wersja mogła wymagać NAT podczas aktywacji; jeśli nie działa, nie obchodź licencji, użyj dostępnego legalnego narzędzia. Utwórz nową kolekcję, zaimportuj `Anns.pcap`, przejdź do widoku metadanych. Wybierz Service Type > AOL IM.

## Zadanie 2 — Incydent

1. Kliknij liczbę sesji obok AOL IM, otwórz sesję i przejrzyj rozmowę. Ustal nick odbiorcy i treść wiadomości. Odpowiedź: `Sec558user1`; wiadomość dotyczy przekazania tajnej receptury pobranej z serwera plików i skopiowania jej na pendrive.
2. W metadanych Source IP Address sprawdź adres Ann: `192.168.1.158`.
3. Wróć do pełnej kolekcji, odfiltruj źródło Ann. Licznik sesji: **3**.
4. Przełącz widok licznika na rozmiar (MB/bytes). Ann wysłała **4,71 KB**.
5. W metadanych plików i widoku AOL session odszukaj załącznik: **`recipe.docx`**. Zapisz nazwę i dowody powiązania z sesją.

Wynik: wyodrębnienie danych rozmowy, adresu, liczby i objętości sesji oraz nazwy pliku, bez mylenia liczby sesji z liczbą pakietów.

## Powiązane zagadnienia

- [Network Monitoring](../08-monitoring/index.md)
- [Indeks laboratoriów](index.md)
