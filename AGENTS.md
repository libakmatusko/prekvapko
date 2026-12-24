# Pokyny pre agentov

## Projekt

Toto je statická stránka určená pre GitHub Pages. Nepoužívaj framework, build systém ani externé runtime závislosti, pokiaľ si to používateľ výslovne nevyžiada.

## Štruktúra

- `index.html` — HTML a hlavný obsah stránky
- `styles.css` — štýly
- `script.js` — voliteľná JavaScriptová logika
- `assets/` — obrázky, fonty a ďalšie statické súbory
- `assets/images/` — obrázky

## Pravidlá

- Zachovaj responzívny dizajn a základnú prístupnosť.
- Používaj sémantické HTML a atribúty `alt` pri obrázkoch.
- Cesty k súborom píš relatívne, aby stránka fungovala aj z repozitárového podadresára.
- Nepoužívaj tajomstvá, API kľúče ani citlivé údaje.
- Rob malé, presné zmeny a neodstraňúvaj súbory bez požiadavky.
- Aktualizuj dokumentáciu priamo súvisiacu so zmenou.

## Overenie

Pred dokončením skontroluj HTML/CSS/JavaScript a uisti sa, že lokálne odkazy na súbory existujú. Na jednoduchú lokalnú prevádzku možno spustiť:

```powershell
python -m http.server 8000
```

Potom stránku otvor na `http://localhost:8000/`.

## GitHub Pages

V `Settings > Pages` nastav vetvu `main` a zdroj `/root`. Nie je potrebný build proces.
