

## Kubernetes (K8s) Questions
Q. What is ResourceQuota in Kubernetes?

Q. What is LimitRange in Kubernetes?

Q. Difference between ResourceQuota and LimitRange?

Q. How do we define secrets in Kubernetes manifest file?

Q. How to create and mount secrets in Kubernetes?

Q. Sample Kubernetes secret manifest?

Q. Difference between kubectl create and kubectl apply?

Q. If we use kubectl create for an existing resource, what happens?

Q. What is Kubernetes Ingress?

Q. How many ways can we route traffic using Ingress?

Q. Explain Ingress architecture flow.

Q. How does Ingress receive traffic?

Q. What are the different types of Kubernetes probes?

Q. Can we configure readiness probe without database connectivity?

Q. What is the sequential order of Kubernetes probes?

Q. How to mount ConfigMap into Deployment?

Q. How does Deployment fetch ConfigMap values?

Q. Kubernetes commands to check database connectivity?

Q. Linux commands to check database connectivity?

Q. What is the purpose of nslookup?

Q. What is PodDisruptionBudget (PDB)?

Q. Why do we use PDB?

Q. Does PDB protect against node failure?

Q. Difference between minAvailable and maxUnavailable in PDB?

Q. Is it mandatory to use both minAvailable and maxUnavailable?

Q. Difference between StatefulSet and Deployment?

Q. Give an example of StatefulSet.

Q. How to integrate ELK monitoring with Kubernetes?

Q. How to troubleshoot when Kubernetes logs are not coming?

Q. Pods are running and logs are generating, but logs are not visible in Kibana. How to troubleshoot?

Q. How to optimize Docker images?

Q. How to deploy a new microservice into Kubernetes cluster?

Q. Pod is in CrashLoopBackOff. How to troubleshoot?

Q. Pod is in ImagePullBackOff. How to troubleshoot?

Q. Application returning 401 Unauthorized. How to fix?

Q. What is the basic structure of a Helm chart?

Q. What files are required to deploy a microservice using Helm?

Q. What is tpl function in Helm?

Q. Is tpl a reusable function?

Q. What are Helm hooks?

Q. Why do we use Helm hooks?

Q. What are different types of Helm hooks?

Q. Real-time example of Helm hook usage.

Q. What is Docker?

Q. Why do we use Docker?

Q. Explain Docker architecture.

Q. Advantages and disadvantages of Docker.

Q. Provide a sample Dockerfile.

Q. Difference between CMD and ENTRYPOINT.

Q. How to optimize Docker image size?

Q. What services are provided by Terraform Enterprise?

Q. What is a Terraform Enterprise workspace?

Q. Workspace vs reusable Terraform module?

Q. If you can choose only one between workspace and module, which one will you choose?

Q. What is Terraform state file?

Q. Why do we need Terraform state?

Q. Can Terraform state file get corrupted?

Q. How to recover a corrupted Terraform state file?

Q. What are the different Terraform blocks?

Q. In Terraform, how do you make an EC2 instance public or private?

Q. EKS upgrade failed because of PDB. How do you troubleshoot?

Q. How do you fix PDB blocking EKS node upgrade?

Q. How do you design Kubernetes workloads for node failure protection?

Q. How to migrate from ADFS to Azure AD (Entra ID)?

Q. Azure VM is running but unable to SSH/RDP. How to troubleshoot?

Q. Azure Application Gateway returning 502. How to fix?

Q. Difference between Azure Load Balancer and Application Gateway?

Q. When will you use Azure Load Balancer vs Application Gateway?

Q. Production Pod is running but users cannot access the application. How to troubleshoot?

Q. Application Gateway backend is unhealthy. What checks will you perform?

Q. Application is returning 401 error. How to troubleshoot?

Q. Kubernetes application logs are not reaching ELK/Kibana. How to troubleshoot?

Q. Production deployment is failing. What steps will you check?

Q. Application is slow after deployment. How will you troubleshoot?

Q. What is Kubernetes?

Q. Why do we use Kubernetes?

Q. Have you created a Kubernetes/AKS cluster yourself?

Q. How would you integrate Azure Key Vault with AKS?

Q. What is the CSI driver?

Q. What is the difference between Workload Identity and Managed Identity?

Q. What is a SecretProviderClass?

Q. Which Kubernetes manifest would you use to access Azure Key Vault?

Q. How do you mount a ConfigMap into a Pod?

Q. Where do volumes and volumeMounts go in a Pod specification?

Q. What are the different ways to consume a ConfigMap?

Q. What is Cluster Autoscaler?

Q. What are the use cases of Cluster Autoscaler?

Q. What is the difference between HPA and Cluster Autoscaler?

Q. How do you make a Kubernetes application highly available and scalable?

Q. How do Pods communicate with each other?

Q. How would you establish communication between Pods running in different AKS clusters?

Q. If two AKS clusters are in the same VNet, how would you establish communication between their Pods without VNet peering?

Q. What is Helm?

Q. Why do we use Helm in Kubernetes?

Q. How would you secure a Kubernetes application?

Q. What is RBAC in Kubernetes?

Q. What are NetworkPolicies?

Q. What are Pod Security Standards?

Q. What are liveness and readiness probes?

Q. What is a ConfigMap?

Q. What is the purpose of using ConfigMaps?

Q. Kubernetes rollout showing old behavior

Q. Kubernetes troubleshooting (Pod → Service → Ingress)

Q. Kubernetes node capacity & scheduling issues

Q. Terraform dependency upgrade replacing critical infrastructure

Q. Terraform apply failure & state recovery

Q. Production approval flow and troubleshooting




Q1. Why do we use Kubernetes?

Q2. Have you worked on Kubernetes? Explain what you have done.

Q3. What exactly have you done in AKS?

Q4. Which service can be used for a serverless-style container deployment when AKS is not required? (Container Apps)

Q5. Before provisioning an AKS cluster, what networking considerations must be taken care of?

Q6. Before provisioning an AKS cluster, what security considerations must be taken care of?

Q7. What networking configuration is required before creating an AKS cluster?

Q8. Is your AKS cluster private or public?

Q9. What is the difference between a private and a public AKS cluster?

Q10. How do you determine whether an AKS cluster is private or public?

Q11. How would you create and configure a private AKS cluster in Azure?

Q12. How do you expose applications running inside Kubernetes?

Q13. Once a Docker image is stored in ACR, how does Kubernetes use it?

Q14. If a developer gives you application code, how would you deploy it in Docker and then Kubernetes?

Q15. What is self-healing in Kubernetes?

Q16. What is CrashLoopBackOff?

Q17. If a Pod keeps restarting repeatedly, what troubleshooting steps would you take?

Q18. If a Pod becomes inaccessible after deployment, how would you detect and troubleshoot it?

Q19. If one Pod is inaccessible while the other nine are working, how would you troubleshoot it?

Q20. How would you troubleshoot a Kubernetes cluster that failed to build because of a missing file/configuration?

Q21. How would you handle a Kubernetes version upgrade when existing Pods/workloads use an older version?

Q22. What is HPA in Kubernetes?

Q23. What is horizontal scaling and vertical scaling?

Q24. Which scaling approach would you prefer, horizontal or vertical, and why?

Q25. Suppose a sudden increase in traffic is expected. What would you consider and how would you prepare the Kubernetes environment?

Q26. If an AKS workload grows beyond the initially provisioned capacity, how would you deploy additional infrastructure?

Q27. Why do you store Docker images in ACR instead of Docker Hub?

12. Why do production Kubernetes clusters use multiple control plane nodes?
13. If a user accidentally receives cluster-admin permissions, what risks does this create, and how would you reduce them?
14. What is the purpose of a Kubernetes DaemonSet?
15. If a Kubernetes Deployment rollback succeeds but application errors continue, why might the rollback not resolve the issue?
16. What operational signals and metrics would you monitor to detect early signs of an unhealthy Kubernetes controller?
17. How would you configure a Kubernetes HPA with the following requirements?
    • Deployment: checkout
    • Namespace: checkout
    • Minimum replicas: 2
    • Maximum replicas: 10
    • CPU target: 65%
    • Memory target: 75%
    • Scale-down stabilization: 300 seconds