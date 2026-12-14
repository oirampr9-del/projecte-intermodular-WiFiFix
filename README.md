# WiFiFix - Projecte Intermodular

Som Ferran i Mario i ací tenim els documents del nostre Projecte Intermodular de 2n SMX.

**WiFiFix** és una empresa fictícia d'Alcoi que es dedicaria a instal·lar xarxes Wi-Fi, reparar ordinadors i ajudar empreses i particulars amb problemes informàtics.

- **Integrants:** Ferran Ferrer Seguí i Mario Perez Ruiz
- **Centre:** CIPFP Batoi
- **Curs:** 2n SMX
- **Activitats:** PI-Q.1.1 - Caracterització de l'empresa i PI-Q.1.2 - Plantejament de solucions TIC

## Sprint 1 · Bloc 1

- [Definició de l'empresa](docs/sprint-1/01-empresa.md)
- [Organització i treballadors](docs/sprint-1/02-organitzacio.md)
- [Recursos TIC](docs/sprint-1/03-recursos-tic.md)
- [Maquinari i programari](docs/sprint-1/04-maquinari-programari.md)
- [ODS](docs/sprint-1/05-ods.md)

En este bloc expliquem què faria l'empresa, com ens organitzaríem i quin material necessitaríem.

## Sprint 1 · Bloc 2

- [01 - Necessitats TIC](docs/sprint-1/bloc-2/01-necessitats.md)
- [02 - Alternatives i viabilitat](docs/sprint-1/bloc-2/02-alternatives-viabilitat.md)
- [03 - Disseny de xarxa i DMZ](docs/sprint-1/bloc-2/03-disseny-xarxa.md)
- [04 - Adreçament IP i noms](docs/sprint-1/bloc-2/04-adrecament-ip.md)
- [05 - Recursos materials i humans](docs/sprint-1/bloc-2/05-recursos.md)
- [06 - Pressupost](docs/sprint-1/bloc-2/06-pressupost.md)
- [07 - Planificació i Trello](docs/sprint-1/bloc-2/07-planificacio.md)
- [Diagrama de xarxa](img/xarxa-wififix.svg)

El Bloc 2 documenta el disseny de la solució. La implantació i les proves es faran en la SA2.

## Carpetes

- docs/sprint-1/: documents del Bloc 1
- docs/sprint-1/bloc-2/: documents del Bloc 2
- img/: organigrama-wififix.svg i xarxa-wififix.svg

## Trello

[Tauler del projecte](https://trello.com/b/AtTTwzrK/projecte-intermodular-wififix)

## Revisió del Bloc 1 · 2 de novembre de 2026

Corregit l'organigrama vigent (sis persones i ruta SVG), justificats els preus i la previsió de demanda, explicada la distribució de personal i concretades les ferramentes de diagnòstic en els documents 03 i 04.

## Sprint 2 · Implantació de la infraestructura

- [Sprint 2 · 01 - Pla d'intervenció](docs/sprint-2/01-pla-intervencio.md)
- [02 · Màquines virtuals](docs/sprint-2/02-maquines-virtuals.md)
- [03 · LAN, DMZ i adreçament](docs/sprint-2/03-configuracio-xarxa.md)
- [04 · Servidor de comunicacions](docs/sprint-2/04-servidor-comunicacions.md)
- [05 · DHCP de la LAN](docs/sprint-2/05-dhcp.md)
- [06 · Proves de connectivitat](docs/sprint-2/06-proves-connectivitat.md)
- [07 · Seguiment i incidències](docs/sprint-2/07-seguiment-incidencies.md)

Resum: cinc màquines virtuals (SRV-COM, SRV-LAN, PC-ADM, PT-TEC01 i WEB-01) en dues xarxes internes, LAN `192.168.36.0/24` i DMZ `172.16.36.0/24`, amb SRV-COM com a encaminador i servidor DHCP (Kea) de la LAN. PC-ADM és Windows 10 en lloc de Windows 11 perquè la ISO de Windows 11 no arrenca a VirtualBox; està explicat als documents 02 i 07. Les captures són a `img/sprint-2/`. No es pugen ISO, discos de VM ni contrasenyes.

[Tauler de Trello de WiFiFix](https://trello.com/b/AtTTwzrK/projecte-intermodular-wififix)
