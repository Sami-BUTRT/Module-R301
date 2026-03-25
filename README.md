# Module R301

Ce dépôt contient les comptes rendus / synthèses de Travaux Pratiques (TP) réalisés dans le cadre du module **R301**.

## Contenu du dépôt

- **TP1 — Routage dynamique EIGRP & Listes de Contrôle d’Accès (ACL)** : `R301 TP1 HAMEG Sami.pdf`
- **TP2 — Redondance HSRP & Automatisation DHCP** : `R301 TP2 HAMEG Sami.pdf`

## Synthèse des TPs

### TP1 — Routage Dynamique EIGRP et Listes de Contrôle d'Accès (ACL)

Objectif : mettre en place une infrastructure réseau fonctionnelle puis appliquer des règles de sécurité via des ACL.

Points clés :
- **Topologie et adressage** : création d’une architecture réseau simple sous **GNS3**, configuration des adresses IP sur les interfaces des routeurs et sur les PC virtuels.
- **Routage EIGRP** : mise en œuvre du routage dynamique **EIGRP** (Enhanced Interior Gateway Routing Protocol) afin d’assurer la communication entre les différents réseaux interconnectés par **trois routeurs**.
- **Sécurité avec ACL standards** : déploiement d’**ACL standards** pour filtrer le trafic selon l’**adresse IP source**.
  - Exercice 1 : interdire au réseau **192.168.1.0/24** l’accès au réseau **192.168.3.0**.
  - Exercice 2 : bloquer uniquement l’hôte **PC-2** vers le réseau **192.168.1.0/24**.

### TP2 — Redondance HSRP et Automatisation DHCP

Objectif : améliorer la résilience (haute disponibilité) d’un réseau de campus et automatiser la configuration IP des clients.

Points clés :
- **Redondance avec HSRP** : configuration d’une passerelle par défaut redondante via **HSRP** entre **R4** et **R5**.
  - **R4** est configuré comme routeur **actif** (prioritaire).
  - **R5** est configuré comme routeur **standby**.
- **Tolérance aux pannes** : validation du basculement HSRP en simulant une panne (désactivation d’interface) sur **R4** ; **R5** devient alors automatiquement actif pour maintenir le service.
- **Serveur DHCP** : configuration du routeur **R1** en **serveur DHCP** pour l’attribution automatique des adresses IP.
  - Exclusion de plages pour ne distribuer que les adresses de **192.168.10.101** à **192.168.10.200**.

## Auteur

- Sami HAMEG