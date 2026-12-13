# Wizytówka

Projekt zaliczeniowy – prosta strona-wizytówka przedstawiająca moje umiejętności.

## Zawartość

- `index.html` – struktura strony
- `style.css` – style (ciemny motyw, układ responsywny)

## Uruchomienie lokalnie

Wystarczy otworzyć plik `index.html` w przeglądarce.

## Publikacja na GitHub Pages

1. Wrzuć pliki do repozytorium na GitHubie.
2. Wejdź w **Settings → Pages**.
3. W sekcji *Build and deployment* wybierz **Deploy from a branch**, gałąź `main` i folder `/ (root)`.
4. Po chwili strona będzie dostępna pod adresem `https://TWOJ-LOGIN.github.io/NAZWA-REPOZYTORIUM/`.

## Domena

**Darmowa (domyślna):** `https://TWOJ-LOGIN.github.io/NAZWA-REPOZYTORIUM/`. Jeśli repozytorium nazwiesz `TWOJ-LOGIN.github.io`, adres będzie krótszy: `https://TWOJ-LOGIN.github.io/`.

**Własna domena (opcjonalnie):**
1. Kup domenę u dowolnego rejestratora.
2. W repozytorium utwórz plik `CNAME` zawierający tylko nazwę domeny, np. `moja-wizytowka.pl`.
3. U rejestratora dodaj rekordy DNS: `A` na adresy GitHub Pages (`185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`) lub `CNAME` wskazujący na `TWOJ-LOGIN.github.io` (dla `www`).
4. W **Settings → Pages → Custom domain** wpisz domenę i zaznacz *Enforce HTTPS*.

## Technologie

HTML5, CSS3
