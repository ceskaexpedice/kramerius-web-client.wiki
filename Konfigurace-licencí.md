Příklad kompletní konfigurace klineta
```
var APP_GLOBAL = {
  share_url: "https://dnnt.mzk.cz/uuid/${UUID}",
  ga: "UA-74530605-2",
  enablePeriodicalVolumesYearsLayout: true,
  enablePeriodicalIsssuesCalendarLayout: true,
  defaultPeriodicalVolumesLayout: "years",
  defaultPeriodicalIssuesLayout: "calendar",
  publicFilterDefault: false,
  bigHomeLogo: true,
  hideHomeTitle: false,
  advancedSearch: false,
  newestAll: true,
  aboutPage: {
    cs: '/assets/shared/about.cs.html',
    en: '/assets/shared/about.en.html',
  },
  footer: {
    cs: '/assets/shared/footer.cs.html',
    en: '/assets/shared/footer.cs.html',
  },
  actions: {
    pdf: 'public',
    print: 'public',
    jpeg: 'public',
    text: 'public',
    citation: 'always',
    metadata: 'always',
    share: 'always',
    selection: 'public',
    crop: 'public'
  },
  krameriusList: [
    {
      title: 'Moravská zemská knihovna',
      code: "mzk",
      logo: 'https://dnnt.mzk.cz/assets/shared/logo.png',
      url: 'https://dnnt.mzk.cz',
      iiif: true,
      richCollections: true,
      joinedDoctypes: true,
      lemmatization: false,
      mapSearch: true,
      customRightMessage: true,
      doctypes: ['monograph', 'periodical', 'map', 'graphic', 'archive', 'manuscript', 'oldprintomnibusvolume'],
      filters: ['accessibility', 'licences', 'doctypes', 'authors', 'keywords', 'geonames', 'collections', 'locations', 'languages'],
      hiddenLocks: false,
      auth: {
        logoutUrl: 'https://dnnt.mzk.cz/Shibboleth.sso/Logout',
        loginUrl: 'https://dnnt.mzk.cz/podminky-zpristupneni'
      },
      licences: {
        dnnto: {
          label: {
            cs: 'Díla nedostupná na trhu',
            en: 'Out of Commerce Works'
          },
          message: {
            cs: '/assets/shared/licences/dnnto.cs.html',
            en: '/assets/shared/licences/dnnto.en.html'
          },
          bar: true,
          actions: {
            pdf: true,
            print: true,
            jpeg: true,
            text: true,
            citation: true,
            metadata: true,
            share: true,
            selection: true,
            crop: true
          },
          watermark: {
            defaultText: 'DNNT',
            color: 'rgba(0, 0, 0, 0.3)',
            fontSize: 16,
            rowCount: 3,
            colCount: 5,
            probability: 75
          }
        },
        _private: {
          label: {
            cs: 'Dokument není veřejně dostupný',
            en: 'The document is not publicly accessible'
          },
          message: {
            cs: '/assets/shared/licences/_private.cs.html',
            en: '/assets/shared/licences/_private.en.html'
          }
        }
      }
    }
  ]
}

```


Nastavení url pro přihlášení a odhlášení je pro Každého Krameria zvlášť v `APP_GLOBAL.krameriusList`

```
auth: {
  logoutUrl: 'https://dnnt.mzk.cz/Shibboleth.sso/Logout',
  loginUrl: 'https://dnnt.mzk.cz/podminky-zpristupneni'
}
```

`auth.loginUrl` je možné parametrizovat přes placeholder `${LANG}`, který se nahradí kódem právě používaného jazyka.
Např.
```
loginUrl: 'https://dnnt.mzk.cz/podminky-zpristupneni-${LANG}'
// https://dnnt.mzk.cz/podminky-zpristupneni-en
// https://dnnt.mzk.cz/podminky-zpristupneni-cs
```
Nebo
```
loginUrl: 'https://dnnt.mzk.cz/podminky-zpristupneni/${LANG}.html'
// https://dnnt.mzk.cz/podminky-zpristupneni/en.html
// https://dnnt.mzk.cz/podminky-zpristupneni/cs.html
```

Konfigurace licencí je pro Každého Krameria zvlášť v `APP_GLOBAL.krameriusList`
Pro každou požadovanou licenci se v `licences` nastaví přes klíč s identifikátorem licence různé parametry licence, např.

```
dnnto: {
  label: {
    cs: 'Díla nedostupná na trhu',
    en: 'Out of Commerce Works'
  },
  message: {
    cs: '/assets/shared/licences/dnnto.cs.html',
    en: '/assets/shared/licences/dnnto.en.html'
  },
  bar: true,
  actions: {
    pdf: true,
    print: true,
    jpeg: true,
    text: true,
    citation: true,
    metadata: true,
    share: true,
    selection: true,
    crop: true
  },
  watermark: {
    defaultText: 'DNNT',
    color: 'rgba(0, 0, 0, 0.3)',
    fontSize: 16,
    rowCount: 3,
    colCount: 5,
    probability: 75
  }
}
```
Jednotlivé parametry
* label - název licence v češtině a angličtině
* message - odkaz na html hlášk licence v češtině a angličtině
* bar - zobrazení lišty v prohlížečce
* actions - zobrazení tlačítek pro akce, pokud jsou uvedeny, tak přebijí ty globálně nastavené `APP_GLOBAL.actions` 
* watermark - nastavení watermarku na obrázku


Taky hlášky k neveřejného dokumentu můžu nastavit stejným způsobem jako licence přes klíč `_private`
```
_private: {
  label: {
    cs: 'Dokument není veřejně dostupný',
    en: 'The document is not publicly accessible'
  },
  message: {
    cs: '/assets/shared/licences/_private.cs.html',
    en: '/assets/shared/licences/_private.en.html'
  }
}
```


