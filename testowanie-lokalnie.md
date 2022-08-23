Podczas rozwoju, będziesz musiał przetestować niepakowaną wersję. Zanim załadujesz ją do przeglądarki, najpierw uruchom `npm run webext`, aby spakować swoją pracę.

## Firefox

1. Otwórz w nowej karcie `about:debugging`
2. Wybierz "**Załaduj tymczasowy dodatek...**"
3. Pobierz plik `a11ycss-wextension-firefox.zip` z folderu, do którego skopiowałeś projekt **a11y.css**.
4. I *voilà*, rozszerzenie działa.
  

Następnie możesz uruchomić konsolę przeglądarki `Ctrl+Shift+J`, aby zobaczyć, co się dzieje. Możesz zobaczyć kilka błędów, które nie będą miały miejsca, gdy aplikacja zostanie prawidłowo spakowana i rozprowadzona. Zostań z nami.



## Chrome

1. Otwórz w nowej karcie `chrome://extensions/` 
2. Włącz opcję: "**developer mode**".
3. Wybierz: "**Załaduj rozpakowane**"
3. Pobierz plik `a11ycss-webextension-chrome.zip`.
4. I *voilà*, rozszerzenie działa.
