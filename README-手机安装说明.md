# 人生开挂系统 v2.0（iPhone 网页 App）

这是一个可添加到 iPhone 主屏幕的 PWA 版本。它不需要 Mac、Xcode 或 App Store；需要先把静态文件部署到一个 HTTPS 网站。

## v2.0 功能

- 自定义每日、每周、每月任务、积分、重复周期和提醒时间。
- 一个任务可以关联多个成长属性；完成后总积分只增加一次，每个关联属性分别增加任务积分。
- 周期内防止重复计分；历史积分永久保留。
- 自定义奖励、积分门槛、自动解锁和领取记录。
- 连续成长天数、历史最长连续天数和成就徽章。
- 六项人生属性：科研、学习、身体、生活管理、财富管理、个人成长。
- 近六周、近六个月积分趋势；本月完成次数和完成率。
- 导出/导入 JSON 备份。
- 导出 `.ics` 重复日历提醒，可导入 Apple 日历，由 iPhone 日历发送系统提醒。
- Service Worker 离线缓存；首次在线打开并缓存后，可离线使用主要功能。

## 用 iPhone 安装（无需 Mac）

PWA 必须通过 HTTPS 网站访问，不能直接从“文件”App 中打开 `index.html` 后就完成安装。

### 方式：GitHub Pages（免费方案）

1. 在 iPhone Safari 打开 GitHub 网站并登录/注册账号。
2. 新建一个仓库，例如 `life-level-up`。GitHub Free 下，GitHub Pages 通常要求仓库为 Public。
3. 在本 ZIP 解压后的 `LifeLevelUp-PWA` 文件夹中，选择并上传**文件夹内的内容**到仓库根目录。根目录必须直接看到 `index.html`、`manifest.webmanifest`、`sw.js` 和 `icons` 文件夹，不能多套一层 `LifeLevelUp-PWA` 文件夹。
4. 打开仓库 `Settings → Pages`。
5. 在 `Build and deployment` 中，将 Source 设为 `Deploy from a branch`；Branch 选择 `main`，目录选择 `/(root)`，点击 Save。
6. 等待 GitHub Pages 部署完成，在 Pages 页面打开生成的网址。GitHub Pages 可能需要几分钟完成首次发布。
7. 在 iPhone 上用 **Safari** 打开该 HTTPS 网址，点击分享按钮 → **添加到主屏幕** → 打开“作为 Web App 打开”（如果出现该选项）→ 添加。
8. 从主屏幕图标启动「人生开挂系统」。建议先安装，再开始录入任务和积分。

GitHub Pages 官方说明：
https://docs.github.com/en/pages/getting-started-with-github-pages/creating-a-github-pages-site

注意：GitHub Pages 网站本身是公开网页；本项目不包含你的个人任务数据，任务、积分、奖励只保存在 iPhone 当前 Web App 的本地存储中，不会自动上传到 GitHub。不要把个人备份 JSON 上传到公开仓库。

## 提醒功能说明

iOS 的主屏幕 Web App 支持 Web Push，但真正发送远程推送需要服务端、Push API 和 Service Worker 配套。本版本没有搭建推送服务器，因此不伪装成原生 App 的本地定时通知。

当前可用方式：
1. 在任务中开启提醒并设置时间。
2. 进入「任务」页，点击“导出提醒到 Apple 日历”。
3. 在 iPhone 的“文件”中打开生成的 `.ics` 文件，并将事件添加到 Apple 日历。
4. 在 Apple 日历中确认提醒通知已开启。

日历事件会按任务设置生成每日、每周或每月重复规则。若修改任务时间或周期，需要重新导出并更新日历事件。

## 数据与隐私

- 数据仅存放在当前浏览器/Web App 的 localStorage 中；没有账号系统、没有云同步。
- 定期使用「导出备份」保存 JSON 文件；换机或清理网站数据前先备份。
- 「导入备份」会覆盖当前本机数据，导入前请确认已备份。
- 清除 Safari 网站数据、卸载主屏幕 Web App 或更换设备，可能导致本地数据不可用。

## 原生 iOS 版本

同一压缩包还包含 `LifeLevelUp-iOS` SwiftUI 工程，适合以后通过云端 macOS 构建服务编译、签名并分发 TestFlight。该原生工程当前没有在本环境中完成 Xcode 编译或真机测试。
