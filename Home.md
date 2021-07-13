# Requirements
- Minikube cluster
- kubectl

# Links
- Kube Hunter: https://github.com/aquasecurity/kube-hunter
- Kube Bench: https://github.com/aquasecurity/kube-bench

# Kube Hunter (Kubernetes penetration test tool)
1. Install
`minikube kubectl -- create -f https://raw.githubusercontent.com/aquasecurity/kube-hunter/main/job.yaml`
2. Test
`minikube kubectl -- get all`
3. Results
`minikube kubectl -- logs "pod kubehunter name"`

# Kube-Bench
1. Install
`minikube kubectl -- apply -f https://raw.githubusercontent.com/aquasecurity/kube-bench/main/job.yaml`
2. Scan
`minikube kubectl -- get all`
3. Results
`minikube kubectl -- logs "pod kubebench name"`