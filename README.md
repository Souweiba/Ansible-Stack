# Ansible LAMP Stack (Apache + MySQL)

Ce projet illustre la mise en place d’une **stack LAMP minimale** avec **Ansible**, déployée sur des machines AWS (EC2).  
Il comprend deux rôles réutilisables : **Apache** et **MySQL**.

---
## Fonctionnalités

### Rôle Apache
- Installation et configuration d’Apache2
- Déploiement d’une page `index.html` générée depuis un template Jinja2
---
### Rôle MySQL
- Installation et configuration de MySQL Server
- Création automatique d’une base de données
- Création d’un utilisateur et attribution des privilèges

---
# Technologies utilisées
- Ansible (roles, templates, handlers)
- AWS EC2 (infrastructure cible)
- Ubuntu Server
- Apache2
- MySQL

---
#Auteur
Souweiba Nadjim

