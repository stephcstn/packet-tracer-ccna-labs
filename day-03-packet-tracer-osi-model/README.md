# Day 03 - Analyse du Modèle OSI en Mode Simulation

## Description du Lab

Ce laboratoire pratique est dédié à l'analyse en temps réel des paquets de données qui transitent sur un réseau. L'objectif est d'utiliser le mode **Simulation** de Packet Tracer pour capturer le trafic, l'isoler par protocole, et comprendre quelles couches du modèle OSI (_OSI Model Layers_) sont sollicitées à chaque étape d'une communication.

L'architecture se compose d'un LAN (`192.168.1.0/24`) regroupant un serveur (`SRV1`), un poste client (`PC1`) interconnectés par des commutateurs (`SW1`, `SW2`), et reliés à une infrastructure de routage (`R1`, `R2`) via le réseau `10.0.0.0/24`.

## Topologie et Capture du Trafic

![Topologie et Simulation](./topology.png)

## Analyse des Questions du Lab

### 1. Quelles couches du modèle OSI sont utilisées par le trafic global capturé ?

En observant le panneau de simulation (_Simulation Panel_), on identifie plusieurs protocoles clés actifs en arrière-plan. Voici la correspondance avec les couches OSI observées :

- **Couche 7 (Application)** :
  - `DHCP` : Utilisé lors du renouvellement d'adresse IP (génération de requêtes Discover/Request).
- **Couche 4 (Transport)** :
  - `UDP` : Utilisé pour encapsuler les messages DHCP.
- **Couche 3 (Réseau)** :
  - `ICMP` : Les paquets de test de connectivité (`ping`).
  - `OSPF` : Échanges de routage dynamique entre les routeurs `R1` et `R2` pour construire la table de routage.
- **Couche 2 (Liaison de données)** :
  - `ARP` : Résolution d'adresses IP en adresses MAC indispensables pour la livraison des trames sur le LAN.
  - `STP` _(Spanning Tree Protocol)_ : Trafic de contrôle entre les switchs `SW1` et `SW2` pour éviter les boucles réseau.
- **Couche 1 (Physique)** :
  - Bits de données électriques/lumineux envoyés à travers les câbles reliés aux interfaces (`F0/1`, `G0/0`, etc.).

---

### 2. Procédure de génération de trafic Couche 7 (DHCP)

Afin de forcer la génération et l'analyse de trafic applicatif (Couche 7), la manipulation suivante a été exécutée sur l'invite de commande de `PC1` :

1. Libération de l'adresse IP actuelle :
   ```cmd
   ipconfig /release
   ```
