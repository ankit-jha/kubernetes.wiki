Command Format : **kubectl action resource**

e.g. kubectl get nodes

e.g. kubectl get deployments

Getting Help : kubectl get nodes --help

**kubectl cluster-info** #Run on master to get cluster info

**kubectl version** #Get Version of client and server (Only if logged in)

**curl -LO https://storage.googleapis.com/kubernetes-release/release/v1.11.0/bin/linux/amd64/kubectl** #Install specific version of kubectl

**kubectl get pods -n kube-system** #List pods for namespace kube-system

**kubectl get pods -l environment=production,tier=frontend -n kube-system** #List pods having labels environment=production,tier=frontend for namespace kube-system

**kubectl get pods --all-namespaces** #List pods from all the namespaces

**kubectl cp <file-spec-src> <file-spec-dest>**

**kubectl cp <some-namespace>/<some-pod>:/tmp/foo /tmp/bar**

**kubectl cp status.py  zen/jupyter:/home/** #Copy status.py from client m/c to home directory of jupyter pod running under zen namespace

**kubectl logs <pod_id>** #Get logs for a pod

**kubectl logs -f <pod_id>** #Tail logs for a pod

**kubectl logs <pod_id> -c <container_id> #For pods having multiple pods**

**kubectl -n kube-system describe cm logging-elk-filebeat-ds-config** Get Config map for a pod

**kubectl get namespaces** #List all namespaces

**kubectl config get-contexts** #Get contexts

**kubectl config get-contexts -o name** #Get only names of contexts

**kubectl config use-context minikube** #Use the context for the minikube cluster

**kubectl config current-context** #Get current context

**kubectl config view** #View the kube config file

**kubectl create secret docker-registry docker-secret --docker-username=username --docker-email=username@email.com  --docker-password=passwd  --docker-server=docker.hub.com** #Create a docker secret

[https://kubernetes.io/docs/reference/kubectl/cheatsheet/](https://kubernetes.io/docs/reference/kubectl/cheatsheet/)

[https://k9ss.io/](https://k9ss.io/)
