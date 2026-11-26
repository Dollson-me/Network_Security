# PPTP, L2TP, IPsec

PPTP (Point-to-Point Tunneling Protocol) używa TCP 1723 do kontroli i GRE do danych; jest przestarzały i nie powinien chronić współczesnych połączeń. L2TP (Layer 2 Tunneling Protocol) tuneluje PPP, sam nie szyfruje, dlatego zwykle jest łączony z IPsec; UDP 1701. IPsec to zestaw mechanizmów ochrony pakietów IP. AH (Authentication Header, IP protocol 51) zapewnia integralność/autentyczność bez poufności; ESP (Encapsulating Security Payload, IP protocol 50) zapewnia szyfrowanie i może uwierzytelniać. IKE negocjuje parametry i klucze, SA (Security Association) określa algorytmy i parametry ochrony, SPI identyfikuje SA. IKE używa UDP 500, NAT-T UDP 4500. Transport mode chroni zawartość oryginalnego pakietu IP; tunnel mode obejmuje cały oryginalny pakiet i dodaje zewnętrzny nagłówek IP. IKEv2 jest nowszą wersją IKE. L2TP/IPsec z pre-shared key w Windows RRAS jest ćwiczeniem historycznym, nie produkcyjnym standardem wdrożenia.

[← Dział VPN Technologies](index.md)
