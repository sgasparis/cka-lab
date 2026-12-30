# Lab Notes / Week 1
Commit this to memory for the exam, do this first in the terminal:
``` bash
export do="--dry-run=client -o yaml"
alias k=kubectl
source <(kubectl completion bash)
complete -o default -F __start_kubectl k
```
## Exam: switch context at the start of EVERY question
```bash
k config use-context <name-from-the-question>
```

## Set default namespace (optional, `-n <ns>` per command is safer)
```bash
k config set-context --current --namespace=dev
k config view --minify | grep namespace
```

---

## To Create a Deployment File
Create a pod manifest file:
``` bash
k run nginx --image=nginx $do > pod.yaml
```

Create a deployment file:
``` bash
k create deployment nginx --image=nginx --replicas=2 $do > deployment.yaml
```

Create a service from existing deployment:
```bash
k expose deploy nginx --port=80 --type=NodePort $do > service.yaml
```

To test cluster IP service and DNS at the same time with a throwaway pod:
``` bash
k run tmp --rm -it --image=busybox --restart=Never -- wget -qO- my-clusterip-service
```

