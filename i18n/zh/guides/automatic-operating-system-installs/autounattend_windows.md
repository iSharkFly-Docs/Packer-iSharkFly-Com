---
title: Windows 无人值守安装
description: |-
  了解如何使用 autounattend 文件自动回答安装过程中的问题，并让 Packer 能够连接到你的 Windows 实例。
---

# Windows 无人值守安装

Windows 无人值守安装通过「应答文件（Answer File）」或「Unattend 文件」完成。

这些文件通常命名为 "autounattend.xml"。它们并不是 Packer 专有的工具，只是 Packer 会用到它们。

如果按照本指南操作后，应答文件仍然无法正常工作，建议阅读官方的[应答文件](https://docs.microsoft.com/en-us/windows-hardware/manufacture/desktop/update-windows-settings-and-scripts-create-your-own-answer-file-sxs)文档。

本指南希望能帮助你入门，但不能替代官方文档。

## 何时使用应答文件

如果你在 Packer 构建（Build）中通过挂载的 iso 安装 Windows 操作系统，就需要使用应答文件。例如，使用 [vmware-iso](https://developer.hashicorp.com/packer/plugins/builders/vmware/iso)、[virtualbox-iso](https://developer.hashicorp.com/packer/plugins/builders/virtualbox/iso) 或 [hyperv-iso](https://developer.hashicorp.com/packer/plugins/builders/hyperv/iso) 构建器（Builder）从零开始构建镜像（Image）时。

如果你不需要安装操作系统，就无需提供应答文件。如果你使用的是云上的预构建镜像，也不必担心应答文件。

## 如何制作应答文件

你可以从已知仓库中的示例应答文件开始（参见下方的示例链接），也可以在 Windows 机器上通过应答文件向导生成：选择“新建文件 > 新建应答文件”。应答文件中可设置的全部选项列表见[此处](https://docs.microsoft.com/en-us/windows-hardware/customize/desktop/unattend/components-b-unattend)。

## 应答文件放在哪里

Windows 会自动在已挂载的驱动器上查找 autounattend.xml 文件。许多用户使用 `floppy_files` 选项或额外挂载的 iso，为 iso 构建器提供应答文件。

你也可以在 `boot_command` 中运行 Windows 安装程序（setup.exe）时，通过 /unattend: 选项指定要使用的 unattend 文件。

## Packer 需要应答文件做什么？

Packer 需要应答文件处理 Windows 安装过程中通常需要交互式回答的所有问题。

如果你想使用配置器（Provisioner），应答文件还必须包含一个脚本，用于设置 SSH 或 WinRM，以便 Packer 连接到实例。

最后，如果由应答文件处理或禁用 Windows 更新，而不是尝试用 Packer 配置器来运行更新，构建会顺利得多。这是因为 winrm 通信器（Communicator）无法很好地处理 Windows 更新自动重启造成的连接中断，这些中断可能导致构建失败。

## 示例

由 Chef 维护的 bento box 是 Windows 构建的优秀示例：它在无人值守安装过程中设置 openssh，使 Packer 能够通过 SSH 通信器连接。适用于各个现代 Windows 版本的可用应答文件见[此处](https://github.com/chef/bento/tree/master/packer_templates/win_answer_files)。

Stefan Scherer 的 [packer-windows 仓库](https://github.com/StefanScherer/packer-windows)是另一个优秀的 Windows 构建示例，它在无人值守安装过程中设置 WinRM，使 Packer 能够通过 `winrm` 通信器连接：

```json
{
  "type": "virtualbox-iso",
  "guest_os_type": "Windows2008_64",
  "iso_url": "https://download.microsoft.com/download/7/5/E/75EC4E54-5B02-42D6-8879-D8D3A25FBEF7/7601.17514.101119-1850_x64fre_server_eval_en-us-GRMSXEVAL_EN_DVD.iso",
  "iso_checksum": "sha256:30832AD76CCFA4CE48CCB936EDEFE02079D42FB1DA32201BF9E3A880C8ED6312",
  "shutdown_command": "shutdown /s /t 10 /f /d p:4:1 /c Packer_Provisioning_Shutdown",
  "guest_additions_mode": "attach",
  "floppy_files": ["./scripts/Autounattend.xml", "./scripts/openssh.ps1"],
  "communicator": "winrm",
  "winrm_username": "vagrant",
  "winrm_password": "vagrant"
}
```
