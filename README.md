# Antstolio Giedriaus Jonausko kontora

Statinė vieno puslapio svetainė, paruošta įkelti į ISPConfig serverio `web` katalogą per FTP.

## Failų struktūra

```text
index.html
privatumo-politika.html
slapuku-politika.html
assets/
  css/style.css
  js/main.js
  images/hero.webp
  images/documents.webp
  images/office.webp
  images/klaipeda.webp
```

## Ką kelti į serverį

Į ISPConfig svetainės `web` katalogą kelkite:

- `index.html`
- `privatumo-politika.html`
- `slapuku-politika.html`
- visą `assets/` aplanką

## Kaip patikrinti

Atidarykite `index.html` naršyklėje arba paleiskite paprastą statinį serverį projekto aplanke:

```bash
python3 -m http.server 8080
```

Tada atidarykite `http://localhost:8080`.

Patikrinkite:

- ar veikia navigacijos nuorodos;
- ar mobiliajame dydyje atsidaro meniu;
- ar veikia DUK accordion;
- ar kontaktų mygtukai atidaro telefono, el. pašto ir žemėlapio veiksmus;
- ar politikos puslapiai atsidaro.

## Kaip pakeisti kontaktus

Kontaktiniai duomenys yra `index.html` faile, kontaktų sekcijoje ir footeryje. Taip pat patikrinkite JSON-LD bloką puslapio `<head>` dalyje.

Prieš paleidimą būtina patvirtinti:

- adresą;
- telefoną;
- el. paštą;
- darbo laiką.

## Kaip pakeisti nuotraukas

Pakeiskite failus `assets/images/` aplanke, palikdami tuos pačius pavadinimus:

- `hero.webp`
- `documents.webp`
- `office.webp`
- `klaipeda.webp`

Rekomenduojamas formatas: `.webp`, 1600-2200 px pločio, optimizuotas internetui.

## Naudotos nuotraukos

Nuotraukos parinktos iš Unsplash ir išsaugotos lokaliai:

- Hero: Arvydas Venckus, Klaipėdos senamiesčio krantinės vaizdas.
- Klaipėda: Piotr AMS, Klaipėdos miesto vaizdas.
- Biuras: Nastuh Abootalebi, modernus biuro interjeras.
- Dokumentai: Helloquence, dokumento pasirašymas.
