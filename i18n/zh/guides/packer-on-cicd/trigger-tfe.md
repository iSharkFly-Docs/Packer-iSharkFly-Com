---
title: 触发 Terraform Enterprise 运行
description: >-
  了解如何从 CI/CD 流水线触发 Terraform Enterprise 来配置基础设施。
---

# 创建 Terraform Enterprise 运行

镜像（Image）构建完成并上传到制品（Artifact）存储后，下一步就是使用这个新镜像。在某些情况下，开发团队会下载镜像并在本地开发中使用，例如 VirtualBox 镜像配合 Vagrant 的常见用法。在大多数其他情况下，新镜像会用于配置新的基础设施。

你可以使用 [Terraform](https://developer.hashicorp.com/terraform/cli) 通过 Packer 生成的镜像来配置新的基础设施。在团队协作时，可以使用 [HCP Terraform](https://developer.hashicorp.com/terraform/cloud-docs) 或 [Terraform Enterprise](https://developer.hashicorp.com/terraform/enterprise) 来自动化 Terraform 运行。

## 创建 Terraform 配置和工作区

下面是一个示例 Terraform 配置，用于配置一个新的 AWS EC2 实例（Instance）。`aws_ami_id` 是一个变量，会在运行 `terraform plan` 和 `terraform apply` 时提供。该变量引用 CI/CD 中 Packer 构建生成的最新 AMI。

```hcl
variable "aws_ami_id" { }

provider "aws" {
  region = "us-west-2"
}

resource "aws_instance" "web" {
  ami           = "${var.aws_ami_id}"
  instance_type = "t2.micro"
}
```

Terraform Enterprise 中应有一个包含此 Terraform 配置的工作区，以及一个占位变量 `aws_ami_id`。

## 在 CI 构建中加入 Terraform Enterprise

在 Packer 构建完成并上传之后，按以下步骤从 CI/CD 创建新的运行。

1. 在 CI/CD 流水线中添加一个新步骤。
2. 在新步骤中添加一个 `curl` 调用，使用[更新变量 API](https://developer.hashicorp.com/terraform/docs/enterprise/api/variables#update-variables)更新工作区中的变量，使 Terraform 能够引用最新的镜像。对于上面的示例配置，应将 `aws_ami_id` 变量更新为最新镜像的 AMI ID。
3. 在同一步骤中，再添加一个 `curl` 调用，通过 [API 创建新的运行](https://developer.hashicorp.com/terraform/docs/enterprise/api/run#create-a-run)。运行会使用工作区中设置的变量，对最近创建的配置版本执行 plan 和 apply。由于上一步已经更新了变量，因此可以使用之前的配置版本来创建新的运行。
