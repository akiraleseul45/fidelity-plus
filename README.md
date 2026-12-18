<p align="center"><img src="docs/banniere.jpg" alt="Fidelity Plus : ta carte de fidélité, partout" width="720"></p>

<p align="center">
  <a href="https://fidelity-plus.vercel.app"><b>Voir l'application en ligne</b></a> ·
  <a href="DOCUMENTATION.md">Documentation détaillée</a> ·
  <a href="DEPLOYMENT.md">Guide de déploiement</a>
</p>

# Fidelity Plus

Carte de fidélité digitale et réservation en ligne pour commerces de proximité. Le client affiche un QR code sur son téléphone, le commerçant le scanne avec le sien, et un point s'ajoute sur la carte du client chez ce commerce. **En production depuis octobre 2026.**

## Ce que fait l'application

- **Client** : inscription avec un simple pseudonyme, QR code personnel renouvelé toutes les 45 secondes, une carte de points par commerce, annuaire des partenaires avec carte, réservation en ligne et suivi de ses réservations.
- **Commerçant** : scanner plein écran, tableau de bord des clients, seuil et type de récompense réglables, espace pro de réservation (services, disponibilités, rendez-vous).
- **Administrateur** : console de suivi des partenaires et des signalements envoyés depuis l'application.

## Points techniques

- **Pas de mot de passe** : chaque compte reçoit un code de connexion, stocké uniquement sous forme d'empreinte (scrypt et HMAC-SHA256). Réponse en temps constant pour ne rien révéler.
- **QR infalsifiable** : jeton signé, valable 60 secondes et à usage unique, consommé dans la même transaction que l'ajout du point. Deux scans simultanés ne donnent qu'un seul point.
- **Sessions** : jeton d'accès de 15 minutes, jeton de rafraîchissement en cookie `httpOnly` avec rotation à chaque usage.
- **Protection** : validation Zod de chaque requête, limitation de débit par visiteur, en-têtes de sécurité (helmet), CORS restreint, verrou contre la double réservation.
- **RGPD** : consentement horodaté, pseudonyme plutôt que nom, email facultatif, suppression du compte par l'utilisateur.

## Architecture

```mermaid
flowchart LR
  U["Navigateur<br>mobile ou PC"] -->|HTTPS| V["Vercel<br>application Expo / React<br>TypeScript"]
  V -->|"/api (même origine)"| R["Render<br>API Node.js / Express"]
  R -->|TLS| P[("PostgreSQL<br>Supabase")]
  R --> M["Emails<br>Brevo / Resend"]
  R -.-> S["Sentry<br>erreurs"]
  G["GitHub Actions"] -->|"sauvegarde quotidienne"| B[("Cloudflare R2")]
```

Chaque fusion sur `main` redéploie automatiquement l'application (Vercel) et l'API (Render).

## Qualité

- **114 tests automatisés** (Jest et Supertest) : authentification, codes de connexion, fidélité, réservation, routes HTTP.
- **Intégration continue** sur chaque pull request : tests sur SQLite et sur PostgreSQL 17, détection des secrets (gitleaks), audit des dépendances de production.
- **Sauvegardes** : copie quotidienne de la base vers Cloudflare R2, et un test de restauration automatique chaque mois.
- **Deux audits de sécurité** en octobre 2026, corrigés par ordre de priorité, une branche et une pull request par lot (#3, #4).

## Comment ce projet est construit

Fidelity Plus est développé en « vibe coding » : je pilote un agent IA ([Claude Code](https://claude.com/claude-code)) qui écrit le code à partir de consignes précises, puis je relis, je teste et je fais auditer chaque évolution avant de la livrer. L'historique Git et les pull requests montrent ce cycle : fonctionnalité, audit, correctifs, mise en production.

## Lancer en local

```bash
# API (http://localhost:3000, SQLite par défaut)
cd backend
npm install
npm start

# Application web, dans un second terminal
cd app
npm install
npx expo start --web
```

Le fichier `backend/.env` doit contenir au minimum les secrets JWT et HMAC (voir [DOCUMENTATION.md](DOCUMENTATION.md#12-développement-local)). Tests : `cd backend && npm test`.

## Organisation du dépôt

| Dossier | Contenu |
|---|---|
| `app/` | Application Expo (React Native Web, TypeScript) : écrans, navigation, état (Zustand) |
| `backend/` | API Express : routes, services, accès aux données, migrations, tests |
| `.github/workflows/` | Intégration continue, sauvegarde et test de restauration de la base |
