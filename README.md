# Deploiement_automatise_wordpress-sur-AWS-avec-terraform-et-ansible  <img width="25" height="60" alt="image" src="https://github.com/user-attachments/assets/27fb5cb7-5dc5-4bb1-8eca-a9ce2c135dd3" />


# Architecture
<img width="1536" height="1024" alt="image" src="https://github.com/user-attachments/assets/093cd77e-4b5d-4e88-ae3d-a24e5b51208e" />


## Terraform provisionne :

Un VPC avec sous-réseaux publics et privés

Une instance bastion (accès SSH public)

Une instance WordPress (dans un subnet privé)

Les Security Groups, la NAT Gateway et les routes

Une clé SSH dynamique (wordpresskey.pem) utilisée pour les connexions Ansible

## Ansible s’exécute dans le pipeline GitLab pour :

Se connecter au bastion

Rebondir vers la machine WordPress via SSH (ProxyCommand)

Installer Apache2, PHP et WordPress

Configurer automatiquement le site WordPress sur le serveur privé

 ## Sécurité

Le bastion sert de point d’entrée unique (jump host)

L’accès SSH direct à WordPress est interdit depuis Internet

La clé privée wordpresskey.pem est :

Générée dynamiquement par Terraform

Copiée temporairement sur le bastion pendant le déploiement

Supprimée après exécution pour éviter toute fuite

Les permissions SSH sont restreintes (chmod 600)

### ⚠ Les connexions peuvent être renforcées via SSH Agent Forwarding, permettant de ne jamais stocker la clé sur le bastion


# Technologies utilisées

Terraform (AWS provider, VPC, EC2, Security Groups, KeyPair)

Ansible (rôles d’installation et configuration WordPress)

GitLab CI/CD (orchestration automatisée)

AWS EC2, VPC, NAT Gateway, Bastion Host

Ubuntu 22.04, Apache2, PHP, WordPress

# Resultats

Déploiement 100 % automatisé et reproductible

Séparation publique/privée via VPC AWS

Accès sécurisé avec bastion et clé temporaire

Intégration transparente Terraform ↔ Ansible ↔ GitLab CI

Bonnes pratiques DevSecOps appliquées :
gestion des secrets, limitation d’accès, et durcissement SSH
# code
https://gitlab.com/devops4073623/security_deploiement_wordpress_aws
