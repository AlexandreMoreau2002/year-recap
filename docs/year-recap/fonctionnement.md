# Comment fonctionne Year Recap

## L'idée

Imagine un ami curieux qui s'assoit avec toi en fin d'année. Il ne te dit pas quoi penser. Il te pose une question, écoute, puis passe à la suivante. À la fin, il te tend une page propre avec tes propres mots.

Sa question préférée : **« Est-ce que tu as pris du plaisir ? »**

## Le bilan

```
 Tes supports (facultatifs)      Toi
 journal, CA, agenda              |
        |                         |
        v                         v
 +-----------------------------------------+
 | 1. Cadrage     année, durée, domaines   |
 | 2. Les faits   mois par mois            |
 | 3. Le plaisir  deux notes, et pourquoi  |  <- le coeur
 | 4. Ins & Outs  garder, arrêter, démarrer|
 |        ... pause possible ...           |
 | 5. La vision   trois vies à 5 ans       |
 | 6. Objectifs   trois au maximum         |
 | 7. Le suivi    résumé et quatre dates   |
 +-----------------------------------------+
        |
        v   enregistré après chaque étape
 Notion, Obsidian, autre app, ou fichier .md
```

Le document porte une ligne d'état, par exemple « étape 3 terminée ». C'est son marque-page : si tu t'arrêtes, le skill la lit et reprend à l'étape suivante.

## Le point trimestriel

```
 bilan enregistré -> 4 questions -> bloc du trimestre rempli
                     objectifs
                     plaisir
                     obstacles
                     décision
```

## Les fichiers

| Fichier | Son rôle |
|---|---|
| `skills/recap/SKILL.md` | Le chef d'orchestre : règles et ordre des étapes |
| `skills/recap/references/questions.md` | Les questions et les relances |
| `skills/recap/references/template.md` | Le modèle du document final |
| `skills/checkin/SKILL.md` | Le point trimestriel |
| `.claude-plugin/plugin.json` | La carte d'identité du plugin |
| `.claude-plugin/marketplace.json` | L'étagère qui permet de l'installer depuis GitHub |

## Ce que le plugin ne fait pas

Il n'a ni serveur, ni script, ni suivi. Il n'invente pas de chiffre, ne lit que ce que tu lui montres et ne remplace pas un professionnel de santé.
