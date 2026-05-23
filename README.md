# npm管理器
**一键管理 npm 包的可视化工具**，支持命令行 / 桌面 / 网页三种界面，无需记忆任何 npm 命令。  支持 Windows、macOS、Linux。


---

## 功能特性

| 功能             | 说明                                          |
| ---------------- | --------------------------------------------- |
| 查看已安装包     | 本地 + 全局，过期版本高亮，漏洞包红色标记     |
| 安装包           | 支持多包空格分隔，支持 `@version` 指定版本    |
| 卸载包           | 勾选批量卸载，二次确认防误删                  |
| 更新包           | 更新指定包 / 一键更新全部过期包               |
| 镜像源切换       | 官方 / 淘宝 / 腾讯云 / 华为云，切换后自动验证 |
| 镜像源测速       | 四源 Ping 对比，毫秒级显示                    |
| 清理项目         | 清理 node_modules 或彻底重置（+ lock 文件）   |
| npm 缓存管理     | 查看缓存路径 / 大小 / verify 校验 / 清理      |
| npm 错误中文翻译 | 常见 npm 错误信息翻译为中文提示               |

---

## 快速开始

### 命令行 TUI

```bash
npm install
node tui/index.js
```

> Inquirer.js 交互式菜单，支持键盘导航。

### 桌面 GUI

```bash
cd gui
npm install
npm start
```

> Electron 桌面应用，托盘驻留，鼠标操作。

#### 打包为可执行文件（可选）

```bash
npm run build
# 输出: gui/dist/win-unpacked/NPM Easy.exe
```

### 网页仪表盘

```bash
cd web
npm install
npm start
# 访问 http://localhost:8080
```

> Express.js 原生 JS 前端，支持局域网访问，可在手机 / 平板上管理项目。

---

## 项目结构

```
npm-manager/
├── core/               # 核心模块（所有阶段共用）
│   ├── npm.js          # 封装 npm CLI 调用
│   ├── mirror.js       # 镜像源切换与测速
│   └── utils.js        # 通用工具函数
├── tui/                # 命令行 TUI 界面
│   └── index.js
├── gui/                # 桌面 Electron GUI
│   ├── main.js         # 主进程
│   ├── preload.js      # 预加载脚本（IPC 桥接）
│   ├── renderer/
│   │   ├── index.html  # 主页面
│   │   ├── style.css
│   │   └── app.js      # 前端交互逻辑
│   └── package.json
├── web/                # 网页仪表盘
│   ├── server.js       # Express 服务 + API 路由
│   ├── public/
│   │   ├── index.html
│   │   ├── style.css
│   │   └── app.js
│   └── package.json
├── SPEC.md             # 功能规格说明书
├── PLAN.md             # 开发计划
└── README.md
```

---

## 技术栈

| 模块     | 技术                                        |
| -------- | ------------------------------------------- |
| 核心逻辑 | Node.js 原生 API（child_process, fs, path） |
| TUI      | Inquirer.js, Chalk                          |
| GUI      | Electron                                    |
| Web      | Express.js, 原生 HTML/CSS/JavaScript        |
| 打包     | electron-builder                            |

---

## 镜像源

| 名称       | 地址                                         |
| ---------- | -------------------------------------------- |
| 官方源     | https://registry.npmjs.org/                  |
| 淘宝镜像   | https://registry.npmmirror.com/              |
| 腾讯云镜像 | https://mirrors.cloud.tencent.com/npm/       |
| 华为云镜像 | https://repo.huaweicloud.com/repository/npm/ |

---

## 安全说明

- 清理 node_modules 和 package-lock.json 操作**不可恢复**，所有危险操作均带有二次确认弹窗
- 切换镜像源时会自动验证连通性，失败自动回滚

---

## License

MIT
