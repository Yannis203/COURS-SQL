# Systèmes de Gestion de Bases de Données (SGBD)

Un **SGBD** (Système de Gestion de Bases de Données) est un logiciel qui permet de **stocker, organiser, manipuler et sécuriser des données** de manière efficace. Il agit comme un intermédiaire entre les applications et les données.

---

## 1. Définition générale

Un SGBD gère :
- La **création et organisation des bases de données**
- Le **stockage des données**
- Les **interrogations et modifications** via un langage (SQL ou API)
- La **sécurité et intégrité des données**
- La **gestion des accès** et des utilisateurs

**Exemples de SGBD** :  
- **Relationnels** : MySQL, PostgreSQL, Oracle, SQL Server  
- **Non relationnels (NoSQL)** : MongoDB, Firebase, Cassandra, Redis  

---

## 2. SGBD relationnel (RDBMS)

### Définition
Un SGBD relationnel stocke les données **dans des tables avec relations claires** entre elles.

### Caractéristiques
- Tables avec **lignes et colonnes**  
- Relations via **clés primaires et étrangères**  
- Langage utilisé : **SQL**  

### Avantages
- Intégrité et cohérence des données  
- Requêtes puissantes avec `JOIN`, `GROUP BY`, `ORDER BY`  
- Idéal pour systèmes financiers, réservations, ERP  

### Inconvénients
- Schéma rigide (modification difficile après création)  
- Scalabilité horizontale plus complexe  
- Moins flexible pour des données très variées  

### Exemple SQL

```sql
-- Table utilisateurs
CREATE TABLE users (
  id INT PRIMARY KEY,
  nom VARCHAR(50),
  email VARCHAR(100)
);

-- Table réservations liées aux utilisateurs
CREATE TABLE reservations (
  id INT PRIMARY KEY,
  user_id INT,
  date_reservation DATE,
  FOREIGN KEY (user_id) REFERENCES users(id)
);
```

## 3. SGBD non relationnel (NoSQL)

### Définition
Un SGBD non relationnel stocke les données **sans tables ni relations strictes**, souvent sous forme de **documents JSON ou clé-valeur**.

### Caractéristiques
- Données imbriquées  
- Pas de `JOIN`  
- Langage d’accès : JSON / API  

### Avantages
- Très flexible  
- Scalabilité horizontale facile  
- Idéal pour Big Data, applications temps réel, réseaux sociaux  

### Inconvénients
- Pas d’intégrité référentielle automatique  
- Risque de duplication des données  
- Requêtes complexes parfois difficiles  

### Exemple MongoDB (document JSON)
```json
{
  "nom": "Jean",
  "email": "jean@gmail.com",
  "reservations": [
    { "date": "2026-02-01", "table": 5 },
    { "date": "2026-02-10", "table": 2 }
  ]
}
