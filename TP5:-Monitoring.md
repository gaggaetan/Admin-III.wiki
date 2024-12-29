Le TP a été réalisé ensemble par **Aloïs**, **Pierre-Louis** et **Gaëtan**.

# Objectif du laboratoire
Dans ce cinquième laboratoire, nous allons mettre en pratique du **monitoring **d’infrastructure. Pour ce faire, nous utiliserons **LibreNMS** sur une machine Debian (avec Docker) et y ajouterons des hôtes à surveiller. L'objectif de celui-ci est de pouvoir monitorer les deux serveurs **Proxmox** et potentiellement plus.

# Prérequis

Avant de débuter ce laboratoire, vous devez avoir vos serveurs **Proxmox** fonctionnels, sur lesquels vous pouvez ajouter une **VM Debian** connectée à l'infrastructure réseau qui fonctionne.

# Laboratoire

## Installation D'une VM Debian

Comme mentionné dans les prérequis, une VM Debian est nécessaire pour lancer notre LibreNMS. Pour ce faire, faites un **clic droit** sur _‘hyp-sty-441’_ > **Créer une VM**. Nous nommerons la VM : **‘VM-MONITORING’**.

![image](https://github.com/user-attachments/assets/dd06f938-d120-4c1c-9d49-c49e37407d91)

ous allons ensuite pouvoir récupérer l'image ISO de Debian déjà présente sur le disque **D244**. Une fois la VM lancée, vous pouvez suivre le **wiki TP1 **pour savoir comment initialiser la machine Debian. La seule différence est que nous allons lui attribuer l'IP **10.44.1.10**.

## Installation de Docker

Afin de pouvoir lancer LibreNMS (via Docker) dans la **VM-MONITORING**, nous avons besoin d'installer **Docker **sur Debian. Pour cela, vous pouvez suivre la **documentation officielle de Docker** : [instalation Debian](https://docs.docker.com/engine/install/debian/) ou suivre les étapes suivantes :


1. Modification du fichier `/etc/apt/sources.list`


Il faut tout d’abord changer les dépôts de Debian dans ce fichier :

``` 
nano /etc/apt/sources.list
```
Ajoutez-y les lignes suivantes :
```
deb http://deb.debian.org/debian bookworm main contrib non-free non-free-firmware
deb http://security.debian.org/debian-security bookworm-security main contrib non-free non-free-firmware
deb http://deb.debian.org/debian bookworm-updates main contrib non-free non-free-firmware
```

2. Mise à jour des paquets :

```
apt update
```

3. Installation des paquets nécessaires pour ajouter le dépôt Docker :
```
apt install -y apt-transport-https ca-certificates curl software-properties-common
```

4. Ajout de la clé GPG officielle et du dépôt Docker :

```
curl -fsSL https://download.docker.com/linux/debian/gpg | gpg --dearmor -o /usr/share/keyrings/docker-archive-keyring.gpg
echo "deb [arch=amd64 signed-by=/usr/share/keyrings/docker-archive-keyring.gpg] https://download.docker.com/linux/debian bookworm stable" | tee /etc/apt/sources.list.d/docker.list > /dev/null
```

5. Installation de Docker :
```
apt update
apt install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

Vous voilà maintenant avec Docker installé sur votre machine Debian.

## Initialisation de Docker pour LibreNMS

Pour cela, nous allons suivre la documentation officielle de LibreNMS : [libreNMS](https://docs.librenms.org/Installation/Docker/)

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

6. Configurez les fichiers si nécessaire :

Modifiez le fichier .env pour définir un nouveau mot de passe MySQL.

7. Démarrez les conteneurs Docker :

```
sudo docker compose -f compose.yml up -d
```

![image](https://github.com/user-attachments/assets/f4f31698-d5da-4628-802f-298577a8d4fb)

Nous pouvons ensuite voir, grâce à la commande `docker ps`, tous les conteneurs Docker qui tournent sur la machine.

![image](https://github.com/user-attachments/assets/552c9f6d-04d2-4b72-b482-c42fe0f3a485)

## Connexion à LibreNMS

LibreNMS est maintenant lancé sur le conteneur Docker. Vous pouvez accéder à LibreNMS via l'IP de la VM (**10.44.1.11:8000**), car le port **8000** du Docker LibreNMS est mappé sur le port **8000 **de la VM.

1. Ouvrez votre navigateur et allez à l’adresse **10.44.1.11:8000**.
2. Créez un utilisateur (nous utiliserons ‘**root**’ pour nous connecter).
![image](https://github.com/user-attachments/assets/ce900d35-d94b-44d0-bfa2-b61f7acbf045)

Vous voilà maintenant dans LibreNMS, prêt à monitorer vos machines.

## Ajout d'une machine Windows

Pour ajouter une machine Windows, nous devons accepter les requêtes **SNMP** (Simple Network Management Protocol) sur le port **161** et **162 **de l'ordinateur. Nous allons donc modifier ce paramètre à travers notre forêt.

Pour cela, suivez ce tutoriel : [Enable the Windows SNMP Service](https://documentation.n-able.com/remote-management/userguide/Content/enablethesnmpservice.htm)


1. **Ouvrir le Gestionnaire de serveur : ** Sur votre serveur Windows 2022, **ouvrez le Gestionnaire de serveur**.


2.  **Installer le service SNMP :**

- Allez dans : **Add roles and features** > **Features**.

![image](https://github.com/user-attachments/assets/53a225c5-1600-436d-aa4f-ab9f02241df5)
![image](https://github.com/user-attachments/assets/0dd62537-2257-44bb-9884-66c95f1521ed)

- Cochez la case **"Service SNMP"**.

![image](https://github.com/user-attachments/assets/b0ac6cde-bcaa-4b1e-b24b-d06a3b8eb683)


- Cliquez sur **Next **> **Install**.

![image](https://github.com/user-attachments/assets/9dc81a25-594d-462f-bce5-75a5f21f32ae)

3. Activer le service SNMP :

Une fois installé, il faut maintenant l’activer.
- Allez dans **Tools **> **Services**.

![image](https://github.com/user-attachments/assets/bc0a62b9-2361-4458-8f0e-c971c9964cae)

- Trouvez **‘SNMP Service’**.

![image](https://github.com/user-attachments/assets/de29735a-3412-4276-841d-defa43804e21)

- Faites un clic droit sur **SNMP Service** et choisissez **Propriétés**.

![image](https://github.com/user-attachments/assets/40a8580e-7a14-4f38-b8fa-b5673a2d1fb5)

- Le **‘Startup type’** en **Automatique**.

- Dans **‘Log On’**, laissez le paramètre **Local System account** pour autoriser la connexion SNMP avec un compte local (ex : **user: Administrator**).

![image](https://github.com/user-attachments/assets/0b6c4e51-4a3b-4b72-9d9c-e06788a03d9c)

- Dans l’onglet **‘Security’**, ajoutez le **Community name ‘public’** (utilisé par défaut) et choisissez ‘Accept SNMP packets from any host’ si vous ne connaissez pas l’IP du serveur SNMP, ou ajoutez l'IP du serveur SNMP (ici **10.44.1.11**).

![image](https://github.com/user-attachments/assets/6a6047b7-2dbd-40df-a65d-48a86a3df750)

- Cliquez ensuite sur **Apply**
- Puis redémarrez le service avec un **clic droit** > **Restart sur SNMP Service**.

4. Ajout d'un device dans LibreNMS

Pour ce faire, nous allons nous reconnecter avec notre navigateur sur la **VM-1** et accéder au serveur **LibreNMS **via l'IP **10.44.1.11:8000**.

Allez dans **Devices** > **Add Device**.

![image](https://github.com/user-attachments/assets/78d01605-b1ee-4c43-bd53-05c44fd3d910)

Nous pouvons ensuite renseigner les informations de notre **VM-1** (IP : **10.44.1.10**). Nous allons utiliser V2c avec le **port 161** et le **Community 'public'**.

![image](https://github.com/user-attachments/assets/7207a7dc-4888-401a-b223-7cf49f80056d)

Cliquez ensuite sur **'ADD Device'**, ce qui devrait fonctionner sans problème. Pour changer le nom de la machine ajoutée en 'VM-1', allez dans **Devices > All Devices**. Sur la machine actuellement notée 10.44.1.10, allez dans ses paramètres, puis modifiez le **hostname** et **l'overwrite IP** :

![image](https://github.com/user-attachments/assets/be46cce6-41ae-4363-bb5e-9bd408540126)

5. Commencer le monitoring
Afin de commencer à monitorer une machine, il faut que le **discovery **de la machine soit effectué. Par défaut, celui-ci se fait toutes les** 6 heures**. Pour accélérer cela, vous pouvez aller dans** VM-1 >** **... (vertical)** > **Capture **> **Run**.

![image](https://github.com/user-attachments/assets/656cf77d-e150-421f-8c8d-f5044393758e)
![image](https://github.com/user-attachments/assets/0920dbd6-4490-4c87-928e-b3c993d553a7)

LibreNMS va ensuite découvrir la machine **VM-1 **afin de la monitorer avec le **poller **qui s'active et nous renverra les données de **VM-1** en temps réel.

**Explication du poller et du discovery :**

- **Poller :** collecte régulièrement les données (comme l’utilisation CPU, mémoire, réseau, uptime) des équipements déjà configurés, via des protocoles comme **SNMP**. Il est exécuté à intervalle régulier (par défaut toutes les 5 minutes).

- **Discovery :** détecte de nouveaux équipements ou mises à jour (nouvelles interfaces, services, etc.) sur le réseau. Il peut scanner des plages IP ou utiliser des protocoles comme **ARP** ou **LLDP** . Il s’exécute manuellement ou périodiquement selon les besoins.

Vous voilà donc avec du **monitoring **de la **VM-1** !

![image](https://github.com/user-attachments/assets/8a27e289-2a22-4aa8-a3e2-1616ca0f318e)


PS : Si vous souhaitez ajouter de nombreuses machines dans une plage IP, vous pouvez suivre ce tutoriel  [LibreNMS Auto Discovery](https://youtu.be/FCBCjiH5KOE)

## Ajout des Proxmox

Afin d'ajouter nos deux **Proxmox**, nous devons d'abord installer et activer **SNMP **sur **Proxmox**.

1. Installer SNMP sur Proxmox

- **Vérifier la disponibilité des dépôts :** modifiez le fichier `/etc/apt/sources.list` pour correspondre à :

```
deb http://ftp.debian.org/debian bookworm main contrib
deb http://ftp.debian.org/debian bookworm-updates main contrib
deb http://download.proxmox.com/debian/pve bookworm pve-no-subscription
deb http://security.debian.org/debian-security bookworm-security main contrib
deb http://deb.debian.org/debian buster main contrib non-free
```
on ajoute le dépos **'Debian Multimedia'** avec `deb http://deb.debian.org/debian buster main contrib non-free` en plus de ceux de base affin de pouvoir installer **nmp-mibs-downloader**

- Installer SNMP :

```
apt update
apt install snmp snmpd snmp-mibs-downloader -y
```

2. Configurer SNMP sur Proxmox

Modifiez le fichier /etc/snmp/snmpd.conf avec le contenu suivant :

```
agentAddress udp:161 # va accepter les agent qui vienne en udp avec le port 161, on peut rajouter ip du serveur VM-monitoring pour plus de sécurité (udp:10.44.1.11:161)

# Read-only access for SNMP (IPv4)
rocommunity public default

# Read-only access for SNMP (IPv6)
rocommunity6 public default
```

3. Redémarrer le service SNMP

```
systemctl restart snmpd
```

4. Modifier le firewall pour accepter le protocole SNMP (port 161) avec iptables :

```
iptables -A INPUT -p udp --dport 161 -j ACCEPT
```

5. Tester la connectivité SNMP

```
snmpwalk -v2c -c public 172.16.0.44
```

6. Ajouter la machine Proxmox au service LibreNMS

![image](https://github.com/user-attachments/assets/519e5ec8-c3f1-475a-8844-dc7a1b8fa413)

Vous voilà avec les **Proxmox **à monitorer.

![image](https://github.com/user-attachments/assets/08961d37-142b-4844-9581-4a7d6c6c10ed)

## Vérification et Analyse

### Trace Wireshark

![image](https://cdn.discordapp.com/attachments/1293577842680008726/1322228587679715390/image.png?ex=6772bfd5&is=67716e55&hm=66c5b05e354d3259442c95f27bb0afc9f8f75bf1ee0835c441093048e736bf36&)

![image](https://cdn.discordapp.com/attachments/1293577842680008726/1322229369007247400/image.png?ex=6772c08f&is=67716f0f&hm=bbf2559840c4b619301379b2c61be0f1da3c808400e22a9d876a6a15bee89479&)


# Questions théoriques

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

# Correction du texte

Affin d'améliorer la lisibilité du texte et éliminer les fautes grammaticales, ce TP à été corriger par ChatGPT voici la conversation : [ici](https://chatgpt.com/share/67506f09-93f4-8008-a297-9aed5ea13220)

