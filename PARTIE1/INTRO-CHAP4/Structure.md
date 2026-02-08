# Structure de SQL

SQL (Structured Query Language) est le langage standard pour **manipuler les bases de données relationnelles**.  
Il permet de créer, lire, modifier et supprimer des données dans une base.

---

## 1. Organisation d’une base de données

Une base de données SQL est organisée **hiérarchiquement** :

1. **Base de données (Database)**  
   Contient toutes les tables et objets de la base.  
   Exemple : `CREATE DATABASE restaurant;`

2. **Tables (Tables)**  
   Contiennent les données sous forme de lignes et colonnes.  
   Exemple : `users`, `reservations`

3. **Colonnes (Columns / Fields)**  
   Définissent les types de données et les attributs de chaque champ.  
   Exemple : `id INT`, `nom VARCHAR(50)`, `email VARCHAR(100)`

4. **Lignes (Rows / Records)**  
   Chaque ligne représente un enregistrement complet.  
   Exemple : `Jean, jean@gmail.com`

5. **Clés (Keys)**  
   - **Clé primaire (Primary Key)** : identifie chaque enregistrement de manière unique.  
     Exemple : `id` dans la table `users`
   - **Clé étrangère (Foreign Key)** : relie une table à une autre.  
     Exemple : `user_id` dans `reservations` qui référence `users(id)`

---

## 2. Types de commandes SQL (CRUD)

SQL se divise en plusieurs catégories selon l’action effectuée :

### a) DDL (Data Definition Language)
Permet de **définir ou modifier la structure** de la base.

```sql
-- Créer une base de données
CREATE DATABASE restaurant;

-- Créer une table
CREATE TABLE users (
  id INT PRIMARY KEY,
  nom VARCHAR(50),
  email VARCHAR(100)
);

-- Modifier une table
ALTER TABLE users ADD COLUMN age INT;

-- Supprimer une table
DROP TABLE users;
```

# Types de données SQL

Les **types de données SQL** définissent le format des valeurs que chaque colonne peut contenir.  
Ils sont classés par catégorie.

---

## 1. Types numériques

- `INT` / `INTEGER` : nombres entiers  
- `SMALLINT` : petits entiers  
- `BIGINT` : grands entiers  
- `DECIMAL(p, s)` / `NUMERIC(p, s)` : nombres décimaux précis (p = total de chiffres, s = chiffres après la virgule)  
- `FLOAT` / `REAL` : nombres à virgule flottante  
- `DOUBLE` : nombres flottants haute précision  

**Exemple :** `prix DECIMAL(10,2), quantite INT`

---

## 2. Types de chaînes de caractères

- `CHAR(n)` : chaîne de longueur fixe  
- `VARCHAR(n)` : chaîne de longueur variable  
- `TEXT` : texte long  

**Exemple :** `nom VARCHAR(50), description TEXT`

---

## 3. Types date et heure

- `DATE` : date (YYYY-MM-DD)  
- `TIME` : heure (HH:MM:SS)  
- `DATETIME` / `TIMESTAMP` : date et heure combinées  
- `YEAR` : année  

**Exemple :** `date_reservation DATE, heure_reservation TIME`

---

## 4. Types booléens

- `BOOLEAN` / `BOOL` : valeurs TRUE ou FALSE  

**Exemple :** `actif BOOLEAN`

---

## 5. Types binaires

- `BINARY(n)` : données binaires de longueur fixe  
- `VARBINARY(n)` : données binaires de longueur variable  
- `BLOB` : Binary Large Object (fichiers, images, PDF)  

**Exemple :** `contenu BLOB`

---

## 6. Types spéciaux (selon SGBD)

- `ENUM` : valeurs prédéfinies  
- `SET` : ensemble de valeurs possibles  
- `JSON` : données JSON (MySQL, PostgreSQL)  
- `UUID` : identifiant unique universel  

**Exemple :** `statut ENUM('actif','inactif')`

---

## 7. Résumé rapide

| Catégorie | Types principaux |
|-----------|-----------------|
| Numériques | INT, SMALLINT, BIGINT, DECIMAL, FLOAT, DOUBLE |
| Chaînes | CHAR, VARCHAR, TEXT |
| Dates / Heures | DATE, TIME, DATETIME, TIMESTAMP, YEAR |
| Booléens | BOOLEAN, BOOL |
| Binaires | BINARY, VARBINARY, BLOB |
| Spéciaux | ENUM, SET, JSON, UUID |

> ⚡ Astuce : Choisir le type de donnée adapté **optimise le stockage et les performances**.
