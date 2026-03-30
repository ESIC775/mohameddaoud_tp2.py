# API REST - Gestion des Étudiants

Une API REST simple construite avec **Flask** (Python) pour gérer une liste d'étudiants.

---

## Technologies utilisées

- **Python 3**
- **Flask** — micro-framework web pour créer des APIs REST

---

## Installation & Lancement

```bash
# Installer Flask
pip3 install flask

# Lancer le serveur
python3 app.py
```

Le serveur démarre sur : `http://127.0.0.1:5000`

---

## Structure du projet

```
mohamed_python_TP1/
├── app.py       # Code principal de l'API
└── README.md    # Documentation
```

---

## Endpoints de l'API

### 1. `GET /` — Page d'accueil

Vérifie que le serveur fonctionne.

```bash
curl http://127.0.0.1:5000/
```

**Réponse :**

```
Bienvenue dans l'API de gestion des étudiants
```

---

### 2. `GET /students` — Lister tous les étudiants

Retourne la liste complète des étudiants en JSON.

```bash
curl http://127.0.0.1:5000/students
```

**Réponse :**

```json
[
  { "id": 1, "name": "Youcef", "age": 21 },
  { "id": 2, "name": "Mohamed", "age": 22 },
  { "id": 3, "name": "Melousta", "age": 25 },
  { "id": 4, "name": "Issa", "age": 23 }
]
```

---

### 3. `GET /students/<id>` — Afficher un étudiant

Retourne les informations d'un étudiant par son `id`.

```bash
curl http://127.0.0.1:5000/students/1
```

**Réponse (succès) :**

```json
{ "id": 1, "name": "Youcef", "age": 21 }
```

**Réponse (non trouvé) :**

```json
{ "erreur": "L'étudiant n'existe pas" }
```

> Code HTTP : `404`

---

### 4. `POST /students` — Ajouter un étudiant

Crée un nouvel étudiant. Les données sont envoyées en JSON dans le corps de la requête.

```bash
curl -X POST http://127.0.0.1:5000/students \
     -H "Content-Type: application/json" \
     -d '{"name": "Karim", "age": 24}'
```

**Réponse :**

```json
{ "id": 5, "name": "Karim", "age": 24 }
```

> Code HTTP : `201 Created`

---

### 5. `PUT /students/<id>` — Mettre à jour un étudiant

Modifie les données d'un étudiant existant.

```bash
curl -X PUT http://127.0.0.1:5000/students/1 \
     -H "Content-Type: application/json" \
     -d '{"age": 22}'
```

**Réponse (succès) :**

```json
{ "id": 1, "name": "Youcef", "age": 22 }
```

**Réponse (non trouvé) :**

```json
{ "message": "Etudiant non trouvé" }
```

> Code HTTP : `404`

---

### 6. `DELETE /students/<id>` — Supprimer un étudiant

Supprime un étudiant de la liste par son `id`.

```bash
curl -X DELETE http://127.0.0.1:5000/students/2
```

**Réponse :**

```json
{ "message": "Etudiant supprimé" }
```

---

## Tableau récapitulatif

| Méthode HTTP | URL              | Action                    | Code retour |
| ------------ | ---------------- | ------------------------- | ----------- |
| GET          | `/students`      | Lister tous les étudiants | 200         |
| GET          | `/students/<id>` | Afficher un étudiant      | 200 / 404   |
| POST         | `/students`      | Ajouter un étudiant       | 201         |
| PUT          | `/students/<id>` | Modifier un étudiant      | 200 / 404   |
| DELETE       | `/students/<id>` | Supprimer un étudiant     | 200         |

---

## Concepts clés utilisés

| Concept                      | Explication                                                           |
| ---------------------------- | --------------------------------------------------------------------- |
| `Flask`                      | Framework Python pour créer des applications web et APIs              |
| `@app.route()`               | Décorateur qui associe une URL à une fonction Python                  |
| `jsonify()`                  | Convertit un objet Python (dict/list) en réponse JSON                 |
| `request.get_json()`         | Récupère les données JSON envoyées par le client                      |
| `methods=['GET','POST',...]` | Définit les méthodes HTTP acceptées par l'endpoint                    |
| `debug=True`                 | Mode développement : recharge automatique + affichage des erreurs     |
| `global students`            | Permet de modifier la variable globale `students` depuis une fonction |

---

## Codes HTTP utilisés

| Code  | Signification                         |
| ----- | ------------------------------------- |
| `200` | OK — Requête réussie                  |
| `201` | Created — Ressource créée avec succès |
| `404` | Not Found — Ressource introuvable     |
