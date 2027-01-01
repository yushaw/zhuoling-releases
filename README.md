# 桌灵 / Zhuoling

桌灵是住在桌面上的角色程序。桌灵小岛是贴在屏幕底部的一座小岛，可以种地、布置和闲逛。这个仓库只放安装包和升级包，不放源代码。

## 下载

下面的链接始终是最新的正式版。每个版本的说明和 SHA-256 在 [Releases](https://github.com/yushaw/zhuoling-releases/releases)。

| 程序 | macOS 13 以上，Apple 芯片 | Windows 10 1809 以上 / 11，64 位 |
|---|---|---|
| 桌灵 | [zhuoling-arm64.dmg](https://github.com/yushaw/zhuoling-releases/releases/latest/download/zhuoling-arm64.dmg) | [zhuoling-setup.exe](https://github.com/yushaw/zhuoling-releases/releases/latest/download/zhuoling-setup.exe) |
| 桌灵小岛（带桌灵） | [zhuoling-island-arm64.dmg](https://github.com/yushaw/zhuoling-releases/releases/latest/download/zhuoling-island-arm64.dmg) | [zhuoling-island-setup.exe](https://github.com/yushaw/zhuoling-releases/releases/latest/download/zhuoling-island-setup.exe) |

Windows 版只在 Windows 11 上测过，Windows 10 没有实测。

- Mac 上的桌灵：打开 dmg，把桌灵拖进「应用程序」。
- Mac 上的桌灵小岛：打开 dmg，双击「安装桌灵小岛」。它会同时装好桌灵；电脑上已有更新的桌灵时不动它。
- Windows 上的桌灵小岛：打开安装包，会连桌灵一起装好；电脑上已有更新的桌灵时不动它。
- 只装了桌灵的，以后可以再装桌灵小岛，桌灵的设置和聊天记录不变。
- 聊天功能要在桌灵的设置里填自己的模型服务密钥。安装包里不带密钥。

## Windows 会提示「未知发布者」

Windows 安装包目前没有签名证书，打开时系统可能拦一下。用 Edge 下载时，下载列表会写「很少有人下载」和文件名，并写着「打开前，请确保你信任……」，要自己选「保留」才能拿到文件。打开前请先核对 Release 页面写的 SHA-256：

```powershell
Get-FileHash .\zhuoling*setup.exe -Algorithm SHA256
```

一致再继续安装。

## 升级

- 程序每天从这个仓库查一次有没有新版，下载好以后在退出时装上。桌灵可以在右键菜单的「设置」里关掉。
- 请求里不带用户信息。GitHub 会像处理其他下载一样看到 IP 地址。
- 升级包有单独的签名，签名不对的不会安装。
- 标签 `feed` 里是给程序读的升级清单，不用手动下载。文件名以 `.zlpack` 结尾的是升级包，也不用手动下载。

## 第三方内容

见 [NOTICE.md](NOTICE.md)。

---

Zhuoling is a desktop character app. Zhuoling Island is a small island that sits at the bottom of the screen. This repository hosts installers and signed update packages only, not source code. The Windows installers are not code-signed yet, so Windows may show a warning. Compare the SHA-256 on the release page before installing.
