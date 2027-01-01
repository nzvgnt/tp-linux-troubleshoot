---
id: "ISSUE-003"
title: "Ligne de commande avancee, Pipes, Variables Ligne de commande avancee, Pipes, Variables Titre court et precis Nested Commands de l'incident ou du sous-probleme Nested Commands"
module: "M02-pipes-vars"
type: "automation"
severity: "high"
status: "open"
assignee: "Enzo VIGNATELLI (@nzvgnt)"
---

# ISSUE-003 — Ligne de commande avancee, Pipes, Variables Titre court et precis Nested Commands

## 1. Problemes constates & Symptomes (Observation / Instrumentation)

> Regle d'or : ne jamais deviner, toujours mesurer. Collez les messages d'erreur exacts et les sorties brutes des premieres commandes de diagnostic (`systemctl status`, `journalctl`, `ps`, `ls -la`, `ss`, etc.).

- **Contexte** : Analyse du fichier raw_events.log dans le répertoire /opt/tp-linux/da0200/m02 afin de produire un classement des erreurs et un fichier de synthèse
- **Symptome observe** : Le journal contient 32 événements de différentes catégories, nous devons donc les filtrer pour pouvoir isoler les erreurs. 

```bash
ls -la /opt/tp-linux/da0200/m02/
head -n 20 /opt/tp-linux/da0200/m02/raw_events.log
wc -l /opt/tp-linux/da0200/m02/raw_events.log
```

## 2. Hypotheses & Journal d'investigation (Impasses incluses !)

> Listez chronologiquement chaque hypothese testee (`H1`, `H2`, ...), y compris les commandes qui ont echoue ou mene a une fausse piste. Expliquez pourquoi chaque piste a ete ecartee ou retenue.

### H1 — Présence de plusieurs niveaux de gravité

- **Commande(s) testee(s)** : awk, sort et uniq -c

```bash
awk '{print $2}'raw_events.log | sort | uniq -c

14 LEVEL=ERROR
12 LEVEL=INFO
6 LEVEL=WARN
```

- **Resultat & Conclusion** : L'hypothèse est confirmée car le journal contient 14 erreurs, 12 informations et 6 avertissements.

### H2 — Nécessité de filtrer les événements avant le classement des serveurs

- **Commande(s) testee(s)** : grep, awk, cut, sort, uniq -c et sort -nr

```bash
awk '{print $3}' raw_events.log | sort | uniq -c

19 HOST=srv-alpha-da
10 HOST=srv-beta-02
3 HOST=srv-gamma-00

grep 'LEVEL=ERROR' raw_events.log | awk '{print $3}' | cut -d= -f2 | sort | uniq -c | sort -nr

7 srv-alpha-da
4 srv-beta-02
3 srv-gamma-00
```

- **Resultat & Conclusion** : L'hypothèse est confirmée. Le premier comptage incluait tous les événements, tandis que le filtrage permet d'obtenir uniquement les 14 erreurs réparties sur les trois serveurs.

## 3. Cause racine identifiee (Root Cause Analysis)

> Expliquez techniquement et precisement pourquoi la panne se produisait (ou les contraintes architecturales pour un module de construction).

- Le fichier raw_events.log contient 32 événements répartis entre trois niveaux de gravité (ERROR, INFO et WARN).
- Le comptage initial des événements par serveur inclut également les informations et les avertissements, ce qui fausse le classement des erreurs.
- Un filtrage sur LEVEL=ERROR est donc nécessaire avant l'extraction des noms des serveurs, le comptage et le classement par ordre décroissant.
- Les résultats doivent ensuite être générés automatiquement dans top_errors.txt et summary.env.

## 4. Solution appliquee & Justification

> Indiquez les commandes exactes, extraits de configuration ou diffs appliques, et justifiez la proprete et la perennite du choix (respect des bonnes pratiques Linux, pas de `chmod 777`).

```bash
cd /opt/tp-linux/da0200/m02/
bash

grep 'LEVEL=ERROR' raw_events.log | awk '{print $3}' | cut -d= -f2 | sort | uniq -c | sort -nr | awk '{print $1, $2}' | sudo tee top_errors.txt

TOTAL_ERRORS=$(grep -c 'LEVEL=ERROR' raw_events.log)

TOP_HOST=$(head -n 1 top_errors.txt | awk '{print $2}')

TEAM_TAG=$(head -n 1 raw_events.log | awk '{print $5}' | cut -d= -f2)

printf 'TOTAL_ERRORS=%s\nTOP_HOST=%s\nTEAM_TAG=%s\n' "$TOTAL_ERRORS" "$TOP_HOST" "$TEAM_TAG" | sudo tee summary.env
```

- **Justification technique** : 
- grep permet de conserver uniquement les événements de niveau ERROR.
- awk et cut permettent d'extraire les noms des serveurs.
- sort et uniq -c permettent de regrouper et compter les occurrences.
- sort -nr permet de classer les serveurs par nombre d'erreurs décroissant.
- Les substitutions de commandes $(...) permettent de récupérer automatiquement les valeurs des variables.
- printf et sudo tee permettent de générer les fichiers sans éditeur interactif, conformément aux consignes du TP.

## 5. Verification & Tests de non-recurrence

> Prouvez par des commandes concretes que le probleme est resolu et survit a un rechargement ou redemarrage.

```bash
cat top_errors.txt

7 srv-alpha-da
4 srv-beta-02
3 srv-gamma-00

echo "$TOTAL_ERRORS"
echo "$TOP_HOST"
echo "$TEAM_TAG"

14
srv-alpha-da
da0200

cat summary.env

TOTAL_ERRORS=14
TOP_HOST=srv-alpha-da
TEAM_TAG=da0200

cd ~/tp-linux-troubleshoot
export QEMU_LD_PREFIX=/usr/x86_64-linux-gnu
./tp-cli check M02

[PASS] M02 (3.0 pts)
Score technique indicatif : 3.0 / 3.0 pts (1/1 modules validés)

awk '{somme += $1} END {print somme}' /opt/tp-linux/da0200/m02/top_errors.txt
14
```

## 6. Divulgation IA & References (Pandoc)

### Usage de l'IA sur ce ticket

> Indiquez soit `Aucun LLM utilise sur ce ticket`, soit le modele utilise, le blocage exact soumis, les pistes proposees (meme erronees) et comment vous les avez validees sur votre VM.

- **Modele utilise** : ChatGPT - OpenAI
- **Blocage soumis** : 
- La construction des pipelines Linux.
- Le filtrage des événements ERROR.
- L'extraction et le classement des noms de serveurs.
- L'utilisation des variables et des substitutions de commandes Bash.
- **Pistes proposees & validation sur VM** : ChatGPT m'a fourni les commandes utilisant grep, awk, cut, sort, uniq et tee, ainsi qu'une assistance pour générer les deux fichiers et structurer ton ticket.
J'ai personnellement exécuté les commandes sur la VM et j'ai vérifié les résultats avec cat et ./tp-cli check M02, ce qui m'a donné 3/3 points.

### References bibliographiques (`references.bib`)

> Citez toute documentation utilisee avec la syntaxe Pandoc `[@cle_citation]` et declarez chaque cle dans `references.bib` a la racine du depot.

- Filtrage des événements avec grep [@man_grep].
- Extraction des colonnes avec awk [@man_awk].
- Découpage des chaînes de caractères avec cut [@man_cut].
- Tri des résultats avec sort [@man_sort].
- Comptage des occurrences avec uniq [@man_uniq].
- Variables et substitutions de commandes Bash [@man_bash].
- Écriture dans les fichiers avec tee [@man_tee].
