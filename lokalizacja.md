Być może chcesz dodać jakieś nowe treści, potrzebne teksty, albo dodać wsparcie dla całego języka.
Jeśli tak, są dwa kroki, aby przejść.

### Lokalizacja tekstu

Kiedy dodajesz jakikolwiek element UI w oknie wyskakującym webextension, musisz go zlokalizować. Jest to bardzo, bardzo proste: wystarczy umieścić klasę `localizeMe` w swoim elemencie HTML i upewnić się, że ma on ID, i gotowe!

### Tłumaczenie tekstu

W folderze `scripts` znajduje się plik `locales.js`, który obsługuje każdy ciąg znaków. Dla każdego ciągu, będziesz musiał podać ID elementu HTML jako klucz, a okno wyskakujące webextension załaduje twoje zlokalizowane ciągi, gdy będzie to potrzebne.