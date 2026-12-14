# 03 · LAN, DMZ i adreçament

S'han assignat els adaptadors a VirtualBox i les adreces de la taula s'han comprovat dins dels sistemes (14/12/2026).

| Equip | Adaptador / MAC | Xarxa / mode | IPv4 | Prefix | Passarel·la | DNS |
|---|---|---|---|---|---|---|
| SRV-COM | 1 / 08:00:27:06:B7:10 | Exterior / NAT | DHCP del NAT, habitualment 10.0.2.15 | /24 habitual | 10.0.2.2 habitual | DHCP del NAT |
| SRV-COM | 2 / 08:00:27:95:85:E5 | wififix-lan / interna | 192.168.36.1 | /24 | — | — |
| SRV-COM | 3 / 08:00:27:B6:1D:D1 | wififix-dmz / interna | 172.16.36.1 | /24 | — | — |
| SRV-LAN | 1 / 08:00:27:4A:58:3D | wififix-lan / interna | 192.168.36.10 | /24 | 192.168.36.1 | — |
| PC-ADM | 1 / 08:00:27:82:B4:41 | wififix-lan / interna | Kea: va rebre 192.168.36.101 | /24 | 192.168.36.1 | — |
| PT-TEC01 | 1 / 08:00:27:22:A2:72 | wififix-lan / interna | Kea: va rebre 192.168.36.100 | /24 | 192.168.36.1 | — |
| WEB-01 | 1 / 08:00:27:7C:14:79 | wififix-dmz / interna | 172.16.36.10 | /24 | 172.16.36.1 | — |

La ruta per defecte de SRV-COM l'establirà el DHCP de l'exterior. A WEB-01, configureu l'adreça i la ruta per defecte amb Netplan. A SRV-LAN, configureu l'IPv4 de l'adaptador Ethernet i reinicieu després d'assignar el nom. L'IPv4 dels clients ha de quedar en mode automàtic. [Configuració de xarxa en Ubuntu Server](https://ubuntu.com/server/docs/configuring-networks/)

![Topologia de xarxa de WiFiFix](../../img/sprint-2/xarxa-wififix.svg)

*Topologia dels adaptadors i adreçament implantat, amb les adreces que han rebut els dos clients per DHCP.*

## Comprovació de la configuració real (14/12/2026)

- **SRV-COM:** les tres interfícies s'han fixat per MAC amb Netplan i es veuen com a `wan0` (10.0.2.15/24), `lan0` (192.168.36.1/24) i `dmz0` (172.16.36.1/24); vegeu [04](04-servidor-comunicacions.md).
- **WEB-01:** `enp0s3`, MAC 08:00:27:7c:14:79, `172.16.36.10/24`, ruta per defecte `via 172.16.36.1`. Sense DNS, perquè el DNS corporatiu es farà en el Sprint 3.
- Les MAC mostrades dins dels sistemes coincideixen amb les de la taula d'adaptadors d'VirtualBox.

![WEB-01: ruta per defecte i ping a SRV-COM per la DMZ](../../img/sprint-2/web-01-rutes-ping-dmz.png)

*WEB-01 té `default via 172.16.36.1` i respon 4/4 al ping de la interfície DMZ de SRV-COM.*

- **SRV-LAN:** IP fixa `192.168.36.10/24` amb passarel·la `192.168.36.1`; respon al ping dels dos clients (TTL 128) un cop afegida la regla ICMP del tallafoc ([document 07](07-seguiment-incidencies.md)).
- **PT-TEC01 i PC-ADM:** les dues targetes estan en mode automàtic i han rebut `192.168.36.100` i `192.168.36.101` de Kea, amb passarel·la `192.168.36.1` ([document 05](05-dhcp.md)). PC-ADM mostra la ruta per defecte `0.0.0.0` via `192.168.36.1` al `route print -4`.
- **Cap màquina interna té adaptador NAT propi**: només SRV-COM en té. Els adaptadors de la LAN i de la DMZ són xarxes internes diferents i no se solapen.
- **DNS:** cap equip en té de configurat en aquest sprint; el DNS corporatiu es farà en el Sprint 3. Les adreces `fec0:…` que mostra Windows són automàtiques d'IPv6 i no les anuncia el nostre DHCP.
