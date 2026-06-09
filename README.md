# BreathHub 智能浴霸 PWA

高保真交互原型，支持安装为手机桌面应用（PWA）。

## 文件结构

```
├── index.html          # 主应用
├── manifest.json       # PWA 配置
├── sw.js               # Service Worker（离线缓存）
├── icons/              # 各尺寸应用图标
│   ├── icon-192x192.png
│   ├── icon-512x512.png
│   ├── apple-touch-icon.png
│   └── ...
└── .github/workflows/
    └── deploy.yml      # 自动部署到 GitHub Pages
```

## 部署步骤

### 1. 创建 GitHub 仓库

在 GitHub 新建一个 **public** 仓库（名称随意，如 `breathhub`）。

### 2. 上传文件

```bash
git init
git add .
git commit -m "Initial commit: BreathHub PWA"
git branch -M main
git remote add origin https://github.com/你的用户名/breathhub.git
git push -u origin main
```

### 3. 开启 GitHub Pages

1. 进入仓库 → **Settings** → **Pages**
2. Source 选择 **GitHub Actions**
3. 保存，等待 Actions 自动部署（约1分钟）

### 4. 访问地址

部署完成后，访问：
```
https://你的用户名.github.io/breathhub/
```

### 5. 安装到手机桌面

- **iOS Safari**：打开网址 → 底部分享按钮 → "添加到主屏幕"
- **Android Chrome**：打开网址 → 地址栏右侧菜单 → "安装应用" / "添加到主屏幕"

安装后会在桌面显示 BreathHub 图标，点击全屏打开，体验与原生 App 一致。
