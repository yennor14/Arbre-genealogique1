# Yennor — Généalogie intelligente

Application Java de gestion d'arbres généalogiques avec assistant IA intégré (**Yennor AI Assistant**).

## Stack technique

| Couche | Technologie |
|--------|-------------|
| Backend | Java 17, Spring Boot 3.2, JPA/Hibernate |
| Sécurité | JWT, BCrypt, rôles USER/ADMIN |
| Base de données | H2 (dev), PostgreSQL (prod) |
| Frontend | React 18, TypeScript, Vite |
| IA | OpenAI API (optionnel) + moteur local |

## Structure du projet

```
yennor/
├── backend/          # API REST Spring Boot
├── frontend/         # Interface React premium
└── docs/             # Architecture & API
```

## Prérequis

- **JDK 17+**
- **Maven 3.8+**
- **Node.js 18+**

## Démarrage rapide

### Backend

```bash
cd backend
mvn spring-boot:run
```

API disponible sur `http://localhost:8080/api`

**Compte démo** (profil `dev`) :
- Email : `demo@yennor.com`
- Mot de passe : `demo1234`

Console H2 : `http://localhost:8080/api/h2-console`

### Frontend

```bash
cd frontend
npm install
npm run dev
```

Interface : `http://localhost:5173`

## Configuration IA (optionnel)

Variables d'environnement :

```bash
OPENAI_API_KEY=sk-...
OPENAI_ENABLED=true
```

Sans clé API, le chatbot fonctionne en mode local (analyse généalogique, biographies, détection d'incohérences).

## Endpoints principaux

| Méthode | Endpoint | Description |
|---------|----------|-------------|
| POST | `/api/auth/register` | Inscription |
| POST | `/api/auth/login` | Connexion JWT |
| GET | `/api/trees` | Liste des arbres |
| GET | `/api/trees/{id}/graph` | Graphe pour visualisation |
| CRUD | `/api/trees/{id}/persons` | Gestion des personnes |
| POST | `/api/trees/{id}/relationships` | Relations familiales |
| POST | `/api/chat` | Yennor AI Assistant |
| GET | `/api/trees/{id}/stats` | Statistiques |
| GET | `/api/trees/{id}/export/gedcom` | Export GEDCOM |

Voir [docs/API.md](docs/API.md) et [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md).

## Fonctionnalités implémentées

- Authentification JWT (inscription, connexion)
- Gestion multi-arbres généalogiques
- Personnes, relations (père, mère, enfant, conjoint, etc.)
- Visualisation graphique (zoom, déplacement)
- Export GEDCOM
- Statistiques familiales
- Chatbot IA avec détection d'incohérences
- Génération de biographies
- Recherche d'ancêtres
- Données de démonstration

## Fonctionnalités avancées

| Fonctionnalité | Description |
|----------------|-------------|
| **Cloudinary** | Upload photos/documents (fallback stockage local) |
| **Export PDF/PNG** | Export de l'arbre en PDF ou image |
| **Collaboration** | Invitation par email, rôles EDITOR/VIEWER, commentaires |
| **Carte interactive** | Leaflet + géocodage OpenStreetMap |
| **Reconnaissance faciale** | Enregistrement et matching de visages |
| **Assistant vocal** | Dictée vocale dans le chat (Web Speech API) |
| **WebSocket** | Notifications temps réel (STOMP) |

### Cloudinary

```bash
set CLOUDINARY_ENABLED=true
set CLOUDINARY_CLOUD_NAME=votre_cloud
set CLOUDINARY_API_KEY=...
set CLOUDINARY_API_SECRET=...
```

Sans Cloudinary, les fichiers sont stockés localement dans `./uploads`.

## Roadmap

- Mode sombre/clair
- Export PDF enrichi avec photos
- Modèles face-api.js complets

## Licence

Projet éducatif / démonstration — Yennor © 2026
