# Tor i onion routing

Tor (The Onion Router) przesyła ruch przez kolejne węzły z warstwowym szyfrowaniem: guard, middle, exit (dla zwykłych stron). Każdy pośrednik zna tylko fragment ścieżki. Exit może zobaczyć nieszyfrowaną treść HTTP, więc HTTPS pozostaje potrzebny. Onion services są dostępne przez `.onion` bez typowego wyjścia do publicznego Internetu. Surface Web to indeksowane strony; Deep Web to zasoby nieindeksowane (np. skrzynka pocztowa); Dark Web to celowo ukryte usługi dostępne przez specjalne sieci. Tor Browser chroni prywatność lepiej niż zwykłe przekierowanie proxy, lecz nie gwarantuje anonimowości. Używaj wspieranej wersji, nie zmieniaj niepotrzebnie ustawień fingerprintingu, nie konfiguruj węzła wyjściowego przypadkowo.

[← Dział VPN Technologies](index.md)
