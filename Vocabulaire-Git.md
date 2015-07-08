# Vocabulaire d'intérêt pour l'utilisation du Git

### Quelques définitions utiles
- **_commit_** : un commit est un ensemble de modifications apportées et validées. Avec Git on commit d'abord sur son ordinateur, et non sur un serveur
- **_merger_** : mélanger deux évolutions faites en parallèle. Hubert a travaillé, Jack a travaillé. Jack récupère le travail de Hubert pour le **_merger_** dans son travail. Si ils ont travaillé sur les mêmes fichiers, il y a alors un risque de conflit

- **_push_** : (pousser) envoyer ses **_commit_** vers un **_remote_**

- **_pull_** : (tirer) récupérer les **_commit_** des autres membres de l'équipe depuis le **_repository_**

- **_branche_** : une branche permet d'apporter des évolutions en parallèle. Hubert travaille sur la branche A, Jack travaille sur la branche B. Jack ne voit pas le travail de Hubert, et vice-versa (jusqu'à ce que l'un des deux **_merge_** les deux **_branches_**)

- **_repository_** : c'est le lieu contenant les fichiers du projet, avec tout son historique. Chaque développeur du projet a son **_repository_** local. Il y a aussi un **_repository_** nommé _origin_ faisant office de serveur (dans notre cas, il est confondu avec le **_remote_**)

- **_remote_** : c'est un **_repository_** distant, par opposition à son **_repository_** local

- **_historique_** : permet de retrouver toutes les modifications apportées au projet. Il est construit à partir de la liste des **_commit_**

- **_rollback_** : revenir à une version précédente d'un fichier ou d'un projet

### Exemple de push
![Exemple de _push_](http://www.robusta.io/content/tutoriel/git/images/exemple-push.png)