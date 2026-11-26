# File extraction

`File > Export Objects` automatycznie wydobywa obiekty rozpoznanych protokołów (HTTP, SMB, TFTP, IMF, DICOM zależnie od wersji). IMF (Internet Message Format) określa strukturę wiadomości e-mail; SMTP jest mechanizmem transportu. TFTP (Trivial File Transfer Protocol) przesyła pliki przez UDP bez typowej autoryzacji i listowania katalogów FTP. DICOM (Digital Imaging and Communications in Medicine) to standard ACR/NEMA wymiany danych i obrazów medycznych. Ręczna ekstrakcja: `Follow TCP Stream` → właściwy kierunek → `Show data as Raw` → zapis, wycięcie nagłówków, identyfikacja formatu po magic bytes, np. `%PDF` = `25 50 44 46`. Nie otwieraj odzyskanego podejrzanego pliku bez izolacji. Hash pomaga zachować integralność artefaktu.

[← Dział Network Traffic Analysis](index.md)
