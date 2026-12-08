# charte-graphique

Un skill pour Claude et Claude Code qui t'aide à constituer une charte graphique, puis à t'en servir comme référence dans n'importe quel projet, quand tu le demandes.

Couleurs, typographies, formes, composants, logo, ton éditorial : tout tient dans un fichier Markdown lisible, qui fait foi. Quand tu démarres un site, une appli, une présentation ou une image, tu dis « utilise ma charte » et Claude l'applique.

## Ce qu'il fait

1. **Créer une charte.** À partir de zéro (quelques questions, puis 2 ou 3 pistes) ou à partir de l'existant : un site, du CSS, une maquette, une capture, un logo. Il propose des rôles (fond, surface, primaire…) et vérifie les contrastes.
2. **La faire évoluer.** Il montre l'avant / après, liste les projets touchés, versionne et date chaque changement.
3. **L'appliquer à un projet.** Variables CSS, thème Tailwind, tokens JSON, consignes de mise en page pour un document, un bloc à coller dans le `CLAUDE.md` du projet, ou un fichier condensé pour un projet claude.ai.
4. **Vérifier la conformité.** Il compare un code, un document ou une capture à la charte et rend un tableau des écarts, avec les corrections proposées.
5. **Exporter.** `tokens.json`, `tokens.css` ou une planche `apercu.html` pour présenter la charte.
6. **Lister tes chartes**, avec leur version et les projets qui les utilisent.

## Les chartes

```
chartes/
├── <nom>.md        # La charte : source de vérité
└── <nom>/          # Facultatif : tokens.json, tokens.css, apercu.html, assets/
```

## Où sont les chartes ?

Le skill les cherche, dans l'ordre :
1. dans le dossier `chartes/` de ton catalogue, si tu utilises le skill [catalogue-de-projets](https://github.com/Jab-pnj/catalogue-de-projets) ;
2. dans la variable d'environnement `CHARTES_GRAPHIQUES`, ou une ligne `Chartes graphiques : <chemin>` de ton `~/.claude/CLAUDE.md` ;
3. sinon il te demande où les ranger. Il ne crée rien sans ton accord.

## Avec catalogue-de-projets

Les deux skills marchent seuls, et se complètent : le catalogue sait quels projets existent et ce qu'ils réutilisent, ce skill sait à quoi ressemble ton identité visuelle et comment l'appliquer. Le lien est noté des deux côtés (`utilisee_par` dans la charte, `utilise:` dans la fiche projet).

## Installation

**Comme plugin**, avec Claude Code en terminal :

```
/plugin marketplace add Jab-pnj/charte-graphique
/plugin install charte-graphique@charte-graphique
```

**Comme skill personnel**, sans plugin : copie le dossier `skills/charte-graphique` dans `~/.claude/skills/` (sous Windows : `%USERPROFILE%\.claude\skills\`), puis ouvre une nouvelle session.

## Tes données restent chez toi

Le skill ne contient que des instructions en texte (`SKILL.md`). Pas de hook, pas de serveur, pas de programme, aucun envoi de données. Tes chartes vivent uniquement dans ton dossier, jamais dans le skill, qui reste donc partageable tel quel.

## Licence

MIT
