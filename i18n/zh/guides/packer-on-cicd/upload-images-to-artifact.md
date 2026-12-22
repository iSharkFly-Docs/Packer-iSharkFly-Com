---
title: 将 VirtualBox 镜像上传到 S3
description: >-
  了解如何在 TeamCity 构建中，将使用 Packer 构建的 VirtualBox 镜像上传到 S3。
---

# 将 VirtualBox 镜像上传到 S3

镜像生成后，将由运维工作流的其他环节使用。例如，通常会使用 Packer 构建 VirtualBox 镜像，作为 Vagrant 的基础 box。

上传镜像的具体流程取决于您使用的制品（Artifact）存储和 CI 系统。TeamCity 提供了[构建制品（Build Artifacts）](https://confluence.jetbrains.com/display/TCD9/Build+Artifact)功能，可用于存储新生成的镜像。其他 CI/CD 服务也内置了类似的构建制品功能，例如 [Circle CI Build Artifacts](https://circleci.com/docs/artifacts/)。除了 CI/CD 工具内置的制品存储之外，还有专用的通用制品存储服务，例如 [Artifactory](https://confluence.jetbrains.com/display/TCD9/Build+Artifact)。这些都是存储镜像制品的理想选择。

以下示例使用 TeamCity 和 Amazon S3。

## 示例：在 TeamCity 构建中上传到 S3

在负责构建镜像的代理（agent）机器上，安装 [AWS 命令行工具](https://aws.amazon.com/cli/)。由于这是一次性操作，可以将其纳入代理的初始配置步骤，与其他依赖项一起安装。AWS 命令行工具可能需要事先安装额外的[依赖项](http://docs.aws.amazon.com/cli/latest/userguide/installing.html)。

```shellsession
$ pip install awscli
```

在 TeamCity Server 的构建配置中，添加一个 **Build Step: Command Line**，并将 **Script content** 字段设置为以下内容：

```shellsession
$ awscli s3 cp . s3://bucket/ --exclude “*” --include “*.ovf"
```
