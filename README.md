# Kind-setUp

1. Install docker
2. Install kind
link: https://kind.sigs.k8s.io/docs/user/quick-start/
4. Install kubectl
link: https://kubernetes.io/docs/tasks/tools/install-kubectl-linux/
5. Create a cluster config file
6. commands for cluster creation using kind:
kind create cluster --name=cluster-name --config=config.yml
     kind get clusters

Cluster deletion:
kind delete cluster --name=cluster-name

Switteching between the cluster's
kubectl config get-contexts   ----> to view the clusters
kubectl config current-context  -----> verify the current context
kubectl config use-context cluster-name

