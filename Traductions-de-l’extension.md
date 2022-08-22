Si vous avez besoin d’ajouter de nouvelles chaînes, ou que vous comptez traduire l’extension, voici la marche à suivre.

### Localiser les chaînes

Quand vous ajoutez des éléments à l’interface dans la popup de l’extension, vous devez les localiser.C’est on ne peut plus simples : ajoutez la classe `localizeMe` sur l’élément qui contient le texte, et assurez-vous qu’il a un identifiant unique. C’est tout !

### Traduire le texte

Il y a un fichier `locales.js` dans le répertoire `webextension.scripts/`, qui gère toutes les chaînes de l’interface. Pour chaque chaîne, vous devrez fournir l’Id de l’élément en guise de clé, et la popup de l’extension chargera le texte associé à l’endroit et au moment voulu.