# Capacity, Reliability and Operations Checklist

**Proposed scenarios only.** No experiment, failover, load test or hardware validation has been executed for this project. All requirements and example measurements are synthetic. The goal is to collect evidence in a controlled environment, not simulate a production claim.

## 1. Preflight gate

Before any GPU provisioning, record:

- Approved subscription/account, region, budget owner, time limit, cleanup owner and permission to deploy.
- Compatible GPU family, device count, framebuffer memory, operating system, Kubernetes and driver/runtime/plugin versions.
- Regional total vCPU quota, GPU-family quota, current use, node pool maximum, autoscale/rollout surge headroom, real-time SKU and zonal capacity.
- Network and DNS paths for private API, internal ingress, image registry/token service and model storage; required egress and identities; no public administration access.
- Estimated node-hours and baseline infrastructure costs (CPU nodes, control plane where charged, networking, private endpoints, storage/registry, log retention and monitoring) using the official provider calculator.
- Planned test workload, expected result, sanitized log/metric evidence and teardown plan.

If capacity is unavailable, compare a compatible SKU/zone before spending, verify quota again, and retest model compatibility. Never promise a latency target merely because a bigger SKU is available.

## 2. Proposed CPU-only scheduling and rollback exercise

Use a disposable Kubernetes playground with no cloud credentials, actual data or GPU charge. The intent is to practice Kubernetes control-plane reasoning.

1. Create a tiny CPU-only HTTP Deployment and Service with one replica and readiness check. Set RollingUpdate `maxUnavailable: 0`, `maxSurge: 1`, and confirm the original service returns its expected response.
2. Modify the next Deployment revision to request `nvidia.com/gpu: 1` under container resource limits, with the same labels and service selector. The playground has no GPU device plugin or GPU hardware; this new pod should stay Pending.
3. Use `kubectl describe pod <new-pod>` to inspect scheduling events and `kubectl describe node <node>` to examine resource capacity/allocatable. Confirm the previous ready replica still serves the expected response while the rollout stalls.
4. Roll back with `kubectl rollout undo deployment/<name>`. Wait for the restored Deployment to be available and verify the service response again. Delete the disposable workload.
5. Record observed event reason and timestamps, rollout history, service response before/during/after, and cleanup result. If any step differs, record it as a failure to investigate instead of claiming success.

**What a successful exercise would establish:** Basic rollout behavior, resource-request diagnosis and service response verification. **What it cannot establish:** GPU performance, node provisioning, driver/runtime health, GPU allocation or supported model execution.

## 3. Proposed real-GPU acceptance test (not yet performed)

Only after the preflight gate is approved:

| Gate | Evidence expected | What it establishes |
|---|---|---|
| Worker provisioning | Node pool operations, Node Ready condition | Compute and cluster membership, not GPU readiness |
| GPU plugin | Device plugin healthy and node reports one or more schedulable GPUs; supported driver check | GPU discovery and registration |
| GPU allocation | Minimal approved GPU container successfully requests one device and executes an appropriate vendor diagnostic | Real device delivery to a pod |
| Model smoke test | Ready service responds with expected synthetic classification; model/image digest recorded | Actual app and artifact loading |
| Private access | Private API and internal Service reached only from intended clients; DNS and private pull evidence | Representative network/identity access |
| Scale | Controlled synthetic load produces additional ready replicas when required, observes node capacity delay and respects max nodes | Capacity and app scaling behavior |
| Rollout and rollback | A deliberately invalid revision remains unready, prior replicas continue serving; rollback restores expected behavior | Reversible release handling |
| Cleanup | Workload and temporary GPU node pool removed; remaining billable services inventoried | Cleanup and spend control, not zero cost |

A failed gate stops progression. Recheck actual regional/zone capacity or choose a supported compatible alternative, then repeat only in the approved environment.

## 4. Troubleshooting decision tree

| Symptom | First evidence | Next action |
|---|---|---|
| GPU pool provisioning fails | Provider operation error, quota and SKU availability | Distinguish quota exhaustion from subscription/region restriction or physical capacity shortage. |
| GPU node Ready, GPU pod Pending, no GPU resource advertised | Node allocatable and plugin logs | Verify supported driver/device, plugin health/registration, node taints and stack compatibility; avoid installing duplicate plugin. |
| Node advertises GPU, pod Pending | Scheduler event, allocated requests, selectors/affinity and taints | Verify free GPU, CPU/memory and placement rules; inspect autoscaler max/decisions. GPU utilization itself is not available capacity. |
| Pod scheduled, ImagePullBackOff | Pod events: image/tag, auth failure vs timeout | Verify kubelet/node pull identity, private registry DNS, routes/firewall and image layer access. On no-internet EKS, verify ECR/API endpoints and S3 gateway route when layer download times out. |
| Inference container exits | Previous logs, exit reason, GPU memory/driver compatibility, model digest | Check app configuration, image/model compatibility and GPU or host OOM evidence; avoid retries that exceed budget. |
| Pod Ready but service errors or latency increases | Synthetic request, endpoints, traces and DCGM metrics | Compare network path, service auth, request queue, batching, model memory and saturation before scaling. |

## 5. Release and rollback decision

Use an immutable image and model digest; wait for readiness from a representative internal client before increasing traffic. For a proposed two-replica production rollout, choose `maxUnavailable: 0` and `maxSurge: 1` and reserve the third GPU slot (or the fourth under the illustrative peak demand). Without spare capacity, the update may intentionally stall to preserve the old ready replicas; use a planned maintenance window or secure headroom instead of stripping protection. An HPA changing replica counts during release also needs headroom.

Set sensible startup/readiness checks for model loading, a termination grace period and application-level request drain behavior. Configure a PodDisruptionBudget for voluntary evictions during maintenance, not as a guarantee against node failure or all rollout disruption. Deploy the new revision, observe error rate and latency over a planned window, and revert to the prior known-good digest if the acceptance check fails. Confirm expected HTTP behavior, telemetry and cleanup after rollback; a successful Kubernetes rollout status by itself is not sufficient.

## 6. Evidence log template

| Scenario | Date/time | Scope / environment | Expected | Observed | Pass / fail / blocked | Evidence link | Cleanup |
|---|---|---|---|---|---|---|---|
| CPU-only GPU scheduling | Not run | Disposable playground | GPU request Pending; previous app available | Not collected | Pending | -- | Pending |
| Real GPU allocation | Not run | Approved lab, if funded | Diagnostic and synthetic inference success | Not collected | Pending | -- | Pending |
| Scale and rollback | Not run | Approved lab, if funded | Bounded scaling and prior revision restored | Not collected | Pending | -- | Pending |

## References

- [Schedule GPUs](https://kubernetes.io/docs/tasks/manage-gpus/scheduling-gpus/)
- [Kubernetes rolling updates](https://kubernetes.io/docs/tasks/run-application/update-deployment-rolling/)
- [GPU quotas and capacity](https://learn.microsoft.com/en-us/azure/virtual-machines/quotas)
- [NVIDIA DCGM Exporter](https://docs.nvidia.com/datacenter/dcgm/latest/installation/install-dcgm-exporter.html)
- [Amazon EKS private cluster requirements](https://docs.aws.amazon.com/eks/latest/userguide/private-clusters.html)
