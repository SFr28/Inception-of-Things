# Inception of Things (IoT)

**Inception of Things** est un projet post-tronc commun de l'école 42. L'objectif est de configurer et gérer des clusters Kubernetes légers avec K3s et K3d de manière automatique avec Vagrant. Nous abordons également le déploiement d'applications web et des pipelines CI/CD.

---

## 📌 Objectifs

- Configurer des clusters Kubernetes automatiquement
- Utiliser K3s et K3d
- Déployer plusieurs applications web
- Mettre en place des pipelines CI/CD avec Argo CD

---
## Détails des parties:

### Partie 1: K3s et Vagrant

Configuration de machines virtuelles avec Vagrant. Mise en place d'un cluster Kubernetes avec K3s grâce à **kubectl**.

### Partie 2: K3s et applications web

Déploiement de trois applications web sur un cluster **K3s**. Configuration des applications pour être accessible via des noms d'hôte spécifiques (ainsi qu'un nom par défaut). Mise en place de répliques pour la seconde application.

### Partie 3: K3d et Argo CD

Création d'un cluster Kubernetes avec **K3d** et mise en place de pipelines CI/CD avec **Argo CD** de manière automatique. Configuration d'un namespace pour ArgoCD et déploiement automatique d'une application à partir d'un dépôt GitHub.

### Bonus: K3d, Argo CD et GitLab local

Installation et configuration automatique d'une instance GitLab locale. Création d'un namespace gitlab dédié et intégration de GitLab avec la configuration de cluster et d'Argo CD de la partie précédente.

---

## 📜 Auteurs

- **Lilou Perez** ([GitHub](https://github.com/liperez42))
- **Solenne Vincen** ([GitHub](https://github.com/silver-444))
- **Saïna Fraslin** ([GitHub](https://github.com/SFr28))
