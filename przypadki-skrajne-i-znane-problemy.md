## Liczniki

Liczniki CSS są inkrementowane przy każdym błędzie/poradzie/ostrzeżeniu, a wyniki są wyświetlane za pomocą `body::after`. Ponieważ jest dodawany przez CSS, jest to w zasadzie fałszywa treść, który jest dobra, ponieważ nie jest niczym więcej niż wizualną wskazówką dla dewelopera, aby zobaczyć, co się dzieje. Pojawi się ona w lewej dolnej części Twojej strony :)

## Elementy samozamykające lub zastąpione

Znaczniki samozamykające (a.k.a. elementy void) nie pozwalają na generowanie treści poprzez pseudoelementy. Tak więc błędy lub cokolwiek będą poprawnie wyświetlane, ale nie wiadomość na hover. Biorąc to pod uwagę, powinien być dostępny do konsultacji z dowolnym czytnikiem DOM (DevTools, Firebug lub cokolwiek).
Oto dotknięte znaczniki samozamykające:


 * `<area />`
 * `<base />`
 * `<br />`
 * `<col />`
 * `<command />`
 * `<embed />`
 * `<hr />`
 * `<img />`
 * `<input />`
 * `<keygen />`
 * `<link />`
 * `<meta />`
 * `<param />`
 * `<source />`
 * `<track />`
 * `<wbr />`
 * `<textarea>`, `<select>`, `<svg>`, `<audio>`, `<video>` oraz `<iframe>` nie są znacznikami void, ale nie mogą zawierać pseudoelementów, ponieważ są to elementy zastąpione. Spójrz na [ Co to jest element zastąpiony?](https://thenewcode.com/461/What-The-Heck-Is-A-Replaced-Element) autorstwa [@dudleystorey](https://twitter.com/dudleystorey).

 *Problem [#7](https://github.com/ffoodd/a11y.css/issues/7) otwarty przez [@7studio](https://twitter.com/7studio) zasugerował przyzwoite obejście, aby wyświetlić wiadomości dla tych znaczników, o ile po nich następuje element nie samozamykający się. Nadal jest to lepsze niż nic.*
 
 
 
