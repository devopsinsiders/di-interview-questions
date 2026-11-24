Q. What is the difference between NSG and ASG?

Q. What is the difference between NSG and Azure Firewall?

Q. If both NSG and Azure Firewall have rules for the same traffic, which one takes priority?

Q. Why do we need both NSG and Azure Firewall?

Q. Why do we use multiple subnets?

Q. What is subnet delegation?

Q. What is Azure Private Link?

Q. What is the difference between Private Link and Private Endpoint?

Q. Do we need to create a separate Private Link resource when using a Private Endpoint?

Q. How would an on-premises server access a private Azure Storage Account?

Q. What is Site-to-Site VPN?

Q. What are alternatives to Site-to-Site VPN?

Q. How does ExpressRoute help in private connectivity?

Q. If a Storage Account has a Private Endpoint but nslookup returns a public IP, what could be the issue?

Q. How would you troubleshoot Private Endpoint DNS resolution?

Q. Point-to-Site and Site-to-Site kya hai?

Q. NSG mein inbound and outbound security rules kaise work karte hain? Port ke upar kaise control hota hai?

Q. Rule priority kaise set karoge? Pehle Allow ki entry daloge ya Deny?

Q. Suppose you want to securely connect Azure VNet to your on-premises data center. Kaise karoge?

Q. Let's say you have a web app. Behind the web app you have an Azure Load Balancer, which is unreachable. VM is running fine and app process is healthy. So how are you going to resolve this issue?

Q. Console pe hum kaha check krenge?

Q. No public internet egress from my EKS or VM to Storage/Key Vault. Kya karoge?

Q. Validate kaise krenge?

Q. Suppose compliance team says: No public internet ingress from EKS/VM to my Storage and Key Vault. Kya karoge?

Q. Private DNS mein kya liya?

Q. Validate kaise karoge ki Private Endpoint/Private DNS properly working hai?

Q. Security team says VM must not be publicly accessible. Azure VM has a Public IP. What will you do? Will you access this VM privately?

Q. Multiple Azure subscriptions hain aur centralized management chahiye. Kaise karoge?

Q. Company wants to prevent users from creating resources in unsupported regions. Sirf approved regions mein resources create hone chahiye. Kaise implement karoge?

Q. Custom Policy kaise lagayenge? Management Group pe ya Subscription pe?

Q. Suppose Azure VM running hai but RDP or SSH se connect nahi kar pa rahe. Kya-kya check karoge?



Q1. What network topology are you using in your project?

Q2. What is Hub-Spoke networking?

Q3. How do you set up a Hub-Spoke network in an Azure Landing Zone?

Q4. What services are provisioned in the Hub network?

Q5. How many Spokes do you have?

Q6. How do you decide application segregation across different Spokes?

Q7. Explain the ingress and egress network flow in your architecture.

Q8. If a Spoke needs to communicate with the Internet or an external system, what is the complete network flow?

Q9. What are the different network hops involved in that flow?

Q10. Explain the traffic flow from the Internet to a Spoke and back, including Firewall and UDRs.

Q11. Give a practical example of an ingress traffic flow.

Q12. What is the difference between a Private Endpoint and a Service Endpoint?

Q13. How do you connect a database securely from the network?

Q14. How do you automate Azure networking using Terraform?

Q15. What Terraform commands would you use while automating Azure networking?

Q16. How many types of load balancers are available in Azure?

Q17. What is Azure Virtual WAN?

Q18. Explain the difference between Point-to-Point VPN and Site-to-Site VPN.

Q19. Have you worked on Point-to-Site VPN?

Q20. Do you use any networking controller in your environment?

Q21. Have you worked with ingress or egress controllers?

Q22. How can you connect multiple clouds, such as Azure and AWS?

Q. Difference between Application Gateway and Azure Front Door?

Q. Suppose your application is down. How will you troubleshoot? Will you first check the firewall/backend?

Q. Suppose your application is not reachable. Which type of errors will you receive (502, 503, etc.)?

Q. What is Web Application Firewall (WAF)?

1. What is the safest approach for migrating a Windows Server VM with a custom application to a new Azure subscription?
2. When would you use an Azure NAT Gateway versus assigning public IPs directly to VMs? Explain two operational trade-offs.
3. How would you stop a compromised guest user from accessing Azure resources while preserving access for legitimate users?
4. What happens when you redeploy the same Bicep template without changes?
5. How would you monitor and manage resources across 50 Azure subscriptions while controlling costs?
6. How would you organize an Azure environment for multiple teams and environments such as Dev, Test, and Production?