# NeuroBot

Prototype web de conversation autour des neurosciences. L’interface en HTML, CSS et JavaScript transmet les messages à une API Express, qui relaie les requêtes vers Gemini.

> **Usage pédagogique uniquement.** Les réponses générées peuvent être inexactes. NeuroBot ne fournit ni diagnostic, ni conseil médical. N’y saisissez aucune donnée personnelle ou médicale.

## Fonctionnalités

- Interface de chat dans le navigateur.
- Envoi des questions à une API backend Express.
- Réponses générées par l’API Gemini.
- Filtrage simple des réponses autour de termes de neurosciences.

## Architecture

```text
index.html + design/style.css
          ↓
script/script.js
          ↓ POST /api/chat
server/server.js
          ↓
API Gemini
```

## Technologies

- Interface : HTML5, CSS3 et JavaScript natif.
- Backend : Node.js, Express et node-fetch.
- Génération de réponses : API Gemini.

## Lancer le backend en local

Prérequis : Node.js, npm et une clé API Gemini.

Depuis la racine du dépôt :

```bash
cd server
npm install
```

Créez un fichier `.env` dans le dossier `server` :

```dotenv
GEMINI_API_KEY=votre_cle_api
PORT=3000
```

Démarrez l’API :

```bash
npm start
```

La clé doit rester dans le backend. Le fichier `.env` est ignoré par Git : ne publiez jamais votre clé dans le code ou dans un commit.

## Lancer l’interface en local

Le fichier `script/script.js` pointe actuellement vers le service backend hébergé. Pour utiliser le backend local, remplacez temporairement l’URL de l’API par :

```text
http://localhost:3000/api/chat
```

Depuis la racine du dépôt, démarrez ensuite un serveur statique sur le port autorisé par la configuration CORS :

```bash
python -m http.server 5500
```

Ouvrez ensuite `http://127.0.0.1:5500` dans votre navigateur.

## Limites connues

Ce dépôt est un prototype personnel. Avant une utilisation publique à plus grande échelle, le backend doit notamment recevoir des protections contre les abus, limiter et valider les entrées, et éviter de journaliser les messages des utilisateurs. L’intégration d’un modèle génératif ne garantit pas l’exactitude des réponses.
