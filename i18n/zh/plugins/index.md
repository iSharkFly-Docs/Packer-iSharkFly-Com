---
description: |
  插件是 Packer 的可安装组件
title: Packer 插件
---

# 外部 Packer 插件

外部 Packer 插件（Plugin）是独立的应用程序，无需修改核心源代码即可扩展 Packer 的功能。插件可以为 Packer 添加新组件，例如构建器（Builder）、配置器（Provisioner）、后处理器（Post-Processor）和数据源（Data Source）。有关安装和开发外部插件的详细信息，请参阅 [Packer 插件](/docs/plugins/)。

本节包含可用外部 Packer 插件的文档。

## 层级与命名空间

Packer 插件由多种来源发布和维护，包括 HashiCorp 和 Packer 社区。我们使用层级和徽章来标识插件的来源。此外，命名空间可帮助用户识别负责该集成的组织或发布者，如下表所示。

| 层级                             | 描述                                                                                                                   | 命名空间                                                   |
| -------------------------------- | ----------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------- |
| <Badge type="tip" text="Official" />  | 官方插件由 HashiCorp 拥有并维护。                                                                       | hashicorp                                                   |
| <Badge type="info" text="Verified" /> | 已验证插件由第三方技术合作伙伴拥有并维护。此层级的插件表示 HashiCorp 已验证插件发布者的真实性，且该合作伙伴是 [HashiCorp 技术合作伙伴计划](https://www.hashicorp.com/partners)的成员。| 第三方组织 |
| <Badge type="info" text="Community" /> | 社区插件由个人维护者、维护者团体或 Packer 社区的其他成员发布。 | 第三方组织或维护者的个人账户 |
| <Badge type="warning" text="Archived" /> | 已归档插件是 HashiCorp、合作伙伴或社区不再维护的插件。这可能是因为 API 已被弃用或关注度较低。 | hashicorp 或第三方 |


## HCP Packer 徽章
<Badge type="tip" text="HCP Packer Ready" /> 标识 HashiCorp 已验证可向 HCP Packer 注册表报告构建状态的插件。
