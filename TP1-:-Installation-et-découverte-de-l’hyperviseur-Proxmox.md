# Introduction

## Objectif du laboratoire
Dans le cadre de ce laboratoire, nous allons utiliser « Proxmox Virtual Environment » (VE), un hyperviseur de type 1, ou "bare metal", qui s'exécute directement sur le matériel physique d'un serveur sans système d'exploitation intermédiaire. Reposant sur la technologie KVM et doté d'une interface graphique basée sur Debian, Proxmox VE permet de gérer et de créer des machines virtuelles en appliquant des logiques réseau similaires à celles de Debian.

Pour réaliser ce laboratoire, nous commencerons par initialiser une instance de Proxmox VE, qui servira de base à notre travail. Ensuite, depuis une machine distante, nous paramétrerons cet hyperviseur pour héberger trois machines virtuelles. La première (VM1) sera connectée au réseau 1, la seconde (VM2) au réseau 2, et la troisième jouera le rôle de routeur entre les deux réseaux tout en étant connectée à Internet. L'objectif final est que VM1 et VM2 puissent communiquer entre elles et avec Internet.


## L'infrastructure 

Dans le cadre de ce cours, nous ne sommes pas les seuls à utiliser les hyperviseurs, c'est pourquoi quatre hyperviseurs physiques ont été répartis entre les élèves. Sur chaque hyperviseur, quatre groupes d'étudiants travaillent avec leur propre hyperviseur, chacun gérant les trois VM prévues. L'hyperviseur de notre groupe est le hyp-student-44.

![image](https://github.com/user-attachments/assets/9bfaf136-cde2-4d72-b0a2-a34e1c51c838)


## Schéma réseau
À la fin de ce labo, nous devrions obtenir un schéma réseau qui ressemble à ça :
![image](https://github.com/user-attachments/assets/df488d0d-4cca-489e-acfd-06a1c4b62788)

# Le laboratoire

## Connection à l'hyperviseur central
Pour se connecter à l'hyperviseur principal, nous devons utiliser l'une de ces quatre URL :


- [https://hyp-01.lssystem.be/](https://hyp-01.lssystem.be/)
- [https://hyp-02.lssystem.be/](https://hyp-02.lssystem.be/)
- [https://hyp-03.lssystem.be/](https://hyp-03.lssystem.be/)
- [https://hyp-04.lssystem.be/](https://hyp-04.lssystem.be/) => hyperviseur de notre groupe

Une fois sur le site de l'hyperviseur central, nous devons nous connecter avec le **user : stuGID** (dans notre cas **stu44**), le **mdp : Test123** et choisir **Realm : Proxmox VE authentication server**.

![image](https://github.com/user-attachments/assets/83d53a08-c82b-4d5a-b1aa-8eedcb76eeda)

Pour se connecter à Proxmox, il est important de choisir le Proxmox VE Authentication Server au lieu de Linux PAM Standard Authentication, car Proxmox utilise son propre système d’authentification interne. Ce mode stocke et gère les utilisateurs dans sa propre base de données, contrairement à Linux PAM, qui utilise le système d'authentification standard de Linux.

Une fois connecté, il est demandé de changer immédiatement le mot de passe pour sécuriser l'accès à l'hyperviseur via l'icône utilisateur en haut à droite.

## Installation de Proxmox
Nous voilà maintenant dans notre hyperviseur Proxmox, et nous allons installer un nouvel hyperviseur Proxmox. Pour ce faire, nous allons allumer la VM (4231) en la démarrant (clic droit > Start) et en accédant à l'onglet "Console".

1. **Début installation GUI :** Nous choisissons l'installation via GUI pour bénéficier de l'assistance maximale.
![image](https://github.com/user-attachments/assets/71a7c963-b282-4f1c-9f88-33160b324c19)

2. **Acceptation de l'EULA** 
![image](https://github.com/user-attachments/assets/8bbd07ee-dc77-4be1-81cd-b87e4cd9c876)

3. **Un disque de 8Go 👍 ** Puisque nous allons utiliser des VMs Debian peu gourmandes en ressources, nous allouons à cette VM un disque de 4Go.
![image](https://github.com/user-attachments/assets/86b4dd42-7910-4444-974b-df0d4054aac2)

4. **Fuseau horaire :** Nous sélectionnons le fuseau horaire correspondant à notre localisation : la Belgique
![image](https://github.com/user-attachments/assets/29acbccf-57c3-46d7-849e-ac14160303ea)

5. **Mot de passe root :**  User : root & mdp : ....
![image](https://github.com/user-attachments/assets/4930c4d3-d668-480d-b6a9-d0ba526b62b5)

6. **Configuration du réseau :** L’adresse IP utilisée pour notre hyperviseur est 172.16.0.44/24, avec 172.16.0.1 comme passerelle et 1.1.1.1 comme DNS.

![image](https://github.com/user-attachments/assets/7f66af15-24f2-4dff-b72a-3859048e1c20)

Nous voilà maintenant avec notre hyperviseur de groupe paramétré. Voici un résumé de sa configuration :

![image](https://github.com/user-attachments/assets/6c955bf7-9226-456f-8526-4fe42fc7a357)

## Utilisation du Jump : 
Afin de se connecter à ce nouvel hyperviseur de groupe, nous allons utiliser un "jump" (machine distante) situé sur le réseau de l'Ephec. Pour ce faire, une fois notre PC connecté au réseau Ephec, nous nous connectons au jump avec le logiciel **Connexion Bureau à distance** et **l'IP : 193.190.65.82:33894**. Ensuite, il faut se connecter avec **user : stu44 & mdp : Test1234**.

![image](https://github.com/user-attachments/assets/37dc96ae-b4f1-4ba8-ae97-1249beb6b48d)



Une fois sur le bureau distant, nous ouvrons Internet et nous nous connectons à notre hyperviseur personnel configuré précédemment à l’adresse : **172.16.0.44:8006**

![image](https://github.com/user-attachments/assets/84fdd669-53c7-4561-b599-07da3ddc42d3)

Une fois sur hyperviseur de groupe, il faut metre son mots de passe/user configurer à l'étape 5 de la configuration de l'hyperviseur : **user : root & mdp : .... & le royaume (realm) : 'Linux PAM standard authentication'**

Nous voila maintenant enfin connecter à notre hyperviseur connecter précédemment.

## Création des VM

### Préparation des réseaux

Avant de créer les trois VM, nous allons préparer les réseaux/bridges "vmbr1" et "vmbr2". Pour ce faire, nous allons dans System > Network pour créer les deux bridges.

![image](https://github.com/user-attachments/assets/cecbd664-5800-4970-bc94-4ceb5c9668c7)

### Préparation du disque

Pour créer un hyperviseur qui gérera nos futures VMs, il est nécessaire de créer un volume ZFS (Disks > ZFS > Create ZFS) en RAID 1 avec les deux disques disponibles (16 Go d'espace). Le RAID 1 assure une sécurité des données avec deux disques duplicant l’un et l’autre.

![image](https://github.com/user-attachments/assets/f992fc9b-5f45-4351-9053-d109dcbf3936)

### Téléchargement de l'image : 
Il est nécessaire de télécharger une image d'OS pour nos VMs. Avec la capacité de stockage limitée, nous utilisons la version "net install" de Debian. Prêt à installer l'image (stockage > local > ISO Images > Download from URL). 

URL de l'iso : [https://cdimage.debian.org/debian-cd/current/amd64/iso-cd/debian-12.7.0-amd64-netinst.iso](https://cdimage.debian.org/debian-cd/current/amd64/iso-cd/debian-12.7.0-amd64-netinst.iso)

![image](https://github.com/user-attachments/assets/bc27f9df-17a6-4747-adda-cb1137866af8)


### Création des VM

Une fois l'hyperviseur préparé, nous créons nos trois VM. Chaque VM disposera de 2 Go d'espace disque, quatre cœurs de CPU, un ID unique (100, 101 et 102) et des connexions réseau spécifiques :
- **VM1 :** est connecter à vmbr1
- **VM2 :** est connecter à vmbr2
- **VM3 :** est connecter à vmbr1 & vmbr2 & vmbr0(internet)

Vous devriez normalement avoir ceci dans l'hyperviseur :

![image](https://github.com/user-attachments/assets/57e7302c-36b3-4ab6-ad39-3e474aee637b)

## Instalation de debian sur les VM

Nous allons maintenant pouvoir installer Debian 12 sur chacune des VM. Les méthodes d'initialisation sont identiques, sauf pour VM-3, qui doit se connecter à internet et servir de routeur. Nous allons donc l’expliquer une seule fois ; vous devrez la reproduire pour VM-1 et VM-2. Attention toutefois, nous conseillons d'activer le routage et le NAT sur VM-3 avant de commencer à configurer VM-1 et VM-2, car elles ne seront connectées à internet qu’une fois VM-3 correctement configurée.

1. **Démarrer la machine virtuelle et choisir "Graphical install"**
![image](https://github.com/user-attachments/assets/a296d944-31fc-479a-856b-789ff55fbffc)

2. **Choix de la langue/clavier : ** Nous avons sélectionné la langue française > Belgique > Belge (Belge pour le clavier => azerty)

![image](https://github.com/user-attachments/assets/70afaccd-9e1a-4275-9d29-90d9a97a1fea)
![image](https://github.com/user-attachments/assets/7308cef3-ae43-4c0c-8990-e1294870d080)
![image](https://github.com/user-attachments/assets/2d1e5672-bee1-43c4-9a8d-d2eb2e886e5b)

3. **Configuration du réseau** : Le réseau n'étant pas encore configuré, nous n'avons donc aucun accès au DHCP. Nous décidons de configurer le réseau manuellement.

![image](https://github.com/user-attachments/assets/97fb821e-7221-40ea-9b5f-151e1cceb30a)

Ensuite, comme notre VM est connectée à plusieurs interfaces réseau, nous devons choisir laquelle configurer lors de l’installation. Nous choisissons ici ens18, la seule connectée à internet.

![image](https://github.com/user-attachments/assets/8955103c-fece-4ffc-91af-fb08b80795f6)

**Ensuite il nous est demander d'inscrire IP :** 
- VM-3 : 172.16.0.1_GID_ => 172.16.0.144/24
- VM-1 : 192.168.1.10/24
- VM-2 : 192.168.2.10/24

![image](https://github.com/user-attachments/assets/e36dd98b-fc98-4727-9352-04d462612adf)

**La passerelle par défaut est :**
- VM-3 : 172.16.0.1/24 (=>vmbr0/bridge0/internet)
- VM-1 : 192.168.1.1/24
- VM-2 : 192.168.2.1/24

![image](https://github.com/user-attachments/assets/7ba4ffe4-94ba-4cfe-a958-c35c9848bb36)

**DNS :** Nous n'avons aucun DNS dans notre réseau, donc nous indiquons celui de Google => 8.8.8.8

![image](https://github.com/user-attachments/assets/9459719f-5c5c-47e9-9657-c937f408329f)

**Nommer la machine :**
- VM-3 : "VM-3"
- VM-1 : "VM-3"
- VM-2 : "VM-3"

![image](https://github.com/user-attachments/assets/cf30ca06-0078-42e0-b677-4cdb34828732)

**domaine de la machine :** Nous avons ici indiqué "formation.lab", un domaine souvent utilisé à l’EPHEC dans les labos.

![image](https://github.com/user-attachments/assets/c83b11eb-dbe0-4dd2-865f-796698d2790f)

4. **Configuration du super utilisateur/utilisateurs : 
Il nous faut maintenant configurer le root et son mot de passe : VM-3 (pour la VM-3)

![image](https://github.com/user-attachments/assets/ae3bed8a-afb3-4992-9af4-389c5b873a73)

Un autre compte utilisateur sera créé afin de ne pas utiliser le compte root par défaut et d'autoriser les permissions root uniquement via la commande 'sudo'. Cet utilisateur sera à chaque fois nommé "VM-3-utilisateur" et le mot de passe : "VM-3-utilisateur"

![image](https://github.com/user-attachments/assets/d99565ba-ba1e-4c6a-a114-959cc5b0e6f3)
![image](https://github.com/user-attachments/assets/b4f5d790-cc48-477f-9e98-d810e7e3f66c)

5. **Partitionnement du disque :**
Nous choisissons d'utiliser "assisté - utiliser un disque entier" pour prendre tout l'espace disque attribué, puis de sélectionner la seule partition disponible, en mettant tout dans une seule partition. Pour terminer, appliquez les changements (attention à bien partitionner tous les disques => dire "oui" à la dernière étape).

![image](https://github.com/user-attachments/assets/77c7ddae-a9f8-47f0-ab21-a61e73ec9e30)
![image](https://github.com/user-attachments/assets/c9962f86-1d8e-43dc-99e7-6645009d10a4)
![image](https://github.com/user-attachments/assets/92efb63c-a2b4-48ca-bf2a-66d3e5b80cac)
![image](https://github.com/user-attachments/assets/e6a3a53f-4b2d-4600-949e-b1d1115c2c60)
![image](https://github.com/user-attachments/assets/b03cc07e-a186-41ea-ada4-757a3e7d5555)

6. **Gestion de paquets :**
Nous n’ajoutons pas de support d'installation supplémentaire, car cela prendrait de la place inutilement sur le disque.
![image](https://github.com/user-attachments/assets/730c9aee-8cf8-4779-9319-81496b373b06)

Configurez le gestionnaire de paquets Debian le plus proche de chez vous (Belgique).

![image](https://github.com/user-attachments/assets/00ea66c9-ca0a-4d04-8ba3-c6e2e4129f42)
![image](https://github.com/user-attachments/assets/753e0a6c-ee45-40e6-96ba-5d9921d8bdc6)

Nous n'avons pas de proxy, donc laissez le champ vide.

![image](https://github.com/user-attachments/assets/0e53f13d-72d0-43d0-ab8f-ba8cd2233caf)

7. **Popularity-contest :**
Étape inutile (collecte de données), donc nous choisissons "non".

![image](https://github.com/user-attachments/assets/49b07475-c8f3-436c-92e1-243c0f8c0194)

8. **Sélection des logiciels :**
Grâce à la connexion internet sur VM-3, nous pouvons ici choisir si nous souhaitons installer des logiciels par défaut. Nous gardons le minimum (ceux par défaut) pour ne pas encombrer le disque.

![image](https://github.com/user-attachments/assets/5bda76be-cf19-4a19-8906-4c76004372c8)

9. **GRUB :**
Voici la définition de GRUB pour comprendre son utilité : "GRUB (également connu sous le nom de GNU GRUB ou GNU Grand Unified Bootloader) est un chargeur de démarrage et un gestionnaire de démarrage pour Linux et d'autres systèmes d'exploitation basés sur Unix" ([phoenixnap](https://phoenixnap.com/kb/what-is-grub)). )

Il est donc essentiel pour notre VM ; nous sélectionnons "oui".
![image](https://github.com/user-attachments/assets/4b16da93-5d72-4c12-94e4-58d8090ae5ee)

Pour terminer, installez le programme sur _/dev/sda_
![image](https://github.com/user-attachments/assets/8c181990-47d1-44ec-b1e0-be9e323e5eb3)

10. **Fini :**
Vous voilà maintenant avec une nouvelle VM Debian 12 configurée pour se connecter au réseau internet.

![image](https://github.com/user-attachments/assets/287da551-2284-405c-a1ec-e68855c269c5)


## Activation du routage

Nous pouvons maintenant voir que VM-3 est bien connecter à internet avec la commande `ip a`. Nous pouvons voir ici que la machine est connecter à 3 réseau ens18, ens19 et ens20. Le réseau ens18 à déja été configurer et appartient IP mis lors de l'installation de la VM :
![image](https://github.com/user-attachments/assets/367a1b3b-a8fa-4c66-842c-fc0c0afef80d)

Grace à Proxmox, nous pouvons faire le liens entre les sortie physique et (voir chema réseau) :
 
![image](https://github.com/user-attachments/assets/ec97ddad-749b-4c14-b018-52ae201d57eb)


Modifier le fichier configuration :
 
![image](https://github.com/user-attachments/assets/13bc10c2-56bf-48c4-97b3-236f2d053d0c)


Up les sortie ens19 et ens20 :
ip link set ens19 up
ip link set ens20 up

Après on ping pour test :
 
![image](https://github.com/user-attachments/assets/5e71e38b-080e-48de-80fa-c2d787e5ebc5)
 

Puis on active le forwarding (dans ce fichier ‘nano /etc/sysctl.conf’):

`net.ipv4.ip_forward = 1`

on aplique les changement 

‘sysctl -p’

`apt install iptables-persistent`


`iptables -t nat -A POSTROUTING -o ens18 -j MASQUERADE`

`iptables-save > /etc/iptables/rules.v4`


on peut donc maintenant paramétrer les deux autres machines et test le ping : 
VM-1 :
 
![image](https://github.com/user-attachments/assets/1da389c6-96db-4b46-8dbf-fb158cd87353)

VM-2 :
 
![image](https://github.com/user-attachments/assets/c827f04d-9e30-4dfb-935a-c0aa43d9de7f)



