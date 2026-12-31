# 桌灵 / Zhuoling

桌灵是住在桌面上的角色程序。桌灵小岛是贴在屏幕底部的一座小岛，可以种地、布置和闲逛。这个仓库只放安装包和升级包，不放源代码。

## 下载

安装包在 [Releases](https://github.com/yushaw/zhuoling-releases/releases)。第一批安装包还没有上传。

| 程序 | macOS（Apple 芯片） | Windows 10 / 11（64 位） |
|---|---|---|
| 桌灵 | 准备中 | 准备中 |
| 桌灵小岛（带桌灵） | 准备中 | 制作中 |

- 只装了桌灵的，以后可以再装桌灵小岛，桌灵的设置和聊天记录不变。
- 聊天功能要在桌灵的设置里填自己的模型服务密钥。安装包里不带密钥。

## Windows 会提示「未知发布者」

Windows 安装包目前没有签名证书，下载或打开时系统可能拦一下。请先核对 Release 页面写的 SHA-256：

```powershell
Get-FileHash .\Zhuoling-Setup.exe -Algorithm SHA256
```

一致再继续安装。

## 升级

- 程序会定期从这个仓库查有没有新版，可以在菜单里关掉。
- 请求里不带用户信息。GitHub 会像处理其他下载一样看到 IP 地址。
- 升级包有单独的签名，签名不对的不会安装。
- 标签 `feed` 里是给程序读的升级清单，不用手动下载。文件名以 `.zlpack` 结尾的是升级包，也不用手动下载。

## 第三方内容

见 [NOTICE.md](NOTICE.md)。

---

Zhuoling is a desktop character app. Zhuoling Island is a small island that sits at the bottom of the screen. This repository hosts installers and signed update packages only, not source code. The Windows installers are not code-signed yet, so Windows may show a warning. Compare the SHA-256 on the release page before installing.
