# Imana Gestion

**Langues / Languages:** [Français](#français) | [English](#english)

## Français

Imana Gestion est un projet d’apprentissage et de portfolio autour du développement web full stack. Il permet de pratiquer **Nuxt 4**, **Vue.js 3**, **Vuetify 4** et la connexion à des API.

Le projet est en cours de développement. Ce dépôt contient actuellement le frontend ; l’API backend doit être lancée séparément.

### Ce que vous pouvez découvrir

- Une page de connexion reliée à une API.
- Un tableau de bord qui affiche les nombres d’utilisateurs et de projets reçus de l’API.
- Une interface Vuetify avec un menu adapté aux petits écrans.
- Une organisation Nuxt avec des pages, des layouts et un plugin Vuetify.

Les autres liens du menu (utilisateurs, projets, paramètres, équipe, rapports et contacts) sont prévus pour de futures pages.

### Technologies

- Nuxt 4 et Vue.js 3
- Vuetify 4 et Material Design Icons
- TypeScript pour la configuration et certains fichiers
- pnpm pour la gestion des dépendances

### Lancer le projet

Prérequis : Node.js et pnpm.

1. Installez les dépendances :

   ```bash
   pnpm install
   ```

2. Démarrez une API compatible sur `http://localhost:3002`.
3. Lancez l’application Nuxt :

   ```bash
   pnpm dev
   ```

4. Ouvrez [http://localhost:3000](http://localhost:3000).

L’API doit autoriser les requêtes venant de `http://localhost:3000` (CORS). Sans API, les données du tableau de bord ne se chargeront pas et la connexion indiquera que le service est indisponible.

### Routes API attendues

| Méthode | Route | Réponse attendue |
| --- | --- | --- |
| `GET` | `/users` | Une liste d’utilisateurs |
| `GET` | `/projects` | Une liste de projets |
| `GET` | `/checkUser?email=...&pass=...` | Une liste vide si les identifiants sont refusés, une liste non vide s’ils sont acceptés |

Ces routes sont appelées sur `localhost:3002`. Le dossier `server/` ne contient pas encore de backend.

### Commandes utiles

```bash
pnpm dev       # Démarrer le serveur de développement
pnpm build     # Construire l’application
pnpm preview   # Prévisualiser la version construite
pnpm generate  # Générer une version statique
```

### Structure du projet

```text
app/
  layouts/
    default.vue  # Layout du tableau de bord
    login.vue    # Layout de connexion
  pages/
    index.vue    # Tableau de bord
    login.vue    # Formulaire de connexion
  plugins/
    vuetify.ts   # Configuration de Vuetify et des icônes
server/          # Emplacement prévu pour une future API Nuxt
```

### Note sur la sécurité

La connexion actuelle sert uniquement à l’apprentissage : elle enregistre un indicateur dans `localStorage` et ne constitue pas une authentification sécurisée. Pour une application en production, la vérification des utilisateurs et la gestion des sessions doivent être faites côté serveur.

## English

Imana Gestion is a learning and portfolio project focused on full-stack web development. It is an opportunity to practice **Nuxt 4**, **Vue.js 3**, **Vuetify 4**, and API integration.

The project is a work in progress. This repository currently contains the frontend; the backend API must be started separately.

### What you can explore

- A login page connected to an API.
- A dashboard displaying user and project counts returned by the API.
- A Vuetify interface with navigation designed for smaller screens.
- A Nuxt structure using pages, layouts, and a Vuetify plugin.

The other navigation links (users, projects, settings, team, reports, and contacts) are placeholders for future pages.

### Tech stack

- Nuxt 4 and Vue.js 3
- Vuetify 4 and Material Design Icons
- TypeScript for configuration and selected files
- pnpm for dependency management

### Run the project

Requirements: Node.js and pnpm.

1. Install the dependencies:

   ```bash
   pnpm install
   ```

2. Start a compatible API at `http://localhost:3002`.
3. Start the Nuxt application:

   ```bash
   pnpm dev
   ```

4. Open [http://localhost:3000](http://localhost:3000).

The API must allow requests from `http://localhost:3000` (CORS). Without the API, dashboard data will not load and the login page will report that the service is unavailable.

### Expected API routes

| Method | Route | Expected response |
| --- | --- | --- |
| `GET` | `/users` | A list of users |
| `GET` | `/projects` | A list of projects |
| `GET` | `/checkUser?email=...&pass=...` | An empty list when credentials are rejected, a non-empty list when they are accepted |

These routes are called on `localhost:3002`. The `server/` directory does not contain a backend yet.

### Useful commands

```bash
pnpm dev       # Start the development server
pnpm build     # Build the application
pnpm preview   # Preview the production build
pnpm generate  # Generate a static version
```

### Project structure

```text
app/
  layouts/
    default.vue  # Dashboard layout
    login.vue    # Login layout
  pages/
    index.vue    # Dashboard
    login.vue    # Login form
  plugins/
    vuetify.ts   # Vuetify and icon setup
server/          # Planned location for a Nuxt API
```

### Security note

The current login flow is for learning purposes only: it stores a flag in `localStorage` and is not secure authentication. A production application should verify users and manage sessions on the server.

## Me contacter / Contact me

Des questions, des suggestions ou une idée de collaboration ? [Contactez-moi sur GitHub](https://github.com/IMANA47) ou [ouvrez une issue sur ce projet](https://github.com/IMANA47/Imana_Gestion/issues).

Questions, suggestions, or interested in collaborating? [Contact me on GitHub](https://github.com/IMANA47) or [open an issue in this project](https://github.com/IMANA47/Imana_Gestion/issues).