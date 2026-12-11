# 🎌 Manga-Bridge Universal

> Compare ta collection [MangaCollec](https://www.mangacollec.com) avec les sites de vente en ligne pour éviter d'acheter des mangas que tu possèdes déjà. 100% local, zéro tracking.

![Manga-Bridge](https://img.shields.io/badge/Chrome-Extension-orange)
![Version](https://img.shields.io/badge/Version-1.0.8-green)
![License](https://img.shields.io/badge/License-MIT-blue)
![Privacy](https://img.shields.io/badge/Privacy-100%25%20Local-brightgreen)
![Manifest](https://img.shields.io/badge/Manifest-V3-yellow)

---

## ✨ Fonctionnalités

- **🔄 Synchronisation** de ta collection MangaCollec (mangas, tomes, éditeurs, genres)
- **👁️ Détection en temps réel** des mangas que tu possèdes déjà sur n'importe quel site marchand
- **🎓 Mode apprentissage** : configure l'extension pour de nouveaux sites en quelques clics
- **📚 Base annexes** : ajoute manuellement des titres non présents sur MangaCollec
- **💾 Sauvegarde/Restauration** : exporte et importe tes données en un clic
- **🔒 100% local** : aucune donnée n'est envoyée à un serveur tiers
- **🛡️ Permissions réduites** : aucun accès global à l'installation — seul MangaCollec est autorisé d'office, les autres sites sont demandés un par un
- **🔧 Mode Verbose** : logs détaillés pour le débogage (activable depuis les options)

---

## 📥 Installation

### Via Chrome Web Store (bientôt disponible)

### Installation manuelle

1. **Télécharge** le `.zip` depuis les [Releases](https://github.com/frinox/manga-bridge/releases)
2. **Décompresse** le fichier
3. Ouvre `chrome://extensions/` dans Chrome
4. Active le **Mode développeur** (interrupteur en haut à droite)
5. Clique sur **"Charger l'extension non empaquetée"**
6. Sélectionne le dossier décompressé

---

## 🚀 Utilisation

### 1. Synchroniser ta collection

1. Clique sur l'icône **Manga-Bridge** dans la barre d'outils Chrome
2. Entre ton **pseudo MangaCollec**
3. Clique sur **"🔄 Synchroniser la collection"**
   - Mode discret (par défaut) : synchro via l'API MangaCollec en arrière-plan. Un onglet MangaCollec s'ouvre brièvement (non actif) pour récupérer le jeton de session de la page, puis se ferme tout seul
   - Mode visible : maintiens la souris 5s sur le bouton pour basculer en fenêtres visibles
   - Repli automatique : si le jeton reste introuvable, la synchro bascule d'elle-même en mode visible
4. Attends que la synchro se termine

### 2. Activer sur un site marchand

1. Ouvre un site de vente de mangas
2. Ouvre le popup Manga-Bridge
3. Active le site avec le toggle **"Activer Manga-Bridge ici"**
   - Chrome affiche un **mini-prompt** pour demander l'accès à ce site précis
   - L'extension ne charge son code **que sur les sites activés** (injection dynamique)
   - Le panneau apparaît/disparaît **instantanément** sans recharger la page
4. Clique sur **"🎓 Configurer ce site"** pour apprendre à l'extension à reconnaître les cases manga
   - L'auto-détection analyse la page et propose une configuration automatique
   - Tu peux aussi configurer manuellement le site

### 3. Mode apprentissage

1. Clique sur le bouton **"🎓 +"** dans le panneau de contrôle
2. Clique sur une **case manga** sur la page (titre, image, tome...)
3. Sélectionne le **sélecteur de case** dans la liste (encadrement orange permanent)
4. Sélectionne le **sélecteur de titre** dans la liste des sous-éléments
5. Valide et l'extension se souvient de la configuration

### 4. Mode Verbose (débogage)

1. Ouvre les **Options** de l'extension
2. Onglet **Général** → section **Aide** → active **Mode Verbose**
3. Ouvre la console Chrome (**F12**) et filtre par `[MB]`
4. Tu verras les logs détaillés : matching par carte, durée de synchro, MutationObserver, etc.

---

## 🔒 Confidentialité & Sécurité

Toutes les données sont stockées **localement** sur ton appareil via `chrome.storage.local`. Aucune donnée n'est envoyée à un serveur tiers.

### Permissions de l'extension

Manga-Bridge utilise une architecture **"zéro permission large"** :

- **À l'installation** : l'extension n'a accès qu'à `www.mangacollec.com` et `api.mangacollec.com` (nécessaire à la synchro) — **aucun accès global** aux sites web
- **Site par site** : quand tu actives un site, Chrome affiche un mini-prompt pour demander l'accès à ce domaine précis
- **Révocable** : tu peux retirer l'accès à tout moment depuis le popup ou `chrome://extensions`
- **Stockage** : `chrome.storage.local` pour tes données (isolées, jamais envoyées) et `chrome.storage.session` pour le jeton de session MangaCollec (en mémoire uniquement, vidé à la fermeture du navigateur, jamais écrit sur disque)
- **Validation des messages** : tous les listeners `chrome.runtime.onMessage` vérifient l'identité de l'émetteur (`sender.id`)
- **Protection contre les clics synthétiques** : les boutons de l'UI injectée vérifient `e.isTrusted`

👉 [Politique de confidentialité complète](https://frinox.github.io/manga-bridge/privacy.html)

---

## 🏗️ Architecture

### Injection dynamique

L'extension ne charge son code **que sur les sites explicitement activés** par l'utilisateur. Un script sentinelle minimal tourne sur tous les sites pour répondre aux requêtes du popup, mais le bundle complet n'est injecté que sur demande.

### Synchronisation et jeton de session

MangaCollec protège désormais son API par un challenge anti-bot : le jeton d'accès n'apparaît plus dans le HTML de la page. L'extension ne résout pas ce challenge, elle laisse la page le faire :

1. `mangacollec-inject.js` (main world) lit l'en-tête `Authorization: Bearer …` des requêtes que la page envoie à `api.mangacollec.com` (`fetch` et `XMLHttpRequest`)
2. `mangacollec-bridge.js` relaie le jeton au service worker, qui vérifie l'origine du message et le format du jeton
3. Le jeton est gardé dans `chrome.storage.session` (mémoire de session) et jeté puis recapturé si l'API répond 401/403
4. Sans jeton en cache, un onglet MangaCollec non actif est ouvert le temps de le capturer ; en cas d'échec, la synchro retombe sur le mode visible

### Parcours DOM sécurisé

L'auto-détection utilise **TreeWalker** avec une limite d'éléments (`MB_MAX_DESCENDANTS_PER_CARD = 2000`, `MB_MAX_PAGE_ELEMENTS = 15000`) pour protéger les pages très lourdes (grosses grilles produits, DOM profond) contre les ralentissements.

### Logging conditionnel

Le système `MBLog` est silencieux par défaut et activable via le **Mode Verbose**. Les `console.error` restent toujours actifs pour le suivi des erreurs.

---

## 📁 Structure du projet

```
manga-bridge/
├── manifest.json              # Configuration de l'extension (Manifest V3)
├── background.js              # Service worker (orchestration, sync, permissions)
├── content/                   # Scripts injectés dans les pages
│   ├── site-injector.js       # Orchestrateur : état global, init, observer
│   ├── learn-ui.js            # Positionnement, candidats, auto-détection de base
│   ├── learn-flow.js          # Flux d'apprentissage manuel (étapes, cleanup)
│   ├── auto-detect-flow.js    # Flux d'auto-détection complet
│   ├── card-processing.js     # Extraction, badges, traitement des cartes
│   ├── control-panel.js       # Panneau de contrôle, sync, import
│   ├── correction-menu.js     # Menu de correction (recherche, alias, ignore)
│   ├── matcher.js             # Moteur de matching (wrapper)
│   ├── mangacollec-bridge.js  # Bridge vers MangaCollec (données de synchro, relais du jeton)
│   ├── mangacollec-inject.js  # Interception fetch/XHR et capture du jeton (main world)
│   ├── mangacollec-series-genre-capture.js  # Capture des genres
│   └── site-injector.css      # Styles injectés
├── popup/                     # Popup de l'extension
│   ├── popup.html
│   ├── popup.css
│   └── popup.js
├── options/                   # Page de configuration
│   ├── options.html
│   ├── options.css
│   └── options.js
├── shared/                    # Utilitaires partagés
│   ├── logger.js              # Système de logging conditionnel (MBLog)
│   ├── matching-utils.js      # Matching + TreeWalker limité (MBUtils)
│   ├── storage.js             # Couche de stockage
│   ├── mascot.js              # Mascotte SVG (construction DOM native)
│   └── ui-utils.js            # Utilitaires UI partagés (dédoublonnés)
└── icons/                     # Icônes de l'extension
    ├── icon16.png
    ├── icon48.png
    └── icon128.png
```

---

## 🛠️ Technologies

- **Manifest V3** — Dernière version du manifest Chrome
- **JavaScript vanilla** — Pas de dépendances externes
- **chrome.storage.local** — Stockage local isolé
- **MutationObserver** — Détection des changements DOM en temps réel
- **TreeWalker** — Parcours DOM limité et performant (remplace `querySelectorAll('*')`)
- **Levenshtein** — Algorithme de similarité de texte pour le matching
- **chrome.scripting.registerContentScripts** — Injection dynamique sur les sites activés uniquement
- **chrome.permissions.request()** — Permissions dynamiques site par site (`optional_host_permissions`)
- **host_permissions** — Limitées à `www.mangacollec.com` et `api.mangacollec.com`
- **chrome.storage.session** — Jeton de session MangaCollec, en mémoire uniquement
- **activeTab** — Injection temporaire pour la configuration sans permission persistante
- **createElementNS** — Construction DOM native pour le SVG (pas de `innerHTML`)

---

## 📋 Changelog

### v1.0.8 (2026-12-11)

**Synchronisation :**
- Synchro de nouveau fonctionnelle après l'arrivée du challenge anti-bot de MangaCollec : le jeton n'étant plus dans le HTML, il est capturé dans l'en-tête `Authorization` des requêtes de la page (`fetch` et `XMLHttpRequest`)
- Jeton conservé en mémoire de session uniquement (`chrome.storage.session`) et recapturé automatiquement s'il expire (401/403)
- Ajout de `host_permissions` pour `www.mangacollec.com` et `api.mangacollec.com` : les requêtes du service worker vers ces domaines en dépendent
- Repli automatique sur la synchro par onglets visibles si le jeton est introuvable
- Interception de la collection plus robuste : version d'API tolérée (`/v2/`, `/v3/`…), prise en charge de `XMLHttpRequest`, erreurs HTTP signalées, plus limitée au premier appel intercepté

**Débogage :**
- Bannière d'erreur de synchro plus précise (appel jamais vu, erreur HTTP, format de réponse inattendu)
- URLs d'API vues par la page et forme de la réponse mémorisées (`mbDebugApiUrls`, `mbDebugCollection`) pour diagnostiquer un futur changement côté MangaCollec

### v1.0.7 (2026-08-15)

**Sécurité & robustesse :**
- Validation de l'émetteur sur tous les listeners `chrome.runtime.onMessage` (`sender.id`)
- Protection contre les clics synthétiques (`e.isTrusted`) dans le panneau de contrôle
- `clearTimeout` des timeouts de synchro pour éviter les verrous fantômes
- Symétrie des erreurs réseau pour publishers/kinds dans `mangacollec-inject.js`

**Performance :**
- Remplacement de `querySelectorAll('*')` par **TreeWalker limité** (2000/card, 15000/page)
- Protection contre les ralentissements sur les pages très lourdes

**Débogage :**
- Nouveau système de **logging conditionnel** (`MBLog`)
- **Mode Verbose** activable depuis les options (Général → Aide)
- Logs de durée pour chaque étape de synchro

**Qualité du code :**
- Construction DOM native pour le SVG de la mascotte (pas de `innerHTML`)
- Dédoublonnage des fonctions UI dans `shared/ui-utils.js`
- Activation/désactivation immédiate du site via message direct (pas de rechargement)

---

## 📝 License

Ce projet est sous licence [MIT](LICENSE) — tu es libre de l'utiliser, le modifier et le redistribuer.

---

## 🐛 Signaler un bug

Si tu rencontres un problème, ouvre une [Issue](https://github.com/frinox/manga-bridge/issues) sur GitHub avec :
- Le site concerné
- Une description du problème
- Des captures d'écran si possible
- Activer le **Mode Verbose** et inclure les logs `[MB]` de la console F12

---

## 💡 Contribuer

Les contributions sont les bienvenues ! N'hésite pas à :
- Proposer des améliorations
- Signaler des bugs
- Ajouter des fonctionnalités

---

> Fait avec ❤️ pour les collectionneurs de mangas
