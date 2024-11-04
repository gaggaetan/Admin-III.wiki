# Configuration d'un Cluster Proxmox avec SAN - Cluster 44

Ce laboratoire guide la création d'un cluster Proxmox avec deux hyperviseurs, permettant la haute disponibilité, la répartition de charge, et incluant un stockage partagé via un SAN.

---

## 1. Prérequis

### Machines virtuelles
- Utilisez au moins deux VMs du laboratoire précédent.

### Second Proxmox
- Ajoutez un deuxième hyperviseur avec la même installation que celle du laboratoire 1.

### Configuration des Repositories
1. **Connexion à chaque Proxmox en CLI**.
2. **Modification des sources de mise à jour** :
   - Supprimez le contenu de `/etc/apt/sources.list.d/*`.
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
  - IPs : `10.250.1.11` et `10.250.1.211`
  - Interface : liée à l'interface SAN
  - MTU : réglée à 9000 pour le transfert optimisé de données volumineuses

- **Bridge Migration** :  
  - IPs : `10.250.11.11` et `10.250.11.211`
  - Interface : liée à l'interface de migration

- **Bridge LAN** :  
  - Pas d'IP attribuée
  - Activation des VLANs pour la communication inter-VM

**Application des configurations** sur chaque Proxmox.

---

## 3. Création du Cluster

1. **Créer un cluster sur le premier hyperviseur** :
   - Naviguer vers **Datacenter > Cluster > Create Cluster**.
   - Nommer le cluster : `cluster-44`.
   - Sélectionner le bridge de migration pour l’adhésion.

2. **Ajouter le deuxième hyperviseur** :
   - Sur le premier hyperviseur, aller dans **Datacenter > Cluster > Join Information** pour récupérer les informations.
   - Sur le deuxième hyperviseur, accéder à **Datacenter > Cluster > Join Cluster** et entrer les informations pour rejoindre le cluster.

3. **Configurer le réseau de migration** :
   - Aller dans **Datacenter > Options > Migration Settings** pour spécifier le réseau de migration.

---

## 4. Configuration du SAN

1. **Créer un espace iSCSI** :
   - Accéder à **Datacenter > Storage > Add > iSCSI**.
   - Paramètres :
     - **Portail** : `10.250.1.1`
     - **Nodes** : `All`
     - Sélectionner la target du groupe.

2. **Ajouter un volume LVM** :
   - Accéder à **Datacenter > Storage > Add > LVM**.
   - Paramètres :
     - **Disque de base** : iSCSI
     - Sélectionner le volume de base du groupe
     - Activer l’option **shared** et définir **Nodes** à `All`.

---

## 5. Validation

1. **Vérification de la connectivité** :
   - Effectuer des tests de `ping` ou `traceroute` entre les machines pour confirmer la connectivité.

2. **Migration d'une VM** :
   - Vérifier que les interfaces réseau de `VM1`, `VM2`, et les deux interfaces du routeur `VM0` sont sur le bridge LAN.
   - Pour migrer une VM :
     - Clic droit sur la VM > **Migrer**
     - Sélectionner le nœud cible et le stockage LVM.

3. **Résolution des erreurs possibles** :
   - **Erreur "Can't migrate VM with local CD/DVD"** : désactiver le lecteur CD/DVD dans l’onglet **Hardware** de la VM.
   - **Erreur "vmbr1" ou "vmbr2" introuvable** : vérifier que les interfaces sont bien redirigées vers le réseau LAN.

---

## 6. Explication du MTU 9000 pour le SAN

Utiliser un MTU de 9000 octets (Jumbo Frames) dans le réseau SAN permet :

- **Amélioration de la performance** : moins de paquets sont nécessaires pour transférer des données volumineuses, ce qui réduit la surcharge réseau.
- **Réduction de la latence** : moins de traitement est requis, ce qui réduit la latence globale.
- **Optimisation de la bande passante** : chaque paquet transporte plus de données, ce qui est essentiel pour les transferts de stockage.