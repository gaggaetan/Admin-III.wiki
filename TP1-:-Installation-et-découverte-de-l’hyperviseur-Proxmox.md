En cours de fabrication, désolé du retard, 
je suis en train de le faire maintenant (1/11/2024)

# Introduction

## Objectif du laboratoire
Dans le cadre de ce laboratoire, Nous allons utiliser « Proxmox Virtual Environment » (VE), un hyperviseur de type 1, ou "bare metal", qui s'exécute directement sur le matériel physique d'un serveur sans système d'exploitation intermédiaire. Reposant sur la technologie KVM et doté d'une interface graphique basée sur Debian, Proxmox VE permet de gérer et de créer des machines virtuelles en appliquant des logiques réseau similaires à celles de Debian.

Pour réaliser ce laboratoire, nous commencerons par initialiser une instance de Proxmox VE, qui servira de base à notre travail. Ensuite, depuis une machine distante, nous paramétrerons cet hyperviseur pour héberger trois machines virtuelles. La première (VM1) sera connectée au réseau 1, la seconde (VM2) au réseau 2, et la troisième jouera le rôle de routeur entre les deux réseaux tout en étant connectée à Internet. L'objectif final est que VM1 et VM2 puissent communiquer entre elles et avec Internet.


## L'infrastructure 

Dans le cadre de ce cours nous ne somme pas les seuls à utiliser les hyperviseurs, c'est pourquoi 4 hyperviseurs physique on été repartis entre les élèves. Sur chaque hyperviseurs, 4 groupes étudiants son dessus avec leur propre hyperviseur chaqu'un qui gère les 3 VM programmée. L'hyperviseurs de notre groupe est le hyp-student-44

![image](https://github.com/user-attachments/assets/9bfaf136-cde2-4d72-b0a2-a34e1c51c838)


## Schéma réseau
A l afin de ce labo, nous devrions avoir un schéma réseau qui ressemble à ca : 
![image](https://github.com/user-attachments/assets/df488d0d-4cca-489e-acfd-06a1c4b62788)

# Le laboratoire

## Connection à l'hyperviseur central
Pour se connecter au hyperviseur principal, nous avons nous y connecter via une de ces 4 URL : 


- [https://hyp-01.lssystem.be/](https://hyp-01.lssystem.be/)
- [https://hyp-02.lssystem.be/](https://hyp-02.lssystem.be/)
- [https://hyp-03.lssystem.be/](https://hyp-03.lssystem.be/)
- [https://hyp-04.lssystem.be/](https://hyp-04.lssystem.be/) => hyperviseur de notre groupe

Une fois sur le site de l'hyoerviseur central, nous allons devoir nous connecter avec le **user : stuGID** (dans notre cas **stu44**), le **mdp : Test123** et choisir **Realm : Proxmox VE authentication server**
![image](https://github.com/user-attachments/assets/83d53a08-c82b-4d5a-b1aa-8eedcb76eeda)

Pour se connecter à Proxmox, il est important de choisir le Proxmox VE Authentication Server au lieu de Linux PAM Standard Authentication, car Proxmox utilise son propre système d’authentification interne. Ce mode stocke et gère les utilisateurs dans sa propre base de données, contrairement à Linux PAM, qui utilise le système d'authentification standard de Linux. 

Une fois connecté, il est demandé de changer immédiatement le mot de passe pour sécuriser l'accès à l'hyperviseur, via l'icône utilisateur en haut à droite.

## Installation de Proxmox
Nous voila maintenant dans notre hyperviseur prombox et nous allons installer un nouvel hyperviseur prombox. Pour ce faire nous allons allumer la VM (4231) en l'allumant (clic droit > Start) et en se dirigeant vers l'onglet "Console".

1. **Début installation GUI : ** Nous y choisissons l'installation via GUI afin d'être aider le plus possible. 
![image](https://github.com/user-attachments/assets/71a7c963-b282-4f1c-9f88-33160b324c19)

2. **Acceptation de l'EULA. ** 
![image](https://github.com/user-attachments/assets/8bbd07ee-dc77-4be1-81cd-b87e4cd9c876)

3. **Un disque de 8Go 👍 ** Puisque nous allons passer par des VMs Debian peu demandante en ressources, nous allouons à cette VM un disque de 8Go.
![image](https://github.com/user-attachments/assets/86b4dd42-7910-4444-974b-df0d4054aac2)

4. **Fuseau horaire :** Nous sélectionnons comme fuseau horaire de se calibrer sur notre localisation : la Belgique.
![image](https://github.com/user-attachments/assets/29acbccf-57c3-46d7-849e-ac14160303ea)

5. **Mot de passe root :**  User : root & mdp : ....
![image](https://github.com/user-attachments/assets/4930c4d3-d668-480d-b6a9-d0ba526b62b5)

6. **Configuration du réseau :** L’adresse IP utilisée pour notre hyperviseur est 172.16.0.44/24, avec 172.16.0.1 comme passerelle et 1.1.1.1 comme DNS.

![image](https://github.com/user-attachments/assets/7f66af15-24f2-4dff-b72a-3859048e1c20)

Nous voila maintenant notre hyperviseur de groupe paramétrer et voici un résumé de sa configuration : 

![image](https://github.com/user-attachments/assets/6c955bf7-9226-456f-8526-4fe42fc7a357)

## Utilisation du Jump : 
Affin de se connecter à ce nouvel hyperviseur de groupe, nous allons devoir utiliser un jump (machine distante) qui se trouve au sein du réseau de l'Ephec depuis le réseau de l'ephec (car c'est une adresse privée). Pour ce faire une fois notre pc dans le réseau ephec, nous allors nous connecter au jump grace au logiciels **"Connexion Bureau à distance"** et cet **IP : 193.190.65.82:33894**. Une fois sur le bureau distant il faut se connecter avec **user : stu44 & mdp : Test1234 **. 

![image](https://github.com/user-attachments/assets/37dc96ae-b4f1-4ba8-ae97-1249beb6b48d)



Une fois sur la session du pc, nous ouvrons internet se se connectons à notre hyperviseur personnel configurer précédament à : **172.16.0.44:8006** 

![image](https://github.com/user-attachments/assets/84fdd669-53c7-4561-b599-07da3ddc42d3)

Une fois sur hyperviseur de groupe, il faut metre son mots de passe/user configurer à l'étape 5 de la configuration de l'hyperviseur : **user : root & mdp : .... & le royaume (realm) : 'Linux PAM standard authentication'**

Nous voila maintenant enfin connecter à notre hyperviseur connecter précédemment.

## Création des VM

### Préparation des réseaux

Avant de créer les 3 VM, nous allons préparer les réseaux/bridge "vmbr1" "vmbr2". Pour ce faire nous allonrs dans System>Network ou l'on peut créer nos deux bridge.

![image](https://github.com/user-attachments/assets/cecbd664-5800-4970-bc94-4ceb5c9668c7)

### Préparation du disque

Afin de créer un hyperviseur pour gérer nos futures VMs, il est nécessaire de créer un volume ZFS (Disks > ZFS > Create ZFS) en RAID 1 avec les deux disques disponibles (16Go d'espace disponible). le RAID 1 permet d'avoir une sécurité de persistance de nos donnés avec 2 disque dupliqué l'un et l'autre.

![image](https://github.com/user-attachments/assets/f992fc9b-5f45-4351-9053-d109dcbf3936)

### Téléchargement de l'image : 
Il est ensuite nécessaire de télécharger une image d'OS pour nos VMs. Etant donné la faible capacité de stockage, nous utilisons la version 'net install' de Debian. Une fois prêt à installer l'image (stockage 'local > ISO Images > Download from URL). 

Url de l'iso : [https://cdimage.debian.org/debian-cd/current/amd64/iso-cd/debian-12.7.0-amd64-netinst.iso](https://cdimage.debian.org/debian-cd/current/amd64/iso-cd/debian-12.7.0-amd64-netinst.iso)

![image](https://github.com/user-attachments/assets/bc27f9df-17a6-4747-adda-cb1137866af8)


### Création des VM

Maintenant l'hyperviseur préparer, nous allons pouvoir créer nos 3 VM. Pour ce faire chaque VM va avoir 2 giga espace disque, 4 coeurs de CPU, un ID unique (100, 101 et 102) et des connexion réseau unique : 
- **VM1 :** est connecter à vmbr1
- **VM2 :** est connecter à vmbr2
- **VM3 :** est connecter à vmbr1 & vmbr2 & vmbr0(internet)

Vous devriez normalement avoir ceci dans l'hyperviseur : 

![image](https://github.com/user-attachments/assets/57e7302c-36b3-4ab6-ad39-3e474aee637b)

## Instalation de debian sur les VM

Nous allons maintenant pouvoir installer chacune des VM avec l'OS debian 12. Les méthode d'initialisation sont identique sauf pour VM-3 qui doit se connecter à internet et servir de routeur. Nous allons donc l'expliquer qu'une seul fois, à vous de le reproduire sur VM-1 et VM-2. Mais attention, nous conseillons de d'activer le routage et NAT sur VM-3 avant de commencer à configurer VM-1 et VM-2. Vu qu'il ne seront connecter à internet seulement une fois le VM-3 bien configurer.

1. **Démarer la machine virtuelle et choisir "Gaphical install"**
![image](https://github.com/user-attachments/assets/a296d944-31fc-479a-856b-789ff55fbffc)

2. **Choix de la langue/clavier : ** Nous avons pris la langue française>Belgique>Belge (Belge pour le clavier => azerty)

![image](https://github.com/user-attachments/assets/70afaccd-9e1a-4275-9d29-90d9a97a1fea)
![image](https://github.com/user-attachments/assets/7308cef3-ae43-4c0c-8990-e1294870d080)
![image](https://github.com/user-attachments/assets/2d1e5672-bee1-43c4-9a8d-d2eb2e886e5b)

3. **Configuration du réseau** : Le réseau n'étant pas encore paramètre, n'ayant donc aucun accès au DHCP. Nous décidons de configurer le réseau nous même.

![image](https://github.com/user-attachments/assets/97fb821e-7221-40ea-9b5f-151e1cceb30a)

Ensuite vu que notre VM est connecter à plusieurs interface réseau, nous devons choisir la quel configurer lors de notre installation. Nous allons ici choisir ens18 qui est la seul connecter à internet.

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

**DNS :** nous n'avons aucun DNS dans notre réseau donc nous allons indiquer celui de google => 8.8.8.8

![image](https://github.com/user-attachments/assets/9459719f-5c5c-47e9-9657-c937f408329f)

**Nommer la machine :**
- VM-3 : "VM-3"
- VM-1 : "VM-3"
- VM-2 : "VM-3"

![image](https://github.com/user-attachments/assets/cf30ca06-0078-42e0-b677-4cdb34828732)

**domaine de la machine :** Nous avons ici indiquer "formation.lab" qui est un domaine souvent utilisé à l'ephec dans les labo.

![image](https://github.com/user-attachments/assets/c83b11eb-dbe0-4dd2-865f-796698d2790f)

4. **Configuration du super utilisateur/utilisateurs : 
Il nous faut maintenant configurer le root et son mdp : VM-3 (pour la VM-3)

![image](https://github.com/user-attachments/assets/ae3bed8a-afb3-4992-9af4-389c5b873a73)

Un autre compte utilisateur va être créer affin de ne pas utiliser le compte root par défaut et d'uniquement autoriser les permission root avec la commande 'sudo'. Cet utilisateur sera à chaque fois "VM-3-utilisateur" et le mdp : "VM-3-utilisateur"

![image](https://github.com/user-attachments/assets/d99565ba-ba1e-4c6a-a114-959cc5b0e6f3)
![image](https://github.com/user-attachments/assets/b4f5d790-cc48-477f-9e98-d810e7e3f66c)

5. **Partitionnement du disque :**
Nous choisirions d'utiliser _"assisté - utilise un disque entier"_ pour qu'il prenne tout l'espace disque qui leur est attribuer. Pour ensuite sélectionner la seul partition disponible. Et l'on met tout dans la même partition. Pour finir par terminer le partitionnement et appliquer els changements. (attention à bien partition tout les disque => dire oui à la dernière image)

![image](https://github.com/user-attachments/assets/77c7ddae-a9f8-47f0-ab21-a61e73ec9e30)
![image](https://github.com/user-attachments/assets/c9962f86-1d8e-43dc-99e7-6645009d10a4)
![image](https://github.com/user-attachments/assets/92efb63c-a2b4-48ca-bf2a-66d3e5b80cac)
![image](https://github.com/user-attachments/assets/e6a3a53f-4b2d-4600-949e-b1d1115c2c60)
![image](https://github.com/user-attachments/assets/b03cc07e-a186-41ea-ada4-757a3e7d5555)

6. **Gestion de paquets :**
Non, nous ne voulons pas de support d'installation inutile pour notre càs (ça prend de la place pour rien sur le disque)
![image](https://github.com/user-attachments/assets/730c9aee-8cf8-4779-9319-81496b373b06)

Configurez le gestionnaire de paquet Debian le plus proche de chez vous (belgique).

![image](https://github.com/user-attachments/assets/00ea66c9-ca0a-4d04-8ba3-c6e2e4129f42)
![image](https://github.com/user-attachments/assets/753e0a6c-ee45-40e6-96ba-5d9921d8bdc6)

Nous n'avons pas de proxy donc laisser le champ vide

![image](https://github.com/user-attachments/assets/0e53f13d-72d0-43d0-ab8f-ba8cd2233caf)

7. **Popularity-contest :**
étape inutile (collecte de données) donc on dit non

![image](https://github.com/user-attachments/assets/49b07475-c8f3-436c-92e1-243c0f8c0194)

8. **Sélection des logiciels :**
Grace à notre connexion internet sur VM-3 nous pouvons ici choisir si nous voulons par défaut installer des logiciels. Nous allons ici garder le minimum (ceux par défauts) affin de ne pas encombrer le disque

![image](https://github.com/user-attachments/assets/5bda76be-cf19-4a19-8906-4c76004372c8)

9. **GRUB :**
Voila la définition de GRUB affin de comprendre son utilité : "GRUB (également connu sous le nom de GNU GRUB ou GNU Grand Unified Bootloader) est un chargeur de démarrage et un gestionnaire de démarrage pour Linux et d'autres systèmes d'exploitation basés sur Unix" ([phoenixnap](https://phoenixnap.com/kb/what-is-grub))

Il est donc essentiel à notre VM il faut donc indiquer que oui, nous le voulons
![image](https://github.com/user-attachments/assets/4b16da93-5d72-4c12-94e4-58d8090ae5ee)

Pour finir nous installons le programme sur _/dev/sda_
![image](https://github.com/user-attachments/assets/8c181990-47d1-44ec-b1e0-be9e323e5eb3)

10. **Fini :**
Vous voila normalement maintenant avec une nouvelle VM Debian 12 paramétrer à se connecter au réseau internet.

![image](https://github.com/user-attachments/assets/287da551-2284-405c-a1ec-e68855c269c5)


## Activation du routage

