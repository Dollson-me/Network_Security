# NS-04-LS3 — Extracting Files

**Czas:** 20–25 min. **Środowisko:** Windows 10, Wireshark, `Extracting files.pcapng`, `NetworkMiner_2-4.zip`.

## Zadanie 1 — Eksport automatyczny

1. Otwórz capture. `File > Export Objects > HTTP`. Zaznacz dokument o typie `application/vnd.openxmlformats-officedocument.wordprocessingml.document`, np. `file_sample.docx` (packet 569, host `192.168.56.104`, 551820 B).
2. Kliknij Save, zapisz na Desktop; sprawdź, czy plik jest prawidłowo rozpoznawany. Oczekiwany dokument Lorem ipsum. Jeżeli plik jest uszkodzony, sprawdź, czy zapisano kompletny obiekt.

## Zadanie 2 — Ekstrakcja ręczna PDF

1. Kliknij pakiet TCP, `Follow > TCP Stream`; odszukaj `%PDF`, w ćwiczeniu stream 5 (`tcp.stream eq 5`).
2. Wybierz dane z kierunku przesyłania pliku; `Show data as > Raw`, następnie Save As na Desktop. Zachowaj oryginał. Jeśli zapis obejmuje nagłówki protokołu, usuń je z kopii, zaczynając od magic bytes `%PDF` i kończąc na odpowiednim końcu dokumentu. Nadaj `.pdf`.
3. Sprawdź rozpoznanie pliku w izolowanym środowisku. Nie otwieraj nieznanych plików na hoście.

## Zadanie 3 — NetworkMiner

1. Przenieś `NetworkMiner_2-4.zip`, rozpakuj, uruchom `NetworkMiner.exe`. Jeśli wymagany, zainstaluj odpowiedni .NET Framework.
2. W Wireshark otwórz `Extracting files.pcapng`, `File > Save As`, wybierz format `Wireshark/tcpdump ... pcap`, nazwij `Extracting files for NM.pcap`.
3. Przeciągnij PCAP do NetworkMiner. W Hosts przejrzyj IP i metadane; w Files powinny pojawić się dwa pliki, dokument DOCX i `sample.pdf`. Menu kontekstowe daje dodatkowe opcje. Porównaj wyekstrahowane artefakty z Wiresharkiem.

## Powiązane zagadnienia

- [Network Traffic Analysis](../04-traffic-analysis/index.md)
- [Indeks laboratoriów](index.md)
