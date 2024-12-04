Alo
alocrl
Invisible

gaggaetan — 26/11/2024 08:18
Je pense y travailler allors un peu cet aprem (mais si tu veux un peu travailler dessus se matin)
Alo — 26/11/2024 08:36
Essaye sur ton truc
Mais prends une autre photo car j'ai essayé ton code avec d'autres photos et ça fonctionne mieux
gaggaetan — 26/11/2024 08:49
ok je veux bien test mais alors tu me met présent lors du cours de se matin s'il fait les présences ?
Alo — 26/11/2024 08:58
c'est quoi ce chantage à 2 balle mdr
gaggaetan — 26/11/2024 08:59
bah c'est normal, c'est juste que je veux bien travailler dessu pour vous
gaggaetan — 26/11/2024 09:35
est ce que tu avais déja test ce que le prof nous à dit en cours (ce qu'il y avait sur les slides ?)
Alo — 26/11/2024 09:37
nn pas ça
gaggaetan — 26/11/2024 21:02
alo ?
est ce qu'on peut se faire un rapide call à propos de tds ?
ou bien demain matin
Alo — 26/11/2024 21:02
demain matin c'est mieux
gaggaetan — 26/11/2024 21:02
ok
à demain matin
Alo — 26/11/2024 21:03
a dem
gaggaetan — 29/11/2024 10:12
mon tel est tombe plat dans la nuit 😭  donc pas de réveil, j'arrive pour gestion de données 
Alo — 29/11/2024 10:38
Ha bah bravo
gaggaetan — 29/11/2024 13:11
Je suis déjà devant Ephec avec sandwich
Alo — 30/11/2024 14:11
je suis libre pour tds stv
gaggaetan — 30/11/2024 14:12
alo est aussi quand il à fini de manger
go call à 3 allors
Alo — 30/11/2024 14:12
ok
gaggaetan — 01/12/2024 13:05
on se fait un call vers 15h00 ?
Alo — 01/12/2024 13:07
OK
Tu as manqué un appel de gaggaetan qui a duré une minute. — 01/12/2024 15:00
Alo a commencé un appel qui a duré quelques secondes. — 01/12/2024 15:04
gaggaetan a commencé un appel qui a duré une heure. — 01/12/2024 15:05
Alo — 01/12/2024 15:53
https://www.canva.com/design/DAGYDg8MT5s/nrbTP--FABoBIAAM6jhb-w/edit?utm_content=DAGYDg8MT5s&utm_campaign=designshare&utm_medium=link2&utm_source=sharebutton
gaggaetan — 01/12/2024 16:49
D'ailleurs si tu as encore des vieux script python de tests pour tds rajoute les dans le directory OLD , comme cela les profs verrons nos anciennes tentatives
gaggaetan — 02/12/2024 13:50
tu  ne viens pas ?
Alo — 02/12/2024 13:52
Non déso, je suis rentré
gaggaetan — 02/12/2024 13:59
tu viens se soir ?
(perso non)
Alo — 02/12/2024 14:00
Je vais voir qui vient mais jsp s'il y aura bcp de monde
gaggaetan — 02/12/2024 14:00
j'ai discuter avec noel et vu le peu de mondre j'ai conseiller d'annuler les entrainements cette semaine pour partir de plus belle semaine pro
Alo — 02/12/2024 14:00
Je pense que c'est pas plus mal
gaggaetan — 02/12/2024 14:01
il avait l'air de trouver l'idée pas si mal
du coup pour tds, il faut faire quoi encore ?
Alo — 02/12/2024 14:01
Je dois tt envoyer et c'est bon normalement
gaggaetan — 02/12/2024 14:02
Tu peux allors juste check l'orthographe des commentaires, variables des docs  et puis envoyer 🙂
Alo — 02/12/2024 14:02
Haha tkt je fais ça
gaggaetan — 02/12/2024 14:02
et le poster c'est pour quand ?
Alo — 02/12/2024 14:02
Envoyer ou imprimer ?
gaggaetan — 02/12/2024 14:03
imprimer ?
Alo — 02/12/2024 14:03
Mardi prochain normalement
gaggaetan — 02/12/2024 14:03
Je peux passer cet aprem le commander ?
Alo — 02/12/2024 14:05
Oui oui bien sur
gaggaetan — 02/12/2024 14:47
Je peux aller imprime l'affiche avec la nouvelle image ?
Alo — 02/12/2024 15:46
Oui tkt
gaggaetan — Aujourd’hui à 09:49
## Initialisation docker libreNMS

Pour faire cela, nous allons nous suivre la documentation officielle de libreNMS : [libreNMS](https://docs.librenms.org/Installation/Docker/)

Téléchargez et décompressez les fichiers :

1. Créez un répertoire pour LibreNMS :

mkdir librenms
2. Accédez à ce répertoire :

cd librenms
3. Téléchargez l'archive depuis le dépôt GitHub :

wget https://github.com/librenms/docker/archive/refs/heads/master.zip
4. Décompressez le fichier téléchargé :

unzip master.zip
5. Accédez au dossier d'exemple de composition :

cd docker-master/examples/compose
6. Configurez les fichiers si besoin :

Modifiez le fichier .env pour définir un nouveau mot de passe MySQL.

7. Démarrez les conteneurs Docker :

sudo docker compose -f compose.yml up -d
![image](https://github.com/user-attachments/assets/f4f31698-d5da-4628-802f-298577a8d4fb)

Nous pouvons ensuite voir grâce à la commande 'docker ps' tous les docker qui tourne sur la machine
![image](https://github.com/user-attachments/assets/552c9f6d-04d2-4b72-b482-c42fe0f3a485)
## Initialisation docker libreNMS

Pour faire cela, nous allons nous suivre la documentation officielle de libreNMS : [libreNMS](https://docs.librenms.org/Installation/Docker/)

Téléchargez et décompressez les fichiers :
Afficher plus
tst.txt
2 Ko
Le TP a été réalisé ensemble par Aloïs, Pierre-Louis et Gaëtan.

# Objectif du laboratoire
Dans ce cinquième laboratoire, nous allons mettre en pratique du monitoring d’infrastructure. Pour se faire nous utiliserons LibreNMS sur une machine debian (avec docker) et y ajouter des hôtes à surveiller. l'objectif de celui ci est de pouvoir monitorer les 2 serveurs prombox voir plus.

# Prérequis
Afficher plus
tst.txt
5 Ko
﻿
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