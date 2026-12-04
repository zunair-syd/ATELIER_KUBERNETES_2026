# Rendu — Atelier Kubernetes

> Complétez ce fichier au fil de l'atelier, puis faites un commit et un push (voir la section « Rendu » du README).

**Nom / Prénom :** SHAH Zunair
**Groupe :** RS3

---

## Exercice 1 — Cluster

1. Combien de nœuds affiche `kubectl get nodes` ? Quel est le rôle de chacun ?
   > 3 nœuds, tous `Ready` (k3s v1.35.5) : `k3d-lab-server-0` a le rôle `control-plane` (le « master » : API Server, scheduler, etcd/sqlite, contrôleurs) ; `k3d-lab-agent-0` et `k3d-lab-agent-1` n'ont pas de rôle affiché (`<none>`) : ce sont les workers qui exécutent les pods. Sur un cluster « vide », `kubectl get pods -A` montre déjà les pods système dans le namespace `kube-system` : coredns, metrics-server, local-path-provisioner, traefik (et les jobs `helm-install-traefik`).
2. Que montre `docker ps` ? Qu'est-ce qu'un « nœud » dans k3d, concrètement ?
   > 4 conteneurs : `k3d-lab-server-0`, `k3d-lab-agent-0`, `k3d-lab-agent-1` (image `rancher/k3s`) et `k3d-lab-serverlb` (image `k3d-proxy`, le load balancer qui relie le port 8081 au port 80 du cluster). Dans k3d, un nœud est donc simplement un **conteneur Docker** qui fait tourner k3s ; les pods tournent à l'intérieur de ces conteneurs (containerd dans Docker).

## Exercice 2 — Premier déploiement

3. Quels objets Kubernetes ont été créés par `kubectl create deployment` ? (indice : `kubectl get all`)
   > Un **Deployment** `web`, qui a créé un **ReplicaSet** `web-68d995574f`, qui a lui-même créé un **Pod** `web-68d995574f-mc7np`. Le **Service** `web` (ClusterIP 10.43.171.246, port 80) vient de `kubectl expose`, pas de `create deployment`.
4. Vous avez supprimé le pod `web-...` : que s'est-il passé, et pourquoi ?
   > Un nouveau pod a été recréé aussitôt avec un autre nom (`web-68d995574f-mc7np` → `web-68d995574f-nzpsv`). Le ReplicaSet doit maintenir 1 réplica : il voit 0 pod au lieu de 1 et en recrée un. C'est la boucle de réconciliation (état désiré contre état réel).

## Exercice 3 — Modifier un conteneur en direct

5. Après suppression du pod, votre message « Bienvenue... » a-t-il survécu ? Pourquoi ?
   > Non : après le redémarrage du tunnel, la page affiche de nouveau « Welcome to nginx! ». Le système de fichiers d'un conteneur est éphémère : le nouveau pod repart de l'image `nginx` d'origine, et la modification faite avec `kubectl exec` dans l'ancien conteneur a disparu avec lui.
6. Pourquoi le `port-forward` a-t-il cessé de fonctionner après la suppression du pod ?
   > `kubectl port-forward svc/web` ne passe pas vraiment par le Service : il choisit **un seul pod** derrière le Service et s'y attache. Quand ce pod est supprimé, le tunnel casse (`/tmp/web.log` : *network namespace for sandbox ... is closed*, puis *error: lost connection to pod*). Il ne bascule pas tout seul vers le nouveau pod : il faut le relancer.

## Exercice 4 — Déclaratif

7. Quelle différence entre `kubectl create` et `kubectl apply` ?
   > `create` est **impératif** : il ordonne « crée cet objet » et échoue si l'objet existe déjà. `apply` est **déclaratif** : il décrit l'état désiré (souvent un fichier YAML versionné dans Git) ; Kubernetes crée l'objet s'il n'existe pas, ou le met à jour en ne changeant que les différences. On peut le relancer autant de fois qu'on veut (idempotent), et il garde la dernière configuration appliquée en annotation pour calculer les écarts (`kubectl diff`).
8. À quoi sert le `selector` d'un Service ? Que se passe-t-il s'il ne correspond à aucun pod ?
   > Le `selector` (`app: site`) dit au Service vers quels pods envoyer le trafic : tous les pods prêts qui portent ces labels deviennent ses **endpoints** (ici `10.42.1.6:80`). S'il ne correspond à aucun pod, le Service existe toujours avec son IP, mais il n'a aucun endpoint (`kubectl get endpoints site` vide) et les connexions échouent : rien ne répond derrière.

## Exercice 5 — Scaling & mises à jour

9. Sur quels nœuds se trouvent vos 3 réplicas ? Collez la sortie de `kubectl get pods -l app=site -o wide`.
   ```
   NAME                    READY   STATUS    RESTARTS   AGE   IP          NODE               NOMINATED NODE   READINESS GATES
   site-64cd9bb78f-5jh6z   1/1     Running   0          13s   10.42.1.7   k3d-lab-agent-1    <none>           <none>
   site-64cd9bb78f-gb9js   1/1     Running   0          29s   10.42.2.6   k3d-lab-agent-0    <none>           <none>
   site-64cd9bb78f-t6d76   1/1     Running   0          13s   10.42.0.6   k3d-lab-server-0   <none>           <none>
   ```
   > Un pod par nœud : le scheduler les a répartis sur les 2 workers et aussi sur `server-0`, car dans k3s le control plane accepte aussi des pods par défaut.
10. Avec l'image `nginx:9.99`, quel statut avait le pod ? Quelle commande vous a donné la cause ?
    > Le nouveau pod `site-7886fd9f54-x7t4l` était en **`ImagePullBackOff`** (0/1), après des `ErrImagePull`. `kubectl describe pod -l app=site` (section *Events* et `Reason: ImagePullBackOff`) montre la cause : l'image `nginx:9.99` n'existe pas sur Docker Hub, donc le nœud n'arrive pas à la télécharger.
11. Pendant la panne, le site restait-il accessible ? Pourquoi ?
    > Oui. Le rolling update remplace les pods un par un et n'arrête un ancien pod que si le nouveau est prêt. Le nouveau pod n'est jamais devenu prêt, donc les 3 anciens pods en `nginx:1.28` sont restés `Running` et ont continué à servir (`kubectl get deploy site` : `READY 3/3, UP-TO-DATE 1, AVAILABLE 3` ; endpoints toujours sur les 3 anciens pods). Après `kubectl rollout undo`, `kubectl diff -f k8s/site/` ne montre plus aucune différence : le cluster et les fichiers sont de nouveau alignés.

## Exercice 6 — Portainer & Mario

12. URL publique de votre Mario :
    > https://legendary-space-memory-7v595pprg7j5f99g-8585.app.github.dev/
13. Retrouvez le Deployment `mario` en ligne de commande. Portainer et `kubectl` parlent-ils au même composant ? Lequel ?
    > Oui : `kubectl get deploy mario` le retrouve comme n'importe quel autre Deployment. Portainer et `kubectl` sont deux clients du même composant, l'**API Server** du cluster (Portainer tourne dans le cluster avec le ServiceAccount `portainer-sa-clusteradmin`, et `kubectl` passe par le kubeconfig). Le Deployment obtenu est un Deployment standard (stratégie RollingUpdate, 25 % maxSurge/maxUnavailable par défaut), identique à ceux créés en ligne de commande. Les seules différences possibles sont des métadonnées ajoutées par l'outil qui l'a envoyé (par exemple l'annotation `last-applied-configuration` de `kubectl apply`). Remarque : ici, le manifeste `k8s/mario/mario.yaml` a été appliqué avec `kubectl apply`, et Portainer s'en sert pour piloter le Deployment.

## Bonus (facultatif)

14. Bonus réalisés et remarques :
    > **A — Ingress** : Ingress `site` → Service `site`, port 80, via Traefik. `curl localhost:8081` renvoie la page. Après suppression des 3 pods **en même temps**, on obtient 2 erreurs (502 puis 504) pendant environ 2 s, puis 200 sans rien relancer. Contrairement au port-forward, l'Ingress passe par le Service et suit automatiquement les nouveaux pods.
    > **B — Probes et ressources** : `readinessProbe` HTTP sur `/` (port 80), requests 50m CPU / 32Mi, limits 100m CPU / 64Mi. Avec une probe sur `/nope`, le nouveau pod reste `0/1 Running` (nginx répond 404, donc il n'est jamais « prêt ») : il ne reçoit pas de trafic, le rollout reste bloqué et les 3 anciens pods continuent de servir (`READY 3/3, UP-TO-DATE 1`). On a ensuite remis la bonne configuration avec `kubectl apply -f k8s/site/`.
    > **C — Drain** : `kubectl drain k3d-lab-agent-0` marque le nœud non planifiable et évince ses pods (`site`, `web`, `local-path-provisioner`…), qui sont recréés sur `server-0` et `agent-1`. Le DaemonSet `svclb-traefik` est ignoré. Après `uncordon`, les pods **ne reviennent pas seuls** : le scheduler ne place que les nouveaux pods et ne déplace jamais ceux qui tournent déjà. Il a fallu un `kubectl rollout restart deploy/site` pour qu'ils se répartissent de nouveau sur les 3 nœuds.
    > **D — Namespaces** : namespace `prod` avec une seconde copie complète du site (ConfigMap, Deployment, Service `site`). Elle porte les mêmes noms que dans `default` sans conflit, car les noms sont isolés par namespace.

---

**Score obtenu avec `./scripts/check.sh` :** 18 / 18
