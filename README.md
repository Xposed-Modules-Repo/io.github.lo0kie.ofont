# OFont

使用 ColorOS 系统接口切换系统字体, 无需重启系统.

## 功能

- 支持 TTF、OTF、TTC、OTC、WOFF 和 WOFF2 字体文件
- TTC / OTC 可选择具体字体面, WOFF / WOFF2 会自动转换
- 支持可变字体的不同字重
- 一键应用字体或恢复系统默认字体
- 不依赖主题商店入口, 无需 root
- 在 LSPosed 管理器中通过模块右侧按钮打开界面

## 支持范围

- OnePlus PLK110 / PJD110
- Android 17 / ColorOS 17
- LSPosed 作用域仅需 `com.android.systemui`
- `arm64-v8a`

## 安装

1. 下载并安装 APK
2. 在 LSPosed 管理器中启用 OFont
3. 作用域只勾选"系统界面"
4. 重启一次系统界面进程
5. 从 LSPosed 管理器打开模块, 选择字体并点击"应用字体"

安装或更新模块后需要重载一次 SystemUI. 日常切换字体不需要重启设备.

## 使用

- 点击当前字体卡片右侧的"更换", 选择字体文件
- 选择 TTC / OTC 时, 再选择需要使用的字体面
- 点击"应用字体"立即切换
- 点击右上角"重置"恢复系统默认字体

## 源码

https://github.com/lo0kie/OFont-lsposed
