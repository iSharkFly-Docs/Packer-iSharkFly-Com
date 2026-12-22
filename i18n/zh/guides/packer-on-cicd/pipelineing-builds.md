---
title: Packer 构建流水线
description: >-
  了解如何缩短 Packer 构建时间并提高可靠性。从 ISO 开始，使用 virtualbox-ovf 构建器进行定制，并提升效率。
---

# 为什么要创建模板流水线？

用户刚开始编写 Packer 模板时，常常遇到这样的问题：虽然需要多个专用镜像（Image），但它们早期的配置步骤都是相同的。把这些镜像的基础配置复制到每个构建模板中会让人觉得繁琐，而等待相似的构建反复执行重复的步骤则更令人厌烦。

这也是 Packer 建议把构建拆分为小而独立的步骤的原因之一。这样不仅可以创建“基础”镜像，并在其上构建进一步的定制镜像，还能节省构建时间，因为“基础”镜像的变化很可能比你的定制内容更少。

此外，失败的构建也能用更少的时间调试和重新运行。

在本示例中，我们将使用 Virtualbox 构建器（Builder），但示例中的概念同样适用于其他构建器。

## 从 ISO 开始

下面是一个极其基础的 virtualbox-iso 模板：

<Tabs groupId="template-format" :tabs="[{label:'HCL2',value:'t0'},{label:'JSON',value:'t1'}]">

<TabItem value="t0">

```hcl
source "virtualbox-iso" "step_1" {
  boot_command     = ["<esc><wait>", "<esc><wait>", "<enter><wait>",
                      "/install/vmlinuz<wait>", " initrd=/install/initrd.gz",
                      " auto-install/enable=true", " debconf/priority=critical",
                      " preseed/url=http://{{ .HTTPIP }}:{{ .HTTPPort }}/ubuntu_preseed.cfg<wait>",
                      " -- <wait>", "<enter><wait>"]
  disk_size        = "40960"
  guest_os_type    = "Ubuntu_64"
  http_directory   = "./http"
  iso_checksum     = "sha256:946a6077af6f5f95a51f82fdc44051c7aa19f9cfc5f737954845a6050543d7c2"
  iso_url          = "http://old-releases.ubuntu.com/releases/14.04.1/ubuntu-14.04-server-amd64.iso"
  shutdown_command = "echo 'vagrant' | sudo -S shutdown -P now"
  ssh_password     = "vagrant"
  ssh_port         = 22
  ssh_username     = "vagrant"
  vm_name          = "vbox-example"
}
build {
  sources = ["source.virtualbox-iso.step_1"]


  provisioner "shell" {
    inline = ["echo initial provisioning"]
  }
  post-processor "manifest" {
    output = "stage-1-manifest.json"
  }
}
```

</TabItem>

<TabItem value="t1">

```json
{
  "builders": [
    {
      "type": "virtualbox-iso",
      "vm_name": "vbox-example",
      "boot_command": [
        "<esc><wait>",
        "<esc><wait>",
        "<enter><wait>",
        "/install/vmlinuz<wait>",
        " initrd=/install/initrd.gz",
        " auto-install/enable=true",
        " debconf/priority=critical",
        " preseed/url=http://{{ .HTTPIP }}:{{ .HTTPPort }}/ubuntu_preseed.cfg<wait>",
        " -- <wait>",
        "<enter><wait>"
      ],
      "http_directory": "./http",

      "disk_size": "40960",
      "guest_os_type": "Ubuntu_64",
      "iso_checksum": "sha256:946a6077af6f5f95a51f82fdc44051c7aa19f9cfc5f737954845a6050543d7c2",
      "iso_url": "http://old-releases.ubuntu.com/releases/14.04.1/ubuntu-14.04-server-amd64.iso",

      "shutdown_command": "echo 'vagrant' | sudo -S shutdown -P now",

      "ssh_port": 22,
      "ssh_username": "vagrant",
      "ssh_password": "vagrant"
    }
  ],
  "provisioners": [
    {
      "type": "shell",
      "inline": ["echo initial provisioning"]
    }
  ],
  "post-processors": [
    {
      "type": "manifest",
      "output": "stage-1-manifest.json"
    }
  ]
}
```

</TabItem>

</Tabs>

要使用此模板进行构建，请在当前工作目录中创建一个名为“http”的目录。将我们的 [preseed 指南](/guides/automatic-operating-system-installs/preseed_ubuntu#examples)中的最小示例复制到 http 目录下的一个文件中，并命名为“ubuntu_preseed.cfg”。再将上面的 json 模板复制到当前工作目录，并保存为“example_virtualbox_iso.json”。

要运行构建，请执行 `packer build example_virtualbox_iso.json`。

此示例没有设置 output_directory 或 output_filename，因此输出文件会使用默认名称“output-virtualbox-iso/vbox-example.ovf”——构建器会在 UI 输出中打印该文件名，不过在本示例中，我们使用 [manifest](/docs/post-processors/manifest) 后处理器（Post-Processor）将构建信息（包括输出文件的名称）存储到名为“stage-1-manifest.json”的 json 文件中。之后你可以通过编程方式查询输出文件的信息。

## 使用 virtualbox-ovf 构建器定制 iso

第一阶段生成的输出文件名可以用作 virtualbox-ovf 构建器的 [source_path](https://developer.hashicorp.com/packer/plugins/builders/virtualbox/ovf#source_path)。

<Tabs groupId="template-format" :tabs="[{label:'HCL2',value:'t0'},{label:'JSON',value:'t1'}]">

<TabItem value="t0">

```hcl
source "virtualbox-ovf" "step_2" {
  shutdown_command = "echo 'vagrant' | sudo -S shutdown -P now"
  source_path      = "output-virtualbox-iso/vbox-example.ovf"
  ssh_password     = "vagrant"
  ssh_port         = 22
  ssh_username     = "vagrant"
  vm_name          = "virtualbox-example-ovf"
}

build {
  sources = ["source.virtualbox-ovf.step_2"]

  provisioner "shell" {
    inline = ["echo secondary provisioning"]
  }
}

```

</TabItem>

<TabItem value="t1">

```json
{
  "builders": [
    {
      "type": "virtualbox-ovf",
      "vm_name": "virtualbox-example-ovf",

      "shutdown_command": "echo 'vagrant' | sudo -S shutdown -P now",
      "source_path": "output-virtualbox-iso/vbox-example.ovf",

      "ssh_password": "vagrant",
      "ssh_port": 22,
      "ssh_username": "vagrant"
    }
  ],
  "provisioners": [
    {
      "inline": ["echo secondary provisioning"],
      "type": "shell"
    }
  ]
}
```

</TabItem>

</Tabs>

## 进一步提升效率

你可能希望把耗时的导入类后处理器（例如“amazon-import”后处理器）与生成待处理制品（Artifact）的构建分开独立运行。

在这种情况下，你可以使用 null 构建器，并手动修改后处理链的输入，从而得到想要的行为。下面的示例展示了在 null 构建器中使用“vagrant”后处理器，并手动设置来自第 2 阶段 ovf 构建的制品：

<Tabs groupId="template-format" :tabs="[{label:'HCL2',value:'t0'},{label:'JSON',value:'t1'}]">

<TabItem value="t0">

```hcl
source "null" "step_3" {
  communicator = "none"
}

build {
  sources = ["source.null.step_3"]

  post-processors {
    post-processor "artifice" {
      files = ["output-virtualbox-ovf/virtualbox-example-ovf.ovf", "output-virtualbox-ovf/virtualbox-example-ovf-disk001.vmdk"]
    }
    post-processor "vagrant" {
      provider_override = "virtualbox"
    }
  }
}
```

</TabItem>

<TabItem value="t1">

```json
{
  "builders": [
    {
      "type": "null",
      "communicator": "none"
    }
  ],
  "post-processors": [
    [
      {
        "type": "artifice",
        "files": [
          "output-virtualbox-ovf/virtualbox-example-ovf.ovf",
          "output-virtualbox-ovf/virtualbox-example-ovf-disk001.vmdk"
        ]
      },
      {
        "type": "vagrant",
        "provider_override": "virtualbox"
      }
    ]
  ]
}
```

</TabItem>

</Tabs>

通过使用 null 构建器而不是直接运行 ovf 构建器，我们可以省去 Packer 通常用于启动和销毁虚拟机的全部时间。

## 整合在一起

Packer 模板并不自带用于将它们串联起来的“粘合”机制。我们建议使用你的 CI 系统或封装脚本把这些模板连接成一条链。

## 串联多个相同的构建器以创建“保存点”

如果你想连续多次构建使用同一个构建器，用 json 实现会很繁琐。我们建议你尝试使用 HCL 配置，这样就可以在多个构建中复用同一个源（Source）：

HCL 模板允许你从同一目录下的多个不同文件中获取源和变量，因此下列文件假定位于各自独立的文件夹中：

sources.pkr.hcl

```hcl
// In your sources file, you can create a configuration for a builder that you
// want to reuse between multiple steps in the build. Just leave the source
// and destination images out of this source, and set them specifically in each
// step without having to set all of the other options over and over again.

source "docker" "example" {
  commit = true
  // any other configuration you want for your Docker containers
}
```

build.pkr.hcl

```hcl
build {
  // Make sure to name your builds so that you can selectively run them one at
  // a time.
  name = "step1"

  source "source.docker.example" {
    image = "ubuntu"
  }

  provisioner "shell" {
    inline = ["echo example provisioner"]
  }
  provisioner "shell" {
    inline = ["echo another example provisioner"]
  }
  provisioner "shell" {
    inline = ["echo a third example provisioner"]
  }

  // Make sure that the output from your build can be used in the next build.
  // In this example, we're tagging the Docker image so that the step-2
  // builder can find it without us having to track it down in a manifest.
  post-processor "docker-tag" {
    repository = "ubuntu"
    tag = ["step-1-output"]
  }
}

build {
    name = "step2"

    source "source.docker.example" {
      // This is the tagged artifact from the stage 1 build. You can retrieve
      // this from a manifest file and setting it as a variable on the command
      // line, or by making sure you define and know the output of the build,
      // if it's something you can define like an output name or directory.
      image = "ubuntu:step-1-output"
      // disable the pull if your image tag only exists locally
      pull = false
    }

    provisioner "shell" {
      inline = ["echo another provision!"]
    }
}
```

pipeline.sh

```sh
#!/bin/bash
set -e # abort if there is an issue with any build
packer build -only='step1.docker.example' .
packer build -only='step2.docker.example' .
```

要运行该流水线，请调用 pipeline.sh。你可以创建任意数量的构建步骤。每个步骤可以各自放在一个文件中，也可以像上面的示例那样把多个步骤放在同一个文件里。
