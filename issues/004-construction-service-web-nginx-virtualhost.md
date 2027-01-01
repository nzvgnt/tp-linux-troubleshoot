---
id: "ISSUE-004"
title: "Construction : Service Web Nginx Construction : Service Web Nginx Titre court et precis VirtualHost de l'incident ou du sous-probleme VirtualHost"
module: "M05-web-nginx"
type: "build-deployment"
severity: "high"
status: "open"
assignee: "Enzo VIGNATELLI (@nzvgnt)"
---

# ISSUE-004 — Construction : Service Web Nginx Titre court et precis VirtualHost

## 1. Problemes constates & Symptomes (Observation / Instrumentation)

> Regle d'or : ne jamais deviner, toujours mesurer. Collez les messages d'erreur exacts et les sorties brutes des premieres commandes de diagnostic (`systemctl status`, `journalctl`, `ps`, `ls -la`, `ss`, etc.).

- **Contexte** : Dans le cadre du module M05, je dois mettre en place un serveur web Nginx sur ma VM Elementary OS afin de rendre accessible le site de mon équipe da0200 sur le port 8710. Les fichiers du site sont présents dans /var/www/tp-da0200/.
- **Symptome observe** : Le serveur web est inaccessible sur le port 8710. Nginx n'est pas installé, aucun service n'écoute sur ce port et les permissions du dossier et du fichier index.html sont trop permissives (777 et 666).

```bash
nginx -v
La commande « nginx » n'a pas été trouvée, mais peut être installée avec :
sudo apt install nginx

systemctl status nginx --no-pager
Unit nginx.service could not be found.

ls -la /var/www/tp-da0200/
total 12
drwxrwxrwx 2 root root 4096 janv. 1 16:01 .
drwxr-xr-x 3 root root 4096 janv. 1 16:01 ..
-rw-rw-rw- 1 root root 201 janv. 1 16:01 index.html

curl -I http://localhost:8710
curl: (7) Failed to connect to localhost port 8710 after 0 ms: Couldn't connect to server
```

## 2. Hypotheses & Journal d'investigation (Impasses incluses !)

> Listez chronologiquement chaque hypothese testee (`H1`, `H2`, ...), y compris les commandes qui ont echoue ou mene a une fausse piste. Expliquez pourquoi chaque piste a ete ecartee ou retenue.

### H1 — Le serveur web Nginx n'est pas installé.

- **Commande(s) testee(s)** : nginx -v et systemctl status nginx --no-pager

```bash
nginx -v
La commande « nginx » n'a pas été trouvée, mais peut être installée avec :
sudo apt install nginx

systemctl status nginx --no-pager
Unit nginx.service could not be found.

curl -I http://localhost:8710
curl: (7) Failed to connect to localhost port 8710 after 0 ms: Couldn't connect to server
```

- **Resultat & Conclusion** : Confirmée. Nginx n'est pas installé, le service est introuvable et aucun processus n'écoute sur le port 8710. La connexion HTTP échoue.

### H2 — Les permissions du répertoire web sont trop permissives.

- **Commande(s) testee(s)** : ls -la /var/www/tp-da0200/

```bash
ls -la /var/www/tp-da0200/
total 12
drwxrwxrwx 2 root root 4096 janv. 1 16:01 .
drwxr-xr-x 3 root root 4096 janv. 1 16:01 ..
-rw-rw-rw- 1 root root 201 janv. 1 16:01 index.html
```

- **Resultat & Conclusion** : Confirmée. Le répertoire possède les permissions 777 et le fichier index.html les permissions 666. Tous les utilisateurs peuvent modifier le contenu du site, ce qui représente un risque de sécurité.

## 3. Cause racine identifiee (Root Cause Analysis)

> Expliquez techniquement et precisement pourquoi la panne se produisait (ou les contraintes architecturales pour un module de construction).

Le serveur web Nginx n'était pas installé sur la machine virtuelle. Aucun VirtualHost n'était donc configuré pour écouter sur le port 8710 et servir les fichiers présents dans /var/www/tp-da0200/. Cela expliquait l'échec de la connexion HTTP.

De plus, les permissions du répertoire web (777) et du fichier index.html (666) autorisaient tous les utilisateurs à modifier le contenu du site. Cette configuration représentait un risque de sécurité pour l'intégrité des fichiers, indépendamment du problème de connexion.

## 4. Solution appliquee & Justification

> Indiquez les commandes exactes, extraits de configuration ou diffs appliques, et justifiez la proprete et la perennite du choix (respect des bonnes pratiques Linux, pas de `chmod 777`).

```bash
# Installation de Nginx
sudo apt update
sudo apt install -y nginx

# Correction des permissions
sudo chmod 755 /var/www/tp-da0200/
sudo chmod 644 /var/www/tp-da0200/index.html

# Création du VirtualHost
sudo nano /etc/nginx/sites-available/tp-da0200.conf

# Configuration saisie dans Nano
server {
    listen 8710;
    server_name localhost;

    root /var/www/tp-da0200;
    index index.html;

    location / {
        try_files $uri $uri/ =404;
    }
}

# Activation du VirtualHost
sudo ln -s /etc/nginx/sites-available/tp-da0200.conf /etc/nginx/sites-enabled/tp-da0200.conf

# Vérification de la configuration
sudo nginx -t

# Rechargement du service
sudo systemctl reload nginx
```

- **Justification technique** : L'installation de Nginx permet de rendre le site accessible en HTTP. Les permissions 755 pour le répertoire et 644 pour le fichier HTML permettent au serveur web de lire les fichiers tout en réservant leur modification au propriétaire root. La création d'un VirtualHost dédié permet d'utiliser le port 8710 attribué à mon équipe sans modifier le site par défaut. Le lien symbolique permet d'activer cette configuration de manière durable. Enfin, la commande nginx -t permet de vérifier la syntaxe avant de recharger le service afin de limiter les risques d'interruption.

## 5. Verification & Tests de non-recurrence

> Prouvez par des commandes concretes que le probleme est resolu et survit a un rechargement ou redemarrage.

```bash
# Vérification de la configuration Nginx
sudo nginx -t
nginx: the configuration file /etc/nginx/nginx.conf syntax is ok
nginx: configuration file /etc/nginx/nginx.conf test is successful

# Rechargement du service
sudo systemctl reload nginx

# Vérification de l'état du service
systemctl is-active nginx
active

# Vérification du démarrage automatique
systemctl is-enabled nginx
enabled

# Vérification du port d'écoute
sudo ss -ltnp | grep 8710
LISTEN 0 511 0.0.0.0:8710 0.0.0.0:* users:(("nginx",pid=12278,fd=13),("nginx",pid=12277,fd=13),("nginx",pid=11757,fd=13))

# Vérification de la réponse HTTP
curl -I http://localhost:8710
HTTP/1.1 200 OK
Server: nginx/1.24.0 (Ubuntu)
Date: Fri, 01 Jan 2027 15:07:32 GMT
Content-Type: text/html
Content-Length: 201
Last-Modified: Fri, 01 Jan 2027 15:01:03 GMT
Connection: keep-alive
ETag: "6b37bfaf-c9"
Accept-Ranges: bytes

# Validation du module
./tp-cli check M05
[PASS] M05 (3.0 pts)
----------------------------------------
Score technique indicatif : 3.0 / 3.0 pts (1/1 modules valides)
```
Après rechargement de Nginx, le service est actif et configuré pour démarrer automatiquement. Le serveur écoute correctement sur le port 8710 et retourne une réponse HTTP 200 OK. La page HTML affichée correspond à mon équipe da0200. Le module M05 est validé avec un score de 3/3 points.

## 6. Divulgation IA & References (Pandoc)

### Usage de l'IA sur ce ticket

> Indiquez soit `Aucun LLM utilise sur ce ticket`, soit le modele utilise, le blocage exact soumis, les pistes proposees (meme erronees) et comment vous les avez validees sur votre VM.

- **Modele utilise** : ChatGPT - OpenAI
- **Blocage soumis** : Difficultés à comprendre la configuration d'un serveur web Nginx, la gestion des permissions Linux et la création d'un VirtualHost sur un port personnalisé.
- **Pistes proposees & validation sur VM** : ChatGPT m'a guidé dans le diagnostic, proposé les commandes d'installation de Nginx, la correction des permissions avec chmod, la configuration du VirtualHost et aidé à rédiger le ticket. J'ai exécuté les commandes sur ma VM et vérifié les résultats avec nginx -t, systemctl, ss et curl. La réponse HTTP 200 OK et la commande ./tp-cli check M05 ont confirmé la réussite du module.

### References bibliographiques (`references.bib`)

> Citez toute documentation utilisee avec la syntaxe Pandoc `[@cle_citation]` et declarez chaque cle dans `references.bib` a la racine du depot.

- Configuration du serveur web Nginx et activation du VirtualHost [@ubuntu_nginx].
- Gestion des permissions des fichiers et répertoires Linux [@man_chmod].
