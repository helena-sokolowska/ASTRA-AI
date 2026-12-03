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

## Comptes & synchronisation temps réel (Userbase, e-mail + mot de passe)

- **Sans compte** : mode local complet (données dans le navigateur).
- **Avec compte** (Compte) : inscription **e-mail + mot de passe directement dans ASTRA** (nom d’utilisateur au choix, e-mail optionnel pour retrouver son mot de passe). Chats, personnages, personas et réglages suivent le compte sur tous les appareils, en **temps réel**, avec fusion intelligente (la version la plus récente gagne, rien n’est perdu).
- **Chiffrement de bout en bout** : les données sont chiffrées dans le navigateur avec une clé dérivée du mot de passe ; personne d’autre ne peut les lire. Les longs contenus sont découpés automatiquement en morceaux (limite de 10 Ko par item chez Userbase).
- Le PIN reste, lui, strictement local à chaque appareil.

### Configuration de l'app (une seule fois, ~2 minutes, par la créatrice)

1. Créer un compte admin sur [app.userbase.com](https://app.userbase.com) (e-mail + mot de passe).
2. Créer une app (bouton « Add app ») et copier son **App ID**.
3. Coller l’App ID dans `USERBASE_APP_ID` en haut du script d’`index.html`, commit + push. C’est la seule valeur nécessaire — pas de SQL, pas de règles.

## Roleplay à deux personnages

- **🎭 Personnages** : ceux qu'ASTRA incarne (réel, fandom, fiction totale).
- **🧑 Mes personas** : ceux que VOUS incarnez. Créez plusieurs personnalités pour vous-même, choisissez laquelle vous jouez dans chaque conversation — ASTRA vous adressera la parole en tant que ce personnage, sans jamais parler ni agir à votre place.
