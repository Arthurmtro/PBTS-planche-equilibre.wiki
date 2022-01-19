# Installation de la Raspberry Pi 4

Une fois l'OS installé, quelques commandes sont à entrer afin d'installer tout les packages :

Mot de passe de l'utilisateur **ubuntu** par défaut: **ubuntu**

## Mettre le clavier en AZERTY
```bash
sudo loadkeys fr
```

## Changer le mot de passe **root**
```bash
sudo passwd root 
```

## Activer la connexion au compte **root** pour le SSH
```bash
sudo nano /etc/ssh/sshd_config
```
Changer la ligne:
```bash
PermitRootLogin prohibit-password
```
par
```bash
PermitRootLogin yes
```

## Mettre à jour la Raspberry
```bash
apt update && apt upgrade -y
```

## Installer les dépendances
### Avahi-Daemon
```bash
apt install avahi-daemon
```

### NVM
```bash
apt install curl 
curl https://raw.githubusercontent.com/creationix/nvm/master/install.sh | bash 
source ~/.profile   
```

### Build-Essential pour I2C-Bus
```bash
apt install build-essential
```

### NodeJS & Yarn
```bash
nvm install 16.13.1
npm install -g yarn
```

## Installer la repo du projet
```bash
# Crée le dossier et y installer la repo
mkdir -p /srv/projet
cd /srv/projet
git clone <url de la repo> .

# Installer les modules
yarn install

# Lancer une première fois le projet
yarn start

# (Optionnel) Lancer uniquement l'API
yarn start:api

# (Optionnel) Lancer uniquement le client
yarn start:client
```

Désormais vous pouvez vous connecter au compte root via SSH