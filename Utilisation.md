Il est possible de se servir dʼ`a11y.css` de diverses manières.

## Extension Firefox et Chrome

Grâce à @notabene, une superbe extension navigateur est disponible pour [Chrome](https://chrome.google.com/webstore/detail/a11ycss/iolfinldndiiobhednboghogkiopppid?hl=fr) et [Firefox](https://addons.mozilla.org/en-GB/firefox/addon/a11ycss/).

L’extension propose quelques fonctionnalités supplémentaires, pas (encore) incluses dans la CSS principale :

* forcer l’affichage du focus ;
* afficher les attributs de langue ;
* vérifier les alternatives des images en les affichant ;
* augmenter les espacements du texte.

En tant qu’extension navigateur, elle permet aussi :

* d’afficher ou masquer le CSS, avec la sélection du niveau minimum à la volée,
* de se souvenir des réglages pour chaque onglet,
* de bénéficier des mises à jour en arrière-plan.

## _Bookmarklet_

Vous pouvez utiliser facilement la dernière version à jour en ajoutant ce *bookmarklet* à vos favoris&nbsp;:

```
javascript:(function(){a11ycss=document.createElement('LINK');a11ycss.href='https://rawgit.com/ffoodd/a11y.css/master/a11y.css';a11ycss.rel='stylesheet';a11ycss.media='all';document.body.appendChild(a11ycss);})();
```

Vous pouvez également l’ajouter en allant sur [la page dédiée](http://ffoodd.github.io/a11y.css/) et en glissant le bouton rouge intitulé « a11y.css » vers votre barre de favoris.

Pratique, n’est-ce pas ?

Cependant une fois le _bookmarklet_ lancé, vous devrez rafraîchir la page pour masquer la CSS.

### Le cas des CSP

Les [CSP](https://www.w3.org/TR/CSP/) sont super chouettes, mais peuvent poser des problèmes si vous souhaitez utiliser le *bookmarklet*. Soyons honnêtes, en théorie *vous ne devriez pas modifier vos CSP pour que le bookmarklet fonctionne*.

Il existe cependant quelques *bugs* — sur divers navigateurs — qui nous en empêchent.
Voici donc les directives à ajouter, en attendant que les navigateurs traitent leurs _bugs_ respectifs :

* `script-src 'unsafe-inline'`
* `style-src https://rawgit.com/`

Et ça devrait aller ! Si vous souhaitez en apprendre plus sur les divers _bugs_ mentionnés (et découvrir de super ressources pour implémenter vos CSP) je vous conseille la lecture de l’issue [#201](https://github.com/ffoodd/a11y.css/issues/201) ouverte et documentée par l’inénarrable [Nicolas Hoffmann](https://twitter.com/Nico3333fr).

## Fichier CSS

Vous trouverez les fichiers CSS statiques dans le dossier `/css`.
Ces fichiers sont disponibles en Français, Anglais, Chinois, Grec, Russe, Portugais et Arabe — en version complète ou nivelée.
Vous pouvez simplement les récupérer et les ajouter à vos outils de développements statiques, comme n’importe quel fichier CSS.

```
npm install a11y.css
```

Ou Yarn, ou Bower si vous êtes en 2009.

