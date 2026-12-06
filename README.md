# VICE SCHOOL — *Votre école, autrement.*

Plateforme scolaire : site web (Next.js), application iOS/Android native (Expo / React Native, pas de WebView) et API commune (Node.js + PostgreSQL). Les trois partagent les mêmes comptes et les mêmes données.

> **État : phase 1.** Socle complet : authentification, synchronisation, tableau de bord, notes, emploi du temps, devoirs, absences, notifications, personnalisation, administration, RGPD. Messagerie, emails, documents, calendrier général, outils et notifications push arrivent en phase 2 (feuille de route en bas). Aucun bouton de l'interface ne pointe vers une fonction absente.

---

## Architecture

```
vice-school/
├── packages/shared     # Code commun web + mobile + API (TypeScript pur)
│   └── src/
│       ├── tokens.ts   # Palette, thèmes clair/sombre, préréglages de couleur
│       ├── grades.ts   # Calcul des moyennes (coefficients, notes spéciales) — testé
│       ├── ics.ts      # Lecteur iCal RFC 5545 (fuseaux, heure d'été, annulations) — testé
│       ├── widgets.ts  # Registre et opérations des widgets du dashboard — testé
│       ├── roles.ts    # Rôles et matrice de permissions (moindre privilège)
│       ├── schemas.ts  # Validation zod des requêtes (partagée client/serveur)
│       └── types.ts    # Contrats d'API (DTO)
├── apps/api            # Fastify 5 + Prisma 6 + PostgreSQL
│   ├── prisma/schema.prisma
│   └── src/
│       ├── routes/     # auth, me, school-accounts, data, dashboard, notifications, admin
│       ├── sync/       # moteur de synchronisation + fournisseurs (DEMO, ICS, Pronote, ÉcoleDirecte)
│       ├── lib/        # chiffrement, mots de passe, JWT, fetch anti-SSRF, audit
│       └── plugins/auth.ts
├── apps/web            # Next.js 15 (App Router) + Tailwind CSS 4
└── apps/mobile         # Expo SDK 52 + Expo Router 4
```

**Flux de données.** Un *compte scolaire* relie un utilisateur à une source (fournisseur). Le moteur (`apps/api/src/sync/engine.ts`) appelle le fournisseur puis remplace **uniquement** les types de données renvoyés (un flux iCal ne touche jamais aux notes). Chaque enregistrement porte sa `source` ; tout ce qui vient du compte démo est stocké avec `source = DEMO` et affiché partout avec le badge **« Données fictives »**. Les changements détectés (nouvelle note, cours annulé, changement de salle, nouveau devoir, absence) créent des notifications. Une synchronisation en arrière-plan tourne toutes les `SYNC_INTERVAL_MINUTES`.

### Intégrations scolaires

| Source | État | Synchronisé |
|---|---|---|
| Établissement de démonstration | Disponible | Notes, moyennes, emploi du temps, devoirs, absences — **fictifs et marqués comme tels** |
| Calendrier iCal / ICS (lien ou fichier) | Disponible | Emploi du temps, cours annulés (si présents), vacances |
| Pronote | **Désactivé** | — |
| ÉcoleDirecte | **Désactivé** | — |

Pronote et ÉcoleDirecte n'ont pas d'API publique documentée pour les applications tierces. Ils apparaissent avec une explication et une alternative (lien iCal), mais **aucun identifiant n'est demandé ni stocké** tant que le connecteur n'est pas activé. Pour en activer un : implémenter `prepare()` et `fetch()` dans `apps/api/src/sync/providers/` en renvoyant un `SyncPayload`, puis passer `available: true`.

### Sécurité et RGPD

- Mots de passe : argon2id (19 MiB, t=2). Temps de réponse constant pour les emails inconnus.
- Sessions : JWT d'accès 15 min + jeton de rafraîchissement opaque 30 j **rotatif**, stocké haché (SHA-256). Web : cookie `httpOnly; SameSite=Strict`. Mobile : Keychain / Keystore via `expo-secure-store`. Liste et révocation des sessions ; révocation des autres sessions au changement de mot de passe.
- Identifiants scolaires : AES-256-GCM, liés à leur ligne par AAD. Jamais renvoyés au client ni exportés.
- Liens iCal : récupérés avec protection SSRF (https uniquement, IP privées refusées à chaque redirection, délai et taille max).
- Rôles Élève / Professeur / Personnel / Administrateur ; le rôle est relu en base à chaque requête.
- Limitation de débit (renforcée sur l'authentification), journaux sans secrets, journal d'audit.
- RGPD : consentement, accord du responsable légal sous 15 ans (vérifié côté serveur), export complet, suppression en cascade, déconnexion d'un compte scolaire = effacement de ses données. Page `/privacy` fournie **comme modèle à faire valider juridiquement**.

---

## Lancer le projet

Prérequis : Node.js ≥ 20.11, pnpm 9, Docker. Mobile : Expo Go, simulateur iOS ou émulateur Android.

```bash
pnpm install
docker compose up -d

cp apps/api/.env.example apps/api/.env
node -e "console.log('JWT_SECRET=' + require('crypto').randomBytes(48).toString('base64'))"
node -e "console.log('CREDENTIALS_KEY=' + require('crypto').randomBytes(32).toString('base64'))"
#   -> coller les deux valeurs dans apps/api/.env

pnpm --filter @vice/api exec prisma migrate dev --name init
pnpm db:seed-admin -- admin@exemple.fr "MotDePasse2026" Prénom Nom   # facultatif

pnpm dev:api                                     # http://localhost:4000
cp apps/web/.env.example apps/web/.env.local
pnpm dev:web                                     # http://localhost:3000
cp apps/mobile/.env.example apps/mobile/.env     # IP locale de l'ordinateur
pnpm dev:mobile                                  # QR code -> Expo Go
```

Ensuite : créer un compte → **Comptes scolaires** → *Établissement de démonstration*, ou coller le lien iCal de l'emploi du temps.

Versions Expo incompatibles : `pnpm --filter @vice/mobile exec expo install --fix`.

### Tests

```bash
pnpm test        # shared : moyennes, iCal, widgets — api : chiffrement, garde SSRF
pnpm typecheck
```

### Déploiement

- **API** : conteneur Node 20 derrière HTTPS, `COOKIE_SECURE=true`, `WEB_ORIGIN` = domaine du site, `prisma migrate deploy` au démarrage. PostgreSQL managé dans l'UE, sauvegardes automatiques, chiffrement au repos.
- **Web** : `pnpm --filter @vice/web build && pnpm --filter @vice/web start`. API et site sous le même domaine racine (`app.` / `api.`) pour le cookie `SameSite=Strict`.
- **Mobile** : EAS Build (`eas build -p ios|android`) puis EAS Submit.

### Fichier .ipa à sideloader (sans Mac)

1. Pousser le dépôt sur GitHub.
2. Onglet **Actions** → **iOS unsigned IPA** → **Run workflow**, avec `api_url` = l'adresse de l'API **joignable depuis l'iPhone** (déployée en https ; `allow_http` seulement pour un test sur le Wi-Fi local, par ex. `http://192.168.1.10:4000`).
3. Télécharger l'artefact `VICE-SCHOOL-unsigned-ipa` à la fin du job.
4. Installer avec **Sideloadly** ou **AltStore** et un identifiant Apple : l'outil signe l'app à l'installation. Avec un compte Apple gratuit, la signature expire au bout de 7 jours (il faut réinstaller).
5. Sur l'iPhone : *Réglages → Général → VPN et gestion de l'appareil* → faire confiance au profil, puis activer *Réglages → Confidentialité et sécurité → Mode développeur* (iOS 16+).

L'URL de l'API est intégrée au moment du build : pour la changer, relancer le workflow.

---

## Feuille de route

**Phase 1 (ce dépôt)** — architecture, identité visuelle, authentification et sessions, dashboard personnalisable (déplacer / masquer / ajouter / retirer / dispositions nommées), notes et graphique d'évolution, emploi du temps jour/semaine/mois (cours perso, import ICS, export PDF par impression), devoirs avec checklist et priorités, absences, centre de notifications, recherche globale (⌘K), personnalisation (thème, couleurs, taille du texte, cartes, animations, barre latérale, Ne pas déranger), administration (stats, utilisateurs et rôles, établissements, diffusion, journal), RGPD, application mobile native (accueil, notes, cours, devoirs, profil, comptes, notifications).

**Phase 2** — messagerie interne, emails (SMTP/IMAP), documents (stockage S3 chiffré), calendrier général et événements perso, outils (calculatrice, minuteur, flashcards, convertisseur — `convertGrade` existe déjà dans `shared`), notifications push (Expo Push), temps réel (SSE/WebSocket), réinitialisation du mot de passe par email, connecteurs Pronote / ÉcoleDirecte selon les voies d'intégration autorisées.
