Welcome to the sumi wiki!
# sumi — 项目百科

**简洁、优雅、专注于个人订阅管理。**

欢迎来到 **sumi Wiki**。

sumi 是一款以极简设计为核心的个人订阅管理 Web 应用，帮助用户集中记录、管理和分析自己的订阅服务、续费计划与实际付款。

项目采用纯静态网页架构，支持多语言、多币种、主题切换及渐进式 Web 应用（PWA），旨在提供轻量、清晰且易于使用的订阅管理体验。

🌐 **[[在线体验 sumi](https://meropideadpt-lgtm.github.io/sumi/)](https://meropideadpt-lgtm.github.io/sumi/)**

💻 **[[GitHub 源代码](https://github.com/meropideadpt-lgtm/sumi)](https://github.com/meropideadpt-lgtm/sumi)**

---

## ✨ 主要功能

### 订阅管理

- 创建、编辑、取消和恢复订阅
- 支持月付、季付、半年付、年付等计费周期
- 管理续费日期及到期提醒
- 内置 72 项常见服务，支持搜索、Logo 选择与自定义图片
- 支持预设分类和自定义分类

### 付款与统计

- 记录成功或失败的付款及历史补录
- 管理实际支出和按周期摊销的订阅成本
- 查看月度、年度及自定义日期范围的统计
- 按服务和类别分析订阅开支
- 支持多币种记录、参考汇率与付款时的汇率快照

### 个性化体验

支持四种界面语言：

- 简体中文
- 繁體中文
- 日本語
- English

支持浅色模式、深色模式及跟随系统外观，并提供轻量动画与减少动态效果选项。

### PWA 与离线使用

sumi 可以在支持的浏览器中安装至设备主屏幕。

首次联网完成资源缓存后，用户可以在离线状态下访问应用并管理本地订阅数据。

实际安装、后台更新及部分系统控件的行为可能因设备和浏览器而异。

---

## 🚀 快速开始

1. 打开 [[sumi 网页版](https://meropideadpt-lgtm.github.io/sumi/)](https://meropideadpt-lgtm.github.io/sumi/)。
2. 从首页选择添加订阅。
3. 输入服务名称、金额、币种、周期及续费日期。
4. 保存后，即可在列表、日历及统计页面管理订阅。
5. 在设置中调整语言、主题、显示币种及其他偏好。

无需注册账号即可使用当前版本。

---

## 🔒 数据存储与隐私

sumi 当前采用**本地优先**的数据存储方式。

订阅记录与付款数据主要保存在当前浏览器的本地存储中，用户上传的图片优先使用 IndexedDB 保存。

**重要提示：**

- 当前版本尚未提供账号系统或跨设备云同步。
- 不同浏览器、设备及网站地址之间的数据不会自动同步。
- 清除网站数据或浏览器回收存储空间，可能导致本地记录丢失。
- 建议定期使用设置中的 JSON 备份功能导出数据，并妥善保存备份文件。

sumi 只负责管理和记录订阅信息，**不会代替任何订阅服务实际扣款**。

---

## 🛠️ 技术架构

sumi 采用轻量化 Web 技术构建：

- HTML、CSS、JavaScript
- 本地浏览器存储与 IndexedDB
- Service Worker 与 PWA
- GitHub Pages 静态网站托管
- GitHub Actions 自动化测试与部署
- Frankfurter 参考汇率接口

项目不依赖生产环境后端服务器或用户登录系统。

---

## 📌 开发状态

sumi 目前处于**持续开发与测试阶段**。

已实现的核心能力包括订阅管理、付款记录、统计、多币种、多语言、主题切换、服务目录、图片管理和 PWA。

近期界面优化包括统一服务图标、改进 iPad 下拉控件、完善货币名称本地化，以及重做分类选择器。

部分功能仍需要在真实 iPadOS Safari 等设备环境中持续验证。

### 后续发展方向

- 继续修复实际使用中发现的问题
- 优化不同设备上的界面与交互体验
- 探索账号系统与安全的跨设备云同步
- 评估 Android 和 iPad 原生应用方案

以上内容属于规划方向，并非已经实现的功能。

---

## 📚 项目文档

- [[项目 README](https://github.com/meropideadpt-lgtm/sumi/blob/main/README.md)](https://github.com/meropideadpt-lgtm/sumi/blob/main/README.md)
- [[GitHub Pages 部署说明](https://github.com/meropideadpt-lgtm/sumi/blob/main/docs/pages-deployment.md)](https://github.com/meropideadpt-lgtm/sumi/blob/main/docs/pages-deployment.md)
- [[PWA 技术记录](https://github.com/meropideadpt-lgtm/sumi/blob/main/docs/pwa.md)](https://github.com/meropideadpt-lgtm/sumi/blob/main/docs/pwa.md)
- [[国际化与外观设计](https://github.com/meropideadpt-lgtm/sumi/blob/main/docs/i18n-theme.md)](https://github.com/meropideadpt-lgtm/sumi/blob/main/docs/i18n-theme.md)
- [[第二轮界面修复与验收](https://github.com/meropideadpt-lgtm/sumi/blob/main/docs/round2-validation.md)](https://github.com/meropideadpt-lgtm/sumi/blob/main/docs/round2-validation.md)

---

## 💙 关于 sumi

sumi 是一个持续探索更好订阅管理体验的个人项目。

我们希望让订阅不再散落于不同平台，让费用、续费日期和付款历史都能以简单直观的方式呈现。

**Less clutter. More clarity.**

*本 Wiki 将随项目开发进度持续更新。*