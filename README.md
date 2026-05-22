# devops-ansible

Automatisation du provisioning et du déploiement avec Ansible.

> **Objectif :** provisionner un serveur Ubuntu vierge (installation Docker, sécurisation de base) et déployer la stack applicative complète via des playbooks Ansible réutilisables.

---

## Structure du projet

```
devops-ansible/
├── ansible.cfg                       # Configuration Ansible
├── inventories/
│   ├── production/hosts.ini          # Inventaire production
│   └── staging/hosts.ini             # Inventaire staging
├── group_vars/
│   ├── all/vars.yml                  # Variables communes
│   └── webservers/vars.yml           # Variables webservers
├── playbooks/
│   ├── provision.yml                 # Playbook provisioning serveur
│   └── deploy.yml                    # Playbook déploiement app
└── roles/
    ├── common/                       # Dépendances système + firewall
    ├── docker/                       # Installation Docker Engine
    └── app-deploy/                   # Déploiement Docker Compose
```

---

## Flux de travail / Workflow

```
Serveur vierge
     │
     ▼
provision.yml   →  common (APT, UFW, user)  →  docker (Engine + Compose)
     │
     ▼
deploy.yml      →  app-deploy (pull images, docker compose up)
     │
     ▼
Stack applicative démarrée
```

---

## Prérequis

- Ansible 2.15+
- Accès SSH au serveur cible (clé ed25519)
- Collection `community.general` et `community.docker`

```bash
ansible-galaxy collection install community.general community.docker
```

---

## Utilisation / Usage

### 1. Configurer l'inventaire

```bash
# Éditer l'IP du serveur cible
vim inventories/production/hosts.ini
```

### 2. Créer le vault (secrets)

```bash
ansible-vault create inventories/production/group_vars/webservers/vault.yml
# Ajouter : vault_ghcr_token: "ghp_xxxx"
```

### 3. Provisioning du serveur (une seule fois)

```bash
ansible-playbook playbooks/provision.yml -i inventories/production/hosts.ini
```

### 4. Déploiement de l'application

```bash
ansible-playbook playbooks/deploy.yml -i inventories/production/hosts.ini --ask-vault-pass
```

---

## Gestion des secrets

Les tokens et mots de passe sont stockés dans des fichiers `vault.yml` chiffrés avec `ansible-vault`. Ces fichiers ne sont jamais committés en clair.

```bash
# Chiffrer un fichier existant
ansible-vault encrypt group_vars/webservers/vault.yml

# Éditer un vault existant
ansible-vault edit group_vars/webservers/vault.yml

# Voir le contenu d'un vault
ansible-vault view group_vars/webservers/vault.yml
```

---

## Idempotence

Tous les playbooks sont idempotents : les relancer plusieurs fois n'a pas d'effet secondaire.

---

*Auteur : [Djihadi Ahamdy](https://djihadi.dev)*
