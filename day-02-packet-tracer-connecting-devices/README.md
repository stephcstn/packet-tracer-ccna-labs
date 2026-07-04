# Day 02 - Choix des Câbles et Connectique Réseau

## 📋 Description du Lab

Ce laboratoire pratique est axé sur la sélection des médias physiques (cuivre vs fibre optique) et des types de connecteurs appropriés en fonction de la nature des équipements réseau et des distances géographiques imposées :

- **Interconnexion de routeurs locaux** : Liaison courte distance (50 mètres).
- **Interconnexion de routeurs distants** : Liaison longue distance (3 kilomètres).
- **Liaisons d'accès et de distribution** : Connexions entre routeurs, switchs, PC et serveurs.

> **Contrainte de l'exercice :** L'option _Auto MDI-X_ est désactivée. Le choix entre câble droit (_Straight-Through_) et câble croisé (_Cross-Over_) doit être rigoureusement respecté.

## 📸 Topologie

![Topologie du réseau](./topology.png)

## 🛠️ Règles de câblage appliquées

Pour valider ce lab, les décisions d'ingénierie réseau suivantes ont été appliquées :

| Liaison               | Distance | Type d'équipements            | Câble Sélectionné                           | Justification Technique                                                                                                |
| :-------------------- | :------- | :---------------------------- | :------------------------------------------ | :--------------------------------------------------------------------------------------------------------------------- |
| **R1 ↔ R2**           | 50 m     | Même nature (Routeur/Routeur) | **Câble Croisé** _(Copper Cross-Over)_      | Équipements de même couche OSI sans Auto MDI-X sur une distance < 100m.                                                |
| **R1 ↔ R3**           | 3 km     | Même nature (Routeur/Routeur) | **Fibre Monomode** _(Single-mode)_          | La distance de 3 km dépasse la limite du cuivre (100m) et de la fibre multimode (~550m). Le laser monomode est requis. |
| **Routeur ↔ Switch**  | Variable | Nature différente             | **Câble Droit** _(Copper Straight-Through)_ | Standard pour interconnecter des équipements de couches OSI différentes.                                               |
| **Switch ↔ Switch**   | Variable | Même nature (Switch/Switch)   | **Câble Croisé** _(Copper Cross-Over)_      | Nécessaire pour croiser les paires d'émission (Tx) et de réception (Rx) entre commutateurs.                            |
| **Switch ↔ PC / SRV** | Variable | Nature différente             | **Câble Droit** _(Copper Straight-Through)_ | Connexion classique d'extrémité (_Access link_).                                                                       |

## 🧠 Concepts clés retenus

- La limite théorique et pratique d'un câble en cuivre Ethernet (catégorie 5e/6) est de **100 mètres**.
- La fibre **Multimode** est idéale pour les liaisons internes (Data Centers, bâtiments proches) jusqu'à **550 mètres**.
- La fibre **Monomode** est indispensable pour le WAN et les longues distances (plusieurs kilomètres) grâce à sa faible atténuation.
