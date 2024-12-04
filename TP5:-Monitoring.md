Le TP a été réalisé ensemble par Aloïs, Pierre-Louis et Gaëtan.

# Objectif du laboratoire
Dans ce cinquième laboratoire, nous allons mettre en pratique du monitoring d’infrastructure. Pour se faire nous utiliserons LibreNMS sur une machine debian (avec docker) et y ajouter des hôtes à surveiller. l'objectif de celui ci est de pouvoir monitorer les 2 serveurs prombox voir plus.

# Prérequis

Avant de débuter ce laboratoire, vous devez avoir vos serveur prombox fonctionnel sur les quels on peut rajouter une VM Debian connecter à l'infrastructure réseau qui fonctionne. Vous allez

# Laboratoire

## Installation D'une VM Debian

Comme énoncer dans les prérequis, une VM debian est nessesaire pour lancer nottre LibreNMS. Pour se faire nous fesons cleick droit sur 'hyp-sty-441' > créer une VM. Nous nomerons la VM : 'VM-MONITORING'
![image](https://github.com/user-attachments/assets/dd06f938-d120-4c1c-9d49-c49e37407d91)

Nous allons ensuite pouvoir recuperer l'Image ISO debian déja sur le disque D244. Une fois la VM lancér. Vous pouvez suivre le wiki TP1 pour savoir comment initialiser la machine Debian. La seul différence est que nous allons lui attribuer IP 10.44.1.10

## Installation de Docker

Affin de pouvoir lancer libreNMS (docker) dans la VM-MONITORING, Nous avoir besoin d'installer DOCKER dans debian, dans cela vous pouvez suivre la documentation officielle de DOECK : [instalation Debian](https://docs.docker.com/engine/install/debian/) Vous pouvez aussi suivre ces étapes : 

1. modification du fichier **/etc/apt/sources.list**


Il faut tout d'abbord changer les dépots de debian de ce fichier '/etc/apt/sources.list' par ceux ci :

``` 
nano /etc/apt/sources.list
```

```
deb http://deb.debian.org/debian bookworm main contrib non-free non-free-firmware
deb http://security.debian.org/debian-security bookworm-security main contrib non-free non-free-firmware
deb http://deb.debian.org/debian bookworm-updates main contrib non-free non-free-firmware
```

2. update les package du client :

```
apt update
```

3. Installez les paquets nécessaires pour ajouter le dépôt Docker
```
apt install -y apt-transport-https ca-certificates curl software-properties-common
```

4. Ajoutez la clé GPG officielle et le dépôt Docker
```
curl -fsSL https://download.docker.com/linux/debian/gpg | gpg --dearmor -o /usr/share/keyrings/docker-archive-keyring.gpg
echo "deb [arch=amd64 signed-by=/usr/share/keyrings/docker-archive-keyring.gpg] https://download.docker.com/linux/debian bookworm stable" | tee /etc/apt/sources.list.d/docker.list > /dev/null
```

5. Installer Docker
```
apt update
apt install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

Vous voila maintenant avec docker sur votre machine Debian

## Initialisation docker libreNMS

Pour faire cela, nous allons nous suivre la documentation officielle de libreNMS : [libreNMS](https://docs.librenms.org/Installation/Docker/)

Téléchargez et décompressez les fichiers :

1. Créez un répertoire pour LibreNMS :

```
mkdir librenms
```

2. Accédez à ce répertoire :

```
cd librenms
```

3. Téléchargez l'archive depuis le dépôt GitHub :

```
wget https://github.com/librenms/docker/archive/refs/heads/master.zip
```

4. Décompressez le fichier téléchargé :

```
unzip master.zip
```

5. Accédez au dossier d'exemple de composition :

```
cd docker-master/examples/compose
```

6. Configurez les fichiers si besoin :

Modifiez le fichier .env pour définir un nouveau mot de passe MySQL.

7. Démarrez les conteneurs Docker :

```
sudo docker compose -f compose.yml up -d
```

![image](https://github.com/user-attachments/assets/f4f31698-d5da-4628-802f-298577a8d4fb)

Nous pouvons ensuite voir grâce à la commande 'docker ps' tous les docker qui tourne sur la machine
![image](https://github.com/user-attachments/assets/552c9f6d-04d2-4b72-b482-c42fe0f3a485)