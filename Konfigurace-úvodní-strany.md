Nastavení úvodní strany Krameria lze pro konkrétní knihovnu nastavit v **APP_GLOBAL.krameriusList**:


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
