---
id: "ISSUE-008"
title: "Systemd severe : Unite critique defaillante"
module: "M08-systemd"
type: "incident"
severity: "high"
status: "open"
assignee: "Enzo VIGNATELLI (@nzvgnt)"
---

# ISSUE-008 — Systemd severe : Unite critique defaillante

## 1. Problemes constates & Symptomes (Observation / Instrumentation)

> Regle d'or : ne jamais deviner, toujours mesurer. Collez les messages d'erreur exacts et les sorties brutes des premieres commandes de diagnostic (`systemctl status`, `journalctl`, `ps`, `ls -la`, `ss`, etc.).

- **Contexte** : Dans le cadre du module M08, je dois diagnostiquer et réparer une unité systemd défaillante nommée tp-worker-da02.service. Ce service doit exécuter un script Bash, charger une variable d’environnement depuis un fichier de configuration et produire un fichier status.out valide.
- **Symptome observe** : Le service tp-worker-da02.service est chargé mais inactif (inactive dead). Aucun événement n’apparaît dans les journaux du service. L’analyse de l’unité avec systemd-analyze verify révèle une dépendance inexistante ainsi qu’un chemin d’exécution incorrect. Le fichier status.out est également absent.

```bash
sudo systemctl status tp-worker-da02.service --no-pager -l

○ tp-worker-da02.service - TP Linux Critical Worker (da0200)
     Loaded: loaded (/etc/systemd/system/tp-worker-da02.service; disabled; preset: enabled)
     Active: inactive (dead)

sudo journalctl -u tp-worker-da02.service --no-pager -n 50

-- No entries --

sudo systemd-analyze verify /etc/systemd/system/tp-worker-da02.service

tp-worker-da02.service: Failed to create tp-worker-da02.service/start: Unit nonexistent-phantom.target not found.
tp-worker-da02.service: Command /opt/tp-linux/wrong-path/worker.sh is not executable: Aucun fichier ou dossier de ce nom
```

## 2. Hypotheses & Journal d'investigation (Impasses incluses !)

> Listez chronologiquement chaque hypothese testee (`H1`, `H2`, ...), y compris les commandes qui ont echoue ou mene a une fausse piste. Expliquez pourquoi chaque piste a ete ecartee ou retenue.

### H1 — Présence de dépendances inexistantes et d’un chemin d’exécution incorrect

- **Commande(s) testee(s)** : Utilisation de systemctl cat et systemd-analyze verify afin d’inspecter la configuration de l’unité systemd et d’identifier les erreurs empêchant son démarrage.

```bash
sudo systemctl cat tp-worker-da02.service

# /etc/systemd/system/tp-worker-da02.service
[Unit]
Description=TP Linux Critical Worker (da0200)
Requires=nonexistent-phantom.target
After=nonexistent-phantom.target

[Service]
Type=simple
User=nobody_missing_user
EnvironmentFile=/etc/default/wrong-env-file
ExecStart=/opt/tp-linux/wrong-path/worker.sh
Restart=no

[Install]
WantedBy=multi-user.target

sudo systemd-analyze verify /etc/systemd/system/tp-worker-da02.service

tp-worker-da02.service: Failed to create tp-worker-da02.service/start: Unit nonexistent-phantom.target not found.
tp-worker-da02.service: Command /opt/tp-linux/wrong-path/worker.sh is not executable: Aucun fichier ou dossier de ce nom
```

- **Resultat & Conclusion** : Hypothèse confirmée. Les directives Requires et After font référence à une cible inexistante nommée nonexistent-phantom.target. La dépendance obligatoire empêche le démarrage du service. De plus, la directive ExecStart pointe vers un script inexistant. La commande systemd-analyze verify confirme ces deux anomalies. La politique Restart=no ne respecte également pas les exigences du module.

### H2 — Utilisateur inexistant et mauvaise configuration de l’environnement d’exécution

- **Commande(s) testee(s)** : Utilisation de cat, getent passwd et stat afin de vérifier le contenu du script, les variables d’environnement nécessaires, l’existence des utilisateurs et les permissions des fichiers.

```bash
sudo cat /opt/tp-linux/da0200/m08/worker.sh

#!/usr/bin/env bash
set -euo pipefail
: "${TP_TOKEN:?TP_TOKEN non defini}"
printf 'READY:%s:%s\n' "da0200" "${TP_TOKEN}" >"/opt/tp-linux/da0200/m08/status.out"
while true; do
  sleep 30
done

sudo cat /etc/default/tp-worker-da02

TP_TOKEN=valid_da0200

getent passwd nobody_missing_user
getent passwd | grep -E 'tpworker|tp-worker|da02|tpaudit'

tpops_da02:x:1001:1002::/home/tpops_da02:/bin/bash

sudo stat -c '%A %a %U %G %n' \
/opt/tp-linux/da0200/m08/ \
/opt/tp-linux/da0200/m08/worker.sh \
/etc/default/tp-worker-da02

drwxr-xr-x 755 root root /opt/tp-linux/da0200/m08/
-rwxr-xr-x 755 root root /opt/tp-linux/da0200/m08/worker.sh
-rw-r--r-- 644 root root /etc/default/tp-worker-da02
```

- **Resultat & Conclusion** : Hypothèse confirmée. La commande getent passwd ne retourne aucun résultat pour nobody_missing_user, tandis que le compte tpops_da02 existe. L’analyse du script montre que la variable TP_TOKEN est obligatoire pour son fonctionnement. Cette variable est présente dans /etc/default/tp-worker-da02, alors que le service référence un mauvais fichier d’environnement.

Le script worker.sh est présent et exécutable. Cependant, le répertoire m08 appartient à root avec les permissions 755, ce qui empêche l’utilisateur tpops_da02 d’y créer directement le fichier status.out. Il est donc nécessaire de préparer ce fichier avec des permissions adaptées et de corriger les paramètres de l’unité systemd.

## 3. Cause racine identifiee (Root Cause Analysis)

> Expliquez techniquement et precisement pourquoi la panne se produisait (ou les contraintes architecturales pour un module de construction).

La cause racine provient de plusieurs erreurs de configuration dans l’unité systemd tp-worker-da02.service.

Les directives Requires et After faisaient référence à une dépendance inexistante nommée nonexistent-phantom.target, empêchant le démarrage du service. La directive ExecStart indiquait également un chemin incorrect vers le script worker.sh.

L’utilisateur nobody_missing_user renseigné dans la directive User était inexistant. De plus, la directive EnvironmentFile pointait vers un mauvais fichier, empêchant le chargement de la variable TP_TOKEN indispensable au fonctionnement du script.

Le répertoire m08 appartenait à root avec les permissions 755, empêchant l’utilisateur tpops_da02 de créer directement le fichier status.out.

Enfin, la directive Restart=no empêchait toute tentative de redémarrage automatique en cas d’échec du service.

L’ensemble de ces anomalies empêchait le fonctionnement normal du service et la génération du fichier status.out attendu.

## 4. Solution appliquee & Justification

> Indiquez les commandes exactes, extraits de configuration ou diffs appliques, et justifiez la proprete et la perennite du choix (respect des bonnes pratiques Linux, pas de `chmod 777`).

```bash
# Sauvegarde de la configuration originale
sudo cp -a /etc/systemd/system/tp-worker-da02.service /root/tp-worker-da02.service.bak

# Création du fichier de sortie et attribution des permissions
sudo touch /opt/tp-linux/da0200/m08/status.out
sudo chown tpops_da02:enzo /opt/tp-linux/da0200/m08/status.out
sudo chmod 640 /opt/tp-linux/da0200/m08/status.out

# Tentative de modification avec Nano
sudo nano /etc/systemd/system/tp-worker-da02.service

# Remplacement de la configuration avec tee
sudo tee /etc/systemd/system/tp-worker-da02.service > /dev/null <<'EOF'
[Unit]
Description=TP Linux Critical Worker (da0200)

[Service]
Type=simple
User=tpops_da02
EnvironmentFile=/etc/default/tp-worker-da02
ExecStart=/opt/tp-linux/da0200/m08/worker.sh
Restart=on-failure
RestartSec=5

[Install]
WantedBy=multi-user.target
EOF

# Vérification de la configuration
sudo systemd-analyze verify /etc/systemd/system/tp-worker-da02.service

# Rechargement de systemd et démarrage du service
sudo systemctl daemon-reload
sudo systemctl start tp-worker-da02.service
```

- **Justification technique** : Une sauvegarde du fichier de configuration original a été réalisée afin de permettre un retour en arrière en cas de problème.

Le fichier status.out a été créé avec les permissions 0640 et attribué à l’utilisateur tpops_da02 et au groupe enzo. Cette configuration permet au service d’écrire dans le fichier et à mon utilisateur de le consulter sans élargir les permissions du répertoire.

Une première tentative de modification avec Nano a rencontré une difficulté liée au raccourci Ctrl + K. La commande tee a donc été utilisée pour remplacer intégralement le contenu du fichier de configuration.

Les dépendances inexistantes Requires et After ont été supprimées. L’utilisateur inexistant a été remplacé par le compte non privilégié tpops_da02. Les directives EnvironmentFile et ExecStart ont été corrigées afin de charger la variable TP_TOKEN et d’exécuter le script worker.sh depuis son emplacement réel.

La politique Restart=on-failure a été configurée afin de permettre un redémarrage automatique en cas d’échec, avec un délai de cinq secondes grâce à RestartSec=5.

Enfin, la configuration a été vérifiée avec systemd-analyze verify, puis systemctl daemon-reload a permis de prendre en compte les modifications avant le démarrage du service.

## 5. Verification & Tests de non-recurrence

> Prouvez par des commandes concretes que le probleme est resolu et survit a un rechargement ou redemarrage.

```bash
sudo systemd-analyze verify /etc/systemd/system/tp-worker-da02.service

sudo systemctl status tp-worker-da02.service --no-pager -l

● tp-worker-da02.service - TP Linux Critical Worker (da0200)
     Loaded: loaded (/etc/systemd/system/tp-worker-da02.service; disabled; preset: enabled)
     Active: active (running) since Fri 2027-01-01 18:05:40 CET; 5s ago
   Main PID: 22889 (bash)
      Tasks: 2 (limit: 4107)
     Memory: 548.0K (peak: 944.0K)
        CPU: 2ms
     CGroup: /system.slice/tp-worker-da02.service
             ├─22889 bash /opt/tp-linux/da0200/m08/worker.sh
             └─22891 sleep 30

janv. 01 18:05:40 VM-Enzo systemd[1]: Started tp-worker-da02.service - TP Linux Critical Worker (da0200).

sudo journalctl -u tp-worker-da02.service --no-pager -n 30

janv. 01 18:05:40 VM-Enzo systemd[1]: Started tp-worker-da02.service - TP Linux Critical Worker (da0200).

ls -lah /opt/tp-linux/da0200/m08/

total 16K
drwxr-xr-x 2 root       root 4,0K janv.  1 18:02 .
drwxr-xr-x 9 root       root 4,0K janv.  1 17:59 ..
-rw-r----- 1 tpops_da02 enzo   26 janv.  1 18:05 status.out
-rwxr-xr-x 1 root       root  191 janv.  1 17:59 worker.sh

cat /opt/tp-linux/da0200/m08/status.out

READY:da0200:valid_da0200

cd ~/tp-linux-troubleshoot
export QEMU_LD_PREFIX=/usr/x86_64-linux-gnu
./tp-cli check M08

[PASS] M08 (4.5 pts)
----------------------------------------
Score technique indicatif : 4.5 / 4.5 pts (1/1 modules valides)

./tp-cli check

[PASS] M01 (1.5 pts)
[PASS] M02 (3.0 pts)
[PASS] M03 (3.0 pts)
[PASS] M04 (4.5 pts)
[PASS] M05 (3.0 pts)
[PASS] M06 (3.0 pts)
[PASS] M07 (3.0 pts)
[PASS] M08 (4.5 pts)
[FAIL] M09 (4.5 pts)
----------------------------------------
Score technique indicatif : 25.5 / 30.0 pts (8/9 modules valides)
```
La commande systemd-analyze verify ne retourne aucune erreur après la correction de l’unité systemd.

La commande systemctl status confirme que le service tp-worker-da02.service est actif (active running) avec le PID principal 22889. La consultation des journaux avec journalctl confirme également son démarrage sans erreur apparente.

Le fichier status.out contient la valeur attendue READY:da0200:valid_da0200, confirmant le chargement de la variable d’environnement TP_TOKEN et la bonne exécution du script worker.sh.

La commande ./tp-cli check M08 valide le module avec un score de 4,5/4,5 points. Le contrôle global confirme que les sept modules précédemment validés restent fonctionnels selon les tests automatiques, sans régression détectée.

Le score technique global atteint désormais 25,5/30 points, avec 8 modules validés sur 9.

## 6. Divulgation IA & References (Pandoc)

### Usage de l'IA sur ce ticket

> Indiquez soit `Aucun LLM utilise sur ce ticket`, soit le modele utilise, le blocage exact soumis, les pistes proposees (meme erronees) et comment vous les avez validees sur votre VM.

- **Modele utilise** : ChatGPT - OpenAI
- **Blocage soumis** : J’ai sollicité l’intelligence artificielle pour m’aider à diagnostiquer une unité systemd défaillante, comprendre les erreurs retournées par systemd-analyze verify, identifier les paramètres incorrects du service et déterminer les permissions nécessaires au fonctionnement du script worker.sh.
- **Pistes proposees & validation sur VM** : L’intelligence artificielle m’a proposé d’utiliser systemctl status, journalctl, systemctl cat et systemd-analyze verify afin d’identifier les anomalies de configuration du service.

Elle m’a conseillé de supprimer les dépendances inexistantes, de corriger les directives User, EnvironmentFile et ExecStart, puis de configurer la politique Restart=on-failure. Elle m’a également proposé de préparer le fichier status.out avec des permissions adaptées.

À la suite d’une difficulté rencontrée avec le raccourci Ctrl + K dans Nano, l’intelligence artificielle m’a proposé une méthode alternative utilisant la commande tee.

J’ai exécuté les commandes sur ma machine virtuelle, vérifié la configuration, contrôlé l’état du service et consulté les journaux ainsi que le contenu du fichier status.out. La commande ./tp-cli check M08 a confirmé la validation du module avec 4,5/4,5 points.

L’intelligence artificielle m’a également accompagné dans la rédaction et la structuration du ticket à partir de mes captures d’écran.

### References bibliographiques (`references.bib`)

> Citez toute documentation utilisee avec la syntaxe Pandoc `[@cle_citation]` et declarez chaque cle dans `references.bib` a la racine du depot.

- Configuration des services systemd et politiques de redémarrage [@man_systemd_service].
- Gestion des unités systemd et de leurs dépendances [@man_systemd_unit].
- Configuration de l’utilisateur et des variables d’environnement [@man_systemd_exec].
- Analyse et vérification des unités systemd [@man_systemd_analyze].
- Gestion des permissions Linux [@man_chmod].
- Écriture dans un fichier avec la commande tee [@man_tee].
