Nastavení úvodní strany Krameria lze pro konkrétní knihovnu nastavit v **APP_GLOBAL.krameriusList**:

## Logo, title, subtitle

<img width="500" alt="logo, title a subtitle" src="https://github.com/ceskaexpedice/kramerius-web-client/assets/3939120/68ee7be8-c7c1-4384-a13b-2ff4cda4fcb2">

**logo** - odkaz na obrázek

**title** - hlavní název bez rozlišení jazyka

**subtitle** - podnázev bez rozlišení jazyka
```
logo: 'https://kramerius.k7-test.mzk.cz/assets/shared/img/logo_mzk.png',
title: 'Moravská zemská knihovna K7',
subtitle: 'Knihy. Noviny. Časopisy. Mapy. Noty. Obrázky. Fotografie.'
```
**titles** - hlavní název s rozlišením jazyka, v případě použití titles není potřeba mít **title**

**subtitles** - podnázev s rozlišením jazyka, v případě použití subtitles není potřeba mít **subtitle**

```
titles: {
    'cs': 'Moravská zemská knihovna',
    'en': 'Moravian Library',
    'de': 'Mährische Landesbibliothek'
},
subtitles: {
    'cs': '"Knihy. Noviny. Časopisy. Mapy. Noty. Obrázky. Fotografie."',
    'en': '"Books. Newspapers. Magazines. Maps. Sheet music. Pictures. Photographs."',
    'de': '"Bücher. Zeitungen. Zeitschriften. Karten. Noten. Bilder. Fotografien."',
}
```
## Kurátorská klíčová slova

<img width="973" alt="Snímek obrazovky 2023-11-23 v 16 58 05" src="https://github.com/ceskaexpedice/kramerius-web-client/assets/3939120/b12c2908-22b8-4b4a-9a1b-2bc8b8588bda">

**curatorKeywords** - kurátorská klíčová slova jsou předchystané dotazy, které lze použít pro zmapování obsahu digitální knihovny nebo představení zajímavých dotazů, které pomohou nově příchozímu uživateli prozkoumat její obsah. Kurátor je připraví tak, že v digitální knihovně pomocí faset či hledání vyrobí dotaz a z adresního řádku zkopíruje část **za otazníkem**. 

Např:

<img width="577" alt="Snímek obrazovky 2023-11-23 v 17 26 36" src="https://github.com/ceskaexpedice/kramerius-web-client/assets/3939120/bb1ef352-57e8-471e-9ecf-541903603efa">

=> `query: 'genres=Portréty&doctypes=graphic&from=0&to=1700'`


```
curatorKeywords: [
    {
        query: 'authors=Čapek, Karel',
        cs: 'Karel Čapek'
    },
    {
        query: 'keywords=Sochy&geonames=Brno%20(Česko)&doctypes=graphic',
        cs: 'Brněnské sochy',
        en: 'Brno sculptures',
        de: 'Brünner Skulpturen'
    },
    {
        query: 'languages=ger&doctypes=monograph',
        cs: 'Knihy v němčině',
        en: 'Books in german',
        de: 'Bücher in Deutsch'
    },
    {
        query: 'geonames=Lidická%20ulice%20(Brno,%20Česko)&doctypes=graphic&from=1800&to=1900',
        cs: 'Ulice Lidická v 19.století'
    },
    ...
]
```

## Kurátorské seznamy, vzhled karet na úvodní straně

<img width="1032" alt="Snímek obrazovky 2023-11-23 v 17 10 32" src="https://github.com/ceskaexpedice/kramerius-web-client/assets/3939120/c082b70f-e0b9-4abf-be64-e85dd394021a">

**curatorListsCardsVertical** - hodnota true/false, `true` nastaví vertikální zjednodušené karty na úvodní straně, `false` ponechá klasické karty

**curatorLists** - jméno kurátorského seznamu s rozlišením jazyka a seznam uuid, pořadí karet je zachováno podle pořadí uuid v seznamu

```
curatorListsCardsVertical: true,
curatorLists: [
    {
        cs: 'Brněnská nádhera',
        en: 'Brno splendor',
        de: 'Brünner Pracht',
        content: ['uuid:41007b1c-e561-4872-a554-72b99f325998', 'uuid:c2b9d809-9428-441e-a0a7-1ef99a93cacb','uuid:5c4c241b-b0f2-4273-b7bf-e9b2fe7d1c67','uuid:44782ca9-058e-4d65-bd3a-57b74e66d425','uuid:683fd871-4bc3-4090-844c-ecfc75357246','uuid:d6762c56-29a6-4471-8748-c60dcb3928ea','uuid:32f8291b-cee5-4386-a121-b79115adbe27','uuid:5bddb92a-852f-458b-9c63-d7a07c2ad596','uuid:b1f93b1c-fe10-4e8f-aceb-039a90fa1c73', 'uuid:ee64d0a1-46d2-4070-8a0e-b84f975cfa57']
    }
    {
        cs: 'Historické kalendáře',
        en: 'Historical calendars',
        de: 'Historische Kalender',
        content: ['uuid:fc47b5b0-5939-11ee-a4ef-005056825209', 'uuid:2f21a790-5929-11ee-a4ef-005056825209', 'uuid:f4af7180-6cd0-11ee-8574-005056825209', 'uuid:14f8e0c0-6cd6-11ee-8574-005056825209', 'uuid:df376d60-66a6-11ee-9ac7-5ef3fc9bb22f', 'uuid:bcbe85f0-4b00-11ee-b8f0-005056827e52', 'uuid:accf36b0-4af8-11ee-b8f0-005056827e52', 'uuid:edf42280-ef2d-11ed-b48f-005056827e51', 'uuid:bcbe85f0-4b00-11ee-b8f0-005056827e52' ]
    },
    ...
]
```

## Karty - Navštívené / Nejnovější / Doporučené 

