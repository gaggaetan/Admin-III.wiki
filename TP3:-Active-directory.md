Le TP à été fait ensemble par Aloïs, Pierre-louis et Gaëtan

# Objectif du laboratoire

Dans ce laboratoire nous allons mettre en place un active directory. Velui ci est un service de gestion centralisée développé par Microsoft, utilisé pour authentifier et autoriser les utilisateurs et les ressources (ordinateurs, imprimantes,... ) dans un réseau. Il stocke des informations sur les objets du réseau et permet de gérer les accès et les permissions de manière sécurisée et organisée.

Durant ce laboratoire, affin de le mettre en œuvre, nous devrons mettre en place deux Windows serveur 2022, un qui jouera le rôle de serveur et l'autre de client. Les deux seront connecter sur des à un routeur (debian linux) séparer par des Vlan.

![image](https://github.com/user-attachments/assets/f7b0d85a-5830-4217-bfc9-322bbc4665cc)

# Initialisation :

## attribution des nouveau vlan

Avant de démarrer le laboratoire il va falloir commencer par les connexion entre les différentes machine entre 2 lan qui communiquerons entre elles avec le router VM-3 (machine linux). Dans le cadre de ce labo, notre groupe à accès aux vlan 440 à 449. Pour appliquer ces changements nous devons aller sur les 3 VM et modifier leur connexion réseau passant du réseau 'lan'  au réseau 'lan' avec un vlan x.  On trouve cela dans VM > matériel > carte réseau

![image](https://github.com/user-attachments/assets/e4103888-6c33-472f-a7f1-8082bead2632)

Attention à bien suivre la première image du wiki pour savoir quel Vlan attribuer à quel VM

Ensuite nous allons aller sur VM-3 affin de changer son fichier de configuration du réseau (/etc/network/interfaces) affin de le corriger avec les nouveaux IP.
![image](https://github.com/user-attachments/assets/e3fadbc7-0e5a-4ea9-b407-252c6627b4eb)

## liberer espace de stockage ZFS

Lors du laboratoire 2, nous avons pu migrer nos machines virtuelles d'un stockage personnel (ZFS) vers un stockage partager entre les deux hyperviseurs. Nous pouvons donc maintenant supprimer le stockage ZFS (Bien vérifier que les machine virtuelle on été migrer aussi non vous devrez réinitialiser les machine à nouveau)

Pour supprimer ZFS vous devez aller dans  l'interface graphique de Proxmox > hyp-stu-232 > _clique droit_ > suprimer

![image](https://github.com/user-attachments/assets/5b3dba8f-ecdf-4f1c-b0b7-59583f54d1d9)
![image](https://github.com/user-attachments/assets/bec21f87-864b-48b2-b478-3dabc793517e)

## Création de l'espace de stockage "Directory"

Un système de Directory est un type de stockage simple qui utilise un répertoire sur un disque pour stocker des fichiers, comme des disques virtuels, des images ISO ou des sauvegardes. Contrairement à des systèmes plus complexes comme ZFS ou LVM.

Avantages :
- Facile à configurer et à gérer.
- Flexible : compatible avec divers types de fichiers.
- Idéal pour des besoins variés comme le stockage d’ISOs ou de disques virtuels.

Limites :
- Performances inférieures à des systèmes comme ZFS.
- Moins de fonctionnalités avancées (pas de snapshots natifs, compression, etc.).

Dans les environnements virtualisés, il est utilisé pour fournir un espace de stockage accessible et extensible, particulièrement utile pour des systèmes exigeants comme Windows qui demande beaucoup de place (ce que nous cherchons)

Pour le créer nous allons :
![image](https://github.com/user-attachments/assets/871e079d-2b49-4186-89df-8a166560d9db)

Ensuite on le nome D244 : 
![image](https://github.com/user-attachments/assets/c235406e-7110-478e-a7da-e8144433e2ce)


## Installation de Windows serveur 2022 sur proxmox

### Installation des ISO

Nous voila prêt à Installer Windows sur notre proxmox. Tout d'abord nous allons ajouter l'image de Windows serveur dans le stockage que l'on vient de créer (D244) : [lien de ISO](https://go.microsoft.com/fwlink/p/?LinkID=2195280&clcid=0x409&culture=en-us&country=US.)  si lien ne fonctionne plus, rendez-vous sur [ici](https://info.microsoft.com/ww-landing-windows-server2022.html) et complètez le formulaire

Nous allons aussi initialiser ISO de Virtio sur le disque D244 : 
[lien de ISO](https://fedorapeople.org/groups/virt/virtio-win/direct-downloads/stable-virtio/virtio-win.iso)

" Virtio est une interface de virtualisation standard qui permet aux machines virtuelles (VMs) de communiquer efficacement avec leur environnement d’hébergement. Elle est largement utilisée dans des environnements virtualisés pour améliorer les performances des périphériques virtuels comme les disques durs, les cartes réseau, ou les adaptateurs graphiques." by chatGPT 
(petite spécification en plus : Virtio est spécifique aux environnements de virtualisation)

Pour installer ces deux image il faut se rendre dans le disque D244 > image ISO > Telecharger depuis URL

![image](https://github.com/user-attachments/assets/c1aa1c20-f99d-4377-9345-cbc29abbf57d)


Ajouter le lien de l'ISO : 

![image](https://github.com/user-attachments/assets/c63b39eb-7066-4753-8ed2-a6c607c50260)
![image](https://github.com/user-attachments/assets/140cc9f2-f8f6-49de-a7c2-94ff4dbdd953)

### Création des machines virtuelles windows

Ici dans notre groupe, nous avons décider de ne pas recréer de nouvelle VM mais de plutôt utiliser VM-1 et VM-2 pour créer nous deux machines Windows en utilisant leur bootloader mais en bootant le Windows avant le Debian précédemment installer.

Pour cela, nous allons tout d'abord connecter un CD/DVD à ces deux machines avec les iso Windows et Virtio.
![image](https://github.com/user-attachments/assets/c316300f-e5d9-44ee-bf61-905ad0d43649)

sélection les ISOs : 
![image](https://github.com/user-attachments/assets/7490a28c-7b89-4339-b156-2c03869976f4)

vous devrez avoir ceci dans le 'matériel'

![image](https://github.com/user-attachments/assets/80271b0c-a4dd-4e04-a30c-43b26330172f)

Ensuite nous allons allouer plus d'espace disque à cette VM pour accueillir le Windows. Nous d'ajouter un disque de 40Go pour que le Windows ai suffisamment de place. 

![image](https://github.com/user-attachments/assets/8e0ad7ce-6521-4bdf-8e52-b65fb61980d5)
![image](https://github.com/user-attachments/assets/3e853e1f-a1d2-4171-9705-35610913b70d)

Maintenant une fois cela fait, on va paramétrer l'utilisation de SPICE pour afficher nos VM plus aisément et une manipulation plus aisée de celles ci. Pour cela on reste dans l'onglet matériel et clique sur affichage affin de sélectionner spice

![image](https://github.com/user-attachments/assets/893fd56d-504b-4f26-80b0-5a2f51c64cae)

affin d'utiliser spice comme affichage sur une VM déja lancée, nous devons aller dans l'onglet console pour ensuite sélectioner spice 

![image](https://github.com/user-attachments/assets/bc44c445-606d-4f57-a141-669129722c71)

cela va ensuite downlauder un document que l'on peut ouvrir pour voir une fenaire windows avec notre VM s'afficher que l'on peut manipuler sans soucis.

![image](https://github.com/user-attachments/assets/0a66d80c-eb14-453e-86f3-b0903bfb601c)

Il nous reste une dernière étape avant de lancer les machine windows. Comme dit précédament nous comptons installer nos Windows par dessus nos machines linux. c'est pourquoi il nous faut prioriser le boot du pc windows à celui linux. pour cela on va dans options > ordre d'amorçage. Et nous priorisons ISO Windows et Virtio.

![image](https://github.com/user-attachments/assets/edb3ad94-2c67-4a76-a3b2-be2f9b55ee47)

Nous voila maintenant prêt à lancer notre Windows. Nous la lançons donc la VM-1 avec Spice.
1. démarrer la machine Windows : choisir la langue  

![image](https://github.com/user-attachments/assets/cf2593ab-863b-4e95-ae20-d12e8c1d2244)

si vous avez un probleme de décalage de souris avec SPICE, voici comment régler cela grâce aux explication de Brice : [Troubleshooting SPICE](https://github.com/IchikyOtsu/Administration-ReseauxIII/wiki/Labo-3-:-Active-Directory#affichage-spice)

2. Installation Windows
![image](https://github.com/user-attachments/assets/ede5165e-6deb-4f2a-a8a6-933e9805672d)
![image](https://github.com/user-attachments/assets/07a81b74-50ed-49f6-8896-7115394d89dd)

3. type d'instalation: custom Install
![image](https://github.com/user-attachments/assets/03ff5411-bb0c-49e0-95c6-c7224185cbd6)

4. Utiliser les drivers virtio (on utilise non reconu par windows ce que fait que nous devons install virtio. nous pouvons l'avoir en cliquant sur Load Driver (car Virtio se trouve sur un CD/DVD que nous avons connecter à la VM) et nous sélectionnons la version 2k22 des drivers Virtio.
![image](https://github.com/user-attachments/assets/933e6b9e-11c2-4d5c-ac2d-9179ada58bb7)
![image](https://github.com/user-attachments/assets/ffec5650-ec19-4b4b-9ef6-05b1101b291d)

5. on sélection le disque de 40Go que l'on vient de créer : 

![image](https://github.com/user-attachments/assets/3b0dca95-bc58-4108-bc4f-095f6ff0c987)


6. MDP administrateur : Nous pouvons donc paramètrer le mots de passe administrateur de la machine
![image](https://github.com/user-attachments/assets/9d006d14-2c1c-4c19-b35b-ec5b5256bca0)


Nous voila maintenant avec une machine avec les paramètres minimum affin qu'elle vive :) Vous pouvez donc faire la même manipulation pour la VM client de windows.


## Connection à internet et initialisation des driver Virtio

### Instalation des drivers Virtio

Affin d'installer Virtio, pour rappel, nous l'avons connecter à la VM par un CD/DVD. Cela veut nous dire que nous pouvons retrouver le diver dans un disque connecter au PC. Dans notre càs, il sera dans le disque D: de la machine. Nous allons donc pouvoir l'exécuter le programme affin de metre à jours le driver et valider les pilotes au préalable installer.

![image](https://github.com/user-attachments/assets/609e4da8-9529-4749-bc37-55d6c464e69a)
Lors de l'installation vous pouvez garder les paramètre par défaut du programme.

### Connection à internet

Nous allons pouvoir maintenant connecter notre machine à internet. Pour ce faire nous allons utiliser le contrôle panel > network and internet > Network and sharing Center affin de cliquer sur Ethernet pour le parametrer

![image](https://github.com/user-attachments/assets/697a9bfa-d196-4880-8cdd-6d52678df302)

Ici nous allons dans Properties > Internet Protocol Verson 4 (TCP/IPV4) et nous pouvons y sélectioner IP statique affin d'y encoder l'IP statique décider dans le schéma en haut du WIKI TP3 : 
- IP : 10.44.1.10
- Mask : 255.255.255.0
- Default Gateway 10.44.1.1

![image](https://github.com/user-attachments/assets/04a91136-b3a7-41f7-9994-e8cf93621818)

# Configuration du domaine 

Guide pour aider à installer/configurer le tout : [guide](https://www.easeus.com/todo-backup-guide/how-to-install-active-directory-on-windows-server-2022.html)

## Initialisation des Rôles

Nous allons devoir créer les rôles des serveurs pour cela aller dans Serveur Manager > Dashboard > add roles and features et suivre les étapes :

![image](https://github.com/user-attachments/assets/8c27e2ea-0db5-46cc-b281-942a2cbb7ee4)
![image](https://github.com/user-attachments/assets/739b4b87-c753-47e6-853a-e10649b9d52c)
![image](https://github.com/user-attachments/assets/f968a8c0-c3ee-4dd4-bf44-70006019762f)
![image](https://github.com/user-attachments/assets/bde07557-b0a1-4554-98fc-237c0373c77a)
![image](https://github.com/user-attachments/assets/c3de2a10-f620-430a-ad71-3975a2a8c3a2)
![image](https://github.com/user-attachments/assets/efb6b906-99cc-4570-a06f-988d64be111d)
![image](https://github.com/user-attachments/assets/5bd7f61d-e885-478b-a5e6-d4909e388e58)
![image](https://github.com/user-attachments/assets/1241f2fa-b505-4899-80d8-4b7447f6ce9d)
![image](https://github.com/user-attachments/assets/c3947551-54e6-4a4c-88e3-b1b861d9c37f)

## Promouvoir le serveur en Contrôleur de domaine

Nous allons pouvoir maintenant promouvoir le serveur en tant que Domaine contrôleur dans l'onglet Manage

![image](https://github.com/user-attachments/assets/0e8f88b0-a09b-4ef9-b139-7409d4078587)

## Ajouter une nouvelle forret

Une nouvelle fenêtre intitulée "Active Directory Domain Services Configuration Wizard" apparaîtra. On pourra ensuite créer une nouvelle forret avec son MDP et préferéence

![image](https://github.com/user-attachments/assets/30e0e272-6658-4348-b6d1-4619e24c1dc1)
![image](https://github.com/user-attachments/assets/c0dc73e7-a5a3-4975-97a9-f8d9c5ef9cba)
![image](https://github.com/user-attachments/assets/540c9661-5b89-46b9-8a31-e76d62308c13)

## configuration du DNS


# _**PL c'est pour toi ici**_

## configuration du DHCP

Nous allons maintenant pouvoir configurer le DHCP du la foret affin qu'il distribue les adresse IPV4 dynamiquement au clients. Pour cela on va ouvrir le DHCP manager 👍 

![image](https://github.com/user-attachments/assets/2608cfb2-c4ed-4aef-97dd-99b3355f1b79)

Une fois dans l'onglet DHCP manager, nous allons créer 2 scoupe, un pour chaque VLAN 441 et 442, affin de couvrir les 2 réseaux : 
- Scope pour VLAN 441 : Plage d’adresses de 10.44.1.50 à 10.44.1.100.
- Scope pour VLAN 442 : Plage d’adresses de 10.44.2.50 à 10.44.2.100.

Pour se faire nous allons faire click droit sur IPv4 > new scope

![image](https://github.com/user-attachments/assets/1659ef1d-495f-4337-9b11-5c3fdd9c5f23)

Ensuite nous le nommerons, et y paramétrons nos range IP du scope.

![image](https://github.com/user-attachments/assets/9f9cfb00-20a4-4689-bca7-a33ef213d9a0)
![image](https://github.com/user-attachments/assets/297f42e7-b0eb-4572-9576-53057d0e0d68)

Nous n'avons pas besoin d'exclure IP donc on passe à la suite.
![image](https://github.com/user-attachments/assets/9559ea92-d3b6-4dcf-ac58-f0348996cfa9)

Et nous pouvons y rajouter un timing max avant que le pc redemande une nouvelle adresse IP.
![image](https://github.com/user-attachments/assets/abdfc5d0-a394-4235-a496-4187a20ab05f)

Nous pouvons ensuite y configurer la passerelle par défaut : 10.44.1.1 
 
![image](https://github.com/user-attachments/assets/3cfa197c-58d8-45b0-9019-9bb2db575674)
![image](https://github.com/user-attachments/assets/613ae3c8-7193-4a4e-9823-c96a41acc25b)

Ensuite le DNS (votre Domain serveur qui joue le rôle de DNS): 10.44.1.10

![image](https://github.com/user-attachments/assets/e7c77e1a-f13b-45ee-ade9-96e7d97bb633)

Une fois les deux scope fait, il ne reste plus qu'a les activer

## Configuration des OU, GPO et des utilisateurs

Affin de manager tout cela il faudra se rendre dans l'interface "Active Directory Users and computers" que l'on peut retrouver dans tools.

![image](https://github.com/user-attachments/assets/ec13a46a-1302-4d4d-aff8-034106e8c331)


### Création des OU

Avant de créer nos OU, nous allons les organiser dans différents fichiers : groupes, utilisatuers et ordinateur. Pour ce faire, vous faites un clic droit sur votre domaine > New > Organizational Unit et créer les 3 groupes.

![image](https://github.com/user-attachments/assets/20c401e7-6fc8-41b4-a9dd-2df9bf211dd5)
![image](https://github.com/user-attachments/assets/afc70fc3-25c5-40e4-b58f-52b9afe851ef)


1) **création des Groupes**

Nous voila maintenant prêt à créer des groupe pour nos utilisateurs du domaine group44.lab. Pour ce faire nous allons aller dans  group44.lab > groupes > new > group

![image](https://github.com/user-attachments/assets/f4d4d237-b74c-4cb8-86d7-2500f8c58b44)

Nous pouvons donc créer notre groupe Students.

![image](https://github.com/user-attachments/assets/3c4aa502-a5a0-4ed2-a94a-c5c55fa321f1)

2) **Création des utilisateurs**

Nous voila maintenant prêt à créer des utilisateurs. Pour ce faire nous allons aller dans  group44.lab > utilisatuers > new > user

![image](https://github.com/user-attachments/assets/0c7aa0e4-a8d3-4143-9965-2558e3ff0671)



3) **Ajout des utilisateurs dans les groupes**

Affin d'ajouter nos utilisateurs dans un groupe créer précédâment, nous devons faire un click droit sur  le groupe students > Proprieties > onglet membre > add

![image](https://github.com/user-attachments/assets/10e6f933-1583-4f5d-a4a1-e137a4f59e18)


### Configuration des GPO

Nous allons maintenant pouvoir configurer nos GPO. Def : "Un GPO (Group Policy Object) est un ensemble de règles de configuration appliquées dans un environnement Windows Active Directory pour gérer les paramètres des utilisateurs et des ordinateurs. Il permet de centraliser la gestion de la sécurité, des restrictions et des configurations au sein d’un réseau." By chatGPT

Pour ce faire, nous avons décider de créer un groupe de regle GPO pour chaque regle affin d'avoir la maine mise sur ceux ci et appliquer la même regle à différents groupes avec facilité.

Ici le TP nous demande de regler une regle pour le NTP (serveur de temps), un systheme de politique de gestion des mots de passe et autoriser la RDP pour les étudiants.

Allors pour ce faire, nous allons créer dans un premier temps un nouveau GPO. Nous pouvons faire cela dans Group policy management > forest: group44.lab > domain > group44.lab et click droit sur groupe policy object > new

![image](https://github.com/user-attachments/assets/a457d7e2-d3a4-4ea4-affc-26abe2cd98c3)
![image](https://github.com/user-attachments/assets/fcd47a19-a355-40da-ab76-b95ef846f462)

Une fois créer nous pouvons l'éditer.

![image](https://github.com/user-attachments/assets/ef07e823-cea5-4823-9260-4978d52fb119)

Et ajouter les règles que nous voulons 

![image](https://github.com/user-attachments/assets/d4804ff1-8a8d-40b1-8a1f-874f24a25d53)

EnU fois notre GPO créer et édité, nous allons l'associer à un groupe : 

![image](https://github.com/user-attachments/assets/c7e0e715-3ea2-428f-977c-c31fa7805153)


# Configurer la machine routeur linux pour laisser passer le DHCP

Pour permettre au DHCP (de VM-1) de fonctionner entre les VLANs, il faut entre une petite commmande affin de les requêtes DHCP (broadcast) vers le serveur DHCP (ex. : 10.44.1.10) :

`apt install isc-dhcp-relay`


# Configuration de la machine client

Une la configuration du matériel et la machine Windows initialisé, nous pouvons nous connecter à la foret créer précédemment. pour cela il faut aller changer le domaine  de la machine affin d'avoir accès aux utiliseurs créer sur ce domaine.

Affin de changer le domaine il faut aller dans :  Control Panel > System and Security > System > Advanced System Settings.

![image](https://github.com/user-attachments/assets/3f77cf5f-5aa7-476f-a811-a63e7f938afe)

Une fois cela fait on peut enfin se connecter avec les users créer dans le domaine 

nous pouvons vérifier la connectivité avec `ipconfig` : 

![image](https://github.com/user-attachments/assets/912fb3f1-6c34-4435-b098-4afc4af9ca71)

Et en effet nous somme bel et bien sur l'utilisateur ga.carbonnelle créer du domaine grouop44.lab avec une bonne IP distribuer par le DHCP

Nous pouvons aussi voir le le pc est connecter à internet sans erreurs :
![image](https://github.com/user-attachments/assets/84e1a93b-e0fb-4783-b699-4d5ba5fa0640)



# Questions théorique