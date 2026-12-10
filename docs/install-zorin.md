# Installer FamilyApp sur Zorin OS

Ce guide transforme un PC sous **Zorin OS** en serveur familial : FamilyApp
tourne en permanence, toute la famille y accède depuis son téléphone ou son
navigateur, et une application de bureau est ajoutée au lanceur Zorin.

Comptez **20 à 30 minutes**, dont une bonne partie d'attente pendant le build.

> **Docker ou installation native ?** Ce guide décrit l'installation **native**
> (service systemd + PostgreSQL installés directement), faite par
> `scripts/install-nas.sh`. Si vous préférez Docker, suivez plutôt la section
> [Docker Compose du README](../README.md#avec-docker-compose-recommande-pour-prod--nas--vm) :
> l'app est alors servie sur le port **8080**, et l'application de bureau
> (qui vise le port 5000) n'est pas adaptée sans réglage.

---

## Ce que l'installation met en place

| Élément | Détail |
|---|---|
| Serveur FamilyApp | Service systemd `familyapp`, démarre avec le PC, port **5000** |
| Base de données | PostgreSQL (paquet Zorin/Ubuntu), base et utilisateur créés automatiquement |
| Application de bureau | AppImage + entrée « FamilyApp » dans le lanceur Zorin |
| Sauvegardes | Timer systemd quotidien à 03:00 (base + photos), 7 jours conservés |

## 1. Prérequis

- **Zorin OS 17** (base Ubuntu 22.04) ou **Zorin OS 18** (base Ubuntu 24.04),
  édition Core, Pro ou Lite.
- Un compte avec droits administrateur (`sudo`).
- **4 Go de RAM** minimum (le build de l'app de bureau est gourmand) et
  **5 Go d'espace disque** libres.
- Une connexion Internet pendant l'installation.
- **Recommandé :** une adresse IP fixe pour ce PC. Le plus simple est de
  réserver son adresse dans l'interface de votre box (« bail DHCP statique »),
  sinon l'adresse que vous donnerez à la famille peut changer.

Pour connaître l'adresse IP locale du PC :

```bash
hostname -I | awk '{print $1}'
```

Notez-la (par exemple `192.168.1.50`), elle sert plus bas.

## 2. Récupérer FamilyApp

Ouvrez un **Terminal** (`Ctrl` + `Alt` + `T`) :

```bash
sudo apt update
sudo apt install -y git
sudo git clone https://github.com/Elmanosound/familyapp /opt/familyapp
cd /opt/familyapp
```

## 3. Préparer la configuration

Lancez une première fois le script : il crée le fichier `.env` à partir du
modèle, puis s'arrête pour vous laisser le remplir.

```bash
sudo bash scripts/install-nas.sh
```

Générez les trois secrets dont vous aurez besoin :

```bash
echo "Mot de passe base :  $(openssl rand -hex 24)"
echo "JWT_SECRET :         $(openssl rand -base64 48)"
echo "JWT_REFRESH_SECRET : $(openssl rand -base64 48)"
```

> Utilisez bien `-hex` pour le **mot de passe de la base** : il est placé dans
> une URL, et les caractères `@ : / + =` produits par `-base64` la casseraient.

Ouvrez le fichier :

```bash
sudo nano .env
```

Remplacez au minimum ces lignes :

| Variable | Valeur |
|---|---|
| `DATABASE_URL` | Remplacez `CHANGE_ME_DB_PASS` par le mot de passe base généré |
| `JWT_SECRET` | Le premier secret base64 |
| `JWT_REFRESH_SECRET` | Le second secret base64 (différent du premier) |
| `CLIENT_URL` | `http://<IP-du-PC>:5000`, par exemple `http://192.168.1.50:5000` |

Laissez les autres valeurs telles quelles pour l'instant. Enregistrez avec
`Ctrl` + `O`, `Entrée`, puis quittez avec `Ctrl` + `X`.

## 4. Lancer l'installation

```bash
sudo bash scripts/install-nas.sh
```

Le script enchaîne 7 étapes et affiche un résumé à la fin :

1. Vérifie qu'il ne reste aucun `CHANGE_ME` dans `.env`, installe `curl` et `git`
2. Installe **Node.js 24 LTS** (via NodeSource) : le Node 18 fourni par Zorin est trop ancien
3. Installe **PostgreSQL**, crée l'utilisateur et la base
4. Installe les dépendances et compile le serveur et l'interface
5. Applique les migrations de la base
6. Installe et démarre le service `familyapp`, active les sauvegardes quotidiennes
7. Compile l'application de bureau et l'ajoute au lanceur Zorin

Le script peut être relancé sans risque : en cas d'erreur, corrigez la cause
puis relancez-le.

## 5. Vérifier que tout fonctionne

```bash
systemctl status familyapp --no-pager      # doit afficher « active (running) »
curl http://localhost:5000/health          # doit répondre {"status":"ok",...}
```

Ouvrez ensuite **http://localhost:5000** dans Firefox sur ce PC, créez votre
compte, puis votre famille.

## 6. Donner l'accès à la famille

Sur chaque téléphone ou ordinateur **connecté au même Wi-Fi**, ouvrez
`http://<IP-du-PC>:5000` (par exemple `http://192.168.1.50:5000`).
Sur téléphone, « Ajouter à l'écran d'accueil » donne un raccourci comme une app.

Si la page ne s'ouvre pas depuis un autre appareil, le pare-feu est
probablement actif. Autorisez le port 5000 :

```bash
sudo ufw status            # « inactive » = rien à faire
sudo ufw allow 5000/tcp    # si « active »
```

> Accès depuis l'extérieur de la maison : ne redirigez pas le port 5000 de
> votre box vers Internet, la connexion n'est pas chiffrée. Utilisez un VPN
> (Tailscale, WireGuard) ou le mode Docker avec Caddy et HTTPS.

## 7. Application de bureau

Cherchez **FamilyApp** dans le menu Zorin. L'application attend que le
serveur réponde, puis affiche FamilyApp dans sa propre fenêtre, avec une icône
dans la zone de notification.

Elle se connecte toujours à `http://localhost:5000`. Si vous changez `PORT`
dans `.env`, modifiez aussi la ligne `Exec=` de
`~/.local/share/applications/familyapp.desktop` en la préfixant par
`env PORT=<nouveau-port>`.

## 8. Options

Toutes ces options se règlent dans `/opt/familyapp/.env`. Après chaque
modification :

```bash
sudo systemctl restart familyapp
```

### E-mails (mot de passe oublié)

Remplissez `SMTP_HOST`, `SMTP_PORT`, `SMTP_USER`, `SMTP_PASS` (par exemple un
compte Brevo gratuit ou un mot de passe d'application Gmail). Sans SMTP, le
lien de réinitialisation est seulement écrit dans les logs du serveur.

### Google Agenda

Suivez les étapes en commentaire dans `.env`, en déclarant comme URI de
redirection `http://<IP-du-PC>:5000/api/v1/google/callback`, et mettez la même
valeur dans `GOOGLE_REDIRECT_URI`.

### Chatbot IA local (LM Studio)

Installez [LM Studio](https://lmstudio.ai) **sur ce même PC**, chargez un
modèle et démarrez son serveur local (port 1234). Le chatbot de FamilyApp
passe alors « en ligne ». Sans LM Studio, il reste simplement « hors ligne ».

### Photos sur un autre disque

Les photos et reçus sont stockés dans `/opt/familyapp/server/uploads`. Pour les
placer sur un disque de données (ici `/mnt/data`) :

```bash
sudo systemctl stop familyapp
sudo mkdir -p /mnt/data/familyapp
sudo mv /opt/familyapp/server/uploads /mnt/data/familyapp/uploads
sudo ln -s /mnt/data/familyapp/uploads /opt/familyapp/server/uploads
sudo systemctl start familyapp
```

Indiquez ensuite `UPLOADS_DIR=/mnt/data/familyapp/uploads` dans `.env` pour
que les sauvegardes suivent.

### Sauvegardes sur un autre disque

`BACKUP_DIR=/media/<vous>/<disque-usb>/familyapp` envoie les sauvegardes sur
un disque externe, et `BACKUP_RETENTION_DAYS` règle leur durée de conservation.

## 9. Sauvegarder et restaurer

Une sauvegarde est faite chaque nuit à 03:00 (rattrapée au démarrage si le PC
était éteint). Pour en lancer une tout de suite et voir la liste :

```bash
sudo bash /opt/familyapp/scripts/backup-nas.sh
ls -lh /opt/familyapp/backups/
```

Pour restaurer une archive (remplacez la date et le mot de passe) :

```bash
sudo systemctl stop familyapp
mkdir -p /tmp/restore
tar xzf /opt/familyapp/backups/backup-AAAA-MM-JJ_HH-MM-SS.tar.gz -C /tmp/restore
PGPASSWORD=<mot-de-passe-base> pg_restore --host=localhost --username=familyapp \
  --dbname=familyapp --clean --if-exists /tmp/restore/database.dump
sudo tar xzf /tmp/restore/uploads.tar.gz -C /opt/familyapp/server/
sudo systemctl start familyapp
```

Si vous avez déplacé les photos sur un autre disque, extrayez `uploads.tar.gz`
dans le dossier parent réel (par exemple `-C /mnt/data/familyapp/`) au lieu de
`/opt/familyapp/server/`.

## 10. Mettre à jour

```bash
cd /opt/familyapp
sudo bash scripts/update-nas.sh
```

Le script récupère la dernière version, recompile, applique les migrations,
redémarre le service et revient automatiquement à la version précédente si
le serveur ne répond plus.

Deux cas où il faut relancer **`sudo bash scripts/install-nas.sh`** à la place :

- quand une mise à jour modifie le service systemd ou l'application de
  bureau : `update-nas.sh` ne reconstruit pas l'AppImage et ne réinstalle pas
  le service ;
- **une fois**, si votre installation date d'avant ce guide (voir
  « Les photos ne s'affichent pas » ci-dessous).

## 11. Dépannage

| Symptôme | Cause probable et solution |
|---|---|
| Page blanche sur `http://<IP>:5000` | Ancienne version du serveur qui servait la page source. Mettez à jour (`update-nas.sh`) puis redémarrez. En attendant : `CLIENT_DIST_PATH=/opt/familyapp/client/dist` dans `.env`. |
| Les photos ne s'affichent pas, ou manquent dans les sauvegardes | Installations antérieures à ce guide : les fichiers étaient écrits dans `/opt/familyapp/uploads` au lieu de `server/uploads`. Après mise à jour, relancez `sudo bash scripts/install-nas.sh` : il déplace les fichiers et réinstalle le service. |
| `.env contient encore des valeurs CHANGE_ME` | Une valeur n'a pas été remplacée : `grep CHANGE_ME /opt/familyapp/.env`. |
| `EBADENGINE`, `Invalid regular expression flags`, ou npm propose d'installer `prisma@8…` | Commandes lancées à la main avec le Node 18 de Zorin et sans `npm install`. Répondez **non** à toute proposition d'installation, puis laissez `install-nas.sh` installer Node 24 et les dépendances. À la main : installez Node 24 (`curl -fsSL https://deb.nodesource.com/setup_24.x \| sudo -E bash - && sudo apt install -y nodejs`), rendez le dossier à votre utilisateur (`sudo chown -R "$USER:$USER" <dossier>`), puis `npm install` **sans sudo**. |
| Étape 5 : `P1000 Authentication failed` | Le mot de passe de `DATABASE_URL` contient un caractère spécial. Régénérez-le avec `openssl rand -hex 24`, puis relancez le script (il met à jour le mot de passe PostgreSQL). |
| `systemctl status familyapp` affiche `failed` | Lisez l'erreur : `sudo journalctl -u familyapp -n 50 --no-pager`. |
| `EADDRINUSE` dans les logs | Le port 5000 est déjà pris : `sudo ss -ltnp | grep 5000`. Changez `PORT` dans `.env` (et `CLIENT_URL`, et le lanceur de bureau). |
| L'app de bureau ne s'ouvre pas | Testez dans un terminal : `/opt/familyapp/dist-electron/*.AppImage --no-sandbox`. Une erreur `libfuse.so.2` se règle avec `sudo apt install libfuse2t64` (Zorin 18) ou `libfuse2` (Zorin 17). |
| L'app de bureau affiche « ne répond pas sur le port 5000 » | Le service est arrêté : `sudo systemctl start familyapp`. |
| Inaccessible depuis un téléphone | Même Wi-Fi ? Bonne IP (`hostname -I`) ? Pare-feu (section 6) ? |

## 12. Désinstaller

```bash
sudo systemctl disable --now familyapp familyapp-backup.timer
sudo rm /etc/systemd/system/familyapp.service \
        /etc/systemd/system/familyapp-backup.service \
        /etc/systemd/system/familyapp-backup.timer
sudo systemctl daemon-reload
rm -f ~/.local/share/applications/familyapp.desktop
```

Les données restent en place. Pour les supprimer définitivement (irréversible,
faites d'abord une sauvegarde) : `sudo -u postgres dropdb familyapp`, puis
supprimez `/opt/familyapp`.
