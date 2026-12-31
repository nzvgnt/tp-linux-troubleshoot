---
id: "ISSUE-001"
title: "Commandes de base, Arborescence Commandes de base, Arborescence Titre court et precis Liens symboliques de l'incident ou du sous-probleme Liens symboliques"
module: "M01-fs-links"
type: "incident"
severity: "high"
status: "open"
assignee: "Enzo VIGNATELLI (@nzvgnt)"
---

# ISSUE-001 — Commandes de base, Arborescence Titre court et precis Liens symboliques

## 1. Problemes constates & Symptomes (Observation / Instrumentation)

> Regle d'or : ne jamais deviner, toujours mesurer. Collez les messages d'erreur exacts et les sorties brutes des premieres commandes de diagnostic (`systemctl status`, `journalctl`, `ps`, `ls -la`, `ss`, etc.).

- **Contexte** : Administration d'une VM elementaryOS 8.1 sous UTM
Déploiement du module M01
Répertoire concerné : /opt/tp-linux/da0200/m01/
Objectif de réparation des liens symboliques et de nettoyage des fichiers temporaires.

- **Symptome observe** : current pointe vers releases/v99-missing , qui est inexistant
etc_link pointe vers /nonexistent/legacy/app.conf , qui est inaccessible
staging présente deux fichiers temporaires inutiles

```bash
# Commande(s) d'observation et sortie brute
ls -la /opt/tp-linux/da0200/m01/
ls -laR /opt/tp-linux/da0200/m01/releases/
ls -la /opt/tp-linux/da0200/m01/staging

```

## 2. Hypotheses & Journal d'investigation (Impasses incluses !)

> Listez chronologiquement chaque hypothese testee (`H1`, `H2`, ...), y compris les commandes qui ont echoue ou mene a une fausse piste. Expliquez pourquoi chaque piste a ete ecartee ou retenue.
H1 Destination du lien current inexistante : namei -l /opt/tp-linux/da0200/m01/current , erreur obtenue : v99-missing - Aucun fichier ou dossier de ce nom , hypothèse retenue : seule les versions v1 et v2 existent.

### H1 — Destination du lien current inexistante

- **Commande(s) testee(s)** : namei -l /opt/tp-linux/da0200/m01/current

```bash
namei -l /opt/tp-linux/da0200/m01/current

f: /opt/tp-linux/da0200/m01/current
drwxr-xr-x root root /
drwxr-xr-x root root otp
drwxr-xr-x root root tp-linux
drwxr-xr-x root root da0200
drwxr-xr-x root root m01
lrwxrwxrwx root root current -> releases/v99-missing
drwxr-xr-x root root    releases
                           v99-missing - Aucun fichier ou dossier de ce nom
```

- **Resultat & Conclusion** : (Confirmee) Seule les versions v1 et v2 existent.

### H2 — Destination du lien symbolique etc_link inexistante

- **Commande(s) testee(s)** : namei -l /opt/tp-linux/da0200/m01/etc_link

```bash
namei -l /opt/tp-linux/da0200/m01/etc_link

f: /opt/tp-linux/da0200/m01/etc_link
drwxr-xr-x root root /
drwxr-xr-x root root opt
drwxr-xr-x root root tp-linux
drwxr-xr-x root root da0200
drwxr-xr-x root root m01
lrwxrwxrwx root root etc_link -> /nonexistent/legacy/app.conf
drwxr-xr-x root root    /
                            nonexistent - Aucun fichier ou dossier de ce nom
```

- **Resultat & Conclusion** : (Confirmee) Le répertoire /nonexistent comme son nom l'indique n'existe pas, ce qui empêche d'atteindre le fichier app.conf

## 3. Cause racine identifiee (Root Cause Analysis)

> Expliquez techniquement et precisement pourquoi la panne se produisait (ou les contraintes architecturales pour un module de construction).

current pointait vers releases/v99-missing , un répertoire inexistant.
etc_link pointait vers /nonexistent/legacy/app.conf , dont le premier répertoire était inexistant
Les deux liens symboliques étaient donc cassés et empêchaient l'accès.
Deux fichiers temporaires inutiles étaient présents dans staging.

## 4. Solution appliquee & Justification

> Indiquez les commandes exactes, extraits de configuration ou diffs appliques, et justifiez la proprete et la perennite du choix (respect des bonnes pratiques Linux, pas de `chmod 777`).

```bash
cd /opt/tp-linux/da0200/m01/
sudo ln -sfnvT releases/v2 current
sudo ln -sfnvT current/app.conf etc_link
sudo rm -v staging/orphan_1.tmp staging/orphan_2.tmp
```

- **Justification technique** : 
Choix de la version 2 car la version 1 contenait "deprecated" et était donc obsolète alors que la version 2 est configurée en production.
Utilisation de current/app.conf qui permet de suivre automatiquement un futur changement de version en modifiant uniquement current.
Suppression ciblée qui permet de supprimer uniquement les fichiers temporaires sans risquer de supprimer keep.conf

## 5. Verification & Tests de non-recurrence

> Prouvez par des commandes concretes que le probleme est resolu et survit a un rechargement ou redemarrage.

```bash
cat current/app.conf
#VERSION=2.0-da0200
#MODE=production

ls -l etc_link
#etc_link -> current/app.conf

cat etc_link
#VERSION=2.0-da0200
#MODE=production

ls -la staging/
#Seul fichier restant : keep.conf

cd ~/tp-linux-troubleshoot
export QEMU_LD_PREFIX=/usr/x86_64-linux-gnu
./tp-cli check M01

# [PASS] M01 (1.5 pts)
#Score technique indicatif : 1.5 / 1.5 pts (1/1 modules valides)
```

## 6. Divulgation IA & References (Pandoc)

### Usage de l'IA sur ce ticket

> Indiquez soit `Aucun LLM utilise sur ce ticket`, soit le modele utilise, le blocage exact soumis, les pistes proposees (meme erronees) et comment vous les avez validees sur votre VM.

- **Modele utilise** : ChatGPT (OpenAI - Codex, basé sur GPT-6)
- **Blocage soumis** : Identification des chemins inexistants
Compréhension des permissions Linux et des liens symboliques
Incompatibilité du correcteur x86_64 avec ma VM ARM64.
- **Pistes proposees & validation sur VM** : Installation de QEMU et des bibliothèques x86_64 | Exécution réussie du correcteur
Diagnostic avec ls et namei | Identification des deux liens cassés
Fourniture des commandes de réparation avec ln | Vérification avec ls -l et cat
Suppression ciblée des fichiers temporaires | Vérification du maintien de keep.conf
Assistance à la structuration du ticket | Relecture des observations et résultats
Toutes les commandes ont été exécutées sur la VM.

### References bibliographiques (`references.bib`)

> Citez toute documentation utilisee avec la syntaxe Pandoc `[@cle_citation]` et declarez chaque cle dans `references.bib` a la racine du depot.

- Exemple : Manuel Linux relatif aux liens symboliques [@man_ln].
Manuel Linux relatif à l'analyse des chemins [@man_namei].
Manuel Linux relatif à la suppression de fichiers [@man_rm].
