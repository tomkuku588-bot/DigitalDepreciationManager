# 数码折旧管家品牌资源说明

## 1. 当前设计方向

- 图标语义：`设备管理 + 折旧趋势 + 数据看板`
- 主色：品牌蓝系，和应用现有主题中的 `#2F80ED` 保持一致关系
- 图标形式：鸿蒙分层图标，背景图提供氛围和层次，前景图承载主要识别图形

预览文件：

- `docs/branding/app-icon-preview.png`
- `docs/branding/start-window-preview.png`

## 2. 已落地资源

应用图标：

- `AppScope/resources/base/media/background.png`：`1024 x 1024`
- `AppScope/resources/base/media/foreground.png`：`1024 x 1024`
- `AppScope/resources/base/media/layered_image.json`
- `entry/src/main/resources/base/media/background.png`：`1024 x 1024`
- `entry/src/main/resources/base/media/foreground.png`：`1024 x 1024`
- `entry/src/main/resources/base/media/layered_image.json`

启动页：

- `entry/src/main/resources/base/media/startIcon.png`：`144 x 144`
- `entry/src/main/resources/base/element/color.json`：启动背景色 `#1F63F7`
- `entry/src/main/module.json5`：继续使用 `startWindowIcon + startWindowBackground` 方案

## 3. 和鸿蒙要求的对应关系

### 3.1 分层图标

- 当前工程已经按鸿蒙分层图标方式接入：`layered_image.json -> foreground + background`
- 前景图和背景图都保留为独立 PNG，便于后续做主题或品牌升级
- 主识别元素被控制在画布中央安全区域，避免被系统自适应图标裁切破坏

OpenHarmony 设计文档里给出的自适应图标基准是：

- 设计稿基础尺寸 `288 x 288`
- 实际可视区域 `192 x 192`
- 关键内容应尽量放在中间可视区内

按这个比例换算到本项目的 `1024 x 1024` 画布，关键图形建议保持在约 `683 x 683` 的中心区域内。本次生成的主图形已经按这个原则收敛。

### 3.2 启动页

- 你当前项目使用的是标准简易启动页：`startWindowIcon + startWindowBackground`
- 这套方案最稳定，适合现有 API 12 项目直接落地
- `startIcon.png` 保持 `144 x 144`，和当前鸿蒙工程模板的资源位一致
- 启动背景改成品牌蓝，保证启动页和桌面图标是同一视觉体系

### 3.3 如果后续要升级到增强启动页

API 12 的 `module.json5` 还可以切换到 `startWindow` 配置，增加这些能力：

- `startWindowAppIcon`
- `startWindowBackgroundColor`
- `startWindowBrandingImage`
- `startWindowIllustration`
- `startWindowBackgroundImage`

如果后续你要做更完整的品牌启动页，可以在 `resources/base/profile/start_window.json` 中配置这些资源；一旦启用，简单模式下的 `startWindowIcon` 和 `startWindowBackground` 会被忽略。

## 4. 重新生成方式

如果你后面想微调颜色、图形比例或导出更多尺寸，直接重新运行：

```powershell
powershell -ExecutionPolicy Bypass -File .\tools\GenerateBrandAssets.ps1
```

这个脚本会同步更新：

- 分层图标背景图
- 分层图标前景图
- 启动页图标
- 图标预览图
- 启动页预览图
