# 穿透助手 - 飞牛OS FPK 安装包

[穿透助手](https://github.com/ap01082/tunnel-manager) 的飞牛 NAS（fnOS）原生应用打包项目。将穿透助手打包为 `.fpk` 格式，可直接在飞牛应用中心安装使用。

## 功能

穿透助手是一站式内网穿透与 DNS 管理工具，支持：

- Cloudflare Tunnel 隧道管理
- Cloudflare DNS 记录管理
- 腾讯云 DNSPod 解析管理
- 腾讯云 EdgeOne DNS + 加速域名管理
- 节点 IP 上报与自动更新 DNS 记录

## 安装包

已编译的 FPK 安装包位于项目根目录：

- `App.JiNian.dns-manager.fpk` — 当前版本 0.2.2

在飞牛 NAS 管理界面手动安装即可，安装后应用会监听 **9080** 端口。

## 项目结构

```
fn-fpk/
├── tunnel-manager-fpk/     # FPK 打包目录
│   ├── manifest             # 应用元信息（名称、版本、描述等）
│   ├── ICON.PNG             # 应用图标
│   ├── app/
│   │   ├── tunnel-manager   # 编译好的后端二进制（Linux x86_64）
│   │   ├── ui/              # fnOS 桌面 UI 配置与图标
│   │   └── web/dist/        # 前端构建产物
│   ├── cmd/                 # FPK 生命周期脚本
│   │   ├── main             # 启动/停止/重启进程管理
│   │   ├── install_*        # 安装钩子
│   │   ├── uninstall_*      # 卸载钩子
│   │   ├── upgrade_*        # 升级钩子
│   │   └── config_*         # 配置变更钩子
│   ├── config/
│   │   └── privilege        # 权限声明（以 root 运行）
│   └── wizard/
│       └── install          # 安装向导页面定义
├── server_src/              # Go 后端源码（与主项目一致）
├── web/                     # Vue 前端源码（与主项目一致）
└── App.JiNian.dns-manager.fpk  # 打包好的安装包
```

## 自行构建

### 环境要求

- Go 1.21+（交叉编译 Linux amd64）
- Node.js 18+
- fnOS FPK 打包工具

### 1. 构建前端

```bash
cd web
npm install
npm run build
```

### 2. 交叉编译后端（Linux amd64）

```bash
cd server_src
GOOS=linux GOARCH=amd64 go build -o ../tunnel-manager-fpk/app/tunnel-manager .
```

### 3. 组装 FPK

将前端构建产物复制到 `tunnel-manager-fpk/app/web/dist/`，然后使用 fnOS 打包工具将 `tunnel-manager-fpk/` 目录打包为 `.fpk` 文件。

## 技术栈

- **后端**: Go + chi + SQLite
- **前端**: Vue 3 + Naive UI + TypeScript + Vite
- **打包**: fnOS FPK 格式

## 相关链接

- 主项目源码: [tunnel-manager](https://github.com/ap01082/tunnel-manager)
