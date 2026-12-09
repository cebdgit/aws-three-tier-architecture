# AWS Three-Tier Architecture

> Projet pratique AWS réalisé dans le cadre de l'apprentissage **#learnByDoingOnAWS**.

[English version](README.en.md)

## Présentation

Ce projet consiste à concevoir et déployer une infrastructure réseau AWS segmentée en plusieurs couches, avec des serveurs EC2 placés dans des sous-réseaux publics et privés, ainsi qu'une base de données Amazon RDS MariaDB accessible depuis la couche applicative.

L'objectif est de pratiquer les fondamentaux de l'architecture réseau AWS : isolation réseau, routage, contrôle des accès, administration via un bastion et connectivité sécurisée à une base de données managée.

## Architecture

![AWS Three-Tier Architecture](architecture/aws-three-tier-architecture.png)

**Région AWS :** `eu-north-1` (Europe/Stockholm)  
**VPC :** `192.168.0.0/16`

Le diagramme est une vue logique. Les associations et règles exactes doivent être vérifiées dans la console AWS et dans les captures du projet.

### Plan d'adressage

| Composant | CIDR | Rôle |
|---|---:|---|
| VPC | `192.168.0.0/16` | Réseau privé isolé |
| Public subnet | `192.168.1.0/24` | Bastion et serveur Web |
| Private application subnet | `192.168.2.0/24` | Serveur applicatif |
| Private DB subnet A | `192.168.3.0/24` | Sous-réseau du groupe RDS |
| Private DB subnet B | `192.168.4.0/24` | Sous-réseau du groupe RDS |

### Services AWS utilisés

- Amazon VPC
- Public and private subnets
- Internet Gateway
- NAT Gateway
- Route tables
- Security Groups
- Amazon EC2 (Bastion Host, Web Server, App Server)
- Amazon RDS for MariaDB
- DB subnet group

## Flux et accès réseau

- L'Internet Gateway fournit la connectivité Internet au sous-réseau public via la table de routage publique.
- Le Bastion Host sert de point d'administration SSH vers le serveur applicatif privé.
- La NAT Gateway permet aux ressources des sous-réseaux privés d'initier des connexions sortantes vers Internet, sans leur attribuer d'adresse IPv4 publique.
- Le serveur applicatif communique avec l'instance RDS via le port de base de données autorisé par les Security Groups.
- L'accès à RDS a été testé depuis le serveur applicatif avec une connexion TLS.

> La NAT Gateway est facturée à l'heure et selon le volume de données traité. La présence d'un compte ou d'un crédit Free Tier ne signifie pas que cette ressource est gratuite. Vérifier et supprimer les ressources payantes après le laboratoire si elles ne sont plus nécessaires.

## Réalisation

1. Création du VPC.
2. Création des sous-réseaux publics et privés.
3. Attachement de l'Internet Gateway.
4. Création de la NAT Gateway.
5. Configuration des tables de routage.
6. Configuration des Security Groups.
7. Déploiement des instances EC2.
8. Création du DB subnet group.
9. Déploiement de l'instance Amazon RDS MariaDB.
10. Connexion au Bastion Host et accès au serveur applicatif.
11. Tests de connectivité réseau, notamment le ping vers le serveur Web.
12. Installation du client MariaDB sur le serveur applicatif.
13. Connexion à RDS avec TLS et vérification des bases (`SHOW DATABASES;`).

## Captures d'écran

Les captures originales du laboratoire sont à placer dans les dossiers correspondants :

| N° | Capture attendue | Dossier |
|---:|---|---|
| 1 | VPC créé | `screenshots/01-vpc/` |
| 2 | Sous-réseaux créés | `screenshots/02-subnets/` |
| 3 | Internet Gateway | `screenshots/03-internet-gateway/` |
| 4 | NAT Gateway | `screenshots/04-nat-gateway/` |
| 5 | Tables de routage | `screenshots/05-route-tables/` |
| 6 | Public Route Table | `screenshots/05-route-tables/` |
| 7 | Private Route Table | `screenshots/05-route-tables/` |
| 8 | Security Groups | `screenshots/06-security-groups/` |
| 9 | Instances EC2 | `screenshots/07-ec2-instances/` |
| 10 | DB subnet group | `screenshots/08-rds-subnet-group/` |
| 11 | Instance RDS | `screenshots/09-rds-instance/` |
| 12 | Connexion Bastion et test ping | `screenshots/10-connectivity-tests/` |
| 13 | Connexion à la base de données | `screenshots/10-connectivity-tests/` |

Avant publication, masquer les identifiants de compte AWS, adresses IP publiques personnelles, noms d'utilisateur sensibles, endpoints si tu préfères les garder privés, et toute information d'authentification. Ne jamais publier de clé privée, mot de passe, token ou fichier `.pem` / `.ppk`.

## Compétences pratiquées

- Conception d'un réseau VPC et segmentation en sous-réseaux.
- Routage public et privé.
- Utilisation d'une NAT Gateway et d'une Internet Gateway.
- Configuration de règles de sécurité avec Security Groups.
- Administration d'instances Linux via SSH et Bastion Host.
- Déploiement d'une base de données managée Amazon RDS.
- Connexion à MariaDB avec TLS.
- Diagnostic de problèmes réseau, d'accès aux dépôts Linux et d'authentification.

## Améliorations possibles

- Automatiser le déploiement avec AWS CloudFormation ou Terraform.
- Ajouter une couche de haute disponibilité pour les serveurs applicatifs.
- Déployer un Application Load Balancer si le besoin applicatif le justifie.
- Ajouter des alarmes et journaux avec Amazon CloudWatch.
- Mettre en place une gestion des secrets adaptée.
- Documenter les coûts et le nettoyage automatisé des ressources.

## Nettoyage et coûts

Après les tests, vérifier les ressources actives dans la région `eu-north-1`. En particulier, une NAT Gateway, une adresse IP publique allouée, des instances EC2 en fonctionnement et une instance RDS peuvent générer des frais. Arrêter ou supprimer les ressources selon les besoins et conserver les preuves du laboratoire.

## Auteur

Projet personnel d'apprentissage Cloud / AWS — **#learnByDoingOnAWS**.

---

*Documentation basée sur la configuration et les tests réalisés pendant ce laboratoire. Adapter les détails si l'infrastructure finale diffère des paramètres décrits ci-dessus.*
