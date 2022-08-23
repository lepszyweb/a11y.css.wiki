Możesz użyć `a11y.css` na wiele sposobów.

## Rozszerzenie przeglądarki Firefox i Chrome

Dzięki @notabene, rozszerzenie internetowe jest dostępne zarówno dla przeglądarki [Chrome](https://chrome.google.com/webstore/detail/a11ycss/iolfinldndiiobhednboghogkiopppid?hl=fr), jak i [Firefox](https://addons.mozilla.org/en-GB/firefox/addon/a11ycss/).

Zapewnia ono kilka fajnych funkcji, których nie ma w głównym pliku CSS (na razie), takich jak::

* wymuszona widoczność fokusu;
* pokazywanie atrybutu lang;
* sprawdzanie alternatyw obrazów poprzez ich wyświetlanie;
* zwiększanie odstępów w tekście.

Ponadto rozszerzenie przeglądarek umożliwiają:

* przełączanie CSS i zmianę poziomu dokładności w locie,
* zapamiętywanie ustawień dla każdej karty,
* automatyczną aktualizację w tle.

## Bookmarklet

You can easily use the latest version of this stylesheet by adding this *bookmarklet* to your bookmarks:

### Skryptozakładka

Możesz z łatwością korzystać z najnowszej wersji tego arkusza stylów, dodając ten bookmarklet do swoich zakładek:

```
javascript:(function(){a11ycss=document.createElement('LINK');a11ycss.href='https://lepszyweb.pl/plik/a11y-pl.css';a11ycss.rel='stylesheet';a11ycss.media='all';document.body.appendChild(a11ycss);})();
```

Możesz także wygenerować własny bookmarklet (wybierając język i minimalny poziom) [na dedykowanej stronie](http://ffoodd.github.io/a11y.css/), a następnie przeciągnij go bezpośrednio do zakładek. Czy to nie jest przydatne? (Uwaga: aktualnie gta funkcjonalność jest niedostępna).

Aby się pozbyć tego CSS… (po użyciu skryptozakładki), musisz po prostu odświeżyć stronę. 


### Uwaga na temat CSP

[CSP](https://www.w3.org/TR/CSP/) są niesamowite, ale mogą uniemożliwiać korzystanie ze skryptozakładek. 
Bądźmy szczerzy, teoretycznie *nie powinieneś aktualizować dyrektyw CSP, aby zezwalać na skryptozakładki*.

Wygląda jednak na to, że niektóre przeglądarki mają błędy podczas implementacji CSP, uniemożliwiając nam po prostu korzystanie ze sskryptozakłądek. Oto dwie dyrektywy, które musisz dodać, czekając, aż przeglądarki naprawią swoje błędy:

* `script-src 'unsafe-inline'`
* `style-src https://rawgit.com/`

I powinno być dobrze! Jeśli chcesz dowiedzieć się więcej o wspomnianych przeze mnie błędach (i odkryć świetne zasoby, 
które pomogą Ci w korzystaniu z CSP) proponuję przeczytać problem [#201](https://github.com/ffoodd/a11y.css/issues/201) 
otwarty i udokumentowany przez niesamowitego [Nicolas Hoffmann](https://twitter.com/Nico3333fr).


## Plik CSS

W folderze `/css` znajdziesz statyczne pliki CSS. 
Pliki CSS są dostępne w języku polskim, francuskim, angielskim, greckim, arabskim, portugalskim, rosyjskim i chińskim.
Jeden z plików jest w wersji pełnej (zawiera wszystkie reguły testowe), pozostałe zawierają tylko reguły określonego typu (błędy, ostrzeżenia, przestarzałe.
Możesz po prostu pobrać potrzebny plik i dodać do swojego zwykłego stosu, tak jak każdy CSS.


```
npm install a11y.css
```
Lub Yarn albo Bower, jeśli utknąłeś w 2009 roku.
