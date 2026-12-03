# ASTRA ⭐

**ASTRA** est une intelligence artificielle francophone qui tient dans **un seul fichier** (`index.html`).
Aucune installation, aucun compte, aucun téléchargement : ouvrez le fichier dans un navigateur, c'est tout.

## Fonctionnalités

- **Mémoire infinie** — tout l'historique est conservé localement (IndexedDB) et transmis à l'IA ; compression silencieuse du contexte si la conversation devient immense, sans jamais perdre un message.
- **Plusieurs chats** — illimités, renommables, épinglables, avec recherche globale (titres **et** contenu) et export/import (.json + .txt).
- **Longueur de réponse réglable** — Court · Standard · Long · Très long, par conversation + défaut global, avec bouton **Continuer** et **Stop**.
- **Discussion** — réponses en streaming, rendu Markdown soigné (titres, listes, tableaux, code), régénérer / modifier / copier / supprimer chaque message.
- **Connaissances vraies** — bouton **🌐 Chercher** : ASTRA consulte Wikipédia avant de répondre et cite ses sources.
- **Roleplay** — créateur de personnages complets (vie réelle, fandoms, fiction totale) + 4 personnages d'exemple préinstallés.
- **Toujours en français** — maîtrise aussi l'anglais, le russe, le polonais, l'italien et l'arabe sur demande.
- **Personnalisation** — 5 thèmes par conversation (Sombre spatial, Professionnel, Writing, Minimaliste, Dark Academia) et 3 tons (Professionnel, Chaleureux, Bestie fangirl).
- **Vie privée** — tout reste sur votre appareil ; code PIN optionnel ; bouton « tout effacer ».

## Utilisation

1. Ouvrez `index.html` dans n'importe quel navigateur moderne — ou hébergez-le (GitHub Pages, Netlify…) pour y accéder de partout.
2. Écrivez. C'est tout.

## Moteur & limites

- L'IA tourne via **OVHcloud AI Endpoints** (européen, sans clé, sans inscription, contexte 131 000 tokens : l'historique complet de la conversation est envoyé à chaque message, sans résumé ni troncature) avec `gpt-oss-120b`, rotation automatique vers d'autres modèles en cas de saturation.
- Si OVH est indisponible, **bascule automatique** vers l'API gratuite **Pollinations.ai** (sans clé) avec contexte réduit.
- Limites anonymes : 2 requêtes/minute par modèle chez OVH (rotation de modèles en cas de 429), environ 1 réponse/45 s chez Pollinations. ASTRA réessaie et bascule automatiquement, avec compte à rebours affiché.
- Aucun filtre n'a été ajouté par ASTRA ; seuls les garde-fous internes du modèle s'appliquent.

## Technique

- Fichier unique : HTML + CSS + JavaScript, zéro dépendance, zéro build.
- Données : IndexedDB (`astra-db`) — conversations, personnages, réglages, code PIN (hashé en SHA-256).
- Export de sauvegarde complète possible depuis ⚙️ Paramètres.

## Comptes & synchronisation temps réel (Supabase)

- **Sans compte** : mode local complet (données dans le navigateur).
- **Avec compte** (👤 Compte) : e-mail + mot de passe → vos chats, personnages, personas et réglages sont synchronisés **en temps réel** entre tous vos appareils. Chaque compte ne voit que ses données (sécurité RLS Postgres).
- À la première connexion, ASTRA propose de **migrer vos données locales** vers le compte (fusion intelligente : la version la plus récente gagne, rien n'est perdu).
- Le PIN reste, lui, strictement local à chaque appareil.

### Configuration (une seule fois, ~5 minutes)

1. Créer un compte puis un projet gratuit sur [supabase.com](https://supabase.com) (pas de carte bancaire).
2. Dans le projet : icône **SQL Editor** → **New query** → coller le SQL ci-dessous → **Run** :

   ```sql
   create table if not exists astra_data (
     user_id uuid not null references auth.users on delete cascade,
     path text not null,
     data jsonb not null,
     updated_at timestamptz not null default now(),
     primary key (user_id, path)
   );
   alter table astra_data enable row level security;
   create policy "astra_own_rows" on astra_data
     for all using (auth.uid() = user_id) with check (auth.uid() = user_id);
   alter publication supabase_realtime add table astra_data;
   ```

3. **Authentication → Sign In / Providers → Email** : désactiver **« Confirm email »** (sinon il faut confirmer par e-mail à chaque inscription).
4. **Authentication → URL Configuration → Site URL** : ajouter `https://helena-sokolowska.github.io` (utile pour les liens de réinitialisation de mot de passe).
5. **Settings → API** : copier **Project URL** et **anon public** → coller les 2 valeurs dans `SUPABASE_CONFIG` en haut du `<script>` d'`index.html`.
6. Commit + push → déployé automatiquement par GitHub Pages.

## Roleplay à deux personnages

- **🎭 Personnages** : ceux qu'ASTRA incarne (réel, fandom, fiction totale).
- **🧑 Mes personas** : ceux que VOUS incarnez. Créez plusieurs personnalités pour vous-même, choisissez laquelle vous jouez dans chaque conversation — ASTRA vous adressera la parole en tant que ce personnage, sans jamais parler ni agir à votre place.
