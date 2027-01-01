---
id: "ISSUE-006"
title: "Scripting Bash defensif Scripting Bash defensif Titre court et precis Automatisation Cron de l'incident ou du sous-probleme Automatisation Cron"
module: "M07-bash-cron"
type: "automation"
severity: "high"
status: "open"
assignee: "Enzo VIGNATELLI (@nzvgnt)"
---

# ISSUE-006 — Scripting Bash defensif Titre court et precis Automatisation Cron

## 1. Problemes constates & Symptomes (Observation / Instrumentation)

> Regle d'or : ne jamais deviner, toujours mesurer. Collez les messages d'erreur exacts et les sorties brutes des premieres commandes de diagnostic (`systemctl status`, `journalctl`, `ps`, `ls -la`, `ss`, etc.).

- **Contexte** : Dans le cadre du module M07, je dois mettre en place une sauvegarde automatisée du répertoire source_data à l'aide d'un script Bash et d'une tâche Cron. Les sauvegardes doivent être compressées au format tar.gz et les opérations consignées dans un fichier backup.log.
- **Symptome observe** : Le répertoire backups est initialement vide. Aucun script de sauvegarde ni aucune tâche Cron dédiée ne sont présents. Après une première mise en place, la sauvegarde fonctionne avec sudo, mais la validation du module échoue et des erreurs de permissions apparaissent lors de la lecture des fichiers avec mon utilisateur.

```bash
ls -laR /opt/tp-linux/da0200/m07/

/opt/tp-linux/da0200/m07/:
total 16
drwxr-xr-x 4 root root 4096 janv. 1 17:22 .
drwxr-xr-x 7 root root 4096 janv. 1 17:22 ..
drwxr-xr-x 2 root root 4096 janv. 1 17:22 backups
drwxr-xr-x 2 root root 4096 janv. 1 17:22 source_data

/opt/tp-linux/da0200/m07/backups:
total 8
drwxr-xr-x 2 root root 4096 janv. 1 17:22 .
drwxr-xr-x 4 root root 4096 janv. 1 17:22 ..

command -v bash
/usr/bin/bash

command -v tar
/usr/bin/tar

command -v gzip
/usr/bin/gzip

command -v date
/usr/bin/date

./tp-cli check M07
[FAIL] M07 (3.0 pts)

cat /opt/tp-linux/da0200/m07/tp-backup-da02.sh
cat: /opt/tp-linux/da0200/m07/tp-backup-da02.sh: Permission non accordée

cat /opt/tp-linux/da0200/m07/backup.log
cat: /opt/tp-linux/da0200/m07/backup.log: Permission non accordée
```

## 2. Hypotheses & Journal d'investigation (Impasses incluses !)

> Listez chronologiquement chaque hypothese testee (`H1`, `H2`, ...), y compris les commandes qui ont echoue ou mene a une fausse piste. Expliquez pourquoi chaque piste a ete ecartee ou retenue.

### H1 — Le script Bash présente une erreur empêchant la création de la sauvegarde.

- **Commande(s) testee(s)** : bash -n, exécution manuelle du script, cat et tar -tzf

```bash
sudo bash -n /opt/tp-linux/da0200/m07/tp-backup-da02.sh

sudo /opt/tp-linux/da0200/m07/tp-backup-da02.sh

sudo cat /opt/tp-linux/da0200/m07/backup.log
[ven. 01 janv. 2027 17:25:14 CET] Début de la sauvegarde
[ven. 01 janv. 2027 17:25:14 CET] SUCCESS : sauvegarde créée /opt/tp-linux/da0200/m07/backups/backup_20270101_172514.tar.gz

sudo tar -tzf /opt/tp-linux/da0200/m07/backups/*.tar.gz
source_data/
source_data/state.dat
source_data/config.ini
```

- **Resultat & Conclusion** : Écartée. La vérification syntaxique du script ne retourne aucune erreur. Son exécution manuelle avec sudo permet de créer une archive compressée contenant les deux fichiers attendus. Le journal backup.log confirme également le succès de la sauvegarde.

### H2 — Les permissions des fichiers empêchent leur lecture par mon utilisateur et peuvent expliquer l'échec de la validation.

- **Commande(s) testee(s)** : id, cat, ls -laR et ./tp-cli check M07

```bash
./tp-cli check M07
[FAIL] M07 (3.0 pts)

id
uid=1000(enzo) gid=1000(enzo) groupes=1000(enzo),4(adm),24(cdrom),27(sudo),30(dip),46(plugdev),100(users),115(lpadmin)

cat /opt/tp-linux/da0200/m07/tp-backup-da02.sh
cat: /opt/tp-linux/da0200/m07/tp-backup-da02.sh: Permission non accordée

cat /opt/tp-linux/da0200/m07/backup.log
cat: /opt/tp-linux/da0200/m07/backup.log: Permission non accordée

ls -laR /opt/tp-linux/da0200/m07/

# Extraits de la sortie
-rw-r----- 1 root root 184 janv. 1 17:25 backup.log
-rwxr-x--- 1 root root 903 janv. 1 17:24 tp-backup-da02.sh
-rw-r----- 1 root root 224 janv. 1 17:25 backup_20270101_172514.tar.gz
```

- **Resultat & Conclusion** : Confirmée. Le script, le journal et l'archive appartenaient à root:root avec des permissions ne permettant pas leur lecture par mon utilisateur. Après modification du groupe propriétaire avec chgrp et activation du bit SGID sur le répertoire backups, les fichiers sont devenus accessibles et la validation du module est passée de FAIL à PASS.

## 3. Cause racine identifiee (Root Cause Analysis)

> Expliquez techniquement et precisement pourquoi la panne se produisait (ou les contraintes architecturales pour un module de construction).

Initialement, aucun mécanisme de sauvegarde automatique n'était configuré pour le répertoire source_data.

Après la création du script Bash et de la tâche Cron, la sauvegarde fonctionnait avec les privilèges administrateur, mais la validation du module échouait. Le script possédait les permissions 750 et les fichiers générés les permissions 640, avec root comme propriétaire et groupe.

Mon utilisateur enzo n'appartenant pas au groupe root, il ne pouvait pas lire ces fichiers. La correction du groupe propriétaire et l'activation du bit SGID sur le répertoire backups ont permis de rétablir les accès nécessaires et de valider le module.

## 4. Solution appliquee & Justification

> Indiquez les commandes exactes, extraits de configuration ou diffs appliques, et justifiez la proprete et la perennite du choix (respect des bonnes pratiques Linux, pas de `chmod 777`).

```bash
# Création du script de sauvegarde
sudo nano /opt/tp-linux/da0200/m07/tp-backup-da02.sh

# Attribution des permissions
sudo chmod 750 /opt/tp-linux/da0200/m07/tp-backup-da02.sh

# Vérification de la syntaxe Bash
sudo bash -n /opt/tp-linux/da0200/m07/tp-backup-da02.sh

# Exécution manuelle du script
sudo /opt/tp-linux/da0200/m07/tp-backup-da02.sh

# Création de la tâche Cron
sudo nano /etc/cron.d/tp-backup-da02

# Configuration saisie dans Nano
SHELL=/bin/bash
PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin

0 2 * * * root /opt/tp-linux/da0200/m07/tp-backup-da02.sh

# Sécurisation du fichier Cron
sudo chown root:root /etc/cron.d/tp-backup-da02
sudo chmod 644 /etc/cron.d/tp-backup-da02

# Correction des groupes propriétaires
sudo chgrp enzo /opt/tp-linux/da0200/m07/tp-backup-da02.sh
sudo chgrp enzo /opt/tp-linux/da0200/m07/backup.log
sudo chgrp enzo /opt/tp-linux/da0200/m07/backups/
sudo chgrp enzo /opt/tp-linux/da0200/m07/backups/*.tar.gz

# Activation du bit SGID
sudo chmod 2750 /opt/tp-linux/da0200/m07/backups/

cat /opt/tp-linux/da0200/m07/tp-backup-da02.sh
#!/usr/bin/env bash
set -euo pipefail

export PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
umask 027

BASE_DIR="/opt/tp-linux/da0200/m07"
SOURCE_DIR="$BASE_DIR/source_data"
BACKUP_DIR="$BASE_DIR/backups"
LOG_FILE="$BASE_DIR/backup.log"
TIMESTAMP=$(date +%Y%m%d_%H%M%S)
ARCHIVE="$BACKUP_DIR/backup_${TIMESTAMP}.tar.gz"

# Journalisation des opérations
exec >> "$LOG_FILE" 2>&1

echo "[$(date)] Début de la sauvegarde"

# Vérification du dossier source
if [[ ! -d "$SOURCE_DIR" ]]; then
    echo "[$(date)] ERROR : dossier source absent"
    exit 1
fi

# Création du dossier de destination
mkdir -p "$BACKUP_DIR"

# Création et vérification de l'archive
if tar -czf "$ARCHIVE" -C "$BASE_DIR" source_data &&
   tar -tzf "$ARCHIVE" >/dev/null; then
    echo "[$(date)] SUCCESS : sauvegarde créée $ARCHIVE"
else
    echo "[$(date)] ERROR : échec de la sauvegarde"
    exit 1
fi
```

- **Justification technique** : J'ai créé un script Bash permettant de sauvegarder automatiquement le contenu du répertoire source_data dans une archive compressée et horodatée au format tar.gz.

L'utilisation de set -euo pipefail renforce la gestion des erreurs et la définition explicite du PATH permet de retrouver les commandes nécessaires lors de l'exécution par Cron. Le fichier backup.log permet de conserver une trace des opérations réalisées.

La tâche Cron est configurée pour exécuter le script quotidiennement à 2 heures du matin. Les permissions 644 du fichier Cron empêchent sa modification par les utilisateurs non propriétaires.

Enfin, la modification du groupe propriétaire avec chgrp permet à mon utilisateur de consulter les fichiers sans lui accorder de droits d'écriture. Le bit SGID sur le répertoire backups garantit que les nouvelles archives héritent du groupe enzo, tandis que le masque umask 027 limite les permissions des fichiers créés.

## 5. Verification & Tests de non-recurrence

> Prouvez par des commandes concretes que le probleme est resolu et survit a un rechargement ou redemarrage.

```bash
# Vérification de l'accessibilité du script
head -n 5 /opt/tp-linux/da0200/m07/tp-backup-da02.sh
#!/usr/bin/env bash
set -euo pipefail

export PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
umask 027

# Vérification du journal de sauvegarde
cat /opt/tp-linux/da0200/m07/backup.log
[ven. 01 janv. 2027 17:25:14 CET] Début de la sauvegarde
[ven. 01 janv. 2027 17:25:14 CET] SUCCESS : sauvegarde créée /opt/tp-linux/da0200/m07/backups/backup_20270101_172514.tar.gz

# Vérification du contenu de l'archive
tar -tzf /opt/tp-linux/da0200/m07/backups/*.tar.gz
source_data/
source_data/state.dat
source_data/config.ini

# Vérification des permissions du fichier Cron
ls -l /etc/cron.d/tp-backup-da02
-rw-r--r-- 1 root root 141 janv. 1 17:26 /etc/cron.d/tp-backup-da02

# Vérification de la configuration Cron
sudo cat /etc/cron.d/tp-backup-da02
SHELL=/bin/bash
PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin

0 2 * * * root /opt/tp-linux/da0200/m07/tp-backup-da02.sh

# Vérification du service Cron
systemctl is-active cron
active

systemctl is-enabled cron
enabled

# Validation du module
./tp-cli check M07
[PASS] M07 (3.0 pts)
----------------------------------------
Score technique indicatif : 3.0 / 3.0 pts (1/1 modules valides)
```
Après correction des permissions, j'ai vérifié que mon utilisateur pouvait consulter le script, le journal et le contenu de l'archive sans utiliser sudo.

L'exécution manuelle du script a permis de créer une archive compressée contenant les fichiers config.ini et state.dat. Le journal confirme le succès de la sauvegarde.

Le service Cron est actif et activé au démarrage. La tâche est configurée pour une exécution quotidienne à 2 heures du matin. L'exécution automatique à cet horaire reste à observer.

Le module M07 est validé avec un score de 3/3 points.

## 6. Divulgation IA & References (Pandoc)

### Usage de l'IA sur ce ticket

> Indiquez soit `Aucun LLM utilise sur ce ticket`, soit le modele utilise, le blocage exact soumis, les pistes proposees (meme erronees) et comment vous les avez validees sur votre VM.

- **Modele utilise** : ChatGPT - OpenAI
- **Blocage soumis** : Difficultés à créer un script Bash de sauvegarde automatisée, à configurer une tâche Cron et à résoudre un problème de permissions empêchant la validation du module.
- **Pistes proposees & validation sur VM** : L'IA m'a proposé un script Bash de sauvegarde, une configuration Cron et les commandes de vérification. La première configuration des permissions proposée entraînait des erreurs de lecture avec mon utilisateur et la validation du module échouait. L'IA m'a ensuite conseillé de modifier le groupe propriétaire avec chgrp et d'activer le bit SGID sur le répertoire backups.

J'ai testé ces modifications sur ma VM, vérifié le contenu de l'archive, consulté le journal sans sudo et obtenu la validation du module avec ./tp-cli check M07. L'IA m'a également accompagné dans la rédaction du ticket.

### References bibliographiques (`references.bib`)

> Citez toute documentation utilisee avec la syntaxe Pandoc `[@cle_citation]` et declarez chaque cle dans `references.bib` a la racine du depot.

- Syntaxe Bash et gestion des erreurs [@man_bash].
- Création et vérification des archives compressées [@man_tar].
- Planification automatique des sauvegardes avec Cron [@man_crontab].
- Gestion des permissions et du bit SGID [@man_chmod].
