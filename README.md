<p align="center">
  <img width="100%" alt="" src="https://capsule-render.vercel.app/api?type=waving&color=0:0f172a,50:0369a1,100:00d9ff&height=130&section=header&text=Cloud%20Infrastructure%20%7C%20Automation&fontSize=28&fontColor=ffffff&animation=fadeIn&fontAlignY=36" />
</p>

# Yashwardhan Shakya | DevOps Engineer

**ACORE IT HUB Pvt. Ltd. · Indore, India**

I manage production deployments on AWS and Linux VPS environments. My work covers the path from a GitHub commit to a running service, including Docker image builds, Nginx routing, monitoring and database recovery.

<p align="center">
  <img width="100%" alt="AWS, Docker, Kubernetes and CI/CD" src="https://readme-typing-svg.demolab.com?font=Fira+Code&size=22&duration=2600&pause=1500&color=00B4D8&center=true&vCenter=true&width=650&lines=AWS+%7C+Docker+%7C+Kubernetes;CI%2FCD+with+GitHub+Actions;Linux+%7C+Nginx+%7C+Terraform" />
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/yashwardhan-shakya-827578183/"><img alt="Connect on LinkedIn" src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge" /></a>
  <a href="https://github.com/yashwardhan0703?tab=repositories"><img alt="Browse my repositories" src="https://img.shields.io/badge/GitHub-Repositories-181717?style=for-the-badge&logo=github" /></a>
</p>

## 🚀 Selected production work

| Area | What I delivered |
|---|---|
| Microservices | Deployed 11 services on a Linux VPS using Docker Compose, with shared MongoDB and NATS JetStream. |
| Blue-green deployments | Ran two application versions on separate local ports and switched traffic through an Nginx upstream. |
| CI/CD | Built and tagged Docker images in GitHub Actions, published them to Docker Hub and deployed them over SSH. |
| Database recovery | Tested a MongoDB backup by restoring over 450,000 documents with zero failed documents in the test run. |
| Cloud storage | Restored 1,512 objects to Amazon S3 and verified the upload against the backup. |
| Server administration | Configured SSH key authentication, restricted published database ports to localhost and managed HTTPS with Certbot. |

## 🔄 How I deploy a containerized API

This example separates the release process from the path a live request takes.

```mermaid
flowchart TD
    A[GitHub push] --> B[GitHub Actions builds and tags image]
    B --> C[Publish to Docker Hub]
    C --> D[Pull image on Linux server]
    D --> E[Start inactive container]
    E --> F{Health check passes?}
    F -->|Yes| G[Switch Nginx upstream]
    F -->|No| H[Keep current version live and inspect logs]
```

For live requests, Nginx terminates HTTPS and forwards traffic to the active container. When a release fails, I check the image tag, container logs, port mapping and upstream configuration to isolate the issue.

## 🛠️ Tools I work with

![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat-square)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-844FBA?style=flat-square&logo=terraform&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)

| Area | Technologies |
|---|---|
| Cloud | AWS EC2, S3, EBS, RDS, IAM, VPC, Route 53, CloudFront, Lambda, MediaConvert, Azure, KVM VPS |
| Containers | Docker, Docker Compose, Kubernetes, Minikube |
| CI/CD | GitHub Actions, Jenkins, Git, Docker Hub |
| Infrastructure as Code | Terraform, Ansible, AWS CloudFormation |
| Monitoring and logging | Prometheus, Grafana, CloudWatch, ELK Stack, Dozzle |
| Networking | Nginx, DNS, reverse proxies, WebSockets, TLS, Certbot |
| Data and messaging | MongoDB, PostgreSQL, Redis, NATS JetStream |
| Systems and scripting | Ubuntu, Bash, Python |

## 🎯 Current Engineering Focus
- Kubernetes orchestration and workload management
- AWS EKS, ECS and Fargate architecture
- Infrastructure automation using Terraform
- GitOps workflows with Argo CD
- Helm chart management
- High availability and disaster recovery
- Cloud monitoring and observability
- DevSecOps and container security

## 🤝 Connect

For DevOps, cloud infrastructure or deployment automation projects, [message me on LinkedIn](https://www.linkedin.com/in/yashwardhan-shakya-827578183/).

<details>
<summary>GitHub activity</summary>

![Public contribution activity for yashwardhan0703](https://github-readme-activity-graph.vercel.app/graph?username=yashwardhan0703&theme=tokyo-night&hide_border=true&radius=8)

</details>

<img width="100%" alt="" src="https://capsule-render.vercel.app/api?type=waving&color=0:00d9ff,50:0369a1,100:0f172a&height=85&section=footer" />
