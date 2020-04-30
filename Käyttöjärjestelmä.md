# CentOS 8
Koneeseen asennettiin CentOS 8.1.1911, 64-bittisenä.

Asennuksen jälkeen lisättiin `Open VM Tools` komennolla.

`sudo yum install open-vm-tools`


## Webmin-Hallinta
Virtuaalikoneeseen asennettiin Webmin-hallintasovellus. 

`sudo nano /etc/yum.repos.d/webmin.repo`

Liitä tiedostoon seuraava:

`name=Webmin Distribution Neutral
#baseurl=https://download.webmin.com/download/yum
mirrorlist=https://download.webmin.com/download/yum/mirrorlist
enabled=1`

Tuo avain:

`sudo rpm --import http://www.webmin.com/jcameron-key.asc`

Asenna:

`sudo dnf install webmin`


