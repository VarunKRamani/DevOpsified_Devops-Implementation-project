# Planned Project Advancements:
_____
## **IAC - Infrastructure As Code:**
Implementing IAC is will the first advancement for this project, for this we are using **OpenTofu**


 Demo with creation of S3 bucket in the reagion us-east-2 and deletion through opentofu. 
 
- Installation of tofu and `s3test.tf` file creation for S3 bucket
<img width="917" height="766" alt="Screenshot 2026-12-22 232830" src="https://github.com/user-attachments/assets/8aed6975-6bd3-4e39-96ba-049c20b6edcd" />

- `tofu inti` 
<img width="892" height="617" alt="Screenshot 2026-12-22 232845" src="https://github.com/user-attachments/assets/c9af8f22-1b80-48c9-b7a2-8991bd2035b0" />

- `tofu plan`
<img width="916" height="746" alt="Screenshot 2026-12-22 232927" src="https://github.com/user-attachments/assets/2fb552a5-d421-48cb-80f2-1014fc29e0da" />
<img width="907" height="747" alt="Screenshot 2026-12-22 233000" src="https://github.com/user-attachments/assets/9323244d-9279-4a28-8697-3b1fc52f8d41" />

- `tofu apply`
<img width="917" height="761" alt="Screenshot 2026-12-22 233106" src="https://github.com/user-attachments/assets/8ac1c3cc-24f1-4979-8139-49d29c289885" />
<img width="917" height="767" alt="Screenshot 2026-12-22 233118" src="https://github.com/user-attachments/assets/5a5656d5-e22d-44f9-8d6c-d85228348c36" />

- verification  `aws s3 ls --bucket-region us-east-2`, bucket named `my-opentofu-demo-bucket-849` is created under the requried region as mentioned `s3test.tf` file.
<img width="907" height="747" alt="Screenshot 2026-12-22 233303" src="https://github.com/user-attachments/assets/d236f5f9-e65b-43a0-82c5-3b44b94b2b93" />

- `tofu destroy` - deletion
<img width="917" height="770" alt="Screenshot 2026-12-22 233407" src="https://github.com/user-attachments/assets/c07a0a2a-38c1-44c3-8a04-e52b1e5f07d7" />
<img width="908" height="762" alt="Screenshot 2026-12-22 233416" src="https://github.com/user-attachments/assets/96c29a98-bb43-41e8-8470-fb4c49b10159" />

- Verifying of deletion of the created s3 bucket.
<img width="916" height="766" alt="Screenshot 2026-12-22 233523" src="https://github.com/user-attachments/assets/89ad8c15-556a-497a-805d-90fcf0518b41" />

### As mention this was a **demo to understand working of Opentofu**, We will implement this for the **EKS cluster** creation for the project 

**`EkcCluster.tf`**

```
terraform {
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 6.0"
    }
  }
}

provider "aws" {
  region = "us-east-2"
}

data "aws_vpc" "default" {
  default = true
}

data "aws_subnets" "cluster" {
  filter {
    name   = "vpc-id"
    values = [data.aws_vpc.default.id]
  }
}

# EKS control plane IAM role
data "aws_iam_policy_document" "eks_cluster_assume" {
  statement {
    actions = ["sts:AssumeRole"]
    principals {
      type        = "Service"
      identifiers = ["eks.amazonaws.com"]
    }
  }
}

resource "aws_iam_role" "eks_cluster" {
  name               = "opentofu-cluster-go-web-app-demo-eks-role"
  assume_role_policy = data.aws_iam_policy_document.eks_cluster_assume.json
}

resource "aws_iam_role_policy_attachment" "eks_cluster_policy" {
  role       = aws_iam_role.eks_cluster.name
  policy_arn = "arn:aws:iam::aws:policy/AmazonEKSClusterPolicy"
}

# EKS cluster
resource "aws_eks_cluster" "demo" {
  name     = "opentofu-cluster-go-web-app-demo"
  role_arn = aws_iam_role.eks_cluster.arn

  vpc_config {
    subnet_ids = data.aws_subnets.cluster.ids
  }

  depends_on = [aws_iam_role_policy_attachment.eks_cluster_policy]
}

# Worker node IAM role
data "aws_iam_policy_document" "eks_node_assume" {
  statement {
    actions = ["sts:AssumeRole"]
    principals {
      type        = "Service"
      identifiers = ["ec2.amazonaws.com"]
    }
  }
}

resource "aws_iam_role" "eks_node" {
  name               = "opentofu-cluster-go-web-app-demo-node-role"
  assume_role_policy = data.aws_iam_policy_document.eks_node_assume.json
}

resource "aws_iam_role_policy_attachment" "node_worker" {
  role       = aws_iam_role.eks_node.name
  policy_arn = "arn:aws:iam::aws:policy/AmazonEKSWorkerNodePolicy"
}

resource "aws_iam_role_policy_attachment" "node_cni" {
  role       = aws_iam_role.eks_node.name
  policy_arn = "arn:aws:iam::aws:policy/AmazonEKS_CNI_Policy"
}

resource "aws_iam_role_policy_attachment" "node_ecr" {
  role       = aws_iam_role.eks_node.name
  policy_arn = "arn:aws:iam::aws:policy/AmazonEC2ContainerRegistryReadOnly"
}

# Managed node group
resource "aws_eks_node_group" "default" {
  cluster_name    = aws_eks_cluster.demo.name
  node_group_name = "default-ng"
  node_role_arn   = aws_iam_role.eks_node.arn
  subnet_ids      = data.aws_subnets.cluster.ids
  instance_types  = ["t2.medium"]

  scaling_config {
    desired_size = 1
    min_size     = 1
    max_size     = 2
  }

  depends_on = [
    aws_iam_role_policy_attachment.node_worker,
    aws_iam_role_policy_attachment.node_cni,
    aws_iam_role_policy_attachment.node_ecr,
  ]
}
```
______________
## HandzOn
Cluster creation through opentofu and the created .tf file 
`tofu init`, `tofu validate`, `tofu plan` and `tofu apply` 
<img width="1320" height="573" alt="Screenshot 2026-12-25 135920" src="https://github.com/user-attachments/assets/aa44ce1b-2b80-4cb5-af0d-706853a7a346" />

<img width="717" height="67" alt="Screenshot 2026-12-25 144029" src="https://github.com/user-attachments/assets/01b2afa3-0f15-4921-a90b-f05b434b6852" />

<img width="1331" height="566" alt="Screenshot 2026-12-25 135929" src="https://github.com/user-attachments/assets/fe1475e1-a44b-459c-a7a3-b42736decf4c" />

<img width="1337" height="568" alt="Screenshot 2026-12-25 143932" src="https://github.com/user-attachments/assets/921b90b2-dcff-4f1d-a19c-c4b3167be71e" />

<img width="1342" height="727" alt="Screenshot 2026-12-25 144119" src="https://github.com/user-attachments/assets/ac493958-4f5f-4970-b6b8-7abf6c490ded" />

<img width="946" height="528" alt="Screenshot 2026-12-25 145009" src="https://github.com/user-attachments/assets/daef59e8-c82e-4159-9802-ed7b5c09ba3b" />

<img width="978" height="655" alt="Screenshot 2026-12-25 145455" src="https://github.com/user-attachments/assets/28c92397-1a6c-408d-bdaf-47e3a542ddfa" />

______
Verification: 
<img width="998" height="160" alt="Screenshot 2026-12-25 145948" src="https://github.com/user-attachments/assets/42cae322-ff4d-437a-b0bd-24a94b308a92" />

______
Deletion: 
<img width="1061" height="616" alt="Screenshot 2026-12-25 150106" src="https://github.com/user-attachments/assets/746bff21-9223-402e-be21-0dfff0db8c35" />

<img width="1331" height="615" alt="Screenshot 2026-12-25 151018" src="https://github.com/user-attachments/assets/907992d3-4a8a-4cd9-8e39-6a207935a9c6" />

<img width="1035" height="626" alt="Screenshot 2026-12-25 151131" src="https://github.com/user-attachments/assets/8056c419-e8e8-4735-8684-faf405149074" />

______
Verifying the cluster Deletion:
<img width="1327" height="612" alt="Screenshot 2026-12-25 151249" src="https://github.com/user-attachments/assets/7b899c69-f52d-4365-948f-e2f11b25468c" />



