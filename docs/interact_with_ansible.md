# Interact with Ansible

return to the main Readme.md [here](../README.md)

## Install Ansible (Arch Linux/debian). TODO: check the comand

```bash
# arch
sudo pacman -S ansible
# debian
sudo apt-get install ansible
```

## ansible run Playbook 
```bash
cd homelabinfra_infra/ansible
ansible-playbook -i inventory/hosts.yml part.yml
cd ../../
```

## manual installation of the packages and configuration


### k3s
```
curl -sfL https://get.k3s.io | sh -s - --write-kubeconfig-mode 644 --tls-san 192.168.122.131
kubectl get po -A --server=https://192.168.122.131:6443

kubectl get pods --server=https://192.168.122.131:6443
```
### argocd
```
kubectl create namespace argocd
kubectl apply -n argocd --server-side --force-conflicts -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
```

### apply conf argocd
```
kubectl apply -f application.yaml
```

### local to cluster
setup
```
ssh-keygen -R 192.168.122.131
scp debian@192.168.122.131:/etc/rancher/k3s/k3s.yaml ~/.kube/config

sed -i 's/127.0.0.1/192.168.122.131/' ~/.kube/config
chmod 600 ~/.kube/config
```

interact
```
kubectl get nodes

kubectl expose deployment first-app --type=LoadBalancer --port=8080 
kubectl scale deployment/first-app --replicas=6
```