English: [QUICKSTART.md](QUICKSTART.md)

# 快速开始

五个步骤，让一台全新的 Muse VM 可以通过 Tailscale 用 SSH 登录。可
选的第六步在 VM 的 agent 前面加一个 OpenAI 兼容的 API。VM 上的工
作由 Muse 完成；下面这些步骤由你来做。

你需要一台能和你聊天的 Muse VM，以及在你要用来连接的电脑上登录好
的 Tailscale。

## 第 1 步：保存 Tailscale 策略

先做这一步。VM 以标签 `tag:muse` 加入你的 tailnet，而 Tailscale
会拒绝策略里没有定义的标签。

1. 在 Tailscale 管理后台打开 **Access controls**。
2. 用下面的策略替换现有策略。
3. 把 `your-own-login@example.com` 换成你的 Tailscale 登录名（出
   现两次）。
4. 保存。

```jsonc
{
	"tagOwners": {
		"tag:muse": ["autogroup:member"],
	},

	"grants": [
		// your computers <-> your computers
		{"src": ["autogroup:member"], "dst": ["autogroup:self"], "ip": ["*"]},
		// your computers -> Muse VMs: SSH and the API Bridge
		{"src": ["autogroup:member"], "dst": ["tag:muse"], "ip": ["tcp:22", "tcp:8080"]},
	],

	"ssh": [
		// your computers -> Muse VMs
		{
			"action": "accept",
			"src":    ["autogroup:member"],
			"dst":    ["tag:muse"],
			"users":  ["autogroup:nonroot", "root"],
		},
		// your computers -> your own computers (Tailscale's default rule)
		{
			"action": "check",
			"src":    ["autogroup:member"],
			"dst":    ["autogroup:self"],
			"users":  ["autogroup:nonroot", "root"],
		},
	],

	"tests": [
		// you can reach the VM
		{
			"src":    "your-own-login@example.com",
			"accept": ["tag:muse:22", "tag:muse:8080"],
		},
		// the VM can reach nothing
		{
			"src":  "tag:muse",
			"deny": ["tag:muse:22", "your-own-login@example.com:22"],
		},
	],
}
```

有了这份策略，你的电脑可以访问 VM，而 VM 访问不了 tailnet 上的任
何东西。每次保存时 Tailscale 都会运行 `tests`，如果策略会放 VM 出
去，就拒绝保存。

上面的策略适用于只有你自己的设备、且都不带标签的 tailnet。如果你
的 tailnet 里有带标签或共享的设备，或者有你自己写的规则，不要整体
替换：按 [README.zh-CN.md](README.zh-CN.md) 中"安全"一节，把
`tag:muse` 相关的部分合并进去。

这一步只做一次。以后的 VM 用同一个标签加入。

## 第 2 步：把 Muse 的两个设置改成 Ask

这个页面只在 Muse 网页版（在电脑浏览器里打开）和 Mac 应用里有。
iPhone 和 Android 应用里没有。

1. 从左侧栏底部的菜单图标打开 Settings。
2. 进入 **Permissions > Manage permissions > Direct network
   protocols**。
3. 把这两行从 **Deny** 改成 **Ask**：
   - **Other TCP connections**
   - **External DNS lookups**

## 第 3 步：把 setup prompt 发给 Muse

1. 打开 [SYSTEM_PROMPT.md](SYSTEM_PROMPT.md)，复制其中的文本块。
2. 在聊天中把整块文字发给 Muse。块里没有需要修改的内容。

## 第 4 步：回答 Muse 四次

Muse 会在四个地方停下来等你：

1. 提议 VM 在你的 tailnet 上使用的主机名，默认是 `muse-vm`。保留
   它或换一个，然后确认。Muse 会把它保存在 VM 上，以后一直使用。
2. 问你策略是否已保存。回答是。
3. 给你一个登录链接。打开它并批准这台 VM。
4. 弹出一批 "wants to connect" 提示。全部批准。提示的数量有限，
   批准完就不再出现。

安装通过检查后，Muse 会告诉你。

## 第 5 步：登录

在你的电脑上运行：

```bash
ssh root@muse-vm
```

如果你在第 4 步选了别的主机名，这里和第 6 步都用它代替
`muse-vm`。如果名字解析不了，运行 `tailscale status`，改用 VM 的
`100.x.y.z` 地址。

## 第 6 步（可选）：把 VM 的 agent 当 API 用

安装完成后，Muse 会问你要不要 API Bridge。回答要，Muse 就会装
好。它一开始只有一个密钥，名为 `initial`。Muse 不会在聊天里显示
它。

下面所有命令都在你自己的电脑上运行。`ssh` 命令在 VM 上执行；
`bridge-key` 前面要加 `HOME=/home/hatch`，因为 SSH 登录后的 home
目录是 `/root`，不是 bridge 的目录。

**1. 确认 bridge 有响应。** 这一步不需要密钥：

```bash
curl http://muse-vm:8080/health
```

输出 `{"status": "ok"}`。

**2. 为这台电脑建一个密钥。** `add` 只显示新密钥一次，要当场复制。
名字用能看出是哪台设备的：

```bash
ssh root@muse-vm HOME=/home/hatch /home/hatch/bridge/bin/bridge-key add laptop
```

**3. 用这个密钥发一次真实请求：**

```bash
export MUSE_KEY='<the key from step 2>'
```

```bash
curl http://muse-vm:8080/v1/chat/completions \
  -H "Authorization: Bearer $MUSE_KEY" \
  -H "Content-Type: application/json" \
  -d '{"model": "muse", "messages": [{"role": "user", "content": "Say hello."}]}'
```

回复需要几秒钟。HTTP 401 表示没带密钥或密钥不对。

**4. 你自己的密钥能用之后，吊销 `initial` 密钥。** 这也会删掉保存
它的 token 文件：

```bash
ssh root@muse-vm HOME=/home/hatch /home/hatch/bridge/bin/bridge-key revoke initial
```

```bash
ssh root@muse-vm HOME=/home/hatch /home/hatch/bridge/bin/bridge-key list
```

其他每台设备，用各自的名字重复第 2 步。要停用某台设备，`revoke`
它的名字。

在任何接受 OpenAI 兼容 API 的程序里，使用这些设置：

| Setting | Value |
|---|---|
| Base URL | `http://muse-vm:8080/v1` |
| API key | the device's own key |
| Model | `muse` |

需要知道的：

- 每个请求都是一次完整的 Muse agent 回合。至少需要几秒钟，请求按
  顺序一个一个处理，每次都消耗你正常的 Muse 用量。
- 密钥和这个 agent 的聊天权限一样强：agent 会照请求里的指令做
  事，可以在 VM 上运行命令。请保管好密钥。
- 在 VM 内部访问它自己的 tailnet 地址会得到空回复。请从你的其他
  设备使用 bridge。
- 限制、密钥管理和升级见 [INSTALL.md](INSTALL.md) 第 11 节。

## 更多 VM

已保存的策略覆盖所有带 `tag:muse` 的 VM，所以第 1 步不用重复。每
台新 VM：

1. 在那台 VM 的 Muse 网页版里，检查第 2 步的两个设置，还是 Deny
   的就改成 Ask。
2. 按第 3 步发送 setup prompt。
3. Muse 提议主机名时，给一个其他 VM 都没用过的，比如
   `muse-vm-2`。Muse 问策略是否已保存时，回答已经保存了。然后像第
   4 步那样批准登录链接和连接提示。
4. 用 `ssh root@muse-vm-2` 登录。

如果装了 API Bridge，每台 VM 都有自己的：自己的 Base URL
（`http://muse-vm-2:8080/v1`）和自己的密钥。一台 VM 的密钥在另一
台上不能用。第 6 步的命令里，把 `muse-vm` 换成那台 VM 的主机名。

在第 1 步的策略下，这些 VM 之间互相访问不了，也访问不了你的任何设
备。如果你的策略允许它们互相访问，一台 VM 要经由 `tailscaled` 才
能连到另一台，不能直接连（[INSTALL.md](INSTALL.md) 第 7 节）：

- **bridge：** 在 VM 上，给第 6 步的 `curl` 命令加上
  `--proxy socks5h://localhost:1055`，并换成另一台 VM 的主机名和
  密钥。
- **SSH：** `ssh root@muse-vm-2` 直接就能用。对于自己运行 SSH 服务
  器、而不用 Tailscale SSH 的主机，把这台 VM 的公钥
  `/home/hatch/.ssh/id_tailnet.pub` 加到那台主机的
  `authorized_keys` 里，它就会接受这台 VM。

## 修改 VM 的主机名

两种方法都可以：

- **在 Tailscale 管理后台：** 在 **Machines** 中，打开 VM 右边的
  菜单，选择 **Edit machine name**，输入新名字，取消勾选
  **Auto-generate from OS hostname**，然后保存。之后把新名字也
  保存到 VM 上，这样重新加入时会用它：

  ```bash
  ssh root@<new-name> "echo <new-name> > /home/hatch/.config/vm-tailscale/hostname"
  ```

- **在 VM 上**，从你自己的电脑运行。这一条命令同时改名并保存新名
  字：

  ```bash
  ssh root@muse-vm "/home/hatch/bin/tailscale set --hostname=<new-name> && echo <new-name> > /home/hatch/.config/vm-tailscale/hostname"
  ```

改名之后，所有地方都用新名字：`ssh root@<new-name>` 和
`http://<new-name>:8080/v1`。bridge 的密钥不变。第一次用新名字
SSH 登录时，会再问一次是否信任 VM 的主机密钥，这是正常的。

## 移除 VM

在 Tailscale 管理后台的 **Machines** 中删除它。它的访问权限立即失
效。

## 出问题时

在 VM 上运行健康检查。它会指出哪一部分不对：

```bash
/home/hatch/scripts/doctor.sh
```

`doctor.sh --fix` 会尝试修复。重建清单见 [INSTALL.md](INSTALL.md)
第 9 节。
