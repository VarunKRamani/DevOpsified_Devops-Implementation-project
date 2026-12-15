# End-to-End GitOps Deployment & Troubleshooting (`go-web-app-devops`)

## Challenges Faced & Root Cause Analysis

**1. Pod Scheduling Bottleneck (`FailedScheduling: Too many pods`)**: During ArgoCD deployment, `argocd-server` remained stuck in `Pending` with `0/1 nodes are available: 1 Too many pods` (and `0/2 nodes are available: 1 Too many pods. 1 node(s) had untolerated taint(s)`).
Cause: On AWS EKS, a worker node's maximum pod capacity is determined by the number of Elastic Network Interfaces (ENIs) and secondary IPv4 addresses supported by the EC2. For a `t3.small` instance (3 ENIs, 4 IPs per ENI), the default cap is **11 pods per node**. 
Core cluster system pods (`aws-node`, `kube-proxy`, CoreDNS) and other ArgoCD components already occupied those slots, leaving no room for additional pods until capacity/scheduling settled.

**2. Transient Pod Network IP Assignment (`FailedCreatePodSandbox`)**: Once the scheduler assigned `argocd-server` to a worker node, `kubelet` logged `FailedCreatePodSandbox` (`plugin type="aws-cni" ... failed to assign an IP address to container`).
Cause: The Amazon VPC CNI (`aws-node`) momentarily ran out of pre-allocated warm IP addresses on the node's ENI right as the pod sandbox was being initialized.
Kubernetes' reconciliation loop and `kubelet` automatically retried sandbox creation once a secondary IP became available. The pod transitioned cleanly through `Pulling`, `Pulled`, `Created`, and `Started` to `1/1 Running` (`0` restarts) without requiring a node reboot.

**Key Takeaways & Prevention**
* **Right-Sizing EKS Nodes:** Use larger instance types (e.g., `t3.medium`) or enable **AWS VPC CNI Prefix Delegation** to increase pod limits per node. Avoid running full GitOps and Ingress stacks (ArgoCD + `ingress-nginx` + application workloads) on single **`t3.small`** nodes.


<img width="1000" height="496" alt="image" src="https://github.com/user-attachments/assets/e9da0229-2b15-47d4-9062-22232ceeeb49" />

<img width="1000" height="729" alt="image" src="https://github.com/user-attachments/assets/3f315dab-8846-411c-8d36-bbabead340a0" />

<img width="1000" height="729" alt="image" src="https://github.com/user-attachments/assets/5245b17d-56d3-4a06-8828-e562083c265f" />

<img width="1000" height="496" alt="image" src="https://github.com/user-attachments/assets/443766bd-cb28-42ba-b74b-8209e3ae7f56" />

_____
