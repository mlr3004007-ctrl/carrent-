# Guide de Configuration Backend pour Site de Location de Voitures

## Option 1: Node.js + Express + MongoDB (Recommandé)

### Étape 1: Créer le Backend

```bash
# Dans le dossier principal
mkdir backend
cd backend
npm init -y
npm install express mongoose cors dotenv bcryptjs jsonwebtoken multer
npm install -D nodemon
```

### Étape 2: Structure du Backend
```
backend/
├── models/
│   ├── Car.js
│   ├── User.js
│   ├── Reservation.js
│   └── SiteSettings.js
├── routes/
│   ├── cars.js
│   ├── users.js
│   ├── reservations.js
│   └── auth.js
├── middleware/
│   └── auth.js
├── uploads/
├── .env
└── server.js
```

### Étape 3: Configuration MongoDB

1. **MongoDB Atlas (Cloud - Gratuit):**
   - Créez un compte sur https://www.mongodb.com/atlas
   - Créez un cluster gratuit
   - Obtenez votre connection string

2. **MongoDB Local:**
   - Téléchargez MongoDB Community Server
   - Installez et démarrez le service

### Étape 4: Fichier .env
```env
PORT=5000
MONGODB_URI=mongodb+srv://username:password@cluster.mongodb.net/car-rental
JWT_SECRET=votre-secret-jwt-super-securise
```

### Étape 5: server.js
```javascript
const express = require('express');
const mongoose = require('mongoose');
const cors = require('cors');
require('dotenv').config();

const app = express();

// Middleware
app.use(cors());
app.use(express.json());
app.use('/uploads', express.static('uploads'));

// Routes
app.use('/api/auth', require('./routes/auth'));
app.use('/api/cars', require('./routes/cars'));
app.use('/api/reservations', require('./routes/reservations'));
app.use('/api/users', require('./routes/users'));

// MongoDB Connection
mongoose.connect(process.env.MONGODB_URI)
  .then(() => console.log('MongoDB Connected'))
  .catch(err => console.log(err));

const PORT = process.env.PORT || 5000;
app.listen(PORT, () => console.log(`Server running on port ${PORT}`));
```

## Option 2: Supabase (Base de données Cloud)

### Avantages:
- ✅ Gratuit jusqu'à 500MB
- ✅ Configuration simple
- ✅ API REST automatique
- ✅ Interface web pour gérer les données

### Configuration:
1. Créez un compte sur https://supabase.com
2. Créez un nouveau projet
3. Configurez vos tables via l'interface
4. Utilisez l'API client JavaScript

## Option 3: Firebase (Google)

### Avantages:
- ✅ Gratuit avec limites généreuses
- ✅ Base de données en temps réel
- ✅ Authentification intégrée
- ✅ Hébergement gratuit

## Option 4: JSON Server (Développement rapide)

### Pour tests rapides:
```bash
npm install -g json-server
# Créer db.json avec vos données
json-server --watch db.json --port 3001
```

## Recommandation

Pour un site commercial de location de voitures, je recommande **Option 1 (Node.js + MongoDB)** car:
- ✅ Contrôle total sur vos données
- ✅ Scalabilité
- ✅ Sécurité avancée
- ✅ Fonctionnalités personnalisées
- ✅ Pas de dépendance externe

## Prochaines Étapes

1. Choisissez votre option préférée
2. Je peux vous aider à:
   - Configurer le backend complet
   - Créer les modèles de données
   - Connecter le frontend au backend
   - Déployer le site en production

Quelle option préférez-vous ?