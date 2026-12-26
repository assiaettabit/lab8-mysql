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


## Étape 3 : Préparation de l'environnement de test

Le script `setup_test_db.sql` crée la base `shop_db` avec les tables `customers` et `orders`, puis insère des données de test.

```sql
USE shop_db;
SELECT COUNT(*) FROM customers;
SELECT COUNT(*) FROM orders;
```

Résultat : 3 clients et 3 commandes.

![Vérification des données](lab8_etape3_count.png)

## Étape 4 : Sauvegarde complète avec mysqldump

```
mysqldump -u root -p --single-transaction --routines --triggers --add-drop-table shop_db > backup_shop_db.sql
```

- `--single-transaction` : sauvegarde cohérente sans bloquer les écritures (InnoDB).
- `--routines` et `--triggers` : incluent les procédures, fonctions et triggers.
- `--add-drop-table` : ajoute `DROP TABLE IF EXISTS` avant chaque table.

![Sauvegarde](lab8_etape4_backup.png)

Résultat : le fichier `backup_shop_db.sql` (3 435 octets) contient la structure et les données des tables `customers` et `orders`.


## Étape 5 : Tables spécifiques et options avancées

```
mysqldump -u root -p shop_db customers > backup_customers_only.sql
mysqldump -u root -p --databases shop_db analytics_db > backup_multiple_dbs.sql
mysqldump -u root -p --ignore-table=shop_db.temp_logs shop_db > backup_no_logs.sql
powershell -command "Compress-Archive -Path backup_shop_db.sql -DestinationPath backup_shop_db.zip -Force"
mysqldump -u root -p shop_db > backup_shop_db_20261226_1620.sql
```

Sous Windows, la compression est faite avec `Compress-Archive` à la place de `gzip`.

![Sauvegardes](lab8_etape5_backups.png)


## Étape 6 : Restauration

```
mysql -u root -p -e "DROP DATABASE IF EXISTS shop_db; CREATE DATABASE shop_db;"
mysql -u root -p shop_db < backup_shop_db.sql
mysql -u root -p -e "USE shop_db; SELECT COUNT(*) FROM customers; SELECT * FROM orders LIMIT 5;"
```

Remarques : `RENAME DATABASE` n'existe pas dans MySQL 8. La sauvegarde ayant été faite sans `--databases`, il faut créer la base et la préciser lors de la restauration.

![Restauration](lab8_etape6_restauration.png)


## Étape 7 : Automatisation des sauvegardes

Sous Windows, Cron est remplacé par le Planificateur de tâches. Le script `backup_mysql.bat` crée une sauvegarde compressée (`.zip`) de `shop_db` et supprime les anciennes sauvegardes (environ 7 jours).

### Enregistrement du mot de passe

```
mysql_config_editor set --login-path=backup --user=root --password
```

### Planification tous les jours à 2h

```
schtasks /create /tn "BackupShopDB" /tr "cmd /c C:\Users\poste\lab8\backup_mysql.bat >> C:\Users\poste\lab8\mysql_backup.log 2>&1" /sc daily /st 02:00 /f
powershell -NoProfile -Command "Set-ScheduledTask -TaskName 'BackupShopDB' -Settings (New-ScheduledTaskSettingsSet -AllowStartIfOnBatteries -DontStopIfGoingOnBatteries)"
schtasks /run /tn "BackupShopDB"
```

### Vérification

```
type mysql_backup.log
dir backups
```

### Résultat

Deux sauvegardes `.zip` ont été créées dans le dossier `backups` : une par le script lancé manuellement, une par la tâche planifiée. La tâche est autorisée à s'exécuter sur batterie.

Sécurité : le mot de passe n'est pas écrit dans le script (`--login-path=backup`).

![Planification](lab8_etape7_planification.png)


## Étape 8 : Introduction à l'optimisation (EXPLAIN)

`EXPLAIN` affiche le plan d'exécution prévu par MySQL.

```sql
EXPLAIN SELECT * FROM orders WHERE customer_id = 1;
```

- `type` : type d'accès à la table (`ALL` = parcours complet, à éviter).
- `key` : index utilisé (`NULL` = aucun).
- `rows` : nombre estimé de lignes examinées.
- `Extra` : informations supplémentaires.

Résultat : `type = ref` et `key = customer_id`. MySQL utilise l'index créé automatiquement pour la clé étrangère.

![EXPLAIN](lab8_etape8_explain.png)


## Étape 9 : Création et types d'index

```sql
SHOW INDEX FROM orders;
CREATE INDEX idx_orders_customer_id ON orders(customer_id);
EXPLAIN SELECT * FROM orders WHERE customer_id = 1;
EXPLAIN SELECT * FROM orders FORCE INDEX (idx_orders_customer_id) WHERE customer_id = 1;
CREATE INDEX idx_orders_customer_status ON orders(customer_id, status);
SHOW INDEX FROM orders;
```

Résultat : `type = ref` et `rows = 1`. MySQL choisit l'index `customer_id`, créé automatiquement par la clé étrangère. Avec `FORCE INDEX`, il utilise `idx_orders_customer_id`.

Remarque : `idx_orders_customer_id` fait doublon avec l'index existant, d'où le warning. L'index composite `idx_orders_customer_status` sert aux requêtes filtrant sur `customer_id` et `status`.

![Index](lab8_etape9_index.png)


## Étape 10 : Optimisation avec ORDER BY et GROUP BY

```sql
CREATE INDEX idx_orders_status_customer ON orders(status, customer_id, total);

EXPLAIN SELECT customer_id, SUM(total) AS total_spent
FROM orders
WHERE status = 'delivered'
GROUP BY customer_id
ORDER BY total_spent DESC;
```

`EXPLAIN FORMAT=JSON` donne les détails du plan et les coûts estimés.

Résultat après l'index : MySQL utilise `idx_orders_status_customer` comme index couvrant (`using_index: true`), avec 1 ligne examinée et un coût de 0.35.

Remarque : le tri porte sur `SUM(total)`, calculé après le regroupement, donc cet index ne peut pas éviter ce tri.

![EXPLAIN](lab8_etape10_explain.png)


<img width="1355" height="183" alt="image" src="https://github.com/user-attachments/assets/e0ed56fd-b631-4459-9b8e-154b608dd565" />


<img width="1355" height="183" alt="image" src="https://github.com/user-attachments/assets/dedc97ba-1366-4efa-81f7-07a05389d4a0" />



## Étape 12 : Optimisation du schéma et normalisation

- **1FN** : chaque colonne contient des valeurs atomiques.
- **2FN** : 1FN, et pas de dépendance partielle à la clé primaire.
- **3FN** : 2FN, et pas de dépendance transitive.

### Dénormalisation contrôlée

```sql
ALTER TABLE orders ADD COLUMN customer_name VARCHAR(100);
UPDATE orders o JOIN customers c ON o.customer_id = c.id SET o.customer_name = c.name;
SELECT id, customer_id, customer_name, total, status FROM orders;
```

Le nom du client est copié dans `orders` pour éviter un `JOIN`. En contrepartie, les données sont redondantes : si un nom change dans `customers`, il faut aussi mettre à jour `orders`.

Choisir aussi le plus petit type adapté (par exemple `TINYINT` au lieu de `INT` pour des valeurs entre -128 et 127).

![Dénormalisation](lab8_etape12_schema.png)


## Étape 13 : Résumé et conclusion

- **Sauvegarde et restauration** : sauvegardes avec `mysqldump`, restauration testée, automatisation avec le Planificateur de tâches (à la place de `cron`).
- **Performance** : analyse avec `EXPLAIN`, index simples, composites et couvrants, Slow Query Log.

La sauvegarde incrémentale (avec les Binary Logs) a été vue en théorie, sans être pratiquée dans ce lab.
