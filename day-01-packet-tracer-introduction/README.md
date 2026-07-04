# Day 01 - Introduction à Packet Tracer & Découverte Réseau

## 📋 Description du Lab
Ce premier laboratoire permet de se familiariser avec l'interface de Cisco Packet Tracer et d'observer une architecture réseau multisite d'entreprise comprenant :
* **New York Branch** : Un réseau local (LAN) avec 2 PC clients reliés par un switch (`SW1`).
* **Tokyo Branch** : Un réseau local d'infrastructure avec 2 serveurs (`SRV1` et `SRV2`) reliés par un switch (`SW2`).
* **Cœur de Réseau & Sécurité** : L'interconnexion des deux sites via des routeurs Cisco 2901 (`R1`, `R2`), des pare-feux Cisco ASA 5505 (`FW1`, `FW2`) et une simulation du réseau Internet central.
* **Sécurité** : Présence d'un poste mobile externe simulant un attaquant (`ATTACKER`) connecté sur Internet.

## 📸 Topologie
![Topologie du réseau](./topology.png)

## 🛠️ Objectifs & Tâches réalisées
* Exploration des modes **Logical** et **Physical** de Packet Tracer.
* Analyse du trafic et de la connectivité de base (tests de `ping` entre les agences).
* Utilisation du mode **Simulation** pour observer le parcours des paquets à travers les routeurs et la façon dont les pare-feux bloquent ou autorisent le trafic.
