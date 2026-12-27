# PaperMod pour Quickblog

Adaptation visuelle de [Hugo PaperMod](https://github.com/adityatelange/hugo-PaperMod), distribué sous licence MIT. Les modèles et styles de ce thème ont été écrits pour Quickblog.

## Activation

Dans Emacs, configurez le répertoire contenant les thèmes et sélectionnez `papermod`.

~~~elisp
(setq org-quickblog-themes-directory "~/quickblog-themes/"
      org-quickblog-theme 'papermod)
~~~

Dans un profil `org-quickblog-bloglist`, utilisez `(theme . papermod)` et, si nécessaire, `(themes-directory . "~/quickblog-themes/")`.

Lancez `C-u M-x org-quickblog-publish` pour reconstruire le site. Les modèles et ressources locaux du blog restent prioritaires sur ceux du thème.

## Contenu

L’accueil affiche le contenu de `index.org` puis jusqu’à dix articles publiés, triés par date. Les brouillons sont exclus. Les cartes utilisent `#+DESCRIPTION:` si cette propriété est renseignée. Les modèles utilisent les fonctions internes de Quickblog pour lire les articles et leurs dates.

Le thème reprend la largeur de lecture, les cartes arrondies et les couleurs claires et sombres de PaperMod. La navigation et le sélecteur de thème utilisent les fonctions de Quickblog. Les archives et les tags utilisent un modèle commun.

La langue des pages est définie par `lang="fr"` dans les modèles. Pour la modifier, adaptez les fichiers HTML du thème ou surchargez-les dans le dossier `templates/` du blog.
