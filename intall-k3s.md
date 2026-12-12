

# install k3s
```
curl -sfL https://get.k3s.io | sh -s - --write-kubeconfig-mode 644 --tls-san 192.168.122.131
kubectl get po -A --server=https://192.168.122.131:6443

kubectl get pods --server=https://192.168.122.131:6443
```


# local to cluster

ssh-keygen -R 192.168.122.131
scp debian@192.168.122.131:/etc/rancher/k3s/k3s.yaml ~/.kube/config

sed -i 's/127.0.0.1/192.168.122.131/' ~/.kube/config
chmod 600 ~/.kube/config

kubectl get nodes

❯ kubectl expose deployment first-app --type=LoadBalancer --port=8080 
❯ kubectl scale deployment/first-app --replicas=6