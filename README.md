# Secure AI Cloud Infrastructure | GPU Inference on Kubernetes

**Status: architecture design and proposed lab only.** No cluster, GPU, workload, or cloud resources have been deployed for this portfolio project. No performance results or test outcomes are claimed.

This case study describes an inference platform for a fictional organization, Northstar Services. Its internal application calls a small synthetic text-classification model called **Northstar-Classifier**. The design focuses on infrastructure ownership: secure connectivity, GPU scheduling, capacity planning, reliability, automation and operational cost. Model development, training, and production data are outside scope.

## 1. Requirements and design assumptions

| Requirement | Proposed target / approach |
|---|---|
| Inference workload | Stateless HTTPS inference API; synthetic requests only |
| Security | Private Kubernetes API and private application ingress; no public worker IPs |
| Reliability | Two warm replicas for the illustrative production design; one CPU-only replica in a proposed local lab |
| Performance | Measure p95 request latency, error rate and throughput against a target of 500 ms p95 at 10 requests/sec; targets are illustrative, not measurements |
| Capacity | One full NVIDIA GPU per inference pod in the initial design; select the actual SKU after benchmarking model size, memory and latency |
| Scaling | Minimum baseline plus bounded horizontal scaling driven by request load; add GPU nodes when eligible pods cannot be scheduled |
| Operations | Record deployment/model digests, rollback history, on-call alerts, budget guardrails and ownership |

## 2. Target architecture (Azure first)

```mermaid
flowchart TB
  app["Internal application clients"] --> ingress["Internal load balancer / ingress - TLS"]
  ops["Authorized platform operations"] --> api["Private AKS API"]
  cicd["Approved CI/CD runner"] --> registry["ACR Premium - approved image digests"]
  cicd --> api
  subgraph azure["Azure workload VNet and private connectivity"]
    ingress --> svc["Inference Kubernetes Service"]
    api --> cpu["CPU system / application node pool"]
    api --> gpu["Dedicated Linux GPU node pool"]
    svc --> pods["Inference pods - one GPU request each"]
    pods --- gpu
    pe["Private endpoints + private DNS"]
    gpu --> pe
    cpu --> pe
    pe --> registry
    pe --> store["Model artifact storage"]
    pe --> vault["Key Vault"]
    gpu --> dcgm["DCGM GPU telemetry"]
  end
  id["Microsoft Entra ID / Workload ID"] -.-> api
  id -.-> pods
  dcgm --> monitor["Managed Prometheus / Grafana"]
  pods --> monitor
  monitor --> alerts["Alerting and platform on-call"]
  budget["Cost Management budgets and tags"] -.-> gpu
```

The AKS Standard design uses a dedicated CPU system node pool, one NVIDIA GPU user pool, an internal service endpoint, and platform-owned private DNS/routing. A private AKS control plane does **not** by itself make the inference endpoint or image pulls private. Internal ingress, private endpoint DNS, route tables, firewall rules and required AKS egress must be configured and validated separately. Use a connected runner and approved operator path; mirror required images into the approved registry where the platform supports it.

The model artifact and container image are versioned separately with immutable identifiers. Model startup readiness waits until the selected artifact is loaded and a small health request succeeds. The same Service routes only to ready inference replicas; no mutable model data is assumed on a node. Synthetic telemetry is useful for design review, but cannot establish GPU performance.

## 3. GPU provisioning: quota is not capacity

An approved region and SKU are not sufficient to guarantee that a cluster can grow. The following controls must all pass independently:

1. Check that the GPU VM family, node image, Kubernetes release, region and zones support the chosen GPU stack.
2. Check **regional total vCPU quota and VM-family vCPU quota**. A GPU SKU with 8 vCPUs consumes eight units of family quota per node, not one. Any Azure reservation or capacity arrangement is a separate question.
3. Check real-time capacity and placement availability for the SKU/zone. A quota increase does not create hardware capacity. Document compatible alternative SKUs and zones; use another region only when architecture, policy, latency, and data-location requirements permit.
4. Plan IP/subnet capacity, GPU node pool maximum, temporary surge/upgrade capacity, and the CPU pool's contribution to the overall regional quota.
5. Define a conservative budget and cap. Never assume scale-out succeeds just because Cluster Autoscaler is enabled.

**Illustrative sizing arithmetic** (not a real SKU or actual cluster):

| Scenario | GPU pods/nodes | GPU count | GPU-family vCPU demand |
|---|---:|---:|---:|
| Baseline | 2 | 2 | 16 |
| Peak planned demand | 3 | 3 | 24 |
| Peak with one rollout surge node | 4 | 4 | 32 |

Assumes one physical GPU and eight vCPUs per node, one inference pod per GPU, and adequate CPU/memory for the pod plus system overhead. A production decision requires real inference measurements, model GPU memory usage, device capabilities, actual SKU sizing, current capacity and pricing. The regional total must also accommodate CPU nodes and other resources. GPU node pool maximum and quota must allow the surge if zero unavailable replicas during a rollout is required.

## 4. GPU software stack and scheduling

Choose one supported GPU stack for a node pool. Prefer AKS-managed GPU components if supported for the selected cluster, region, node OS and SKU; recheck availability and preview/product limitations. For a self-managed path, use a compatible vendor driver, NVIDIA container runtime and Kubernetes NVIDIA device plugin. Avoid installing a second GPU operator/plugin on an already managed pool.

The **driver** gives the host access to hardware; the **container runtime** makes the device/compatible libraries available to a container; the **device plugin** reports schedulable extended resources to kubelet. In the conventional plugin path, inspect Node capacity/allocatable for `nvidia.com/gpu` and request that resource explicitly. A Ready node without an advertised GPU resource is not ready for GPU pods.

Conceptual excerpt for the dedicated pool (the full Deployment, image, probes and resource sizing come later). The label and taint are team-defined, not automatic vendor labels.

```yaml
spec:
  template:
    spec:
      nodeSelector:
        workload-pool: inference-gpu
      tolerations:
        - key: dedicated
          operator: Equal
          value: inference
          effect: NoSchedule
      containers:
        - name: inference
          resources:
            limits:
              nvidia.com/gpu: 1
```

Kubernetes treats a GPU limit as the corresponding request when no GPU request is given. If both are specified, the values must be equal. The example does not specify a runnable image and is **not deployable as-is**. In a complete manifest, size CPU and memory separately, define startup/readiness/liveness probes, and pin the approved GPU-compatible container image by digest.

Place GPU workloads on a dedicated tainted pool; use node selectors/affinity and allowed tolerations together. Add topology spread constraints for reliability only where real GPU capacity supports that placement. Dedicated GPUs simplify initial accounting and reduce sharing risks. MIG (on supported hardware) or time-slicing would require a separate design review, different advertised resources/settings, and evidence that their performance and isolation fit the workload. Do not treat shared GPUs as a security boundary.

## 5. Scale and operate the service

- The application load metric drives Horizontal Pod Autoscaler (HPA), using a supported custom-metric pipeline for request rate, in-flight requests or queue depth. CPU alone may not reflect inference pressure. Set explicit min/max replicas and a scale-down stabilization period.
- Cluster Autoscaler acts on unschedulable pods that could fit a configured node pool and have resources available. It does not itself drive replica counts or guarantee GPU capacity. Keep a bounded GPU pool, and alert when pending pods remain unschedulable or maximum is approached.
- Keep baseline replicas warm for latency-sensitive use; model download, node provisioning and GPU initialization make scale-from-zero unsuitable for strict response targets without an explicit cold-start design.
- Prefer separate production and nonproduction subscriptions/accounts and clusters. Restrict who can deploy GPU workloads with Kubernetes RBAC, policy and namespace quotas where applicable.
- Use Azure tags and ownership records for cost allocation. Budget tolerance, quota limits, bounded replica/node counts and teardown ownership are different safeguards. Budget alerts do not automatically stop Azure spending.

## 6. Security and telemetry

| Control | Design |
|---|---|
| Operator identity | Microsoft Entra authorization and least-privilege Kubernetes RBAC; approved private API access; short-lived credentials |
| Workload identity | OIDC-federated Microsoft Entra Workload ID for Azure APIs; narrowly scoped artifact/secret permissions; no static cloud keys in images |
| Supply chain | ACR Premium behind Private Link, explicit pull authorization for the kubelet identity, private DNS and vetted images pinned by digest; scan images and enforce an admission policy |
| Network | Internal TLS ingress with app authentication/authorization; NSG/firewall egress policy and Kubernetes NetworkPolicy; verify DNS, image layer pulls and private endpoint routing |
| Workload isolation | Dedicated GPU nodes, permitted image/namespace/identity constraints, restricted app pod security settings; separately review privileged platform device-plugin/exporter DaemonSets |
| Data protection | Synthetic requests only; no raw prompts, inference payloads or secrets recorded in logs or metric labels; encrypt artifacts and use controlled retention |
| Telemetry | Prometheus plus NVIDIA DCGM exporter, logs/traces and application metrics; Grafana dashboard and Azure Monitor notification workflow |

A useful dashboard correlates GPU utilization, framebuffer memory usage, temperature, power, device errors and device allocation with per-model inference latency, queue time, error rate, throughput, startup time, replica health and Kubernetes scheduling events. Avoid sensitive/high-cardinality labels. Alert separately on **no data** (missing telemetry), a GPU device failure, deployment health and a customer-facing symptom. High GPU utilization is not inherently a failure; low utilization likewise does not prove that a model is healthy or economical. Measure cost per successful request after benchmarking, and compare alternatives before committing to reserved capacity.

See [Capacity, resilience and troubleshooting checklist](CAPACITY-AND-OPERATIONS.md) for proposed acceptance criteria and the CPU-only practice exercise.

## 7. Multi-cloud comparison: Amazon EKS

The Kubernetes application layer can be portable; cloud networking, identities, node lifecycle and cost tooling need distinct implementation.

| Concern | Azure-first design (AKS) | AWS counterpart (EKS) |
|---|---|---|
| Control plane | Private AKS API and private DNS | EKS private Kubernetes API endpoint; management API connectivity is separate |
| Workload compute | Dedicated NVIDIA GPU node pool plus CPU pool | Dedicated GPU node group with compatible EKS-optimized accelerated AMI and CPU node group |
| Device allocation | Supported managed or self-managed NVIDIA plugin stack, conventional GPU extended resource | Compatible NVIDIA device plugin; supported DRA path is a separate decision, not assumed here |
| Image pulls | ACR private endpoint and DNS | ECR API/registry endpoints, private DNS and S3 gateway endpoint for layers on a no-internet design |
| Workload credentials | Entra Workload ID | EKS Pod Identity or IRSA; required endpoints and scoped IAM role |
| Autoscaling | HPA + AKS Cluster Autoscaler | HPA + appropriately configured EKS Cluster Autoscaler or Karpenter |
| Telemetry | DCGM + Azure managed Prometheus/Grafana | DCGM + compatible Prometheus/CloudWatch observability; validate no-internet endpoints |
| Spending | Azure Cost Management budgets, quotas, SKU capacity | AWS Budgets plus EC2 regional instance-class vCPU quotas, actual capacity and limits |

For EKS, a node based on a supported accelerated AMI may have NVIDIA host-level drivers and container toolkit preinstalled but still needs the appropriate GPU allocation mechanism. Consult EKS documentation for the selected versions. Check ECR authentication, layer download paths and endpoint policy separately from API server connectivity.

## 8. Architecture decisions and tradeoffs

| Decision | Reason | Consequence |
|---|---|---|
| Dedicated GPU pool before shared GPUs | Simplifies support, failure isolation and cost attribution | Lower potential utilization; benchmark before introducing GPU partitioning |
| Internal-only inference endpoint | Minimizes exposure and supports enterprise connectivity | Private DNS, routes and operator connectivity become critical dependencies |
| Scale pods on application demand | Aligns with actual inference pressure | Requires a trustworthy metrics pipeline; node capacity can lag demand |
| Immutable model/image digests and controlled rollout | Reproducible releases and rollback | Extra storage and release governance; reserve GPU surge headroom |
| CPU-first local exercise | Low cost, teaches scheduling and rollout behavior before paying for GPUs | Does not prove GPU drivers, CUDA, physical scheduling, model inference, capacity or latency |

**Next planned evidence:** complete a CPU-only mock of scheduling and rollback, then run a minimal real GPU experiment only in an approved isolated training subscription/account with prechecked quota, SKU cost, access and cleanup plan. Capture test evidence rather than claiming readiness from architecture diagrams.

## References

- [AKS GPU workloads](https://learn.microsoft.com/en-us/azure/aks/use-nvidia-gpu) and [AKS-managed GPU node pools](https://learn.microsoft.com/en-us/azure/aks/aks-managed-gpu-nodes)
- [Azure regional and VM-family vCPU quotas](https://learn.microsoft.com/en-us/azure/virtual-machines/quotas)
- [Private AKS clusters](https://learn.microsoft.com/en-us/azure/aks/private-clusters)
- [Private endpoints with ACR](https://learn.microsoft.com/en-us/azure/container-registry/container-registry-private-endpoints)
- [AKS Workload Identity](https://learn.microsoft.com/en-us/azure/aks/workload-identity-overview) and [AKS Cluster Autoscaler](https://learn.microsoft.com/en-us/azure/aks/cluster-autoscaler-overview)
- [Kubernetes GPU scheduling](https://kubernetes.io/docs/tasks/manage-gpus/scheduling-gpus/), [HPA](https://kubernetes.io/docs/concepts/workloads/autoscaling/horizontal-pod-autoscale/) and [Deployments](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/)
- [NVIDIA DCGM Exporter](https://docs.nvidia.com/datacenter/dcgm/latest/installation/install-dcgm-exporter.html)
- [EKS NVIDIA DRA driver or device plugin](https://docs.aws.amazon.com/eks/latest/userguide/device-management-nvidia-dra-device-plugin.html), [private EKS clusters](https://docs.aws.amazon.com/eks/latest/userguide/private-clusters.html) and [EC2 On-Demand vCPU quotas](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-on-demand-instances.html)
