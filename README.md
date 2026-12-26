# Lab 8 : Sauvegarde et performance MySQL

## Étape 1 : Introduction et prérequis

Ce lab porte sur la sécurité des données (sauvegarde et restauration) et sur la performance (indexation et optimisation des requêtes).

### Commandes exécutées

```
cd "C:\Program Files\MySQL\MySQL Server 8.0\bin"
mysql -u root -p
SHOW GRANTS;
exit
mysqldump --version
```

### Résultat

- MySQL Server version 8.0.46.
- L'utilisateur `root` possède les droits d'administration.

### Captures d'écran

![Connexion à MySQL](lab8_etape1_connexion.png)

![Droits de root](lab8_etape1_grants.png)

## Étape 2 : Les types de sauvegarde

| Type | Principe | Avantage | Inconvénient |
|---|---|---|---|
| Logique (`mysqldump`) | Exporte les données en scripts SQL | Portable et lisible | Lente pour les très grandes bases |
| Physique (Percona XtraBackup) | Copie les fichiers de données | Très rapide | Moins portable |
| Incrémentale | Changements depuis la dernière sauvegarde | Rapide, peu d'espace | Restauration plus complexe |
| Différentielle | Changements depuis la dernière sauvegarde complète | Restauration plus simple que l'incrémentale | Prend plus d'espace avec le temps |

Dans ce lab, on utilise la sauvegarde logique avec `mysqldump`.
