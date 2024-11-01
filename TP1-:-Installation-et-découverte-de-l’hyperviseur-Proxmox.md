En cours de fabrication, désolé du retard, 
je suis en train de le faire maintenant (1/11/2024)


## Objectif du laboratoire


Dans le cadre de ce laboratoire, Nous allons utiliser « Proxmox Virtual Environment » (VE), un hyperviseur de type 1, ou "bare metal", qui s'exécute directement sur le matériel physique d'un serveur sans système d'exploitation intermédiaire. Reposant sur la technologie KVM et doté d'une interface graphique basée sur Debian, Proxmox VE permet de gérer et de créer des machines virtuelles en appliquant des logiques réseau similaires à celles de Debian.

Pour réaliser ce laboratoire, nous commencerons par initialiser une instance de Proxmox VE, qui servira de base à notre travail. Ensuite, depuis une machine distante, nous paramétrerons cet hyperviseur pour héberger trois machines virtuelles. La première (VM1) sera connectée au réseau 1, la seconde (VM2) au réseau 2, et la troisième jouera le rôle de routeur entre les deux réseaux tout en étant connectée à Internet. L'objectif final est que VM1 et VM2 puissent communiquer entre elles et avec Internet.


## L'infrastructure 

Dans le cadre de ce cours nous ne somme pas les seuls à utiliser les hyperviseurs, c'est pourquoi 4 hyperviseurs physique on été repartis entre les élèves. Sur chaque hyperviseurs, 4 groupes étudiants son dessus avec leur propre hyperviseur chaqu'un qui gère les 3 VM programmée. L'hyperviseurs de notre groupe est le hyp-student-44

![image](https://github.com/user-attachments/assets/9bfaf136-cde2-4d72-b0a2-a34e1c51c838)


## schéma réseau
A l afin de ce labo, nous devrions avoir un schéma réseau qui ressemble à ca : 
![image](https://github.com/user-attachments/assets/df488d0d-4cca-489e-acfd-06a1c4b62788)


