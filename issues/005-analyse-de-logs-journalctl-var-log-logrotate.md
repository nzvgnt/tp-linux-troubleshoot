---
id: "ISSUE-005"
title: "Analyse de Logs (journalctl, /var/log) Analyse de Logs (journalctl, /var/log) Titre court et precis Logrotate de l'incident ou du sous-probleme Logrotate"
module: "M06-logs-rotate"
type: "incident"
severity: "high"
status: "open"
assignee: "Enzo VIGNATELLI (@nzvgnt)"
---

# ISSUE-005 — Analyse de Logs (journalctl, /var/log) Titre court et precis Logrotate

## 1. Problemes constates & Symptomes (Observation / Instrumentation)

> Regle d'or : ne jamais deviner, toujours mesurer. Collez les messages d'erreur exacts et les sorties brutes des premieres commandes de diagnostic (`systemctl status`, `journalctl`, `ps`, `ls -la`, `ss`, etc.).

- **Contexte** : 
- Analyse du journal /var/log/tp-noisy-da02/app.log.
- Identification de l'erreur critique.
- Mise en place d'une rotation automatique pour limiter l'occupation du disque.
- **Symptome observe** : 
- Journal de 53 Ko contenant 601 lignes.
- Présence de nombreux messages DEBUG.
- Erreur critique à la ligne 401.
- Absence de règle Logrotate dédiée dans /etc/logrotate.d/.

```bash
sudo wc -l /var/log/tp-noisy-da02/app.log
601 /var/log/tp-noisy-da02/app.log

sudo grep -n 'ERR_DISK_FLOOD' /var/log/tp-noisy-da02/app.log
401:2026-12-10T08:15:00Z [CRITICAL] worker=tp-noisy-da02 code=ERR_DISK_FLOOD_da0200 msg="Unbounded log growth detected"

sudo grep -v 'DEBUG' /var/log/tp-noisy-da02/app.log | head -n 20
2026-12-10T08:15:00Z [CRITICAL] worker=tp-noisy-da02 code=ERR_DISK_FLOOD_da0200 msg="Unbounded log growth detected"
```

## 2. Hypotheses & Journal d'investigation (Impasses incluses !)

> Listez chronologiquement chaque hypothese testee (`H1`, `H2`, ...), y compris les commandes qui ont echoue ou mene a une fausse piste. Expliquez pourquoi chaque piste a ete ecartee ou retenue.

### H1 — Une erreur critique est présente parmi les nombreux messages de débogage.

- **Commande(s) testee(s)** : grep -n, grep -v et wc -l

```bash
sudo grep -n 'ERR_DISK_FLOOD' /var/log/tp-noisy-da02/app.log
401:2026-12-10T08:15:00Z [CRITICAL] worker=tp-noisy-da02 code=ERR_DISK_FLOOD_da0200 msg="Unbounded log growth detected"

sudo wc -l /var/log/tp-noisy-da02/app.log
601 /var/log/tp-noisy-da02/app.log
```

- **Resultat & Conclusion** : Confirmée. Le journal contient 601 lignes dont une erreur critique située à la ligne 401. Le code ERR_DISK_FLOOD_da0200 signale une croissance incontrôlée des journaux pouvant entraîner une saturation du disque.

### H2 — Aucune règle de rotation dédiée au journal de l'application n'est configurée.

- **Commande(s) testee(s)** : ls -la, cat et systemctl status

```bash
ls -la /etc/logrotate.d/

total 76
drwxr-xr-x   2 root root  4096 janv.  1 16:04 .
drwxr-xr-x 141 root root 12288 janv.  1 16:04 ..
-rw-r--r--   1 root root   120 févr.  5  2024 alternatives
-rw-r--r--   1 root root   173 mars  22  2024 apt
-rw-r--r--   1 root root    91 mai   11  2025 bootlog
-rw-r--r--   1 root root   130 oct.  14  2019 btmp
-rw-r--r--   1 root root   181 févr.  2  2024 cups-daemon
-rw-r--r--   1 root root   112 févr.  5  2024 dpkg
-rw-r--r--   1 root root   145 août  14  2019 lightdm
-rw-r--r--   1 root root   329 nov.  30  2023 nginx
-rw-r--r--   1 root root    52 août  14  2019 ppp
-rw-r--r--   1 root root   248 mars  22  2024 rsyslog
-rw-r--r--   1 root root   132 sept. 10  2020 sane-utils
-rw-r--r--   1 root root   677 oct.   5  2023 speech-dispatcher
-rw-r--r--   1 root root   209 avril 12  2022 ubuntu-pro-client
-rw-r--r--   1 root root    89 mai   16  2023 ufw
-rw-r--r--   1 root root   145 oct.  14  2019 wtmp

sudo cat /etc/logrotate.conf

# see "man logrotate" for details

# global options do not affect preceding include directives

# rotate log files weekly
weekly

# use the adm group by default, since this is the owning group
# of /var/log/.
su root adm

# keep 4 weeks worth of backlogs
rotate 4

# create new (empty) log files after rotating old ones
create

# use date as a suffix of the rotated file
#dateext

# uncomment this if you want your log files compressed
#compress

# packages drop log rotation information into this directory
include /etc/logrotate.d

# system-specific logs may also be configured here.

systemctl status logrotate.timer --no-pager

● logrotate.timer - Daily rotation of log files
     Loaded: loaded (/usr/lib/systemd/system/logrotate.timer; enabled; preset: enabled)
     Active: active (waiting) since Fri 2027-01-01 14:23:41 CET; 2h 36min ago
    Trigger: Sat 2027-01-02 00:00:00 CET; 7h left
   Triggers: ● logrotate.service
       Docs: man:logrotate(8)
             man:logrotate.conf(5)

janv. 01 14:23:41 VM-Enzo systemd[1]: Started logrotate.timer - Daily rotation of log files.
```

- **Resultat & Conclusion** : Confirmée. Logrotate est installé et son planificateur est actif. Cependant, aucune configuration dédiée à tp-noisy-da02 n'est présente dans /etc/logrotate.d/. Il est donc nécessaire de créer une règle spécifique pour assurer la rotation et la compression du journal.

## 3. Cause racine identifiee (Root Cause Analysis)

> Expliquez techniquement et precisement pourquoi la panne se produisait (ou les contraintes architecturales pour un module de construction).

L'application tp-noisy-da02 générait de nombreux messages de débogage dans le fichier /var/log/tp-noisy-da02/app.log. L'analyse du journal a permis d'identifier le code d'erreur ERR_DISK_FLOOD_da0200 à la ligne 401, signalant une croissance incontrôlée des journaux.

Bien que Logrotate soit installé et son planificateur actif, aucune règle de rotation dédiée à cette application n'était présente dans /etc/logrotate.d/. Cette absence de configuration pouvait entraîner une accumulation des journaux et, à terme, une saturation de l'espace disque.

## 4. Solution appliquee & Justification

> Indiquez les commandes exactes, extraits de configuration ou diffs appliques, et justifiez la proprete et la perennite du choix (respect des bonnes pratiques Linux, pas de `chmod 777`).

```bash
# Extraction et enregistrement du code d'erreur
grep -o 'ERR_DISK_FLOOD_[[:alnum:]]*' /var/log/tp-noisy-da02/app.log | sudo tee /opt/tp-linux/da0200/m06/diagnosis.txt

# Vérification du diagnostic
cat /opt/tp-linux/da0200/m06/diagnosis.txt

# Création de la règle Logrotate
sudo nano /etc/logrotate.d/tp-noisy-da02

# Configuration saisie dans Nano
/var/log/tp-noisy-da02/app.log {
    daily
    rotate 7
    compress
    missingok
    notifempty
    copytruncate
}

# Simulation de la rotation
sudo logrotate -d /etc/logrotate.d/tp-noisy-da02

# Vérification de la configuration
sudo cat /etc/logrotate.d/tp-noisy-da02

# Rotation forcée du journal
sudo logrotate -vf /etc/logrotate.d/tp-noisy-da02
```

- **Justification technique** : J'ai utilisé grep pour extraire le code d'erreur et tee pour l'enregistrer dans le fichier diagnosis.txt. J'ai ensuite créé une règle Logrotate dédiée à l'application afin de limiter l'accumulation des journaux.

La directive daily permet une rotation quotidienne, rotate 7 conserve jusqu'à sept archives et compress réduit leur occupation sur le disque. Les directives missingok et notifempty permettent respectivement d'ignorer un fichier absent et d'éviter la rotation d'un fichier vide. Enfin, copytruncate permet de copier puis de vider le journal original sans nécessiter le redémarrage de l'application.

J'ai d'abord simulé la rotation avec l'option -d pour vérifier la configuration, puis effectué une rotation forcée avec -vf afin de contrôler son fonctionnement réel.

## 5. Verification & Tests de non-recurrence

> Prouvez par des commandes concretes que le probleme est resolu et survit a un rechargement ou redemarrage.

```bash
# Vérification du fichier de diagnostic
cat /opt/tp-linux/da0200/m06/diagnosis.txt
ERR_DISK_FLOOD_da0200

# Vérification de la rotation et de la compression
ls -lah /var/log/tp-noisy-da02/
total 12K
drwxr-xr-x  2 root root   4,0K janv. 1 17:06 .
drwxrwxr-x 13 root syslog 4,0K janv. 1 16:55 ..
-rw-r--r--  1 root root      0 janv. 1 17:06 app.log
-rw-r--r--  1 root root   3,1K janv. 1 16:55 app.log.1.gz

# Vérification du nombre de lignes après rotation
sudo wc -l /var/log/tp-noisy-da02/app.log
0 /var/log/tp-noisy-da02/app.log

# Vérification de la conservation de l'erreur dans l'archive
sudo zgrep 'ERR_DISK_FLOOD' /var/log/tp-noisy-da02/app.log.1.gz
2026-12-10T08:15:00Z [CRITICAL] worker=tp-noisy-da02 code=ERR_DISK_FLOOD_da0200 msg="Unbounded log growth detected"

# Validation du module
./tp-cli check M06
[PASS] M06 (3.0 pts)
----------------------------------------
Score technique indicatif : 3.0 / 3.0 pts (1/1 modules valides)
```
Après la rotation forcée, le fichier app.log est passé de 601 lignes à 0 ligne. Une archive compressée app.log.1.gz de 3,1 Ko a été créée. La commande zgrep confirme que le message d'erreur critique a bien été conservé dans l'archive.

Le planificateur logrotate.timer est actif et activé au démarrage, ce qui permet l'exécution automatique de la règle quotidienne. La rotation manuelle a été testée avec succès. Le module M06 est validé avec un score de 3/3 points.

## 6. Divulgation IA & References (Pandoc)

### Usage de l'IA sur ce ticket

> Indiquez soit `Aucun LLM utilise sur ce ticket`, soit le modele utilise, le blocage exact soumis, les pistes proposees (meme erronees) et comment vous les avez validees sur votre VM.

- **Modele utilise** : ChatGPT - OpenAI
- **Blocage soumis** : Difficultés à identifier une erreur critique parmi de nombreux messages de débogage et à comprendre la configuration de Logrotate pour automatiser la rotation et la compression des journaux.
- **Pistes proposees & validation sur VM** : L'IA m'a proposé des commandes pour filtrer les journaux avec grep, extraire le code d'erreur, créer une règle Logrotate et vérifier son fonctionnement. Elle m'a également aidé à comprendre les directives de configuration et à rédiger le ticket. J'ai exécuté les commandes sur ma VM, testé la configuration avec logrotate -d et -vf, puis vérifié la création de l'archive avec ls et zgrep. La commande ./tp-cli check M06 a confirmé la validation du module.

### References bibliographiques (`references.bib`)

> Citez toute documentation utilisee avec la syntaxe Pandoc `[@cle_citation]` et declarez chaque cle dans `references.bib` a la racine du depot.

- Configuration et fonctionnement de la rotation des journaux avec Logrotate [@man_logrotate].
- Recherche et extraction des messages d'erreur avec grep [@man_grep].
- Enregistrement du diagnostic avec tee [@man_tee].
