# 02 · Màquines virtuals

Les cinc VMs s'han creat en VirtualBox 7.2.16 al PC de Ferran amb discos VDI dinàmics. La instal·lació i la transferència al PC comú es registraran segons el treball de cada membre.

| VM | Funció | Sistema previst | RAM | vCPU | Disc | Estat |
|---|---|---|---:|---:|---:|---|
| SRV-COM | Encaminament i Kea | Ubuntu Server 24.04.5 LTS | 2 GiB (temporal) | 1 | 15 GiB | Instal·lat i verificat: sessió iniciada com a `batoi`, nom `srv-com` (14/12/2026) |
| SRV-LAN | Servidor intern | Windows Server 2025 Standard Evaluation (experiència d'escriptori) | 3 GiB | 2 | 50 GiB | Instal·lat i amb sessió iniciada (vegeu avall) |
| PC-ADM | Client d'administració | Windows 10 22H2 Pro (canvi respecte al pla: vegeu l'apartat de PC-ADM) | 4 GiB | 2 | 64 GiB | ISO muntada i firmware BIOS |
| PT-TEC01 | Client tècnic | Linux Mint 22.3 Cinnamon | 2 GiB | 2 | 25 GiB | Instal·lat i verificat: sessió iniciada com a `batoi`, nom `pt-tec01` (14/12/2026) |
| WEB-01 | Servidor de la DMZ | Ubuntu Server 24.04.5 LTS | 2 GiB (durant la instal·lació) | 1 | 15 GiB | Instal·lat i verificat: sessió iniciada com a `batoi`, nom `web-01` (14/12/2026) |

S'han verificat set MAC virtuals diferents. Cal capturar una sessió iniciada en cada SO amb `hostname` i `whoami`. SRV-LAN es prepara amb IP fixa. L'Active Directory correspon al Sprint 3.

![Consola de SRV-COM durant l'arrancada des de la ISO](../../img/sprint-2/srv-com-instal·lador.png)

*Arrancada del suport d'instal·lació de SRV-COM.*

## Actualització 23/11/2026

La ISO de Windows Server 2025 està a `/home/batoi/winserv25.iso` i muntada a SRV-LAN. La màquina està creada amb 3 GiB RAM, 2 vCPU i disc virtual de 50 GiB, connectada a `wififix-lan`. La VM s'ha agrupat a `/WiFiFix Sprint 2`. S'ha intentat iniciar l'instal·lador, però després de «Loading files…» la consola ha quedat negra. Per tant, Windows Server encara no està instal·lat ni s'ha validat l'inici de sessió.

![Captura de SRV-LAN durant el problema d'arrencada](../../img/sprint-2/srv-lan-pantalla-negra.png)

*Pantalla negra observada després de carregar els fitxers d'instal·lació.*

### Instal·lació de SRV-LAN (23/11/2026)

La pantalla negra posterior a «Loading files…» no era un error de configuració: la ISO té 8 GB i l'instal·lador tardava a mostrar l'assistent. La VM manté BIOS, arrencada DVD → disc, controladora SATA i xarxa interna `wififix-lan`. Decisions de l'assistent: idioma i teclat Español, edició **Standard Evaluation (experiència d'escriptori)** (admet gestió gràfica i serveix per al Sprint 3), disc de 50 GB buit amb particions automàtiques. No s'instal·la Active Directory en aquest sprint.

![Selecció de l'edició a SRV-LAN](../../img/sprint-2/srv-lan-edicio-escriptori.png)

*Edició escollida a l'assistent de SRV-LAN.*

![Resum previ a la instal·lació de SRV-LAN](../../img/sprint-2/srv-lan-assistent-llest-per-instalar.png)

*Resum de l'assistent abans de copiar fitxers; l'inici de sessió encara no està validat.*

**Resultat verificat a SRV-LAN:** instal·lat Windows Server 2025 Standard Evaluation (experiència d'escriptori), sessió iniciada com a `administrador`. Es reanomena el sistema a `SRV-LAN` (era `WIN-0KVFPQAB8H9`) i se li assigna la IP fixa del pla: `192.168.36.10/24`, passarel·la `192.168.36.1`, DHCP desactivat i una sola targeta a `wififix-lan` (MAC `08-00-27-4A-58-3D`). Sense Active Directory ni domini (Sprint 3).

![SRV-LAN: hostname, whoami i ipconfig després de configurar-la](../../img/sprint-2/srv-lan-hostname-whoami-ipconfig.png)

*SRV-LAN amb nom `SRV-LAN`, usuari `srv-lan\administrador` i IP `192.168.36.10`, després del reinici.*

### Instal·lació de SRV-COM (23/11/2026)

La ISO d'Ubuntu Server 24.04.5 no estava muntada i s'ha muntat des de `Descargas`. L'instal·lador detecta les tres interfícies (`enp0s3` NAT amb DHCP, `enp0s8` i `enp0s9` en xarxes internes) i es fa servir el disc de 15 GB amb LVM (`/` 10 GB, `/boot` 1,75 GB). Les IP fixes es configuren després de la instal·lació.

![Interfícies de SRV-COM a l'instal·lador](../../img/sprint-2/srv-com-interficies-instalador.png)

*Les tres interfícies de SRV-COM vistes per l'instal·lador.*

![Particions de SRV-COM](../../img/sprint-2/srv-com-particions-instalador.png)

*Esquema de particions proposat per a SRV-COM.*

Nota de recursos: l'instal·lador d'Ubuntu Server va fallar dues vegades amb només 1 GiB de RAM perquè el nucli va matar `apt-check` per falta de memòria. Per instal·lar-lo, SRV-COM s'ha pujat temporalment a 2 GiB (vegeu 07).

![Registre del nucli amb el procés apt-check mort per OOM](../../img/sprint-2/srv-com-oom-instalador.png)

*Evidència de l'OOM killer a l'instal·lador d'SRV-COM.*

**Resultat a SRV-COM:** la instal·lació ha acabat sense errors amb 2 GiB. Després d'expulsar la ISO, el sistema arrenca i mostra `srv-com login:`, amb el nom `srv-com`, OpenSSH instal·lat i cap clau SSH autoritzada. Encara falta iniciar sessió i capturar `hostname` i `whoami`, configurar les tres interfícies amb netplan i decidir si es torna a 1 GiB o es deixa en 2 GiB.

![Primera arrencada de SRV-COM amb el prompt de login](../../img/sprint-2/srv-com-primer-arrencada.png)

*SRV-COM arrencat després de la instal·lació; el login encara no s'ha validat.*

## Actualització 14/12/2026

SRV-COM s'ha reprès des de l'estat desat. S'hi ha iniciat sessió com a `batoi`, el nom és `srv-com` (`hostnamectl`) i, després de configurar les interfícies i reiniciar, les tres NIC apareixen amb el nom i la IP previstos (vegeu [04](04-servidor-comunicacions.md)). Es manté a **2 GiB de RAM**: és el valor amb què va instal·lar-se i va bé amb les tres interfícies; el pla inicial deia 1 GiB (desviació registrada a [07](07-seguiment-incidencies.md)).

![SRV-COM: hostname, whoami i interfícies després del reinici](../../img/sprint-2/srv-com-interficies-despres-reinici.png)

*SRV-COM: `hostname` = `srv-com`, `whoami` = `batoi` i les tres interfícies amb les MAC d'VirtualBox.*

### Instal·lació de WEB-01 (14/12/2026)

Com que a SRV-COM l'instal·lador va morir per OOM amb 1 GiB, WEB-01 s'ha pujat a **2 GiB** abans d'instal·lar (decisió preventiva; el pla en preveia 1 GiB). Decisions de l'instal·lador: idioma i teclat Español, Ubuntu Server estàndard, disc de 15 GB amb LVM (`/` 10 GB i `/boot` 1,75 GB), nom `web-01`, usuari `batoi` i servidor OpenSSH.

Dos fets observats durant la instal·lació que confirmen el disseny de la DMZ:

- Abans de posar la IP, l'instal·lador va indicar *autoconfiguration failed*: **a la DMZ no hi ha cap servidor DHCP**, com demana l'enunciat.
- La prova del mirall d'Ubuntu va fallar: WEB-01 no té eixida a Internet, perquè SRV-COM només encamina i no fa NAT per als clients. La instal·lació va continuar només amb els paquets de la ISO.

![WEB-01: l'instal·lador no troba DHCP a la DMZ](../../img/sprint-2/web-01-instalador-sense-dhcp.png)

*L'adaptador de WEB-01 (`enp0s3`, MAC 08:00:27:7c:14:79) no obté IP automàtica a `wififix-dmz`.*

![WEB-01: IP manual a l'instal·lador](../../img/sprint-2/web-01-instalador-ip-manual.png)

*IP fixa de la DMZ: subxarxa 172.16.36.0/24, adreça 172.16.36.10 i passarel·la 172.16.36.1, sense DNS.*

![WEB-01: prova del mirall sense Internet](../../img/sprint-2/web-01-instalador-mirall-sense-internet.png)

*El mirall `archive.ubuntu.com` no es pot resoldre des de la DMZ; és el comportament esperat sense NAT.*

![WEB-01: particions](../../img/sprint-2/web-01-instalador-particions.png)

*Esquema de particions de WEB-01 (LVM, `/` 10 GB i `/boot` 1,75 GB).*

![WEB-01: instal·lació completa](../../img/sprint-2/web-01-instalacio-completa.png)

*Final de la instal·lació, amb OpenSSH inclòs.*

**Resultat verificat:** després de reiniciar (amb la ISO expulsada), WEB-01 arrenca al login i s'hi inicia sessió com a `batoi`. `hostnamectl` mostra `web-01`, i `ip -br address` mostra `enp0s3` amb `172.16.36.10/24` i MAC `08:00:27:7c:14:79`, la mateixa que té assignada VirtualBox.

![WEB-01: hostname, whoami i adreces](../../img/sprint-2/web-01-hostname-whoami-adreces.png)

*WEB-01: `hostname` = `web-01`, `whoami` = `batoi` i IP 172.16.36.10/24 a `enp0s3`.*

### Instal·lació de PT-TEC01 (14/12/2026)

L'instal·lador gràfic de Linux Mint (idioma English, teclat Spanish) es va fer amb el teclat, perquè la consola d'VirtualBox no permet clicar des del nostre script. Decisions: sense còdecs multimèdia (no hi ha Internet), **Erase disk and install Linux Mint** sobre el disc virtual de 25 GB, nom `batoi`, equip `pt-tec01`, usuari `batoi` i inici de sessió amb contrasenya (sense accés automàtic).

![PT-TEC01: tipus d'instal·lació](../../img/sprint-2/pt-tec01-instalador-tipus.png)

*L'instal·lador no detecta cap altre sistema operatiu al disc virtual i proposa esborrar-lo.*

![PT-TEC01: instal·lació completa](../../img/sprint-2/pt-tec01-instalacio-completa.png)

*Final de la instal·lació de Mint.*

![PT-TEC01: pantalla de login](../../img/sprint-2/pt-tec01-login.png)

*Després de reiniciar i expulsar la ISO, el sistema arrenca al login amb el nom `pt-tec01` i l'usuari `batoi`.*

**Resultat verificat:** amb la sessió iniciada, `hostname` = `pt-tec01` i `whoami` = `batoi` (captura a [05](05-dhcp.md)). La zona horària va quedar a New York perquè l'instal·lador només permet triar-la amb ratolí; no afecta el treball i es registra a [07](07-seguiment-incidencies.md).


## PC-ADM: desviació de Windows 11 a Windows 10

El pla preveia Windows 11 25H2. La ISO no arrenca a VirtualBox 7.2.16: en EFI mostra l'error `0xc000000d` del BCD i en BIOS el `0x80070001 - 0x4002C` de l'instal·lador, tot i desactivar Secure Boot, reiniciar la NVRAM i provar el salt dels requisits. Per no bloquejar el sprint s'ha instal·lat **Windows 10 22H2 Pro** (BIOS, 4 GiB, 2 vCPU, disc de 64 GiB, targeta a `wififix-lan`). Els requisits de la pràctica (client Windows a la LAN amb DHCP) es mantenen.

![Error del BCD de Windows 11](../../img/sprint-2/pc-adm-win11-error-bcd.png)

*Error de l'arrencada UEFI de la ISO de Windows 11.*

![Error de l'instal·lador de Windows 11](../../img/sprint-2/pc-adm-win11-error-instalador.png)

*Error de l'instal·lador en mode BIOS.*

![Instal·lant Windows 10](../../img/sprint-2/pc-adm-win10-instalant.png)

*Windows 10 preparant els fitxers d'instal·lació.*

![Compte local a Windows 10](../../img/sprint-2/pc-adm-win10-compte-local.png)

*Sense Internet es crea un compte local `batoi`. La contrasenya la posa Ferran i no es desa enlloc.*
