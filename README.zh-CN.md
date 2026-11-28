English: [README.md](README.md)

# Muse VM：Nix + Tailscale SSH

为 Muse VM 加上它自带没有的三样东西：

1. **Nix 包管理器**，安装后能经受 VM 重启和更换，让你使用完整的
   nixpkgs，而不是 Muse VM 里有限的 apt 软件包。
2. **支持 SSH 的完整 Tailscale**：VM 自带的 Tailscale 是一个精简
   客户端，不能接受入站连接。这里安装完整的上游 `tailscaled`，让
   同一 tailnet 上的其他设备可以 SSH 登录这台 VM。VM 以标签身份
   加入，一份必需的 ACL 策略让它"只进不出"：你的设备能访问它，它
   访问不了 tailnet 上的任何东西。
3. **OpenAI 兼容的 API 端点**（可选）：API Bridge 模块把这台 VM
   上的 Muse agent 以 OpenAI 兼容的 chat completions API 形式在
   tailnet 上提供出来，让你其他设备上的程序和 agent 可以向它发请
   求。安装过程中 agent 会问你要不要配置它，以及它接受哪个 API
   密钥（默认 `888888`）。

## 快速开始

[QUICKSTART.zh-CN.md](QUICKSTART.zh-CN.md) 是给执行安装的人看的简短分步说明：
Tailscale 策略、setup prompt、检查方法，以及 API Bridge 的用法。
概要如下：

安装由 Muse agent 完成，不需要手动操作：

1. 复制 [SYSTEM_PROMPT.md](SYSTEM_PROMPT.md) 里的 prompt 块，在聊
   天中发给 Muse。块里没有需要修改的内容。
2. Muse 克隆本仓库，按 [INSTALL.md](INSTALL.md) 执行。
3. 过程会在五个地方停下来等你操作：
   - **主机名。** Muse 会提议一个 VM 在你的 tailnet 上使用的名字
     （`muse-vm`，或这台 VM 上一次安装时保存的名字）。保留它或换
     一个，然后确认。装多台时每台用不同的名字。Muse 会把名字保存
     在 VM 上，恢复时沿用它。
   - **权限设置。** 在 Muse 网页版或 Mac 应用中（iPhone 和 Android
     应用没有这个页面），进入 Settings > Permissions > Manage
     permissions > Direct network protocols，把 **Other TCP
     connections** 和 **External DNS lookups** 从 Deny 改成 Ask。
     其余协议行本安装不需要。
   - **ACL 策略。** 在 Tailscale 管理后台保存下文"安全"一节描述
     的"只进不出"策略，然后告诉 Muse 已保存。这一步在登录之前：
     VM 加入时使用的标签由这份策略定义。tailnet 里已经有这份策略
     （之前装过 VM）的，这一步什么都不用做。
   - **批准 Tailscale 登录。** 打开 Muse 给出的登录链接，在浏览器
     里批准这台 VM。
   - **批准连接提示。** 第一次启动时，Tailscale 会连接它在全球各
     地的中继服务器，选出最快的一个。每个新地址都会弹出一个批准提
     示。提示的数量有限，全部批准后就不再出现。只保留离你近的中继
     区域，提示会更少（见 [QUICKSTART.zh-CN.md](QUICKSTART.zh-CN.md)
     的"减少连接提示"一节）。
4. 核心安装通过检查后，Muse 会问你是否还要配置可选的 OpenAI 兼容
   API bridge（INSTALL.md 第 11 节），你同意就会帮你装好。

安装完成后会自我维护：重启和更换 VM 都会自动恢复。

## 工作原理

### Nix

Muse VM 在重启之间只保留 home 目录，其他文件系统都会被清空。所以
Nix store 放在 home 目录里的一个磁盘镜像上，由一个包装脚本按需
bind-mount 到位。这个平台会给文件打上一个不可删除的标记，标准 Nix
遇到它会拒绝处理；一项配置（`ignored-acls`）解决了这个问题。

### 启动恢复

这个环境里没有可用于自定义服务的 systemd。取而代之的是一个运行时
hook，每 5 秒检查一次一个标记文件，这个文件只有在启动设置成功后
才存在。发现标记缺失的第一次检查会运行一条 Nix 命令，触发包装脚
本的自我修复步骤。恢复是幂等的：每一步在重建之前都会先检查自己负
责的部分是否已经就位，所以部分失败只会在下一次检查时重试，多次启
动最终收敛到同一个状态。

同一个检查在两次重启之间还充当看门狗：如果 Tailscale 守护进程或
API Bridge 服务器已启用但进程不在了，它会再次运行恢复，把进程重新
拉起来。连续三次恢复失败后，Muse 会在主聊天中被唤醒一次，运行健
康检查并告诉你哪里出了问题。

### Tailscale

平台自带的 Tailscale 是一个精简客户端，不能接受入站连接。本安装
从 Nix 安装完整的上游 `tailscaled`，并以 userspace-networking 模
式运行，因为 VM 的网关不放行 UDP，经 HTTPS 中继是可用的数据通道。
守护进程的状态保存在 home 目录里，所以节点在重启后仍保持注册，不
需要重新登录。

userspace 模式不会建网卡，所以 VM 上的程序只能经由 `tailscaled`
连到 tailnet 上的其他设备：HTTP 和其他 TCP 走它的本地代理，`ssh`
则由一项 SSH 设置把连往 tailnet 主机的连接交给它。能连到哪里，仍
由 Tailscale 策略决定。

## 仓库结构

| File | Description |
|---|---|
| `README.md` | This document, in English |
| `README.zh-CN.md` | This document, in Chinese |
| `QUICKSTART.md` | Short step-by-step for the user: Tailscale policy, setup, checks, using the API Bridge |
| `QUICKSTART.zh-CN.md` | The same step-by-step, in Chinese |
| `SYSTEM_PROMPT.md` | Copy/paste prompt for delegating the installation to Muse |
| `INSTALL.md` | Step-by-step installation guide followed by Muse |
| `files/bin/nixwrap` | Wrapper invoked by every `nix`/`tailscale` command |
| `files/bin/xattr-retry.c` | Source of the xattr-retry preload shim (CI publishes the built .so as a release asset) |
| `files/nix/setup-nix.sh` | Full Nix install/reinstall script |
| `files/nix/ignored-acls.txt` | Single source for the `ignored-acls` list in nix.conf |
| `files/scripts/install-files.sh` | Phase B installer (records the install manifest; `--check` reports drift) |
| `files/scripts/doctor.sh` | Layer-by-layer health check (§9) |
| `files/hooks/nix-boot-trigger.sh` | Boot recovery and service watchdog poll script |
| `files/hooks/nix-boot-trigger.json` | Hook registration parameters |
| `files/scripts/bootstrap-tailscale.sh` | Idempotent `tailscaled` starter |
| `files/ssh/tailnet.conf` | SSH settings that send `ssh` to tailnet hosts through `tailscaled` |
| `files/tailscale/policy.jsonc` | Tailscale ACL policy for the admin console |
| `files/api-bridge/` | Optional module: OpenAI-compatible bridge package (server, respond tool, derivation) |
| `files/scripts/bootstrap-api-bridge.sh` | Idempotent starter for the bridge server |
| `files/hooks/api-bridge.sh` | Poll script for the bridge job hook |

## 可选模块：API Bridge

仓库里还有一个可选模块，把 VM 上的 Muse agent 作为 OpenAI 兼容的
HTTP 端点在 tailnet 上提供出来（`files/api-bridge/`，用 Nix 打
包），供想把自己的程序或 agent 通过 Tailscale 接到 Muse 的用户使
用。它需要主动选择安装，与基础安装互不依赖；安装和使用见
`INSTALL.md` 第 11 节。

bridge 的 API 密钥和这台 VM 上 agent 的聊天权限一样强。每个请求都
是一次完整的 agent 回合：agent 会照请求里的指令做事，聊天里能用的
一切它都能用，包括在 VM 上运行命令。客户端程序从别处转来的文字
（网页、文档、邮件）也会作为请求的一部分到达 agent，所以藏在这些
文字里的指令可能被执行。默认密钥 `888888` 是公开的：Tailscale
策略允许访问 VM 8080 端口的任何设备都能用它。如果你在意这一点，
安装时选一个你自己的密钥；给某台设备单独一个密钥，可以区分它或单
独停用它。并且慎重选择把哪些程序接到 bridge 上。下文的"只进不出"策略，保证了
agent 无论被告知什么，都碰不到你的其他设备。

## 安全

VM 以 `tag:muse` 加入 tailnet，而不是以账号所有者的身份：你批准
它的登录，之后它的身份就是这个标签，能做什么由下面的策略决定。
Tailscale 节点密钥保存在 `~/.local/state/tailscale/`；要永久收回
VM 的访问权，在 Tailscale 管理后台删除这个节点，或者删除这个状态
目录。

### 必需：应用"只进不出"的 ACL 策略

这份策略让 VM 只能被访问：`tag:muse` 不是任何规则的来源，所以 VM
在 tailnet 上什么连接都发起不了；而所有者的设备可以通过两个端口访
问它，22 用于 SSH，8080 用于 API Bridge，并且所有者的设备之间仍
可在任何端口互相访问。这由 Tailscale 在 VM 之外强制执行，VM 上运
行的任何东西都解除不了。策略里带有测试，以后的修改如果破坏了其中
任何一点，Tailscale 会拒绝保存。

策略要在 VM 加入之前保存，因为 VM 加入时使用
`--advertise-tags=tag:muse`，而 Tailscale 会拒绝策略里没有定义
的标签。不带标签加入的 VM 会成为普通的 tailnet 成员，拥有账号所
有者的全部访问权限；本安装永远不会这样做，健康检查（`doctor.sh`）
也会判定不带标签的节点为失败。

多台 VM 使用同一个标签，各自使用不同的主机名。策略只需要写一次：
它覆盖所有 `tag:muse` 设备，这些设备之间也无法互相访问。

应用策略时，用户在 Tailscale 管理后台的 **Access Controls**（策
略编辑器）中操作。走哪条路取决于现有策略的状态。完整的示例策略是
[files/tailscale/policy.jsonc](files/tailscale/policy.jsonc)，
使用 Tailscale 的 `grants` 写法。

**如果 tailnet 里只有你自己的设备、没有任何带标签的设备，并且策
略里没有你自己写的规则**，就用那个文件的内容整体替换策略。然后把
它 `tests` 一节里的 `your-own-login@example.com` 换成你自己的
Tailscale 登录名，两处都要换。

**否则，就合并。** 合并会添加一些条目，并改动一处：来源为 `"*"`
的规则。策略里可以有 `acls` 一节、`grants` 一节，或两者都有；
Tailscale 接受两者写在同一个文件里。步骤如下，内容都取自示例文件：

1. 在 `tagOwners` 中添加条目
   `"tag:muse": ["autogroup:member"]`。
2. 确保 `acls` 和 `grants` 里没有任何规则以 `"*"` 为来源。
   Tailscale 的默认策略就是这样一条规则，写在 `acls` 里：
   `"src": ["*"]` 到 `"dst": ["*:*"]`。`*` 指所有设备，包括带
   标签的设备，所以只要它还在，带标签的 VM 依然能访问 tailnet 上
   的一切。把每个这样的 `"*"` 来源改成 `"autogroup:member"`。你
   自己的设备保留原有的访问权限；其他带标签的设备则不会，见下面的
   警告。
3. 把下面这个条目加到 `grants` 数组里，策略里没有这个数组就新建：

   ```jsonc
   {
       "src": ["autogroup:member"],
       "dst": ["tag:muse"],
       "ip":  ["tcp:22", "tcp:8080"],
   },
   ```

   它让你的设备可以访问 VM 的 SSH 和 API Bridge，除此之外什么都
   不开。不用 bridge 的话，只写 `"tcp:22"` 就够了。
4. 把下面这个条目加到 `ssh` 数组里：

   ```jsonc
   {
       "action": "accept",
       "src":    ["autogroup:member"],
       "dst":    ["tag:muse"],
       "users":  ["autogroup:nonroot", "root"],
   },
   ```

   示例文件里的第二条 SSH 规则（`autogroup:self` 的 check 规则）
   默认策略里本来就有，缺了才需要加。
5. 把示例文件 `tests` 数组里的两个条目加到策略的 `tests` 里（没
   有就新建这个数组），并把 `your-own-login@example.com` 换成你
   自己的 Tailscale 登录名。不要省略这些测试：它们证明 VM 什么都
   访问不了，也防止以后的修改把这一点改掉。

两条路都必须满足的一点，也是这份策略的全部机制：`tag:muse` 不是
任何规则的来源。

无论走哪条路，最后都要：

1. 保存。Tailscale 在保存时运行策略里的 `tests`，有任何一项不通过
   就拒绝保存。如果拒绝信息里提到 `tag:muse`，说明还有规则放它出
   去，通常是合并第 2 步里漏改的 `"*"` 来源。
2. 告诉 Muse 策略已保存。Muse 随后用 `--advertise-tags=tag:muse`
   让 VM 加入，你批准它的登录链接。

警告，两条路都适用：除 Muse VM 之外的带标签设备（比如一台服务
器），在示例策略里既不是任何规则的目标，也不是任何规则的来源，所
以整体替换策略后，或者做完合并第 2 步后，它会被切断。给每个这样的
标签单独写 grants：一条以你的设备为来源、以该标签为目标；另一条以
该标签为来源，指向它需要访问的地方。不要把 `tag:muse` 加为来源。

## 要求

- 一台 Muse VM（即 [INSTALL.md](INSTALL.md) 中"The machine"一节描述的环境）
- 一个 Tailscale 账号（免费版就够用）
- 几分钟时间，完成"快速开始"中列出的手动步骤
