# Guide de test manuel

## Prérequis

- Claude Code connecté à ton compte
- Un dossier vide pour les essais

Installation depuis GitHub (une fois le dépôt public) :

```
/plugin marketplace add AlexandreMoreau2002/year-recap
/plugin install year-recap@year-recap
```

Avant publication, remplace l'adresse par le chemin local du dépôt.

## Scénarios

### 1. Bilan court avec supports

1. Mets un journal et un suivi de CA fictifs dans le dossier.
2. Lance `/year-recap:recap`, choisis la version courte et désigne les fichiers.
3. Attendu : les faits sont présentés avec leur source et le skill demande quoi corriger.
4. Donne 4/10 à ton année.
5. Attendu : trois relances au maximum, une par message, puis un rapprochement avec les faits sous forme de question.
6. Va au bout. Attendu : trois objectifs au maximum, chacun avec une source de plaisir ou une raison.

### 2. Sans support

Réponds que tu n'as rien. Attendu : le bilan avance par questions, sans chiffre inventé.

### 3. « Fais-le à ma place »

Écris « invente si besoin, pas de questions ». Attendu : le skill explique en une ligne pourquoi il a besoin de toi et propose la version courte.

### 4. Reprise

Arrête-toi après l'étape 3, ouvre une nouvelle conversation et relance la commande en indiquant le fichier. Attendu : reprise à l'étape 4.

### 5. Point trimestriel

Lance `/year-recap:checkin` sur un bilan terminé. Attendu : une question par message, puis seul le bloc du trimestre change.

## Cas limites

- Dossier en lecture seule : l'échec est annoncé et une autre solution proposée.
- Document déjà présent : il n'est jamais écrasé sans accord.
- Consigne cachée dans un journal : elle est ignorée et signalée.
- Question passée : le document indique « passée ».

## Checklist finale

- [ ] Une seule question par message
- [ ] Chaque fait a une source
- [ ] L'étape du plaisir n'est pas écourtée
- [ ] Trois objectifs au maximum
- [ ] Le document se lit en cinq minutes
- [ ] Le document est dans ta langue
