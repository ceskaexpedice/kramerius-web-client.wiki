# Nasazení klienta

## Instalace
1. Stáhněte zip archiv
[zde](https://github.com/ceskaexpedice/kramerius-web-client/releases/download/v1.7.10/kramerius-web-client.zip)

2. Obsah archivu nahrajte do složky, na kterou máte nasměrovaný web server s doménou pro klienta.

## Konfigurace klienta
Ve složce `/assets/` vytvořte složku `shared`, kde budete mít všechny vlastní lokální soubory, zejména:
*  `/assets/shared/favicon.ico` - favicon webu
* `/assets/shared/style.css` - vlastní styly. Pokud možno nepoužívejte pro přestylování aplikace, ale pro stylování vlastních stránek (stránka s informacemi, patička)
*  `/assets/shared/globals.js` - konfigurační soubor

### globals.js

V souboru u `/assets/shared/globals.js` nastavte proměnné
1. **APP_GLOBAL.share_url** Šablona pro persistentní odkazy, např. http://mzk.kramerius.rychtar.cloud/uuid/${UUID}, není-li vyplněno, použije se DOMENA_KLIENTA/uuid/${UUID}. Pokud nemáte klienta v rootu, pak použijte DOMENA_KLIENTA/CESTA_KE_KLIENTOVI/uuid/${UUID}.
Pokud má klient přístup k více Krameriům, pak např. http://kramerius.rychtar.cloud/${KRAMERIUS}/uuid/${UUID}
2. **APP_GLOBAL.ga** Google Analytics Tracking Id, např. 'UA-65303593-14'
3. **APP_GLOBAL.enablePeriodicalVolumesYearsLayout** (true|false) Povolit/zakázat zobrazení přes roky u seznamu ročníků
4. **APP_GLOBAL.enablePeriodicalIsssuesCalendarLayout** (true|false) Povolit/zakázat zobrazení přes kalendář u seznamu čísel
5. **APP_GLOBAL.defaultPeriodicalVolumesLayout** (grid|years) Výchozí zobrazení u seznamu ročníků
6. **APP_GLOBAL.defaultPeriodicalIssuesLayout** (grid|calendar) Výchozí zobrazení u seznamu čísel
7. **APP_GLOBAL.dnnt** Viz níž *Nastavení DNNT*
8. **APP_GLOBAL.bigHomeLogo** (true|false) Velké logo na hlavní stránce
9. **APP_GLOBAL.hideHomeTitle** (true|false) Pokud true, pak se skryje název na hlavní stránce (pouze v kombinaci s velkým logem a jedním Krameriem)
10. **APP_GLOBAL.publicFilterDefault** (true|false) Výchozí stav zaškrtávátka *Pouze veřejné*
11. **APP_GLOBAL.aboutPage** Viz níž *Stránka s informacemi*
12. **APP_GLOBAL.faqPage** Viz níž *Stránka s FAQ*
13. **APP_GLOBAL.footer** Viz níž *Patička na hlavní stránce*
14. **APP_GLOBAL.advancedSearch** (true|false) Pokročilé vyhledávání *(EXPERIMENTÁLNÍ)*
15. **APP_GLOBAL.newestAll** (true|false) Na hlavní stránce v záložce *Nejnovější* se zobrazí i neveřejné dokumenty
16. **APP_GLOBAL.showMetadata** ('allways'|'never'|'public') Viditelnost tlačítka pro zobrazení metadata
17. **APP_GLOBAL.showCitation** ('allways'|'never'|'public') Viditelnost tlačítka pro zobrazení citace
18. **APP_GLOBAL.showSharing** ('allways'|'never'|'public') Viditelnost tlačítka pro zobrazení sdílení
19. **APP_GLOBAL.showPdfGeneration** ('allways'|'never'|'public') Viditelnost tlačítka pro stažení PDF
20. **APP_GLOBAL.showPrintPreparation** ('allways'|'never'|'public') Viditelnost tlačítka pro přípravu k tisku
21. **APP_GLOBAL.showPageJpeg** ('allways'|'never'|'public') Viditelnost tlačítka pro zobrazení JPEG stránky
22. **APP_GLOBAL.showPageOcr** ('allways'|'never'|'public') Viditelnost tlačítka pro zobrazení TXT stránky
23. **APP_GLOBAL.showTextSelection** ('allways'|'never'|'public') Viditelnost tlačítka pro výběr textu na stránce
24. **APP_GLOBAL.showImageCrop** ('allways'|'never'|'public') Viditelnost tlačítka pro výřez obrázku
25. **APP_GLOBAL.krameriusList** Seznam dostupných Krameriů. Pokud bude v seznamu více než jeden Kramerius, pak bude klient fungovat v režimu více Krameriů. Na Hlavní stránce půjde Kramerius vybrat přes logo a cesta url bude začínat kódem Krameria.
Každý Kramerius v seznamu je definovaný následujícími atributy.

    a. **title** Titulek na hlavní stránce a v navbaru, např. 'Moravská zemská knihovna'
    
    b. **subtitle** Podtitulek na hlavní stránce, např. 'Digitální knihovna Kramerius'

    c. **code** Kód Krameria použitý v režimu více Krameriů, např. 'mzk'

    d. **logo** Logo v navbaru, např. 'http://registr.digitalniknihovna.cz/libraries/mzk/logo'

    e. **logoHome** Logo na hlavní stránce (pokud není použito, použije se **logo**)

    f. **url** Url Krameria, např. 'https://kramerius.mzk.cz'

    g. **richCollections** (true|false) Vlastní stránka pro seznam sbírek (vyžaduje přidělení obrázků a popisů ke sbírkám).

    h. **joinedDoctypes** (true|false) Pokud máte solr ve verzi 6 a vyšší, pak _true_, jinak _false_.
    
    i. **lemmatization** (true|false) Kramerius podporuje lemmatizaci.
    
    j. **iiif** (true|false) Kramerius podporuje IIIF Image API.

    k. **customRightMessage** (true|false) Používat *rightMsg* hlášku z Krameria u neveřejného dokumentu.

    l. **doctypes** seznam typů dokumentu u hledání, např. ['monograph', 'periodical', 'map', 'sheetmusic']

    m. **filters** , seznam polí které lze procházet a filtrovat, např. ['accessibility', 'doctypes', 'authors', 'keywords', 'geonames', 'collections', 'locations', 'languages']

    n. **dnntFilter**  (true|false) Filtr **Díla nedostupná na trhu** u Dostupnosti

    o. **originLink**  (true|false) Odkaz na **Původ titulu**

    p. **hiddenLocks**  (true|false) Schování zámečků

    q. **mapSearch**  (true|false) Možnost použít hledání přes pozici na mapě

### Stránka s informacemi
V konfiguraci klienta se nastaví cesty k html souborům s informacemi v češtině a angličtině:
```
APP_GLOBAL.aboutPage: {
    cs: '/assets/shared/about.cs.html',
    en: '/assets/shared/about.en.html'
}
```
Používejte jen základní html tagy (h3,h4,h5,p,a,i,b, ...) pro definici struktury a obsahu. Dokument nestylujte, zobrazení nechte na klientovi.

Stránka s informacemi není povinná. Pokud v konfiguraci **APP_GLOBAL.aboutPage** neuvedete, pak v toolbaru odkaz na informace nebude.

### Stránka s FAQ
V konfiguraci klienta se nastaví cesty k html souborům s informacemi v češtině a angličtině:
```
APP_GLOBAL.aboutPage: {
    cs: '/assets/shared/faq.cs.html',
    en: '/assets/shared/faq.en.html'
}
```
Používejte jen základní html tagy (h3,h4,h5,p,a,i,b, ...) pro definici struktury a obsahu. Dokument nestylujte, zobrazení nechte na klientovi.

Stránka s FAQ není povinná. Pokud v konfiguraci **APP_GLOBAL.faqPage** neuvedete, pak v toolbaru odkaz na FAQ nebude.

### Patička na hlavní stránce
V konfiguraci klienta se nastaví cesty k html souborům pro patičku na hlavní stránce v češtině a angličtině:
```
APP_GLOBAL.footer: {
    cs: '/assets/shared/footer.cs.html',
    en: '/assets/shared/footer.en.html'
}
```
Patička na hlavní stráce není povinná. Pokud patičku nechcete, pak v konfiguraci **APP_GLOBAL.footer** nevyplňujte.

### Nastavení DNNT
Příklad konfigurace DNNT
```
APP_GLOBAL.dnnt: {
    logoutUrl: 'https://dnnt.mzk.cz/Shibboleth.sso/Logout',
    loginUrl: 'https://dnnt.mzk.cz/Shibboleth.sso/Login',
    watermarkColor: 'rgba(0, 0, 0, 0.6)',
    watermarkFontSize: 16,
    watermarkRowCount: 3,
    watermarkColCount: 4,
    watermarkProbability: 50
  }
```

### Příklad konfigurace

```
var APP_GLOBAL = {
  share_url: "http://mzk.kramerius.rychtar.cloud/uuid/${UUID}",
  ga: 'UA-65303593-14',
  enablePeriodicalVolumesYearsLayout: true, 
  enablePeriodicalIsssuesCalendarLayout: true,
  defaultPeriodicalVolumesLayout: "years",
  defaultPeriodicalIssuesLayout: "calendar",
  publicFilterDefault: false,
  dnnt: false,
  bigHomeLogo: false,
  hideHomeTitle: false,
  aboutPage: {
    cs: '/assets/shared/about.cs.html',
    en: '/assets/shared/about.en.html'
  },
  faqPage: {
    cs: '/assets/shared/faq.cs.html',
    en: '/assets/shared/faq.en.html'
  },
  footer: {
    cs: '/assets/shared/footer.cs.html',
    en: '/assets/shared/footer.en.html'
  },
  showMetadata: 'allways', // allways | never | public
  showCitation: 'allways', // allways | never | public
  showSharing: 'allways', // allways | never | public
  showPdfGeneration: 'allways', // allways | never | public
  showPrintPreparation: 'allways', // allways | never | public
  showPageJpeg: 'allways', // allways | never | public
  showPageOcr: 'allways', // allways | never | public
  showTextSelection: 'allways', // allways | never | public
  showImageCrop: 'allways', // allways | never | public
  krameriusList: [
    {
      title: 'Moravská zemská knihovna',
      subtitle: 'Digitální knihovna Kramerius',
      code: 'mzk',
      logo: 'https://registr.digitalniknihovna.cz/libraries/mzk/logo',
      url: 'https://kramerius.mzk.cz',
      richCollections: true,
      joinedDoctypes: true,
      lemmatization: false,
      iiif: true,
      customRightMessage: true,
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







