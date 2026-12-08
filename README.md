# Tisztább napok

Játékos leszokás- és csökkentéskövető Android-alkalmazás Pöttyel, a kis lénnyel, aki a tiszta napjaidtól nő.

## Telepítés

1. Nyisd meg a **Releases** részt (jobb oldalt, vagy `…/releases`).
2. Töltsd le a legfrissebb `tisztabb-napok.apk` fájlt a telefonodra.
3. Nyisd meg, és engedélyezd a telepítést (első alkalommal a telefon megkérdezi, megbízol-e a forrásban).
4. Az alkalmazásban az **Emlékeztetők** résznél kapcsold be az értesítéseket.

Frissítéskor ugyanígy telepítsd az újabb APK-t a régi fölé, az adataid megmaradnak.

## Felépítés

- `www/index.html`: maga az alkalmazás (HTML + JS, egy fájl)
- `capacitor.config.json`: Capacitor beállítások
- `.github/workflows/build.yml`: minden `main` ágra küldött változás után automatikusan APK-t épít, és kiadja a Releases alatt
- `keystore/debug.keystore`: állandó aláírókulcs, hogy a frissítések a régi alkalmazás fölé települjenek
- `assets/`: ikon és nyitókép forrása
