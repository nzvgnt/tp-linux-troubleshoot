---
id: "ISSUE-007"
title: "Utilisateurs, Permissions avancees Utilisateurs, Permissions avancees Titre court et precis /etc/pam.d/ de l'incident ou du sous-probleme /etc/pam.d/"
module: "M04-users-pam"
type: "security-pam"
severity: "high"
status: "open"
assignee: "Enzo VIGNATELLI (@nzvgnt)"
---

# ISSUE-007 — Utilisateurs, Permissions avancees Titre court et precis /etc/pam.d/

## 1. Problemes constates & Symptomes (Observation / Instrumentation)

> Regle d'or : ne jamais deviner, toujours mesurer. Collez les messages d'erreur exacts et les sorties brutes des premieres commandes de diagnostic (`systemctl status`, `journalctl`, `ps`, `ls -la`, `ss`, etc.).

- **Contexte** : Dans le cadre du module M04, je dois réaliser un audit des permissions Linux et sécuriser les fichiers et répertoires présents dans /opt/tp-linux/da0200/m04/. Je dois également identifier et corriger une règle bloquante dans la configuration PAM dédiée à mon équipe.
- **Symptome observe** : Le répertoire shared_drop possède des permissions trop permissives (777). Le fichier helper_tool possède un bit SUID actif (4755). Le fichier sensible vault.key est accessible en lecture à tous les utilisateurs (644). Enfin, la configuration PAM contient une règle pam_deny.so provoquant un refus systématique de l'authentification.

```bash
sudo stat -c '%A %a %U %G %n' \
/opt/tp-linux/da0200/m04/shared_drop \
/opt/tp-linux/da0200/m04/bin/helper_tool \
/opt/tp-linux/da0200/m04/secrets/vault.key

drwxrwxrwx 777 root tpaudit_da02 /opt/tp-linux/da0200/m04/shared_drop
-rwsr-xr-x 4755 root root /opt/tp-linux/da0200/m04/bin/helper_tool
-rw-r--r-- 644 root tpaudit_da02 /opt/tp-linux/da0200/m04/secrets/vault.key

sudo cat /etc/pam.d/tp-gate-da0200

#%PAM-1.0
# Service PAM dedie au TP (equipe da0200) - NE PAS modifier common-auth
auth requisite pam_deny.so
auth sufficient pam_unix.so
account required pam_permit.so
session required pam_unix.so
```

## 2. Hypotheses & Journal d'investigation (Impasses incluses !)

> Listez chronologiquement chaque hypothese testee (`H1`, `H2`, ...), y compris les commandes qui ont echoue ou mene a une fausse piste. Expliquez pourquoi chaque piste a ete ecartee ou retenue.

### H1 — Permissions excessives et absence de protections spécifiques

- **Commande(s) testee(s)** : ls -laR et stat pour analyser les permissions, les propriétaires et les bits spéciaux des fichiers et répertoires.

```bash
sudo stat -c '%A %a %U %G %n' \
/opt/tp-linux/da0200/m04/shared_drop \
/opt/tp-linux/da0200/m04/bin/helper_tool \
/opt/tp-linux/da0200/m04/secrets/vault.key

drwxrwxrwx 777 root tpaudit_da02 /opt/tp-linux/da0200/m04/shared_drop
-rwsr-xr-x 4755 root root /opt/tp-linux/da0200/m04/bin/helper_tool
-rw-r--r-- 644 root tpaudit_da02 /opt/tp-linux/da0200/m04/secrets/vault.key
```

- **Resultat & Conclusion** : Hypothèse confirmée. Le répertoire shared_drop possède des permissions 777 permettant à tous les utilisateurs de lire, écrire et traverser le répertoire. Les bits SGID et Sticky sont absents. Le fichier helper_tool possède un bit SUID potentiellement dangereux associé à root. Enfin, le fichier vault.key possède des permissions 644 permettant sa lecture par tous les utilisateurs. Ces configurations ne respectent pas le principe du moindre privilège.

### H2 — Présence d’une règle PAM bloquant systématiquement l’authentification

- **Commande(s) testee(s)** : Lecture du fichier de configuration PAM dédié au TP afin de vérifier les modules d’authentification et leur ordre d’exécution.

```bash
sudo cat /etc/pam.d/tp-gate-da0200

#%PAM-1.0
# Service PAM dedie au TP (equipe da0200) - NE PAS modifier common-auth
auth requisite pam_deny.so
auth sufficient pam_unix.so
account required pam_permit.so
session required pam_unix.so
```

- **Resultat & Conclusion** : Hypothèse confirmée. La présence de la règle « auth requisite pam_deny.so » provoque un refus systématique de l’authentification. Le contrôle requisite interrompt immédiatement le traitement en cas d’échec, empêchant ainsi l’exécution du module pam_unix.so situé juste après. Il est donc nécessaire de corriger la configuration PAM dédiée au TP sans modifier le fichier global common-auth.

## 3. Cause racine identifiee (Root Cause Analysis)

> Expliquez techniquement et precisement pourquoi la panne se produisait (ou les contraintes architecturales pour un module de construction).

La cause racine provient de plusieurs erreurs de configuration des permissions Linux et du mécanisme d’authentification PAM.

Le répertoire shared_drop possédait des permissions 777, autorisant un accès complet à tous les utilisateurs, sans SGID ni Sticky Bit. Le fichier helper_tool disposait d’un bit SUID associé à root, présentant un risque potentiel d’élévation de privilèges. Le fichier sensible vault.key était également accessible en lecture à tous les utilisateurs avec des permissions 644.

De plus, le fichier /etc/pam.d/tp-gate-da0200 contenait une règle « auth requisite pam_deny.so » placée avant le module pam_unix.so, entraînant un refus systématique de toute tentative d’authentification auprès de ce service PAM.

Ces erreurs compromettaient la confidentialité des données, la gestion des droits d’accès et le bon fonctionnement de l’authentification du service dédié au TP.

## 4. Solution appliquee & Justification

> Indiquez les commandes exactes, extraits de configuration ou diffs appliques, et justifiez la proprete et la perennite du choix (respect des bonnes pratiques Linux, pas de `chmod 777`).

```bash
# Activation du SGID et du Sticky Bit
sudo chmod 3770 /opt/tp-linux/da0200/m04/shared_drop

# Suppression du bit SUID et restriction des permissions
sudo chmod 0750 /opt/tp-linux/da0200/m04/bin/helper_tool

# Protection du fichier sensible
sudo chmod 0640 /opt/tp-linux/da0200/m04/secrets/vault.key

# Sauvegarde de la configuration PAM originale
sudo cp -a /etc/pam.d/tp-gate-da0200 /root/tp-gate-da0200.bak

# Modification de la configuration PAM
sudo nano /etc/pam.d/tp-gate-da0200

# Configuration finale du fichier PAM
#%PAM-1.0
# Service PAM dedie au TP (equipe da0200) - NE PAS modifier common-auth
auth required pam_unix.so
account required pam_permit.so
session required pam_unix.so
```

- **Justification technique** : Les permissions du répertoire shared_drop ont été modifiées en 3770 afin d’activer le SGID, permettant aux nouveaux fichiers d’hériter du groupe du répertoire, ainsi que le Sticky Bit, limitant la suppression et le renommage des fichiers appartenant aux autres utilisateurs. Les utilisateurs extérieurs au groupe ne disposent plus d’aucun accès.

Les permissions du fichier helper_tool ont été modifiées en 0750 afin de supprimer le bit SUID et de limiter son exécution au propriétaire et au groupe autorisé.

Le fichier vault.key a été protégé avec les permissions 0640 afin de réserver sa lecture au propriétaire et au groupe autorisé, tout en limitant son écriture au propriétaire.

Une sauvegarde du fichier PAM a été réalisée avant modification afin de permettre un retour en arrière. La règle bloquante pam_deny.so a été supprimée et remplacée par une authentification obligatoire via pam_unix.so. Le fichier global common-auth est resté inchangé afin de préserver l’authentification générale du système.

Ces corrections respectent le principe du moindre privilège.

## 5. Verification & Tests de non-recurrence

> Prouvez par des commandes concretes que le probleme est resolu et survit a un rechargement ou redemarrage.

```bash
sudo stat -c '%A %a %U %G %n' \
/opt/tp-linux/da0200/m04/shared_drop \
/opt/tp-linux/da0200/m04/bin/helper_tool \
/opt/tp-linux/da0200/m04/secrets/vault.key

drwxrws--T 3770 root tpaudit_da02 /opt/tp-linux/da0200/m04/shared_drop
-rwxr-x--- 750 root root /opt/tp-linux/da0200/m04/bin/helper_tool
-rw-r----- 640 root tpaudit_da02 /opt/tp-linux/da0200/m04/secrets/vault.key

sudo cat /etc/pam.d/tp-gate-da0200

#%PAM-1.0
# Service PAM dedie au TP (equipe da0200) - NE PAS modifier common-auth
auth required pam_unix.so
account required pam_permit.so
session required pam_unix.so

cd ~/tp-linux-troubleshoot
export QEMU_LD_PREFIX=/usr/x86_64-linux-gnu
./tp-cli check M04

[PASS] M04 (4.5 pts)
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
[FAIL] M08 (4.5 pts)
[FAIL] M09 (4.5 pts)
----------------------------------------
Score technique indicatif : 21.0 / 30.0 pts (7/9 modules valides)
```
La commande stat confirme l’application des permissions attendues sur les trois éléments. Les bits SGID et Sticky sont actifs sur shared_drop, le bit SUID a été supprimé de helper_tool et les permissions de vault.key sont désormais restrictives.

La lecture du fichier PAM confirme la suppression de la règle bloquante pam_deny.so et la présence du module pam_unix.so avec le contrôle required.

La commande ./tp-cli check M04 valide le module avec un score de 4,5/4,5 points. Le contrôle global confirme également que les six modules précédemment validés restent fonctionnels selon les tests automatiques, sans régression détectée.

Le score technique global atteint désormais 21/30 points, avec 7 modules validés sur 9.

## 6. Divulgation IA & References (Pandoc)

### Usage de l'IA sur ce ticket

> Indiquez soit `Aucun LLM utilise sur ce ticket`, soit le modele utilise, le blocage exact soumis, les pistes proposees (meme erronees) et comment vous les avez validees sur votre VM.

- **Modele utilise** : ChatGPT - OpenAI
- **Blocage soumis** : J’ai sollicité ChatGPT pour m’aider à interpréter les permissions Linux avancées, comprendre le fonctionnement des bits SUID, SGID et Sticky Bit, ainsi qu’identifier la règle PAM responsable du blocage de l’authentification.
- **Pistes proposees & validation sur VM** : ChatGPT m’a proposé d’utiliser les commandes ls et stat afin d’analyser les permissions existantes, puis chmod pour appliquer les permissions attendues. Elle m’a également conseillé de sauvegarder le fichier de configuration PAM avant de supprimer la règle bloquante pam_deny.so et de rendre obligatoire l’authentification via pam_unix.so.

J’ai exécuté les commandes sur ma machine virtuelle, vérifié les permissions obtenues avec stat et contrôlé le contenu du fichier PAM avec cat. La commande ./tp-cli check M04 a confirmé la validation du module avec 4,5/4,5 points.

ChatGPT m’a également accompagné dans la rédaction et la structuration du ticket à partir de mes captures d’écran.

### References bibliographiques (`references.bib`)

> Citez toute documentation utilisee avec la syntaxe Pandoc `[@cle_citation]` et declarez chaque cle dans `references.bib` a la racine du depot.

- Gestion des permissions et des bits spéciaux sous Linux [@man_chmod].
- Configuration et fonctionnement des règles PAM [@man_pam_conf].
- Fonctionnement du module de refus d'authentification [@man_pam_deny].
- Fonctionnement du module d'authentification Unix [@man_pam_unix].
