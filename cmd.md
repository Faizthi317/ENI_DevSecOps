# Initialisation et configuration du projet DevSecOps

Initialisation du dépôt Git local et vérification de son état :

```bash
git init
git status
```

Création d’un commit vide afin d’initialiser le dépôt:
```bash
git commit -m "chore: initialize empty repository" --allow-empty
```

Génération d’une clé SSH pour l’authentification avec GitHub :
```bash
ssh-keygen
```
Renommage de la branche de base :
```bash
git branch -m main
```
Ajout du dépôt distant GitHub et envoi du dépôt vide :
```bash
git remote add origin git@github.com:ENI-AChaussier/demo-devsecops-niort.git
git push origin main
```
Création d’une branche de fonctionnalité, ajout du contenu et publication sur GitHub :
```bash
git checkout -b feat/add_base_content
git add .
git commit -m "feat: add base application content"
git push origin feat/add_base_content
```
Installation de Python et des outils nécessaires :
```bash
sudo apt install python3 python3-venv python3-pip
```
Création et activation de l’environnement virtuel Python :
```bash
python3 -m venv .venv
source .venv/bin/activate
```

Installation et configuration de pre-commit :
```bash
pip install pre-commit
pre-commit sample-config > .pre-commit-config.yaml
pre-commit install
pre-commit run --all-files
```

Configuration globale de l’utilisateur Git :
```bash
git config --global user.email "thibault.mesmin@maif.fr"
git config --global user.name "Thibault Mesmin"
```

Installation de l’outil Trivy (scanner de vulnérabilités dépendance) :
Téléchargement du paquet Debian depuis le dépôt officiel GitHub :
```bash
wget https://github.com/aquasecurity/trivy/releases/download/v0.68.2/trivy_0.68.2_Linux-64bit.deb
```
Installation de Trivy à l’aide du gestionnaire de paquets apt :
```bash
sudo apt install ./trivy_0.68.2_Linux-64bit.deb
```
Analyse le code + les dépendances du dossier courant :
```bash
trivy fs .
```

