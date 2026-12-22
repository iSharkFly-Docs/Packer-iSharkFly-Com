---
title: 使用 HCL2 文件配置 Packer 入门
description: >-
  在 Packer 模板中使用 HCL2 语法。了解参数和块、注释以及多行字符串。
---

# Packer HCL2 简介

::: info
**注意：** Packer 1.5.0 版本以测试版功能引入了对 HCL2 模板的支持。从 1.7.0 版本开始，HCL2 支持不再是测试版，并且是编写 Packer 配置的首选方式。
:::

使用 Packer 并不需要了解 HCL 语法的所有细节，因此本页总结了最重要的内容，帮助你入门。如果你感兴趣，可以在 HCL 原生语法规范中找到[HCL 语法的完整定义](https://github.com/hashicorp/hcl2/blob/master/hcl/hclsyntax/spec.md)。

## 参数和块

HCL 语法围绕两个关键语法结构构建：参数（Argument）和块（Block）。

```hcl
# block
source "amazon-ebs" "example" {

  # argument
  ami_name = "abc123"
}
```

## 注释

HCL 语言支持三种不同的注释语法：

- `#` 开始单行注释，到行尾结束。
- `//` 同样开始单行注释，可作为 `#` 的替代。
- `/*` 和 `*/` 分别是可跨多行的注释的起始和结束分隔符。

## 多行字符串

可以使用 heredoc 语法提供多行字符串值。

```hcl
variable "long_key" {
  type = "string"
  default = <<EOF
This is a long key.
Running over several lines.
It could be super handy for a boot_command.
EOF
}
```

## 构建块可以拆分到多个文件中

目前 Packer 提供 `source` 和 `build` 两种根块。这两种构建块可以按任意顺序定义，`build` 可以导入一个或多个 `source`。通常 `source` 定义的是我们目前所称的构建器，而 `build` 可以对源应用多个配置步骤。例如：

```hcl
# folder/sources.pkr.hcl
source "amazon-ebs" "example-1" {
  ami_name = "example-1-ami"
}

source "virtualbox-iso" "example-2" {
  boot_command = <<EOF
<esc><esc><enter><wait>
/install/vmlinuz noapic
...
EOF
}
```

```hcl
# folder/build.pkr.hcl
build {
  sources = [
    "source.amazon-ebs.example-1",
    "source.virtualbox-iso.example-2"
  ]

  provisioner "shell" {
    inline = [
      "echo 'it is alive !'"
    ]
  }
}
```
