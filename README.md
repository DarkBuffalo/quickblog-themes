# Quickblog Themes

Collection de thèmes pour [org-quickblog](https://github.com/darkbuffalo/org-quickblog), le générateur de blogs statiques à partir de fichiers Org.

## Thèmes disponibles

- **minimal** propose une mise en page sobre, une colonne de lecture et une feuille de style compatible avec les préférences clair/sombre du navigateur.

## Installation

Clonez ou copiez ce dossier sur votre machine. Dans votre configuration Emacs, indiquez son chemin et sélectionnez un thème.

```elisp
(setq org-quickblog-themes-directory "~/quickblog-themes/"
      org-quickblog-theme 'minimal)
```

Pour une configuration par blog, ajoutez ces entrées à votre profil dans `org-quickblog-bloglist`.

```elisp
(theme . minimal)
(themes-directory . "~/quickblog-themes/")
```

Lancez `M-x org-quickblog-publish` pour publier. Sans répertoire partagé configuré, Quickblog cherche le thème dans `themes/<nom>/` à la racine du blog.

## Structure

```text
minimal/
├── css/
│   └── minimal.css
└── templates/
    ├── index.html
    ├── post.html
    ├── page.html
    ├── archives.html
    ├── tags.html
    ├── tag.html
    └── partials/
        ├── base.html
        ├── article.html
        ├── head.html
        ├── header.html
        ├── menu.html
        ├── navigation-link.html
        └── footer.html
```

## Créer un thème

Créez un dossier portant le nom du thème. Placez les modèles HTML dans `templates/` et les ressources dans des dossiers comme `css/`, `js/` ou `images/`. Le thème minimal fournit un point de départ.

Les modèles utilisent la syntaxe d'org-thtml. Par exemple, `{{title}}` affiche le titre, `{{contents}}` insère le contenu et `{{root}}` permet de construire des liens vers la racine du site. Une inclusion comme `{{:include head.html}}` est résolue relativement au modèle qui la contient.

Le menu de minimal parcourt les liens configurés avec `org-quickblog-template-navigation`. Vous pouvez adapter les partials et les styles à votre site.

## Personnaliser un blog

Les fichiers du blog ont priorité sur ceux du thème à chemin relatif identique. Pour modifier uniquement le menu, créez `templates/partials/menu.html` dans le blog. Le même principe s'applique aux ressources, par exemple `css/minimal.css`.

Si des modèles locaux existent déjà, ils restent prioritaires lors du changement de thème. Sauvegardez et déplacez ceux que vous souhaitez remplacer. Quickblog reconstruit le site après une modification du thème. Une reconstruction peut aussi être forcée avec `C-u M-x org-quickblog-publish`.

## PaperMod

Le thème [papermod](papermod/README.md) adapte les cartes et les couleurs de Hugo PaperMod à Quickblog.
Sélectionnez-le avec (setq org-quickblog-theme 'papermod).
