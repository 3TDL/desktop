# 3TDL 桌面客户端

统一客户端「3TDL」用于进入 3TDL 的两个产品：**一次登录，进入晶格与智铸。**

当前版本：桌面 **1.0.20**，安卓 **1.0.2**

本仓库是桌面客户端的公开介绍门面，并托管官方安装包与版本说明。**不包含**产品商业源码，也不提供从源码编译客户端的说明。这不是开源项目。

## 下载

桌面 **1.0.20**，安卓 **1.0.2**。安卓安装包单独发布，不跟随桌面版本号。

| 平台 | 安装包 | GitHub Release | 官方源 |
| :--- | :--- | :--- | :--- |
| macOS Apple 芯片 | `3TDL-1.0.20-arm64.dmg` | [下载](https://github.com/3TDL/desktop/releases/download/v1.0.20/3TDL-1.0.20-arm64.dmg) | [下载](https://dl.3tdl.top/3TDL-1.0.20-arm64.dmg) |
| Windows x64 便携版 | `3TDL-1.0.20.exe` | [下载](https://github.com/3TDL/desktop/releases/download/v1.0.20/3TDL-1.0.20.exe) | [下载](https://dl.3tdl.top/3TDL-1.0.20.exe) |
| Android | `3TDL-1.0.2.apk` | [下载](https://github.com/3TDL/desktop/releases/download/v1.0.20/3TDL-1.0.2.apk) | [下载](https://dl.3tdl.top/3TDL-1.0.2.apk) |

- 版本说明与校验：[GitHub Release v1.0.20](https://github.com/3TDL/desktop/releases/tag/v1.0.20)
- 官网客户端页：[https://www.3tdl.cn/client/](https://www.3tdl.cn/client/)
- 官方版本源：[https://dl.3tdl.top/latest.json](https://dl.3tdl.top/latest.json)
- **安装后，桌面自动更新仍走官方源 `https://dl.3tdl.top`，不以 GitHub Releases 作为自动更新源。安卓不走桌面自动更新，请重新下载安装包。**

SHA-256（与 [Release v1.0.20](https://github.com/3TDL/desktop/releases/tag/v1.0.20) 公布值一致）：

- `3TDL-1.0.20-arm64.dmg`：`4e2ee4825e7cf2778a46eafa8e393d85e25ea66fa98ac9300e3a9ece3bd390ae`
- `3TDL-1.0.20.exe`：`2bae6d9fd88b86fdbb58ca8c5d237b512386b9bf1e5fdabded040b28906253c0`
- `3TDL-1.0.2.apk`：`213475a0eaf0f93ec11b01c77e87fae53aea709793d0f88200273016324e767d`

公开分发需要代码签名与 macOS 公证。**当前桌面构建尚未完成签名与公证**，首次打开可能被系统拦截——请在系统提示中允许打开。不要将尚未完成的签名理解为已经签好。

安卓安装包使用发布证书签名，不经过应用商店。首次安装时，请在系统提示中允许浏览器安装应用。以后覆盖安装必须使用同一份发布证书。

## 一个客户端，两个产品

**企业智能组织：工作能力与组织运营一体落地。**

- **LATTICE（晶格）**是智能组织的智能工作平台，连接企业系统、数据、知识与业务能力。
- **FORGE（智铸）**是智能组织的运营管理平台，构建和运营数字岗位、数字员工与数字团队。

**FORGE 管组织，LATTICE 管工作能力。** 桌面客户端是进入这两个产品的统一入口，并不把晶格变成普通 OA，也不把智铸收成「数字员工管理后台」。把企业业务系统接到「能用」，见 [LATTICE（晶格）](https://github.com/3TDL/lattice)。

| 产品 | 在智能组织中的位置 | 介绍仓库 |
| :--- | :--- | :--- |
| **LATTICE（晶格）** | 智能工作平台：连接企业系统、数据、知识与业务能力 | [`lattice`](https://github.com/3TDL/lattice) |
| **FORGE（智铸）** | 运营管理平台：构建和运营数字岗位、数字员工与数字团队 | [`forge`](https://github.com/3TDL/forge) |

登录一次后，即可在客户端中进入上述两个产品。在线工作台也可直接使用：

- Lattice：[https://lattice.3tdl.top](https://lattice.3tdl.top)
- Forge：[https://js.3tdl.top](https://js.3tdl.top)

## 私有化部署与源码备案

两个产品均支持私有化部署。企业私有化交付可按约定办理源码备案，以保障客户安全。**源码备案不是开源**，公开仓库也不包含商业源码。详见 [LATTICE](https://github.com/3TDL/lattice) 与 [FORGE](https://github.com/3TDL/forge)。

## 相关链接

- 官网：[https://www.3tdl.cn/](https://www.3tdl.cn/)（English：[https://www.3tdl.cn/en/](https://www.3tdl.cn/en/)）
- 客户端页：[https://www.3tdl.cn/client/](https://www.3tdl.cn/client/)
- 下载：[GitHub Release v1.0.20](https://github.com/3TDL/desktop/releases/tag/v1.0.20) · [https://dl.3tdl.top](https://dl.3tdl.top)
- [LATTICE（晶格）](https://github.com/3TDL/lattice)
- [FORGE（智铸）](https://github.com/3TDL/forge)
- 联系：见[官网联系页](https://www.3tdl.cn/contact/)；微信 `T3DLVision`

如需私有化部署、源码备案或商务沟通，请通过官网或微信联系。

---

## English

# 3TDL Desktop

The unified desktop client “3TDL” is how you enter 3TDL’s two products: **one login into Lattice and Forge.**

Current version: desktop **1.0.20**, Android **1.0.2**

This repository is a public introduction facade and hosts official installers and release notes. It does **not** include commercial source code and does not provide instructions for building the client from source. This is not an open-source project.

## Download

Desktop **1.0.20**, Android **1.0.2**. The Android package is published separately and does not follow the desktop version number.

| Platform | Installer | GitHub Release | Official source |
| :--- | :--- | :--- | :--- |
| macOS Apple silicon | `3TDL-1.0.20-arm64.dmg` | [Download](https://github.com/3TDL/desktop/releases/download/v1.0.20/3TDL-1.0.20-arm64.dmg) | [Download](https://dl.3tdl.top/3TDL-1.0.20-arm64.dmg) |
| Windows x64 portable | `3TDL-1.0.20.exe` | [Download](https://github.com/3TDL/desktop/releases/download/v1.0.20/3TDL-1.0.20.exe) | [Download](https://dl.3tdl.top/3TDL-1.0.20.exe) |
| Android | `3TDL-1.0.2.apk` | [Download](https://github.com/3TDL/desktop/releases/download/v1.0.20/3TDL-1.0.2.apk) | [Download](https://dl.3tdl.top/3TDL-1.0.2.apk) |

- Release notes and checksums: [GitHub Release v1.0.20](https://github.com/3TDL/desktop/releases/tag/v1.0.20)
- Official client page: [https://www.3tdl.cn/en/client/](https://www.3tdl.cn/en/client/)
- Official version feed: [https://dl.3tdl.top/latest.json](https://dl.3tdl.top/latest.json)
- **After install, desktop auto-update still uses the official source `https://dl.3tdl.top`, not GitHub Releases. Android does not use desktop auto-update; download the package again.**

SHA-256 (as published on [Release v1.0.20](https://github.com/3TDL/desktop/releases/tag/v1.0.20)):

- `3TDL-1.0.20-arm64.dmg`: `4e2ee4825e7cf2778a46eafa8e393d85e25ea66fa98ac9300e3a9ece3bd390ae`
- `3TDL-1.0.20.exe`: `2bae6d9fd88b86fdbb58ca8c5d237b512386b9bf1e5fdabded040b28906253c0`
- `3TDL-1.0.2.apk`: `213475a0eaf0f93ec11b01c77e87fae53aea709793d0f88200273016324e767d`

Public distribution needs code signing and macOS notarization. **Current desktop builds are not yet signed or notarized**, so the OS may block the first launch — allow it in system prompts. Do not treat an unsigned build as signed.

The Android package is signed with the release certificate and is not distributed through an app store. On first install, allow the browser to install apps when Android asks. Later updates must use the same certificate.

## One client, two products

**The intelligent organization: work capability and organizational operations, together.**

- **LATTICE** is the intelligent work platform for an intelligent organization, connecting enterprise systems, data, knowledge, and business capabilities.
- **FORGE** is the operating platform for an intelligent organization, for building and operating digital positions, digital employees, and digital teams.

**FORGE runs the organization; LATTICE runs work capability.** The desktop client is a unified entry point to both products. It does not turn Lattice into conventional OA, and it does not reduce Forge to an admin console for digital employees. For connecting business systems so they are usable, see [LATTICE](https://github.com/3TDL/lattice).

| Product | Role | Introduction repository |
| :--- | :--- | :--- |
| **LATTICE** | Intelligent work platform: connect enterprise systems, data, knowledge, and business capabilities | [`lattice`](https://github.com/3TDL/lattice) |
| **FORGE** | Operating platform: build and operate digital positions, digital employees, and digital teams | [`forge`](https://github.com/3TDL/forge) |

After one sign-in, you can enter both products in the client. The online workbenches are also self-serve:

- Lattice: [https://lattice.3tdl.top](https://lattice.3tdl.top)
- Forge: [https://js.3tdl.top](https://js.3tdl.top)

## Private deployment and source-code filing

Both products support private deployment, and source-code filing may be arranged as agreed for private-deployment customers, to help protect customer security. **Source-code filing is not open source**, and public repositories do not include commercial source code. See [LATTICE](https://github.com/3TDL/lattice) and [FORGE](https://github.com/3TDL/forge).

## Links

- Official site: [https://www.3tdl.cn/en/](https://www.3tdl.cn/en/) (Chinese: [https://www.3tdl.cn/](https://www.3tdl.cn/))
- Client page: [https://www.3tdl.cn/en/client/](https://www.3tdl.cn/en/client/)
- Downloads: [GitHub Release v1.0.20](https://github.com/3TDL/desktop/releases/tag/v1.0.20) · [https://dl.3tdl.top](https://dl.3tdl.top)
- [LATTICE](https://github.com/3TDL/lattice)
- [FORGE](https://github.com/3TDL/forge)
- Contact: the [contact page](https://www.3tdl.cn/en/contact/); WeChat `T3DLVision`
