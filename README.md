# 🚀 Projet Kubernetes & Helm – Déploiement d'une application conteneurisée

## 📌 Présentation du projet

Ce projet consiste à concevoir et déployer une infrastructure **Kubernetes multi-nœuds permettant d'héberger, d'orchestrer et d'exposer plusieurs applications conteneurisées**, avec une gestion centralisée des ressources et une automatisation des déploiements à l'aide de Helm.

L'infrastructure repose sur un cluster Kubernetes composé de trois machines virtuelles :

- Un nœud Master (Control Plane).
- Deux nœuds Workers.

Les machines virtuelles sont provisionnées automatiquement avec **Vagrant et VirtualBox**. Le cluster est initialisé à l'aide de kubeadm et utilise containerd comme runtime de conteneurs.

L'environnement applicatif est organisé autour de plusieurs composants indépendants :

- **Frontend :** interface utilisateur accessible aux utilisateurs.
- **API / Backend :** application indépendante chargée de traiter les requêtes et de communiquer avec la base de données.
- **PostgreSQL :** système de gestion de base de données relationnelle.
- **PostgreSQL Master/Slave :** architecture de réplication permettant de disposer d'un serveur principal et d'un serveur répliqué.
- **Pgpool :** gestion des connexions et du routage vers les instances PostgreSQL selon sa configuration.

Le projet intègre également plusieurs composants de l'écosystème Kubernetes :

- Helm pour le packaging et le déploiement des applications.
- MetalLB pour l'exposition des services de type LoadBalancer.
- Traefik pour le routage HTTP via Ingress.
- HPA pour l'autoscaling horizontal des applications.
- Persistent Volumes pour la persistance des données.
- Network Policies pour le contrôle des communications réseau.
- ConfigMaps et Secrets pour la gestion de la configuration.
- GitHub Actions et des runners Kubernetes pour l'environnement CI/CD.

L'objectif est de mettre en place une infrastructure distribuée, modulaire et évolutive, tout en appliquant les bonnes pratiques liées à l'administration Kubernetes et aux environnements DevOps.

---

## 🎯 Objectifs du projet

Les principaux objectifs sont :

- Mettre en place un cluster Kubernetes multi-nœuds.
- Automatiser la création des machines virtuelles avec Vagrant.
- Installer et configurer Kubernetes avec kubeadm.
- Utiliser containerd comme runtime de conteneurs.
- Déployer plusieurs applications conteneurisées indépendantes.
- Séparer le frontend, l'API et la base de données.
- Mettre en place une architecture PostgreSQL Master/Slave.
- Gérer les connexions à la base de données avec Pgpool.
- Utiliser Helm pour industrialiser et simplifier les déploiements.
- Exposer les applications avec Traefik et MetalLB.
- Configurer le stockage persistant pour PostgreSQL.
- Mettre en œuvre l'autoscaling horizontal avec HPA.
- Appliquer des règles de sécurité réseau avec Network Policies.
- Centraliser les paramètres applicatifs avec ConfigMaps et Secrets.
- Préparer une chaîne CI/CD avec GitHub Actions et des runners Kubernetes.

---

## 🏗️ Architecture de l'infrastructure

### 1. Architecture du cluster Kubernetes

Le cluster est constitué de trois machines virtuelles :

| Nœud | Adresse IP | Rôle |
|---|---|---|
| k8s-master | 192.168.56.101 | Control Plane |
| k8s-worker1 | 192.168.56.102 | Worker |
| k8s-worker2 | 192.168.56.103 | Worker |

Caractéristiques de l'infrastructure :

| Composant | Technologie |
|---|---|
| Virtualisation | VirtualBox |
| Provisionnement | Vagrant |
| Système d'exploitation | Ubuntu 22.04 |
| Orchestrateur | Kubernetes 1.31 |
| Initialisation du cluster | kubeadm |
| Runtime | containerd |
| Réseau des Pods | 10.244.0.0/16 |
| Plugin réseau | Flannel |

Le fichier `Vagrantfile` permet de définir et de provisionner les trois machines virtuelles. Le script `join.sh` intervient dans le processus de rattachement des Workers au cluster.

### 2. Architecture applicative

L'application repose sur deux composants applicatifs indépendants qui utilisent la même base de données PostgreSQL.

| Composant | Technologie | Fonction |
|---|---|---|
| Frontend | Docker | Interface utilisateur |
| API / Backend | Docker | Traitement des requêtes et accès aux données |
| PostgreSQL Master | PostgreSQL | Gestion principale des écritures |
| PostgreSQL Slave | PostgreSQL | Réplication des données |
| Pgpool | Pgpool | Gestion des connexions PostgreSQL |
| Orchestration | Kubernetes | Gestion des conteneurs |
| Packaging | Helm | Déploiement applicatif |
| Ingress Controller | Traefik | Routage HTTP |
| Load Balancer | MetalLB | Attribution d'adresses IP externes |

Images applicatives utilisées dans les manifestes :

- Frontend : `ithiam/myfront_k8:v1.0.0`
- API : `ithiam/myapi_k8:v1.0.0`

### 3. Schéma global de l'architecture

```text
                    UTILISATEUR
                         |
                         v
                  ADRESSE EXTERNE
                       METALLB
                         |
                         v
                  TRAEFIK INGRESS
                         |
                +--------+--------+
                |                 |
                v                 v
             FRONTEND            API
                |                 |
                |                 |
                |                 v
                |                 |
                |                 |
                +--------+--------+
                       PGPOOL
                         |
                         v
                  POSTGRESQL
                         |
                 +-------+-------+
                 |               |
                 v               v
          POSTGRES MASTER  POSTGRES SLAVE
                 |
                 v
          RÉPLICATION WAL
```

*Schéma logique de l'architecture. Les communications effectives entre les composants dépendent des Services Kubernetes, des règles Ingress et de la configuration PostgreSQL/Pgpool.*

### 4. Fonctionnement des composants applicatifs

**Frontend**

Le frontend représente l'interface utilisateur de l'application.

Il est déployé indépendamment de l'API et permet aux utilisateurs d'interagir avec les fonctionnalités proposées.

**API / Backend**

L'API constitue une application indépendante du frontend.

Elle reçoit les requêtes, exécute la logique applicative et communique directement avec PostgreSQL pour récupérer ou modifier les données.

Les résultats sont retournés sous forme de réponses JSON.

**PostgreSQL**

La base de données est partagée par le frontend et l'API au sens fonctionnel : les deux applications utilisent les mêmes données, mais l'accès à la base est réalisé par l'API.

L'architecture PostgreSQL repose sur un serveur Master et un serveur Slave répliqué.

**Pgpool**

Pgpool intervient comme intermédiaire pour gérer les connexions aux instances PostgreSQL. Selon sa configuration, il peut également assurer le routage des lectures et des écritures.

---

## 🗄️ Architecture PostgreSQL Master/Slave

Une partie spécifique du projet est consacrée à la mise en place d'une architecture PostgreSQL avec réplication.

Cette architecture permet de séparer le serveur principal de son serveur répliqué.

### 1. PostgreSQL Master

Le Master constitue le serveur principal de la base de données.

Ses responsabilités sont :

- Gérer les opérations d'écriture.
- Traiter les insertions et modifications.
- Assurer la gestion des transactions.
- Transmettre les modifications au serveur Slave grâce au mécanisme de réplication PostgreSQL.

### 2. PostgreSQL Slave

Le Slave constitue une réplique du serveur Master.

Ses principales fonctions sont :

- Recevoir les modifications provenant du Master.
- Maintenir une copie des données.
- Participer à la disponibilité de l'architecture.
- Éventuellement prendre en charge certaines lectures si le routage est configuré pour cela.

### 3. Pgpool

Pgpool est utilisé pour faciliter la gestion des connexions entre les applications et les serveurs PostgreSQL.

Ses fonctionnalités peuvent inclure :

- Le pooling des connexions.
- La supervision des instances PostgreSQL.
- La répartition des lectures selon la configuration.
- Le routage des opérations d'écriture vers le Master.
- La gestion de certains mécanismes de basculement selon les composants configurés.

### 4. Organisation des fichiers

Le dossier `postgres-master-slave/` regroupe les manifestes dédiés à cette architecture.

| Fichier | Description |
|---|---|
| `postgres-master.yaml` | Déploiement du serveur PostgreSQL Master |
| `replicat.yaml` | Configuration du serveur PostgreSQL Slave |
| `pgpool.yaml` | Déploiement et configuration de Pgpool |
| `configmap.yaml` | Paramètres de configuration |
| `pv.yaml` | Configuration du stockage persistant |
| `service.yaml` | Services Kubernetes associés aux composants PostgreSQL |

**Remarque :** la réplication PostgreSQL ne signifie pas automatiquement qu'un basculement vers le Slave est opérationnel. La promotion du Slave, le routage des requêtes et la reprise après incident dépendent de la configuration effective de Pgpool et des mécanismes de gestion des instances.

---

## 📂 Structure du dépôt

```text
Projet_Kubernetes_HELM/
│
├── .vagrant/
│   ├── machines/
│   │   ├── k8s-master/
│   │   │   └── virtualbox/
│   │   ├── k8s-worker1/
│   │   │   └── virtualbox/
│   │   └── k8s-worker2/
│   │       └── virtualbox/
│   └── rgloader/
│
├── ci_cd/
│   ├── runner-rbac.yaml
│   └── runner-values.yaml
│
├── ma_chart/
│   ├── templates/
│   │   ├── _helpers.tpl
│   │   ├── api.yaml
│   │   ├── configmap.yaml
│   │   ├── front.yaml
│   │   ├── ingress.yaml
│   │   └── postgresql.yaml
│   ├── .helmignore
│   ├── Chart.yaml
│   └── values.yaml
│
├── postgres-master-slave/
│   ├── configmap.yaml
│   ├── pgpool.yaml
│   ├── postgres-master.yaml
│   ├── pv.yaml
│   ├── replicat.yaml
│   └── service.yaml
│
├── k8s-master/
│
├── Vagrantfile
├── join.sh
│
├── api.yaml
├── front.yaml
├── postgresql.yaml
├── ingress.yml
├── metallb.yml
├── pv.yaml
├── secrets.yaml
│
├── hpa-api.yaml
├── hpa-front.yaml
├── network_policy.yaml
│
├── .Vagrantfile.swp
├── NOTES.txt
└── README.md
```

### Description des principaux fichiers

| Fichier / Dossier | Description |
|---|---|
| `Vagrantfile` | Création et configuration des machines virtuelles |
| `join.sh` | Script permettant de joindre les nœuds Workers au cluster |
| `k8s-master/` | Dossier associé aux éléments du nœud Master |
| `api.yaml` | Déploiement de l'API et création de son Service |
| `front.yaml` | Déploiement du frontend et création de son Service |
| `postgresql.yaml` | Manifestes de déploiement PostgreSQL |
| `ingress.yml` | Configuration du routage HTTP |
| `metallb.yml` | Configuration du Load Balancer |
| `pv.yaml` | Configuration du stockage persistant |
| `secrets.yaml` | Gestion des informations sensibles |
| `hpa-api.yaml` | Autoscaling de l'API |
| `hpa-front.yaml` | Autoscaling du frontend |
| `network_policy.yaml` | Définition des règles de communication réseau |
| `ma_chart/` | Chart Helm de l'application |
| `ci_cd/` | Configuration des runners et des autorisations RBAC |
| `postgres-master-slave/` | Configuration PostgreSQL Master/Slave et Pgpool |
| `NOTES.txt` | Notes complémentaires du projet |

Le dossier `.vagrant/` contient des fichiers générés par Vagrant. Il s'agit de fichiers d'état locaux et non de fichiers nécessaires à la compréhension ou au déploiement du projet depuis zéro.

---

## 🛠️ Technologies utilisées

| Domaine | Technologies |
|---|---|
| Virtualisation | VirtualBox |
| Automatisation de l'infrastructure | Vagrant |
| Système d'exploitation | Ubuntu 22.04 |
| Conteneurisation | Docker |
| Orchestration | Kubernetes |
| Installation du cluster | kubeadm |
| Runtime | containerd |
| Réseau Kubernetes | Flannel |
| Gestionnaire de packages | Helm |
| Base de données | PostgreSQL |
| Réplication | PostgreSQL Master/Slave |
| Gestion des connexions | Pgpool |
| Ingress Controller | Traefik |
| Load Balancer | MetalLB |
| Autoscaling | Horizontal Pod Autoscaler |
| Stockage | Persistent Volumes |
| Sécurité réseau | Network Policies |
| Gestion des accès | Kubernetes RBAC |
| CI/CD | GitHub Actions |
| Runners | Actions Runner Controller (ARC) |

---

## ⚙️ Prérequis

Avant de commencer, il est nécessaire de disposer des outils suivants :

- VirtualBox.
- Vagrant.
- Git.
- Helm 3.
- kubectl.
- Une connexion Internet.
- Au moins 6 Go de RAM disponibles pour les machines virtuelles.
- Un espace disque suffisant pour les machines virtuelles et les images de conteneurs.

---

## 🚀 Installation et déploiement

### Étape 1 : Cloner le dépôt

```bash
git clone https://github.com/thiami/Projet_Kubernetes_HELM.git

cd Projet_Kubernetes_HELM
```

### Étape 2 : Démarrer l'infrastructure

Le fichier `Vagrantfile` permet de créer automatiquement les trois machines virtuelles.

Exécuter :

```bash
vagrant up
```

Cette commande permet, selon la configuration du Vagrantfile :

- De créer la machine Master.
- De créer les deux machines Workers.
- D'installer et de configurer containerd.
- D'installer kubeadm, kubelet et kubectl.
- D'initialiser le cluster Kubernetes.
- De configurer le réseau des Pods avec Flannel.
- De joindre les Workers au cluster.

### Étape 3 : Accéder au Master

```bash
vagrant ssh k8s-master
```

Vérifier l'état des nœuds :

```bash
kubectl get nodes -o wide
```

Vérifier les composants système :

```bash
kubectl get pods -n kube-system
```

Les trois nœuds doivent être opérationnels avant de poursuivre.

### Étape 4 : Préparer le déploiement PostgreSQL

Le projet contient deux ensembles de manifestes PostgreSQL :

- `postgresql.yaml` à la racine.
- Le dossier `postgres-master-slave/`, dédié à l'architecture Master/Slave avec Pgpool.

Il convient de vérifier quelle configuration est utilisée pour le déploiement afin d'éviter de créer des instances ou des Services en double.

Pour l'architecture Master/Slave, vérifier les paramètres et les dépendances des manifestes avant leur application.

Exemple de déploiement :

```bash
kubectl apply -f postgres-master-slave/configmap.yaml
kubectl apply -f postgres-master-slave/pv.yaml
kubectl apply -f postgres-master-slave/postgres-master.yaml
kubectl apply -f postgres-master-slave/replicat.yaml
kubectl apply -f postgres-master-slave/service.yaml
kubectl apply -f postgres-master-slave/pgpool.yaml
```

Vérifier les ressources :

```bash
kubectl get pods
kubectl get services
kubectl get pv
kubectl get pvc
```

### Étape 5 : Déployer les applications

Les manifestes applicatifs permettent de déployer le frontend et l'API.

Déployer l'API :

```bash
kubectl apply -f api.yaml
```

Déployer le frontend :

```bash
kubectl apply -f front.yaml
```

Vérifier les déploiements :

```bash
kubectl get deployments
kubectl get pods
kubectl get services
```

L'API doit être configurée pour accéder au service PostgreSQL ou Pgpool correspondant à l'architecture retenue.

### Étape 6 : Configurer MetalLB et Ingress

**MetalLB**

MetalLB permet d'attribuer des adresses IP aux services Kubernetes de type `LoadBalancer`.

Appliquer la configuration :

```bash
kubectl apply -f metallb.yml
```

Le pool d'adresses IP prévu dans le projet est :

```text
192.168.56.240 - 192.168.56.250
```

Vérifier les services :

```bash
kubectl get services -A
```

**Ingress avec Traefik**

Traefik permet de router les requêtes HTTP vers les services applicatifs.

Les règles de routage prévues sont :

| Chemin | Destination |
|---|---|
| `/` | Frontend |
| `/api` | API |

Déployer la configuration :

```bash
kubectl apply -f ingress.yml
```

Vérifier l'Ingress :

```bash
kubectl get ingress
```

Traefik doit être installé et opérationnel avant d'utiliser ces règles de routage.

### Étape 7 : Configurer le stockage persistant

Les Persistent Volumes permettent de conserver les données PostgreSQL indépendamment du cycle de vie des Pods.

Appliquer le manifeste :

```bash
kubectl apply -f pv.yaml
```

Vérifier les volumes :

```bash
kubectl get pv
kubectl get pvc
```

Pour l'architecture Master/Slave, vérifier également les ressources de stockage définies dans `postgres-master-slave/pv.yaml`.

### Étape 8 : Configurer les règles réseau

Les Network Policies permettent de contrôler les communications entre les composants applicatifs.

Appliquer la configuration :

```bash
kubectl apply -f network_policy.yaml
```

Vérifier les règles :

```bash
kubectl get networkpolicies
```

### Étape 9 : Configurer l'autoscaling avec HPA

Deux fichiers sont prévus :

- `hpa-api.yaml` : autoscaling de l'API.
- `hpa-front.yaml` : autoscaling du frontend.

Appliquer les configurations :

```bash
kubectl apply -f hpa-api.yaml
kubectl apply -f hpa-front.yaml
```

Vérifier les ressources :

```bash
kubectl get hpa
```

L'autoscaling nécessite notamment la disponibilité de Metrics Server et la configuration de métriques adaptées.

### Étape 10 : Déployer l'application avec Helm

Le projet dispose d'un Chart Helm personnalisé situé dans le dossier `ma_chart/`.

**Vérifier le Chart :**

```bash
helm lint ./ma_chart
```

**Visualiser les manifestes générés :**

```bash
helm template mon-application ./ma_chart
```

**Installer l'application :**

```bash
helm install mon-application ./ma_chart
```

**Vérifier le déploiement :**

```bash
helm list
kubectl get deployments
kubectl get services
kubectl get pods
```

**Mettre à jour le déploiement :**

```bash
helm upgrade mon-application ./ma_chart
```

**Désinstaller l'application :**

```bash
helm uninstall mon-application
```

Le chart Helm regroupe les templates et les paramètres de déploiement du frontend, de l'API et des autres ressources définies dans `ma_chart/templates/`.

> Attention : les manifestes Kubernetes présents à la racine et les templates Helm peuvent définir des ressources similaires. Il est préférable de choisir une méthode de déploiement cohérente afin d'éviter les doublons et les conflits de gestion.

---

## 📈 Autoscaling avec HPA

Le projet intègre **Horizontal Pod Autoscaler (HPA)** afin d'adapter automatiquement le nombre de Pods en fonction de la consommation des ressources.

Deux configurations sont prévues :

- `hpa-api.yaml` : autoscaling de l'API.
- `hpa-front.yaml` : autoscaling du frontend.

L'HPA permet notamment :

- D'augmenter le nombre de Pods lorsque la charge augmente.
- De réduire le nombre de Pods lorsque la charge diminue.
- D'améliorer la capacité de traitement des applications.
- D'utiliser plus efficacement les ressources du cluster.

Consulter les ressources HPA :

```bash
kubectl get hpa
```

Suivre leur fonctionnement :

```bash
kubectl describe hpa
```

L'autoscaling nécessite notamment Metrics Server, des métriques disponibles et des ressources correctement configurées dans les déploiements.

---

## 🔐 Sécurité et gestion des ressources

Plusieurs mécanismes Kubernetes sont intégrés au projet pour améliorer la sécurité et faciliter la gestion de l'infrastructure.

### Secrets

Les Secrets Kubernetes permettent de stocker les informations sensibles nécessaires aux applications, notamment les identifiants de connexion à PostgreSQL.

Fichier concerné :

```text
secrets.yaml
```

### ConfigMaps

Les ConfigMaps permettent de centraliser les paramètres applicatifs et les configurations non sensibles.

Elles facilitent la modification des paramètres sans devoir intégrer directement ces informations dans les images de conteneurs.

### Network Policies

Les Network Policies permettent de limiter les communications réseau entre les Pods et de définir les flux autorisés.

### RBAC

Le mécanisme RBAC permet de contrôler les permissions accordées aux utilisateurs, aux comptes de service et aux runners Kubernetes.

### Persistent Volumes

Les Persistent Volumes assurent la persistance des données PostgreSQL et évitent leur perte lors du remplacement des Pods, sous réserve de la configuration du stockage.

Ces mécanismes permettent de mieux contrôler les accès, les communications et la configuration de l'application.

---

## 🔄 CI/CD avec GitHub Actions

Le projet comprend un dossier `ci_cd/` dédié à la configuration des runners Kubernetes utilisés dans le cadre de l'intégration et du déploiement continus.

L'objectif est de permettre l'exécution de tâches CI/CD dans l'environnement Kubernetes.

### 1. Organisation des fichiers

```text
ci_cd/
│
├── runner-rbac.yaml
└── runner-values.yaml
```

### 2. runner-values.yaml

Ce fichier contient les paramètres de configuration du runner et de son environnement.

Il peut notamment définir :

- Le dépôt GitHub associé.
- Le nom du Runner Scale Set.
- Le nombre minimum et maximum de runners.
- L'image du runner.
- Les ressources CPU et mémoire.
- Le ServiceAccount utilisé pour les opérations Kubernetes.

### 3. runner-rbac.yaml

Ce fichier configure les autorisations Kubernetes nécessaires au runner à travers le mécanisme RBAC.

Il permet de définir les permissions accordées au compte de service utilisé par le runner.

### 4. Fonctionnement général

Le processus CI/CD vise à automatiser les différentes étapes :

1. Modification du code source.
2. Push des modifications sur GitHub.
3. Déclenchement du workflow GitHub Actions.
4. Attribution d'un runner Kubernetes.
5. Exécution des tâches CI/CD.
6. Construction des images Docker.
7. Publication des images dans un registre.
8. Déploiement ou mise à jour des applications sur Kubernetes avec Helm.

La configuration complète du workflow dépend également des fichiers présents dans le dépôt applicatif associé.

---

## 🔍 Vérification et supervision

Quelques commandes utiles pour contrôler le fonctionnement du cluster et des applications.

**État des nœuds :**

```bash
kubectl get nodes -o wide
```

**État des Pods :**

```bash
kubectl get pods -A
```

**État des Services :**

```bash
kubectl get services -A
```

**État des déploiements :**

```bash
kubectl get deployments -A
```

**État des Ingress :**

```bash
kubectl get ingress -A
```

**État des volumes persistants :**

```bash
kubectl get pv
kubectl get pvc -A
```

**État des HPA :**

```bash
kubectl get hpa -A
```

**État des Network Policies :**

```bash
kubectl get networkpolicies -A
```

**Informations sur un Pod :**

```bash
kubectl describe pod NOM_DU_POD
```

**Consultation des logs :**

```bash
kubectl logs NOM_DU_POD
```

**Historique Helm :**

```bash
helm history mon-application
```

**Vérification des ressources Helm :**

```bash
helm list -A
```

---

## 🧹 Arrêt de l'infrastructure

Pour arrêter les machines virtuelles :

```bash
vagrant halt
```

Pour redémarrer les machines virtuelles :

```bash
vagrant up
```

Pour supprimer les machines virtuelles :

```bash
vagrant destroy -f
```

> Attention : la suppression des machines virtuelles peut entraîner la perte des données stockées localement dans celles-ci, notamment les données PostgreSQL si elles ne sont pas sauvegardées ailleurs.

---

## ⚠️ Remarques importantes

- Adapter les adresses IP de MetalLB en fonction du réseau utilisé.
- Vérifier que les images Docker sont accessibles depuis les nœuds Kubernetes.
- Configurer correctement les Secrets avant le déploiement.
- Ne jamais publier de mots de passe ou de tokens GitHub dans un dépôt public.
- Vérifier la disponibilité du stockage avant de déployer PostgreSQL.
- Vérifier que Traefik est installé et opérationnel avant d'utiliser l'Ingress.
- Vérifier que Metrics Server est disponible pour l'autoscaling HPA.
- Vérifier la configuration de la réplication PostgreSQL entre Master et Slave.
- Vérifier que Pgpool utilise les bons Services et les bonnes informations de connexion.
- Ne pas considérer la réplication comme un mécanisme de basculement automatique sans configuration supplémentaire.
- Adapter les paramètres Helm dans `ma_chart/values.yaml` selon l'environnement cible.
- Éviter de déployer simultanément des ressources identiques avec Helm et des manifestes YAML indépendants.
- Le dossier `.vagrant/` contient des données locales générées par Vagrant et n'est pas nécessaire pour reconstruire l'infrastructure depuis zéro.

---

## 👨‍💻 Auteur

**Thiami**

GitHub : https://github.com/thiami

Dépôt du projet : https://github.com/thiami/Projet_Kubernetes_HELM

---

## 📜 Licence

Ce projet est réalisé dans un cadre pédagogique et de mise en pratique des technologies DevOps, Kubernetes, Helm et PostgreSQL.

Toute réutilisation est possible sous réserve de respecter les conditions définies par l'auteur.