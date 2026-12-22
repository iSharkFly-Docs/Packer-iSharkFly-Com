---
title: 在 TeamCity 中使用 Packer 构建 VirtualBox 镜像
description: >-
  使用 Packer 在 TeamCity 中构建 VirtualBox 镜像。了解如何配置裸机服务器、安装依赖，以及在 TeamCity 中创建并运行构建。
---

# 在 TeamCity 中使用 Packer 构建 VirtualBox 镜像

本指南介绍如何在新的 TeamCity Agent 上使用 Packer 构建 VirtualBox 镜像（Image）。开始之前，你需要能够访问一台 TeamCity Server。

Packer 的 VirtualBox 构建器（Builder）需要访问 VirtualBox。云实例并不普遍支持虚拟化，因此我们建议在裸机服务器或支持嵌套虚拟化的云实例（例如 Azure 或 GCP）上运行这些构建。[VMware](https://developer.hashicorp.com/packer/plugins/builders/vmware) 和 [QEMU](https://developer.hashicorp.com/packer/plugins/builders/qemu) 构建器同样如此。

我们将使用 Chef 的 [Bento boxes](https://github.com/chef/bento) 在 VirtualBox 上配置一个 Ubuntu 镜像。本示例直接使用该仓库，你也可以 fork 它，效果相同。

## 1. 配置裸机服务器

本示例将在 [Packet](https://www.packet.net/) 的裸机实例上运行。如果你是 Packet 的新用户，Packet 团队为 HashiCorp 提供了优惠码 `hashi25`，可用于抵扣 `$25` 来试用本指南；如果你决定预留长期服务器，还可享受最高 30&#x25; 的折扣（详情请发送邮件至 help@packet.net）。测试时可以使用 `baremetal_0` 服务器类型，但日常使用时，`baremetal_1` 实例可能是更好的选择。

你也可以使用 Terraform 中的 [Packet Provider](https://registry.terraform.io/providers/packethost/packet/latest/docs) 来创建项目和实例。

```hcl
provider "packet" { }

resource "packet_project" "teamcity_agents" {
  name = "TeamCity"
}

resource "packet_device" "agent" {
  hostname         = "teamcity-agent"
  plan             = "baremetal_0"
  facility         = "ams1"
  operating_system = "ubuntu_16_04"
  billing_cycle    = "hourly"
  project_id       = "${packet_project.teamcity_project.id}"
}
```

## 2. 安装 VirtualBox 和 TeamCity 依赖

新实例上必须安装 VirtualBox，并且 TeamCity 在安装前需要 JDK。本指南使用 Ubuntu 作为 Linux 发行版，如果你使用其他发行版，可能需要调整这些命令。

**安装 TeamCity 依赖**

```shellsession
$ apt-get upgrade
$ apt-get install -y zip linux-headers-generic linux-headers-4.13.0-16-generic build-essential openjdk-8-jdk
```

**安装 VirtualBox**

```shellsession
$ curl -OL "https://download.virtualbox.org/virtualbox/5.2.2/virtualbox-5.2_5.2.2-119230~Ubuntu~xenial_amd64.deb"
$ dpkg -i virtualbox-5.2_5.2.2-119230~Ubuntu~xenial_amd64.deb
```

你也可以在 Terraform 配置中使用 [`remote-exec` 配置器](https://developer.hashicorp.com/terraform/docs/provisioners/remote-exec)，在创建新实例时自动运行这些命令。

## 3. 安装 Packer

TeamCity Agent 机器同样需要安装 Packer。你可以在 [Packer 下载](https://developer.hashicorp.com/packer/downloads)页面找到最新的下载链接。

```shellsession
$ curl -OL "https://releases.hashicorp.com/packer/1.1.2/packer_1.1.2_linux_amd64.zip"
$ unzip ./packer_1.1.2_linux_amd64.zip
```

Packer 安装在 `/root/packer` 路径下，后续步骤会用到该路径。如果安装在其他位置，请记下对应路径。

## 4. 安装 TeamCity Agent

本指南假设你已经有一个正在运行的 TeamCity Server 实例。可以通过[下载 zip 文件并手动安装](https://confluence.jetbrains.com/display/TCD10//Setting+up+and+Running+Additional+Build+Agents#SettingupandRunningAdditionalBuildAgents-InstallingAdditionalBuildAgents)，或使用 [Agent Push](https://confluence.jetbrains.com/display/TCD10//Setting+up+and+Running+Additional+Build+Agents#SettingupandRunningAdditionalBuildAgents-InstallingviaAgentPush) 来安装新的 TeamCity Agent。安装完成后，它应当作为新的 Agent 出现在 TeamCity 中。

为负责 VirtualBox Packer 构建的 Agent 创建一个新的 Agent Pool，并将新的 Agent 分配到其中。

## 5. 在 TeamCity 中创建新的构建

在 TeamCity Server 中创建一个新的构建。为了使用上游的 Bento 仓库，我们选择 _From a repository URL_，并在 **Repository URL** 中输入 `https://github.com/chef/bento.git`。

![TeamCity 截图：新建构建](/img/guides/teamcity_create_project_from_url-1.png)

点击 **Proceed**。

![TeamCity 截图：新建构建](/img/guides/teamcity_create_project_from_url-2.png)

再次点击 **Proceed**。

我们不使用 _Auto-detected Build Steps_，而是点击 _configure build steps manually_。_runner type_ 选择 **Command Line**，并输入下列值。请务必点击 _Show advanced options_，因为我们需要设置工作目录。

![TeamCity 截图：构建步骤](/img/guides/teamcity_build_configuration.png)

这将使用 Packer 的 `build` 命令构建 `ubuntu/ubuntu-16.04-amd64.json` 中定义的镜像。这里假设你使用的 VCS 仓库是 [Chef/Bento](https://github.com/chef/bento) 的 fork。Packer 构建 VirtualBox 虚拟机时默认会启动显示控制台的 GUI。由于这将在 CI/CD 中运行，请使用 [`headless` 变量](https://developer.hashicorp.com/packer/plugins/builders/virtualbox/iso#headless)指示 Packer 在没有控制台的情况下启动虚拟机。Packer 可以构建多种镜像类型，因此 [`-only=virtualbox-iso` 选项](/docs/commands/build#only-foo-bar-baz)用于指示 Packer 只运行名称为 `virtualbox-iso` 的构建。

## 6. 在 TeamCity 中运行构建

整个配置已经为新的构建准备就绪。在 TeamCity 中点击“Run”开始一次新的运行。

新的运行会被触发，并构建出 VirtualBox 镜像。

![TeamCity 截图：构建日志](/img/guides/teamcity_build_log.png)

完成后，构建状态将更新为已完成且成功。

![TeamCity 截图：构建日志（已完成）](/img/guides/teamcity_build_log_complete.png)
