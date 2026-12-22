---
title: 在 CI/CD 中使用 Packer 构建不可变基础设施
description: >-
  了解如何在持续集成 / 持续交付流水线中使用 Packer 构建不可变基础设施。
---

# 在 CI/CD 中使用 Packer 构建不可变基础设施

本指南聚焦于以下构建不可变基础设施的工作流。该工作流可以手动执行，也可以自动化，并且可以通过多种技术实现。本指南的目标是展示如何在持续集成/持续部署（CI/CD）流水线中使用 Packer 构建镜像，从而实现该工作流的完全自动化。

1. [在 CI/CD 中使用 Packer 构建镜像](/guides/packer-on-cicd/build-image-in-cicd)
2. [将新镜像上传到 S3](/guides/packer-on-cicd/upload-images-to-artifact)，以便后续部署或在开发期间使用
3. [创建新的 Terraform Enterprise 运行](/guides/packer-on-cicd/trigger-tfe)，使用这些镜像来配置新实例
