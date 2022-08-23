Podczas rozwoju, będziesz musiał przetestować niepakowaną wersję. Zanim załadujesz ją do przeglądarki, najpierw uruchom `npm run webext`, aby spakować swoją pracę.

## Firefox

1. Otwórz w nowej karcie `about:debugging`
2. Wybierz "**Załaduj tymczasowy dodatek...**"
3. Pobierz plik `a11ycss-wextension-firefox.zip` z folderu, do którego skopiowałeś projekt **a11y.css**.
   ![The “About: debugging panel”](readme_images/about_debugging.png)
4. I *voilà*, rozszerzenie działa.
   ![Tikona na pasku narzędziowym Firefoksa, wśród innych przyjaciół](readme_images/webext_icon_running.png)

Następnie możesz uruchomić konsolę przeglądarki `Ctrl+Shift+J`, aby zobaczyć, co się dzieje. Możesz zobaczyć kilka błędów, które nie będą miały miejsca, gdy aplikacja zostanie prawidłowo spakowana i rozprowadzona. Zostań z nami.



## Chrome

1. Otwórz w nowej karcie `chrome://extensions/` 
2. Włącz opcję: "**developer mode**".
3. Wybierz: "**Załaduj rozpakowane**"
3. Pobierz plik `a11ycss-webextension-chrome.zip`.
   ![The “About: debugging panel”](readme_images/chrome_extension_load.png)
4. I *voilà*, rozszerzenie działa.
   ![“Rozszerzenie Chrome”](readme_images/chrome_extension.PNG)