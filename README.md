# 🚀 Projet Kubernetes & Helm : application web avec PostgreSQL maître-réplica

Déploiement d'une application web conteneurisée (frontend + API Django) sur un **cluster Kubernetes multi-nœuds**, avec une base **PostgreSQL répliquée** derrière **Pgpool** (écritures vers le maître, lectures réparties), un packaging **Helm** avec **hooks de sauvegarde**, et une chaîne **CI/CD GitHub Actions** dont le déploiement est exécuté par un runner dans le cluster.

![Vue d'ensemble du projet](image-4.png)
![Applications déployées sur le cluster](image-5.png)

## Sommaire

1. [Ce que démontre le projet](#ce-que-démontre-le-projet)
2. [Architecture](#architecture)
3. [PostgreSQL maître-réplica et Pgpool](#postgresql-maître-réplica-et-pgpool)
4. [Installation pas à pas](#installation-pas-à-pas)
5. [Chart Helm et hooks](#chart-helm-et-hooks)
6. [CI/CD avec GitHub Actions](#cicd-avec-github-actions)
7. [Autoscaling, sécurité et stockage](#autoscaling-sécurité-et-stockage)
8. [Vérification et supervision](#vérification-et-supervision)
9. [Structure du dépôt](#structure-du-dépôt)
10. [Limites et pistes d'amélioration](#limites-et-pistes-damélioration)
11. [Arrêt et nettoyage](#arrêt-et-nettoyage)

---

## Ce que démontre le projet

| Domaine | Réalisation |
|---|---|
| Infrastructure | Cluster de 3 VM créé avec Vagrant, initialisé avec kubeadm, runtime containerd, réseau Flannel |
| Applications | Frontend et API indépendants, images Docker publiées sur Docker Hub |
| Base de données | PostgreSQL 16 : 1 maître + 1 réplica en *streaming replication* |
| Accès à la base | Pgpool comme point d'entrée unique : écritures sur le maître, lectures réparties sur les deux nœuds |
| Packaging | Chart Helm, ConfigMaps et sauvegardes automatisées par **hooks** (`pre-upgrade` / `post-upgrade`) |
| Exposition | MetalLB (adresses IP externes) et Traefik (Ingress HTTP) |
| Résilience | HPA, Persistent Volumes, sondes de disponibilité |
| Sécurité | Network Policies, RBAC, runners éphémères à droits limités |
| CI/CD | GitHub Actions + Actions Runner Controller (ARC) dans le cluster |

---

## Architecture

### Le cluster

| Nœud | Adresse IP | Rôle |
|---|---|---|
| `k8s-master` | 192.168.56.101 | Control plane |
| `k8s-worker1` | 192.168.56.102 | Worker |
| `k8s-worker2` | 192.168.56.103 | Worker |

| Composant | Technologie |
|---|---|
| Virtualisation / provisionnement | VirtualBox / Vagrant |
| Système | Ubuntu 22.04 |
| Kubernetes | 1.31 (kubeadm) |
| Runtime | containerd |
| Réseau des Pods | Flannel, CIDR `10.244.0.0/16` |
| Ingress / LoadBalancer | Traefik / MetalLB (pool `192.168.56.240-250`) |

### Les flux applicatifs

```text
                         Utilisateur
                              │
                MetalLB (192.168.56.240-250)
                              │
                       Traefik (Ingress)
                    ┌─────────┴─────────┐
                    │ /                 │ /api
                    ▼                   ▼
              front-service  ───►  api-service
                    │                   │
                    └─────────┬─────────┘
                              ▼
                  postgres-service  (Pgpool)
                 ┌────────────┴─────────────┐
        écritures│                          │lectures (réparties)
                 ▼                          ▼
        postgres-primary-0 ──WAL──► postgres-replica-0
          (lecture/écriture)          (lecture seule)
```

Le frontend et l'API (deux applications Django) sont configurés avec les mêmes variables `DATABASE_*` : elles parlent toutes les deux à `postgres-service`, c'est-à-dire à **Pgpool**, sans rien savoir de la réplication. Le frontend appelle l'API par `http://api-service:8000/api/`.

### Les Services Kubernetes

| Service | Rôle | Port |
|---|---|---|
| `front-service` | Frontend | 8000 |
| `api-service` | API | 8000 |
| `postgres-service` | **Pgpool**, seule adresse utilisée par les applications | 5432 |
| `postgres-primary` | Accès direct au maître (clonage du réplica, sauvegardes) | 5432 |
| `postgres-headless` | Noms DNS stables des pods (`postgres-primary-0.postgres-headless`...) | 5432 |

> **Namespaces** : PostgreSQL et Pgpool sont dans `mon-space`, la chart Helm est installée dans `default`. Les applications utilisent donc le nom qualifié `postgres-service.mon-space`. Le nom court ne se résout que dans le namespace du service.

---

## PostgreSQL maître-réplica et Pgpool

### Comment la réplication fonctionne

Elle est entièrement gérée par PostgreSQL ; Kubernetes ne fournit que les pods et les adresses réseau.

1. Le maître (`postgres-primary`, StatefulSet) exécute au premier démarrage un script d'initialisation qui crée le rôle `replicator` (droit `REPLICATION`) et autorise la réplication dans `pg_hba.conf`.
2. Le réplica (`postgres-replica`, StatefulSet) démarre avec un `initContainer` qui fait une copie complète du maître avec `pg_basebackup -R`. L'option `-R` crée `standby.signal` (démarrage en mode suiveur) et `primary_conninfo` (adresse du maître).
3. Une fois démarré, le réplica ouvre une connexion permanente vers le maître. Le maître lui envoie en continu son journal (**WAL**), que le réplica rejoue : les deux bases restent identiques, avec un retard de quelques millisecondes (réplication asynchrone).
4. `wal_keep_size=256MB` conserve assez de WAL pour qu'un réplica brièvement déconnecté puisse rattraper son retard.

Le réplica est en **lecture seule** : PostgreSQL rejette toute écriture avec `cannot execute INSERT in a read-only transaction`.

### Rôle de Pgpool

Pgpool analyse chaque requête SQL (le texte, pas la méthode HTTP) et décide du nœud :

| Paramètre | Effet |
|---|---|
| `backend_clustering_mode = 'streaming_replication'` | Pgpool sait qu'il y a un maître et des réplicas |
| `load_balance_mode = on` et `statement_level_load_balance = on` | Chaque `SELECT` est réparti individuellement |
| `disable_load_balance_on_write = 'transaction'` | Après une écriture, le reste de la transaction reste sur le maître |
| `delay_threshold` | Un réplica trop en retard n'est plus utilisé pour les lectures |
| `backend_flag = '...DISALLOW_TO_FAILOVER'` | Bascule automatique **désactivée** (voir [limites](#limites-et-pistes-damélioration)) |
| `log_per_node_statement = on` | Journalise le nœud choisi pour chaque requête |

Les applications ne changent pas : seule la valeur de `DATABASE_HOST` pointe vers Pgpool.

### Déploiement

L'ordre compte : le réplica clone le maître, donc le maître doit être prêt avant, et Pgpool attend les deux bases.

```bash
kubectl create namespace mon-space

# Volumes (objets globaux, sans namespace)
kubectl apply -f postgres-master-slave/pv.yaml

# Configuration et services (postgres-headless, postgres-primary)
kubectl apply -n mon-space -f postgres-master-slave/configmap.yaml
kubectl apply -n mon-space -f postgres-master-slave/service.yaml

# Maître, puis réplica, puis Pgpool
kubectl apply -n mon-space -f postgres-master-slave/postgres-master.yaml
kubectl rollout status sts/postgres-primary -n mon-space --timeout=300s

kubectl apply -n mon-space -f postgres-master-slave/replicat.yaml
kubectl rollout status sts/postgres-replica -n mon-space --timeout=600s

kubectl apply -n mon-space -f postgres-master-slave/pgpool.yaml
kubectl rollout status deploy/pgpool -n mon-space --timeout=300s

kubectl get pods -o wide -n mon-space
```

![Pods PostgreSQL maître, réplica et Pgpool en Running](image-3.png)

Points d'attention :

- Le `storageClassName` des PVC et des PV doit être identique (`manual`), et le `claimRef` de chaque PV doit viser le bon namespace (`mon-space`).
- Les volumes sont des `hostPath` : chaque pod doit rester sur son nœud (`nodeSelector`), sinon il retrouve un dossier vide. Le maître est sur `k8s-worker2`, le réplica sur `k8s-worker1`.
- Un `hostPath` est créé en `root` : un `initContainer fix-perms` (ou `chown 999:999`) est nécessaire pour que le réplica, qui tourne en utilisateur 999, puisse écrire.
- L'image Pgpool est `pgpool/pgpool` et son binaire se trouve dans `/opt/pgpool-II/bin/pgpool` : utilisez ce chemin complet dans `command` et épinglez un tag de version plutôt que `latest`.
- Le service `postgres-service` est défini dans `pgpool.yaml`, **pas** dans `service.yaml`, pour éviter un doublon.

### Vérifier le fonctionnement

**1. La réplication est active :**

```bash
kubectl exec -n mon-space postgres-primary-0 -- \
  psql -U ibra -d mabase -c "SELECT client_addr, state FROM pg_stat_replication;"
# attendu : 1 ligne, state = streaming
```

**2. Le réplica est en lecture seule :**

```bash
kubectl exec -n mon-space postgres-replica-0 -- psql -U ibra -d mabase -tA -c "SELECT pg_is_in_recovery();"
# attendu : t
kubectl exec -n mon-space postgres-replica-0 -- psql -U ibra -d mabase -c "CREATE TABLE x(id int);"
# attendu : ERROR: cannot execute CREATE TABLE in a read-only transaction
```

**3. Pgpool voit les deux nœuds :**

```bash
kubectl run psql --rm -it --restart=Never -n mon-space --image=postgres:16 \
  --env PGPASSWORD=ibra -- psql -h postgres-service -U ibra -d mabase -c "SHOW pool_nodes;"
# attendu : 2 lignes "up", l'une "primary", l'autre "standby"
```

**4. Les écritures vont au maître, les lectures sont réparties :**

```bash
# Ecritures par nœud (attendu : uniquement le nœud 0)
kubectl logs -n mon-space deploy/pgpool --tail=10000 \
  | grep -E "statement: (INSERT|UPDATE|DELETE)" | grep -o "DB node id: [0-9]" | sort | uniq -c

# Lectures par nœud (attendu : nœuds 0 et 1)
kubectl logs -n mon-space deploy/pgpool --tail=10000 \
  | grep 'statement: SELECT "' | grep -o "DB node id: [0-9]" | sort | uniq -c
```

Résultat observé pendant les tests :

| Type de requête | Nœud 0 (maître) | Nœud 1 (réplica) |
|---|---|---|
| Écritures (`INSERT`, `UPDATE`, `DELETE`) | 69 | **0** |
| Lectures (`SELECT`) | 2217 | 2133 |

**Pourquoi c'est une preuve :** le réplica ne peut physiquement pas accepter d'écriture (test 2). Toutes les écritures passées par Pgpool ont réussi : elles ont donc été exécutées par le maître. Les logs de Pgpool le confirment nœud par nœud.

**5. Les données écrites sur le maître arrivent sur le réplica :**

```bash
kubectl exec -n mon-space postgres-primary-0 -- psql -U ibra -d mabase -c "SELECT count(*) FROM public_activite;"
kubectl exec -n mon-space postgres-replica-0 -- psql -U ibra -d mabase -c "SELECT count(*) FROM public_activite;"
```

---

## Installation pas à pas

### Prérequis

- VirtualBox, Vagrant, Git, Helm 3, kubectl.
- Au moins **6 Go de RAM** pour les VM (8 Go recommandés) et si possible 2 vCPU par worker : un cluster sous-dimensionné produit des erreurs `Insufficient cpu`.
- Une connexion Internet (images, charts).

### 1. Cloner le dépôt

```bash
git clone https://github.com/thiami/Projet_Kubernetes_HELM.git
cd Projet_Kubernetes_HELM
```

### 2. Créer le cluster

```bash
vagrant up
```

Le `Vagrantfile` crée les trois VM, installe containerd, kubeadm, kubelet et kubectl, initialise le cluster, installe Flannel et joint les workers (`join.sh`).

### 3. Vérifier le cluster

```bash
vagrant ssh k8s-master
kubectl get nodes -o wide        # 3 nœuds Ready
kubectl get pods -n kube-system  # composants système Running
```

### 4. Réseau externe : MetalLB et Traefik

```bash
kubectl apply -f metallb.yml     # pool 192.168.56.240-250 : à adapter à votre réseau
```

Installez Traefik (Helm ou manifestes) et vérifiez qu'il est `Running` avant de créer l'Ingress.

### 5. Metrics Server

Il est nécessaire pour les HPA : vérifiez `kubectl top nodes` avant de les appliquer.

### 6. PostgreSQL maître-réplica et Pgpool

Voir la section [Déploiement](#déploiement) ci-dessus.

> Le dépôt contient aussi un PostgreSQL simple (`postgresql.yaml` et `pv.yaml` à la racine, et `ma_chart/templates/postgresql.yaml`). C'est l'alternative **sans réplication** : ne la déployez pas en même temps que l'architecture maître-réplica, sinon deux services `postgres-service` se font concurrence.

### 7. Déployer l'application avec Helm

```bash
helm lint ./ma_chart
helm template mon-application ./ma_chart > /dev/null          # contrôle du rendu
helm install mon-application ./ma_chart \
  --set database.host=postgres-service.mon-space \
  --set postgresql.enabled=false
```

La base est vide au premier démarrage. Faites **l'une** des deux options, pas les deux :

```bash
# A : appliquer les migrations Django
kubectl exec deploy/front -- python manage.py migrate

# B : restaurer un dump dans le maître (jamais dans le réplica)
kubectl exec -i -n mon-space postgres-primary-0 -- psql -U ibra -d mabase < ma_base_dump.sql
```

Puis redémarrez les applications : `kubectl rollout restart deploy/api deploy/front`.

### 8. Ingress

L'Ingress est défini dans la chart (`ma_chart/templates/ingress.yaml`). Le fichier `ingress.yml` à la racine en est l'équivalent en manifeste brut : n'utilisez **qu'un seul** des deux.

```bash
kubectl apply -f ingress.yml     # seulement si l'Ingress n'est pas déjà géré par la chart
kubectl get ingress
```

| Chemin | Destination |
|---|---|
| `/` | Frontend |
| `/api` | API |

### 9. Autoscaling et règles réseau

```bash
kubectl apply -f hpa-api.yaml -f hpa-front.yaml
kubectl apply -f network_policy.yaml
```

### 10. Accéder à l'application

```bash
kubectl get svc -A | grep LoadBalancer     # adresse attribuée par MetalLB
kubectl port-forward svc/front-service 8000:8000    # accès local de test
```

![Application accessible dans le navigateur](image.png)

---

## Chart Helm et hooks

La chart `ma_chart/` déploie le frontend, l'API, leur configuration et l'Ingress. L'hôte de la base et l'activation du PostgreSQL simple sont paramétrables :

```yaml
# values.yaml
database:
  host: postgres-service.mon-space
  name: mabase
  user: ibra
  port: "5432"

postgresql:
  enabled: false     # la base est fournie par postgres-master-slave/
```

| Fichier de la chart | Rôle |
|---|---|
| `templates/api.yaml` | Deployment et Service de l'API |
| `templates/front.yaml` | Deployment et Service du frontend |
| `templates/configmap.yaml` | Configuration de connexion à la base |
| `templates/ingress.yaml` | Routage HTTP |
| `templates/postgresql.yaml` | PostgreSQL simple, optionnel (`postgresql.enabled`) |
| `templates/_helpers.tpl` | Fonctions de templating communes |

### Hooks Helm

Les hooks exécutent des ressources à des moments précis du cycle de vie d'une release.

| Hook | Ressource | Rôle |
|---|---|---|
| `pre-install`, `pre-upgrade` (poids -5) | ConfigMap de connexion | Crée la configuration avant les Deployments |
| `pre-upgrade` | Job de sauvegarde | `pg_dump` **avant** la mise à jour |
| `post-install`, `post-upgrade` | ConfigMap d'information de release | Enregistre révision, version de la chart et date |
| `post-upgrade` | Job de sauvegarde | `pg_dump` **après** la mise à jour |

Si la sauvegarde `pre-upgrade` échoue, **la mise à jour est annulée** : on ne met rien à jour sans sauvegarde. Les sauvegardes se connectent directement au maître (`postgres-primary`), pas à Pgpool, car un `pg_dump` ne doit pas voir ses lectures réparties entre deux nœuds en cours de route.

```bash
helm upgrade mon-application ./ma_chart
kubectl get jobs
kubectl logs job/mon-application-backup-pre
ls -lh /mnt/data/backups        # sur k8s-worker1 : 2 fichiers .sql par mise à jour
```

**Restaurer une sauvegarde :**

```bash
kubectl exec -i -n mon-space postgres-primary-0 -- \
  psql -U ibra -d mabase < mon-application-rev15-pre-AAAAMMJJ-HHMMSS.sql
```

Seules les 5 dernières sauvegardes sont conservées. Elles sont stockées sur un seul nœud : copiez-les hors du cluster pour une vraie protection.

### Commandes Helm courantes

```bash
helm list -A
helm history mon-application
helm upgrade mon-application ./ma_chart
helm rollback mon-application 1
helm uninstall mon-application
```

---

## CI/CD avec GitHub Actions

### Le pipeline

```text
 git push main
      │
      ▼
 ┌────────────┐   ┌──────────────────────┐   ┌───────────────────────────┐
 │   test     │──►│  build (api + front) │──►│  deploy                   │
 │ helm lint  │   │  docker build + push │   │  helm upgrade --atomic    │
 │ (GitHub)   │   │  tag = SHA (GitHub)  │   │  (runner dans le cluster) │
 └────────────┘   └──────────────────────┘   └───────────────────────────┘
```

| Job | Où il s'exécute | Rôle |
|---|---|---|
| `test` | Runner GitHub | `helm lint` et `helm template` |
| `build` | Runner GitHub | Construit les images `api` et `front` (en parallèle), tag = SHA du commit, push sur Docker Hub |
| `deploy` | **Runner du cluster** (`k8s-runners`) | `helm upgrade --install --atomic` avec les nouveaux tags |

**Pourquoi ce découpage ?** Construire des images Docker dans un pod demande un démon Docker (Docker-in-Docker, privilèges élevés), alors que les nœuds utilisent containerd, et les workers manquent de CPU. Le runner du cluster est réservé à ce qui doit se faire *dans* le cluster : le déploiement. Il n'ouvre aucun port entrant : il interroge GitHub (modèle *pull*), ce qui convient à un cluster sur réseau privé.

**Pourquoi un tag SHA ?** Il rend chaque image traçable jusqu'au commit, ne change jamais de contenu, et force un vrai redéploiement (un tag fixe comme `v1.0.0` ne relance pas toujours les pods). `--atomic` annule la release si le déploiement échoue, et les hooks de sauvegarde encadrent chaque mise en production.

Le fichier de workflow se place dans `.github/workflows/` du dépôt auquel le runner est rattaché (`githubConfigUrl` dans `ci_cd/runner-values.yaml`) et utilise `runs-on: k8s-runners` pour le job `deploy`.

### Installer le runner (ARC)

Fichiers : `ci_cd/runner-rbac.yaml` (ServiceAccount et droits) et `ci_cd/runner-values.yaml` (configuration du runner).

```bash
# 1. Contrôleur ARC
helm install arc --namespace arc-systems --create-namespace \
  oci://ghcr.io/actions/actions-runner-controller-charts/gha-runner-scale-set-controller

# 2. Namespace, jeton GitHub (scope "repo") et droits du runner
kubectl create namespace arc-runners
kubectl create secret generic github-pat -n arc-runners \
  --from-literal=github_token='<VOTRE_JETON>'
kubectl apply -f ci_cd/runner-rbac.yaml

# 3. Le runner : le nom "k8s-runners" est celui utilisé dans "runs-on:"
helm install k8s-runners --namespace arc-runners -f ci_cd/runner-values.yaml \
  oci://ghcr.io/actions/actions-runner-controller-charts/gha-runner-scale-set
```

`minRunners: 0` : aucun pod au repos, un pod runner **éphémère** est créé pour chaque job puis supprimé.

Secrets du dépôt à créer (Settings → Secrets and variables → Actions) : `DOCKERHUB_USERNAME` et `DOCKERHUB_TOKEN`.

### Précautions

- Utilisez un **dépôt privé** : un runner exécute le code du dépôt, et une pull request venant d'un fork pourrait lancer du code arbitraire dans le cluster. Le job `deploy` est limité à la branche `main`.
- Le runner n'a que le rôle `edit` sur le namespace de la chart (moindre privilège).
- Ne publiez jamais de jeton ni de mot de passe dans le dépôt.

---

## Autoscaling, sécurité et stockage

**HPA** (`hpa-api.yaml`, `hpa-front.yaml`) : ajuste le nombre de pods selon la charge CPU. Il nécessite Metrics Server et des `resources.requests` définies dans les Deployments.

```bash
kubectl get hpa
kubectl describe hpa
```

**ConfigMaps** : les paramètres de connexion à la base sont centralisés dans un ConfigMap et injectés dans les pods, ce qui évite de les figer dans les images. Les mots de passe présents dans les manifestes et les `values.yaml` sont des valeurs de démonstration : en conditions réelles, utilisez des Secrets non versionnés ou chiffrés (Sealed Secrets, SOPS).

**Network Policies** (`network_policy.yaml`) : limitent les communications entre pods aux flux nécessaires.

**RBAC** (`ci_cd/runner-rbac.yaml`) : compte de service à droits limités pour le runner.

**Persistent Volumes** : conservent les données PostgreSQL au-delà de la vie des pods (`postgres-master-slave/pv.yaml` pour le maître et le réplica, `pv.yaml` à la racine pour le PostgreSQL simple). Ce sont des `hostPath`, donc liés à un nœud (voir [limites](#limites-et-pistes-damélioration)).

---

## Vérification et supervision

```bash
kubectl get nodes -o wide
kubectl get pods -A -o wide
kubectl get svc,ingress -A
kubectl get pv,pvc -A
kubectl get hpa,networkpolicies -A
kubectl describe pod <POD>
kubectl logs <POD> [-c <CONTENEUR>] [--previous]
helm list -A
```

Les pods PostgreSQL ont des conteneurs d'initialisation : pour voir le clonage du réplica, utilisez `-c clone-primary` (`kubectl logs postgres-replica-0 -n mon-space -c clone-primary`).

---

## Structure du dépôt

```text
.
├── Vagrantfile                  # Création des 3 VM
├── join.sh                      # Jonction des workers au cluster
├── metallb.yml                  # Pool d'adresses MetalLB
├── ingress.yml                  # Routage HTTP (équivalent brut de l'Ingress de la chart)
├── pv.yaml                      # Stockage persistant (PostgreSQL simple)
├── postgresql.yaml              # PostgreSQL simple (alternative sans réplication)
├── hpa-api.yaml                 # Autoscaling de l'API
├── hpa-front.yaml               # Autoscaling du frontend
├── network_policy.yaml          # Règles réseau
├── ma_chart/                    # Chart Helm de l'application
│   ├── Chart.yaml
│   ├── values.yaml
│   └── templates/
│       ├── _helpers.tpl
│       ├── api.yaml
│       ├── front.yaml
│       ├── configmap.yaml
│       ├── ingress.yaml
│       └── postgresql.yaml
├── postgres-master-slave/       # PostgreSQL maître-réplica + Pgpool
│   ├── postgres-master.yaml     # Maître (StatefulSet)
│   ├── replicat.yaml            # Réplica (StatefulSet)
│   ├── pgpool.yaml              # Pgpool + service postgres-service
│   ├── configmap.yaml           # Configuration et script d'initialisation
│   ├── pv.yaml                  # Volumes du maître et du réplica
│   └── service.yaml             # postgres-headless, postgres-primary
├── ci_cd/
│   ├── runner-rbac.yaml         # Droits du runner
│   └── runner-values.yaml       # Configuration du runner ARC
├── NOTES.txt
└── README.md
```

Les fichiers `image*.png` illustrent ce document. Le dossier `.vagrant/` contient l'état local de Vagrant : il n'est pas nécessaire pour reconstruire l'infrastructure et doit figurer dans `.gitignore`, avec les fichiers temporaires d'éditeur (`*.swp`).

---

## Limites et pistes d'amélioration

**Limites actuelles**

- **Pas de bascule automatique.** La réplication copie les données, mais si le maître tombe, aucun réplica n'est promu tout seul (`DISALLOW_TO_FAILOVER`) : les écritures échouent jusqu'à une intervention manuelle. Les lectures continuent sur le réplica.
- **Pgpool est un point unique de passage** (1 réplica de Deployment, sans état). Passer à 2 réplicas réduit le risque si les ressources le permettent.
- **Réplication asynchrone** : une lecture qui suit immédiatement une écriture peut tomber sur le réplica avant qu'il ait reçu la donnée. Si cela perturbe l'application (session non reconnue juste après une connexion), mettre `load_balance_mode = off` dans le ConfigMap de Pgpool envoie tout au maître.
- **`hostPath`** : les données sont liées à un nœud et à un dossier ; la perte du nœud entraîne la perte des données et des sauvegardes locales.
- **Mots de passe de démonstration** présents dans les manifestes.

**Pistes**

- Bascule automatique : scripts `failover_command` / `follow_primary_command` de Pgpool, ou **Patroni**, ou un opérateur (**CloudNativePG**) qui gère aussi l'élection et le *split-brain*.
- **GitOps** avec Argo CD (état voulu dans Git, retour arrière par `git revert`).
- Étape `python manage.py test` avec une base PostgreSQL de test dans la CI, et scans Trivy / Gitleaks.
- Secrets chiffrés (Sealed Secrets, SOPS).
- Observabilité : Prometheus, Grafana et un tableau de bord du retard de réplication.
- Stockage réseau (NFS, Longhorn) à la place de `hostPath`.

---

## Arrêt et nettoyage

```bash
vagrant halt                  # arrêter les VM
vagrant up                    # les redémarrer
vagrant destroy -f            # supprimer les VM
```

> ⚠️ `vagrant destroy` supprime les VM et donc les données stockées dessus (volumes `hostPath`, sauvegardes locales). Exportez vos sauvegardes avant.

Pour retirer uniquement l'application :

```bash
helm uninstall mon-application
kubectl delete namespace mon-space      # supprime PostgreSQL et Pgpool (les PV en Retain gardent les données sur disque)
```

---

## Technologies

VirtualBox · Vagrant · Ubuntu 22.04 · Docker · Kubernetes 1.31 · kubeadm · containerd · Flannel · Helm · PostgreSQL 16 · Pgpool-II · Traefik · MetalLB · HPA · Metrics Server · Network Policies · RBAC · GitHub Actions · Actions Runner Controller

---

## Auteur

**Thiami**