\<div *align*="center">



**# 🚀 Plateforme web sur Kubernetes**



**### PostgreSQL maître-réplica · Pgpool · Helm · CI/CD GitHub Actions**



*\*Une application Django conteneurisée déployée sur un cluster Kubernetes multi-nœuds, de la création des machines virtuelles jusqu'au pipeline de déploiement.\**



![Kubernetes]\(https\://img.shields.io/badge/Kubernetes-1.31-326CE5?logo=kubernetes&logoColor=white)

![Helm]\(https\://img.shields.io/badge/Helm-3-0F1689?logo=helm&logoColor=white)

![Docker]\(https\://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)

![PostgreSQL]\(https\://img.shields.io/badge/PostgreSQL-16-4169E1?logo=postgresql&logoColor=white)

![Pgpool-II]\(https\://img.shields.io/badge/Pgpool--II-336791)

![GitHub Actions]\(https\://img.shields.io/badge/GitHub%20Actions-2088FF?logo=githubactions&logoColor=white)



![Vagrant]\(https\://img.shields.io/badge/Vagrant-1868F2?logo=vagrant&logoColor=white)

![VirtualBox]\(https\://img.shields.io/badge/VirtualBox-21416B?logo=virtualbox&logoColor=white)

![Traefik]\(https\://img.shields.io/badge/Traefik-24A1C1?logo=traefikproxy&logoColor=white)

![MetalLB]\(https\://img.shields.io/badge/MetalLB-0F1689)

![Django]\(https\://img.shields.io/badge/Django-092E20?logo=django&logoColor=white)

![Ubuntu]\(https\://img.shields.io/badge/Ubuntu-22.04-E95420?logo=ubuntu&logoColor=white)



\</div>





![Vue d'ensemble du projet]\(./images/image-4.png)

![Applications déployées sur le cluster]\(./images/image-5.png)



**---**



**## Sommaire**



1\. [Chiffres clés]\(#chiffres-clés)

2\. [Stack technique détaillée]\(#stack-technique-détaillée)

3\. [Compétences démontrées]\(#compétences-démontrées)

4\. [Architecture]\(#architecture)

5\. [Le parcours du projet]\(#le-parcours-du-projet)

6\. [Zoom : PostgreSQL maître-réplica et Pgpool]\(#zoom--postgresql-maître-réplica-et-pgpool)

7\. [Zoom : Helm et hooks de sauvegarde]\(#zoom--helm-et-hooks-de-sauvegarde)

8\. [Zoom : pipeline CI/CD]\(#zoom--pipeline-cicd)

9\. [Problèmes rencontrés et résolus]\(#problèmes-rencontrés-et-résolus)

10\. [Limites et évolutions]\(#limites-et-évolutions)

11\. [Structure du dépôt]\(#structure-du-dépôt)



**---**



**## Chiffres clés**



\| | |

\|---|---|

\| 🖥️ **\*\*3\*\*** nœuds Kubernetes | 1 control plane + 2 workers, créés automatiquement avec Vagrant |

\| 📦 **\*\*2\*\*** applications Django | Frontend et API, déployées et mises à l'échelle séparément |

\| 🗄️ **\*\*1 + 1\*\*** serveurs PostgreSQL | Un maître et un réplica en *\*streaming replication\** |

\| ✍️ **\*\*69 / 69\*\*** écritures sur le maître | Aucune écriture sur le réplica (mesuré dans les logs de Pgpool) |

\| 📖 **\*\*2217 / 2133\*\*** lectures réparties | Environ 51 % sur le maître, 49 % sur le réplica |

\| 💾 **\*\*2\*\*** sauvegardes automatiques | Une avant et une après chaque mise à jour Helm |

\| 💤 **\*\*0\*\*** pod de CI au repos | Runners éphémères : un pod par job, supprimé ensuite |



**---**



**## Stack technique détaillée**



**### Infrastructure et virtualisation**



\| Technologie | Mise en œuvre dans le projet |

\|---|---|

\| **\*\*Vagrant\*\*** | \`Vagrantfile\` décrivant les 3 machines virtuelles ; tout le cluster se recrée avec \`vagrant up\` (*\*infrastructure as code\**) |

\| **\*\*VirtualBox\*\*** | Hyperviseur, réseau privé \`192.168.56.0/24\` entre les nœuds |

\| **\*\*Ubuntu 22.04\*\*** | Système des nœuds, préparé pour Kubernetes |

\| **\*\*Bash\*\*** | Script \`join.sh\` pour rattacher automatiquement les workers au cluster |



**### Orchestration Kubernetes**



\| Technologie | Mise en œuvre dans le projet |

\|---|---|

\| **\*\*Kubernetes 1.31\*\*** | Cluster multi-nœuds : 1 control plane, 2 workers |

\| **\*\*kubeadm\*\*** | Initialisation du control plane et jonction des workers |

\| **\*\*containerd\*\*** | Runtime de conteneurs (CRI) sur tous les nœuds |

\| **\*\*Flannel\*\*** | Plugin réseau (CNI) pour les pods, CIDR \`10.244.0.0/16\` |

\| **\*\*kubectl\*\*** | Exploitation quotidienne : \`logs\`, \`exec\`, \`describe\`, \`rollout\`, \`patch\`, \`port-forward\`, \`top\` |

\| **\*\*Headlamp\*\*** | Tableau de bord web du cluster, déployé dans \`kube-system\` |



**\*\*Objets Kubernetes manipulés :\*\*** Deployment, StatefulSet, Service (ClusterIP, headless, LoadBalancer), Ingress, ConfigMap, Secret, PersistentVolume, PersistentVolumeClaim, HorizontalPodAutoscaler, NetworkPolicy, ServiceAccount, Role/RoleBinding, Job, initContainers, sondes de disponibilité (*\*readiness probes\**), \`nodeSelector\`, \`resources.requests/limits\`.



**### Conteneurs et images**



\| Technologie | Mise en œuvre dans le projet |

\|---|---|

\| **\*\*Docker\*\*** | Conteneurisation du frontend et de l'API |

\| **\*\*Docker Compose\*\*** | Première version de la stack (Django api + front, PostgreSQL, Nginx en reverse proxy), point de départ avant la migration vers Kubernetes |

\| **\*\*Docker Hub\*\*** | Registre des images \`ithiam/myfront_k8\` et \`ithiam/myapi_k8\` |

\| **\*\*Nginx\*\*** | Reverse proxy de la stack Docker Compose |



**### Base de données**



\| Technologie | Mise en œuvre dans le projet |

\|---|---|

\| **\*\*PostgreSQL 16\*\*** | Réplication en continu (*\*streaming replication\**) : rôle \`replicator\`, règles \`pg_hba.conf\`, clonage avec \`pg_basebackup -R\`, \`standby.signal\`, \`wal_keep_size\`, supervision avec \`pg_stat_replication\` et \`pg_is_in_recovery()\` |

\| **\*\*Pgpool-II\*\*** | Point d'entrée unique : séparation lecture/écriture par analyse du SQL, répartition des \`SELECT\` (\`statement_level_load_balance\`), \`health_check\`, \`delay_threshold\`, authentification des clients (\`pool_hba.conf\`, \`pool_passwd\`) |

\| **\*\*StatefulSet + service headless\*\*** | Identité réseau stable des pods (\`postgres-primary-0\`, \`postgres-replica-0\`) |

\| **\*\*\`pg_dump\` / \`psql\`\*\*** | Sauvegardes automatiques et restauration |



**### Packaging et configuration**



\| Technologie | Mise en œuvre dans le projet |

\|---|---|

\| **\*\*Helm 3\*\*** | Chart \`ma_chart/\` : \`values.yaml\`, templates Go, \`\_helpers.tpl\`, activation conditionnelle d'un composant, \`helm lint\`, \`helm template\`, \`--atomic\`, \`rollback\` |

\| **\*\*Hooks Helm\*\*** | \`pre-install\`, \`pre-upgrade\`, \`post-install\`, \`post-upgrade\` avec poids d'ordonnancement et politiques de suppression |

\| **\*\*ConfigMaps et Secrets\*\*** | Paramètres de connexion à la base et identifiants séparés du code et des images |



**### Réseau et exposition**



\| Technologie | Mise en œuvre dans le projet |

\|---|---|

\| **\*\*MetalLB\*\*** | Adresses IP externes pour les services \`LoadBalancer\` en environnement *\*bare-metal\** (pool \`192.168.56.240-250\`) |

\| **\*\*Traefik\*\*** | Ingress controller : \`/\` vers le frontend, \`/api\` vers l'API |

\| **\*\*DNS interne Kubernetes\*\*** | Résolution entre namespaces (\`postgres-service.mon-space\`) |

\| **\*\*Network Policies\*\*** | Restriction des flux entre pods aux seuls échanges nécessaires |



**### Scalabilité et résilience**



\| Technologie | Mise en œuvre dans le projet |

\|---|---|

\| **\*\*HPA + Metrics Server\*\*** | Autoscaling horizontal du frontend et de l'API selon la charge CPU |

\| **\*\*PV / PVC (\`hostPath\`)\*\*** | Persistance des données PostgreSQL : \`storageClassName: manual\`, \`claimRef\` par volume, \`persistentVolumeReclaimPolicy: Retain\` |

\| **\*\*Requests / limits\*\*** | Dimensionnement des pods pour tenir dans un cluster à ressources limitées |

\| **\*\*Sondes et \`initContainers\`\*\*** | Ordre de démarrage maîtrisé (attente de la base avant les applications, clonage du réplica avant son démarrage) |



![alt text]\(./images/image-1.png)

![alt text]\(\<./images/Capture d’écran du 2026-12-24 18-51-52.png>)

![alt text]\(\<./images/Capture d’écran du 2026-12-24 18-51-10.png>)



**### Sécurité**



\| Technologie | Mise en œuvre dans le projet |

\|---|---|

\| **\*\*RBAC\*\*** | ServiceAccount et rôle \`edit\` limités à un namespace pour le runner de CI (moindre privilège) |

\| **\*\*Network Policies\*\*** | Segmentation réseau entre composants |

\| **\*\*Séparation configuration / secrets\*\*** | Aucun identifiant figé dans les images |

\| **\*\*Runners éphémères\*\*** | Chaque job s'exécute dans un pod neuf, supprimé ensuite |



**### CI/CD**



\| Technologie | Mise en œuvre dans le projet |

\|---|---|

\| **\*\*GitHub Actions\*\*** | Workflow en 3 jobs (\`test\`, \`build\`, \`deploy\`), *\*matrix\** pour construire l'API et le frontend en parallèle, secrets de dépôt |

\| **\*\*Actions Runner Controller (ARC)\*\*** | Runner auto-hébergé *\*dans\** le cluster, installé avec Helm : contrôleur et *\*runner scale set\** à mise à l'échelle zéro |

\| **\*\*Tags d'images = SHA du commit\*\*** | Traçabilité complète de chaque version déployée |



**### Application**



\| Technologie | Mise en œuvre dans le projet |

\|---|---|

\| **\*\*Python / Django\*\*** | Deux applications : un frontend et une API JSON, avec ORM et migrations |

\| **\*\*\`requests\`\*\*** | Le frontend appelle l'API par HTTP à travers le Service Kubernetes |



**---**



**## Compétences démontrées**



\| Domaine | Ce que le projet prouve |

\|---|---|

\| **\*\*Infrastructure as Code\*\*** | Un cluster entier décrit par un fichier et recréé en une commande |

\| **\*\*Administration Kubernetes\*\*** | Installation avec kubeadm, réseau, stockage, ordonnancement, droits, diagnostic de pods en échec |

\| **\*\*Haute disponibilité des données\*\*** | Réplication PostgreSQL, séparation lecture/écriture, stratégie de sauvegarde |

\| **\*\*Packaging et livraison\*\*** | Chart Helm paramétrable, hooks, mises à jour atomiques et retour arrière |

\| **\*\*Automatisation CI/CD\*\*** | Pipeline complet, runner auto-hébergé, déploiement sans ouvrir le cluster à l'extérieur |

\| **\*\*Sécurité\*\*** | Moindre privilège, segmentation réseau, runners éphémères |

\| **\*\*Résolution de problèmes\*\*** | Diagnostic méthodique par les logs et les événements (voir plus bas) |

\| **\*\*Rigueur de validation\*\*** | Chaque fonctionnalité prouvée par une mesure, pas seulement affirmée |



**---**



**## Architecture**



\`\`\`mermaid

flowchart TD

&#x20;   U([Utilisateur]) --> M["MetalLB\<br/>192.168.56.240-250"]

&#x20;   M --> T["Traefik\<br/>Ingress HTTP"]

&#x20;   T -->|"/"| F["front-service\<br/>Django"]

&#x20;   T -->|"/api"| A["api-service\<br/>Django"]

&#x20;   F -->|"HTTP"| A

&#x20;   F --> P

&#x20;   A --> P["postgres-service\<br/>Pgpool-II"]

&#x20;   P -->|"écritures + lectures"| PM[("postgres-primary-0\<br/>maître")]

&#x20;   P -->|"lectures"| PR[("postgres-replica-0\<br/>réplica")]

&#x20;   PM -. "réplication WAL" .-> PR

\`\`\`



Le frontend et l'API sont deux applications Django indépendantes. Elles utilisent les mêmes variables \`DATABASE\_\*\` et parlent toutes les deux à **\*\*Pgpool\*\*** sans rien savoir de la réplication : la séparation lecture/écriture se fait **\*\*sans modifier le code ni les images\*\***.

![alt text]\(\<./images/Capture d’écran du 2026-12-24 00-30-30.png>)

![alt text]\(\<./images/Capture d’écran du 2026-12-24 00-27-53.png>)



\| Service Kubernetes | Rôle | Port |

\|---|---|---|

\| \`front-service\` | Frontend | 8000 |

\| \`api-service\` | API | 8000 |

\| \`postgres-service\` | **\*\*Pgpool\*\***, seule adresse vue par les applications | 5432 |

\| \`postgres-primary\` | Accès direct au maître (clonage du réplica, sauvegardes) | 5432 |

\| \`postgres-headless\` | Noms DNS stables des pods PostgreSQL | 5432 |



PostgreSQL et Pgpool vivent dans le namespace \`mon-space\`, la chart Helm dans \`default\` : les applications utilisent donc le nom qualifié \`postgres-service.mon-space\`.



**### Le cluster**



\| Nœud | Adresse IP | Rôle |

\|---|---|---|

\| \`k8s-master\` | 192.168.56.101 | Control plane |

\| \`k8s-worker1\` | 192.168.56.102 | Worker (réplica PostgreSQL, sauvegardes) |

\| \`k8s-worker2\` | 192.168.56.103 | Worker (maître PostgreSQL) |



**---**



**## Le parcours du projet**



Le projet s'est construit par étapes, chacune ajoutant une couche de la chaîne DevOps :



1\. **\*\*Conteneurisation\*\*** : mise en conteneurs du frontend et de l'API, première stack avec Docker Compose (Django, PostgreSQL, Nginx).

2\. **\*\*Cluster Kubernetes\*\*** : création de 3 VM avec Vagrant, installation avec kubeadm et containerd, réseau Flannel.

3\. **\*\*Déploiement sur Kubernetes\*\*** : Deployments, Services, ConfigMaps, Ingress avec Traefik, adresses externes avec MetalLB.

4\. **\*\*Industrialisation avec Helm\*\*** : chart paramétrable regroupant l'application et sa configuration.

5\. **\*\*Résilience\*\*** : HPA, volumes persistants, Network Policies.

6\. **\*\*Base de données répliquée\*\*** : architecture maître-réplica en StatefulSets.

7\. **\*\*Pgpool\*\*** : point d'entrée unique et séparation lecture/écriture, sans toucher aux applications.

8\. **\*\*Hooks Helm\*\*** : configuration et sauvegardes automatiques autour des mises à jour.

9\. **\*\*CI/CD\*\*** : runner Kubernetes avec ARC et pipeline GitHub Actions.



![Pods PostgreSQL maître, réplica et Pgpool en Running]\(./images/image-3.png)



**---**



**## Zoom : PostgreSQL maître-réplica et Pgpool**



**### La réplication, entièrement gérée par PostgreSQL**



Kubernetes ne fournit que les pods et les adresses réseau ; la réplication, elle, repose sur les mécanismes natifs de PostgreSQL :



1\. Au premier démarrage, le maître exécute un script (monté depuis un ConfigMap) qui crée le rôle \`replicator\` (droit \`REPLICATION\`) et l'autorise dans \`pg_hba.conf\`.

2\. Le réplica démarre avec un \`initContainer\` qui copie le maître avec \`pg_basebackup -R\`. L'option \`-R\` crée \`standby.signal\` (mode suiveur) et \`primary_conninfo\` (adresse du maître).

3\. Le réplica ouvre alors une connexion permanente vers le maître, qui lui envoie en continu son journal **\*\*WAL\*\***. Il le rejoue et reste identique au maître avec un retard de quelques millisecondes.

4\. \`wal_keep_size=256MB\` permet à un réplica brièvement déconnecté de rattraper son retard.



Le réplica est en **\*\*lecture seule\*\*** : PostgreSQL rejette toute écriture avec \`cannot execute INSERT in a read-only transaction\`.



**### Pgpool : séparer lecture et écriture sans toucher au code**



Pgpool-II lit le **\*\*texte SQL\*\*** de chaque requête (et non la méthode HTTP) pour choisir le nœud :



\| Paramètre | Effet |

\|---|---|

\| \`backend_clustering_mode = 'streaming_replication'\` | Pgpool connaît les rôles maître et réplica |

\| \`load_balance_mode\`, \`statement_level_load_balance\` | Chaque \`SELECT\` est réparti individuellement |

\| \`disable_load_balance_on_write = 'transaction'\` | Après une écriture, le reste de la transaction reste sur le maître |

\| \`delay_threshold\` | Un réplica trop en retard n'est plus utilisé pour les lectures |

\| \`log_per_node_statement\` | Journalise le nœud choisi pour chaque requête (utilisé pour la preuve) |



**### La preuve par la mesure**



Le comptage des requêtes par nœud, tiré des logs de Pgpool :



\| Type de requête | Nœud 0 (maître) | Nœud 1 (réplica) |

\|---|---|---|

\| Écritures (\`INSERT\`, \`UPDATE\`, \`DELETE\`) | **\*\*69\*\*** | **\*\*0\*\*** |

\| Lectures (\`SELECT\`) | 2217 | 2133 |



**\*\*Pourquoi c'est une preuve :\*\*** le réplica ne peut physiquement pas accepter d'écriture, or toutes les écritures passées par Pgpool ont réussi : elles ont donc été exécutées par le maître. Les logs le confirment nœud par nœud, et les données écrites sur le maître se retrouvent bien sur le réplica.



\<details>

\<summary>\<b>Commandes de validation utilisées\</b>\</summary>



\`\`\`bash

\# La réplication est active

kubectl exec -n mon-space postgres-primary-0 -- \\

&#x20; psql -U ibra -d mabase -c "SELECT client_addr, state FROM pg_stat_replication;"      # state = streaming



\# Le réplica est en lecture seule

kubectl exec -n mon-space postgres-replica-0 -- \\

&#x20; psql -U ibra -d mabase -tA -c "SELECT pg_is_in_recovery();"                          # t



\# Pgpool voit les deux nœuds

psql -h postgres-service -U ibra -d mabase -c "SHOW pool_nodes;"                       # 1 primary + 1 standby, up



\# Ecritures par nœud (attendu : uniquement le nœud 0)

kubectl logs -n mon-space deploy/pgpool --tail=10000 \\

&#x20; \| grep -E "statement: (INSERT|UPDATE|DELETE)" | grep -o "DB node id: [0-9]" | sort | uniq -c

\`\`\`



\</details>



**### Persistance et placement**



Les données survivent aux pods grâce à des volumes \`hostPath\` (\`storageClassName: manual\`, un \`claimRef\` par volume, \`Retain\`). Comme un \`hostPath\` est lié à un nœud, le maître est fixé sur \`k8s-worker2\` et le réplica sur \`k8s-worker1\` avec un \`nodeSelector\` : chaque pod retrouve toujours son dossier de données, et les deux copies sont sur des machines différentes.





**---**



**## Zoom : pipeline CI/CD**



Le pipeline CI/CD présenté ci-dessous n'est pas défini dans le présent dépôt. Son implémentation se trouve dans notre second dépôt GitHub : https\://github.com/thiami/Application_Django_avec_Docker, qui contient le code source de nos deux applications (api et front) ainsi que le workflow GitHub Actions associé.



Les deux dépôts sont donc complémentaires : le présent dépôt est consacré à l'infrastructure Kubernetes et à sa configuration, tandis que le second héberge les applications et leur pipeline CI/CD.



\`\`\`mermaid

flowchart LR

&#x20;   D([git push main]) --> T

&#x20;   subgraph GH ["Runners hébergés par GitHub"]

&#x20;       T["test\<br/>helm lint + template"] --> B["build x2 en parallèle\<br/>docker build + push\<br/>tag = SHA du commit"]

&#x20;   end

&#x20;   B --> DP

&#x20;   subgraph CL ["Cluster Kubernetes"]

&#x20;       DP["deploy\<br/>runner ARC éphémère\<br/>helm upgrade --atomic"] --> HK["hooks :\<br/>sauvegarde avant / après"]

&#x20;   end

\`\`\`



\| Job | Où il s'exécute | Rôle |

\|---|---|---|

\| \`test\` | Runner GitHub | \`helm lint\` et \`helm template\` |

\| \`build\` | Runner GitHub | Construit les images \`api\` et \`front\` (matrix), tag = SHA du commit, push sur Docker Hub |

\| \`deploy\` | **\*\*Runner dans le cluster\*\*** | \`helm upgrade --install --atomic\` avec les nouveaux tags |



**\*\*Les choix qui comptent :\*\***



\- **\*\*Runner dans le cluster, modèle&#x20;**_\*pull\*_**.\*\*** Le cluster est sur un réseau privé que les runners GitHub ne peuvent pas atteindre. Le runner interroge GitHub : aucun port entrant n'est ouvert et aucun accès au cluster n'est confié à l'extérieur.

\- **\*\*Runners éphémères avec ARC.\*\*** \`minRunners: 0\` : un pod par job, supprimé ensuite. Aucune consommation au repos, et un environnement neuf à chaque exécution.

\- **\*\*Build séparé du déploiement.\*\*** Construire des images dans un pod demande Docker-in-Docker (privilèges élevés), alors que les nœuds utilisent containerd. Le build reste sur GitHub ; le runner du cluster fait ce qui doit se faire *\*dans\** le cluster.

\- **\*\*Tag = SHA du commit.\*\*** Chaque image est traçable jusqu'au commit et un nouveau tag force un vrai redéploiement.

\- **\*\*\`--atomic\`.\*\*** Si le déploiement échoue, Helm revient à la version précédente.

\- **\*\*Moindre privilège.\*\*** Le runner n'a que le rôle \`edit\` sur le namespace de la chart (\`ci_cd/runner-rbac.yaml\`).



![alt text]\(\<./images/Capture d’écran du 2026-12-29 23-15-38.png>)



**\*\*Notre page web avant le déploiement de la mise à jour :\*\***



![alt text]\(<./images/Capture d’écran du 2026-12-24 00-30-30.png>)



**\*\*La page web après le déploiement :\*\***



![alt text]\(\<./images/Capture d’écran du 2026-12-30 03-48-34.png>)

**---**





**## Réalisation en détail : étapes, commandes et choix**



Chaque étape présente **\*\*la commande ou la configuration clé\*\***, puis **\*\*pourquoi\*\*** elle est faite ainsi.



**### 1. Le cluster : Vagrant et kubeadm**



\`\`\`bash

vagrant up                                          # crée et provisionne les 3 VM

sudo kubeadm init --pod-network-cidr=10.244.0.0/16  # initialise le control plane

sudo kubeadm join \<IP-master>:6443 --token ...      # rattache un worker (automatisé par join.sh)

kubectl get nodes -o wide                           # contrôle : 3 nœuds Ready

\`\`\`



\- **\*\*Vagrant\*\*** décrit l'infrastructure dans un fichier : le cluster se détruit et se recrée à l'identique.

\- Le CIDR \`10.244.0.0/16\` est celui qu'attend **\*\*Flannel\*\*** : les deux doivent correspondre, sinon les pods ne communiquent pas entre nœuds.

\- \`join.sh\` automatise la jonction des workers, pour ne pas copier le jeton à la main.



*\*(Commandes montrées sous leur forme simplifiée : le détail exact est dans le \`Vagrantfile\` et \`join.sh\`.)\**



**### 2. Exposer l'application : MetalLB et Traefik**



\`\`\`bash

kubectl apply -f metallb.yml                    # pool d'adresses 192.168.56.240-250

kubectl get ingress                             # routes / → front, /api → API

kubectl get svc -A | grep LoadBalancer          # adresse externe attribuée

\`\`\`



\- Hors cloud, un service \`LoadBalancer\` reste en \`\<pending>\` : **\*\*MetalLB\*\*** joue ce rôle en distribuant des IP d'un pool réservé.

\- **\*\*Traefik\*\*** reçoit le trafic HTTP et le route par chemin : \`/\` vers le frontend, \`/api\` vers l'API.



**### 3. Stockage persistant**



\`\`\`yaml

apiVersion: v1

kind: PersistentVolume

metadata:

&#x20; name: pv-postgres-primary

spec:

&#x20; capacity: { storage: 1Gi }

&#x20; accessModes: [ReadWriteOnce]

&#x20; persistentVolumeReclaimPolicy: Retain      # les données survivent à la suppression du PVC

&#x20; storageClassName: manual

&#x20; claimRef:                                  # réservé au PVC du maître, dans le bon namespace

&#x20;   namespace: mon-space

&#x20;   name: data-postgres-primary-0

&#x20; hostPath:

&#x20;   path: /mnt/data/postgres-primary

&#x20;   type: DirectoryOrCreate

\`\`\`



\- **\*\*\`Retain\`\*\*** : supprimer l'application ne supprime pas les données.

\- **\*\*\`claimRef\`\*\*** : chaque volume est attribué à un pod précis (maître ou réplica), sans mélange.

\- **\*\*\`hostPath\`\*\*** lie le volume à un nœud : le maître est donc fixé sur \`k8s-worker2\` et le réplica sur \`k8s-worker1\` par \`nodeSelector\`, ce qui garantit aussi que les deux copies sont sur des machines différentes.



\`\`\`yaml

initContainers:

&#x20; \- name: fix-perms                          # le dossier hostPath appartient à root

&#x20;   image: busybox:1.36

&#x20;   securityContext: { runAsUser: 0 }

&#x20;   command: ["sh", "-c", "chown -R 999:999 /var/lib/postgresql/data && chmod 700 /var/lib/postgresql/data"]

\`\`\`



PostgreSQL tourne en utilisateur \`999\` et exige un dossier de données en \`700\` : cet \`initContainer\` prépare le terrain avant le démarrage.



**### 4. PostgreSQL : le maître puis le réplica**



L'ordre de déploiement est imposé, car le réplica **\*\*clone\*\*** le maître :



\`\`\`bash

kubectl apply -n mon-space -f postgres-master-slave/postgres-master.yaml

kubectl rollout status sts/postgres-primary -n mon-space --timeout=300s   # attendre que le maître soit prêt



kubectl apply -n mon-space -f postgres-master-slave/replicat.yaml

kubectl rollout status sts/postgres-replica -n mon-space --timeout=600s

\`\`\`



**\*\*Côté maître\*\***, un script d'initialisation (monté depuis un ConfigMap) autorise la réplication :



\`\`\`sql

CREATE ROLE replicator WITH REPLICATION LOGIN PASSWORD '...';

\-- puis, dans pg_hba.conf :

\-- host replication replicator all scram-sha-256

\`\`\`



**\*\*Côté réplica\*\***, un \`initContainer\` copie le maître avant le démarrage :



\`\`\`bash

pg_basebackup -h postgres-primary -U replicator -D "$PGDATA" -Fp -Xs -P -R

\`\`\`



\- \`pg_basebackup\` fait une **\*\*copie complète\*\*** du maître.

\- \`-R\` crée \`standby.signal\` (démarrer en mode suiveur) et \`primary_conninfo\` (où se connecter).

\- Ensuite, le réplica ouvre une connexion permanente : le maître lui envoie son journal **\*\*WAL\*\*** en continu, qu'il rejoue. \`wal_keep_size=256MB\` laisse le temps à un réplica déconnecté de rattraper son retard.

\- Le réplica est **\*\*en lecture seule\*\*** : PostgreSQL rejette ses écritures.



**### 5. Pgpool : un point d'entrée unique**



Extrait de la configuration :



\`\`\`ini

backend_clustering_mode       = 'streaming_replication'

backend_hostname0             = 'postgres-primary-0.postgres-headless'

backend_hostname1             = 'postgres-replica-0.postgres-headless'

load_balance_mode             = on

statement_level_load_balance  = on                # chaque SELECT est réparti individuellement

disable_load_balance_on_write = 'transaction'     # après une écriture, la transaction reste sur le maître

backend_flag0                 = 'ALWAYS_PRIMARY|DISALLOW_TO_FAILOVER'

log_per_node_statement        = on                # journalise le nœud choisi (sert de preuve)

\`\`\`



\`\`\`bash

kubectl apply -n mon-space -f postgres-master-slave/pgpool.yaml

kubectl rollout status deploy/pgpool -n mon-space --timeout=300s

\`\`\`



\- Pgpool lit le **\*\*texte SQL\*\*** (pas la méthode HTTP) : un \`GET\` qui déclenche une écriture part bien au maître.

\- Un \`initContainer\` attend que les deux bases répondent avant de lancer Pgpool.

\- Le binaire est appelé par son chemin complet, \`/opt/pgpool-II/bin/pgpool\`, car il n'est pas dans le \`PATH\` de l'image.

\- Grâce à ce proxy, les applications n'ont **\*\*aucune modification de code ou d'image\*\*** à subir.



**### 6. Validation : prouver, pas supposer**



\`\`\`bash

\# La réplication est active (attendu : 1 ligne, state = streaming)

kubectl exec -n mon-space postgres-primary-0 -- \\

&#x20; psql -U ibra -d mabase -c "SELECT client_addr, state FROM pg_stat_replication;"



\# Le réplica est en lecture seule (attendu : t, puis une erreur "read-only transaction")

kubectl exec -n mon-space postgres-replica-0 -- psql -U ibra -d mabase -tA -c "SELECT pg_is_in_recovery();"



\# Pgpool voit les deux nœuds (attendu : 1 primary + 1 standby, tous deux up)

psql -h postgres-service -U ibra -d mabase -c "SHOW pool_nodes;"



\# Écritures par nœud : attendu, uniquement le nœud 0

kubectl logs -n mon-space deploy/pgpool --tail=10000 \\

&#x20; \| grep -E "statement: (INSERT|UPDATE|DELETE)" | grep -o "DB node id: [0-9]" | sort | uniq -c

\`\`\`



\| Type de requête | Nœud 0 (maître) | Nœud 1 (réplica) |

\|---|---|---|

\| Écritures (\`INSERT\`, \`UPDATE\`, \`DELETE\`) | **\*\*69\*\*** | **\*\*0\*\*** |

\| Lectures (\`SELECT\`) | 2217 | 2133 |



**\*\*Pourquoi c'est une preuve :\*\*** le réplica ne peut physiquement pas accepter d'écriture, or toutes les écritures passées par Pgpool ont réussi : elles ont donc été exécutées par le maître. Les logs le confirment nœud par nœud, et les données écrites sur le maître se retrouvent bien sur le réplica.



**### 7. Helm : packager et raccorder l'application**



\`\`\`bash

helm lint ./ma_chart                                   # validité de la chart

helm template mon-application ./ma_chart > /dev/null   # rendu des manifestes sans rien déployer

helm install mon-application ./ma_chart \\

&#x20; \--set database.host=postgres-service.mon-space       # pointe l'application vers Pgpool

kubectl exec deploy/front -- env | grep DATABASE_HOST # contrôle que la valeur est bien prise en compte

\`\`\`



\- La chart déploie le frontend, l'API, leur ConfigMap et l'Ingress, avec l'hôte de la base en paramètre (\`database.host\`).

\- Le PostgreSQL simple de la chart (\`templates/postgresql.yaml\`) est optionnel : il est désactivé quand la base vient de l'architecture maître-réplica.

\- Le **\*\*nom qualifié\*\*** \`postgres-service.mon-space\` est nécessaire parce que la base est dans un autre namespace que la chart.

\- La dernière commande vérifie réellement ce que voit le pod : Helm accepte n'importe quelle clé dans \`--set\` sans erreur, même une clé inexistante (c'était la cause d'un de nos incidents).



**### 8. Hooks Helm : des sauvegardes autour des mises à jour**



\`\`\`yaml

metadata:

&#x20; annotations:

&#x20;   "helm.sh/hook": pre-upgrade             # s'exécute AVANT la mise à jour

&#x20;   "helm.sh/hook-weight": "0"

&#x20;   "helm.sh/hook-delete-policy": before-hook-creation

\`\`\`



\`\`\`mermaid

sequenceDiagram

&#x20;   participant H as helm upgrade

&#x20;   participant PRE as Hooks pre-upgrade

&#x20;   participant K as Kubernetes

&#x20;   participant POST as Hooks post-upgrade

&#x20;   H->>PRE: ConfigMap de connexion (poids -5)

&#x20;   H->>PRE: Job pg_dump : sauvegarde AVANT

&#x20;   PRE-->>H: OK (sinon la mise à jour est annulée)

&#x20;   H->>K: Déploie api et front

&#x20;   H->>POST: ConfigMap d'information de release

&#x20;   H->>POST: Job pg_dump : sauvegarde APRES

\`\`\`



\| Hook | Ressource | Rôle |

\|---|---|---|

\| \`pre-install\`, \`pre-upgrade\` (poids -5) | ConfigMap de connexion | Crée la configuration avant les Deployments |

\| \`pre-upgrade\` | Job de sauvegarde | \`pg_dump\` **\*\*avant\*\*** la mise à jour |

\| \`post-install\`, \`post-upgrade\` | ConfigMap d'information | Enregistre révision, version de la chart et date |

\| \`post-upgrade\` | Job de sauvegarde | \`pg_dump\` **\*\*après\*\*** la mise à jour |



\- Si la sauvegarde \`pre-upgrade\` échoue, **\*\*la mise à jour est annulée\*\*** : on ne met rien à jour sans filet.

\- Les sauvegardes se connectent directement au maître et non à Pgpool : un \`pg_dump\` ne doit pas voir ses lectures réparties entre deux nœuds en cours de route.

\- Les 5 dernières sauvegardes sont conservées dans \`/mnt/data/backups\` sur \`k8s-worker1\`.



\`\`\`bash

helm upgrade mon-application ./ma_chart   # déclenche les hooks

kubectl get jobs                          # les Jobs de sauvegarde avant / après

\`\`\`



**### 9. Le runner CI/CD dans le cluster (ARC)**



Le cluster est sur un réseau privé que les runners hébergés par GitHub ne peuvent pas atteindre. La solution : un runner **\*\*dans\*\*** le cluster, géré par **\*\*Actions Runner Controller\*\***.



\`\`\`bash

\# 1. Le contrôleur (l'opérateur ARC)

helm install arc --namespace arc-systems --create-namespace \\

&#x20; oci://ghcr.io/actions/actions-runner-controller-charts/gha-runner-scale-set-controller



\# 2. Le jeton GitHub (scope "repo") et les droits du runner

kubectl create namespace arc-runners

kubectl create secret generic github-pat -n arc-runners --from-literal=github_token='\<JETON>'

kubectl apply -f ci_cd/runner-rbac.yaml



\# 3. Le runner : son nom devient l'étiquette à écrire dans "runs-on:"

helm install k8s-runners --namespace arc-runners -f ci_cd/runner-values.yaml \\

&#x20; oci://ghcr.io/actions/actions-runner-controller-charts/gha-runner-scale-set

\`\`\`



\| Composant | Rôle |

\|---|---|

\| **\*\*Controller\*\*** (\`arc-systems\`) | Opérateur qui crée et supprime les pods runner |

\| **\*\*Listener\*\*** (\`arc-systems\`) | Interroge GitHub en continu : « un job attend-il un runner ? » |

\| **\*\*Pod runner\*\*** (\`arc-runners\`) | Exécute **\*\*un seul job\*\*** puis disparaît |



Points clés de \`runner-values.yaml\` : \`minRunners: 0\` (aucun pod au repos), \`maxRunners: 1\` (le CPU est limité et deux déploiements simultanés sont évités), un \`ServiceAccount\` dédié, et des \`requests\`/\`limits\` adaptés au cluster.



\- **\*\*Modèle&#x20;**_\*pull\*_**.\*\*** Le listener et les runners appellent GitHub, jamais l'inverse : aucun port entrant n'est ouvert sur le réseau privé.

\- **\*\*Moindre privilège.\*\*** Le runner n'a que le rôle \`edit\` sur le namespace de la chart (\`RoleBinding\`), pas les droits d'administrateur du cluster.

\- **\*\*Éphémère.\*\*** Chaque job s'exécute dans un pod neuf, sans résidu du précédent.



**### 10. Le pipeline GitHub Actions**



Le workflow et le code des applications sont dans le second dépôt : **\*\*[Application_Django_avec_Docker]\(**&#x68;ttps\://github.com/thiami/Application_Django_avec_Docke&#x72;**)\*\***. Ce dépôt-ci porte l'infrastructure qui l'exécute (runner ARC et cluster).



\`\`\`mermaid

flowchart LR

&#x20;   D([git push main]) --> T

&#x20;   subgraph GH ["Runners hébergés par GitHub"]

&#x20;       T["test\<br/>helm lint + template"] --> B["build x2 en parallèle\<br/>docker build + push\<br/>tag = SHA du commit"]

&#x20;   end

&#x20;   B --> DP

&#x20;   subgraph CL ["Cluster Kubernetes"]

&#x20;       DP["deploy\<br/>runner ARC éphémère\<br/>helm upgrade --atomic"] --> HK["hooks :\<br/>sauvegarde avant / après"]

&#x20;   end

\`\`\`



\| Job | Où il s'exécute | Rôle |

\|---|---|---|

\| \`test\` | Runner GitHub | \`helm lint\` et \`helm template\` |

\| \`build\` | Runner GitHub | Construit les images \`api\` et \`front\` (matrix), tag = SHA du commit, push sur Docker Hub |

\| \`deploy\` | **\*\*Runner dans le cluster\*\*** | \`helm upgrade --install --atomic\` avec les nouveaux tags |



**\*\*Les choix qui comptent :\*\***



\- **\*\*Build séparé du déploiement.\*\*** Construire des images dans un pod demande Docker-in-Docker (privilèges élevés), alors que les nœuds utilisent containerd. Le build reste sur GitHub ; le runner du cluster fait ce qui doit se faire *\*dans\** le cluster.

\- **\*\*Tag = SHA du commit.\*\*** Chaque image est traçable jusqu'au commit et un nouveau tag force un vrai redéploiement.

\- **\*\*\`--atomic\`.\*\*** Si le déploiement échoue, Helm revient à la version précédente.







**### 11. Diagnostiquer : la méthode**



\`\`\`bash

kubectl get pods -o wide -n mon-space                      # état et nœud de chaque pod

kubectl describe pod \<POD> -n mon-space | tail -20         # événements : la cause est presque toujours ici

kubectl logs \<POD> -n mon-space -c \<CONTENEUR> --previous  # logs d'un conteneur, y compris initContainer ou crash précédent

kubectl get pv,pvc -A                                      # liaison des volumes

\`\`\`



Les erreurs d'ordonnancement (\`Pending\`) se lisent dans \`describe\` ; les erreurs de démarrage dans \`logs\`, en désignant le bon conteneur (\`-c clone-primary\` pour le clonage du réplica, par exemple).



**---**







**## Problèmes rencontrés et résolus**



Chaque incident a été diagnostiqué avec \`kubectl describe\`, les événements et les logs, puis corrigé à la cause.



\| Problème | Cause trouvée | Solution |

\|---|---|---|

\| Pod \`Pending\` : \`Insufficient cpu\` | Requests trop élevées pour les workers | Requests réduites, moins de réplicas |

\| \`unbound immediate PersistentVolumeClaims\` | \`storageClassName\` différent entre PVC et PV (\`manual\` / \`manuel\`), \`claimRef\` vers le mauvais namespace | Classe alignée, \`claimRef\` corrigé, recréation des StatefulSets et PVC |

\| Clonage du réplica : \`Permission denied\` | Dossier \`hostPath\` créé en \`root\`, réplica en utilisateur 999 | \`initContainer\` \`fix-perms\` (\`chown 999:999\`) |

\| Pgpool bloqué en \`Init:0/1\` | L'\`initContainer\` attendait un second réplica inexistant | Liste des nœuds alignée sur les pods réels |

\| Pgpool : \`ErrImagePull\` | Tag d'image inexistant | Utilisation d'un tag existant |

\| Pgpool : \`executable file not found\` | Binaire hors du \`PATH\` de l'image | Chemin complet \`/opt/pgpool-II/bin/pgpool\` |

\| Django : \`relation "django_session" does not exist\` | Base neuve, aucune migration | \`manage.py migrate\` ou restauration d'un dump |

\| Pods \`Running\` mais port 8000 fermé | \`runserver\` perd sa connexion à la base au démarrage : le processus survit, le serveur non | Attente de la base et sondes de disponibilité |

\| \`DATABASE_HOST\` inchangé après \`helm upgrade --set\` | Valeur en dur dans les templates ; Helm accepte n'importe quelle clé sans erreur | Valeur rendue configurable dans les templates |

\| \`kubectl port-forward --address \<IP d'une VM>\` échoue | On ne peut écouter que sur une IP locale à la machine | Adresse locale (\`127.0.0.1\`, \`0.0.0.0\`) ou NodePort |



**---**



**## Limites et évolutions**



Les limites ci-dessous sont des choix de périmètre connus et assumés.



**\*\*Limites actuelles\*\***



\- **\*\*Pas de bascule automatique.\*\*** Si le maître tombe, aucun réplica n'est promu tout seul (\`DISALLOW_TO_FAILOVER\`) : les écritures échouent jusqu'à une intervention, les lectures continuent sur le réplica.

\- **\*\*Pgpool est un point unique de passage\*\*** (un pod sans état).

\- **\*\*Réplication asynchrone\*\*** : une lecture juste après une écriture peut tomber sur le réplica avant qu'il ait reçu la donnée. \`load_balance_mode = off\` renverrait tout au maître si besoin.

\- **\*\*Volumes \`hostPath\`\*\*** : liés à un nœud ; la perte du nœud entraîne celle des données et des sauvegardes locales.

\- **\*\*Mots de passe de démonstration\*\*** dans les manifestes.



**\*\*Évolutions envisagées\*\***



\- Bascule automatique : \`failover_command\` de Pgpool, **\*\*Patroni\*\*** ou l'opérateur **\*\*CloudNativePG\*\*** (élection et prévention du *\*split-brain\**).

\- **\*\*GitOps\*\*** avec Argo CD (état voulu dans Git, retour arrière par \`git revert\`).

\- Tests applicatifs et scans de sécurité (Trivy, Gitleaks) dans la CI.

\- Secrets chiffrés (Sealed Secrets, SOPS).

\- Observabilité : Prometheus, Grafana, tableau de bord du retard de réplication.

\- Stockage réseau (NFS, Longhorn) à la place de \`hostPath\`.



**---**





**---**



\<div *align*="center">



**### 👨‍💻 Auteur**



**\*\*Thiami\*\*** · [github.com/thiami]\(https\://github.com/thiami)



*\*Kubernetes · Helm · PostgreSQL · CI/CD · Infrastructure as Code\**



\</div>