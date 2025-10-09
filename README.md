# 🎉 YouEvent - Backend (Spring Boot)

YouEvent est une application web moderne permettant aux organisateurs de publier leurs événements et aux utilisateurs de s’y inscrire facilement.  
Ce dépôt contient la partie **backend**, développée avec **Java 17 / Spring Boot 3**, et exposant une **API RESTful** consommée par un frontend React.

---

## 🚀 Fonctionnalités principales

### 👥 Utilisateurs
- Création de compte (utilisateur, organisateur, administrateur)
- Authentification avec **JWT**
- Rôles et permissions : `USER`, `ORGANIZER`, `ADMIN`

### 🎫 Événements
- CRUD complet (création, modification, suppression, consultation)
- Recherche et filtrage (par catégorie, date, lieu)
- Pagination et cache des événements populaires

### 🧾 Inscriptions
- Inscription d’un utilisateur à un événement
- Validation des places disponibles
- Gestion du statut d’inscription (confirmé / annulé)

### ⚙️ Administration
- Gestion des utilisateurs
- Statistiques (nombre d’événements, inscriptions, etc.)
- Optimisations (cache Redis, requêtes Eloquent optimisées)

---

## 🧩 Architecture

**Stack technique :**

| Couche | Technologie |
|---------|--------------|
| Framework principal | Spring Boot 3 |
| ORM / Persistence | Spring Data JPA (Hibernate) |
| Base de données | PostgreSQL |
| Cache | Redis |
| Authentification | Spring Security + JWT |
| Tests | JUnit 5 + Mockito |
| Build | Maven |
| Documentation API | Springdoc OpenAPI (Swagger UI) |

---

## 📂 Structure du projet

```
youevent-backend/
│
├── src/
│   ├── main/java/com/youevent/
│   │   ├── YouEventApplication.java
│   │   ├── config/
│   │   ├── controller/
│   │   ├── dto/
│   │   ├── entity/
│   │   ├── repository/
│   │   ├── service/
│   │   └── exception/
│   └── resources/
│       ├── application.yml
│       └── data.sql
└── pom.xml
```

---

## ⚙️ Installation et exécution

### 🔧 Prérequis
- **Java 17+**
- **Maven 3.8+**
- **PostgreSQL**
- **Redis**

### 💻 Lancement local

```bash
git clone https://github.com/<ton-user>/youevent-backend.git
cd youevent-backend
mvn spring-boot:run
```

Le backend sera disponible sur : [http://localhost:8080](http://localhost:8080)

---

## 🧠 Endpoints principaux

| Méthode | Endpoint | Description |
|----------|-----------|-------------|
| POST | `/api/auth/register` | Inscription utilisateur |
| POST | `/api/auth/login` | Authentification (JWT) |
| GET | `/api/events` | Liste des événements |
| GET | `/api/events/{id}` | Détails d’un événement |
| POST | `/api/events` | Créer un événement |
| PUT | `/api/events/{id}` | Modifier un événement |
| DELETE | `/api/events/{id}` | Supprimer un événement |
| POST | `/api/events/{id}/register` | Inscription à un événement |

Documentation Swagger : [http://localhost:8080/swagger-ui.html](http://localhost:8080/swagger-ui.html)

---

## 🧪 Tests

```bash
mvn test
```

---

## 🐳 Docker Compose

```yaml
version: '3.8'
services:
  postgres:
    image: postgres:15
    environment:
      POSTGRES_USER: youevent
      POSTGRES_PASSWORD: secret
      POSTGRES_DB: youevent
    ports:
      - "5432:5432"

  redis:
    image: redis:7
    ports:
      - "6379:6379"

  backend:
    build: .
    ports:
      - "8080:8080"
    depends_on:
      - postgres
      - redis
```

---

## 🧩 Entités principales

- **User** : id, name, email, password, role
- **Event** : id, title, description, date, lieu, capacity, category, organizer
- **Category** : id, name
- **Registration** : id, event, user, status (CONFIRMED / CANCELLED)

---

## 🧑‍💻 Auteur

**YouEvent Project**  
Développée par : *KHAOUA Maryem*  
📧 maryem.khaoua@gmail.com

---

## 📄 Licence

Projet sous licence **MIT**.
