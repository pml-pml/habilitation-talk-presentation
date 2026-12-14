# Biblioteki prezentacji (wersja offline)

Prezentacja nie pobiera niczego z sieci: `index.html` wczytuje biblioteki z tego katalogu (14.12.2026),
a `css/presentation.css` – pismo Inter. Z systemu bierze tylko czcionkę szeryfową etykiet w rysunkach SVG
(`--math-serif`: STIX Two, Cambria Math, Times New Roman albo domyślna szeryfowa).

## reveal.js 6.0.2 (`reveal.js-6.0.2/`)

Pliki z pakietu npm `reveal.js@6.0.2`, katalog `dist/` (identyczne z dawnymi plikami z
`cdn.jsdelivr.net/npm/reveal.js@6.0.2/dist/`): `reset.css`, `reveal.css`, `reveal.js`,
`theme/moon.css`, `theme/dracula.css` (parametr `?theme=dracula`), `plugin/math.js`, `plugin/notes.js`,
`plugin/zoom.js`; licencja MIT w `LICENSE`.

Jedna zmiana: z `theme/moon.css` usunięty początkowy wiersz
`@import "https://fonts.googleapis.com/css?family=Lato:400,700,400italic,700italic";`.
Czcionka Lato motywu nie jest używana (`css/presentation.css` ustawia pismo Inter dla całej prezentacji),
a import z sieci bez połączenia opóźniałby wczytanie arkusza.

## MathJax 3.2.2 (`mathjax-3.2.2/`)

Pliki z pakietu npm `mathjax@3.2.2`, katalog `es5/`, tylko to, czego używa prezentacja:

- `es5/tex-mml-chtml.js` – składnik ładowany przez wtyczkę math (konfiguracja `mathjax3` w `index.html`);
- `es5/output/chtml/fonts/woff-v2/` – czcionki wzorów (wyjście CHTML);
- `es5/input/tex/extensions/` – rozszerzenia TeX ładowane automatycznie przy pierwszym użyciu
  nowego polecenia (obecne slajdy i notatki żadnego nie potrzebują).

Licencja Apache 2.0 w `LICENSE`. Pozostałe pliki pakietu (wyjście SVG, inne składniki, `sre/`, `a11y/`,
`ui/`) pominięte; sprawdzone przez wczytanie prezentacji i podglądu prelegenta z serwera zapisującego
zapytania.

## Inter 3.19 (`inter-3.19/`)

Pliki `Inter Web/Inter-{Regular,Medium,SemiBold,Bold,ExtraBold,Black}.woff2` z oficjalnego wydania
`https://github.com/rsms/inter/releases/download/v3.19/Inter-3.19.zip` (ta sama wersja 3.19 co czcionka
systemowa na komputerze autora; licencja SIL Open Font License 1.1 w `LICENSE.txt`). Deklaracje
`@font-face` na początku `css/presentation.css`: grubości 400–900, bez kursywy – jak przy czcionce
systemowej przeglądarka pochyla krój prosty. Zrzuty slajdów przed i po dołączeniu czcionki mają ten sam
układ (różni się tylko wygładzanie liter).

## Aktualizacja

```bash
npm pack reveal.js@<wersja> mathjax@<wersja>   # w katalogu tymczasowym, potem tar -xzf
```

Skopiować te same pliki, ponownie usunąć import Lato z `theme/moon.css` i zmienić ścieżki w `index.html`
(nazwy katalogów zawierają numer wersji).
