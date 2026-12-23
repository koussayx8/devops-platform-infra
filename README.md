# AWS EKS platform with Terraform and Argo CD

<p><picture>
  <source media="(max-width: 700px)" srcset="docs/images/hydatis-phone.webp">
  <img src="docs/images/hydatis.webp" width="100%" alt="Multi-zone AWS, as reusable Terraform. A drawing of the platform: network zones, servers, workloads and a shared load balancer.">
</picture></p>

*An illustration with three zones. The code in this repository uses two.*

Infrastructure as code for a Kubernetes platform on AWS. Terraform builds the network and the EKS
cluster, Argo CD delivers the application from Git, and Prometheus and Grafana monitor it. The example
workload is a small ski station application: an Angular frontend, a Spring Boot API and MySQL.

I worked on this during my DevOps and cloud internship at HYDATIS (July to August 2025) and published
the code here in September and October 2025. It is a demonstration environment, not a production one.

## Architecture

```mermaid
flowchart TB
  user([User]) --> alb
  git[("This repository")] -- "watched by" --> argo

  subgraph vpc["AWS VPC, two availability zones"]
    subgraph pub["Public subnets"]
      alb["Application Load Balancer"]
      nat["NAT gateway"]
    end
    subgraph priv["Private subnets, EKS managed nodes"]
      argo["Argo CD"]
      mon["Prometheus and Grafana"]
      subgraph app["Example application"]
        web["Frontend, nginx"]
        api["Spring Boot API"]
        db[("MySQL")]
      end
    end
  end

  alb -- "/" --> web
  alb -- "/api" --> api
  api --> db
  argo -- "sync and self-heal" --> app
  mon -. "scrapes" .-> api
```

## What is in the repository

| Part | What it does | Code |
| --- | --- | --- |
| Network | VPC over two availability zones, public and private subnets, one NAT gateway or one per zone, VPC flow logs | [`terraform/modules/vpc`](terraform/modules/vpc) |
| Cluster | EKS with a managed node group in the private subnets, Spot or On-Demand, all control plane logs, and an OIDC provider so that pods can use IAM roles | [`terraform/modules/eks`](terraform/modules/eks) |
| State | Remote state in S3, encrypted, with DynamoDB locking | [`terraform/backend.tf`](terraform/backend.tf) |
| Delivery | An Argo CD project and two applications with automatic sync, pruning, self-heal and retries | [`argocd`](argocd) |
| Workload | Deployments with probes, requests and limits, Services, and an ALB Ingress | [`k8s/base`](k8s/base) |
| Monitoring | Values for kube-prometheus-stack, ServiceMonitors and a Grafana dashboard for the API | [`k8s/base`](k8s/base) |

## Design choices

- **Nodes stay private.** Only the load balancer and the NAT gateway sit in the public subnets.
- **Cost is a variable.** `single_nat_gateway` and `eks_node_capacity_type` choose between a cheaper setup
  and a more resilient one.
- **Git is the source of truth.** Argo CD reverts manual changes to the resources it manages.
- **No passwords in Git.** The manifests read them from Kubernetes Secrets that you create first.

## Deploy it

You need an AWS account, Terraform 1.0 or later, the AWS CLI, `kubectl` and Helm. **This creates paid AWS
resources**, including an EKS control plane, a NAT gateway and a load balancer.

1. Create an S3 bucket and a DynamoDB table for the state, and put their names in `terraform/backend.tf`.
2. Create the infrastructure:

   ```bash
   cd terraform
   cp terraform.tfvars.example terraform.tfvars   # region, sizes, Spot or On-Demand
   terraform init
   terraform plan
   terraform apply
   aws eks update-kubeconfig --region us-east-1 --name dev-cluster
   cd ..
   ```

3. Install the AWS Load Balancer Controller, which the Ingress resources need
   ([step 5 of the guide](docs/deployment-guide.md#step-5-install-aws-load-balancer-controller)).
4. Replace the placeholder account ID in `k8s/base/deployment.yaml`, push the two application images to your
   ECR registry, and create the Secrets
   ([step 6.0 of the guide](docs/deployment-guide.md#60-create-the-secrets)).
5. Install the monitoring stack, then Argo CD with its applications:

   ```bash
   helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
   helm upgrade --install monitoring prometheus-community/kube-prometheus-stack \
     -n monitoring -f k8s/base/monitoring-values.yaml
   bash terraform/scripts/setup-argocd.sh
   ```

Argo CD follows this repository. To deliver from your own fork, change `repoURL` in
`argocd/applications` and `sourceRepos` in `argocd/projects`.

Remove everything with `terraform/scripts/destroy.sh`. Delete the Ingress resources first, so that the
load balancers they created do not block the removal of the VPC.

## Limits

- One environment (`dev`) and one replica of each workload. There is no pod or cluster autoscaler.
- MySQL uses an `emptyDir` volume, so its data is lost when the pod is replaced.
- The load balancers listen on HTTP only, with no TLS certificate.
- The EKS API endpoint is public, and the default Kubernetes version, 1.28, is out of date. Set a supported
  version before you deploy.
- The application's source code and its image build are not in this repository.

## More detail

- [Deployment guide](docs/deployment-guide.md), [Argo CD setup](docs/argocd-setup.md) and
  [troubleshooting](docs/troubleshooting.md)
- [Architecture notes](docs/architecture.md)

These notes also describe ideas that are not in the code, such as autoscaling and a staging environment.
Where they differ, the code is right.

---

Built by [Koussay Belhouchet](https://github.com/koussayx8). More projects at
[koussaybelhouchet.engineer](https://koussaybelhouchet.engineer).
