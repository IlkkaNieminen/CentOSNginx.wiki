# Web-palvelin
www-palvelimeksi asennettiin NGINX 1.14

Asennus tapahtuu komennolla:

```
sudo yum install nginx
```

Palvelin otetaan käyttöön komennoilla:

```
sudo systemctl enable nginx
```

```
sudo systemctl start nginx
```

## Hakemistot
Web-sivujen juurihakemisto on `/usr/share/nginx/html` ja asetukset löytyvät `/etc/nginx/nginx.conf`-tiedostosta
