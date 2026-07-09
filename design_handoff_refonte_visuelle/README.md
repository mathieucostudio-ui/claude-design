# Handoff : Refonte design Mathieu&Co Studio

## Aperçu
Refonte complète de la direction visuelle du site vitrine Mathieu&Co Studio (architecture & design d'intérieur, Cotonou). Nouvelle direction "Épure de calque" — mix de deux pistes explorées : le vocabulaire du plan technique (papier, cotes, inversion en bleu de calque pour le mode sombre) et une retenue chromatique de galerie (un seul accent couleur, jamais de blocs teintés).

Ajout majeur : une **section Journal/Blog** (nouvelle, n'existait pas dans le site actuel), demandée explicitement par le client pour publier des notes de méthode/chantier.

## À propos des fichiers de design
**Les fichiers `.dc.html` de ce dossier sont des références de design en HTML — des prototypes qui montrent l'apparence et le comportement visés, pas du code à copier tel quel.** Chaque fichier est une page autonome (template + logique + styles inline) qui tourne dans un runtime propre à l'outil de design utilisé (balises `<x-dc>`, `sc-for`, `sc-if`, attributs `ref=`, `style-hover=`, tags `<script src="./support.js">`). **Rien de tout ça n'est du Next.js/React valide** — ne pas les importer ou les référencer depuis l'app.

**La tâche : recréer ces designs dans le codebase Next.js 15 / App Router / TypeScript / Tailwind / Framer Motion existant (`portfolio-mathieu-co`)**, en réutilisant ses composants, son data model (`data/projets.json`) et son pipeline d'images Google Drive (`lib/drive.ts`, `lib/projets.ts`) — sans les modifier.

## Fidélité
**Haute-fidélité (hifi)** : couleurs, typographie, espacements et interactions sont définitifs. Reproduire pixel-perfect avec Tailwind (classes utilitaires ou `theme.extend` — voir tokens ci-dessous) et Framer Motion pour les animations. Les placeholders visuels ("Photo — Villa F.", rayures diagonales grises) représentent des zones d'image réelles à remplacer par les vraies photos/vidéos issues du pipeline Drive existant — ne pas les recréer en dur.

## Contraintes non négociables (rappel du brief)
- Stack : Next.js 15 (App Router, Server Components par défaut), TypeScript, Tailwind, Framer Motion, déploiement Vercel (ISR `revalidate = 3600`).
- **Ne pas toucher** : `lib/drive.ts`, `lib/projets.ts`, `data/projets.json`, `next.config.ts`, `vercel.json`, variables d'environnement. Uniquement les composants UI, le style, et éventuellement la structure des pages/routes.
- Les 10 projets et leurs métadonnées existants restent inchangés.
- Deux sources d'URL d'image à consommer telles quelles : `selectedImages` (URL directe `https://lh3.googleusercontent.com/d/{imageId}`) et fallback API Google Drive (Service Account). Aucune image ne doit être uploadée en dur dans le repo.

## Système de direction visuelle
- **Palette claire ("papier")** : fond `#F5F1E8`, fond alt `#EDE7DA`, encre `#1E1B17`, accent latérite `#B5502E`.
- **Palette sombre ("bleu de calque")** : fond `#14283A`, fond alt `#0F2030`, encre `#EFEAE2`, accent latérite clair `#C9714E`.
- Le mode sombre n'est pas un simple thème inversé technique : conceptuellement, c'est "le même plan, lu en négatif" — un seul jeu de composants, deux jeux de couleurs sémantiques.
- **Un seul accent couleur** (latérite) dans toute l'UI — jamais de second accent, jamais de blocs de couleur pleins en dehors des CTA au survol.
- Grain papier très subtil sur les fonds : `background-image: radial-gradient(rgba(ink),1px,transparent 1px); background-size:3px 3px`.
- Rayon de bordure : **2px partout** (jamais arrondi) — vocabulaire de dessin technique, pas de logiciel.

## Typographie
Trois familles, trois rôles stricts (Google Fonts) :
- **Newsreader** (italic, 500) — titres de section, noms de projets, citations. Toujours en italique pour les displays.
- **Space Grotesk** (400/500/600/700) — navigation, UI, corps de texte, boutons.
- **JetBrains Mono** (400/500) — cotes, légendes photo, labels, dates, meta-données. Toujours en majuscules avec `letter-spacing: .08em–.14em`.

Voir `Tokens.dc.html` pour les tailles exactes, le tableau typographique complet, et les blocs de code Tailwind/CSS prêts à copier (`tailwind.config.ts` theme.extend + variables CSS sémantiques `:root`/`.dark`).

## Écrans / Pages
### 1. Home (`Home.dc.html`)
- **Navbar** fixe : transparente en haut de page, devient opaque avec `backdrop-filter: blur(8px)` au scroll (seuil ~40px). Liens : Projets, Studio, Journal, Contact ; sélecteur FR/EN (statique pour l'instant) ; bouton mode sombre/clair.
- **Hero plein écran, carrousel latéral** : navigation par flèches, points cliquables, molette horizontale (deltaX), swipe tactile. 5 diapositives : 2 photos, 1 vidéo (icône play), **1 maquette 3D volumétrique** (RDC + N+1 en fil de fer, orbite en CSS 3D pilotée par le scroll vertical de la page), 1 photo. Sur la diapositive maquette, l'arrière-plan de la dernière slide média se floute/assombrit (`filter: blur(22px) brightness(.5)`) pendant que la maquette s'avance au premier plan avec une ombre portée elliptique.
  - Note technique : implémenté en CSS 3D pur (`perspective`, `transform-style: preserve-3d`, `rotateX/rotateY`), pas un vrai viewer IFC/BIM. Pour un vrai import IFC, prévoir `web-ifc` + `three.js` (lourd, WASM) sur une page dédiée — hors scope de cette itération.
  - Séquence d'intro au premier chargement : lignes qui se "dessinent" (`scaleX` keyframe) puis logo qui fade in, ~2s, une seule fois par session.
  - Barre de progression de scroll fine (2px, couleur accent) fixée en haut de la fenêtre.
- **Sommaire** (`#sommaire`) : grille 2 colonnes (`repeat(auto-fit,minmax(460px,1fr))`) des 10 projets. Chaque carte : numéro + type en haut, image 200px avec zoom `scale(1.06)` au survol, titre en Newsreader italique, lieu + palette technique. Bordure supérieure 2px qui devient accent au survol. Cursor-label "Voir le projet →" qui suit la souris en survol de carte.
- **Studio** (`#studio`) : positionnement en 2 colonnes, CTA "Discuter de votre projet" avec effet magnétique (suit le curseur avec un facteur d'amortissement ~0.25-0.3), 3 valeurs numérotées avec reveal au scroll.
- **Derniers articles** : aperçu de 3 articles du Journal, lien "Voir le journal →".
- **Citation de fermeture** : citation du fondateur, fond alt, centrée, reveal au scroll.
- **Footer** : logo, nav secondaire, coordonnées, mentions légales/quartiers.
- Tous les blocs de contenu (cartes projet, valeurs, articles, citation) utilisent un **reveal au scroll** : `opacity 0→1` + `translateY(28px→0)`, 700ms `cubic-bezier(.16,1,.3,1)`, décalage en cascade de 70ms par index. Implémenté par mesure `getBoundingClientRect().top < innerHeight*0.92` sur scroll/resize (IntersectionObserver est l'équivalent React idiomatique à utiliser dans l'implémentation réelle).

### 2. Page Projet (`Projet.dc.html`, route `/projets/[id]`)
- Header plein large (78vh) avec image de fond, numéro + type, titre en très grand Newsreader italique.
- Intro : description 2-3 phrases + tableau meta (Surface, Type, Lieu, Livraison) en deux colonnes.
- **Section "Démarche" (nouvelle, ajoutée à cette refonte)** : 4 étapes en ligne (Croquis → Plan & coupes → Chantier → Livré), chacune avec image, numéro, titre, description courte. Reveal au scroll en cascade. Objectif : raconter le processus, pas seulement montrer le résultat fini (différenciant vs. portfolios qui ne montrent que des rendus).
- Galerie : grille 4 colonnes, spans variables (`grid-column: span 2` sur 1 image sur 5 pour varier le rythme), reveal au scroll.
- **Lightbox plein écran** : fond sombre semi-opaque, navigation flèches + clavier (← → Échap), compteur position, cross-fade 320ms entre images.
- Navigation projet précédent/suivant en bas de page.

### 3. Journal — index (`Journal.dc.html`, nouvelle route `/journal`)
- Header avec badge "Nouveau — Section Journal", titre, intro.
- Filtres par catégorie (Tous / Méthode / Chantier / Regard) — boutons toggle, état actif en accent.
- Grille d'articles (`repeat(auto-fit,minmax(340px,1fr))`) : image, catégorie, titre Newsreader italique, extrait, date + temps de lecture. Zoom image au survol + cursor-label "Lire l'article →".

### 4. Journal — article (`JournalArticle.dc.html`, nouvelle route `/journal/[slug]`)
- Fil d'Ariane retour, catégorie, titre, meta (auteur/date/temps de lecture), image hero, corps de texte en colonnes larges (max-width 720px, line-height 1.85), citation en exergue avec bordure gauche accent, navigation article précédent/suivant.

### 5. Contact (`Contact.dc.html`, nouvelle route ou section `/contact`)
- **Vrai formulaire** (remplace le lien mailto actuel) : Nom, Email, Téléphone, Type de projet (select), Budget indicatif (select), Message (textarea). Champs sans bordure, seulement un hairline en bas (`border-bottom`), focus visuel géré par le navigateur.
- Colonne de gauche : titre, intro, coordonnées (email/téléphone/ville) en liste avec séparateurs hairline.
- Bouton "Envoyer" avec effet magnétique, état de succès après soumission (message de confirmation, pas de redirection).
- **Le formulaire ici est une maquette UI uniquement** — aucun appel réseau. À brancher côté implémentation réelle (route API Next.js + service d'envoi email, ex. Resend/SendGrid, ou proxy vers un webhook).

## Interactions & comportements transverses (toutes les pages)
- **Toggle clair/sombre** : bouton dans la navbar, transition `background-color/color .4s` sur le body. Pas de préférence système auto-détectée dans ce prototype — à décider côté implémentation (respecter `prefers-color-scheme` ou contrôle manuel uniquement).
- **Grain papier** : `radial-gradient` répété 3×3px sur le fond de chaque page.
- **Barre de progression de scroll** : 2px fixe en haut, largeur = `scrollY / (scrollHeight - clientHeight)`.
- **Reveal au scroll** : voir description Home ci-dessus, appliqué à tous les blocs de contenu répétés (cartes, valeurs, étapes, citation).
- Toutes les transitions utilisent `cubic-bezier(.16,1,.3,1)` (ease-out expressif) sauf les fondus simples (couleur/opacité) en `ease` standard.

## Design tokens
Voir **`Tokens.dc.html`** — page interactive avec :
- Toutes les couleurs (clair + sombre) avec valeurs hex/rgba et noms de variables sémantiques.
- Échelle typographique complète avec tailles/poids/line-height exacts par usage.
- Échelle d'espacement (4/8/12/16/24/32/48/64px).
- Spécification du mouvement (durées, easings, propriétés animées).
- **Bloc de code prêt à copier** : `tailwind.config.ts` (`theme.extend.colors/fontFamily/borderRadius`) et `globals.css` (variables `:root` + `.dark`).

## Assets
Aucun asset image fourni — toutes les zones image du prototype sont des placeholders (rayures diagonales + légende texte "Photo — [description]"). Les vraies images proviennent du pipeline Google Drive existant (`driveId`, `heroImageId`, `selectedImages` dans `data/projets.json`) et doivent être branchées telles quelles.

Polices : Newsreader, Space Grotesk, JetBrains Mono — toutes sur Google Fonts, chargées via `<link>` dans le prototype ; passer par `next/font/google` dans l'implémentation réelle pour l'optimisation Next.js.

## Fichiers de ce dossier
- `Home.dc.html` — page d'accueil complète (hero carrousel + maquette 3D, sommaire projets, studio, aperçu journal, citation, footer)
- `Projet.dc.html` — page projet type avec section Démarche, galerie, lightbox
- `Journal.dc.html` — index du nouveau blog avec filtres
- `JournalArticle.dc.html` — gabarit d'article
- `Contact.dc.html` — page contact avec formulaire fonctionnel (UI only)
- `Tokens.dc.html` — design tokens interactifs + snippets Tailwind/CSS à copier
- `Directions_exploration.dc.html` — les 3 directions visuelles explorées en amont + le mix retenu (contexte de décision, pas à implémenter)

Pour consulter un fichier `.dc.html` : ouvrez-le directement dans un navigateur (double-clic ou `open Home.dc.html`). Chaque fichier est autonome (le runtime `support.js` est inclus dans le dossier).
