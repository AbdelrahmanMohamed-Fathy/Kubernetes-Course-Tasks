# Task 3: MySQL Read Replicas, RBAC, NetworkPolicy & Helm

## Environment and Differences from the Task Description

This cluster is not the minikube cluster the task assumes. The differences below explain every place where my commands or results deviate from the original instructions.

| Topic | Task description | My environment |
|-------|------------------|----------------|
| Cluster | minikube, 3 nodes | **kubeadm**, 3 nodes: `server` (control plane), `node-0`, `node-1` |
| Network | Internet access | **Air-gapped** (no external access) |
| PV node | `minikube-m02` | **`node-0`** |
| Image loading | `minikube image load` | Images exported with `docker save` and imported on every node with **Ansible** (`ctr -n k8s.io images import`) |
| Node shell | `minikube ssh -n minikube-m02` | `ssh node-0` |
| Admin context | `minikube` | the kubeadm admin context |
| Cluster CA for `k8s-lab` | `~/.minikube/ca.crt` | the kubeadm cluster CA (`/etc/kubernetes/pki/ca.crt` on `server`) |
| API server | minikube address | `https://192.168.3.2:6443` |

---

## Task Structure

The folder contains only the Kubernetes resources and the Helm chart. The provided source files (the app code and the MySQL image files) are not included. The private key and the signed certificate of `dev-user` (`dev-user.key`, `dev-user.crt`) are also not included, because they are credentials.

- **`webapp-namespace.yml`** creates the namespace `webapp-stack` (kept from Task 2, not part of the chart).
- **`dev-user/`** contains the user and RBAC resources applied by the admin: the `CertificateSigningRequest` `dev-user`, the Role `webapp-developer` with its RoleBinding, and the ClusterRole `pv-manager` with its ClusterRoleBinding.
- **`webapp-stack/`** is the Helm chart installed by `dev-user` as release `webapp`. `values.yaml` holds the replicas, images and storage sizes; `templates/` holds the Secret, ConfigMap, PV, PVC, the `mysql-write`, `mysql-read` and `webapp-api` Deployments and Services, the NetworkPolicy and the Ingress.
- **`screenshots/`** contains the screenshots of every verification, named `XX-<check>.png`.

```
Task-3/
├── README.md
├── webapp-namespace.yml
├── dev-user/
│   ├── dev-user-csr.yaml
│   ├── webapp-developer.yaml
│   ├── webapp-developer-binding.yaml
│   ├── pv-manager.yaml
│   └── pv-manager-binding.yaml
├── webapp-stack/
│   ├── .helmignore
│   ├── Chart.yaml
│   ├── values.yaml
│   ├── charts/
│   └── templates/
│       ├── mysql-secret.yml
│       ├── webapp-config.yml
│       ├── mysql-pv.yml
│       ├── mysql-pvc.yml
│       ├── mysql-write-deployment.yml
│       ├── mysql-write-service.yml
│       ├── mysql-read-deployment.yml
│       ├── mysql-read-service.yml
│       ├── webapp-deployment.yml
│       ├── webapp-service.yml
│       ├── mysql-allow-app.yml
│       └── webapp-ingress.yml
└── screenshots/   # XX-<check>.png
```

### Helm values

| Value | Default |
|-------|---------|
| `app.replicaCount` / `mysql.write.replicaCount` / `mysql.read.replicaCount` | `2` / `1` / `2` |
| `app.image.repository` : `app.image.tag` | `webapp-api:task3` |
| `mysql.image.repository` : `mysql.image.tag` | `webapp-mysql:task3` (shared by `mysql-write` and `mysql-read`) |
| `storage.pv.size` / `storage.pvc.size` | `2Gi` / `2Gi` |

---

## Verification

All checks run as `dev-user` unless the check says **admin**.

### 1. Identity

Expected: `dev-user`, group `webapp-devs`.

![Identity](screenshots/01-Identity.png)

### 2. Rights inside

Expected: `yes` for `create ingresses` in `webapp-stack`, `yes` for `create persistentvolumes`.

![Rights inside](screenshots/02-Rights%20inside.png)

### 3. No rights outside

Expected: `kubectl get nodes` returns `Forbidden`.

![No rights outside](screenshots/03-No%20rights%20outside.png)

### 4. Release

Expected: `helm list` shows `webapp`, `deployed`.

![Release](screenshots/04-Release.png)

### 5. Objects

Expected: 3 Deployments, 3 Services, `mysql-pvc`, `mysql-secret`, `webapp-config`, `webapp-ingress`, `mysql-allow-app`.

![Objects](screenshots/05-Objects.png)

### 6. Replicas and images

Expected: `webapp-api 2/2`, `mysql-write 1/1`, `mysql-read 2/2`, all images with tag `task3`.

![Replicas and images](screenshots/06-Replicas%20and%20images.png)

### 7. Folders (admin)

Expected: `read write` in `/data/webapp-mysql`, and one folder per read Pod in `/data/webapp-mysql/read`. Run with `ssh node-0` instead of `minikube ssh -n minikube-m02`.

![Folders](screenshots/07-Folders.png)

### 8. Replication

Expected: `Replica_IO_Running: Yes`, `Replica_SQL_Running: Yes`.

![Replication](screenshots/08-Replication.png)

### 9. Read-only replica

Expected: `CREATE DATABASE` on `mysql-read` fails with `ERROR 1290 ... --super-read-only`.

![Read-only replica](screenshots/09-Read-only%20replica.png)

### 10. App config

Expected: `MYSQL_WRITE_HOST` and `MYSQL_READ_HOST` in the app's environment, no `MYSQL_HOST`.

![App config](screenshots/10-App%20config.png)

### 11. App info

Expected: `/api/info` returns `"version": "task3"`, `write_db` with `read_only: 0`, `read_db` with `read_only: 1`. The Ingress Controller is reached with a port-forward from the admin context.

![App info](screenshots/11-App%20info.png)

### 12. Write / read

Expected: the POST returns `written_to: mysql-write-...`, then the GET lists my message with `served_by: mysql-read-...`.

![Write / read](screenshots/12-Write%20-%20read.png)

### 13. App reaches MySQL

Expected: `connected` from a `webapp-api` Pod to `mysql-write:3306`.

![App reaches MySQL](screenshots/13-App%20reaches%20MySQL.png)

### 14. Others blocked

Expected: a `busybox` Pod without the `app: webapp-api` label times out on `mysql-write:3306`.

![Others blocked](screenshots/14-Others%20blocked.png)

### 15. Helm values

Expected: after `helm upgrade webapp ./webapp-stack -n webapp-stack --set app.replicaCount=3`, `webapp-api` shows READY `3/3`. Undone with `helm rollback webapp 1 -n webapp-stack`.

![Helm values](screenshots/15-Helm%20values.png)

---

## Differences from the Expected Results

### `minikube-m02` replaced by `node-0`
Everywhere the task mentions `minikube-m02` (the PV `nodeAffinity`, the data cleanup in Step 1 and Check 7), I used `node-0`. All 3 MySQL Pods run on `node-0` because the PV is pinned there.

### Images not checked with `minikube image ls`
The `task3` images were exported with `docker save` and imported on all nodes with Ansible, next to the `task2` images. The Deployments use `imagePullPolicy: IfNotPresent`, so Pods starting without `ErrImagePull`/`ImagePullBackOff` (Check 6) confirm the images are on the nodes.

### Port-forward from the kubeadm admin context
Check 11 uses `kubectl --context <admin-context> port-forward -n ingress-nginx svc/ingress-nginx-controller 8080:80` instead of `--context minikube`. `dev-user` has no rights in `ingress-nginx`, as the task expects.

### One image value for both MySQL Deployments
`mysql-write` and `mysql-read` use the same image, so the chart has one `mysql.image` block instead of one per Deployment.

### `dev-user` certificate valid for 24 hours
The CSR sets `expirationSeconds: 86400`, so the signed certificate expires after one day. After that, a new CSR has to be approved and the user's credentials in the kubeconfig updated.

### Screenshot name of Check 12
A file name can't contain `/`, so the screenshot of the check "Write / read" is named `12-Write - read.png`.

---

## Problems and Fixes

### 1. MySQL Pods used the app image
**Symptom:** the read Pods never became Ready; `kubectl describe` showed `exec: "mysqladmin": executable file not found in $PATH`.
**Cause:** both MySQL templates took their image from `.Values.app.image`, so they ran `webapp-api:task3`.
**Fix:** the MySQL templates now use `"{{ .Values.mysql.image.repository }}:{{ .Values.mysql.image.tag }}"`, checked with `helm template ... | grep image:`.

### 2. `node-0` ran out of memory
**Symptom:** the MySQL Pods stayed `0/1` with no probe events, and `kubectl logs`/`exec` hung. With `-v=6`, the API server's call to the kubelet failed with `TLS handshake timeout` on `192.168.3.3:10250`, and `node-0` was `NotReady`.
**Cause:** the PV pins all 3 MySQL servers to `node-0`, next to an app Pod, and none of them have resource limits. Starting 3 MySQL 8 servers at once filled the node's memory and the kubelet stopped responding.
**Fix:** `node-0` was given **4 GB of RAM** in Proxmox. The Helm release was not affected: it is stored as Secrets in `webapp-stack` on the control plane.

### 3. MySQL config ignored and first-start setup skipped
**Symptom:** `SHOW REPLICA STATUS` returned nothing. MySQL logged `World-writable config file '/etc/mysql/conf.d/replication.cnf' is ignored`; the replicas had `server_id = 1` and `super_read_only = 0`, and `mysql-write` had no `webapp` database. Every MySQL Pod had restarted once about 10 seconds after its first start.
**Cause:** the provided `mysql/` files had lost their Unix permissions (`replication.cnf` was `-rwxrwxrwx` in the image) and had Windows (CRLF) line endings. MySQL ignored the world-writable config, and the first start failed. On the restart the data folder was no longer empty, so the image's setup (`01-setup.sh`: databases, users, replication) was skipped. This is the same problem I fixed in Task 2 for the `task2` image.
**Fix:** I converted the provided files to LF (`sed -i 's/\r$//'`) and **edited the provided MySQL `Dockerfile`** to set the permissions inside the image:

```dockerfile
FROM mysql:8.4

# Default database, application user and replication user.
# Override any of them with environment variables at runtime.
# MYSQL_ROOT_PASSWORD has no default: it must be given at runtime.
ENV APP_DB_NAME=webapp \
    APP_DB_USER=webapp \
    APP_DB_PASSWORD=webapp123 \
    MYSQL_REPL_USER=repl \
    MYSQL_REPL_PASSWORD=repl123 \
    MYSQL_ROLE=source \
    MYSQL_INITDB_SKIP_TZINFO=1

# Server settings needed for source/replica replication
COPY --chmod=0644 conf/replication.cnf /etc/mysql/conf.d/replication.cnf

# Tables and default data used by the app
COPY --chmod=0644 schema/schema.sql /opt/webapp/schema.sql
RUN chmod 0755 /opt/webapp

# Runs once, on the first start with an empty data directory
COPY --chmod=0644 initdb/01-setup.sh /docker-entrypoint-initdb.d/01-setup.sh
```

Then I rebuilt `webapp-mysql:task3`, imported it on the nodes again with Ansible, uninstalled the release, deleted `/data/webapp-mysql/write` and `/data/webapp-mysql/read` on `node-0`, and installed the chart again. This is the only change made to the provided files.

---

## Summary

The stack runs in `webapp-stack` as the Helm release `webapp`, installed by `dev-user`, a certificate-based user whose rights are limited by RBAC to this namespace (plus PVs). MySQL is split into `mysql-write` (1 source) and `mysql-read` (2 read-only replicas) that replicate from it, each with its own folder on the shared PV on `node-0`. The app sends writes to `mysql-write` and reads to `mysql-read`, and the NetworkPolicy `mysql-allow-app` only lets the app and the MySQL Pods reach port 3306. The deviations from the task come from the kubeadm, air-gapped environment and are documented above.