# terraform-ec2

Terraform deploys a private Docker image from GitHub Container Registry
(GHCR) onto an EC2 instance. No SSH keys, no open SSH port, and no secrets
in code.

The image is built and published by my other project,
[devops-pipeline-app](https://github.com/x-Buzzy/devops-pipeline-app).

## Architecture

```mermaid
flowchart LR
  GH[GitHub Actions] --> R[(GHCR image)]
  R --> EC2[EC2 + Docker]
  PS[Parameter Store token] --> EC2
  U[User] -->|port 80| EC2
  SM[Session Manager] -.-> EC2
```

## What Terraform builds
- Security group allowing inbound port 80 only
- IAM role and instance profile that can use Session Manager and read
  one Parameter Store secret
- EC2 instance (Amazon Linux 2023) in the default VPC, with a startup
  script that installs Docker, logs in to GHCR and runs the container

## Design choices
- **Session Manager instead of SSH:** no key to lose or leak and no
  port 22 open. Access is controlled by IAM.
- **Token in Parameter Store (SecureString):** it never appears in the
  code or in Terraform state. The instance reads it at boot through its
  IAM role.
- **Default VPC, no NAT gateway:** keeps the cost near zero for a
  learning project.

## Files
- `main.tf`: provider, security group, IAM, instance
- `variables.tf`: region, GitHub user, image, instance type
- `outputs.tf`: public IP, test URL, instance ID

## Run it
1. Create a GitHub token with `read:packages` and save it in Parameter
   Store as a SecureString named `/ghcr/pull-token`
2. `terraform init`
3. `terraform apply`
4. Wait 3-5 minutes, then open the `url` output
5. `terraform destroy` when finished

## What broke, and how I fixed it

**1. The container never started (typo in the startup script)**
- Symptom: `curl` to the public IP timed out.
- Investigation: connected with Session Manager and read  `/var/log/cloud-init-output.log`.
- Cause: the AWS CLI rejected my `get-parameter` command because i typed get parameter and not get-parameter in the startup script.
  (`invalid choice 'get'`), so the token was never fetched.
- Fix: corrected the command and re-applied. Terraform replaced the
  instance because `user_data_replace_on_change` is set.

**2. Docker rejected the image name (uppercase letters)**
- Symptom: same timeout. The boot log showed
  `repository name must be lowercase`.
- Cause: my GitHub username contains a capital letter, and registry
  paths must be lowercase.
- Fix: lowercased the image path.

**Lessons**
- Debug from the outside in: `curl`, then the boot log, then
  `docker ps`, then `docker logs`.
- `plan` only validates the Terraform. A real `apply` is the only way
  to test the startup script.
- `user_data` runs once, on first boot.