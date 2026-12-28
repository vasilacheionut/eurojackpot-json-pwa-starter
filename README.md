# Eurojackpot PWA

**Eurojackpot PWA** este o aplicație web progresivă (PWA) în limba română pentru vizualizarea, filtrarea și analiza extragerilor Eurojackpot.

Aplicația este construită fără framework-uri sau dependențe JavaScript în browser și poate funcționa offline după prima vizită. Datele sunt stocate local în `draws.json` și în memoria browserului.

**Demo public:** https://vasilacheionut.github.io/eurojackpot-json-pwa-starter/

> Acest proiect este un instrument statistic și educațional. Rezultatele generate nu oferă garanții de câștig la loto.

## Funcționalități

- Istoric complet al extragerilor, ordonat descrescător.
- Filtrare după an și după număr principal.
- Filtre avansate pentru:
  - numere pare și impare;
  - jumătățile intervalului 1–25 și 26–50;
  - paritatea cifrelor: `PP`, `PI`, `IP`, `II`;
  - distanța dintre cifre;
  - distanța dintre numere alăturate;
  - tranzițiile dintre cifrele marginale.
- Generator de combinații cu reguli pentru paritate, jumătăți și culori statistice.
- Bază opțională de numere pentru generarea variantelor dintr-un set redus.
- Excluderea combinațiilor identice extragerilor existente.
- Matrice cu frecvența fiecărui număr în selecția curentă.
- Temă întunecată și temă deschisă.
- Mod de afișare mărit.
- Instalare ca aplicație PWA pe desktop și mobil.
- Utilizare offline după activarea service workerului.
- Import, export și reîncărcare a unui fișier JSON local.

## Structura aplicației

- `index.html` — interfața și cele cinci secțiuni principale ale aplicației.
- `style.css` — stiluri responsive, teme și afișarea cardurilor.
- `app.js` — filtre, statistici, generator, stocare locală și gestionarea datelor.
- `draws.json` — istoricul extragerilor.
- `years-dates.json` — listele de date disponibile pe ani.
- `manifest.json` — configurarea PWA.
- `sw.js` — cache-ul și funcționarea offline.
- `scraper.py` — colectarea extragerilor de pe Eurojackpot.
- `validate_draws.py` — validarea integrității fișierului `draws.json`.

## Formatul datelor

Fișierul `draws.json` folosește următoarea structură:

```json
{
  "draws": [
    {
      "year": 2026,
      "date": "23.01.2026",
      "mainNumbers": [7, 14, 26, 31, 45],
      "euroNumbers": [3, 8]
    }
  ]
}
```

Reguli validate:

- `date` trebuie să fie în format `ZZ.LL.AAAA`.
- `year` trebuie să corespundă anului din dată.
- `mainNumbers` conține exact 5 numere unice între 1 și 50.
- `euroNumbers` conține exact 2 numere unice între 1 și 12.
- Nu trebuie să existe extrageri duplicate sau combinații repetate în mod anormal.

## Rulare locală

Aplicația folosește module browser și un service worker, deci este recomandată rularea printr-un server HTTP local, nu prin deschiderea directă a `index.html`.

```bash
python3 -m http.server 8000
```

Deschide apoi:

http://localhost:8000/

Pentru instalarea ca PWA pe un dispozitiv mobil, folosește un server HTTPS sau GitHub Pages.

## Validarea datelor

Rulează validarea locală cu:

```bash
python3 validate_draws.py
```

Scriptul verifică formatul datelor, numerele, intervalele, datele, anul, duplicatele și alte situații repetate suspecte.

## Actualizarea extragerilor

Scriptul `scraper.py` folosește Python și Playwright pentru a colecta extragerile din anul curent sau dintr-un interval de ani.

Instalează Playwright:

```bash
python3 -m pip install playwright
python3 -m playwright install chromium
```

Actualizează toate anii disponibile:

```bash
python3 scraper.py
```

Actualizează un singur an:

```bash
python3 scraper.py --years 2026
```

Actualizează un interval:

```bash
python3 scraper.py --years 2026-2022
```

Exemplu cu variabilă de mediu:

```bash
YEARS_RANGE=2026-2024 python3 scraper.py
```

Scriptul păstrează datele existente în `draws.json`, descarcă numai extragerile lipsă și actualizează `years-dates.json`.

## Publicare pe GitHub Pages

Aplicația poate fi publicată direct din branch-ul `main`:

1. Deschide repository-ul pe GitHub.
2. Accesează **Settings → Pages**.
3. La **Source**, alege **Deploy from a branch**.
4. Selectează branch-ul `main` și directorul `/ (root)`.
5. Salvează configurația.

Dacă sunt făcute modificări în service worker, crește valoarea `CACHE_NAME` din `sw.js` pentru a forța actualizarea cache-ului browserului.

## Depanare PWA

- Dacă o versiune veche continuă să fie afișată, descarcă cache-ul aplicației din instrumentele browserului sau renunță la înregistrarea service workerului și reîncarcă pagina.
- Dacă datele nu se încarcă, verifică dacă `draws.json` este accesibil și poate fi validat prin scriptul inclus.
- Pentru testarea offline, încarcă aplicația o dată online, apoi o redeschide fără conexiune.

## Tehnologii

- HTML5
- CSS3
- JavaScript fără framework
- Web App Manifest
- Service Workers
- Local Storage
- Python 3
- Playwright
