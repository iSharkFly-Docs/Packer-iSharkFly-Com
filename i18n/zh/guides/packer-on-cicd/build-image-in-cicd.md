---
title: 在 CI/CD 中构建镜像
description: >-
  了解如何在持续集成 / 持续交付流水线中构建 Packer 镜像。
---

# 在 CI/CD 中构建镜像

以下来自合作伙伴的指南展示了如何使用他们的服务通过 Packer 构建镜像。

- [How to Build Immutable Infrastructure with Packer and CircleCI Workflows](https://circleci.com/blog/how-to-build-immutable-infrastructure-with-packer-and-circleci-workflows/)
- [Using Packer and Ansible to Build Immutable Infrastructure in CodeShip](https://blog.codeship.com/packer-ansible/)

大多数 [Packer 构建器（Builder）](/docs/builders/)都可以在容器中正常运行，而容器正是大多数 CI/CD 服务采用的常见模型。不过，虽然许多构建器可以在容器或嵌套虚拟化中运行，但这可能需要高级配置；例如，用于 [KVM](https://www.linux-kvm.org/page/Main_Page) 或 [Xen](https://www.xenproject.org/) 的 [QEMU 构建器](https://developer.hashicorp.com/packer/plugins/builders/qemu)，用于 OVA 或 OVF 虚拟机的 [VirtualBox 构建器](https://developer.hashicorp.com/packer/plugins/builders/virtualbox)，以及用于 VMware 产品的 [VMware 构建器](https://developer.hashicorp.com/packer/plugins/builders/vmware)，它们都被设计为在裸机上或嵌套虚拟化环境中运行。

[在 TeamCity 中使用 Packer 构建 VirtualBox 镜像](/guides/packer-on-cicd/build-virtualbox-image)指南展示了如何利用 TeamCity 对在裸机上运行脚本的支持来创建 VirtualBox 镜像。
