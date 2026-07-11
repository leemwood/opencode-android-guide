# OpenCode on Android (Termux) 指南

在 Android 设备上通过 Termux + glibc 兼容层运行 [OpenCode](https://opencode.ai) 的完整教程。

## 目录

- [为什么需要特殊处理](#为什么需要特殊处理)
- [前置条件](#前置条件)
- [安装](#安装)
- [架构解析](#架构解析)
- [版本更新](#版本更新)
- [进阶配置](#进阶配置)
- [常见问题](#常见问题)
- [参考](#参考)

## 为什么需要特殊处理

OpenCode 的 Linux ARM64 二进制是通过 **Bun** 编译的单文件可执行文件（~175MB），内部嵌入了 Node.js 运行时。它是标准 **glibc** ELF 二进制：

```
$ file opencode.real
ELF 64-bit LSB executable, ARM aarch64,
dynamically linked, interpreter /lib/ld-linux-aarch64.so.1
```

Android 使用 **bionic libc** 而非 glibc，所以直接运行会报：

```
bash: ./opencode: No such file or directory
```

解决方案：通过 Termux 的 **glibc-runner** (`grun`) 兼容层来运行。

## 前置条件

| 组件 | 安装命令 | 说明 |
|------|---------|------|
| Termux | [F-Droid](https://f-droid.org/packages/com.termux/) 或 [GitHub](https://github.com/termux/termux-app/releases) | 不要用 Google Play 版本（已停更） |
| glibc 工具链 | `pkg install glibc-runner glibc glibc-libstdc++` | glibc 兼容运行环境 |
| Node.js | `pkg install nodejs-lts` | 用于 npm 下载和管理 |
| proot (可选) | `pkg install proot` | 部分场景需要 `/tmp` bind mount 修复 |

## 安装

### 方案一：手动安装（推荐，最可控）

#### 1. 下载二进制

OpenCode 的 npm 发布结构是 meta 包 + 平台子包：

- `opencode-ai` — meta 包（4 个文件，7.9KB），`postinstall` 自动拉取对应平台的子包
- `opencode-linux-arm64` — ARM64 Linux 子包（仅含 `bin/opencode` 二进制，~188MB 解压后）

```bash
# 方式 A：直接下载子包 tarball
npm pack opencode-linux-arm64 --pack-destination /tmp/
cd $PREFIX/bin
tar xzf /tmp/opencode-linux-arm64-*.tgz --strip-components=2 package/bin/opencode
mv opencode opencode.real
```

```bash
# 方式 B：通过 npm install 获取（需要 --force 跳过平台检查）
cd /tmp
npm init -y
npm install opencode-linux-arm64 --force
cp node_modules/opencode-linux-arm64/bin/opencode $PREFIX/bin/opencode.real
rm -rf node_modules package.json package-lock.json
```

#### 2. 创建 grun 包装脚本

```bash
cat > $PREFIX/bin/opencode << 'EOF'
#!/data/data/com.termux/files/usr/bin/bash
exec grun $PREFIX/bin/opencode.real "$@"
EOF
chmod +x $PREFIX/bin/opencode
```

#### 3. 验证

```bash
opencode --version
```

#### 4. 安装插件层

OpenCode 在首次运行时会自动创建 `~/.config/opencode/` 并安装插件依赖。你也可以手动准备：

```bash
mkdir -p ~/.config/opencode
cd ~/.config/opencode
echo '{"dependencies":{"@opencode-ai/plugin":"VERSION"}}' > package.json
npm install
```

将 `VERSION` 替换为当前最新版本号。推荐使用 `npm view @opencode-ai/plugin version` 查看最新版。

### 方案二：通过 opencode-ai meta 包安装

```bash
# 安装 meta 包（会触发 postinstall 拉取平台子包）
npm install -g opencode-ai --force

# npm 会在 $PREFIX/bin/ 创建 opencode 链接到 meta 包入口
# 但这个入口是 .exe 后缀的批处理，在 Termux 上不可用
# 需要手动用 grun 包装实际的二进制

cd $PREFIX/bin
# 找到实际二进制位置
REAL_BIN=$(find $PREFIX/lib/node_modules/opencode-ai -name 'opencode' -type f ! -name '*.exe' | head -1)
# 创建 grun 包装
mv opencode opencode.exe.bak 2>/dev/null
cat > opencode << EOF
#!/data/data/com.termux/files/usr/bin/bash
exec grun $REAL_BIN "\$@"
EOF
chmod +x opencode
```

> 注意：方案二依赖 npm 的 optionalDependencies 机制，可能会因为 npm 版本行为差异导致子包未能正确安装。方案一手动下载更可靠。

## 架构解析

### 调用链

```
用户输入: opencode
  |
  v
$PREFIX/bin/opencode  (bash 包装脚本)
  |  exec grun $PREFIX/bin/opencode.real "$@"
  v
glibc-runner (grun)
  |  提供 glibc 运行时环境:
  |    /lib/ld-linux-aarch64.so.1
  |    libc.so.6, libpthread.so.0, libdl.so.2, libm.so.6
  v
$PREFIX/bin/opencode.real  (Bun 编译的 ~175MB ELF)
  |  内嵌 Node.js 运行时
  |  加载 TypeScript → JS 编译的 OpenCode 核心
  v
~/.config/opencode/node_modules/@opencode-ai/plugin/
  |  插件层: agent 逻辑、tool 定义、TUI 组件
  |  依赖: @opencode-ai/sdk + @ai-sdk/provider + effect + zod
  v
用户开始交互
```

### 文件布局总览

```
~/
├── .config/opencode/
│   ├── opencode.jsonc          # 用户配置（模型、provider、权限）
│   ├── package.json            # npm 依赖声明（锁定 @opencode-ai/plugin 版本）
│   ├── package-lock.json
│   ├── .gitignore
│   └── node_modules/
│       └── @opencode-ai/plugin/
│           ├── package.json
│           └── dist/           # TypeScript 编译产物
│               ├── index.js    # 主入口
│               ├── tool.js     # 工具定义
│               ├── tui.js      # 终端 UI
│               └── v2/effect/  # Effect 框架集成
├── .local/share/opencode/
│   ├── opencode.db             # SQLite 数据库（session 持久化）
│   └── log/opencode.log        # 运行日志（JSON 行格式）
└── usr/bin/
    ├── opencode                # grun 包装脚本
    └── opencode.real           # Bun 编译的二进制本体
```

### 配置文件

`~/.config/opencode/opencode.jsonc` 最小示例：

```jsonc
{
  "$schema": "https://opencode.ai/config.json"
}
```

可在此文件中配置：
- 默认模型和 provider
- 文件系统权限（read/write/bash 白名单）
- LSP / Formatter 启停
- 自定义 agent

### 运行时特征（从日志识别）

日志位于 `~/.local/share/opencode/log/opencode.log`，JSON 行格式：

```
timestamp=... level=INFO run=<id> message="creating instance" directory=/data/data/com.termux/files/home
timestamp=... level=INFO run=<id> message="shell tool using shell" shell=.../glibc/bin/bash
timestamp=... level=INFO run=<id> message=stream providerID=opencode-go modelID=deepseek-v4-pro
timestamp=... level=INFO run=<id> message="llm runtime selected" llm.runtime=ai-sdk
```

关键点：

| 特征 | 说明 |
|------|------|
| Shell | 使用 glibc bash（`$PREFIX/glibc/bin/bash`），非 Termux 原生 bash |
| Provider | `opencode-go` - OpenCode SDK Go 实现 |
| LLM Runtime | `ai-sdk` - Vercel AI SDK 接口 |
| 文件监控 | `inotify` backend，Linux 内核原生 |
| LSP/Formatter | 默认全部禁用（日志: `all LSPs are disabled` / `all formatters are disabled`） |
| Session ID | 格式 `ses_<hex>`，例如 `ses_0b185832cffe7IhxhGHMFp3rVF` |

### 二进制特征识别

```bash
# 查看文件类型
file $PREFIX/bin/opencode.real
# ELF 64-bit LSB executable, ARM aarch64, dynamically linked,
# interpreter /lib/ld-linux-aarch64.so.1

# 查看动态库依赖
readelf -d $PREFIX/bin/opencode.real | grep NEEDED
# libc.so.6, ld-linux-aarch64.so.1, libpthread.so.0, libdl.so.2, libm.so.6

# 确认是 Bun 编译产物
strings $PREFIX/bin/opencode.real | grep -i 'BUN_'
# BUN_1.2

# 确认内嵌 Node.js 运行时
strings $PREFIX/bin/opencode.real | grep 'node_api_'
# node_api_symbol_for, node_api_create_syntax_error, ...
```

## 版本更新

OpenCode 分为两层，需要分别更新：

### 层一：二进制（opencode.real）

```bash
# 1. 查看当前版本
opencode --version

# 2. 查看 npm 最新版本
npm view opencode-linux-arm64 version

# 3. 下载新二进制
npm pack opencode-linux-arm64 --pack-destination /tmp/
cd $PREFIX/bin
tar xzf /tmp/opencode-linux-arm64-*.tgz --strip-components=2 package/bin/opencode
mv opencode opencode.real  # 覆盖旧二进制
```

### 层二：插件（@opencode-ai/plugin）

```bash
# 查看当前版本
cat ~/.config/opencode/node_modules/@opencode-ai/plugin/package.json | grep version

# 查看最新版本
npm view @opencode-ai/plugin version

# 更新
cd ~/.config/opencode && npm install @opencode-ai/plugin@latest
```

> 注意：`npm update -g` 不会更新 `opencode.real` 二进制。该二进制来自 `opencode-linux-arm64` npm 子包，需手动下载替换。

## 进阶配置

### 切换模型

编辑 `~/.config/opencode/opencode.jsonc`：

```jsonc
{
  "$schema": "https://opencode.ai/config.json",
  "model": {
    "provider": "opencode-go",
    "model": "claude-sonnet-4-20250514"
  }
}
```

OpenCode 支持的 provider 包括 opencode-go（内置）、anthropic、openai、google 等。

### 自定义工作目录权限

默认 OpenCode 可以读取 home 目录下所有文件。如需限制，在配置中添加权限规则：

```jsonc
{
  "$schema": "https://opencode.ai/config.json",
  "permission": {
    "read": ["data/data/com.termux/files/home/projects/*"],
    "write": ["data/data/com.termux/files/home/projects/*"],
    "bash": ["git *", "npm *", "node *"]
  }
}
```

### 启用 LSP

```jsonc
{
  "$schema": "https://opencode.ai/config.json",
  "lsp": {
    "enabled": true
  }
}
```

注意：LSP 服务器（如 typescript-language-server）需要在 Termux 中单独安装，且部分服务器可能在 Termux 环境下存在兼容性问题。

## 常见问题

### Q: 运行报 `No such file or directory`

`opencode.real` 是 glibc ELF，需要 grun 包装。检查：

```bash
# 确认 grun 已安装
pkg list-installed | grep glibc-runner

# 确认包装脚本正确
cat $PREFIX/bin/opencode
# 应该输出: exec grun $PREFIX/bin/opencode.real "$@"
```

### Q: FFF 初始化警告

```
level=WARN message="failed to initialize fff"
error="Can not run certain FFF features in a file system root or home directories."
```

文件快速查找器（fff = fast file finder）在 home 目录下有限制，这是正常行为，不影响 OpenCode 功能。要在具体项目目录下运行以避免此警告。

### Q: models.dev 超时

```
level=ERROR message="Failed to fetch models.dev" cause=Cause([Fail(TimeoutError)])
```

网络问题导致模型列表拉取失败。不影响已配置模型的使用。如持续出现，检查网络连接或科学上网设置。

### Q: Shell 工具报错

OpenCode 默认使用 glibc bash（`$PREFIX/glibc/bin/bash`）。如果某些命令在 glibc bash 中不可用：

```bash
# 检查 glibc bash 是否正常
grun $PREFIX/bin/bash -c 'echo ok'

# 如需要，在配置中指定 shell
# 编辑 ~/.config/opencode/opencode.jsonc:
{
  "shell": "/data/data/com.termux/files/usr/bin/bash"
}
```

### Q: `/tmp` 写入失败

部分 npm 工具或脚本在 Termux 的 `/tmp` 目录下会遇到权限问题（Termux `/tmp` 为 `shell:shell` 属主，app 用户无写权限）。修复方法：

```bash
# 确保 proot 已安装
pkg install proot

# 通过环境变量重定向临时目录
export TMPDIR="$PREFIX/tmp"
export TMP="$PREFIX/tmp"
export TEMP="$PREFIX/tmp"
```

## 参考

- [OpenCode 官网](https://opencode.ai)
- [opencode-ai npm 包](https://www.npmjs.com/package/opencode-ai)
- [Termux 官网](https://termux.dev)
- [termux/glibc-packages](https://github.com/termux/glibc-packages)

## License

MIT
