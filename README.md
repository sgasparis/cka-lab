# CKA Lab Journal

My hands-on prep for the **Certified Kubernetes Administrator (CKA)** exam on Kubernetes v1.37.

Everything here is something I typed, ran, broke or fixed myself: lab manifests, commands I had to look up,
and short write-ups of what went wrong and how I fixed it.

## Progress

| Week | Dates | Focus | Status |
| --- | --- | --- | --- |
| 1 | Dec 28 – Jan 3 | Core concepts, workloads, kubectl speed | In progress |
| 2 | Jan 4 – 10 | kubeadm install, cluster upgrade, etcd backup and restore | |
| 3 | Jan 11 – 17 | Scheduling | |
| 4 | Jan 18 – 24 | Services, DNS, NetworkPolicies, Ingress, Gateway API | |
| 5 | Jan 25 – 31 | Storage, RBAC, Helm, Kustomize, CRDs | |
| 6 | Feb 1 – 7 | Troubleshooting | |
| 7 | Feb 8 – 14 | Simulator practice, weak spots | |
| 8 | Feb 15 – 21 | Final review and exam | |

## Lab setup

- **Cluster:** kubeadm v1.37 on Proxmox (1 control plane, 2 workers), Cilium CNI
- **Jumpbox:** Debian, kubectl v1.37, managed over SSH
- **Shell setup:**

```bash
alias k=kubectl
source <(kubectl completion bash)
complete -o default -F __start_kubectl k
export do="--dry-run=client -o yaml"
```

## Layout

```
notes.md     commands, gotchas, and docs pages worth remembering
week-n/     lab manifests and write-ups, one folder per week
```

## Rules I study by

- Imperative first: generate YAML with `$do`, then edit it
- Docs only (kubernetes.io and `kubectl explain`), the same as the exam
- Break it, then fix it: every cluster I build gets broken on purpose
