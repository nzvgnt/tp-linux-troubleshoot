---
id: "ISSUE-002"
title: "Gestion des Processus (fuites, CPU, zombies)"
module: "M03-processes"
type: "performance"
severity: "high"
status: "open"
assignee: "Enzo VIGNATELLI (@nzvgnt)"
---

# ISSUE-002 — Gestion des Processus (fuites, CPU, zombies)

## 1. Problemes constates & Symptomes (Observation / Instrumentation)

> Regle d'or : ne jamais deviner, toujours mesurer. Collez les messages d'erreur exacts et les sorties brutes des premieres commandes de diagnostic (`systemctl status`, `journalctl`, `ps`, `ls -la`, `ss`, etc.).

- **Contexte** : Administration d'une VM elementaryOS 8.1 sous UTM
Déploiement du module M03
Identification et arrêt d'un processus anormal en préservant un processus légitime
- **Symptome observe** : Présence de deux processus différents
Ecriture répétitive dans la log runaway.log toutes les deux secondes
Aucun consommation excessive du CPU constatée lors de la mesure

```bash
ps aux --sort=-%cpu | head -n 15

pgrep -af 'runaway_da0200|worker_keep_da0200'

3332 bash /opt/tp-linux/da0200/m03/runaway/_da0200.sh /opt/tp-linux/da0200/m03/runaway.log
3340 bash /opt/tp-linux/da0200/m03/worker_keep_da0200.sh
```

## 2. Hypotheses & Journal d'investigation (Impasses incluses !)

> Listez chronologiquement chaque hypothese testee (`H1`, `H2`, ...), y compris les commandes qui ont echoue ou mene a une fausse piste. Expliquez pourquoi chaque piste a ete ecartee ou retenue.

### H1 — Consommation excessive du processeur par le processus runaway

- **Commande(s) testee(s)** : ps aux et ps -ww

```bash
ps -ww -p 3332,3340 -o user,pid,ppid,%cpu,%mem,stat,ni,etime,args

USER PID  PPID %CPU %MEM STAT NI ELAPSED COMMAND
enzo 3332 1268 0.0 0.0   S    0  01:51 bash /opt/tp-linux/da0200/m03/runaway_da0200.sh /opt/tp-linux/da0200/m03/runaway/log
enzo 3340 1268 0.0 0.0   S    0  01:51 bash /opt/tp-linux/da0200/m03/worker_keep_da0200.sh
```

- **Resultat & Conclusion** : Ecartee. L'hypothèse n'est pas confirmée par la mesure car les deux processus affichent 0,0% de CPU et sont en état d'attente.

### H2 — Activité répétitive du processus runaway dans le fichier de journalisation

- **Commande(s) testee(s)** : tail -n 10 /opt/tp-linux/da0200/m03/runaway.log

```bash
tail -n 10 /opt/tp-linux/da0200/m03/runaway.log

13:26:31 [RUNAWAY] busy tick
13:26:33 [RUNAWAY] busy tick
13:26:35 [RUNAWAY] busy tick
13:26:37 [RUNAWAY] busy tick
13:26:39 [RUNAWAY] busy tick
13:26:41 [RUNAWAY] busy tick
13:26:43 [RUNAWAY] busy tick
```

- **Resultat & Conclusion** : Confirmee. Messages identiques enregistrés toutes les 2 secondes dans le journal.

## 3. Cause racine identifiee (Root Cause Analysis)

> Expliquez techniquement et precisement pourquoi la panne se produisait (ou les contraintes architecturales pour un module de construction).

Le processus runaway_da0200.sh fonctionnait de manière répétitive
Son PID etéiat 3332
Il alimentait continuellement le fichier runaway.log
Le processus worker_keep_da0200.sh, PID 3340, était légitime et devait être conservé

## 4. Solution appliquee & Justification

> Indiquez les commandes exactes, extraits de configuration ou diffs appliques, et justifiez la proprete et la perennite du choix (respect des bonnes pratiques Linux, pas de `chmod 777`).

```bash
kill -TERM 3332

printf 'PID=3332\nSIGNAL=SIGTERM\n' | sudo tee /opt/tp-linux/da0200/m03/postmortem.txt
```

- **Justification technique** : Utilisation de SIGTERM pour permettre un arrêt propre
Ciblage du PID 3332 pour préserver le processus légitime PID 3340
Création du fichier postmortem.txt pour assurer la traçabilité de l'intervention

## 5. Verification & Tests de non-recurrence

> Prouvez par des commandes concretes que le probleme est resolu et survit a un rechargement ou redemarrage.

```bash
pgrep -af 'runaway_da0200|worker_keep_da0200'

3340 bash /opt/tp-linux/da0200/m03/worker_keep_da0200.sh

ps -p 3332,3340 -o pid,user,stat,ni,args

PID  USER STAT NI COMMAND
3340 enzo S    0  bash /opt/tp-linux/da0200/m03/worker_keep_da0200.sh

cat /opt/tp-linux/da0200/m03/postmortem.txt

PID=3332
SIGNAL=SIGTERM

./tp-cli check M03

[PASS] M03 (3.0pts)
Score technique indicatif : 3.0 / 3.0 pts (1/1 modules valides)
```

## 6. Divulgation IA & References (Pandoc)

### Usage de l'IA sur ce ticket

> Indiquez soit `Aucun LLM utilise sur ce ticket`, soit le modele utilise, le blocage exact soumis, les pistes proposees (meme erronees) et comment vous les avez validees sur votre VM.

- **Modele utilise** : ChatGPT - OpenAI 
- **Blocage soumis** : Interprétation des processus, utilisation des signaux Linux
- **Pistes proposees & validation sur VM** : Commandes de diagnostic, arrêt par SIGTERM, création du postmortem.
Vérification avec pgrep, ps, cat et le correcteur officiel.

### References bibliographiques (`references.bib`)

> Citez toute documentation utilisee avec la syntaxe Pandoc `[@cle_citation]` et declarez chaque cle dans `references.bib` a la racine du depot.

- Manuel d'affichage des processus [@man_ps]
- Manuel de recherche des processus [@man_pgrep]
- Manuel de gestion des signaux [@man_kill]
- Manuel de redirection et d'écriture dans un fichier [@man_tee]
