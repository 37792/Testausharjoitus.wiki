# Yleinen testausympäristö
Testausympäristö on virtualisoitu Windows 10 työasema. Virtuaalikoneen asetukset on seuraavassa taulukossa:

| Asetus | Arvo |
|---|---|
| VMWare versio | 15.5 |
| Prosessoriytimien määrä | 2 |
| Keskusmuisti | 2GB |
| Levytila | 60GB |
| Verkot | NAT 192.168.196.0/24 |

## NAT verkon asetukset
Testauksessa tarvittavat palvelimet käyttävät osoitesarjaan `192.168.196.0/24` kuuluvia osoitteita. NAT-verkon IP-osoite muuttaa VMWaren `Edit`-valikosta avaamalla `Network Editor`.

![Kuvassa näkyy VMWaren verkkoeditorin dialogi ikkuna](https://github.com/37792/Testausharjoitus/blob/master/Docs/pictures/VirtualNetworkEditor.png.png)

Verkon IP-osoitteen vaihtamiseen tarvitaan pääkäyttö oikeudet. Painamalla `Change Settings`-painiketta ikkunaan lisätään osa, jossa osoitesarja ja maski voidaan vaihtaa.

![Kuvassa näkyy IP-osoitteen vaihto](https://github.com/37792/Testausharjoitus/blob/master/Docs/pictures/Verkkoasetukset.png.png)

## Käyttöjärjestelmä

Käyttöjärjestelmänä on Windows 10 Pro 64-bit


