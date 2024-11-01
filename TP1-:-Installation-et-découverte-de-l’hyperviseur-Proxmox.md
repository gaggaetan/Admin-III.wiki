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

Maintenant l'hyperviseur préparer, nous allons pouvoir créer nos 3 VM. Pour ce faire chaque VM va avoir X giga espace disque, 4 coeurs de CPU, un ID unique (100, 101 et 102) et des connexion réseau unique : 
- **VM1 :** est connecter à vmbr1
- **VM2 :** est connecter à vmbr2
- **VM3 :** est connecter à vmbr1 & vmbr2

Vous devriez normalement avoir ceci dans l'hyperviseur : 

![image](https://github.com/user-attachments/assets/57e7302c-36b3-4ab6-ad39-3e474aee637b)




