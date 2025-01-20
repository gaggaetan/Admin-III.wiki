# Source : groupe de [Louis](https://github.com/Nini1551/T3012_Administration_des_reseaux/wiki/Laboratoire-1-:-Installation-et-d%C3%A9couverte-de-l%E2%80%99hyperviseur-Proxmox)

# Rôles FSMO
Dans une forêt Active Directory, il existe cinq rôles FSMO (Flexible Single Master Operation) attribués à un ou plusieurs contrôleurs de domaine (Domain Controllers). Ces rôles sont essentiels pour le bon fonctionnement de l'infrastructure Active Directory.

## 1. Description des Rôles FSMO
1. Maître de schéma :

  * Cont rôle toutes les mises à jour et modifications du schéma Active Directory.
  * Nécessaire pour toute modification du schéma de la forêt.
  * Un seul maître de schéma dans toute la forêt.

2. Maître d'attribution des noms de domaine :

  * Gère l'ajout ou la suppression de domaines dans la forêt.
  * Vérifie l’unicité des noms de domaines.
  * Un seul maître des noms de domaine dans toute la forêt.

3. Maître d'infrastructure :

  * Responsable de la mise à jour des références d’objets entre les domaines.
  * Un seul maître d'infrastructure par domaine.

4. Maître RID (Relative ID) :

  * Alloue des pools de RID aux Domain Controllers pour la création d'objets (SID).
  * Un seul maître RID par domaine.
5. Émulateur PDC (Primary Domain Controller) :

  * Fournit la compatibilité avec les anciens systèmes (NT4).
  * Gère les changements de mots de passe et synchronise l'heure.
  * Un seul émulateur PDC par domaine.

## 2. Scénarios et Observations

2.1 Schema Master
  * Action : Éteindre le Domain Controller détenant ce rôle et tenter d’ajouter un nouvel attribut au schéma.
  * Observation : Impossible d’ajouter un nouvel attribut au schéma.
  * Explication : Le maître de schéma est indispensable pour toute modification du schéma.

2.2 Domain Naming Master
  * Action : Éteindre le Domain Controller détenant ce rôle et essayer d’ajouter un domaine à la forêt.
  * Observation : La création d’un nouveau domaine échoue.
  * Explication : Ce rôle est responsable de l’unicité des noms de domaines. Sans lui, aucune modification structurelle de la forêt n’est possible.

2.3 RID Master
  * Action : Éteindre le serveur détenant ce rôle et tenter de créer plusieurs utilisateurs.
  * Observation : La création d’utilisateurs échoue partiellement ou totalement.
  * Explication : Le maître RID fournit les identifiants nécessaires pour générer des SID uniques. Sans lui, la création d’objets est bloquée si le pool RID est épuisé.

2.4 PDC Emulator
  * Action : Éteindre ce serveur et essayer de changer un mot de passe.
  * Observation : Le changement de mot de passe échoue ou met du temps à se propager.
  * Explication : Le PDC Emulator gère les changements de mots de passe et leur synchronisation avec les autres contrôleurs de domaine.

2.5 Infrastructure Master
  * Action : Éteindre ce serveur et déplacer un objet entre deux domaines.
  * Observation : Les références des objets déplacés ne sont pas mises à jour.
  * Explication : Le maître d'infrastructure est responsable de la mise à jour des références inter-domaines.

## 3. Impacts de la Panne de chaque Rôle FSMO
1. Schema Master :
 
  * Impact : Impossible de modifier le schéma Active Directory.
  * Criticité : Faible (rarement utilisé en production).

2. Domain Naming Master :

  * Impact : Impossible d’ajouter ou de supprimer des domaines.
  * Criticité : Moyenne (affecte les évolutions structurelles).
3. RID Master :

  * Impact : Impossible de créer de nouveaux objets si les pools de RID sont épuisés.
  * Criticité : Haute (impact direct sur la création d'objets).
4. PDC Emulator :

  * Impact :
    * Perturbation des changements de mots de passe.
    * Dégradation de la synchronisation de l’heure.
    * Problèmes avec les anciens systèmes.
  * Criticité : Haute (affecte les authentifications et la sécurité).
5. Infrastructure Master :

  * Impact : Références incorrectes dans les environnements multi-domaines.
  * Criticité : Moyenne (affecte les environnements complexes).
## 4. Stratégies pour Minimiser les Impacts
1. Redondance des contrôleurs de domaine :
Déployer plusieurs Domain Controllers pour assurer la continuité.

2. Surveillance proactive :

  Utiliser des outils pour détecter les défaillances des rôles FSMO.

3. Procédures de transfert rapide :

  Former les équipes à transférer ou saisir les rôles FSMO via PowerShell ou NTDSUtil.

4. Sauvegardes régulières :

  Planifier des sauvegardes complètes incluant les données Active Directory.

5. Répartition des rôles FSMO :

  Héberger les rôles sur plusieurs serveurs pour réduire les risques.

6. Plan de continuité d’activité (PCA) :

  Documenter et tester les scénarios de basculement.

7. Configuration des sites Active Directory :

  Limiter les impacts en répartissant les rôles selon les besoins géographiques.



***

# Source : groupe de [Brice](https://github.com/IchikyOtsu/Administration-ReseauxIII/wiki)


## Introduction & Mise en Contexte

Ce laboratoire a pour objectif d’examiner les rôles FSMO (Flexible Single Master Operations) dans Active Directory, en mettant en évidence les conséquences de leur indisponibilité ainsi que les étapes requises pour leur transfert entre différents contrôleurs de domaine.

Remarque : La configuration initiale du contrôleur de domaine et de l’Active Directory est documentée dans le [wiki du TP3](https://github.com/IchikyOtsu/Administration-ReseauxIII/wiki/Labo-3-:-Active-Directory).

## Préparation

### Mise en place du second contrôleur de domaine

Nous avons installé une machine Debian à l’aide d’un bootloader, qui a permis de configurer un serveur Active Directory grâce à l’ISO de Windows.

## Scénarios FSMO

## Étape 1. Schema Master

  * Contexte : Le Domain Controller possédant le rôle de Schema Master est hors ligne.

  * Procédure :

  * Observations :

    * Pourquoi est-il impossible de modifier le schéma dans cette situation ?
    * Le Schema Master est responsable de la gestion des modifications du schéma. Lorsqu'il est hors ligne, aucune modification ne peut être effectuée, car il valide l'unicité des noms de domaine dans la forêt.
    * Résultats observés :

## Étape 2. Domain Naming Master

  * Contexte : Le rôle de Domain Naming Master est inaccessible.

  * Procédure :

  * Observations :

    * Pourquoi la création d’un nouveau domaine échoue-t-elle ?

    * Résultats observés :


## Étape 3. RID Master

  * Contexte : Le rôle de RID Master est indisponible.

  * Procédure :

  * Observations :

    * Pourquoi la création de nouveaux utilisateurs peut-elle échouer ?
La création de nouveaux utilisateurs échoue lorsque le RID Master est indisponible, car il est responsable de l’attribution des RIDs. Si ce rôle est hors ligne, il est impossible de créer de nouveaux utilisateurs.
    * Étapes et résultats observés :

## Étape 4. PDC Emulator

  * Contexte : Le rôle de PDC Emulator est hors ligne.

  * Procédure :

  * Observations :

    * Pourquoi les changements de mot de passe peuvent-ils échouer ?

    * Étapes et résultats observés :

## Étape 5. Infrastructure Master

  * Contexte : Le Domain Controller possédant le rôle d'Infrastructure Master est éteint.

  * Procédure :

  * Observations :

    * Pourquoi les références aux objets déplacés peuvent-elles ne pas être mises à jour correctement ?

  * Étapes et résultats observés :

## Étape 6. Failover des rôles FSMO

  * Contexte : Choisir deux rôles FSMO et les transférer sur un autre Domain Controller.

  * Procédure :

  * Observations :

     * Quels sont les impacts de la panne de chaque rôle FSMO ?

    * Quelles stratégies pourriez-vous mettre en place pour minimiser ces impacts dans une organisation ?