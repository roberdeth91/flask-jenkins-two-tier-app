# Two-Tier Flask App with Docker, Jenkins & AWS Networking

A CI/CD pipeline that deploys a Flask web application connected to a MySQL database, running across a custom-designed AWS network with public/private subnet isolation.

## Architecture



```mermaid
flowchart TB
    Internet((Internet))
    IGW[Internet Gateway]

    subgraph VPC["VPC 10.0.0.0/16"]
        subgraph Public["Public Subnet 10.0.1.0/24"]
            Jenkins["jenkins-flask-instance<br/>Jenkins + Docker + Flask container<br/>Public IP"]
            NAT["nat-instance<br/>iptables MASQUERADE<br/>Public IP"]
        end

        subgraph Private["Private Subnet 10.0.2.0/24"]
            MySQL["mysql-instance<br/>MySQL 8.4<br/>No public IP"]
        end
    end

    Internet --> IGW
    IGW --> Jenkins
    IGW --> NAT
    Jenkins -->|"private IP: 3306"| MySQL
    MySQL -->|"outbound via NAT"| NAT
    NAT --> IGW
```



## Tech Stack

- **Application**: Flask (Python 3.12), MySQL 8.4
- **Containerization**: Docker, Docker Compose
- **CI/CD**: Jenkins (Pipeline as Code)
- **Infrastructure**: AWS VPC, EC2, Security Groups, Network ACLs, custom NAT Instance
- **Networking**: Public/private subnet isolation, SG-to-SG referencing (least privilege)

## Key Design Decisions

- **Private subnet for MySQL**: the database has no public IP and is only reachable from instances holding `SG-Jenkins-Flask` as their security group — not by IP, by security group reference.
- **Custom NAT Instance instead of NAT Gateway**: chosen for cost control on a non-free-tier account (~$32/mo saved), and as a deeper learning exercise in IP forwarding and iptables MASQUERADE.
- **Security Groups vs NACLs**: SGs (stateful, instance-level) handle most access control; NACLs (stateless, subnet-level) add a second layer, requiring explicit ephemeral port rules for return traffic.

## Pipeline Stages

1. **Checkout** — clone the repo
2. **Build** — build the Docker image from the Dockerfile
3. **Deploy** — `docker compose down` (if running) → `docker compose up -d --build`
4. **Health Check** — curl `/health` endpoint to confirm the container is live

## Endpoints

| Route | Description |
|---|---|
| `/` | Basic status message |
| `/health` | Health check used by the Jenkins pipeline |
| `/db-check` | Confirms live connection to MySQL, returns MySQL version |

## Troubleshooting Log (real issues hit during this build)

- **Jenkins GPG key rotation**: Jenkins rotated its repo signing key (2023 → 2026 key); the documented install command needed the updated key URL.
- **Java version mismatch**: Jenkins required Java 21, but Java 17 was initially installed — resolved via `update-alternatives`.
- **`ip_forward` not persisting across reboot**: despite `/etc/sysctl.conf` being correctly set, the value reverted to `0` after an instance stop/start; fixed with a dedicated `/etc/sysctl.d/` file for reliability.
- **Jenkins `/tmp` disk threshold**: on a `t2.micro`, the `tmpfs`-backed `/tmp` partition (~455MB) never satisfies Jenkins' default 1GiB free-space monitor — adjusted the threshold via node configuration.

## Cost Notes

Built without AWS free tier. Estimated cost with NAT Instance (vs. NAT Gateway) and instances stopped when not in active use: **~$5-8/month**. See troubleshooting log for the reasoning behind avoiding NAT Gateway (~$32/mo fixed cost).

## Next Steps

- [ ] Migrate CI/CD from Jenkins to GitHub Actions (comparison exercise)
- [ ] Move secrets out of `docker-compose.yml` into environment variables / secrets manager
- [ ] Rebuild with Terraform (infra-as-code)
- [ ] Add Network ACLs explicitly to public/private subnets

< webhook test -->
