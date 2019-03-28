# Nasazení klienta

## Instalace
1. Stáhněte zip archiv
[zde](https://github.com/ceskaexpedice/kramerius-web-client/releases/download/v1.2.6/kramerius-web-client.zip)
2. Obsah archivu nahrajte do složky, na kterou máte nasměrovaný web server s doménou pro klinta.

## Konfigurace klienta
V souboru u `/assets/globals.js` nastavte proměnné
1. **APP_GLOBAL.share_url** Šablona pro persistentní odkazy, např. http://mzk.kramerius.rychtar.cloud/uuid/${UUID}, není-li vyplněno, použije se DOMENA_KLIENTA/uuid/${UUID}. Pokud nemáte klinta v rootu, pak použijte DOMENA_KLIENTA/CESTA_KE_KLIENTOVI/uuid/${UUID}.
Pokud má klient přístup k více Krameriům, pak např. http://kramerius.rychtar.cloud/${KRAMERIUS}/uuid/${UUID}
2. **APP_GLOBAL.ga** Google Analytics Tracking Id, např. 'UA-65303593-14'
3. **APP_GLOBAL.enablePeriodicalVolumesYearsLayout** (true|false) Povolit/zakázat zobrazení přes roky u seznamu ročníků
4. **APP_GLOBAL.enablePeriodicalIsssuesCalendarLayout** (true|false) Povolit/zakázat zobrazení přes kalenář u seznamu čísel
5. **APP_GLOBAL.defaultPeriodicalVolumesLayout** (grid|years) Výchozí zobrazení u seznamu ročníků
6. **APP_GLOBAL.defaultPeriodicalIssuesLayout** (grid|calendar) Výchozí zobrazení u seznamu čísel
7. **APP_GLOBAL.dnnt** (true|false) DNNT
8. **APP_GLOBAL.bigHomeLogo** (true|false) Velké logo na hlavní stránce
9. **APP_GLOBAL.publicFilterDefault** (true|false) Výchozí stav zaškrtávátka *Pouze veřejné*
10. **APP_GLOBAL.aboutPage** Viz níž *Stránka s informacemi*
11. **APP_GLOBAL.krameriusList** Seznam dostupných Krameriů. Pokud bude v seznamu více než jeden Kramerius, pak bude klient fungovat v režimu více Krameriů. Na Hlavní stránce půjde Kramerius vybrat přes logo a cesta url bude začínat kódem Krameria.
Každý Kramerius v seznamu je definovaný následujícími atributy.

    a. **title** Titulek na hlavní stránce a v navbaru, např. 'Moravská zemská knihovna'

    b. **code** Kód Krameria použitý v režimu více Krameriů, např. 'mzk'

    c. **logo** Logo v navbaru, např. 'http://registr.digitalniknihovna.cz/libraries/mzk/logo'

    d. **logoHome** Logo na hlavní stránce (pokud není použito, použije se **logo**)

    e. **url** Url Krameria, např. 'https://kramerius.mzk.cz'

    f. **richCollections** (true|false) Vlastní stránka pro seznam sbírek (vyžaduje přidělení obrázků a popisů ke sbírkám).

    g. **joinedDoctypes** (true|false) Pokud máte solr ve verzi 6 a vyšši, pak _true_, jinak _false_.
    
    h. **lemmatization** (true|false) Kramerius podporuje lemmatizaci.
    
    i. **iiif** (true|false) Kramerius podporuje IIIF Image API.

    j. **doctypes** seznam typů dokumentu u hledání, např ['monograph', 'periodical', 'map', 'sheetmusic']

    k. **filters** , seznam polí které lze procházet a filtrovat, např ['accessibility', 'doctypes', 'authors', 'keywords', 'geonames', 'collections', 'locations', 'languages']


### Stránka s informacemi
V konfiguraci klienta se nastaví cesty k html souborům s informacemi v češtine a angličtině:
```
APP_GLOBAL.aboutPage: {
    cs: '/assets/pages/about.cs.html',
    en: '/assets/pages/about.en.html',
}
```
Součástí klienta jsou ukázkové soubory pro NKP a KNAV
* /assets/pages/knav.about.cs.html
* /assets/pages/knav.about.en.html
* /assets/pages/nkp.about.cs.html
* /assets/pages/nkp.about.en.html

Používejte jen základní html tagy (h3,h4,h5,p,a,i,b, ...) pro definici struktury a obsahu. Dokument nestylujte, zobrazení nechte na klientovi.

Stránka s informacemi není povinná. Pokud v konfiguraci **APP_GLOBAL.aboutPage** neuvedete, pak v toolbaru odkaz na informace nebude.

### Příklad konfigurace

```
var APP_GLOBAL = {
  share_url: "http://mzk.kramerius.rychtar.cloud/uuid/${UUID}",
  ga: 'UA-65303593-14',
  enablePeriodicalVolumesYearsLayout: true, 
  enablePeriodicalIsssuesCalendarLayout: true,
  defaultPeriodicalVolumesLayout: "years"
  defaultPeriodicalIssuesLayout: "calendar"
  publicFilterDefault: false,
  dnnt: false,
  bigHomeLogo: false,
  aboutPage: {
    cs: '/assets/pages/mzk.about.cs.html',
    en: '/assets/pages/mzk.about.en.html',
  },
  krameriusList: [
    {
      title: 'Moravská zemská knihovna',
      code: 'mzk',
      logo: 'https://registr.digitalniknihovna.cz/libraries/mzk/logo',
      url: 'https://kramerius.mzk.cz',
      richCollections: true,
      joinedDoctypes: true,
      lemmatization: false,
      iiif: true,
      doctypes: ['monograph', 'periodical', 'map', 'graphic', 'archive', 'manuscript', 'soundrecording', 'sheetmusic'],
      filters: ['accessibility', 'doctypes', 'authors', 'keywords', 'geonames', 'collections', 'locations', 'languages']
    }
  ]
}

```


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







