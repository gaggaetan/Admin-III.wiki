
Le TP a été réalisé ensemble par **Aloïs, Pierre-Louis et Gaëtan**.

---

# Objectif du laboratoire

Dans ce laboratoire, nous allons mettre en place un **Active Directory**. Celui-ci est un service de gestion centralisée développé par Microsoft, utilisé pour authentifier et autoriser les utilisateurs ainsi que les ressources (ordinateurs, imprimantes, etc.) dans un réseau. Il stocke des informations sur les objets du réseau et permet de gérer les accès et les permissions de manière sécurisée et organisée.

Durant ce laboratoire, afin de le mettre en œuvre, nous devrons mettre en place deux **Windows Server 2022** :  
- Un jouera le rôle de serveur.  
- L'autre jouera le rôle de client.  

Les deux seront connectés à un routeur (Debian Linux), séparés par des VLANs.

![image](https://github.com/user-attachments/assets/f7b0d85a-5830-4217-bfc9-322bbc4665cc)

---

# Initialisation

## Attribution des nouveaux VLANs

Avant de démarrer le laboratoire, nous devons configurer les connexions entre les différentes machines à travers deux VLANs qui communiqueront via le routeur VM-3 (machine Linux). Dans le cadre de ce labo, notre groupe a accès aux VLANs **440 à 449**. 

Pour appliquer ces changements :  
1. Accédez aux paramètres réseau des trois machines virtuelles (VM).  
2. Modifiez leur connexion réseau en passant du réseau `LAN` au réseau `LAN` avec un VLAN spécifique. Cela se configure via **VM > Matériel > Carte réseau**.

![image](https://github.com/user-attachments/assets/e4103888-6c33-472f-a7f1-8082bead2632)

👉 **Attention** : Référez-vous à l’image ci-dessus pour savoir quel VLAN attribuer à chaque VM.

Ensuite, accédez à **VM-3** pour modifier son fichier de configuration réseau (`/etc/network/interfaces`) afin d’y définir les nouvelles adresses IP.

![image](https://github.com/user-attachments/assets/e3fadbc7-0e5a-4ea9-b407-252c6627b4eb)

---

## Libérer l’espace de stockage ZFS

Lors du laboratoire précédent, nous avons migré nos machines virtuelles d’un stockage personnel (**ZFS**) vers un stockage partagé entre les deux hyperviseurs.  
Nous pouvons donc supprimer le stockage ZFS (après avoir vérifié que toutes les machines ont bien été migrées). Sinon, vous devrez les réinitialiser.

Pour supprimer ZFS :  
1. Rendez-vous dans **Proxmox > hyp-stu-232**.  
2. Faites un **clic droit** sur le stockage ZFS, puis cliquez sur **Supprimer**.

![image](https://github.com/user-attachments/assets/5b3dba8f-ecdf-4f1c-b0b7-59583f54d1d9)
![image](https://github.com/user-attachments/assets/bec21f87-864b-48b2-b478-3dabc793517e)

---

## Création de l’espace de stockage "Directory"

Un système **Directory** est un type de stockage simple qui utilise un répertoire sur un disque pour stocker des fichiers, comme des disques virtuels, des images ISO ou des sauvegardes.  

### Avantages :
- Facile à configurer et à gérer.  
- Flexible : compatible avec divers types de fichiers.  
- Idéal pour des besoins variés comme le stockage d’ISOs ou de disques virtuels.  

### Limites :
- Performances inférieures à des systèmes comme ZFS.  
- Moins de fonctionnalités avancées (pas de snapshots natifs, compression, etc.).  

Dans notre environnement virtualisé, il sera utilisé pour fournir un espace de stockage accessible et extensible, particulièrement utile pour des systèmes comme Windows, qui demande beaucoup de place.

Pour créer un espace Directory :  
1. Accédez à **Datacenter > Stockage > Ajouter > Directory**.  
2. Donnez-lui un nom, par exemple **D244**.  

![image](https://github.com/user-attachments/assets/871e079d-2b49-4186-89df-8a166560d9db)
![image](https://github.com/user-attachments/assets/c235406e-7110-478e-a7da-e8144433e2ce)

---

## Installation de Windows Server 2022 sur Proxmox

### Installation des ISOs

Nous sommes prêts à installer **Windows Server 2022**.  
Commencez par ajouter l’image ISO de Windows Server dans le stockage créé précédemment (**D244**) :  
- **Lien ISO** : [Télécharger ici](https://go.microsoft.com/fwlink/p/?LinkID=2195280&clcid=0x409&culture=en-us&country=US)  
  (Si ce lien ne fonctionne pas, accédez à [cette page](https://info.microsoft.com/ww-landing-windows-server2022.html) et remplissez le formulaire.)

Ajoutez également l’ISO **Virtio** au disque **D244** :  
- **Lien ISO** : [Virtio ISO](https://fedorapeople.org/groups/virt/virtio-win/direct-downloads/stable-virtio/virtio-win.iso)  

**Virtio** est une interface de virtualisation standard qui améliore les performances des périphériques virtuels tels que les disques durs, cartes réseau, etc. Elle est spécifique aux environnements virtualisés.

Pour télécharger ces ISOs sur **Proxmox** :  
1. Accédez à **D244 > Image ISO > Télécharger depuis URL**.  
2. Ajoutez les liens des ISOs.

![image](https://github.com/user-attachments/assets/c1aa1c20-f99d-4377-9345-cbc29abbf57d)
![image](https://github.com/user-attachments/assets/c63b39eb-7066-4753-8ed2-a6c607c50260)
![image](https://github.com/user-attachments/assets/140cc9f2-f8f6-49de-a7c2-94ff4dbdd953)

### Création des machines virtuelles Windows

Dans notre groupe, nous avons décidé de réutiliser **VM-1** et **VM-2** (précédemment configurées avec Debian) pour installer Windows Server. Pour cela :  
1. Connectez un lecteur **CD/DVD** à chaque machine avec les ISOs Windows et Virtio.  
   ![image](https://github.com/user-attachments/assets/c316300f-e5d9-44ee-bf61-905ad0d43649)

2. Allouez un espace disque supplémentaire de **40 Go** à chaque VM pour accueillir Windows.  
   ![image](https://github.com/user-attachments/assets/8e0ad7ce-6521-4bdf-8e52-b65fb61980d5)

3. Configurez **SPICE** comme méthode d’affichage pour une meilleure manipulation des VM :  
   Accédez à **Matériel > Affichage > SPICE**.

4. Priorisez le **boot** des ISOs Windows et Virtio via **Options > Ordre d’amorçage**.  
   ![image](https://github.com/user-attachments/assets/edb3ad94-2c67-4a76-a3b2-be2f9b55ee47)

Une fois prêts, démarrez la machine avec **SPICE** et suivez les étapes d’installation.  

👉 **Remarque** : Si vous rencontrez des décalages de souris sous SPICE, consultez ce guide : [Troubleshooting SPICE](https://github.com/IchikyOtsu/Administration-ReseauxIII/wiki/Labo-3-:-Active-Directory#affichage-spice).  






## 2. Installation Windows
![image](https://github.com/user-attachments/assets/ede5165e-6deb-4f2a-a8a6-933e9805672d)
![image](https://github.com/user-attachments/assets/07a81b74-50ed-49f6-8896-7115394d89dd)

## 3. Type d'installation: Custom Install
![image](https://github.com/user-attachments/assets/03ff5411-bb0c-49e0-95c6-c7224185cbd6)

## 4. Utiliser les drivers Virtio
(Windows ne reconnait pas les drivers par défaut, ce qui nécessite l'installation de **Virtio**. Nous pouvons le faire en cliquant sur **Load Driver** (car Virtio se trouve sur un CD/DVD que nous avons connecté à la VM). Sélectionnez la version 2k22 des drivers Virtio.)
![image](https://github.com/user-attachments/assets/933e6b9e-11c2-4d5c-ac2d-9179ada58bb7)
![image](https://github.com/user-attachments/assets/ffec5650-ec19-4b4b-9ef6-05b1101b291d)

## 5. Sélectionner le disque de 40 Go que l'on vient de créer : 
![image](https://github.com/user-attachments/assets/3b0dca95-bc58-4108-bc4f-095f6ff0c987)

## 6. Mot de passe administrateur
Vous pouvez paramétrer le mot de passe administrateur de la machine.
![image](https://github.com/user-attachments/assets/9d006d14-2c1c-4c19-b35b-ec5b5256bca0)

Nous voilà maintenant avec une machine configurée avec les paramètres minimum pour qu'elle fonctionne :) Vous pouvez donc répéter la même manipulation pour la VM cliente de Windows.

---

## Connexion à internet et initialisation des drivers Virtio

### Installation des drivers Virtio

Pour installer **Virtio**, rappelons que nous l'avons connecté à la VM via un CD/DVD. Cela signifie que nous pouvons retrouver le driver dans un disque connecté au PC. Dans notre cas, il sera sur le disque **D:** de la machine. Nous allons donc pouvoir exécuter le programme afin de mettre à jour le driver et valider les pilotes déjà installés.

![image](https://github.com/user-attachments/assets/609e4da8-9529-4749-bc37-55d6c464e69a)
Lors de l'installation, vous pouvez garder les paramètres par défaut du programme.

### Connexion à internet

Nous allons maintenant connecter notre machine à internet. Pour ce faire, allez dans **Control Panel > Network and Internet > Network and Sharing Center**, puis cliquez sur **Ethernet** pour le paramétrer.

![image](https://github.com/user-attachments/assets/697a9bfa-d196-4880-8cdd-6d52678df302)

Ici, allez dans **Properties > Internet Protocol Version 4 (TCP/IPV4)** et sélectionnez **IP statique** afin d'y encoder l'IP statique décidée dans le schéma ci-dessus du WIKI TP3 :
- **IP** : 10.44.1.10
- **Mask** : 255.255.255.0
- **Default Gateway** : 10.44.1.1

![image](https://github.com/user-attachments/assets/04a91136-b3a7-41f7-9994-e8cf93621818)

---

## Configuration du domaine

**Guide pour aider à installer/configurer le tout :** [guide](https://www.easeus.com/todo-backup-guide/how-to-install-active-directory-on-windows-server-2022.html)

### Initialisation des Rôles

Nous allons devoir créer les rôles des serveurs. Pour cela, allez dans **Server Manager > Dashboard > Add Roles and Features** et suivez les étapes :

![image](https://github.com/user-attachments/assets/8c27e2ea-0db5-46cc-b281-942a2cbb7ee4)
![image](https://github.com/user-attachments/assets/739b4b87-c753-47e6-853a-e10649b9d52c)
![image](https://github.com/user-attachments/assets/f968a8c0-c3ee-4dd4-bf44-70006019762f)
![image](https://github.com/user-attachments/assets/bde07557-b0a1-4554-98fc-237c0373c77a)
![image](https://github.com/user-attachments/assets/c3de2a10-f620-430a-ad71-3975a2a8c3a2)
![image](https://github.com/user-attachments/assets/efb6b906-99cc-4570-a06f-988d64be111d)
![image](https://github.com/user-attachments/assets/5bd7f61d-e885-478b-a5e6-d4909e388e58)
![image](https://github.com/user-attachments/assets/1241f2fa-b505-4899-80d8-4b7447f6ce9d)
![image](https://github.com/user-attachments/assets/c3947551-54e6-4a4c-88e3-b1b861d9c37f)

### Promouvoir le serveur en Contrôleur de domaine

Nous allons maintenant promouvoir le serveur en tant que **Contrôleur de domaine** dans l'onglet **Manage**.

![image](https://github.com/user-attachments/assets/0e8f88b0-a09b-4ef9-b139-7409d4078587)

### Ajouter une nouvelle forêt

Une fenêtre intitulée **Active Directory Domain Services Configuration Wizard** apparaîtra. Vous pourrez ensuite créer une nouvelle forêt avec son mot de passe et préférences.

![image](https://github.com/user-attachments/assets/30e0e272-6658-4348-b6d1-4619e24c1dc1)
![image](https://github.com/user-attachments/assets/c0dc73e7-a5a3-4975-97a9-f8d9c5ef9cba)
![image](https://github.com/user-attachments/assets/540c9661-5b89-46b9-8a31-e76d62308c13)

## Configuration du DNS

Il est possible d'ajouter une nouvelle zone (Forward ou Reverse) ainsi que créer des enregistrements PTR depuis l'interface graphique de l'AD ou bien à l'aide de lignes de commandes. À cette étape-ci nous n'en avons pas encore eu l’utilité.

## Configuration du DHCP

Nous allons maintenant configurer le **DHCP** de la forêt afin qu'il distribue les adresses **IPv4** dynamiquement aux clients. Pour cela, ouvrez le **DHCP Manager** 👍 

![image](https://github.com/user-attachments/assets/2608cfb2-c4ed-4aef-97dd-99b3355f1b79)

Une fois dans l'onglet **DHCP Manager**, nous allons créer 2 scopes, un pour chaque VLAN (441 et 442), afin de couvrir les 2 réseaux :
- **Scope pour VLAN 441** : Plage d’adresses de 10.44.1.50 à 10.44.1.100.
- **Scope pour VLAN 442** : Plage d’adresses de 10.44.2.50 à 10.44.2.100.

Pour ce faire, faites un clic droit sur **IPv4 > New Scope**.

![image](https://github.com/user-attachments/assets/1659ef1d-495f-4337-9b11-5c3fdd9c5f23)

Ensuite, donnez un nom et paramétrez la plage IP du scope.

![image](https://github.com/user-attachments/assets/9f9cfb00-20a4-4689-bca7-a33ef213d9a0)
![image](https://github.com/user-attachments/assets/297f42e7-b0eb-4572-9576-53057d0e0d68)

Nous n'avons pas besoin d'exclure d'IP, donc nous passons à la suite.

![image](https://github.com/user-attachments/assets/9559ea92-d3b6-4dcf-ac58-f0348996cfa9)

Nous pouvons également configurer un délai maximum avant que le PC redemande une nouvelle adresse IP.

![image](https://github.com/user-attachments/assets/abdfc5d0-a394-4235-a496-4187a20ab05f)

Nous pouvons ensuite ajouter la passerelle par défaut : 10.44.1.1.

![image](https://github.com/user-attachments/assets/3cfa197c-58d8-45b0-9019-9bb2db575674)
![image](https://github.com/user-attachments/assets/613ae3c8-7193-4a4e-9823-c96a41acc25b)

Ensuite, le **DNS** (votre serveur de domaine jouant le rôle de DNS) : 10.44.1.10.

![image](https://github.com/user-attachments/assets/081f1e7d-31cc-406f-b6e2-f65fba7fd3e3)

Une fois l'étape terminée, vous pourrez voir le scope avec les configurations que vous avez paramétrées.




## Configuration des OU, GPO et des utilisateurs

Afin de gérer tout cela, il faudra se rendre dans l'interface **"Active Directory Users and Computers"** que l'on peut retrouver dans **Tools**.

![image](https://github.com/user-attachments/assets/ec13a46a-1302-4d4d-aff8-034106e8c331)

### Création des OU

Avant de créer nos **OU**, nous allons les organiser dans différents fichiers : **groupes**, **utilisateurs** et **ordinateurs**. Pour ce faire, faites un clic droit sur votre domaine > **New** > **Organizational Unit** et créez les 3 groupes.

![image](https://github.com/user-attachments/assets/20c401e7-6fc8-41b4-a9dd-2df9bf211dd5)
![image](https://github.com/user-attachments/assets/afc70fc3-25c5-40e4-b58f-52b9afe851ef)

1) **Création des Groupes**

Nous voilà maintenant prêts à créer des groupes pour nos utilisateurs du domaine **group44.lab**. Pour ce faire, allez dans **group44.lab > groupes > new > group**.

![image](https://github.com/user-attachments/assets/f4d4d237-b74c-4cb8-86d7-2500f8c58b44)

Nous pouvons ainsi créer notre groupe **Students**.

![image](https://github.com/user-attachments/assets/3c4aa502-a5a0-4ed2-a94a-c5c55fa321f1)

2) **Création des utilisateurs**

Nous voilà maintenant prêts à créer des utilisateurs. Pour ce faire, allez dans **group44.lab > utilisateurs > new > user**.

![image](https://github.com/user-attachments/assets/0c7aa0e4-a8d3-4143-9965-2558e3ff0671)

3) **Ajout des utilisateurs dans les groupes**

Afin d'ajouter nos utilisateurs dans un groupe créé précédemment, faites un clic droit sur le groupe **Students** > **Properties** > onglet **Members** > **Add**.

![image](https://github.com/user-attachments/assets/10e6f933-1583-4f5d-a4a1-e137a4f59e18)

### Configuration des GPO

Nous allons maintenant pouvoir configurer nos **GPO**. 

**Définition** : *Un GPO (Group Policy Object) est un ensemble de règles de configuration appliquées dans un environnement Windows Active Directory pour gérer les paramètres des utilisateurs et des ordinateurs. Il permet de centraliser la gestion de la sécurité, des restrictions et des configurations au sein d’un réseau.* – *By ChatGPT*

Pour ce faire, nous avons décidé de créer un groupe de règles GPO pour chaque règle, afin d'avoir la main mise sur celles-ci et appliquer la même règle à différents groupes avec facilité.

Ici, le TP nous demande de régler une règle pour le **NTP** (serveur de temps), un système de politique de gestion des mots de passe et d'autoriser la **RDP** pour les étudiants.

Alors, pour cela, nous allons créer dans un premier temps un nouveau **GPO**. Nous pouvons faire cela dans **Group Policy Management > forest: group44.lab > domain > group44.lab**, puis faites un clic droit sur **Group Policy Object** > **New**.

![image](https://github.com/user-attachments/assets/a457d7e2-d3a4-4ea4-affc-26abe2cd98c3)
![image](https://github.com/user-attachments/assets/fcd47a19-a355-40da-ab76-b95ef846f462)

Une fois créé, nous pouvons l'éditer.

![image](https://github.com/user-attachments/assets/ef07e823-cea5-4823-9260-4978d52fb119)

Et ajouter les règles que nous souhaitons.

![image](https://github.com/user-attachments/assets/d4804ff1-8a8d-40b1-8a1f-874f24a25d53)

Une fois notre **GPO** créé et édité, nous allons l'associer à un groupe :

![image](https://github.com/user-attachments/assets/c7e0e715-3ea2-428f-977c-c31fa7805153)

# Configurer la machine routeur Linux pour laisser passer le DHCP

Pour permettre au **DHCP** (de **VM-1**) de fonctionner entre les VLANs, il faut entrer une petite commande afin de rediriger les requêtes **DHCP** (broadcast) vers le serveur **DHCP** (par exemple : **10.44.1.10**) :

```bash
apt install isc-dhcp-relay
```
# Configuration de la machine client

Une fois la configuration du matériel et la machine Windows initialisée, nous pouvons nous connecter à la forêt créée précédemment. Pour cela, il faut changer le domaine de la machine afin d'avoir accès aux utilisateurs créés sur ce domaine.

Afin de changer le domaine, il faut aller dans : **Control Panel > System and Security > System > Advanced System Settings**.

![image](https://github.com/user-attachments/assets/3f77cf5f-5aa7-476f-a811-a63e7f938afe)

Une fois cela fait, vous pouvez enfin vous connecter avec les utilisateurs créés dans le domaine.

Nous pouvons vérifier la connectivité avec `ipconfig` :

![image](https://github.com/user-attachments/assets/912fb3f1-6c34-4435-b098-4afc4af9ca71)

Et en effet, nous sommes bien connectés avec l'utilisateur **ga.carbonnelle** créé dans le domaine **group44.lab**, avec une bonne IP distribuée par le **DHCP**.

Nous pouvons aussi voir que le PC est connecté à Internet sans erreurs :

![image](https://github.com/user-attachments/assets/84e1a93b-e0fb-4783-b699-4d5ba5fa0640)



# Questions théoriques

## 1. À quoi correspond l’acronyme "FSMO"? Expliquez brièvement le concept associé.

L'acronyme **FSMO** signifie **Flexible Single Master Operations**.  
C'est un concept lié à Active Directory (AD) dans les environnements Windows Server. AD utilise un modèle multi-maître, ce qui signifie que plusieurs contrôleurs de domaine peuvent effectuer des mises à jour. Cependant, pour certaines tâches critiques nécessitant une synchronisation unique (comme la gestion des schémas ou des identifiants), AD désigne un seul contrôleur de domaine comme responsable. Ces rôles FSMO sont répartis en cinq catégories :
- **Schema Master** : gère les modifications du schéma AD.
- **Domain Naming Master** : contrôle l'ajout/suppression de domaines dans la forêt AD.
- **RID Master** : attribue des pools d'identificateurs relatifs (RID) aux contrôleurs de domaine pour la création d'objets.
- **PDC Emulator** : émule un contrôleur principal (PDC), essentiel pour la synchronisation des mots de passe et la gestion des politiques de groupe.
- **Infrastructure Master** : maintient les informations de référence inter-domaines.

---

## 2. Qu’est-ce qu’une GPO? À quoi ça sert?

Une **GPO** (Group Policy Object) est un objet de stratégie de groupe dans un environnement Active Directory. C'est un ensemble de règles configurées par un administrateur pour gérer les paramètres des utilisateurs et des ordinateurs dans un domaine.  

Les GPO servent à :
- Appliquer des configurations système (comme les paramètres de sécurité, la redirection de dossiers ou les scripts de connexion).
- Gérer les autorisations utilisateur et l'accès aux ressources.
- Standardiser et automatiser la configuration des postes de travail et des serveurs dans une organisation.  

Les GPO peuvent être appliquées à des sites, des domaines ou des unités organisationnelles (OUs).

---

## 3. Dans les User Groups, quelle est la différence entre un Security Group et un Distribution Group? Quels sont les scopes possibles d’un Security Group et à quoi correspond chaque scope?

### Différence entre **Security Group** et **Distribution Group** :
- **Security Group** : Utilisé pour attribuer des permissions d'accès à des ressources (fichiers, dossiers, imprimantes, etc.) ou pour appliquer des stratégies de groupe (GPO).  
- **Distribution Group** : Conçu pour gérer les listes de distribution d’e-mails. Ces groupes ne peuvent pas être utilisés pour gérer des autorisations.

### Scopes possibles pour un **Security Group** :
1. **Domain Local** :
   - Utilisé pour attribuer des permissions sur des ressources au sein d’un même domaine.
   - Contient des utilisateurs/groupes d'autres domaines si nécessaire.
2. **Global** :
   - Contient uniquement des utilisateurs ou groupes du même domaine.
   - Peut être utilisé dans plusieurs domaines pour accorder des permissions sur des ressources.
3. **Universal** :
   - Contient des utilisateurs/groupes de n'importe quel domaine dans la forêt AD.
   - Idéal pour attribuer des permissions sur des ressources disponibles dans plusieurs domaines.

Chaque scope est choisi en fonction du niveau d'accès requis et de l’étendue des ressources à gérer.


# Correction du texte : 

Affin d'améliorer la lisibilité du texte et éliminer les fautes grammaticales, ce TP à été corriger par ChatGPT voici la conversation : [ici](https://chatgpt.com/share/673e8dfe-dc90-8008-81a1-6ed822e5dfcc) 