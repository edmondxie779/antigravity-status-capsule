# agy-capsule

> [!NOTE]
> **项目已归档（Archived）**：新版 Google Antigravity 已原生内置上下文与配额指示器（可在 `Advanced Settings -> Chat Layout -> Context and quota indicator` 中开启），本插件已完成使命并停止维护，代码保留作技术参考。

为 Google Antigravity 输入框底部栏注入实时状态胶囊，直接读取本地会话数据库，监控**上下文占用**、**模型配额**与**生成吞吐/会话统计**。

## 效果预览

| 上下文占用 | 模型配额 | 吞吐与会话统计 |
| :---: | :---: | :---: |
| <img src="assets/capsule-context.png" width="240" alt="上下文占用胶囊" /> | <img src="assets/capsule-quota.png" width="240" alt="模型配额胶囊" /> | <img src="assets/capsule-stats.png" width="240" alt="吞吐与会话统计胶囊" /> |
| 活跃窗口使用率、缓存命中与阶段占比（支持 `/compact`） | 自动匹配当前模型组，查看全部模型额度与重置倒计时 | 对话总跨度与 AI 实际耗时、全会话 Token 明细与生成速度 |

> 窄窗口下自动折叠不遮挡模型选择器；v1.2.0+ 无需任何启动参数，**直接正常启动 Antigravity 即可**。

---

## 安装与更新

### 1. 安装（推荐 Git，支持热更新）

```bash
# macOS / Linux
git clone https://github.com/edmondxie779/antigravity-status-capsule.git ~/.gemini/config/plugins/agy-capsule

# Windows (PowerShell)
git clone https://github.com/edmondxie779/antigravity-status-capsule.git "$env:USERPROFILE\.gemini\config\plugins\agy-capsule"
```

安装后打开 Antigravity 的 **Customizations -> Plugins**，确认 `agy-capsule` 已开启即可（若已配置 `agy` CLI，也可使用 `agy plugin install ./agy-capsule`）。

### 2. 更新

拉取最新代码后 5 秒内自动热重载，**无需重启 Antigravity**：

```bash
# macOS / Linux
git -C ~/.gemini/config/plugins/agy-capsule pull

# Windows (PowerShell)
git -C "$env:USERPROFILE\.gemini\config\plugins\agy-capsule" pull
```

<details>
<summary>其他安装方式：下载 Release 压缩包 / 从压缩包切换为 Git</summary>

1. 前往 [Releases](https://github.com/edmondxie779/antigravity-status-capsule/releases) 下载 `agy-capsule-vX.Y.Z.zip`。
2. 解压至插件目录，确保路径为：
   - **macOS / Linux**：`~/.gemini/config/plugins/agy-capsule/plugin.json`
   - **Windows**：`%USERPROFILE%\.gemini\config\plugins\agy-capsule\plugin.json`
3. 更新压缩包版时，请**先删除旧文件夹**再解压新版（勿留备份副本在插件目录内）。

**从压缩包切换为 Git 安装（一次操作，后续即可 `git pull`）：**

```bash
# macOS / Linux
rm -rf ~/.gemini/config/plugins/agy-capsule && git clone https://github.com/edmondxie779/antigravity-status-capsule.git ~/.gemini/config/plugins/agy-capsule

# Windows (PowerShell)
Remove-Item -Recurse -Force "$env:USERPROFILE\.gemini\config\plugins\agy-capsule"; git clone https://github.com/edmondxie779/antigravity-status-capsule.git "$env:USERPROFILE\.gemini\config\plugins\agy-capsule"
```

</details>

---

## 常见问题与高级选项

<details>
<summary>胶囊没有出现？点击查看自检与备用启动方案</summary>

1. 运行只读自检命令，确认当前客户端是否支持免参数桥接：

   ```bash
   # macOS / Linux
   node ~/.gemini/config/plugins/agy-capsule/sidecars/agy_capsule/bridge.mjs --diagnose

   # Windows (PowerShell)
   node "$env:USERPROFILE\.gemini\config\plugins\agy-capsule\sidecars\agy_capsule\bridge.mjs" --diagnose
   ```

2. 根据输出处理：
   - **`enabled`**：在 **Customizations -> Plugins** 关闭再开启一次插件即可。
   - **`disabled`**：当前客户端版本关闭了免参数能力，需带 `--remote-debugging-port=0` 启动：
     - **macOS**：完全退出（`Cmd + Q`）后执行 `open -a Antigravity --args --remote-debugging-port=0`
     - **Windows**：右键 Antigravity 快捷方式 -> **属性** -> 在「目标」末尾加空格和 `--remote-debugging-port=0` -> 确定并重启
     - **Linux**：运行 `antigravity --remote-debugging-port=0` 或添加到 `antigravity.desktop` 的 `Exec=` 行末尾
   - **找不到主进程**（如改名客户端）：可设置环境变量 `AGY_CAPSULE_MAIN_PID=<pid>`。

</details>

<details>
<summary>目录结构与工作原理</summary>

```text
agy-capsule/
├── plugin.json                     # 插件清单
├── logo.svg                        # 插件图标
├── assets/                         # README 预览截图
└── sidecars/
    └── agy_capsule/
        ├── sidecar.json            # 常驻 Sidecar 配置
        ├── server.mjs              # SQLite 遥测解析、缓存与配额聚合
        ├── deck_injector.mjs       # 底部胶囊挂载与中文浮层渲染
        └── bridge.mjs              # 免参数主进程桥接（含 --diagnose 自检）
```

免参数桥接流程：Sidecar 检测 Electron fuse -> 临时开启 Node inspector 注入仅监听 `127.0.0.1` 的随机 token 桥接（凭据权限 `0600`）-> 1 秒内立即关闭 inspector，App 退出后桥接自动销毁。

</details>
