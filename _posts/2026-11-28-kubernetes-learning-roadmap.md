# Kubernetes Learning Roadmap

Kubernetes is the standard platform for running containers in production, but it has a reputation for being hard to learn. Part of the reason is its size: networking, storage, security, scheduling, and a long list of resource types all show up at once. This roadmap breaks the journey into clear stages, so you always know what to learn next. Follow it in order, build small projects along the way, and revisit earlier topics as you grow.

## Stage 1: Prerequisites

Kubernetes builds on Linux, networking, and containers. Gaps here make everything later feel like magic.

- **Linux basics**: Processes, users and permissions, the file system, environment variables, and systemd.
- **Networking basics**: IP addresses, subnets, ports, DNS, NAT, and the difference between TCP and UDP.
- **Containers**: Images, layers, registries, and how a container differs from a virtual machine.
- **Docker**: Writing a `Dockerfile`, building and tagging images, running containers, and mapping ports and volumes.
- **Docker Compose**: Running a small multi-container application on one machine.
- **YAML**: Maps, lists, multi-line strings, and multiple documents in one file separated by `---`.

**Practice**: Containerize a small web application and its database with Docker Compose, then push the application image to a registry.

## Stage 2: Core Concepts and Architecture

Before writing manifests, understand what Kubernetes is and how its pieces fit together.

- **Why orchestration**: Self-healing, scheduling, scaling, service discovery, and rolling updates.
- **Declarative model**: Desired state vs. actual state, and the reconciliation loop that closes the gap.
- **Control plane**: The API server, etcd, the scheduler, and the controller manager.
- **Worker nodes**: The kubelet, kube-proxy, and the container runtime (containerd or CRI-O).
- **Kubernetes objects**: `apiVersion`, `kind`, `metadata`, `spec`, and `status`.
- **Namespaces, labels, and selectors**: How Kubernetes groups and finds resources.

**Practice**: Draw the architecture of a cluster from memory, then trace what happens from `kubectl apply` until a container is running on a node.

## Stage 3: A Local Cluster and kubectl

You learn Kubernetes by using it. Set up a cluster you can break freely.

- **Local clusters**: kind, minikube, k3d, or the Kubernetes option in Docker Desktop.
- **kubectl basics**: `get`, `describe`, `apply`, `delete`, `logs`, `exec`, and `port-forward`.
- **Contexts and kubeconfig**: Switching between clusters and namespaces.
- **Output and inspection**: `-o yaml`, `-o wide`, `--watch`, and `kubectl explain` for built-in field docs.
- **Imperative vs. declarative**: Why `kubectl apply -f` with files in Git beats one-off `kubectl run` commands.

**Practice**: Create a kind cluster, deploy NGINX with one command, inspect it with `describe` and `logs`, then delete it and recreate it from a YAML file.

## Stage 4: Workloads

Workloads are the resources that actually run your containers.

- **Pods**: The smallest deployable unit, multi-container Pods, sidecars, and init containers.
- **ReplicaSets**: Keeping a fixed number of identical Pods running.
- **Deployments**: Rolling updates, rollout history, and `kubectl rollout undo`.
- **StatefulSets**: Stable names and storage for databases and other stateful applications.
- **DaemonSets**: Running one Pod on every node, for example for log collectors.
- **Jobs and CronJobs**: Run-to-completion and scheduled batch work.
- **Pod lifecycle**: Phases, restart policies, and common failures such as `CrashLoopBackOff` and `ImagePullBackOff`.

**Practice**: Deploy your Stage 1 application as a Deployment, roll out a new image version, break it on purpose, and roll it back.

## Stage 5: Services and Networking

Pods come and go, and their IP addresses change. Networking resources give them stable ways to be reached.

- **Kubernetes networking model**: Every Pod gets its own IP, and the role of CNI plugins such as Calico and Cilium.
- **Services**: `ClusterIP`, `NodePort`, `LoadBalancer`, and headless Services.
- **Cluster DNS**: How CoreDNS resolves names like `my-service.my-namespace.svc.cluster.local`.
- **Ingress**: Host- and path-based routing with an ingress controller such as ingress-nginx.
- **Gateway API**: The newer, more expressive successor to Ingress.
- **Network Policies**: Restricting which Pods may talk to each other.

**Practice**: Expose your application through an Ingress with two paths, then add a Network Policy so only the application can reach the database.

## Stage 6: Configuration and Storage

Real applications need configuration, credentials, and data that survives restarts.

- **ConfigMaps**: Injecting settings as environment variables or mounted files.
- **Secrets**: Storing credentials, why base64 is not encryption, and enabling encryption at rest.
- **Volumes**: `emptyDir`, `hostPath`, and projected volumes.
- **Persistent storage**: PersistentVolumes, PersistentVolumeClaims, and access modes.
- **StorageClasses**: Dynamic provisioning of cloud disks or network storage.
- **External secrets**: Tools like External Secrets Operator or Sealed Secrets for keeping secrets out of Git.

**Practice**: Move your database to a StatefulSet with a PersistentVolumeClaim, load its password from a Secret, delete the Pod, and confirm the data survives.

## Stage 7: Scheduling, Resources, and Health

Kubernetes can only keep applications healthy and well-placed if you tell it what they need.

- **Requests and limits**: CPU and memory, Quality of Service classes, and out-of-memory kills.
- **Probes**: Liveness, readiness, and startup probes, and the mistakes that cause restart loops.
- **Scheduling controls**: Node selectors, node affinity, Pod affinity and anti-affinity, and topology spread constraints.
- **Taints and tolerations**: Reserving nodes for specific workloads.
- **Autoscaling**: The Horizontal Pod Autoscaler, the Vertical Pod Autoscaler, and the Cluster Autoscaler or Karpenter.
- **Disruption control**: PodDisruptionBudgets for safe node maintenance.
- **Quotas**: ResourceQuotas and LimitRanges per namespace.

**Practice**: Add requests, limits, and probes to your application, configure an HPA, and generate load to watch it scale out and back in.

## Stage 8: Security

A cluster runs many workloads side by side, so security mistakes spread quickly.

- **Authentication**: Users, groups, and ServiceAccounts.
- **RBAC**: Roles, ClusterRoles, RoleBindings, and the principle of least privilege.
- **Pod security**: Security contexts, running as non-root, read-only root file systems, and dropping Linux capabilities.
- **Pod Security Standards**: The Privileged, Baseline, and Restricted profiles enforced by Pod Security Admission.
- **Image security**: Scanning images with Trivy, using minimal base images, and verifying signatures.
- **Policy engines**: Enforcing rules with Kyverno or OPA Gatekeeper.
- **Cluster hardening**: Protecting the API server, etcd, and kubelet, and checking against the CIS Kubernetes Benchmark.

**Practice**: Give your application its own ServiceAccount with minimal RBAC permissions, enforce the Restricted profile on its namespace, and fix whatever breaks.

## Stage 9: Packaging and Delivery

Hand-written YAML does not scale across many services and environments. Learn the tools that manage it.

- **Helm**: Charts, values files, templates, releases, and upgrades.
- **Kustomize**: Bases and overlays for per-environment changes without templates.
- **CI pipelines**: Building, scanning, and pushing images, then updating manifests.
- **GitOps**: Using Argo CD or Flux to sync the cluster with a Git repository.
- **Deployment strategies**: Rolling updates, blue-green, and canary releases with tools like Argo Rollouts.

**Practice**: Package your application as a Helm chart with dev and prod values, then deploy it with Argo CD so that a Git commit triggers each release.

## Stage 10: Observability and Troubleshooting

When something breaks in a distributed system, you need data and a method to find the cause.

- **Debugging workflow**: `kubectl get events`, `describe`, `logs --previous`, and `kubectl debug` with ephemeral containers.
- **Metrics**: metrics-server, Prometheus, and Grafana dashboards.
- **Logging**: Collecting container logs with Fluent Bit and storing them in Loki or Elasticsearch.
- **Tracing**: Distributed tracing with OpenTelemetry.
- **Alerting**: Alerts on symptoms such as error rate and latency, not just CPU usage.
- **Common failures**: Pending Pods, failing probes, DNS problems, and Services with no endpoints.

**Practice**: Install Prometheus and Grafana with Helm, build a dashboard for your application, then break the application five different ways and diagnose each one.

## Stage 11: Production and Managed Kubernetes

Running a cluster for real users adds concerns that a local cluster hides.

- **Managed services**: Amazon EKS, Google GKE, and Azure AKS, and what each manages for you.
- **Cluster operations**: Version upgrades, node pool management, and backups with Velero.
- **High availability**: Multiple control plane nodes, multiple availability zones, and spreading replicas.
- **Multi-tenancy**: Isolating teams with namespaces, quotas, RBAC, and Network Policies.
- **Cost management**: Right-sizing requests, spot instances, and tools like Kubecost.
- **Infrastructure as code**: Provisioning clusters with Terraform or Pulumi.

**Practice**: Provision a managed cluster with Terraform, deploy your application through your GitOps pipeline, and perform a Kubernetes version upgrade without downtime.

## Stage 12: Advanced Topics

Once the core feels comfortable, explore how to extend Kubernetes itself.

- **Custom Resource Definitions (CRDs)**: Adding your own resource types to the API.
- **Operators**: Controllers that encode operational knowledge, built with Kubebuilder or the Operator SDK.
- **Admission webhooks**: Validating and mutating resources as they are created.
- **Service meshes**: mTLS, traffic splitting, and retries with Istio or Linkerd.
- **Serverless on Kubernetes**: Knative and event-driven autoscaling with KEDA.
- **Multi-cluster**: Federation, cluster fleets, and disaster recovery across regions.

**Practice**: Write a simple operator that watches a custom resource and creates a Deployment and Service from it.

## Certifications

Certifications give your learning a clear target and are well recognized by employers.

- **KCNA (Kubernetes and Cloud Native Associate)**: A multiple-choice entry-level exam covering Stages 1 to 3.
- **CKAD (Certified Kubernetes Application Developer)**: A hands-on exam focused on workloads, configuration, and networking from Stages 4 to 7.
- **CKA (Certified Kubernetes Administrator)**: A hands-on exam on cluster setup, operations, and troubleshooting.
- **CKS (Certified Kubernetes Security Specialist)**: An advanced hands-on exam on Stage 8 topics. It requires a valid CKA.

## Tips for Success

- **Use the official docs**: The Kubernetes documentation is excellent, and it is the only resource allowed during the CKA, CKAD, and CKS exams.
- **Type, don't copy**: Writing manifests and `kubectl` commands by hand builds the muscle memory you need for debugging.
- **Break things on purpose**: Delete Pods, drain nodes, and misconfigure probes to see how Kubernetes reacts.
- **Read the events**: `kubectl describe` and `kubectl get events` usually tell you exactly what went wrong.
- **Build projects**: Reading is not enough. Run a real application end to end, from image build to production dashboard.

Follow this roadmap step by step, and you will move from running a single container to designing, deploying, and operating applications on Kubernetes with confidence.
