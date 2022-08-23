Obecnie `a11y.css` istnieje w języku angielskim, francuskim, chińskim, rosyjskim, portugalskim, arabskim, greckim, hiszpańskim oraz polskim: wszystkie te pliki znajdziesz w folderze [css](https://github.com/lepszyweb/a11y.css/tree/master/css). Tłumaczenie `a11y.css` na inny język jest dość łatwe do zrobienia.


1. Dodaj plik tłumaczenia w [`sass/locales` folder](https://github.com/ffoodd/a11y.css/blob/main/sass/locales/) o nazwie odpowiadającej Twojemu językowi (np. `_fr.scss`);

2. Skopiuj  plik [`sass/a11y-en.scss`](https://github.com/ffoodd/a11y.css/blob/main/sass/a11y-en.scss), zmień jego nazwę na `a11y-<twoj-jezyk>.scss` i zmień pierwszą instrukcję importu na `@import 'locales/<twoj-jezyk>';`;

3. Powtórz krok 2 z:
  * `a11y-<twoj-jezyk>_error.scss`;
  * `a11y-<twoj-jezyk>_warning.scss`;
  * `a11y-<twoj-jezyk>_obsolete.scss`;

4. Na koniec uruchom `npm run build`  aby wygenerować nowe pliki CSS.

Efektem powinno być:  
* dodanie pliku `/sass/locales/_<twoj-jezyk>.scss`;
* dodanie 4 SCSS files w `/sass/`;
* dodanie 4 plików CSS w `/CSS/`.

Gotowe!