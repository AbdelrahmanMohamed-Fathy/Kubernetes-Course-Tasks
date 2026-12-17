# Task 5: Health Checks, Zero-Downtime Releases & GitOps with Argo CD

## Environment and Differences from the Task Description

This cluster is not the minikube cluster the task assumes. The differences below explain every place where my commands or results deviate from the original instructions.

| Topic | Task description | My environment |
|-------|------------------|----------------|
| Cluster | minikube, 3 nodes | **kubeadm**, 3 nodes: `server` (control plane), `node-0`, `node-1` |
| Network | Internet access | **Air-gapped** (no external access), **bare-metal** (no cloud load balancer) |
| PV node | `minikube-m02` | **`node-0`** |
| Image loading | `minikube image load` | Images exported with `docker save` and imported on every node with **Ansible** |
| Node shell | `minikube ssh -n minikube-m02` | `ssh node-0` |
| Admin context | `minikube` | the kubeadm admin context |
| Argo CD chart | pinned chart version | `argo/argo-cd` chart version `<chart-version>` |
| Ingress health in Argo CD | built-in check | **health check overridden** in `argocd-cm` (see Problems and Fixes) |

---

## Task Structure

The folder contains the documentation, the log file of the zero-downtime release, the screenshots and the Helm chart as it was deployed by Argo CD. The full GitOps repository (chart, environment values and Argo CD Application) is on GitHub.

- **GitOps repository:** [`webapp-gitops`](https://github.com/AbdelrahmanMohamed-Fathy/webapp-gitops) (public). It holds `charts/webapp-stack/` (the chart below), `environments/dev/values.yaml` (only what differs for this environment: the image tag and the readiness path) and `argocd/application.yaml` (the Argo CD Application `webapp`).
- **`release-loop.log`** is the output of the loop that called the app every half second during the release of `task5` (Check 10).
- **`webapp-stack/`** is the Helm chart from Task 3 with the Task 5 changes. `values.yaml` has the new values `app.readinessPath` and `app.pdb.minAvailable`; `templates/` has the probes, the `RollingUpdate` strategy (`maxSurge: 1`, `maxUnavailable: 0`), `terminationGracePeriodSeconds: 30`, the `preStop` hook and the `APP_VERSION` variable in `webapp-deployment.yml`, the MySQL probes in `mysql-write-deployment.yml` and `mysql-read-deployment.yml`, and the new PodDisruptionBudget `webapp-api` in `pdb.yml`.
- **`screenshots/`** contains the screenshots of every verification, named `XX-<check>.png`.

```
Task-5/
├── README.md
├── release-loop.log
├── screenshots/   # XX-<check>.png
└── webapp-stack/  # Helm chart with the Task 5 changes
    ├── Chart.yaml
    ├── values.yaml
    └── templates/
```

### Helm values

| Value | Chart default | `environments/dev` (final) |
|-------|---------------|----------------------------|
| `app.image.repository` : `app.image.tag` | `webapp-api:task5` | `webapp-api:task5` |
| `app.readinessPath` | `/ready` | `/ready` |
| `app.pdb.minAvailable` | `1` | not overridden |

### Probes

| Workload | Probe | Check | Settings |
|----------|-------|-------|----------|
| `webapp-api` | `startupProbe` | `httpGet` `/health` | `periodSeconds: 2`, `failureThreshold: 30` |
| `webapp-api` | `livenessProbe` | `httpGet` `/health` | `periodSeconds: 10`, `failureThreshold: 3` |
| `webapp-api` | `readinessProbe` | `httpGet` `{{ .Values.app.readinessPath }}` | `periodSeconds: 5`, `failureThreshold: 2` |
| `mysql-write`, `mysql-read` | `startupProbe` | `exec` `mysqladmin ping` | `periodSeconds: 5`, `failureThreshold: 36` |
| `mysql-write`, `mysql-read` | `livenessProbe` | `exec` `mysqladmin ping` | `periodSeconds: 10`, `timeoutSeconds: 5` |
| `mysql-write`, `mysql-read` | `readinessProbe` | `exec` `SELECT 1` | `timeoutSeconds: 5` |

---

## Verification

All checks run as admin.

### 1. Argo CD

Expected: all Pods in the `argocd` namespace are `Running`.

![Argo CD](screenshots/01-Argo-CD.png)

### 2. Application

Expected: the Application `webapp` is `Synced` and `Healthy`.

![Application](screenshots/02-Application.png)

### 3. No Helm release

Expected: `helm list -n webapp-stack` is empty, because Argo CD owns the objects now.

![No Helm release](screenshots/03-No-Helm-release.png)

### 4. App probes

Expected: `/ready /health` (readiness path, then liveness path).

![App probes](screenshots/04-App-probes.png)

### 5. MySQL probes

Expected: `kubectl describe deploy mysql-read` shows the three probes `Liveness`, `Readiness` and `Startup`, all of type `exec`.

![MySQL probes](screenshots/05-MySQL-probes.png)

### 6. Rollout settings

Expected: `maxSurge` `1` and `maxUnavailable` `0`.

![Rollout settings](screenshots/06-Rollout-settings.png)

### 7. preStop

Expected: `["sleep","5"]`.

![preStop](screenshots/07-preStop.png)

### 8. Ready endpoint

Expected: `/ready` answers `{"status":"ready"}` from inside a `webapp-api` Pod.

![Ready endpoint](screenshots/08-Ready-endpoint.png)

### 9. Version

Expected: `/api/info` returns `"version": "task5"`. The Ingress Controller is reached with a port-forward from the admin context.

![Version](screenshots/09-Version.png)

### 10. Zero downtime

Expected: no `FAILED` line in the log of the loop that called the app every half second during the release. The loop was started before the push and stopped after the last old Pod was gone. The full log is in this folder: [`release-loop.log`](release-loop.log).

```bash
# the loop (writes to the log file, nothing is printed to the terminal)
while true; do echo "$(date '+%H:%M:%S') $(curl -s -m 2 http://localhost:8080/api/info | grep -o '"version": *"[^"]*"' || echo FAILED)"; sleep 0.5; done >> release-loop.log 2>&1

# the check after the release: prints 0
grep -c FAILED release-loop.log
```

![Zero downtime](screenshots/10-Zero-downtime.png)

### 11. Self-heal

Expected: after `kubectl scale deploy webapp-api -n webapp-stack --replicas=5`, the Deployment goes back to `2/2` within seconds.

![Self-heal](screenshots/11-Self-heal.png)

### 12. Rollback in Git

Expected: `git log --oneline` shows the release commit and its `Revert "..."` commit. After the revert, `/api/info` showed `task3` again; then `task5` was released again.

![Rollback in Git](screenshots/12-Rollback-in-Git.png)

### 13. PDB

Expected: `MIN AVAILABLE 1`, `ALLOWED DISRUPTIONS 1`.

![PDB](screenshots/13-PDB.png)

### 14. Drain

Expected: after `kubectl drain node-1 --ignore-daemonsets --delete-emptydir-data` and `kubectl uncordon node-1`, all nodes are `Ready` and none is `SchedulingDisabled`.

![Drain](screenshots/14-Drain.png)

### 15. Data kept

Expected: `/api/messages` still returns my messages from Task 3, so MySQL found its data again after Argo CD recreated the PV.

![Data kept](screenshots/15-Data-kept.png)

---

## Differences from the Expected Results

### `minikube` commands replaced
The cluster is kubeadm, so `minikube start` and `minikube image ls` are not used. In Step 7, the data check `minikube ssh -n minikube-m02 -- ls /data/webapp-mysql` became `ssh node-0 -- ls /data/webapp-mysql`, and `write/` was still there.

### `task5` image not loaded with `minikube image load`
`webapp-api:task5` was exported with `docker save` and imported on all nodes with Ansible, next to the `task3` images. The Deployments use `imagePullPolicy: IfNotPresent`, so Pods starting without `ErrImagePull`/`ImagePullBackOff` confirm the image is on the nodes.

### Port-forwards from the kubeadm admin context
The port-forwards for the Ingress Controller (`8080:80`) and for Argo CD (`8443:443`) use the kubeadm admin context instead of `minikube`.

### Ingress health check overridden in Argo CD
On my bare-metal cluster the Ingress never gets a load balancer address, so Argo CD could not mark the Application `Healthy`. I overrode the health check of Ingress resources in `argocd-cm` (see Problems and Fixes).

### Loop output written to a log file
The task asks for a screenshot of the loop terminal during the release. The loop printed nothing to the terminal: it wrote a timestamped line per call to `release-loop.log` (pushed to this repository), and Check 10 shows the loop command and `grep -c FAILED release-loop.log` returning `0`.

### `node-1` drained
The PV pins all MySQL Pods to `node-0`, so the drain in Step 13 was done on `node-1`, which ran a `webapp-api` Pod.

---

## Problems and Fixes

### 1. Application stayed `Progressing` because of the Ingress
**Symptom:** the Application `webapp` was `Synced` but never became `Healthy`.
**Cause:** Argo CD's built-in health check for an Ingress waits until the Ingress has a load balancer address in its status. The cluster is bare-metal and has no load balancer, so `webapp-ingress` never gets one and stays `Progressing`.
**Fix:** I replaced the Ingress health check in the `argocd-cm` ConfigMap with one that always reports `Healthy`:

```bash
kubectl patch configmap argocd-cm -n argocd --type merge -p '{"data":{"resource.customizations.health.networking.k8s.io_Ingress":"hs = {}\nhs.status = \"Healthy\"\nhs.message = \"Ingress health check overridden\"\nreturn hs\n"}}'
```

The Application then became `Healthy`. This setting lives in the cluster (not in Git or in the chart), so it has to be applied again if Argo CD is reinstalled.

---

## Summary

The Task 3 chart now has probes, a zero-downtime rolling update and a PodDisruptionBudget, and it is deployed by Argo CD from the `webapp-gitops` repository instead of `helm install`. The app Pods report readiness on `/ready` (both MySQL servers answer) and liveness on `/health`, and the MySQL Pods use `exec` probes with a startup probe for the slow first start. A change in Git is a release: `task5` was rolled out with one new Pod at a time and no `FAILED` line in `release-loop.log`, a manual `kubectl scale` was reverted by self-heal, and `git revert` rolled the release back to `task3`. The PodDisruptionBudget kept one `webapp-api` Pod available while `node-1` was drained, and the MySQL data from Task 3 survived the move from Helm to Argo CD. The deviations from the task come from the kubeadm, bare-metal, air-gapped environment and are documented above.