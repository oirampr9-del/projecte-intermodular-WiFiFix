# 04 · Servidor de comunicacions

Configuració prevista per a SRV-COM. Compareu les MAC de la taula de xarxa amb `ip -br link` i reviseu els YAML existents de Netplan abans d'aplicar el canvi. Deixeu una única definició per NIC i conserveu una còpia dels fitxers originals.

```yaml
network:
  version: 2
  renderer: networkd
  ethernets:
    wan0:
      match:
        macaddress: "08:00:27:06:b7:10"
      set-name: wan0
      dhcp4: true
    lan0:
      match:
        macaddress: "08:00:27:95:85:e5"
      set-name: lan0
      addresses: [192.168.36.1/24]
    dmz0:
      match:
        macaddress: "08:00:27:b6:1d:d1"
      set-name: dmz0
      addresses: [172.16.36.1/24]
```

Valideu amb `sudo netplan generate` i `sudo netplan try` des de la consola. En `/etc/sysctl.d/90-wififix-forward.conf`, afegiu `net.ipv4.ip_forward = 1` i carregueu la configuració amb `sudo sysctl --system`.

Comproveu `ip -br address`, `ip route` i `sysctl net.ipv4.ip_forward` abans i després de reiniciar. Des de SRV-COM, proveu la passarel·la exterior que apareix en `ip route show default`. Feu les proves LAN → DMZ des dels clients. En el pla actual es valida l'exterior des de SRV-COM i es reserva per a una fase posterior el NAT dels clients.

[Manual de Netplan per a Ubuntu 24.04](https://manpages.ubuntu.com/manpages/noble/man5/netplan.5.html)

## Configuració aplicada i verificada (14/12/2026)

Abans de canviar res, SRV-COM només tenia `enp0s3` (NAT) amb `10.0.2.15/24`; `enp0s8` i `enp0s9` estaven **DOWN** i `net.ipv4.ip_forward` valia 0. Les MAC de `ip -br link` coincidien amb les d'VirtualBox: `08:00:27:06:b7:10` (NAT), `08:00:27:95:85:e5` (`wififix-lan`) i `08:00:27:b6:1d:d1` (`wififix-dmz`).

![SRV-COM abans de la configuració](../../img/sprint-2/srv-com-abans-configuracio.png)

*SRV-COM (`hostname` = `srv-com`, usuari `batoi`) abans de configurar: només la interfície NAT té IP i hi ha una única ruta per defecte pel NAT.*

Hem escrit un script (`fase1.sh`) i l'hem executat amb `sudo`. Fa el següent:

1. Guarda una còpia dels fitxers originals de Netplan a `/root/netplan-original/`.
2. Elimina `/etc/netplan/50-cloud-init.yaml` perquè hi haja una única definició per NIC, i desactiva la xarxa de cloud-init (`/etc/cloud/cloud.cfg.d/99-disable-network-config.cfg`), així cloud-init no el torna a generar.
3. Crea `/etc/netplan/60-wififix.yaml` amb el YAML d'adalt (`wan0`, `lan0` i `dmz0` identificades per MAC).
4. Crea `/etc/sysctl.d/90-wififix-forward.conf` amb `net.ipv4.ip_forward = 1`.
5. Executa `netplan generate` i `sysctl --system`.

![Script de configuració a SRV-COM](../../img/sprint-2/srv-com-script-xarxa.png)

*Contingut del script escrit a la consola de SRV-COM abans d'executar-lo.*

Com que `set-name` canvia el nom d'interfícies que ja estan actives, no hem fet `netplan apply`: hem **reiniciat** el servidor (`sudo reboot`), que és també la comprovació de persistència que demana l'enunciat.

### Comprovació després del reinici

![Interfícies de SRV-COM després del reinici](../../img/sprint-2/srv-com-interficies-despres-reinici.png)

*Després de reiniciar: `wan0` (10.0.2.15/24, MAC ...b7:10), `lan0` (192.168.36.1/24, MAC ...85:e5) i `dmz0` (172.16.36.1/24, MAC ...1d:d1) estan UP amb les IP previstes.*

![Rutes i reenviament de SRV-COM després del reinici](../../img/sprint-2/srv-com-rutes-forward-despres-reinici.png)

*`ip route` mostra `172.16.36.0/24 dev dmz0`, `192.168.36.0/24 dev lan0` i la ruta per defecte `via 10.0.2.2 dev wan0`. `net.ipv4.ip_forward = 1` i `ping -c 4 10.0.2.2` (passarel·la exterior) amb 0 % de pèrdua.*

| Comprovació | Resultat esperat | Obtingut |
|---|---|---|
| Tres interfícies amb les IP del pla | `wan0`, `lan0` i `dmz0` UP | Correcte |
| Ruta per defecte per l'exterior | `default via 10.0.2.2 dev wan0` | Correcte |
| Reenviament IPv4 persistent | `net.ipv4.ip_forward = 1` després de reiniciar | Correcte |
| Connectivitat amb la passarel·la exterior | `ping 10.0.2.2` respon | 4/4 respostes |
| Comunicació LAN ↔ DMZ a través de SRV-COM | Ping entre clients i WEB-01 | Pendent (cal instal·lar WEB-01 i els clients) |

Els valors de `wan0` (10.0.2.15 i 10.0.2.2) són els que ha donat realment el NAT d'VirtualBox.
