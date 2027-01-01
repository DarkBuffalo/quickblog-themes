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

Le bouton soleil/lune change le thème. Le raccourci `Alt+T` fait de même et
le choix est mémorisé dans le navigateur. Sans choix enregistré, le thème suit
le système. Le lien Recherche ouvre la page de recherche des articles.
`Ctrl+K` ou `Cmd+K` ouvre aussi la recherche rapide.

La langue des pages est définie par `lang="fr"` dans les modèles. Pour la modifier, adaptez les fichiers HTML du thème ou surchargez-les dans le dossier `templates/` du blog.

## En-tête des articles

Les articles affichent un fil d’Ariane, le titre, la date, une estimation du temps de lecture (200 mots par minute) et l’auteur. La propriété Org #+author: remplace l’auteur du blog pour un article.

Pour afficher un lien de suggestion de modification, configurez l’URL d’édition du dépôt contenant les fichiers Org.

~~~elisp
(setq org-quickblog-edit-url "https://github.com/user/repo/edit/main/")
~~~

Le chemin du fichier est ajouté à cette URL depuis la racine du blog. Sans URL configurée, le lien est masqué.

## Nombre d’articles récents

~~~elisp
(setq org-quickblog-recent-posts-limit 5)
~~~

La valeur par défaut est 10. Utilisez nil pour afficher tous les articles ou 0 pour masquer la section. Un profil de blog peut définir (recent-posts-limit . 5). Les brouillons sont exclus.

Après modification, relancez M-x org-quickblog-publish.
