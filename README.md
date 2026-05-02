# Kind-setUp

1. Install docker
2. Install kind
3. Install kubectl
4. Create a cluster config file
5. commands for cluster creation using kind:
     kind create cluster --name=cluster-name --config=config.yml
     kind get clusters

6. Cluster deletion:
     kind delete cluster --name=cluster-name

7. Switteching between the cluster's
    kubectl config get-contexts   ----> to view the clusters
    kubectl config current-context  -----> verify the current context
    kubectl config use-context cluster-name

