---
name: charte-graphique
description: Constitue une charte graphique (couleurs, typos, composants, ton) et l'applique à la demande comme référence dans n'importe quel projet : tokens CSS/JSON, consignes CLAUDE.md, contrôle de conformité.
---

# Charte graphique

Ce skill aide à **constituer** une charte graphique et éditoriale, puis à **l'appliquer** comme référence dans n'importe quel projet (site, application, document, présentation, image, plugin), quand l'utilisateur le demande.

Répondre dans la langue de l'utilisateur.

## Séparation skill / données

Ce skill est **générique et partageable** : aucune donnée personnelle, aucune charte réelle. Les chartes de l'utilisateur vivent **uniquement dans son dossier de chartes**, jamais dans les fichiers du skill. Ne jamais modifier ce SKILL.md pour y ajouter une charte ou un chemin propre à un utilisateur.

## Trouver le dossier des chartes

Dans l'ordre :
1. Si l'utilisateur a un catalogue de projets (skill `catalogue-de-projets` : variable `CATALOGUE_PROJETS` ou ligne `Catalogue de projets : <chemin>` dans `~/.claude/CLAUDE.md`), utiliser `<catalogue>/chartes/`.
2. Variable d'environnement `CHARTES_GRAPHIQUES`, ou ligne `Chartes graphiques : <chemin>` dans le CLAUDE.md global.
3. Sinon proposer un dossier synchronisé (OneDrive, Dropbox, iCloud, Google Drive) ou un dépôt Git privé, et demander.

**Ne jamais créer de dossier ni de fichier sans accord explicite.** Sans accès aux fichiers (chat sans dossier connecté) : produire les fichiers en blocs prêts à copier, avec le chemin de chacun.

## Structure d'une charte

```
chartes/
├── <slug>.md              # La charte : source de vérité, lisible par un humain
└── <slug>/                # Facultatif
    ├── tokens.json        # Valeurs exportées (générées depuis <slug>.md)
    ├── tokens.css         # Variables CSS (générées)
    ├── apercu.html        # Planche de présentation (générée)
    └── assets/            # Logos, polices sous licence libre, exemples
```

Règles :
- Le fichier `<slug>.md` fait foi. Les exports se régénèrent à partir de lui, jamais l'inverse.
- Noms de fichiers en minuscules, tirets, sans accents.
- Ne copier que des polices et logos dont la licence le permet ; sinon pointer vers la source.

## Modèle de charte (`chartes/<slug>.md`)

```markdown
---
nom: Nom de la charte
slug: nom-de-la-charte
version: 1.0
statut: brouillon            # brouillon | validée | archivée
modes: [sombre]              # clair | sombre | les deux
utilisee_par: []             # slugs des projets (lien avec le catalogue)
mis_a_jour: AAAA-MM-JJ
---

# Nom de la charte

## Intention
3 à 5 mots-clés d'ambiance, public visé, ce que la charte doit évoquer et éviter.

## Couleurs
| Rôle | Nom | Hex | Usage |
|---|---|---|---|
| fond | | #...... | Fond principal |
| surface | | | Panneaux, cartes |
| texte | | | Texte courant |
| texte-secondaire | | | Légendes |
| primaire | | | Actions, liens, accents |
| secondaire | | | Accent complémentaire |
| succes / alerte / erreur | | | États |
Contrastes vérifiés (WCAG) : texte/fond ≥ 4.5:1, grands textes et icônes ≥ 3:1.

## Typographies
| Rôle | Famille | Graisses | Repli | Source / licence |
|---|---|---|---|---|
| titres | | | | |
| texte | | | | |
| code / données | | | | |
Échelle : tailles (ex. 12 / 14 / 16 / 20 / 24 / 32), interlignage, casse, espacement des lettres.

## Formes et espacements
Unité de base (ex. 4 ou 8 px), rayons ou biseaux, épaisseur des traits, ombres ou lueurs, grille.

## Composants
Pour chaque composant (bouton, champ, carte/panneau, badge, tableau, navigation) : apparence, états (survol, actif, désactivé, focus), à faire / à éviter.

## Iconographie et images
Style d'icônes, traitement des photos et illustrations, motifs, animations.

## Logo
Versions, zone de protection, taille minimale, fonds autorisés.

## Ton éditorial
Tutoiement ou vouvoiement, registre, longueur des phrases, vocabulaire préféré ou banni, exemples de formulations.

## À faire / à éviter
Liste courte et concrète.

## Historique
- AAAA-MM-JJ — Ce qui a changé.
```

Marquer « (à confirmer) » tout ce qui est supposé. Une section vide reste présente avec « À définir ».

## Actions

Déterminer l'action demandée, puis suivre la procédure.

### 1. Créer une charte
« crée une charte », « définis l'identité visuelle de… »
1. Choisir le point de départ :
   - **À partir de l'existant** : un site, du CSS, une maquette, une capture, un logo, un document. Extraire couleurs, polices, rayons, espacements, ton ; regrouper les valeurs proches ; proposer des rôles.
   - **À partir de zéro** : poser 3 à 5 questions maximum (ambiance, public, couleur imposée ou interdite, mode clair/sombre, usages principaux), puis proposer 2 ou 3 pistes courtes avant d'en détailler une.
2. Vérifier les contrastes des paires texte/fond et proposer des corrections si besoin.
3. Montrer la charte (et, si utile, une planche `apercu.html`) avant d'écrire. Écrire après accord.
4. Si un catalogue de projets existe : renseigner `utilisee_par`, ajouter `chartes/<slug>` dans `utilise:` des fiches concernées, une ligne dans LIENS.md et dans JOURNAL.md.

### 2. Compléter ou faire évoluer une charte
1. Lire la charte, fusionner, ne jamais écraser à l'aveugle.
2. Changement de valeur existante : montrer avant / après et lister les projets touchés (`utilisee_par`).
3. Incrémenter `version`, dater l'historique, régénérer les exports existants.

### 3. Appliquer une charte à un projet
« utilise ma charte X », « applique la charte à ce projet »
1. Lire `chartes/<slug>.md`. S'il y a plusieurs chartes et aucune n'est nommée, les lister et demander.
2. Produire ce qui convient à la technologie du projet, sans rien écrire sans accord :
   - Web : variables CSS (`--couleur-primaire`…), thème Tailwind, ou tokens JSON (format proche de Design Tokens / W3C).
   - Documents, présentations, images : palette et polices à réutiliser, consignes de mise en page.
   - Tout projet : bloc de référence pour son `CLAUDE.md` :
     ```markdown
     ## Charte graphique
     Référence : <dossier des chartes>/<slug>.md (version X)
     Respecter couleurs, typos, composants et ton de cette charte.
     Ne pas inventer de valeur hors charte : proposer un ajout à la charte.
     ```
   - Projet claude.ai (qui ne lit pas le disque) : un `charte-<slug>.md` condensé à déposer dans ses connaissances.
3. Utiliser les **noms de rôle** (primaire, surface…) dans le code plutôt que des valeurs en dur, pour que la charte reste modifiable.
4. Inscrire le lien dans la charte (`utilisee_par`) et, si un catalogue existe, dans la fiche du projet.

### 4. Vérifier la conformité
« est-ce que ça respecte la charte ? »
1. Relever dans le code, le document ou la capture les couleurs, polices, rayons et formulations utilisés.
2. Rendre un tableau : conforme / écart / valeur hors charte, avec la correction proposée et l'emplacement.
3. Signaler les contrastes insuffisants. Corriger seulement après accord.

### 5. Exporter ou présenter
Générer à la demande `tokens.json`, `tokens.css`, un thème Tailwind ou une planche `apercu.html` autonome (pastilles de couleurs avec hex et contraste, spécimens de typos, composants types, exemples de ton).

### 6. Lister les chartes
Lire le dossier et rendre un tableau : nom, version, statut, modes, projets qui l'utilisent, date.

## Articulation avec `catalogue-de-projets`

- Les deux skills fonctionnent seuls. Quand le catalogue existe, ses chartes sont dans `<catalogue>/chartes/` et ce skill en est le spécialiste.
- Le catalogue répond à « quels projets, quelles réutilisations » ; ce skill répond à « quelle identité visuelle et comment l'appliquer ».
- Le lien charte ↔ projet est noté des deux côtés : `utilisee_par` dans la charte, `utilise: [chartes/<slug>]` dans la fiche projet.

## Principes
- Une charte se lit en deux minutes : tableaux et règles courtes plutôt que prose.
- Des rôles plutôt que des couleurs : chaque valeur a une fonction.
- Accessibilité d'abord : contrastes vérifiés, jamais d'information portée par la couleur seule.
- Dater et versionner chaque changement.
- Distinguer le confirmé du supposé (« (à confirmer) »).
- Avant de partager une charte, retirer chemins personnels et données privées.
