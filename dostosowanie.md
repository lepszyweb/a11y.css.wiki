## Konfiguracja minimalnego poziomu alertów

Możesz teraz dostosować plik wynikowy, określając minimalny próg wagi powiadomień. Musisz tylko dostosować pojedynczy parametr w `set-minimum-level(..)` w domieszcze Sass. Poziomy są łączone i odzwierciedlają nazwy tematów:

* `error`: tylko błędy;
* `warning`: ostrzeżenia i błędy;
* `obsolete`: przestarzałe, ostrzeżenia i błędy;
* `advice`: wszystkie powiadomienia.

Zakładamy, że szukanie porad oznacza, że zależy Ci także na przestarzałych, ostrzeżeniach i błędach.

Podziękowania dla [@HugoGiraudel](https://twitter.com/HugoGiraudel) w [#69](https://github.com/ffoodd/a11y.css/issues/69).


## Wyłączanie poszczególnych testów

Możliwe jest wyłączenie niektórych określonych testów, jeśli zbudujesz własny plik a11y.css za pomocą domieszki `disable-tests(..)`.

Na przykład, jeśli chcesz wyłączyć błędy dotyczące bałaganu z `tabindex` i brakującego atrybutu `href`, użyj polecenia:

```scss
@include disable-tests('error:tab-order', 'error:no-href');
```

Dokładne nazwy kluczy można znaleźć w plikach JSON w folderze `locales/`.

Podziękowania dla [@HugoGiraudel](https://twitter.com/HugoGiraudel) w [#69](https://github.com/ffoodd/a11y.css/issues/113).

*Uwaga*: Rekomenduję użyć tej domieszki na końcu pliku `_all.scss`. W ten sposób wyłączone testy znikną z każdego wygenerowanego CSS.

## Dostosowywanie kolorów

Błędy, ostrzeżenia i porady są oznaczone kolorową ramką o wielkości 4 pikseli:

* czerwoną dla błędów;
* żółtą dla ostrzeżeń;
* niebieską dla rzeczy przestarzałych;
* zieloną dla porad.

Te kolory można dostosować za pomocą [pliku konfiguracyjnego](https://github.com/lepszyweb/a11y.css/blob/master/sass/utils/_variables.scss#L333).


## O selektorach

Ze względu na bardzo długą listę selektorów do przetestowania, [są one podzielone na kilka plików](https://github.com/lepszyweb/a11y.css/tree/master/sass/themes). Błędy mają swój własny plik, porady swój itd.

*Zauważ, że możesz zbudować plik jednopoziomowy* (na przykład tylko przestarzałe rzeczy) i dostosować go do swoich własnych problemów. Możesz chcieć naprawić błędy lub skorzystać z kilku porad.

### Selektor anulujący

Gdy selektor `:not(..)` może nie być wystarczająco precyzyjny, możesz dodać drugi selektor, aby użyć domieszki `a11y-reset`, który spróbuje anulować test w twoim drugim przypadku. Ale kilka stylów z&nbsp;oryginalnej strony zostanie zastąpionych.

```scss
button:not([type]):not([form]):not([formaction]):not([formtarget]) {
  @include error('not-form-button');
}

form button:not([type]):not([form]):not([formaction]):not([formtarget]) {
  @include a11y-reset;
}
```

### Znaczniki samozamykające się i elementy zamieniane

Selektor ogólny, taki jak `[class]` może być skierowany na znaczniki samozamykające się i elementy zastępowane. Niektóre selektory są teraz rozszerzone o domieszki `void-tags`, które poprawiają selektor, aby kierować na te dziwne tagi i powtarzać powiązany komunikat (dodawanie `$self-closing: true`).

```scss
:not(img):not(object):not(embed):not(svg):not(canvas)[width],
:not(img):not(object):not(embed):not(svg):not(canvas)[height] {
  @include error('dimensions');

  @include void-tags {
    @include error('dimensions', $self-closing: true);
  }
}
```

## Dostosowanie komunikatów

Każdy test ma swój własny komunikat, aby informować i pomagać programistom w poszukiwaniu ulepszeń. Znajdują się one w osobnym pliku json, aby ułatwić czytanie i pisanie. Dostosowywanie będzie również znacznie łatwiejsze.

Możesz użyć funkcji CSS `attr(..)` w komunikatach, aby pokazać rzeczywistą wartość atrybutu.

Oto przykład z [`locales/pl.json`](https://github.com/lepszyweb/a11y.css/blob/master/locales/pl.json):

```json
"advice:duplicate-roles": "Element może mieć tylko jeden atrybut ARIA attr(role), a w tym przypadku ma dwa!",
```

