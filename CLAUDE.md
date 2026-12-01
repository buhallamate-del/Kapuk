# Kapuk – munkarend Claude-nak

- **A forrás a `src/`**. Az `index.html` generált fájl: soha ne szerkeszd kézzel. Módosítás után: `python3 build.py`. Ez a `src/00_shell.html`-be fűzi a `src/*.js` fájlokat névsorrendben, ezért új modulnál a fájlnév sorszáma határozza meg a betöltési sorrendet.
- **Minden commit előtt**: `python3 build.py`, majd `node tools/smoke.js`. Csak akkor mondd, hogy kész, ha ez kiírja: „OK – minden szint, boss, város és otthon betölt, nincs JS-hiba.”
- **Egyensúly-változásnál** (sebzés, HP, zsákmány, nehézség): mérés előtte és utána a bottal: `node tools/bot.js elotte` → változtatás → `node tools/bot.js utana`. Az eredmény a `tools/bot-results/` alá kerül: a `.json` gitignore-olt, az összesítő `.md` a repóba kerül. A két táblázatot hasonlítsd össze.
- **Képernyőkép egy jelenetről**: `node tools/shot.js kimenet.png "<előkészítő kód>"`. A felhasználó iPhone-ról dolgozik, ezért vizuális változásnál küldj képet, telefonos nézetben is.
- **Mentések**: a játék a böngésző localStorage-ában ment, régi mentéseknek migrálódniuk kell (a smoke.js ezt is ellenőrzi). Mentésformátum-változásnál írj migrációt.
- **Multiverzum**: a `univerzum-naplo` kulcsai és a `kp:` események más játékokkal közösek. Ne nevezd át őket.
- A tervek és döntések az `ELMELYITES.md` és az `ÖTLETEK.md` fájlokban vannak. Nagyobb változás előtt olvasd el őket.
- Kész munkánál PR-t nyiss a `main`-re, és add meg a linkjét. A beolvasztást a felhasználó végzi.
