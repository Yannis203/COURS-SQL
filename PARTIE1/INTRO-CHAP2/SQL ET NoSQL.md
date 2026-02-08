# Bases de données : relationnelles vs non relationnelles
ctrl shift v (pour previsualiser)

## 1. Base de données relationnelle (RDB)

Une base de données relationnelle organise les données **dans des tables liées entre elles**.

- **Exemples** : MySQL, PostgreSQL, Oracle, SQL Server
- **Structure** :
  - Tables
  - Colonnes (champs)
  - Lignes (enregistrements)
  - Relations (clés primaires et étrangères)
- **Avantages** :
  - Intégrité des données
  - Requêtes puissantes (SQL)
  - Idéal pour les applications avec utilisateurs, paiements, réservations
- **Inconvénients** :
  - Schéma rigide
  - Scalabilité horizontale plus difficile

### Exemple SQL
```sql
-- Table utilisateurs
CREATE TABLE users (
  id INT PRIMARY KEY,
  nom VARCHAR(50),
  email VARCHAR(100)
);

-- Table réservations liées à utilisateurs
CREATE TABLE reservations (
  id INT PRIMARY KEY,
  user_id INT,
  date_reservation DATE,
  FOREIGN KEY (user_id) REFERENCES users(id)
);
```
## 2. Base de données non relationnelle (NoSQL)

Une base de données non relationnelle stocke les données **sans tables ni relations strictes**.

- **Exemples** : MongoDB, Firebase, Cassandra, Redis
- **Structure** :
  - Documents JSON ou clés-valeurs
  - Données imbriquées
- **Avantages** :
  - Très flexible
  - Scalabilité horizontale facile
  - Idéal pour données changeantes ou gros volumes
- **Inconvénients** :
  - Pas d’intégrité référentielle
  - Risque de duplication de données
  - Requêtes complexes plus difficiles

### Exemple NoSQL (MongoDB)
```json
{
  "nom": "Jean",
  "email": "jean@gmail.com",
  "reservations": [
    { "date": "2026-02-01", "table": 5 },
    { "date": "2026-02-10", "table": 2 }
  ]
}
