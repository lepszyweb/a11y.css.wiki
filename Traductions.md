`a11y.css` existe en français, anglais, chinois, russe, portugais, arabe, grec et espagnol : vous trouverez tous les fichiers dans le répertoire [css](https://github.com/ffoodd/a11y.css/tree/master/css). Si vous souhaitez contribuer en ajoutant une nouvelle langue, c’est très simple :

1. Ajoutez un fichier de traduction dans le [dossier `sass/locales`](https://github.com/ffoodd/a11y.css/blob/main/sass/locales/) nommé selon votre langage (ex : `_fr.scss`) ;

2. Copiez [`sass/a11y-en.scss`](https://github.com/ffoodd/a11y.css/blob/main/sass/a11y-en.scss), renommez-le en `a11y-<your-language>.scss` et modifiez le premier import pour obtenir `@import 'locales/<your-language>';`;

3. Réitérez l'étape 2 avec:
  * `a11y-<your-language>_error.scss`;
  * `a11y-<your-language>_warning.scss`;
  * `a11y-<your-language>_obsolete.scss`;

6. Puis lancez `npm run build` afin de générer les nouveaux fichiers CSS.

Le différentiel de votre PR devrait:
* ajouter `/sass/locales/_<your-language>.scss`;
* ajouter 4 fichiers SCSS dans `/sass/`;
* ajouter 4 fichiers CSS dans `/CSS/`.


Et voilà !