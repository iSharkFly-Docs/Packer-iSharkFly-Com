---
title: Debian/Ubuntu 无人值守安装
description: |-
  了解如何使用 preseed 文件自动回答安装过程中的问题，并让 Packer 能够连接到你的 Debian 实例。
---

# Debian 无人值守安装

Debian/Ubuntu 无人值守安装通过 "preseed" 文件完成。

这些文件通常命名为 "preseed.cfg"。它们并不是 Packer 专有的工具，只是 Packer 会用到它们。

如果按照本指南操作后，preseed 文件仍然无法正常工作，建议阅读官方的 [preseed 文件](https://wiki.debian.org/DebianInstaller/Preseed)文档。

本指南希望能帮助你入门，但不能替代官方文档。

## 何时使用 Preseed 文件

如果你在 Packer 构建（Build）中通过挂载的 iso 安装操作系统，就需要使用 preseed 文件。例如，使用 [vmware-iso](https://developer.hashicorp.com/packer/plugins/builders/vmware/iso)、[virtualbox-iso](https://developer.hashicorp.com/packer/plugins/builders/virtualbox/iso) 或 [hyperv-iso](https://developer.hashicorp.com/packer/plugins/builders/hyperv/iso) 构建器（Builder）从零开始构建镜像（Image）时。

如果你不需要安装操作系统，就无需提供 preseed 文件。如果你使用的是云上的预构建镜像，也不必担心 preseed 文件。

## 如何制作 Preseed 文件

你可以从已知仓库中的示例 preseed 文件开始（参见下方的示例链接），也可以从官方的[示例 preseed](https://www.debian.org/releases/stable/example-preseed.txt) 开始，并根据需要注释或取消注释相应选项。

## Preseed 文件放在哪里

上面提到的 `-iso` 构建器都有 `http_dir` 或 `http_content` 选项。`http_dir` 或 `http_content` 中的任何文件都会通过本地文件服务器提供，供你的虚拟机访问。该目录一个非常常见的用途就是提供 preseed 文件。

然后，你通过 `boot_command` 引用该文件来启动安装。在下面的示例中，`/install/vmlinuz command` 中使用了 `preseed/url` 命令行选项。`{{ .HTTPIP }}` 和 `{{ .HTTPPort }}` 是 Packer 的特殊模板（Template）选项，Packer 会将它们设置为我们所创建的 HTTP 服务器的地址，以便启动命令能够访问它。有关可用的 boot_command 示例，请参阅下面的“示例”部分。有关 boot_command 工作原理的更多信息，请参阅你所用构建器文档中的 boot_command 部分。

## Packer 需要 preseed 文件做什么？

Packer 需要 preseed 文件处理 Debian 安装过程中通常需要交互式回答的所有问题。

如果你想使用配置器（Provisioner），preseed 文件还必须安装 SSH，以便 Packer 连接到实例。

## 示例

下面是一个非常精简的 preseed 文件示例。其中大部分内容复制自上面分享的官方 example-preseed。请注意，我们通过 `d-i pkgsel/include string openssh-server` 安装了 ssh，并配置了用户名，以便 Packer 能够连接。

你需要确保镜像源（mirror）设置针对你所用的 Debian 发行版进行了正确配置。

```shell
# Preseeding only locale sets language, country and locale.
d-i debian-installer/locale string en_US

# Keyboard selection.
d-i console-setup/ask_detect boolean false
d-i keyboard-configuration/xkb-keymap select us

choose-mirror-bin mirror/http/proxy string

### Clock and time zone setup
d-i clock-setup/utc boolean true
d-i time/zone string UTC

# Avoid that last message about the install being complete.
d-i finish-install/reboot_in_progress note

# This is fairly safe to set, it makes grub install automatically to the MBR
# if no other operating system is detected on the machine.
d-i grub-installer/only_debian boolean true

# This one makes grub-installer install to the MBR if it also finds some other
# OS, which is less safe as it might not be able to boot that other OS.
d-i grub-installer/with_other_os boolean true

### Mirror settings
# If you select ftp, the mirror/country string does not need to be set.
d-i mirror/country string manual
d-i mirror/http/directory string /ubuntu/
d-i mirror/http/hostname string archive.ubuntu.com
d-i mirror/http/proxy string

### Partitioning
d-i partman-auto/method string lvm

# This makes partman automatically partition without confirmation.
d-i partman-md/confirm boolean true
d-i partman-partitioning/confirm_write_new_label boolean true
d-i partman/choose_partition select finish
d-i partman/confirm boolean true
d-i partman/confirm_nooverwrite boolean true

### Account setup
d-i passwd/user-fullname string vagrant
d-i passwd/user-uid string 1000
d-i passwd/user-password password vagrant
d-i passwd/user-password-again password vagrant
d-i passwd/username string vagrant

# The installer will warn about weak passwords. If you are sure you know
# what you're doing and want to override it, uncomment this.
d-i user-setup/allow-password-weak boolean true
d-i user-setup/encrypt-home boolean false

### Package selection
tasksel tasksel/first standard
d-i pkgsel/include string openssh-server build-essential
d-i pkgsel/install-language-support boolean false

# disable automatic package updates
d-i pkgsel/update-policy select none
d-i pkgsel/upgrade select full-upgrade
```

下面是使用 vmware-iso 构建器调用此 preseed 的示例。此处假设该文件保存为名为 "http" 的目录中的 preseed.cfg，并且 Packer 是在包含 "http" 目录的目录中运行的。

```hcl
  "builders": [
    {
      "boot_command": [
        "<esc><wait>",
        "<esc><wait>",
        "<enter><wait>",
        "/install/vmlinuz<wait>",
        " initrd=/install/initrd.gz",
        " auto-install/enable=true",
        " debconf/priority=critical",
        " preseed/url=http://{{ .HTTPIP }}:{{ .HTTPPort }}/preseed_2.cfg<wait>",
        " -- <wait>",
        "<enter><wait>"
      ],
      "boot_wait": "10s",
      "guest_os_type": "ubuntu-64",
      "http_directory": "http",
      "iso_checksum": "file:///Users/mmarsh/dev/repro_cases/packer_cache/shasums.txt",
      "iso_url": "http://old-releases.ubuntu.com/releases/14.04.1/ubuntu-14.04.1-server-amd64.iso",
      "shutdown_command": "echo 'vagrant' | sudo -S shutdown -P now",
      "ssh_password": "vagrant",
      "ssh_username": "vagrant",
      "ssh_wait_timeout": "10000s",
      "tools_upload_flavor": "linux",
      "type": "vmware-iso"
    }
  ],
```

有关 Debian preseed 安装的更多可用示例，可以参考 Chef 维护的 [bento](https://github.com/chef/bento#using-packer) box 的 [preseed](https://github.com/chef/bento/blob/6fe9fa20d1f37e916a7babdee87c89ba38ce54a4/packer_templates/http/debian/preseed.cfg)、Ubuntu 的 [autoinstall 配置](https://github.com/chef/bento/blob/6fe9fa20d1f37e916a7babdee87c89ba38ce54a4/packer_templates/http/ubuntu/user-data)，以及它们的[构建器](https://github.com/chef/bento/blob/6fe9fa20d1f37e916a7babdee87c89ba38ce54a4/packer_templates/pkr-builder.pkr.hcl)。
