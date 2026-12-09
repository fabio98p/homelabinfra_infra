docker build -t fabio98p/k8s-app:latest ./
docker push fabio98p/k8s-app:latest 
docker pull fabio98p/k8s-app:latest 


kubectl create deployment first-app --image=fabio98p/k8s-app:latest