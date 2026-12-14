# 07 · Seguiment i incidències

[Tauler de Trello de WiFiFix](https://trello.com/b/AtTTwzrK/projecte-intermodular-wififix)

| Data | Previsió | Treball verificat | Temps lectiu | Pendent |
|---|---|---|---|---|
| 23/11/2026 | Preparar amfitrió i començar les VMs | Cinc VMs registrades, set MAC diferents i dues xarxes internes assignades. Arrancada dels instal·ladors de SRV-COM i SRV-LAN; SRV-LAN instal·lat amb nom i IP fixa verificats; SRV-COM instal·lat i arrencant fins al login; màquines desades a final de sessió | Pendent de registrar per l'equip | Instal·lació i validació dels SO, configuració, DHCP i proves |
| 14/12/2026 | Represa del laboratori i configuració de SRV-COM | SRV-COM tornada de l'estat desat; sessió iniciada (`srv-com` / `batoi`); netplan amb `wan0`, `lan0` i `dmz0` per MAC; reenviament IPv4 persistent; reinici i comprovació d'interfícies, rutes i ping a 10.0.2.2 | Pendent de registrar per l'equip | WEB-01, PT-TEC01, PC-ADM, Kea DHCP i proves |
| 14/12/2026 | Instal·lació de WEB-01 | WEB-01 instal·lat (Ubuntu Server 24.04.5, 2 GiB durant la instal·lació), IP fixa 172.16.36.10/24, sessió iniciada com a `batoi` i ping 4/4 a 172.16.36.1 | Pendent de registrar per l'equip | PT-TEC01, PC-ADM, Kea DHCP i proves |
| 14/12/2026 | Instal·lació de PT-TEC01, Kea DHCP i primeres proves de la LAN | PT-TEC01 instal·lat (Linux Mint 22.3); Kea instal·lat i actiu a SRV-COM només a `lan0`; PT-TEC01 rep `192.168.36.100/24` i passarel·la `192.168.36.1`; concessió visible al CSV; ping a SRV-COM, WEB-01 (a través de SRV-COM) i SRV-LAN | Pendent de registrar per l'equip | PC-ADM, proves amb Windows i rutes dels clients, reinici de SRV-COM amb Kea |
| 14/12/2026 | Instal·lació de PC-ADM | Windows 11 descartat; Windows 10 22H2 Pro instal·lat amb compte local `batoi` (contrasenya escrita per Ferran, que no es desa); rep IP per Kea (`192.168.36.101`), ping a SRV-COM, SRV-LAN i WEB-01 i `tracert` per `192.168.36.1`; reinici net de SRV-COM amb Kea i reenviament persistents; nom canviat a `PC-ADM` i verificat després de reiniciar | Pendent de registrar per l'equip | Revisió final, comunicació al professorat, rellotges de les VMs |

| Data | Equip o tasca | Problema o desviació | Causa identificada | Intervenció i responsable | Comprovació final | Comunicació al professorat |
|---|---|---|---|---|---|---|
| 23/11/2026 | SRV-LAN | ISO pendent | El pla indica Server 2025 i es va identificar una ISO de Server 2022 | S'ha localitzat `winserv25.iso` (Server 2025 Evaluation) i s'ha muntat a SRV-LAN | ISO de Server 2025 muntada; l'assistent l'accepta | No cal |
| 23/11/2026 | SRV-LAN | Pantalla negra després de «Loading files…» | No era un error: la ISO d'8 GB tardava a carregar l'assistent | Ferran: es revisa la configuració d'arrencada (correcta) i s'espera la càrrega | L'assistent apareix i la instal·lació avança | No cal |
| 23/11/2026 | SRV-COM | Instal·lador d'Ubuntu falla dues vegades a «configuring apt» | El registre del nucli mostra l'OOM killer matant `apt-check`: 1 GiB de RAM és insuficient per a l'instal·lador | Ferran: pujar SRV-COM a 2 GiB temporalment i repetir la instal·lació | Amb 2 GiB la instal·lació acaba i el sistema arrenca fins al login | No cal de moment |
| 23/11/2026 | SRV-COM | ISO no muntada i arrencada per disquet | La VM s'havia creat sense suport d'instal·lació | Ferran: muntar la ISO d'Ubuntu Server 24.04.5 i posar el DVD com a primer dispositiu | L'instal·lador arrenca | No cal |
| 14/12/2026 | WEB-01 | El mirall d'Ubuntu falla durant la instal·lació | La DMZ no té eixida a Internet: SRV-COM només encamina i no fa NAT per als clients | Ferran: continuar la instal·lació només amb els paquets de la ISO | Instal·lació completa i sistema arrencat; no calen paquets addicionals en aquest sprint | No cal |
| 14/12/2026 | WEB-01 | RAM prevista (1 GiB) insuficient per a l'instal·lador | Mateix cas que SRV-COM el 23/11: l'instal·lador d'Ubuntu necessita 2 GiB | Ferran: pujar WEB-01 a 2 GiB abans d'instal·lar (mesura preventiva) | Instal·lació sense errors | No cal |
| 14/12/2026 | SRV-LAN | El ping des de PT-TEC01 a 192.168.36.10 no respon (0/4) | El tallafoc de Windows Server bloqueja per defecte l'eco ICMPv4 d'entrada. L'ARP de PT-TEC01 sí que mostrava la MAC de SRV-LAN, així que la xarxa funciona | Ferran: regla d'entrada només per a ICMPv4 tipus 8 des de 192.168.36.0/24 (`New-NetFirewallRule`), sense desactivar el tallafoc | Ping 4/4 amb TTL 128; els tres perfils del tallafoc continuen activats | No cal |
| 14/12/2026 | PT-TEC01 | La zona horària ha quedat a New York | L'instal·lador de Mint només permet triar la ciutat amb el ratolí, que no es pot fer des de la consola d'VirtualBox | Sense intervenció: no afecta cap prova (el rellotge de les captures és el de New York) | — | No cal |
| 14/12/2026 | PT-TEC01 | `nmcli device disconnect enp0s3` va dir *This device is not active* | L'adaptador no s'havia activat en arrancar perquè encara no hi havia cap servidor DHCP a la LAN | Es va connectar l'adaptador amb `nmcli device connect enp0s3` després d'instal·lar Kea | Rep `192.168.36.100/24` per DHCP | No cal |
| 14/12/2026 | PC-ADM | La ISO de Windows 11 25H2 no arrenca: error `0xc000000d` del BCD en UEFI i `0x80070001 - 0x4002C` en BIOS | La ISO no s'ha pogut instal·lar a VirtualBox 7.2.16 ni amb Secure Boot desactivat, NVRAM reiniciada ni el salt de requisits | Ferran i Claude: es proven EFI i BIOS i, sense resultat, s'opta per Windows 10 22H2 Pro (BIOS, 4 GiB, 2 vCPU, 64 GiB) | Windows 10 copia fitxers i reinicia des del disc; instal·lació en curs | **Pendent de comunicar al professorat** (no s'ha fet encara; es registrarà data i acord quan passe) |
| 14/12/2026 | PC-ADM | La VM no trobava la ISO (ruta errònia) i VirtualBox mantenia el bloqueig | El nom del fitxer no coincidia i hi havia un diàleg obert | Ferran: tancar el diàleg; Claude: adjuntar la ISO correcta | La VM arrenca l'instal·lador | No cal |


## Revisió final del Sprint 2 (14/12/2026)

**Què funciona, comprovat amb captures ([document 06](06-proves-connectivitat.md)):**
- Les cinc VMs arranquen, tenen el nom correcte i permeten iniciar sessió.
- SRV-COM té tres interfícies fixades per MAC (`wan0` NAT, `lan0` 192.168.36.1, `dmz0` 172.16.36.1) i el reenviament IPv4 persisteix després de reiniciar.
- Kea dona IP només a la LAN (rang .100–149): PT-TEC01 va rebre .100 i PC-ADM .101. Després de reiniciar SRV-COM, PC-ADM va tornar a obtenir IP sense tocar res al servidor.
- Els clients arriben a SRV-COM, a SRV-LAN i a WEB-01 (DMZ) a través de SRV-COM, amb TTL 63 i `tracert` per `192.168.36.1`.

**Què queda pendent o limitat:**
- Comunicar al professorat el canvi de Windows 11 a Windows 10 i anotar ací la data i l'acord.
- No hi ha confirmació del professor sobre versions de SO, llicències d'avaluació de Windows ni l'ús de l'amfitrió ([document 01](01-pla-intervencio.md), apartat 6).
- No s'ha provat que el DHCP no responga a la DMZ més enllà de la configuració (Kea només escolta `lan0`) ni la sortida a Internet dels clients, que no es demana en aquest sprint.
- La zona horària de PT-TEC01 està a New York i els rellotges de les VMs no estan sincronitzats; no afecta cap prova.
- Comprovar que el repositori és privat o que el professorat hi té accés abans de lliurar.

**Canvis respecte a la SA1 i al pla:** DHCP a SRV-COM i no a SRV-LAN, SRV-LAN amb Windows Server, dos clients de prova en lloc de sis, sense DNS anunciat en aquest sprint, PC-ADM amb Windows 10, i les RAM indicades al [document 01](01-pla-intervencio.md), apartat 11.

**Aportació de cada membre**, segons el repartiment de les targetes del Trello (és el repartiment acordat; les hores són les del pla, no un cronòmetre):

| Targeta | Ferran | Mario | Temps previst |
|---|---|---|---:|
| S2 · 00 Amfitrió, ISO i accessos | Responsable | Col·labora | 0,5 h |
| S2 · 01 Pla d'intervenció | Responsable | Responsable | 1,5 h |
| S2 · 02 Màquines virtuals | SRV-COM i WEB-01 | SRV-LAN, PC-ADM i PT-TEC01 | 2 h |
| S2 · 03 LAN, DMZ i adreçament | Responsable | Col·labora (Windows i client Linux) | 1 h |
| S2 · 04 Servidor de comunicacions | Responsable | Revisa | 1 h |
| S2 · 05 DHCP en SRV-COM | Revisa | Responsable | 2 h |
| S2 · 06 Proves de connectivitat | Responsable (creuades) | Responsable (creuades) | 1,5 h |
| S2 · 07 Seguiment i incidències | Responsable | Responsable | 10 min per sessió |
| S2 · 08 README i lliurament | Responsable | Responsable | 0,5 h |

En la pràctica totes les màquines s'han instal·lat i configurat a l'ordinador de Ferran, amb l'ajuda de Claude (assistent d'IA) per a les ordres, la documentació i les captures. Si el repartiment real ha estat diferent, Ferran i Mario han de corregir aquesta taula abans de lliurar.

**Temps lectiu:** les sessions amb feina verificada són el 23/11 i el 14/12/2026. Les hores reals de cada una les han d'anotar els dos membres; aquí només consten les previstes.

**Trello:** captura final del tauler pendent de fer en acabar de moure les targetes.

![Targeta de màquines virtuals en procés](../../img/sprint-2/trello-seguiment.png)

*Estat intermedi del tauler el 23/11/2026.*
