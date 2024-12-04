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

Nous pouvons ensuite voir grâce à la commande `docker ps` tous les docker qui tourne sur la machine
![image](https://github.com/user-attachments/assets/552c9f6d-04d2-4b72-b482-c42fe0f3a485)

## Connection à libreNMS

Nous voila avec notre docker libreNMS lancer sur la VM-MONITORING. Dans le docker de libreNMS nous pouvons voir que le port 8000 du docker libreNMS est connecter au port 8000 de la VM (8000:8000) qui nottre porte d'ouverture au ligicier libreNMS depuis un navigateur.

Pour se faire, on va se connecter à la VM-1 pour aller visiter le ce site se situant en 10.44.1.11:8000 affin de retrouver le ligiciel. Tout d'abbord celui ci vous demande de créer un utilisateurs. (qui pour nous sera 'root'). Pour ensuite se connecter
![image](https://github.com/user-attachments/assets/ce900d35-d94b-44d0-bfa2-b61f7acbf045)

Vous voila maintenant dans libreNMS pret à montiroer vos machines.

## Ajout d'une machine Windows

Pour rajouter une machine windows Nous allons devoir accepter les requête SNMP (Simple Network Management Protocol) sur le port 161 et 162 de l'ordinateur. Nous allons donc changer ce paramètre à toute notre foret.

Pour se faire nous suiverons ce tuto : [Enable the Windows SNMP Service](https://documentation.n-able.com/remote-management/userguide/Content/enablethesnmpservice.htm)


1. Ouvrir le Gestionnaire de serveur :
Sur votre serveur Windows 2022, ouvrez le Gestionnaire de serveur (Server Manager).

2.  installer le SNMP Service :

> - Add roles and features > Features.
![image](https://github.com/user-attachments/assets/53a225c5-1600-436d-aa4f-ab9f02241df5)
![image](https://github.com/user-attachments/assets/0dd62537-2257-44bb-9884-66c95f1521ed)
> -  Recherchez "Service SNMP", puis cocher la case.(check the box)
![image](https://github.com/user-attachments/assets/b0ac6cde-bcaa-4b1e-b24b-d06a3b8eb683)
> - Faite Next > install
![image](https://github.com/user-attachments/assets/9dc81a25-594d-462f-bce5-75a5f21f32ae)

3. Activer le service SNMP

Une fois rajouter il faut maintenant l'activer.
> - Aller dans Tools > services
![image](https://github.com/user-attachments/assets/bc0a62b9-2361-4458-8f0e-c971c9964cae)
> - Retrouver `SNMP Service`
![image](https://github.com/user-attachments/assets/de29735a-3412-4276-841d-defa43804e21)
> - Cliquez avec le click droit sur le service SNMP et choisissez Propriétés dans le menu
![image](https://github.com/user-attachments/assets/40a8580e-7a14-4f38-b8fa-b5673a2d1fb5)
> - Le  `startup type` doit être en automatique
> - Dans `Log On` on laisse : Local System account. Affin d'autoriser la connecter SNMP avec le urser/mdp d'un acompte local au pc (ex: user:Administrator et mdp:... )
![image](https://github.com/user-attachments/assets/0b6c4e51-4a3b-4b72-9d9c-e06788a03d9c)
> - Dans `security` on ajoute le comunity name 'public' (celui utiliser par défaut habituellement) & nous choisissons 'accept SNMP packets from any host' si l'on ne connais pas IP du serveur SNMP, aussinon on ajouter IP du serveur SNMP qui dans nottre cas est 10.44.1.11
![image](https://github.com/user-attachments/assets/6a6047b7-2dbd-40df-a65d-48a86a3df750)
> - On peut ensuite 'apply' le tout
> - Et dernièrement nous redémarrons le service avec clique droit > restart sur 'SNMP Service'

4. Ajout d'un device dans libreNMS

Pour ce faire nous allons nous reconnecter avec notre navigateur sur VM-1 au serveur libreNMS sur IP 10.44.1.11:8000. 

Puis nous irons dans devices > add devices
![image](https://github.com/user-attachments/assets/78d01605-b1ee-4c43-bd53-05c44fd3d910)

Nous pouvons ensuite mettre les donner de notre VM-1 (IP:10.44.1.10), on va utiliser V2c avec le port 161 et le Community 'public'
![image](https://github.com/user-attachments/assets/7207a7dc-4888-401a-b223-7cf49f80056d)

Nous pouvons ensuite cliquer sur 'ADD Device' ce qui devrait marcher sans soucis. Pour changer le nom de la machine ajouté en 'VM-1', nous devons aller dans devices > All devices. Sur la machine ajouté actuellement noté 10.44.1.10 vous allez dans ses paramètres changer le hostname et son overwrite IP : 
![image](https://github.com/user-attachments/assets/be46cce6-41ae-4363-bb5e-9bd408540126)

5. Commencer le monitoring
Affin de commencer à monitorer une machine il faut que le discovery de la machine se fasse. Par défaut elle se fait toute les 6h, donc pour avancer cela on peut aller dans VM-1 > ... (vertical) > capture > run
![image](https://github.com/user-attachments/assets/656cf77d-e150-421f-8c8d-f5044393758e)
![image](https://github.com/user-attachments/assets/0920dbd6-4490-4c87-928e-b3c993d553a7)

Ensuite libreNMS va découvrir la machine VM-1 affin de le monitorer avec le poller qui s'active et va nous renvoyer les donnes de VM-1 en temps réel

explication du poller et le discovery :

- Poller : collecte régulièrement les données (comme l’utilisation CPU, mémoire, réseau, uptime) des équipements déjà configurés, via des protocoles comme SNMP. Il est exécuté à intervalle régulier (par défaut toutes les 5 minutes).

- Discovery : détecte de nouveaux équipements ou mises à jour (nouvelles interfaces, services, etc.) sur le réseau. Il peut scanner des plages IP ou utiliser des protocoles comme ARP ou LLDP. Il s’exécute manuellement ou périodiquement selon les besoins.

Vous voila donc avec du monitoring de la VM-1
![image](https://github.com/user-attachments/assets/8a27e289-2a22-4aa8-a3e2-1616ca0f318e)


PS: si vous voulez rajouter de nombreuses machine dans une range IP, vous pouvez suivre ce tuto : [LibreNMS Auto Discovery](https://youtu.be/FCBCjiH5KOE)

## Ajout des proxmox

Affin d'ajouter nos deux Proxmos, nous allons devoir leur Installation et activation de SNMP sur Proxmox

1. installer SNMP sur proxmox
- Vérifier la disponibilité des dépôts : modifier le fichier `/etc/apt/sources.list` pour correspondre à :
```
deb http://ftp.debian.org/debian bookworm main contrib
deb http://ftp.debian.org/debian bookworm-updates main contrib
deb http://download.proxmox.com/debian/pve bookworm pve-no-subscription
deb http://security.debian.org/debian-security bookworm-security main contrib
deb http://deb.debian.org/debian buster main contrib non-free
```
on ajoute le dépos ' Debian Multimedia' avec `deb http://deb.debian.org/debian buster main contrib non-free` affn de pouvoir installer nmp-mibs-downloader

- installer SNMP
```
apt update
apt install snmp snmpd snmp-mibs-downloader -y
```

2. Configurer SNMP sur Proxmox : 
Aller dans le fichier `/etc/snmp/snmpd.conf` et modifier le fichier avec : 
```
agentAddress udp:161 # va accepter les agent qui vienne en udp avec le port 161, on peut rajouter ip du serveur VM-monitoring pour plus de sécurité (udp:10.44.1.11:161)

# Read-only access for SNMP (IPv4)
rocommunity public default

# Read-only access for SNMP (IPv6)
rocommunity6 public default
```

3. redémarrer le service SNMP : 
```
systemctl restart snmpd
```

4. modifier le firewall pour accepter le protocole SNMP (port 161) avec iptable
```
iptables -A INPUT -p udp --dport 161 -j ACCEPT
```

4. tester la conetivité SNMP : 
```
snmpwalk -v2c -c public 172.16.0.44
```

5. Ajouter la machine proxmos au service libreNMS

![image](https://github.com/user-attachments/assets/519e5ec8-c3f1-475a-8844-dc7a1b8fa413)

Vous voila avec les proxmos à monitorer

![image](https://github.com/user-attachments/assets/08961d37-142b-4844-9581-4a7d6c6c10ed)


# question théorique

## OID et MIB

En résumé :
MIB : C’est la liste de tout ce qu’on peut surveiller sur un appareil.
OID : C’est l’adresse précise d’un élément dans cette liste.

### C’est quoi une MIB ?
MIB veut dire Management Information Base. C’est comme une liste organisée qui décrit toutes les choses qu’on peut surveiller sur un appareil 

Deux types d’objets dans une MIB : 
Objets scalaires : Ils surveillent une seule information, comme la température d’un appareil.
Objets tabulaires : Ils surveillent des informations organisées en tableau, comme toutes les interfaces réseau d’un switch.

Exemple MID:
- sur une Imprimante : l’état de la cartouche d’encre.
- sur un switch : trafic sur une interface réseau.

### Et les OID alors ?

OID veut dire Object Identifier. C’est un identifiant unique (comme une adresse) qui indique précisément où se trouve l’information qu’on cherche dans la MIB.

exemple : Un OID est une suite de chiffres séparés par des points :
1.3.6.1.2.1.1.1
Chaque niveau dans les chiffres correspond à une "branche" dans une sorte d’arbre hiérarchique.
![image](https://github.com/user-attachments/assets/6c917e0d-bff3-4bc4-abe2-02fc661066cb)
On peut donc grâce à cela savoir des information sur l'appareil


## Authentification et Community

L’accès des machines avec SNMP est contrôlé par des "communities" (Dans les versions SNMPv1/v2c). ceux ci sont des mots de passe simples, comme public. Les communications ne sont pas chiffrées. 

## Les apports de SNMPv3

SNMPv3 va apporter une amélioration au niveau de la sécurité, car au lieu de se connecter avec le Community (sorte de mots de passe/clef généralise donc peu sécure), on va utiliser un nom d'utilisateur et MDP de la machine concerné. Les communications seront chiffrées

On peut voir dans l'image qu'ici  SNMPv3 demande l'utilisateur et mdp pour se connecter

![image](https://github.com/user-attachments/assets/fef9e74b-303a-4c61-b70f-20543be35e44)

## SNMP Traps

Les SNMP Trap sont des notifications automatiques envoyées par les équipements monitorer vers un serveur SNMP Sans le besoin d'une requête au préalable. cela permet de signaler des événements critiques (exemple : panne d’une interface, seuil critique dépassé,...). Cela va permettre une détection rapide du problème.




