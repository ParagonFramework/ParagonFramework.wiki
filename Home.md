Welcome to Project Paragon Framework
---

#### [User documentation](User documentation)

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

#### Useful Links
+ GitHub
  - [pimcore Stack (Windows)](pimcore-stack-windows)
  - [pimcore Plugin Development](pimcore-development)
  - [pimcore Plugin Testing](pimcore-testing)
  - [Code Snippets](page-snippets)
  - [Tasklist Sprint2](Tasklist-Sprint2)

+ pimcore.org
  - [pimcore Wiki (COFWF)](http://www.pimcore.org/wiki/pages/viewpage.action?pageId=12124257)
  - [pimcore Issue Tracking](http://www.pimcore.org/issues)

+ localhost
  - [pimcore Plugin (Development)](http://localhost/plugin/ParagonFramework)
  - [pimcore (Development)](http://localhost/)