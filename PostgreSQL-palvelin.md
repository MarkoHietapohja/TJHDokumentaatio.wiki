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

# Tietokantapalvelin
Tietokantapalvelimeksi asennettiin EDB:n `PostgreSQL` versio 12.

Asennus suoritettiin [Tecmintin ohjeen mukaisesti](https://www.tecmint.com/install-postgressql-and-pgadmin-in-centos-8/)

[Kattava asennusohje](https://www.enterprisedb.com/edb-docs/static/docs/epas/12/EDB_Postgres_Advanced_Server_Installation_Guide_Linux_v12.pdf) 

| Tiedosto | Polku |
|---|---|
| pg_hba.comf | /var/lib/pgsql/12/data/pg_hba.conf |

## Käyttäjätunnukset
Tietokantapalvelimen pääkäyttötunnus `postgres` salasana `Q2werty`

PGAdmin käyttäjätunnus `42690@edu.raseko.fi` salasana `Q2werty`