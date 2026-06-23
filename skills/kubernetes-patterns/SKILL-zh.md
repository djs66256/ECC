---
name: kubernetes-patterns
description: Kubernetes 工作负载模式、资源管理、RBAC（基于角色的访问控制）、探针（Probes）、自动伸缩（Autoscaling）、ConfigMap/Secret（配置映射/密钥）处理以及面向生产环境的 kubectl 调试方法。
metadata:
  origin: ECC
translated_from: "community"
translated_at: "2026-06-22"
---

# Kubernetes 模式

面向生产环境的 Kubernetes 模式，用于可靠地部署、管理和调试工作负载。

## 何时激活

- 编写 Kubernetes 清单（Manifests），包括 Deployments（部署）、Services（服务）、Ingress（入口）、Jobs（作业）
- 配置资源请求/限制、存活/就绪探针（Liveness/Readiness Probes）
- 设置 RBAC（基于角色的访问控制）、命名空间（Namespaces）或 ServiceAccounts（服务账户）
- 在 K8s 中管理配置和密钥
- 调试 CrashLoopBackOff（崩溃循环回退）、OOMKilled（内存耗尽）、Pending Pods（待调度 Pod）或镜像拉取错误
- 配置 HPA（水平 Pod 自动伸缩器）或 PodDisruptionBudgets（Pod 中断预算）
- 审查 K8s YAML 的安全性和正确性

## 何时使用

> 同上方 **何时激活**。此别名满足仓库 skill-format 约定。在编写、审查或调试 Kubernetes YAML 和工作负载时均可使用本 skill。

## 工作原理

本 skill 提供**可直接复制使用、面向生产环境的 YAML 模式**和 **kubectl 调试命令**，按任务分类如下：

1. **Deployment 模板** — 一个完整配置的生产级 Deployment（部署），包含安全上下文（Security Context）、滚动更新策略、全部三种探针类型、资源限制以及从 ConfigMap/Secret 注入的环境变量。
2. **探针** — 启动探针（Startup Probe）与存活探针（Liveness Probe）、就绪探针（Readiness Probe）的决策表，包含正确的 `failureThreshold × periodSeconds` 计算。
3. **Services 和 Ingress** — ClusterIP（集群 IP）、LoadBalancer（负载均衡器）以及带 cert-manager 注解的 TLS Ingress 模式。
4. **ConfigMaps 和 Secrets** — `envFrom`、文件挂载和外部密钥管理指导。
5. **资源管理** — 按工作负载类型（Web API、JVM、Worker、Sidecar）的资源请求与限制经验法则。
6. **RBAC** — 最小权限的 ServiceAccount → Role → RoleBinding 链路。
7. **HPA 和 PDB** — 自动伸缩和节点排空安全配置。
8. **Jobs 和 CronJobs** — 一次性任务和定时任务的工作负载模式及正确的 `restartPolicy`。
9. **kubectl 速查表** — 日志、exec、回滚、端口转发、dry-run 及常见错误诊断命令。
10. **反模式和清单** — 不应做的事项，以及安全/可靠性/可观测性检查清单。

## 示例

以下章节提供了完整、可运行的示例。快速参考：

| 任务 | 跳转至 |
|------|--------|
| 完整的生产级 Deployment YAML | [核心工作负载模式](#core-workload-patterns) |
| 探针配置 | [探针](#probes--liveness-readiness-startup) |
| RBAC 最小权限设置 | [RBAC](#rbac--roles-and-serviceaccounts) |
| 调试 CrashLoopBackOff | [kubectl 调试速查表](#kubectl-debugging-cheatsheet) |
| 自动伸缩 | [HPA](#horizontal-pod-autoscaler-hpa) |

---

## 核心工作负载模式

### Deployment — 生产模板

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: my-app
  namespace: my-namespace
  labels:
    app: my-app
    version: "1.0.0"
spec:
  replicas: 3
  selector:
    matchLabels:
      app: my-app
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1          # Allow 1 extra pod during update
      maxUnavailable: 0    # Never reduce below desired count
  template:
    metadata:
      labels:
        app: my-app
        version: "1.0.0"
    spec:
      # Security context at pod level
      securityContext:
        runAsNonRoot: true
        runAsUser: 1001
        fsGroup: 1001

      # Graceful shutdown
      terminationGracePeriodSeconds: 30

      containers:
        - name: my-app
          image: ghcr.io/org/my-app:1.0.0   # Never use :latest
          imagePullPolicy: IfNotPresent

          ports:
            - containerPort: 8080
              protocol: TCP

          # Resource requests AND limits are both required
          resources:
            requests:
              cpu: "100m"
              memory: "128Mi"
            limits:
              cpu: "500m"
              memory: "256Mi"

          # Container security context
          securityContext:
            allowPrivilegeEscalation: false
            readOnlyRootFilesystem: true
            capabilities:
              drop:
                - ALL

          # Probes (see Probes section below)
          startupProbe:
            httpGet:
              path: /health
              port: 8080
            failureThreshold: 30
            periodSeconds: 5
          livenessProbe:
            httpGet:
              path: /health
              port: 8080
            initialDelaySeconds: 0
            periodSeconds: 30
            failureThreshold: 3
          readinessProbe:
            httpGet:
              path: /ready
              port: 8080
            initialDelaySeconds: 5
            periodSeconds: 10
            failureThreshold: 2

          # Environment from ConfigMap and Secret
          envFrom:
            - configMapRef:
                name: my-app-config
          env:
            - name: DB_PASSWORD
              valueFrom:
                secretKeyRef:
                  name: my-app-secrets
                  key: db-password

          # Writable tmp directory when readOnlyRootFilesystem: true
          volumeMounts:
            - name: tmp
              mountPath: /tmp

      volumes:
        - name: tmp
          emptyDir: {}
```

---

## 探针 — 存活、就绪、启动

理解何时使用每种探针至关重要：

| 探针 | 失败时的行为 | 适用场景 |
|------|-------------|---------|
| `startupProbe` | 启动缓慢时杀死容器 | 启动慢的应用（JVM、Python） |
| `livenessProbe` | 重启容器 | 检测死锁/挂起进程 |
| `readinessProbe` | 从 Service 端点中移除 | 临时不可用（数据库重连） |

```yaml
# Correct pattern: startupProbe covers slow startup,
# then liveness/readiness take over
startupProbe:
  httpGet:
    path: /health
    port: 8080
  failureThreshold: 30  # 30 * 5s = 150s max startup time
  periodSeconds: 5

livenessProbe:
  httpGet:
    path: /health
    port: 8080
  periodSeconds: 30
  failureThreshold: 3   # 3 * 30s = 90s before restart

readinessProbe:
  httpGet:
    path: /ready         # Separate endpoint: checks DB, cache, etc.
    port: 8080
  periodSeconds: 10
  failureThreshold: 2
```

```yaml
# WRONG: initialDelaySeconds without startupProbe
# If the app takes 60s to start, set a startupProbe instead
livenessProbe:
  httpGet:
    path: /health
    port: 8080
  initialDelaySeconds: 60   # BAD: Arbitrary wait, race condition
```

---

## Services（服务）和 Ingress（入口）

### Service 类型

```yaml
# ClusterIP (default) — internal-only
apiVersion: v1
kind: Service
metadata:
  name: my-app
  namespace: my-namespace
spec:
  selector:
    app: my-app
  ports:
    - port: 80
      targetPort: 8080
      protocol: TCP
  type: ClusterIP
```

```yaml
# LoadBalancer — external traffic (cloud providers)
spec:
  type: LoadBalancer
  ports:
    - port: 443
      targetPort: 8080
```

### 带 TLS 的 Ingress

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: my-app
  namespace: my-namespace
  annotations:
    nginx.ingress.kubernetes.io/ssl-redirect: "true"
    cert-manager.io/cluster-issuer: "letsencrypt-prod"
spec:
  ingressClassName: nginx
  tls:
    - hosts:
        - myapp.example.com
      secretName: my-app-tls
  rules:
    - host: myapp.example.com
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: my-app
                port:
                  number: 80
```

---

## ConfigMaps（配置映射）和 Secrets（密钥）

### ConfigMap — 非敏感配置

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: my-app-config
  namespace: my-namespace
data:
  LOG_LEVEL: "info"
  APP_ENV: "production"
  MAX_CONNECTIONS: "100"
  # Mount as a file for complex config
  app.yaml: |
    server:
      port: 8080
      timeout: 30s
```

```yaml
# Mount ConfigMap as a file
volumes:
  - name: config
    configMap:
      name: my-app-config
      items:
        - key: app.yaml
          path: app.yaml
volumeMounts:
  - name: config
    mountPath: /etc/app
    readOnly: true
```

### Secrets — 敏感数据

```bash
# Create secret from literal (CLI, then store in Vault/SOPS)
kubectl create secret generic my-app-secrets \
  --from-literal=db-password='s3cr3t' \
  --namespace=my-namespace \
  --dry-run=client -o yaml | kubectl apply -f -
```

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: my-app-secrets
  namespace: my-namespace
type: Opaque
# Values are base64-encoded (NOT encrypted — use Sealed Secrets or ESO for real encryption)
data:
  db-password: czNjcjN0  # base64 of 's3cr3t'
```

> **重要提示：** 原生 Kubernetes Secrets 仅经过 base64 编码，除非集群已配置加密，否则不会在静态存储时加密。生产环境请使用 [Sealed Secrets](https://github.com/bitnami-labs/sealed-secrets) 或 [External Secrets Operator](https://external-secrets.io)。

---

## 资源请求和限制

```yaml
resources:
  requests:       # Scheduler uses this to place the pod
    cpu: "100m"   # 100 millicores = 0.1 CPU
    memory: "128Mi"
  limits:         # Container is killed/throttled above this
    cpu: "500m"
    memory: "256Mi"
```

**经验法则：**

| 工作负载类型 | CPU 请求 | 内存请求 | 说明 |
|-------------|----------|---------|------|
| Web API | 100–250m | 128–256Mi | 限制设为请求的 2-4 倍 |
| Worker/Consumer | 250–500m | 256–512Mi | 内存限制等于请求，以保证可预测性 |
| JVM 应用 | 500m–1 | 512Mi–2Gi | 为 JVM 开销留出超出 `-Xmx` 的余量 |
| Sidecar | 10–50m | 32–64Mi | 保持最小 |

```yaml
# WRONG: No requests or limits — unpredictable scheduling, OOM evictions
containers:
  - name: app
    image: myapp:latest
    # Missing resources: {} — this is dangerous in production

# WRONG: Limits without requests — requests default to limits, over-reserves capacity
resources:
  limits:
    cpu: "2"
    memory: "1Gi"
  # requests missing — will default to limits values
```

---

## RBAC — 角色和服务账户

### 最小权限原则

**根据应用是否需要调用 Kubernetes API，提供两种模式：**

#### 模式 A — 应用不需要 Kubernetes API（大多数应用）

禁用 ServiceAccount 的令牌自动挂载。Role/RoleBinding 无需创建。

```yaml
# ServiceAccount with token disabled — safest default
apiVersion: v1
kind: ServiceAccount
metadata:
  name: my-app-sa
  namespace: my-namespace
automountServiceAccountToken: false   # No K8s API token injected into pods
```

```yaml
# Reference in Deployment — no token, no API access
spec:
  template:
    spec:
      serviceAccountName: my-app-sa
      automountServiceAccountToken: false   # Belt-and-suspenders: also set at pod level
```

#### 模式 B — 应用需要 Kubernetes API（Operator、控制器、配置监视器）

启用令牌并仅授予实际所需的权限。

```yaml
# 1. ServiceAccount — enable token for this SA
apiVersion: v1
kind: ServiceAccount
metadata:
  name: my-app-sa
  namespace: my-namespace
automountServiceAccountToken: true    # Token required: app calls K8s API
```

```yaml
# 2. Role — grant only what the app needs (namespace-scoped)
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: my-app-role
  namespace: my-namespace
rules:
  - apiGroups: [""]
    resources: ["configmaps"]
    verbs: ["get", "list", "watch"]    # Read-only, specific resource
  - apiGroups: [""]
    resources: ["secrets"]
    resourceNames: ["my-app-secrets"]  # Restrict to specific secret by name
    verbs: ["get"]
```

```yaml
# 3. Bind Role to ServiceAccount
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: my-app-rolebinding
  namespace: my-namespace
subjects:
  - kind: ServiceAccount
    name: my-app-sa
    namespace: my-namespace
roleRef:
  kind: Role
  apiGroup: rbac.authorization.k8s.io
  name: my-app-role
```

```yaml
# 4. Reference SA in Deployment
spec:
  template:
    spec:
      serviceAccountName: my-app-sa
      # automountServiceAccountToken defaults to true from SA — token is injected
```

---

## 水平 Pod 自动伸缩器（HPA）

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: my-app-hpa
  namespace: my-namespace
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: my-app
  minReplicas: 2      # Always at least 2 for HA
  maxReplicas: 10
  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: 70    # Scale up when avg CPU > 70%
    - type: Resource
      resource:
        name: memory
        target:
          type: Utilization
          averageUtilization: 80
```

> HPA 要求在所有容器上设置 `resources.requests` —— 它通过 `current / request` 计算利用率。

---

## PodDisruptionBudget（PDB，Pod 中断预算）

防止在节点排空或滚动更新期间有过多 Pod 同时下线：

```yaml
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: my-app-pdb
  namespace: my-namespace
spec:
  minAvailable: 2           # OR use maxUnavailable: 1
  selector:
    matchLabels:
      app: my-app
```

---

## 命名空间和多租户

```bash
# Create namespace with resource quotas
kubectl create namespace my-namespace

# Apply ResourceQuota to limit namespace consumption
kubectl apply -f - <<EOF
apiVersion: v1
kind: ResourceQuota
metadata:
  name: my-namespace-quota
  namespace: my-namespace
spec:
  hard:
    requests.cpu: "4"
    requests.memory: 4Gi
    limits.cpu: "8"
    limits.memory: 8Gi
    pods: "20"
EOF
```

---

## Jobs（作业）和 CronJobs（定时任务）

```yaml
# One-off Job (DB migration, data processing)
apiVersion: batch/v1
kind: Job
metadata:
  name: db-migrate
  namespace: my-namespace
spec:
  backoffLimit: 3          # Retry up to 3 times on failure
  ttlSecondsAfterFinished: 3600   # Auto-delete after 1h
  template:
    spec:
      restartPolicy: OnFailure    # Never for Jobs (not Always)
      containers:
        - name: migrate
          image: ghcr.io/org/my-app:1.0.0
          command: ["python", "manage.py", "migrate"]
          resources:
            requests:
              cpu: "100m"
              memory: "256Mi"
```

```yaml
# CronJob
apiVersion: batch/v1
kind: CronJob
metadata:
  name: cleanup-job
  namespace: my-namespace
spec:
  schedule: "0 2 * * *"         # 2am daily
  concurrencyPolicy: Forbid      # Don't run if previous still running
  successfulJobsHistoryLimit: 3
  failedJobsHistoryLimit: 1
  jobTemplate:
    spec:
      template:
        spec:
          restartPolicy: OnFailure
          containers:
            - name: cleanup
              image: ghcr.io/org/cleanup:1.0.0
              resources:
                requests:
                  cpu: "50m"
                  memory: "64Mi"
```

---

## kubectl 调试速查表

```bash
# --- Pod status and logs ---
kubectl get pods -n my-namespace
kubectl get pods -n my-namespace -o wide          # Show node assignment
kubectl describe pod <pod-name> -n my-namespace   # Events and state details
kubectl logs <pod-name> -n my-namespace           # Current logs
kubectl logs <pod-name> -n my-namespace --previous  # Logs from crashed container
kubectl logs <pod-name> -n my-namespace -c <container>  # Multi-container pod

# --- Execute into a running container ---
kubectl exec -it <pod-name> -n my-namespace -- sh
kubectl exec -it <pod-name> -n my-namespace -- bash

# --- Check resource usage ---
kubectl top pods -n my-namespace
kubectl top nodes

# --- Deployment operations ---
kubectl rollout status deployment/my-app -n my-namespace
kubectl rollout history deployment/my-app -n my-namespace
kubectl rollout undo deployment/my-app -n my-namespace      # Rollback
kubectl rollout undo deployment/my-app --to-revision=2 -n my-namespace

# --- Scale manually ---
kubectl scale deployment my-app --replicas=5 -n my-namespace

# --- Inspect events (cluster-wide issues) ---
kubectl get events -n my-namespace --sort-by='.lastTimestamp'

# --- Port-forward for local debugging ---
kubectl port-forward pod/<pod-name> 8080:8080 -n my-namespace
kubectl port-forward svc/my-app 8080:80 -n my-namespace

# --- Dry-run to validate YAML ---
kubectl apply -f deployment.yaml --dry-run=client
kubectl apply -f deployment.yaml --dry-run=server   # Validates against live cluster
```

### 诊断常见错误

```bash
# CrashLoopBackOff: container keeps crashing
kubectl logs <pod-name> --previous -n my-namespace  # Check crash logs
kubectl describe pod <pod-name> -n my-namespace     # Check exit code & OOMKilled

# ImagePullBackOff: can't pull image
kubectl describe pod <pod-name> -n my-namespace     # Check Events section
# Causes: wrong image tag, missing imagePullSecret, private registry

# Pending pod: not scheduled
kubectl describe pod <pod-name> -n my-namespace
# Causes: insufficient resources, no matching node selector, taint/toleration mismatch

# OOMKilled: out of memory
# Increase memory limits, check for memory leaks
kubectl describe pod <pod-name> -n my-namespace | grep -A5 "Last State"
```

---

## 反模式

```yaml
# BAD: Using :latest tag — non-deterministic deployments
image: myapp:latest

# GOOD: Pin to a specific immutable tag (SHA or semver)
image: ghcr.io/org/myapp:1.4.2
# or
image: ghcr.io/org/myapp@sha256:abc123...

# ---

# BAD: Running as root
securityContext: {}    # Defaults to root

# GOOD: Non-root with explicit UID
securityContext:
  runAsNonRoot: true
  runAsUser: 1001

# ---

# BAD: No resource limits — one pod can starve the entire node
containers:
  - name: app
    image: myapp:1.0.0
    # No resources defined

# GOOD: Always set requests and limits
resources:
  requests:
    cpu: "100m"
    memory: "128Mi"
  limits:
    cpu: "500m"
    memory: "256Mi"

# ---

# BAD: Storing plaintext secrets in ConfigMaps
apiVersion: v1
kind: ConfigMap
data:
  DB_PASSWORD: "mysecretpassword"   # NEVER — use Secret or external secrets manager

# ---

# BAD: ClusterAdmin for application service accounts
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding
roleRef:
  kind: ClusterRole
  name: cluster-admin    # Grants god-mode to your app

# ---

# BAD: minAvailable: 0 in PDB — defeats the purpose
spec:
  minAvailable: 0

# ---

# BAD: restartPolicy: Always in a Job (causes infinite restart loop)
spec:
  restartPolicy: Always   # Use OnFailure or Never for Jobs
```

---

## 最佳实践检查清单

### 安全
- [ ] 容器以非 root 用户运行（设置 `runAsNonRoot: true`，`runAsUser`）
- [ ] `readOnlyRootFilesystem: true` 配合 `emptyDir` 用于可写路径
- [ ] `allowPrivilegeEscalation: false`
- [ ] 丢弃所有能力（`capabilities.drop: [ALL]`）
- [ ] 每个应用使用专用 ServiceAccount，而非 `default`
- [ ] `automountServiceAccountToken: false`（除非需要）
- [ ] RBAC 遵循最小权限原则（使用 `Role` 而非 `ClusterRole`，除非必要）
- [ ] 通过 Sealed Secrets 或 External Secrets Operator 管理 Secrets

### 可靠性
- [ ] 配置全部 3 种探针类型（启动探针 + 存活探针 + 就绪探针）
- [ ] 每个容器均设置资源请求和限制
- [ ] 生产工作负载的 `minReplicas: 2+`
- [ ] 为有状态或关键服务定义 PodDisruptionBudget
- [ ] 使用 `RollingUpdate` 策略，设置 `maxUnavailable: 0`
- [ ] 为负载波动型服务配置 HPA

### 可观测性
- [ ] 应用暴露 `/health`（存活）和 `/ready`（就绪）端点
- [ ] 结构化 JSON 日志记录（日志中不包含 PII）
- [ ] 资源标签：`app`、`version`、`environment`

---

## 相关技能

- `docker-patterns` — 多阶段 Dockerfile 和镜像安全
- `deployment-patterns` — CI/CD 流水线、回滚策略、健康检查端点
- `security-review` — 更广泛的安全加固上下文
- `git-workflow` — 与 K8s 集成的 GitOps（ArgoCD / Flux 模式）
