# AWS Three-Tier Architecture

> Projet pratique AWS réalisé dans le cadre du parcours d'apprentissage **#learnByDoingOnAWS**.

[English version](README.en.md)

## Présentation

Ce projet consiste à concevoir et déployer une infrastructure réseau AWS segmentée en plusieurs couches, avec des instances Amazon EC2 réparties dans des sous-réseaux publics et privés, ainsi qu'une base de données Amazon RDS for MariaDB accessible depuis la couche applicative.

L'objectif est de mettre en pratique les fondamentaux de l'architecture réseau AWS : isolation réseau, routage, contrôle des accès, administration via un bastion et connectivité sécurisée à une base de données managée.

## Architecture

![Architecture AWS Three-Tier](architecture/aws-three-tier-architecture.png)

**Région AWS :** `eu-north-1` (Europe/Stockholm)  
**VPC :** `192.168.0.0/16`

Ce diagramme représente l'architecture logique du projet. Les associations exactes des ressources et les règles de sécurité sont documentées à partir de la configuration AWS et des captures d'écran.

### Plan d'adressage IP

| Composant | CIDR | Rôle |
|---|---|---|
| VPC | `192.168.0.0/16` | Réseau virtuel isolé |
| Sous-réseau public | `192.168.1.0/24` | Bastion Host et Web Server |
| Sous-réseau applicatif privé | `192.168.2.0/24` | Application Server |
| Sous-réseau DB privé A | `192.168.3.0/24` | Groupe de sous-réseaux RDS |
| Sous-réseau DB privé B | `192.168.4.0/24` | Groupe de sous-réseaux RDS |

### Services AWS utilisés

- Amazon VPC
- Sous-réseaux publics et privés
- Internet Gateway (IGW)
- NAT Gateway
- Tables de routage (Route Tables)
- Groupes de sécurité (Security Groups)
- Amazon EC2 :
  - Bastion Host
  - Web Server
  - Application Server
- Amazon RDS for MariaDB
- DB Subnet Group

## Flux et accès réseau

- **Internet Gateway :** fournit une connectivité Internet aux ressources du sous-réseau public via la table de routage publique.
- **Bastion Host :** sert de point d'entrée SSH pour administrer le serveur applicatif situé dans le sous-réseau privé.
- **NAT Gateway :** permet aux ressources des sous-réseaux privés d'initier des connexions sortantes vers Internet sans disposer d'adresses IPv4 publiques.
- **Communication applicative vers la base de données :** le serveur applicatif communique avec l'instance RDS via le port MariaDB autorisé par les Security Groups.
- **Connexion sécurisée :** la connexion à RDS a été testée depuis le serveur applicatif avec TLS et vérification du certificat.

> **Attention aux coûts :** une NAT Gateway est facturée à l'heure et selon le volume de données traité. Un compte Free Tier ou des crédits AWS ne garantissent pas que cette ressource soit gratuite. Vérifier les coûts et supprimer les ressources payantes après le laboratoire lorsqu'elles ne sont plus nécessaires.

## Étapes de réalisation

1. Création du VPC.
2. Création des sous-réseaux publics et privés.
3. Attachement de l'Internet Gateway.
4. Déploiement de la NAT Gateway.
5. Configuration des tables de routage publiques et privées.
6. Configuration des Security Groups.
7. Déploiement des instances EC2.
8. Création du DB Subnet Group.
9. Déploiement de l'instance Amazon RDS for MariaDB.
10. Connexion au Bastion Host et accès au serveur applicatif privé.
11. Réalisation des tests de connectivité réseau, notamment un test ping vers le Web Server.
12. Installation du client MariaDB sur le serveur applicatif.
13. Connexion sécurisée à RDS avec TLS.
14. Vérification de l'environnement de base de données avec `SHOW DATABASES;`.

## Captures d'écran et preuves de réalisation

Les captures suivantes illustrent les principales étapes de construction et de validation de l'infrastructure.

### 1. Création du VPC

![Création du VPC](screenshots/01-vpc/01-vpc-created.png)

### 2. Création des sous-réseaux

![Création des sous-réseaux](screenshots/02-subnets/02-subnets-created.png)

### 3. Internet Gateway

![Internet Gateway](screenshots/03-internet-gateway/03-internet-gateway.png)

### 4. NAT Gateway

![NAT Gateway](screenshots/04-nat-gateway/04-nat-gateway.png)

### 5. Tables de routage

![Vue des tables de routage](screenshots/05-route-tables/05-route-tables-overview.png)

**Table de routage publique**

![Table de routage publique](screenshots/05-route-tables/06-public-route-table.png)

**Table de routage privée**

![Table de routage privée](screenshots/05-route-tables/07-private-route-table.png)

### 6. Security Groups

![Security Groups](screenshots/06-security-groups/08-security-groups.png)

### 7. Instances EC2

![Instances EC2](screenshots/07-ec2-instances/09-ec2-instances.png)

### 8. DB Subnet Group

![DB Subnet Group](screenshots/08-rds-subnet-group/10-rds-subnet-group.png)

### 9. Instance Amazon RDS

![Instance RDS](screenshots/09-rds-instance/11-rds-instance.png)

### 10. Tests de connectivité et de base de données

**Accès au Bastion Host et test de connectivité**

![Connexion Bastion et ping](screenshots/10-connectivity-tests/12-bastion-ping-test.png)

**Connexion sécurisée à MariaDB**

![Connexion à la base de données](screenshots/10-connectivity-tests/13-database-connection.png)

> Les noms de fichiers illustrés ci-dessus sont des noms de référence. Ils doivent correspondre exactement aux noms réels des captures présentes dans le dépôt GitHub.

## Compétences techniques pratiquées

- Conception d'un réseau virtuel AWS avec Amazon VPC.
- Segmentation réseau avec des sous-réseaux publics et privés.
- Configuration des tables de routage.
- Déploiement et configuration d'Internet Gateway et NAT Gateway.
- Gestion des accès avec les Security Groups.
- Administration de serveurs Linux via SSH.
- Mise en place d'une architecture d'administration avec Bastion Host.
- Déploiement d'une base de données managée Amazon RDS.
- Installation et utilisation du client MariaDB.
- Connexion sécurisée à une base de données avec TLS.
- Diagnostic des problèmes réseau, d'accès Internet et d'authentification.
- Gestion des ressources et maîtrise des coûts AWS.

## Améliorations possibles

Plusieurs évolutions pourraient enrichir ce projet :

- Automatiser le déploiement de l'infrastructure avec Terraform ou AWS CloudFormation.
- Mettre en place la haute disponibilité sur plusieurs Availability Zones.
- Ajouter un Application Load Balancer pour distribuer le trafic applicatif.
- Centraliser la supervision et les journaux avec Amazon CloudWatch.
- Gérer les secrets avec AWS Secrets Manager.
- Ajouter une chaîne CI/CD.
- Mettre en place un suivi des coûts et un nettoyage automatisé des ressources.

## Gestion des coûts et nettoyage

Ce laboratoire utilise des ressources AWS susceptibles de générer des frais.

Les ressources à surveiller en particulier sont :

- NAT Gateway : facturation horaire et traitement des données.
- Instances EC2 : coûts de calcul et de stockage.
- Amazon RDS : coûts liés à l'instance et au stockage.
- Adresses IPv4 publiques : frais éventuels associés.

Il est recommandé de consulter régulièrement le tableau de bord AWS Billing and Cost Management.

Après la réalisation du laboratoire, arrêter ou supprimer les ressources qui ne sont plus nécessaires tout en conservant les captures d'écran et la documentation du projet.

## Sécurité

- Ne jamais publier de clés privées SSH (`.pem`, `.ppk`).
- Ne jamais versionner les identifiants AWS, mots de passe, tokens ou secrets.
- Limiter l'accès SSH aux adresses IP autorisées.
- Maintenir la base de données dans des sous-réseaux privés.
- Autoriser les connexions à la base uniquement depuis les ressources applicatives autorisées.
- Utiliser TLS pour sécuriser les connexions à la base de données.

## Auteur

Projet personnel d'apprentissage et de mise en pratique des services AWS Cloud.

**Learning journey:** `#learnByDoingOnAWS`
