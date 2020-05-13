# CentOS 8
Koneeseen asennettiin CentOS 8.1.1911, 64-bittisenä.

Asennuksen jälkeen lisättiin `Open VM Tools` komennolla.

```
sudo yum install open-vm-tools
```


## Webmin-Hallinta
Virtuaalikoneeseen asennettiin Webmin-hallintasovellus. 

```
sudo nano /etc/yum.repos.d/webmin.repo
```

Liitä tiedostoon seuraava:

```
name=Webmin Distribution Neutral
#baseurl=https://download.webmin.com/download/yum
mirrorlist=https://download.webmin.com/download/yum/mirrorlist
enabled=1
```

Tuo avain:

```
sudo rpm --import http://www.webmin.com/jcameron-key.asc
```

Asenna:

```
sudo dnf install webmin
```

## Palomuuri
Järjestelmän oletuspalomuuriin `firewallD` asennettiin graafinen käyttöliittymä:

```
sudo yum install firewall-config`
```

### Palomuurin säännöt:

Palomuuriin tehtiin seuraavat sallivat säännöt:

| Sovellus | Protokolla | Lähdeosoite | Kohdeosoite | Sääntö |
|---|---|---|---|---|
| Nginx-webpalvelin | TCP 80 | any | 192.168.196.131/32 | allow |
| Webmin-hallinta | TCP10000 | any | 192.168.196.131/32 | allow |


