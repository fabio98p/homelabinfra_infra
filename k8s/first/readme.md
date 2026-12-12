docker build -t fabio98p/k8s-app:latest ./
docker push fabio98p/k8s-app:latest 
docker pull fabio98p/k8s-app:latest 

#create
kubectl create deployment first-app --image=fabio98p/k8s-app:latest

#update
kubectl set image deployment/first-app kuv-first-app=fabio98p/k8s-app:2
kubectl rollout status deployment/first-app

#rollback
kubectl rollout undo deployment/first-app
kubectl rollout undo deployment/first-app --to-revision=1

#debug
kubectl rollout history deployment/first-app

#deleting
kubectl delete service first-app
kubectl delete deployment first-app

#apply files
kubectl apply -f=deployment.yml -f=service.yml
kubectl apply -f=master-deployment.yml

#delete file
kubectl delete -f=deployment.yml -f=service.yml
kubectl delete -f=master-deployment.yml