# Käyttöjärjestelmä 
Käyttöjärjestelmäksi asennettiin CentOS 8 64 bit (CentOS-8.2.2004-x86_64-dvd1.iso).

## Hallintasovellukset

Palveluiden ja konfigutaatioiden hallintaa varten asennettiin `Webmind`-sovellus.

Webmin-repositorion määrittely komennolla `sudo nano /etc/yum.repos.d/webmin.repo`. Tiedostoon lisätään seuraavat rivit:

```
[Webmin]
name=Webmin Distribution Neutral
#baseurl=https://download.webmin.com/download/yum
mirrorlist=https://download.webmin.com/download/yum/mirrorlist
enabled=1
```
Lisätään repositorion salausavain järjestelmän avainrenkaaseen: `sudo rpm --import http://www.webmin.com/jcameron-key.asc`.