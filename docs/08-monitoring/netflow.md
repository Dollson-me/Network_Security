# NetFlow

NetFlow jest technologią Cisco zbierającą metadane przepływów: źródłowe/docelowe IP i porty, protokół, interfejs, czas rozpoczęcia/końca, liczbę pakietów i bajtów (zależnie od wersji i szablonu). Exporter wysyła rekordy do collectora; analyzer tworzy raporty. NetFlow v5 ma ustalony format rekordów, v9 wykorzystuje szablony; IPFIX jest standardem opartym na podobnym podejściu. NetFlow nie przechowuje całej zawartości pakietów. Pozwala wykrywać nietypową komunikację i analizować wykorzystanie pasma.

[← Dział Network Monitoring](index.md)
