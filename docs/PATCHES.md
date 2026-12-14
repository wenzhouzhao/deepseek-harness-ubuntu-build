# Linux 构建补丁说明

补丁文件：`patches/linux-x64-support.patch`
适用上游：**0.3.0-rc.2**（commit `3c8592f5`）
规模：1 个文件，12 行新增 / 2 行删除。

目标：让上游 Desktop 打包流程产出可 `dpkg` 安装的 `.deb`。

`scripts/build-deb.sh` 会自动应用补丁（已应用则跳过）；如果补丁与新的上游
源码不匹配，构建会停止并提示按本文件重锚。

> 0.3.0 起，CLI 启动脚本、目标表、`prepare-cli` / `prepare-dsh` /
> `prepare-runtime` 的 Linux 分支已由上游自带，补丁只剩 electron-builder
> 配置这一处。历史版本（0.2.2 及更早）的 6 文件补丁见 git 历史。

---

## 唯一改动：`apps/desktop/scripts/electron-builder-config.mjs`

### 1. `.deb` 元数据

```js
extraMetadata: {
  // fpm 从打包后的 manifest 读取 homepage
  homepage: 'https://github.com/deepseek-ai/deepseek-harness',
  // Electron 的 app_id/WM_CLASS 取自 desktopName；StartupWMClass 必须一致，
  // 桌面环境才能把运行中的窗口归到这个 .desktop 条目上
  desktopName: 'deepseek-harness.desktop',
  dshDesktopAppId: appId,
  ...
}
```

### 2. Linux 目标改为 deb

```js
linux: {
  executableName: 'deepseek-harness',
  executableArgs: [],
  // 只给一张超大 PNG 会落到 hicolor/index.theme 未声明的大尺寸目录，图标会空白
  icon: fileURLToPath(new URL('../resources/icons', import.meta.url)),
  category: 'Development',
  maintainer: 'DeepSeek Harness <deepseek-harness@users.noreply.github.com>',
  synopsis: 'DeepSeek Harness desktop shell',
  syncDesktopName: true,
  target: ['deb'],
}
```

说明：

- 上游默认 `target: ['AppImage']`；这里改成 `deb`，便于 `dpkg` 原地升级
- 图标目录由构建脚本保证：缺少 `$DSH_SRC/apps/desktop/resources/icons` 时，
  从本仓库 `assets/icons/` 复制 16/32/48/64/128/256/512 七种尺寸
- `syncDesktopName: true` 让 electron-builder 生成的 `.desktop` 与
  `desktopName` 保持一致

---

## 已经不需要补丁的部分（0.3.0 上游自带）

| 项目 | 上游状态 |
| --- | --- |
| `apps/desktop/cli/dsh` | `case "$(uname -s)" in Linux)` 分支，直接定位 `../deepseek-harness` |
| `desktop-build-paths.mjs` | `SUPPORTED_TARGETS` 含 `linux-x64`，目标映射含 `linux/x64` |
| `prepare-cli.ts` | 签名接受 `'linux'`，非 Windows 都加执行位 |
| `prepare-dsh.ts` / `prepare-runtime.ts` | 通过 `preparedElectronExecutable()` 返回 Linux 的 `electron` |
| 更新策略 | `policy = !packagesWindows && unsigned ? undefined : ...`，Linux 未签名构建自动跳过 |

如果以后上游把 `linux.target` 改为其他默认值或调整 `extraMetadata` 结构，
只需保留上表的两处语义：**产出 deb**、**desktopName 与 icons 目录正确**。

---

## 不在补丁里、但构建必须存在的文件

### `apps/desktop/resources/icons/`（上游未跟踪）

七张 PNG（约 316 KB），本仓库备份在 `assets/icons/`。构建脚本会在该目录
缺失时自动复制。

### 构建环境变量

`scripts/build-deb.sh` 会设置：

```sh
DSH_DESKTOP_TARGET_PLATFORM=linux
DSH_DESKTOP_TARGET_ARCH=x64
DSH_DESKTOP_UNSIGNED=1
DSH_DESKTOP_APP_ID=com.deepseek.harness
DSH_GATE_CONCURRENCY=4
```

---

## 补丁维护流程

1. 对最新源码执行 `bash scripts/build-deb.sh --check`
2. 如果报 “patch does not apply”，对照本文件检查 `electron-builder-config.mjs`
3. 手工改好后重新生成补丁：

   ```sh
   git -C "$DSH_SRC" diff > patches/linux-x64-support.patch
   ```

4. 在下面“版本记录”补一行

## 版本记录

| 补丁版本 | 针对上游 | 说明 |
| --- | --- | --- |
| 初版 | 0.2.1-rc.3 / `22ddee3` | 首次加入 Linux 构建支持（6 文件） |
| 0.2.2-rc.4 / `ca33fd68` | `desktopTargetPlatform` 改为 map；适配新增的 `lib/operation-report-worker.js` |
| 0.2.2-rc.5 / `9c2670d3` | 锚点无变化，直接复用 |
| 当前 | 0.3.0-rc.2 / `3c8592f5` | 上游化 CLI/目标表/prepare-*，补丁收缩为 electron-builder 单文件 |
