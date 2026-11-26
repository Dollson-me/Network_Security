# IDS i IPS — architektura i rozmieszczenie

Intrusion Detection System identyfikuje podejrzane zdarzenia i generuje alerty. Intrusion Prevention System może dodatkowo aktywnie zatrzymać ruch (drop/reject/block). NIDS/NIPS analizuje ruch sieciowy; HIDS/HIPS monitoruje zdarzenia hosta, np. logi i zmiany plików. Tryb pasywny (SPAN/TAP) analizuje kopię ruchu i nie może bezpośrednio odrzucić pakietu; inline działa na ścieżce ruchu. Sensor za firewallem monitoruje ruch dozwolony, sensor przed nim widzi również próby odrzucone. Monitorowanie DMZ i LAN może wykryć ruch boczny. Fail-open pozwala kontynuować ruch przy awarii urządzenia, fail-closed zatrzymuje ruch; wybór zależy od ryzyka i dostępności.

[← Dział IPS & IDS Concepts](index.md)
