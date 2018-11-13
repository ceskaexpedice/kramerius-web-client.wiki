# Nasazení klienta

## Instalace
1. Stáhněte zip archiv
[zde](https://github.com/ceskaexpedice/kramerius-web-client/releases/download/v1.1.0/kramerius-web-client.zip)
2. Obsah archivu nahrajte do složky, na kterou máte nasměrovaný web server s doménou pro klinta.

## Konfigurace klienta
V souboru u `/assets/globals.js` nastavte proměnné
1. **APP_GLOBAL.title** Titulek na hlavní stránce a v navbaru, např. 'Moravská zemská knihovna'
2. **APP_GLOBAL.logo** Logo na hlavní stránce a v navbaru, např. 'http://registr.digitalniknihovna.cz/libraries/mzk/logo'
3. **APP_GLOBAL.url** Url Krameria, např. 'https://kramerius.mzk.cz'
4. **APP_GLOBAL.share_url** Šablona pro persistentní odkazy, např. http://mzk.kramerius.rychtar.cloud/uuid/${UUID}, není-li vyplněno, použije se DOMENA_KLIENTA/uuid/${UUID}. Pokud nemáte klinta v rootu, pak použijte DOMENA_KLIENTA/CESTA_KE_KLIENTOVI/uuid/${UUID}.
4. **APP_GLOBAL.ga** Google Analytics Tracking Id, např. 'UA-65303593-14'
5. **APP_GLOBAL.richCollections** Vlastní stránka pro seznam sbírek (vyžaduje přidělení obrázků a popisů ke sbírkám).
6. **APP_GLOBAL.joinedDoctypes** Pokud máte solr ve verzi 6 a vyšši, pak _true_, jinak _false_.
7. **APP_GLOBAL.enablePeriodicalVolumesYearsLayout** (true|false) Povolit/zakázat zobrazení přes roky u seznamu ročníků
8. **APP_GLOBAL.enablePeriodicalIsssuesCalendarLayout** (true|false) Povolit/zakázat zobrazení přes kalenář u seznamu čísel
9. **APP_GLOBAL.defaultPeriodicalVolumesLayout** (grid|years) Výchozí zobrazení u seznamu ročníků
10. **APP_GLOBAL.defaultPeriodicalIssuesLayout** (grid|calendar) Výchozí zobrazení u seznamu čísel

## Konfigurace web serveru
Je potřeba přesměrovat všechny requesty na neexistující stránky na stránku /index.html (aplikace se ve skutečnosti skládá pouze z této jediné stránky).


### Apache
V adresáři s aplikací vytvořit soubor .htaccess s následujícím obsahem

```
RewriteEngine On

# If the request is a file, folder or symlink that exists, serve it up
RewriteCond %{REQUEST_FILENAME} -s [OR]
RewriteCond %{REQUEST_FILENAME} -l [OR]
RewriteCond %{REQUEST_FILENAME} -d
RewriteRule ^(.+)$ - [S=1]

# otherwise, serve your index.html app
RewriteRule ^(.+)$ /index.html
```

### Nginx
V /etc/nginx/sites-enabled/default
Přidat do definice serveru:

```
location / {
  try_files $uri $uri/ /index.html;
}
```

Např.
```
server {
  listen 80 default_server;
  listen [::]:80 default_server;
  root /home/kramerius/client;
  index index.html;
  server_name kramerius.example.com;
  location / {
    try_files $uri $uri/ /index.html;
  }
}
```







