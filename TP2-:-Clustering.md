Le TP à été fait ensemble par Aloïs, Pierre-louis et Gaëtan

# Configuration d'un Cluster Proxmox avec SAN - Cluster 44

Ce laboratoire guide la création d'un cluster Proxmox avec deux hyperviseurs, permettant la haute disponibilité, la répartition de charge, et incluant un stockage partagé via un SAN.

---

## 1. Prérequis

### 1) Machines virtuelles
Lors de ce TP, vous allez réutiliser au moins deux machines virtuelles créées lors du laboratoire précédent. Ces machines serviront à tester et valider les configurations et fonctionnalités mises en place sur le nouvel environnement Proxmox.

### 2) Second Proxmox
Ajoutez un second hyperviseur Proxmox à votre infrastructure. Celui-ci doit avoir une configuration identique à celle réalisée dans le TP1.

### 3) Configuration des Repositories
L’objectif ici est de configurer les dépôts de mise à jour pour garantir que votre installation Proxmox utilise les bonnes sources pour Debian et Proxmox.
1. **Connexion à chaque Proxmox en CLI**.
Connectez-vous en SSH à chaque serveur Proxmox en utilisant un client SSH
2. **Modification des sources de mise à jour** :
   - Supprimez tout contenu des fichiers présents dans le répertoire `/etc/apt/sources.list.d/*` Cette action est essentielle pour éviter les conflits entre différents dépôts.
   - Remplacez le contenu de `/etc/apt/sources.list` avec les lignes suivantes :

      ```plaintext
      deb http://ftp.debian.org/debian bookworm main contrib
      deb http://ftp.debian.org/debian bookworm-updates main contrib
      deb http://download.proxmox.com/debian/pve bookworm pve-no-subscription
      deb http://security.debian.org/debian-security bookworm-security main contrib
      ```

3. **Mise à jour des paquets** :
   ```bash
   apt update


## 2. Préparation du Réseau

### Connexion au GUI des deux Proxmox.

### Création de Bridges

- **Bridge SAN** :  
  - IPs : `10.250.4.44` et `10.250.4.244`
  - Interface : liée à l'interface SAN
  - MTU : réglée à 9000 pour le transfert optimisé de données volumineuses


![image](https://github.com/user-attachments/assets/49c96010-529e-402f-bb45-c92f41e127bf)

Pour trouver l'interface correspondant au bon réseau, il faut regarder dans l'onglet "Hardware" des hyperviseurs de hyp-01.lssystem.be et comparer les adresses MAC


![image](https://github.com/user-attachments/assets/2617e941-f8d6-4cdc-8569-e2526720941a)


- **Bridge Migration** :  
  - IPs : `10.250.44.44` et `10.250.44.244`
  - Interface : liée à l'interface de migration


![image](https://github.com/user-attachments/assets/d75724fb-3cd0-498c-b08c-2ab00bd5503c)


- **Bridge LAN** :  
  - Pas d'IP attribuée
  - Activation des VLANs pour la communication inter-VM


![image](https://github.com/user-attachments/assets/41f979a6-26f2-4217-adc2-636262041113)

Après avoir appliqué la configuration sur toutes les machines, voici à quoi devrait ressembler la configuration.


![image](https://github.com/user-attachments/assets/0ea46256-e4e6-4fdd-a6ed-6d377084883d)


**Application des configurations** sur chaque Proxmox.

---

## 3. Création du Cluster

1. **Créer un cluster sur le premier hyperviseur** :
   - Naviguer vers **Datacenter > Cluster > Create Cluster**.
   - Nommer le cluster : `cluster-44`.
   - Sélectionner le bridge de migration pour l’adhésion.

![image](https://github.com/user-attachments/assets/02f5c1d4-3e9e-4836-b29d-1624e445e40b)


![382616843-843837cd-91dd-4efc-84e6-c0322bd6d117](https://github.com/user-attachments/assets/b74bafea-0deb-453e-8bb2-224f0a9065fa)



2. **Ajouter le deuxième hyperviseur** :
   - Sur le premier hyperviseur, aller dans **Datacenter > Cluster > Join Information** pour récupérer les informations.

![image](https://github.com/user-attachments/assets/82402892-15fd-490b-911d-8f639c86edaa)

   - Sur le deuxième hyperviseur, accéder à **Datacenter > Cluster > Join Cluster** et entrer les informations pour rejoindre le cluster.

![image](https://github.com/user-attachments/assets/badecae5-7055-45b8-ad7a-f5281ca72bf6)


3. **Configurer le réseau de migration** :
   - Aller dans **Datacenter > Options > Migration Settings** pour spécifier le réseau de migration.

![image](https://github.com/user-attachments/assets/52813993-5242-4fe4-abf2-46fe14c6d771)


---

## 4. Configuration du SAN
Vous allez maintenant configurer les espaces de stockage qui seront partagés entre vos hyperviseurs.

1. **Créer un espace iSCSI** :
   - Accéder à **Datacenter > Storage > Add > iSCSI**.

![image](https://github.com/user-attachments/assets/29472dc4-7c08-42b0-922c-b521d4ba4489)

   - Paramètres :
     - **Portail** : `10.250.4.1`
     - **Nodes** : `All`
     - Sélectionner la target du groupe.


![image](https://github.com/user-attachments/assets/9148b50f-74b7-4df3-b09e-4e8f6b4de911)


2. **Ajouter un volume LVM** :
   - Accéder à **Datacenter > Storage > Add > LVM**.
   - Paramètres :
     - **Disque de base** : iSCSI
     - Sélectionner le volume de base du groupe
     - Activer l’option **shared** et définir **Nodes** à `All`.


![image](https://github.com/user-attachments/assets/7f4fffc0-30a7-46eb-8ede-12e55ae36f18)


![image](https://github.com/user-attachments/assets/b9ccca0d-de8c-49d7-a031-024784f6f629)



---

## 5. Validation

1. **Vérification de la connectivité** :
   - Effectuer des tests de `ping` ou `traceroute` entre les machines pour confirmer la connectivité.

![image](https://github.com/user-attachments/assets/76131094-2223-43a8-b7b2-7b7b8313e9ca)


2. **Migration d'une VM** :
   - Vérifier que les interfaces réseau de `VM1`, `VM2`, et les deux interfaces du routeur `VM0` sont sur le bridge LAN.
   - Pour migrer une VM :
     - Clic droit sur la VM > **Migrer**
     - Sélectionner le nœud cible et le stockage LVM.


![image](https://github.com/user-attachments/assets/c4efe7c8-d125-4768-894b-50a19ef2ef08)

![image](https://github.com/user-attachments/assets/c1bca9df-3c54-4cf0-8e6b-c40736731365)



3. **Résolution des erreurs possibles** :
   - **Erreur "Can't migrate VM with local CD/DVD"** : désactiver le lecteur CD/DVD dans l’onglet **Hardware** de la VM.
   - **Erreur "vmbr1" ou "vmbr2" introuvable** : vérifier que les interfaces sont bien redirigées vers le réseau LAN.

![image](https://github.com/user-attachments/assets/b67cef73-60d7-46e4-853a-645f693266b9)

![image](https://github.com/user-attachments/assets/da27b6ac-9bfa-4f0c-b583-41df122d207f)

Voici un résultat sans erreur. 

![image](https://github.com/user-attachments/assets/f61ade56-82fb-461e-a137-046187cd4989)


---

## 6. Explication du MTU 9000 pour le SAN

Utiliser un MTU de 9000 octets (Jumbo Frames) dans le réseau SAN permet :

- **Amélioration de la performance** : moins de paquets sont nécessaires pour transférer des données volumineuses, ce qui réduit la surcharge réseau.
- **Réduction de la latence** : moins de traitement est requis, ce qui réduit la latence globale.
- **Optimisation de la bande passante** : chaque paquet transporte plus de données, ce qui est essentiel pour les transferts de stockage.