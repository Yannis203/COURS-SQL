# Commandes SQL de base

Ce document présente les **quatre commandes SQL essentielles** pour manipuler des données dans une base relationnelle :  
`SELECT`, `INSERT`, `UPDATE` et `DELETE`.

---

## 1. SELECT – Récupérer des données

La commande `SELECT` permet de **lire des données** depuis une table.

### Exemples

- **Récupérer tous les utilisateurs :**
```sql
SELECT * FROM users;
Récupérer les noms et emails des utilisateurs actifs :

sql
Copier le code
SELECT nom, email
FROM users
WHERE actif = TRUE;
Trier les utilisateurs par nom :

sql
Copier le code
SELECT nom, email
FROM users
ORDER BY nom ASC;
2. INSERT – Ajouter des données
La commande INSERT permet d’ajouter de nouveaux enregistrements dans une table.

Syntaxe de base
sql
Copier le code
INSERT INTO table (colonne1, colonne2, ...)
VALUES (valeur1, valeur2, ...);
Exemples
Ajouter un utilisateur :

sql
Copier le code
INSERT INTO users (nom, email, actif)
VALUES ('Jean', 'jean@gmail.com', TRUE);
Ajouter une réservation :

sql
Copier le code
INSERT INTO reservations (user_id, date_reservation)
VALUES (1, '2026-02-07');
3. UPDATE – Modifier des données
La commande UPDATE permet de modifier des valeurs existantes dans une table.

Syntaxe de base
sql
Copier le code
UPDATE table
SET colonne1 = valeur1, colonne2 = valeur2, ...
WHERE condition;
Exemples
Changer l’email d’un utilisateur :

sql
Copier le code
UPDATE users
SET email = 'jean123@gmail.com'
WHERE id = 1;
Activer tous les utilisateurs inactifs :

sql
Copier le code
UPDATE users
SET actif = TRUE
WHERE actif = FALSE;
⚠️ Toujours utiliser WHERE pour éviter de modifier toutes les lignes par erreur.

4. DELETE – Supprimer des données
La commande DELETE permet de supprimer des enregistrements dans une table.

Syntaxe de base
sql
Copier le code
DELETE FROM table
WHERE condition;
Exemples
Supprimer un utilisateur spécifique :

sql
Copier le code
DELETE FROM users
WHERE id = 1;
Supprimer toutes les réservations passées :

sql
Copier le code
DELETE FROM reservations
WHERE date_reservation < '2026-01-01';
⚠️ Comme pour UPDATE, il est important d’utiliser WHERE pour ne pas supprimer toutes les lignes accidentellement.

5. Résumé rapide
Commande	Action	Exemple
SELECT	Lire des données	SELECT nom, email FROM users;
INSERT	Ajouter des données	INSERT INTO users (nom, email) VALUES ('Jean','jean@gmail.com');
UPDATE	Modifier des données	UPDATE users SET actif=TRUE WHERE id=1;
DELETE	Supprimer des données	DELETE FROM users WHERE id=1;