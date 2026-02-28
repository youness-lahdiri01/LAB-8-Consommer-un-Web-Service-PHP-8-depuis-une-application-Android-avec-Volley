# 📚 Projet : Gestion des Étudiants  
(Android + PHP + MySQL)

---

## 🎯 Objectif du projet

Développer une application Android connectée à une base de données MySQL via un Web Service PHP.

Le projet permet de :

- Ajouter un étudiant
- Afficher la liste des étudiants
- Modifier un étudiant
- Supprimer un étudiant
- Tester l’API avec Postman

---

# 🛠️ Technologies utilisées

- MySQL
- PHP 8 (PDO)
- Android (Java)
- Volley
- Gson
- RecyclerView
- Postman

---

# 🗄️ PARTIE 1 : Base de données MySQL

## 1️⃣ Création de la base

```sql
CREATE DATABASE school1;
```

## 2️⃣ Création de la table

```sql
CREATE TABLE Etudiant (
  id INT AUTO_INCREMENT PRIMARY KEY,
  nom VARCHAR(50),
  prenom VARCHAR(50),
  ville VARCHAR(50),
  sexe VARCHAR(10)
);
```

## 3️⃣ Insertion de données de test

```sql
INSERT INTO Etudiant (nom, prenom, ville, sexe)
VALUES 
('Lachgar', 'Mohamed', 'Rabat', 'homme'),
('Safi', 'Amine', 'Marrakech', 'homme');
```

---

# 🌐 PARTIE 2 : Web Service PHP

## 📁 Structure du projet

```
projet/
 ├── classes/
 ├── connexion/
 ├── dao/
 ├── service/
 └── ws/
```

---

## 🔌 Connexion PDO (Connexion.php)

Connexion à la base :

```php
new PDO("mysql:host=localhost;dbname=school1;charset=utf8", "root", "");
```

---

## 🌍 Endpoints disponibles

### ➕ Ajouter un étudiant

URL :

```
http://localhost/projet/ws/createEtudiant.php
```

Méthode : POST

Paramètres :

- nom
- prenom
- ville
- sexe

Réponse JSON :

```json
{
  "success": true,
  "message": "Ajout OK",
  "data": [...]
}
```

---

### 📄 Charger la liste des étudiants

URL :

```
http://localhost/projet/ws/loadEtudiant.php
```

Méthode : GET

Réponse JSON :

```json
[
  {
    "id": 1,
    "nom": "Dupont",
    "prenom": "Sara",
    "ville": "Casablanca",
    "sexe": "femme"
  }
]
```

---

# 🧪 PARTIE 3 : Test avec Postman

## 🔹 Tester l’ajout (POST)

1. Ouvrir Postman
2. Choisir méthode **POST**
3. URL :

```
http://localhost/projet/ws/createEtudiant.php
```

4. Aller dans **Body**
5. Sélectionner :

```
x-www-form-urlencoded
```

6. Ajouter les champs :

| Key     | Value       |
|----------|------------|
| nom      | Dupont     |
| prenom   | Sara       |
| ville    | Casablanca |
| sexe     | femme      |

7. Cliquer sur **Send**

### Résultat attendu :

```json
{
  "success": true,
  "message": "Ajout OK",
  "data": [...]
}
```

---

## 🔹 Tester la récupération (GET)

Méthode : GET  

URL :

```
http://localhost/projet/ws/loadEtudiant.php
```

Résultat attendu :

```json
[
  {
    "id": 1,
    "nom": "Dupont",
    "prenom": "Sara",
    "ville": "Casablanca",
    "sexe": "femme"
  }
]
```

---
<img width="951" height="1000" alt="Screenshot 2026-02-28 223047" src="https://github.com/user-attachments/assets/c4ccb7a4-d196-4f2e-a131-e5d77978e840" />


# 📱 PARTIE 4 : Application Android

## 🔹 URL pour émulateur

⚠️ Ne jamais utiliser `localhost` sur Android.

Utiliser :

```java
http://10.0.2.2/projet/ws/createEtudiant.php
```

---
<img width="282" height="557" alt="Screenshot 2026-02-28 224427" src="https://github.com/user-attachments/assets/c605af53-94f6-44d8-8342-61e88618b956" />

## 🔹 Permission Internet

Dans `AndroidManifest.xml` :

```xml
<uses-permission android:name="android.permission.INTERNET"/>
```

---

## 🔹 Autoriser HTTP (Android 9+)

Dans `<application>` :

```xml
android:usesCleartextTraffic="true"
```

---

# 🔁 Fonctionnalités de l’application

✔ Ajouter un étudiant  
✔ Afficher la liste avec RecyclerView  
✔ Modifier un étudiant  
✔ Supprimer avec confirmation  
✔ Actualisation automatique après chaque action  

---

# 🧠 Concepts appris

- Communication Client / Serveur
- API REST
- Méthodes HTTP (GET / POST)
- Format JSON
- Volley pour requêtes réseau
- Gson pour parsing JSON
- Architecture Android + Backend PHP

---

# 🚀 Résultat final

Le projet démontre une intégration complète entre :

- MySQL (Base de données)
- PHP (Backend)
- Android (Application mobile)

---
<img width="1594" height="709" alt="Screenshot 2026-02-28 224437" src="https://github.com/user-attachments/assets/f58c85d3-3a60-45b7-853b-d86ebedc3b9c" />

