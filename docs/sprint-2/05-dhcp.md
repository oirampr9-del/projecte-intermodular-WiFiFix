# 05 · DHCP de la LAN

Configuració prevista de Kea en SRV-COM. La concessió és d'una hora. Les IP fixes de la LAN (.1 i .10) queden fora del rang. En este sprint no s'anuncia DNS corporatiu. S'ha comprovat que el VirtualBox d'este amfitrió no té cap DHCP associat a `wififix-lan`.

Instal·leu `kea-dhcp4-server` quan funcione la WAN. Feu una còpia de `/etc/kea/kea-dhcp4.conf` i configureu-lo així:

```json
{
  "Dhcp4": {
    "interfaces-config": { "interfaces": ["lan0"] },
    "lease-database": {
      "type": "memfile",
      "persist": true,
      "name": "/var/lib/kea/kea-leases4.csv"
    },
    "valid-lifetime": 3600,
    "subnet4": [
      {
        "id": 1,
        "subnet": "192.168.36.0/24",
        "pools": [{"pool": "192.168.36.100 - 192.168.36.149"}],
        "option-data": [{"name": "routers", "data": "192.168.36.1"}]
      }
    ]
  }
}
```

Valideu amb `sudo kea-dhcp4 -t /etc/kea/kea-dhcp4.conf`. Habiliteu i reinicieu `kea-dhcp4-server` i reviseu `systemctl status kea-dhcp4-server`. Renoveu les concessions dels dos clients i compareu les IP i MAC amb el CSV de Kea, incloent-hi temps de validesa i expiració.

[Guia de Kea d'Ubuntu Server](https://ubuntu.com/server/docs/how-to/networking/install-isc-kea/)

## Instal·lació i configuració aplicades (14/12/2026)

SRV-COM té Internet pel NAT, així que el paquet s'ha instal·lat amb `apt`. Hem fet un script (`fase2.sh`) que s'executa amb `sudo` i fa això: `apt-get install kea-dhcp4-server`, còpia de la configuració original a `/root/kea-dhcp4.conf.original`, substitució de `/etc/kea/kea-dhcp4.conf` per la nostra, validació amb `kea-dhcp4 -t`, i `systemctl enable` i `restart`. Com que el JSON és llarg i la consola d'VirtualBox no és còmoda, el fitxer s'ha descarregat des de l'amfitrió pel NAT (`http://10.0.2.2:8000/`) amb un servidor HTTP local temporal, parat després de l'ús.

La configuració final és la del bloc de dalt amb dos afegits: `"subnet": "192.168.36.0/24"` amb `"interface": "lan0"`, i `lfc-interval` per mantindre el fitxer de concessions. El fitxer real és:

```json
{
"Dhcp4": {
    "interfaces-config": {
        "interfaces": [ "lan0" ]
    },
    "lease-database": {
        "type": "memfile",
        "persist": true,
        "name": "/var/lib/kea/kea-leases4.csv",
        "lfc-interval": 3600
    },
    "valid-lifetime": 3600,
    "max-valid-lifetime": 7200,
    "subnet4": [
        {
            "id": 1,
            "subnet": "192.168.36.0/24",
            "interface": "lan0",
            "pools": [
                { "pool": "192.168.36.100 - 192.168.36.149" }
            ],
            "option-data": [
                { "name": "routers", "data": "192.168.36.1" }
            ]
        }
    ],
    "loggers": [
        {
            "name": "kea-dhcp4",
            "output_options": [ { "output": "syslog" } ],
            "severity": "INFO"
        }
    ]
}
}
```

| Paràmetre | Valor |
|---|---|
| Xarxa i màscara | 192.168.36.0/24, 255.255.255.0 |
| Interval dinàmic | 192.168.36.100 – 192.168.36.149 |
| Adreces fixes fora de l'interval | 192.168.36.1 (SRV-COM) i 192.168.36.10 (SRV-LAN) |
| Passarel·la anunciada | 192.168.36.1 |
| DNS anunciat | Cap. El DNS corporatiu es farà en el Sprint 3 i en este sprint no s'exigeix |
| Temps de concessió | 3600 s (màxim 7200 s) |
| Interfície d'escolta | Només `lan0`; no hi ha DHCP a `wan0` ni a `dmz0` |

![Kea instal·lat i actiu a SRV-COM](../../img/sprint-2/srv-com-kea-instalat.png)

*Final de la instal·lació: Kea escolta a la interfície `lan0` (`ADD_IFACE listening on interface lan0`), el servei està `active (running)` i `enabled`, i l'script acaba amb `FASE2 OK`.*

**No hi ha altre DHCP a la LAN.** `VBoxManage list dhcpservers` a l'amfitrió només mostra cinc servidors, tots de `HostInterfaceNetworking-vboxnetN`; cap és de `wififix-lan` ni de `wififix-dmz`. A més, a la DMZ l'instal·lador de WEB-01 va dir *autoconfiguration failed* (no hi ha DHCP).

### Client Linux (PT-TEC01)

Abans de Kea, PT-TEC01 només tenia IPv6 link-local i cap ruta IPv4. Després de reconnectar l'adaptador (`nmcli device connect enp0s3`):

![PT-TEC01 abans del DHCP](../../img/sprint-2/pt-tec01-abans-dhcp.png)

*Abans: `enp0s3` UP però sense IPv4 ni ruta.*

![PT-TEC01 amb IP per DHCP](../../img/sprint-2/pt-tec01-dhcp-ip-ruta.png)

*Després: `192.168.36.100/24` i `default via 192.168.36.1 ... proto dhcp`.*

![nmcli de PT-TEC01](../../img/sprint-2/pt-tec01-nmcli-ip-gateway.png)

*`nmcli device show`: adreça 192.168.36.100/24 i passarel·la 192.168.36.1. No hi ha línia de DNS, que és el que esperàvem.*

### Concessió al servidor

![Concessions de Kea](../../img/sprint-2/srv-com-concessio-pt-tec01.png)

*`/var/lib/kea/kea-leases4.csv`: `192.168.36.100`, MAC `08:00:27:22:a2:72` (la de PT-TEC01 a VirtualBox), `valid_lifetime` 3600 i el nom `pt-tec01`.*

### Client Windows (PC-ADM)

PC-ADM (Windows 10 22H2, vegeu la desviació al document 02) té la targeta en DHCP i va rebre `192.168.36.101/24` amb passarel·la i servidor DHCP `192.168.36.1`. Després de `ipconfig /release` i `ipconfig /renew` va mantindre la mateixa adreça i la concessió es va renovar 1 hora. Al CSV de Kea apareix amb la MAC `08:00:27:82:b4:41`. El DHCP no anuncia servidors DNS (decisió del Sprint 2); les `fec0:…` que mostra Windows són adreces automàtiques d'IPv6, no vénen de Kea.

![ipconfig /all a PC-ADM](../../img/sprint-2/pc-adm-ipconfig-dhcp.png)

*Windows 10 amb la IP de Kea.*

![Renovació de la concessió](../../img/sprint-2/pc-adm-ipconfig-renew.png)

*Després d'alliberar i renovar.*

![Concessions de Kea](../../img/sprint-2/srv-com-concessions-pc-adm.png)

*El CSV de Kea amb PT-TEC01 (.100) i PC-ADM (.101).*

### Cap altre DHCP a la LAN ni a la DMZ

`VBoxManage list dhcpservers` a l'amfitrió només mostra servidors DHCP de xarxes *host-only* (`HostInterfaceNetworking-vboxnet0` a `vboxnet4`, i només el primer està activat). No n'hi ha cap per a les xarxes internes `wififix-lan` ni `wififix-dmz`, així que l'únic DHCP de la LAN és Kea a SRV-COM, que escolta només `lan0`. Els adaptadors també ho confirmen: SRV-LAN, PC-ADM i PT-TEC01 estan a `wififix-lan`, WEB-01 a `wififix-dmz`, i només SRV-COM té un adaptador NAT.
