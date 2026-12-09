# Architecture AWS

Voir le schéma `../../architecture/aws-three-tier-architecture.png` et le diagramme source Mermaid `../../architecture/aws-three-tier-architecture.mmd`.

Le VPC utilise le CIDR `192.168.0.0/16`. Le sous-réseau public (`192.168.1.0/24`) héberge le Bastion Host et le Web Server. Le sous-réseau applicatif privé (`192.168.2.0/24`) héberge l'App Server. Deux sous-réseaux privés (`192.168.3.0/24` et `192.168.4.0/24`) sont utilisés par le DB subnet group RDS. La table de routage privée et les associations finales doivent être confirmées par les captures AWS.
