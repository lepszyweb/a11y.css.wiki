Możesz użyć `a11y.css` na wiele sposobów.

## Rozszerzenie przeglądarek Firefox i Chrome


Dzięki @notabene, rozszerzenie internetowe jest dostępne zarówno dla przeglądarki [Chrome](https://chrome.google.com/webstore/detail/a11ycss/iolfinldndiiobhednboghogkiopppid?hl=en), jak i [Firefox](https://addons.mozilla.org/en-GB/firefox/addon/a11ycss/).


Zapewnia ono kilka fajnych funkcji, których nie ma w głównym pliku CSS (na razie), takich jak:

* wymuszona widoczność fokusu,
* pokazywanie atrybutu lang,
* sprawdzanie alternatyw obrazów,
* zwiększanie odstępów w tekście.

Ponadto rozszerzenie przeglądarek umożliwiają:

* przełączanie CSS i zmianę w locie poziomu dokładności alertów, 
* zapamiętywanie ustawień dla każdej karty,
* automatyczną aktualizację pliku w tle.

### Skryptozakładka

Możesz z łatwością korzystać z najnowszej wersji tego arkusza stylów, dodając tę skryptozakładkę do swoich zakładek:

```
javascript:(function(){a11ycss=document.createElement('LINK');a11ycss.href='https://lepszyweb.pl/plik/a11y-pl.css';a11ycss.rel='stylesheet';a11ycss.media='all';document.body.appendChild(a11ycss);})();
```

Możesz użyć głównego pliku **a11y.css** albo jego wariacji jako skryptozakładki. Na polskiej stronie projektu w bocznym pasku umieściliśmy kilka przycisków, za pomocą których możesz dodać do swoich zakładek w przeglądarce. Gdy wejdziesz na stronę, którą chcesz zbadać, wystarczy wywołać łącze zakładki. Gdy skończysz badanie, po prostu odśwież stronę. 

Skryptozakładka niczego nie zmienia na przeglądanej stronie. Powoduje jedynie, że od momentu jej uaktywnienia do odświeżenia strony, przeglądarka stosuje do odtworzenia strony dodatkowy arkusz stylów, który oznacza błędy występujące w kodzie HTML strony i miejsca, które mogą powodować problemy. 


### Uwaga na temat CSP

[<span lang="en">Content Security Policy (CSP)</span>](https://sekurak.pl/czym-jest-content-security-policy/) jest niesamowite, ale może uniemożliwiać korzystanie ze skryptozakładek. 
Bądźmy szczerzy, teoretycznie *nie powinno się aktualizować dyrektyw CSP, aby zezwalać na skryptozakładki*.

Wygląda jednak na to, że niektóre przeglądarki mają błędy podczas implementacji CSP, uniemożliwiając nam po prostu korzystanie ze skryptozakłądek. Oto dwie dyrektywy, które musisz dodać, czekając, aż przeglądarki naprawią swoje błędy:

* `script-src 'unsafe-inline'`
* `style-src https://rawgit.com/`

I powinno być dobrze! Jeśli chcesz dowiedzieć się więcej o wspomnianych powyżej błędach (i odkryć świetne zasoby, które pomogą Ci w korzystaniu z CSP), proponuję przeczytać problem [#201](https://github.com/ffoodd/a11y.css/issues/201) otwarty i udokumentowany przez niesamowitego [Nicolas Hoffmann](https://twitter.com/Nico3333fr).


## Pliki CSS

W folderze `/css` znajdziesz statyczne pliki CSS. 
Pliki CSS są dostępne w języku polskim, francuskim, angielskim, greckim, arabskim, portugalskim, rosyjskim i chińskim.
Jeden z plików jest w wersji pełnej (zawiera wszystkie reguły testowe), pozostałe zawierają tylko reguły określonego typu (błędy, ostrzeżenia, przestarzałe).
Możesz po prostu pobrać potrzebny plik i dodać do swojego zwykłego stosu, tak jak każdy CSS.


```
npm install a11y.css
```
Lub Yarn albo Bower, jeśli utknąłeś w 2009 roku.
