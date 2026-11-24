

*Lists of questions asked during Persistent Interview*:

## DevSecOps Fundamentals

1. What is your understanding of DevSecOps?
2. Can you explain DevSecOps in detail?
3. Can you give a practical example of DevSecOps?
4. What security best practices do you recommend during SDLC?
5. If you had to lead a DevSecOps project, what would your approach be?
6. What kind of DevSecOps work have you done in your current project?


## CI/CD Pipeline

1. Explain your complete CI/CD pipeline.
2. Which security tools have you integrated into your pipeline?
3. How did you integrate SonarQube, Trivy and tfsec into your CI/CD pipeline?
4. How are these tools invoked from the pipeline?
5. How do you implement these stages in Azure DevOps/Jenkins?


## Vulnerability Management

1. What happens if Trivy detects vulnerabilities?
2. What happens when tfsec reports vulnerabilities?
3. What vulnerability thresholds do you configure?
4. How do you decide whether the pipeline should fail?
5. How do you configure policies in Trivy?
6. Do you know about Progressive Enforcement?


## SonarQube

1. What command is used to invoke SonarQube scan?
2. How is SonarQube integrated into your pipeline?
3. Is SonarQube configured at repository level or branch level?
4. Why is SonarQube configured at branch level?
5. Is SonarQube scan incremental or full?
6. Can you force SonarQube to perform a full scan?
7. How would you configure that?


## Terraform Security

1. At what stage do you run tfsec?
2. Is tfsec executed during CI or CD?
3. What command do you use to run tfsec?
4. How do you configure tfsec policies?
5. Give a real example where tfsec detected a security violation.
6. What was the exact violation?
7. Why was that considered a security risk?


## GitHub Actions / Jenkins

1. How comfortable are you with Jenkins?
2. What is the difference between GitHub Actions and Jenkins?
3. What security scans are available in GitHub Actions?
4. How do you configure GitHub Actions?
5. How do GitHub Actions pipelines get triggered?

## Python / Scripting

1. How good are you with Python?
2. How good are you with Groovy?
3. How good are you with Ruby?
4. Can you write a small function to extract the last two characters from a string? (Live coding)


## Current Project

1. Explain your current project.
2. What problem is your project solving?
3. What is your role in the project?
4. What DevSecOps work are you doing in the project?
5. What infrastructure have you provisioned?
6. How is the application deployed?
7. What technologies are being used?


## Container Security

1. How do you perform container image scanning?
2. Why is container image scanning important?
3. Why should containers run as a non-root user?
4. Why should you use minimal base images like Alpine?
5. What Trivy command do you use for image scanning?
6. Can you share a real example where image scanning blocked your build?

## Build Failure Scenario

1. Your build is blocked because of vulnerabilities. What would be your next steps?
2. How would you unblock the build?
3. How do you differentiate between a true positive and a false positive?
4. What remediation process do you follow before rerunning the pipeline?