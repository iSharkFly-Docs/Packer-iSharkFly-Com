---
title: 为配置规范生成代码
description: 了解如何轻松地为你的组件生成 HCL2 配置。
---

# 自动生成插件的 HCL2 代码

从 v1.5 开始，Packer 可以使用 HCL2 进行配置。由于 Packer 拥有大量构建器（Builder）、配置器（Provisioner）和后处理器（Post-Processor），我们创建了一个代码生成工具，以便更轻松地添加支持 HCL2 的代码。你可以使用这个代码生成器，简单地为自定义插件（Plugin）创建 HCL2 规范代码。它是一个通过 Packer 插件 SDK 提供的 Go 二进制包。

假设你想配置位于 `my/example-plugin/config.go` 的包中某个 `Builder` 的 `Config` 结构体。可以按照以下简单步骤使其支持 HCL2：

- 运行 `go install github.com/hashicorp/packer-plugin-sdk/cmd/packer-sdc@latest`

- 在 `config.go` 顶部添加 `//go:generate packer-sdc mapstructure-to-hcl2 -type Config`

- 运行 `go generate ./my/example-plugin/...`

  这将生成一个 `my/example-plugin/config.hcl2spec.go` 文件，其中包含 `Config` 的配置字段。

- 确保 `Config` 的所有嵌套结构体也以同样的方式自动生成。

- 现在只需让你的 Builder 实现该接口，添加以下代码片段：

  ```go
  func (b *Builder) ConfigSpec() hcldec.ObjectSpec { return b.config.FlatMapstructure().HCL2Spec() }
  ```

  此后每次添加或修改 Config 的字段，都需要再次运行 `go generate` 命令。

一个很好的示例是 [amazon-ebs 构建器的 Config 结构体](https://github.com/hashicorp/packer-plugin-amazon/blob/main/builder/ebs/builder.go)
