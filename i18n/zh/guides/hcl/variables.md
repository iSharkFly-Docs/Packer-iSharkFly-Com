---
title: 输入变量与局部变量指南
description: |-
  本页介绍如何使用输入变量和局部变量对配置进行参数化。
---

# 输入变量与局部变量

::: info
**注意：** Packer **1.5.0** 版本以 beta 功能的形式引入了对 HCL2 模板的支持。自 **1.7.0** 版本起，HCL2 支持不再是 beta，并且是编写 Packer 配置的首选方式。
:::

本页介绍如何使用输入变量（Input Variable）和局部变量（Local）对配置进行参数化。输入变量定义之后，可以通过默认值、环境变量、特殊的变量文件以及命令行参数来设置。局部变量可以由输入变量和其他局部变量组合而成。

## 定义变量与局部变量

在旧版 JSON Packer 模板中，任何未在 JSON 模板的 "variables" 节中预先定义的变量，都可以直接通过命令行或 `var-file` 传入；如果某个变量从未定义，它通常会被插值为空字符串。

_在 HCL2 Packer 模板中，我们必须始终在与 "variables" 节对应的 HCL 块中预先定义变量。_

JSON 与 HCL Packer 模板的另一个区别是：在 JSON Packer 模板中，"variables" 节（如果使用）始终与构建和构建器位于同一个 .json 文件中；而在 HCL 中，它可以根据需要单独存放在自己的文件中。

为了演示，让我们创建一个名为 `variables.pkr.hcl` 的文件，内容如下。

::: info
**注意**：该文件可以任意命名，因为 Packer 会加载目录中所有以 `.pkr.hcl` 结尾的文件。如果您将配置拆分到多个文件中，请使用 `packer build <command line flags> <source directory>` 来启动构建。
:::

```hcl
//  variables.pkr.hcl

// For those variables that you don't provide a default for, you must
// set them from the command line, a var-file, or the environment.

variable "weekday" {}

variable "sudo_password" {
  type =  string
  default = "mypassword"
  // Sensitive vars are hidden from output as of Packer v1.6.5
  sensitive = true
}

variable "flavor" {
  type = string
  default = "strawberry"
}

variable "exit_codes" {
  type = list(number)
  default = [0]
}

locals {
  ice_cream_flavor = "${var.flavor}-ice-cream"
  foo             = "bar"
}
```

这在您的 Packer 配置中定义了若干变量，每个变量展示了不同的设置方式。第一个变量 "weekday" 是一个空块 `{}`，既没有类型也没有默认值。

不过，通常最好在变量定义中提供类型，如变量 "flavor"（我们为其指定了 "string" 类型）和变量 "exit_codes"（我们为其指定了 "list(number)" 类型，表示它是一个数字列表/数组）所示。

当变量从命令行或环境变量传入且未设置变量类型时，Packer 会将其视为字符串。但如果它从 var-file 传入，Packer 可以正确解析 HCL，因此它可以是切片或任何受支持的类型。

除了设置类型之外，"flavor" 和 "exit_codes" 变量还提供了默认值。如果您设置了默认值，就不需要在运行时设置该变量。如果存在命令行变量、var-file 或环境变量，Packer 会使用它们提供的值；否则，Packer 会回退到该默认值。

如果您没有设置默认值，并且没有通过命令行、var-file 或环境变量提供缺失的变量，那么在您尝试运行 `build` 时，Packer 会立即失败。`validate`、`inspect` 和 `console` 命令仍可正常工作，但值未知的变量将显示为 `<unknown>`。

这还定义了两个局部变量：`ice_cream_flavor` 和 `foo`。

::: info
**注意**：_不能_在一个变量的定义中引用另一个变量。但_可以_在局部变量的定义中使用局部变量和变量，如 ice_cream_flavor 的定义所示。
:::

## 在配置中使用变量与局部变量

为简单起见，我们将把一个 null 源放在与构建配置相同的文件中。该文件演示了如何使用我们之前定义的变量。

```hcl
// null_example.pkr.hcl

source "null" "example" {
    communicator = "none"
}

build {
  sources = [
    "source.null.example"
  ]
  provisioner "shell-local" {
    // Note that for options that are documented as template engines,
    // we still have to use the Go template engine syntax rather than our
    // specialized HCL2 variable syntax. This example shows a combination of
    // an HCL2 variable and the Go template engines built into the
    // execute_command option
    execute_command  = ["/bin/sh", "-c", "echo ${var.sudo_password}| {{.Vars}} {{.Script}}"]
    environment_vars = ["HELLO_USER=packeruser", "UUID=${build.PackerRunUUID}"]
    inline           = ["echo the Packer run uuid is $UUID"]
  }
  provisioner "shell-local" {
    inline           = ["echo var.flavor is: ${var.flavor}",
                        "echo local.ice_cream_flavor is: ${local.ice_cream_flavor}"]
    valid_exit_codes = var.exit_codes
  }
}
```

如示例所示，您可以通过为变量添加 `var.` 或 `local.` 前缀来直接访问它们。如果想在字符串中嵌入变量，可以使用 `${}` HCL 插值语法。如果您使用的选项是模板引擎，那么对于这些引擎，仍然需要使用 Go 模板引擎语法 `{{ .OPTION }}`。

## 为变量赋值

为变量赋值有多种方式。下面同时也是选择变量值的顺序，即变量被考虑时的优先级从高到低的顺序。因此，先定义的先使用。

#### 命令行标志

您可以直接在命令行中使用 `-var` 标志设置变量：

```shellsession
$ packer build \
  -var "weekday=Sunday" \
  -var "flavor=chocolate" \
  -var "sudo_password=hunter42" .
```

同样，以这种方式设置变量不会保存它们，在执行命令时需要重复输入。

如果您计划通过命令行为变量赋值，我们强烈建议您至少设置一个默认类型，而不是使用空块；这有助于 HCL 解析器理解所设置的内容。否则，它会将您所有的命令行变量都解释为字符串。

#### 通过文件

要持久保存变量值，请创建一个文件并在其中为变量赋值。变量定义文件使用与 Packer 语言文件相同的基本语法，但仅包含变量名赋值。

```hcl
sudo_password = "partyparrot"
weekday       = "Sunday"
```

在变量定义文件中赋值时，请确保为字符串值加上引号，将列表值包在方括号 `[...]` 中，并将映射包在花括号 `{...}` 中。

假设有一个名为 `variables.pkrvars.hcl` 的文件，可以使用 `-var-file` 命令行标志指示 Packer 使用该变量定义文件。

```shellsession
$ packer build -var-file="variables.pkrvars.hcl" .
```

Packer 会自动加载任何名称匹配 `*.auto.pkrvars.hcl` 的变量文件，无需通过命令行传递该文件。如果我们把上面的变量定义文件从 `variables.pkrvars.hcl` 重命名为 `variables.auto.pkrvars.hcl`，那么只需调用以下命令即可运行构建

```shellsession
$ packer build .
```

您可以根据需要提供任意多个 -var-file 标志：

```shellsession
$ packer build \
  -var-file="secret.pkrvars.hcl" \
  -var-file="production.pkrvars.hcl" .
```

这些文件也可以是 JSON：

variables.json:

```json
{
  "weekday": "sunday",
  "flavor": "mint"
}
```

```shellsession
$ packer build -var-file=variables.json
```

我们不建议将敏感信息保存到版本控制中，但您可以创建一个本地的机密变量文件，并使用 `-var-file` 加载它。

您可以在单个命令中使用多个 `-var-file` 参数，其中一些文件纳入版本控制，另一些则不纳入。例如：

```shellsession
$ packer build \
  -var-file="secret.pkrvars.hcl" \
  -var-file="production.pkrvars.hcl" .
```

#### 通过环境变量

Packer 会读取形如 `PKR_VAR_name` 的环境变量来查找变量的值。例如，可以通过设置 `PKR_VAR_access_key` 变量来设置 `access_key` 变量。

```shellsession
$ export PKR_VAR_weekday=Monday
$ packer build .
```

#### 变量默认值

如果没有通过上述任何方法为变量赋值，并且该变量的声明中有 `default` 键，则会使用该值作为变量的值。

如果您所有的变量都有默认值，那么可以使用以下命令调用 packer build：

```shellsession
$ packer build .
```

您可以使用上面的变量示例文件来自行验证：注释掉或删除 "weekday" 变量声明即可，因为它在示例构建中实际上并未使用。

如果您的变量定义与源和构建存放在同一个文件中，可以针对该特定文件调用构建：

```shellsession
$ packer build self_contained_example.pkr.hcl
```

#### 未指定的值会导致失败

如果您调用 `packer build` 时有任何变量已定义但未设置，Packer 将报错。

## 变量类型参考

### 列表

列表可以显式或隐式定义

```hcl
# implicitly by using brackets [...]
variable "cidrs" { default = [] }

# explicitly
variable "cidrs" { type = list }
```

您可以在 `variables.pkrvars.hcl` 文件中指定列表：

```hcl
cidrs = [ "10.0.0.0/16", "10.1.0.0/16" ]
```

### 映射

映射（Map）是创建查找表式变量的一种方式。通过示例最能说明这一点。让我们把 AMI 提取到一个映射中，并同时添加对 `us-west-2` 区域的支持：

```hcl
variable "amis" {
  type = map(string)
  default = {
    "us-east-1" = "ami-b374d5a5"
    "us-west-2" = "ami-4b32be2b"
  }
}
```

变量可以显式指定 `map` 类型，也可以通过指定一个映射类型的默认值来隐式声明为映射。上面的示例同时演示了这两种方式。

然后我们可以像下面这样在映射中使用 `lookup`：

```hcl
source "amazon-ebs" "example" {
  source_ami    = "${lookup(var.amis, var.region)}"
  instance_type = "t2.micro"
}
```

这引入了一种新的插值类型：函数调用。`lookup` 函数会在映射中针对某个键执行动态查找。这里的键是 `var.region`，表示以 region 变量的值作为键。

您也可以直接使用 `${var.amis["us-east-1"]}` 对映射进行静态查找。

## 为映射赋值

我们在上面设置了默认值，但映射也可以通过 `-var` 和 `-var-file` 的值来设置。例如：

```shellsession
$ packer build -var 'amis={ us-east-1 = "foo", us-west-2 = "bar" }'
# ...
```

下面是一个从文件中设置映射键的示例。从以下变量定义开始：

```hcl
variable "region" {}
variable "amis" {
  type = map
}
```

您可以在 `variables.pkrvars.hcl` 文件中指定键：

```hcl
amis = {
  "us-east-1" = "ami-abc123"
  "us-west-2" = "ami-def456"
}
```

并通过 `lookup()` 访问它们：

```hcl
output "ami" {
  value = "${lookup(var.amis, var.region)}"
}
```

像这样：

```shellsession
$ packer build -var region=us-west-2
```
