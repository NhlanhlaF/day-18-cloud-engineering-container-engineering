# Container Engineering Clinic 
Modern software engineering requires more than developing an application and confirming that it runs successfully on a developer’s computer. Applications must be packaged consistently, deployed reliably, secured against unnecessary risks and maintained throughout their operational lifecycle.
# Mission
- To operate containerised applications in more demanding
environments.
# Explore Docker environment
- docker version
![docker version](./screenshots/01-docker-version.png)
- docker system df
![docker system](./screenshots/02-docker-system.png)
- docker ps -a
![containers](./screenshots/03-docker-ps-a.png)
- docker images
![docker images](./screenshots/04-docker-images.png)
# Required tools
• A working Vite application
• A valid package.json
• A pnpm-lock.yaml file
• Docker installed and running
• A successful production build
# Build the image 
- docker build -t mz-uca-secure-app:v1 .
- docker build --network=host -t mz-uca-secure-app:v1 . 
![docker build image](./screenshots/05-Build-Image-Error.png)
- docker images 
![docker images](./screenshots/04-docker-images.png)
# Image vulnerability scanning 
- docker scout quickview mz-uca-secure-app:v1
![Scanning Image](./screenshots/06-Docker-Scout.png)
- docker scout cves mz-uca-secure-app:v1
![detailed vulrenability assessment](./screenshots/07-Docker-Scout-Cves-01.png)
![detailed vulrenability assessment](./screenshots/07-Docker-Scout-Cves-02.png)
![detailed vulrenability assessment](./screenshots/07-Docker-Scout-Cves-03.png)
![detailed vulrenability assessment](./screenshots/07-Docker-Scout-Cves-04.png)
![detailed vulrenability assessment](./screenshots/07-Docker-Scout-Cves-05.png)
![detailed vulrenability assessment](./screenshots/07-Docker-Scout-Cves-06.png)
![detailed vulrenability assessment](./screenshots/07-Docker-Scout-Cves-07.png)
![detailed vulrenability assessment](./screenshots/07-Docker-Scout-Cves-08.png)
![detailed vulrenability assessment](./screenshots/07-Docker-Scout-Cves-09.png)
![detailed vulrenability assessment](./screenshots/07-Docker-Scout-Cves-10.png)
![detailed vulrenability assessment](./screenshots/07-Docker-Scout-Cves-11.png)
![detailed vulrenability assessment](./screenshots/07-Docker-Scout-Cves-12.png)
![detailed vulrenability assessment](./screenshots/07-Docker-Scout-Cves-13.png)
# Running a container with restricted permissions
- docker run -d \
--name secure-app \
--read-only \
--tmpfs /tmp:rw,noexec,nosuid,size=16m \
--cap-drop ALL \
--security-opt no-new-privileges:true \
-p 8080:8080 \
mz-uca-secure-app:v1
![container with restricted permissions](./screenshots/08-Run-A-Container-With-Restricted-Permissions.png)
# Test the application
- curl http://localhost:8080
![Test the application](./screenshots/09-Test-Application-Curl-LocalHost-8080.png)
# Inspect the running container
- docker ps
![Inspect running containers](./screenshots/10-Docker-ps.png)
# View the application logs
- docker logs secure-app
![View Application logs](./screenshots/11-docker-logs-secure-app.png)
# Deploying Applications with Kubernetes
# Applying the Deployment
- kubectl apply -f deployment.yaml
![Apply the deployment](./screenshots/12-kubectl-apply-f-deployment-yaml.png)
# Inspect the Pods
- kubectl get pods
![Inspect pods](./screenshots/13-kubectl-get-pods.png)
# Inspect the Deployment
- kubectl get deployments
![Inspect the deployment](./screenshots/14-kubectl-get-deployments.png)
# Check rollout status
- kubectl rollout status deployment/mz-uca-app-deployment
![check rollout status](./screenshots/15-kubectl-rollout-status.png)
# Kubernetes Services and Networking
# Applying the Service
- kubectl apply -f service.yaml
![Apply the service](./screenshots/16-kubectl-apply-f-service-yaml.png)
# Inspect the Service
- kubectl get services
![Inspect the Service](./screenshots/17-kubectl-get-services.png)
# Inspect the application endpoints
- kubectl get endpoints mz-uca-app-service
![Inspect application endpoints](./screenshots/18-kubectl-get-endpoints-mz-uca-app-service.png)
# Testing the application
- kubectl port-forward service/mz-uca-app-service 8080:80
![Test the application](./screenshots/19-kubectl-port-forward.png)
- curl http://localhost:8080
![Access the application](./screenshots/20-curl-http-localhost-8080.png)
# Application Deployment Strategies
# Rollback and Operational Control
# Inspect rollout history
- kubectl rollout history deployment/mz-uca-app-deployment
![Inspect rollout](./screenshots/21-kubectl-rollout-history.png)
# Check the current rollout
- kubectl rollout status deployment/mz-uca-app-deployment
![Verify the current rollout](./screenshots/22-kubectl-rollout-status.png)
# Reversing the Deployment 
- kubectl rollout undo deployment/mz-uca-app-deployment
![Reverse the deployment](./screenshots/23-kubectl-rollout-undo.png)
# Verify the result
- kubectl rollout status deployment/mz-uca-app-deployment
![Verify the deployment](./screenshots/24-kubectl-rollout-status.png)
