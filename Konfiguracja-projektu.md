Projekt został stworzony przy pomocy narzędzia Webpack oraz Babel.

* wszystkie pakiety są zdefiniowane w pliku package.json.
* plik konfiguracji Babel znajduję się w pliku .babelrc
* plik konfiguracji Webpack znajduję się w pliku webpack.config.js

## Odpalanie projektu
Aby uruchomić projekt lokalnie należy wpisać w terminalu:
```bash
npm start
```

## Budowanie projektu
Aby zbudować projekt do wersji produkcyjnej należy wpisać w terminalu:
```bash
npm build
```

## Testy jednostkowe
Do testowania używamy narzędzia Enzyme oraz frameworku Jest. Jeżeli chcemy uruchomić wszystkie testy należy wpisać w terminalu:
```bash
npm test
```

## Instalowanie pakietów po pobraniu zmian w projekcie
Po pobraniu zmian w projekcie odpowiednie pakiety zostaną zainstalowane po wpisaniu w terminalu komendy:
```bash
npm install
```