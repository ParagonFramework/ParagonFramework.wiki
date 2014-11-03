#### Useful Infos
Pfad zu Konstanten von Pimcore:
```
/pimcore/config/texts/startup.php
```

#### Config Kopieren

##### copy-file.sh erstellen (Terminal)
- nano copy-file.sh
- Dateiinhalt
```bash
#!/bin/bash

cd /var/www/website/var/plugins/
mkdir -p ParagonFramework
cp /var/www/plugins/ParagonFramework/static/json/config.json /var/www/website/var/plugins/ParagonFramework/config.json
```
- Strg + O (Speichern im nano mit `Strg + O`)

##### Kopieren (Terminal)

```bash
sh copy-file.sh
```
##### New database connection to raspberry pi

```bash
sudo nano /var/www/website/var/config/system.xml
```
```xml
<database>
    <adapter>Mysqli</adapter>
    <params>
      <host>10.20.99.142</host>
      <!-- <host>193.170.192.154</host> -->
      <!-- <host>localhost</host> -->
      <username>pimcore</username>
      <password>WaterworksFL0W</password>
      <dbname>pimcore</dbname>
      <port>3306</port>
    </params>
  </database>
```
