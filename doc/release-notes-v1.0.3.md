# Easy Conda v1.0.3

本次为**稳定性与代码质量**版本：修复配置持久化互相覆盖、任务日志写入竞争、锁毒化等问题，并补齐 ESLint 配置与演示数据开关。

## 🐛 修复

### 激活环境状态会被默认实例设置覆盖

`preferences.json` 同时保存 `default_instance_id` 与 `active_prefixes`，但两处写入各自**整体覆盖**文件，导致切换默认实例后已激活环境丢失。

**修复**：抽出统一的 `read_preferences()` / `update_preferences()`，所有写入改为**按键合并**，互不覆盖。

### 任务历史文件可能写出半截 JSON

`operations.json` 每次状态变更都直接覆盖写入，并发场景下可能读到不完整内容。

**修复**：改为先写临时文件再 `rename` 原子替换。

### 磁盘占用统计可能因锁毒化崩溃

并行统计环境大小时使用 `lock().unwrap()`，任一工作线程 panic 会毒化锁并引发后续 panic。

**修复**：统一改用 `lock_poison()` 恢复锁守卫。

### 安装器下载缺少来源校验

`start_download_installer` 仅校验 URL 前缀为 http/https，可被诱导下载任意可执行文件。

**修复**：增加下载主机白名单（清华 TUNA / 南京大学 / 北京外国语大学镜像、GitHub 官方），并校验保存目录存在。

### 帮助页版本号与实际版本不一致

帮助页底部硬编码 `Easy Conda 0.2.0`。

**修复**：改为读取 `APP_VERSION` 常量。

## ✨ 改进

### 演示数据默认关闭

浏览器预览（非 Tauri 环境）此前会返回一整套假实例、假环境与假包列表，容易误判为真实数据。

**修复**：新增 `DEMO_ENABLED` 开关，默认关闭并抛出明确错误；需要演示数据时设置 `VITE_ENABLE_DEMO=1`。

### 错误不再被静默吞掉

安装信息加载、任务历史加载两处 `.catch(() => {})` 改为展示错误提示。

### 补齐 ESLint 配置

新增 `eslint.config.js`（ESLint 9 flat config），`npm run lint` 可正常执行，当前 0 问题。

## 📦 下载

| 平台 | 安装包 |
|------|--------|
| Windows | `Easy.Conda_1.0.3_x64-setup.exe` |
| macOS (Apple Silicon) | `Easy.Conda_1.0.3_aarch64.dmg` |
| macOS (Intel) | `Easy.Conda_1.0.3_x64.dmg` |
| Linux (Debian/Ubuntu) | `Easy.Conda_1.0.3_amd64.deb` |
| Linux (通用) | `Easy.Conda_1.0.3_amd64.AppImage` |

## 📄 许可证

本项目采用 [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0) 授权，详见仓库根目录 [LICENSE](https://github.com/MWang-TS/easy-conda/blob/main/LICENSE)。

## 📝 变更列表

- `fix(config)`: 偏好设置改为按键合并写入，避免激活状态被覆盖
- `fix(jobs)`: 任务历史改为临时文件 + rename 原子写入
- `fix(conda)`: 磁盘占用统计改用 lock_poison，避免锁毒化 panic
- `fix(installer)`: 下载器增加主机白名单与保存目录校验
- `fix(ui)`: 帮助页版本号改为读取 APP_VERSION
- `fix(ui)`: 安装信息与任务历史加载失败不再静默
- `feat(dev)`: 演示数据改为需 VITE_ENABLE_DEMO=1 显式启用
- `chore(lint)`: 新增 ESLint 9 flat config
- `chore`: 版本号更新至 1.0.3

---

**完整对比**：[`v1.0.2...v1.0.3`](https://github.com/MWang-TS/easy-conda/compare/v1.0.2...v1.0.3)
