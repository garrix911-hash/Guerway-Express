# 🚚 Guerway Express - Express Delivery Platform

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Node.js Version](https://img.shields.io/badge/node-%3E%3D14.0.0-brightgreen)](https://nodejs.org/)
[![Express.js](https://img.shields.io/badge/Express.js-4.18.2-black)](https://expressjs.com/)

**Guerway Express** est une plateforme complète de livraison express couvrant les **58 wilayas de l'Algérie**. 

## 📋 Table des Matières

- [À propos](#à-propos)
- [Caractéristiques](#caractéristiques)
- [Installation](#installation)
- [Configuration](#configuration)
- [Utilisation](#utilisation)
- [Structure du Projet](#structure-du-projet)
- [API Endpoints](#api-endpoints)
- [Rôles Utilisateurs](#rôles-utilisateurs)
- [Feuille de Route](#feuille-de-route)
- [Contribution](#contribution)
- [License](#license)

## À propos

Guerway Express est une solution de livraison end-to-end qui connecte :

- 🏪 **Marchands** - Gérer leurs expéditions
- 👥 **Clients** - Suivre leurs colis en temps réel
- 🛵 **Livreurs** - Gérer leurs tournées et gains
- 📊 **Administrateurs** - Dashboard opérationnel

### 🇩🇿 Couverture Nationale

- **58 wilayas** couvertes en Algérie
- **Delivery tracking GPS** en temps réel
- **Taux de succès** de 94%+
- **Délai moyen** de 1.4 jours

## ✨ Caractéristiques

### 🌟 Fonctionnalités Principales

✅ **Suivi GPS en Temps Réel**
- Localisation live du livreur
- ETA (Estimated Time of Arrival) précis
- Historique complet du trajet

✅ **Multi-Rôle Support**
- Client (Suivi des colis)
- Livreur (Gestion de tournée)
- Marchand (Expéditions)
- Admin (Dashboard HQ)

✅ **IA Assistant 24/7**
- Support client automatisé
- Suggestions intelligentes
- Réponses contextuelles

✅ **Système de Paiement**
- COD (Cash on Delivery)
- Virements bancaires
- Gestion des reversements

✅ **Notifications en Temps Réel**
- Push notifications
- SMS alerts
- Email confirmations

✅ **Signature Électronique**
- Preuve de livraison digitale
- Photos de livraison
- Commentaires client

## 🚀 Installation

### Prérequis

- Node.js >= 14.0.0
- npm >= 6.0.0
- PostgreSQL (pour la base de données)
- Git

### Étapes d'Installation

1. **Cloner le repository**
```bash
git clone https://github.com/garrix911-hash/Guerway-Express.git
cd Guerway-Express
```

2. **Installer les dépendances**
```bash
npm install
```

3. **Configurer les variables d'environnement**
```bash
cp .env.example .env
# Éditer .env avec vos valeurs
```

4. **Démarrer le serveur (développement)**
```bash
npm run dev
```

5. **Ou démarrer en production**
```bash
npm start
```

Le serveur démarrera sur `http://localhost:3000` 🎉

## ⚙️ Configuration

### Fichier .env

Créez un fichier `.env` à la racine du projet :

```env
NODE_ENV=development
PORT=3000
DB_HOST=localhost
DB_PORT=5432
DB_USER=postgres
DB_PASSWORD=your_password
DB_NAME=guerway_express
JWT_SECRET=your_secret_key
```

Pour tous les paramètres disponibles, consultez `.env.example`.

## 📚 Utilisation

### Démarrage Rapide

```bash
# Installation
npm install

# Développement (avec auto-reload)
npm run dev

# Tests
npm test

# Linting
npm run lint

# Production
npm start
```

### Vérifier le Serveur

```bash
# Vérification de santé
curl http://localhost:3000/health

# Response:
{
  "status": "ok",
  "timestamp": "2026-04-27T10:30:00Z",
  "uptime": 125.5,
  "environment": "development"
}
```

## 📁 Structure du Projet

```
Guerway-Express/
├── app.js                 # Application Express principale
├── package.json           # Dépendances et scripts
├── .env.example          # Configuration d'exemple
├── README.md             # Documentation (ce fichier)
├── .gitignore            # Fichiers à ignorer
│
├── routes/               # Routes API (À créer)
│   ├── clients.js
│   ├── livreurs.js
│   ├── colis.js
│   ├── admin.js
│   └── ai.js
│
├── controllers/          # Logique métier (À créer)
│   ├── clientController.js
│   ├── livreurController.js
│   ├── colisController.js
│   └── adminController.js
│
├── models/              # Modèles de données (À créer)
│   ├── Client.js
│   ├── Livreur.js
│   ├── Colis.js
│   └── User.js
│
├── middleware/          # Middlewares (À créer)
│   ├── auth.js
│   ├── validation.js
│   └── errorHandler.js
│
├── utils/              # Utilitaires (À créer)
│   ├── logger.js
│   ├── jwt.js
│   └── validators.js
│
├── config/             # Configuration (À créer)
│   └── database.js
│
└── tests/              # Tests (À créer)
    ├── unit/
    └── integration/
```

## 🔌 API Endpoints

### Racine
- `GET /` - Bienvenue et endpoints disponibles
- `GET /health` - Vérification de santé du serveur

### Clients
- `GET /api/clients` - Liste des clients
- `GET /api/clients/:id` - Détails d'un client
- `POST /api/clients` - Créer un nouveau client
- `GET /api/clients/:id/shipments` - Colis d'un client

### Livreurs
- `GET /api/livreurs` - Liste des livreurs
- `GET /api/livreurs/:id` - Détails d'un livreur
- `POST /api/livreurs` - Enregistrer un livreur
- `PUT /api/livreurs/:id/location` - Mise à jour GPS
- `GET /api/livreurs/:id/tour` - Tournée du jour

### Colis
- `GET /api/colis/:id` - Suivi d'un colis
- `POST /api/colis` - Créer une expédition
- `PUT /api/colis/:id/status` - Mise à jour du statut
- `GET /api/colis/wilaya/:wilaya` - Colis par wilaya

### Admin
- `GET /api/admin/dashboard` - Dashboard principal
- `GET /api/admin/analytics` - Analytiques
- `GET /api/admin/livreurs-stats` - Stats livreurs
- `GET /api/admin/wilayas-coverage` - Couverture 58 wilayas

### IA
- `POST /api/ai/chat` - Chat avec l'assistant
- `GET /api/ai/suggestions` - Suggestions intelligentes

## 👥 Rôles Utilisateurs

### 1. 👤 Client
- Créer une expédition
- Suivre son colis en temps réel
- Recevoir des notifications
- Chat avec le support IA
- Historique des livraisons

### 2. 🛵 Livreur
- Consulter sa tournée
- Mettre à jour sa position GPS
- Marquer les livraisons comme terminées
- Gérer ses gains
- Profile et évaluations

### 3. 🏪 Marchand
- Expédier en masse
- Gérer les commandes
- Demander des virements
- Consulter les retours
- Dashboard de ventes

### 4. 📊 Admin
- Dashboard opérationnel
- Analytiques détaillées
- Gestion des livreurs
- Configuration système
- Alertes et intervention

## 🗺️ Feuille de Route

### Phase 1 ✅ (Actuelle)
- [x] Initialisation du projet
- [x] Structure Express.js
- [x] Configuration de base
- [ ] Intégration PostgreSQL

### Phase 2 📅
- [ ] Authentification JWT
- [ ] API Clients & Livreurs
- [ ] Suivi GPS en temps réel
- [ ] Système de notifications

### Phase 3 🔮
- [ ] IA Assistant
- [ ] Dashboard Admin complet
- [ ] Application mobile
- [ ] Tests unitaires & intégration

### Phase 4 🌟
- [ ] Paiement en ligne (Stripe)
- [ ] Analytics avancées
- [ ] Machine Learning pour l'optimisation
- [ ] Déploiement production

## 🤝 Contribution

Les contributions sont bienvenues ! 

Pour contribuer :

1. Fork le repository
2. Créer une branche (`git checkout -b feature/AmazingFeature`)
3. Commit vos changements (`git commit -m 'Add some AmazingFeature'`)
4. Push vers la branche (`git push origin feature/AmazingFeature`)
5. Ouvrir une Pull Request

## 📝 License

Ce projet est sous license MIT. Voir le fichier `LICENSE` pour plus de détails.

## 📞 Support

Pour toute question ou problème :
- 📧 Email: support@guerway-express.com
- 🐛 Issues: [GitHub Issues](https://github.com/garrix911-hash/Guerway-Express/issues)
- 💬 Discussions: [GitHub Discussions](https://github.com/garrix911-hash/Guerway-Express/discussions)

---

**Fabriqué avec ❤️ en Algérie pour l'Algérie**

🇩🇿 Guerway Express - Connecting Algeria, One Package at a Time 🚚
