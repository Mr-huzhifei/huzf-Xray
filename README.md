# huzf-Xray 内核发布仓库

为 [huzf 面板](https://github.com/Mr-huzhifei/huzf-vpn) 提供独立版本化的 Xray-core 二进制资产和平台下载清单。**本仓库不是面板源码仓库**，也不包含面板的数据库或运行配置。

> 上游项目：[XTLS/Xray-core](https://github.com/XTLS/Xray-core)。本仓库的发布工作流下载指定上游 Release 中的预编译二进制，重命名后上传；这不表示本仓库重新编译了上游源码，也不表示对上游二进制进行了独立安全审计。

## 目录

- [项目职责与版本关系](#项目职责与版本关系)
- [当前版本](#当前版本)
- [支持的平台与资产名称](#支持的平台与资产名称)
- [版本清单](#版本清单)
- [面板如何使用内核资产](#面板如何使用内核资产)
- [内核版本发布流程](#内核版本发布流程)
- [手动运行工作流](#手动运行工作流)
- [许可证与安全说明](#许可证与安全说明)

## 项目职责与版本关系

仓库之间各自承担独立职责：

| 仓库 | 职责 |
|---|---|
| [Mr-huzhifei/huzf-vpn](https://github.com/Mr-huzhifei/huzf-vpn) | 面板源码、安装器、管理界面及面板版本发布 |
| [Mr-huzhifei/huzf-Xray](https://github.com/Mr-huzhifei/huzf-Xray) | 本仓库；Xray 版本清单与内核二进制 Release |
| [XTLS/Xray-core](https://github.com/XTLS/Xray-core) | Xray-core 上游源码与官方构建发布 |

面板版本与 Xray 内核版本分别管理。两个仓库都出现 `v1.0.0`，仅表示各自发布序列的版本标识相同，不能据此判断对应上游版本也相同。

## 当前版本

| 项目 | 当前值 |
|---|---|
| 本仓库 Release 版本 | `v1.0.0` |
| 当前标记 | `xray-version-list.json` 中该版本为 `current: true` |
| GitHub Release | [查看 `v1.0.0` 资产](https://github.com/Mr-huzhifei/huzf-Xray/releases/tag/v1.0.0) |
| 对应上游版本 | `v26.4.25`，见发布工作流中的 `UPSTREAM_TAG` |

> `xray-version-list.json` 当前只记录本仓库版本和下载 URL，没有 `upstream` 字段。上游 tag 目前固定在 `.github/workflows/release.yml` 中；修改上游版本时必须同步核对清单、工作流和实际资产。

## 支持的平台与资产名称

进入 [GitHub Releases](https://github.com/Mr-huzhifei/huzf-Xray/releases)，选择目标 tag，再根据运行系统和 CPU 架构下载相应文件。

| 平台 | 资产文件名 | 清单键 |
|---|---|---|
| Linux x86-64 | `xray-linux-amd64` | `linux-amd64` |
| Linux ARM64 | `xray-linux-arm64` | `linux-arm64` |
| Linux ARMv7 | `xray-linux-armv7` | `linux-armv7` |
| Linux ARMv6 | `xray-linux-armv6` | `linux-armv6` |
| Linux ARMv5 | `xray-linux-armv5` | `linux-armv5` |
| Linux x86 32 位 | `xray-linux-386` | `linux-386` |
| Linux s390x | `xray-linux-s390x` | `linux-s390x` |
| Windows x86-64 | `xray-windows-amd64.exe` | `windows-amd64` |

Linux 手动运行时，需先确认文件来源、版本和 CPU 架构；文件若没有执行权限，可执行：

```bash
chmod +x ./xray-linux-amd64
./xray-linux-amd64 -version
```

示例仅适用于 Linux x86-64。请将文件名替换为目标平台对应资产，并在执行前核对 Release 来源与文件名。当前工作流未生成独立校验和清单；不要把文件名或下载链路本身当作完整性校验。

## 版本清单

[`xray-version-list.json`](./xray-version-list.json) 是面板使用的版本索引。当前文件包含 `versions` 数组；每条记录包含：

- `version`：本仓库发布 tag，例如 `v1.0.0`。
- `current`：可选布尔值，标记面板默认选择的版本。发布新版本时应保证最多只有一个 `current: true`；如没有当前标记，部分消费端会回退到第一条记录。
- `assets`：平台键到可下载二进制 URL 的映射。URL 应指向同一 tag 下实际存在的 Release 资产。

清单示例：

```json
{
  "versions": [
    {
      "version": "v1.0.0",
      "current": true,
      "assets": {
        "linux-amd64": "https://github.com/Mr-huzhifei/huzf-Xray/releases/download/v1.0.0/xray-linux-amd64",
        "windows-amd64": "https://github.com/Mr-huzhifei/huzf-Xray/releases/download/v1.0.0/xray-windows-amd64.exe"
      }
    }
  ]
}
```

示例省略了其他平台；完整内容请查看仓库内清单。不要将本仓库版本号写成上游 Xray tag，也不要仅更新 `current` 而忘记上传相应平台文件。

### 面板如何使用内核资产

面板安装器和 Docker 构建脚本读取版本清单，按平台键选择二进制 URL。面板源码中的 Xray 版本选择器从本仓库读取清单，内核切换会替换面板安装目录下的 Xray 可执行文件、写入 `XRAY_VERSION` 标记并重启 Xray；它不会因此发布或更新面板自身。

Linux 安装路径在面板侧通常为：

```text
/usr/local/huzf/bin/xray
/usr/local/huzf/bin/XRAY_VERSION
```

路径和更新行为以正在运行的面板版本为准。手动替换内核前先停止相关服务、备份当前文件和配置，并确保下载资产与目标架构匹配。

## 内核版本发布流程

本仓库的 [GitHub Actions 发布工作流](./.github/workflows/release.yml) 在推送匹配格式的版本 tag 时运行。当前工作流将上游版本 `v26.4.25` 固定在 `UPSTREAM_TAG`，下载对应平台压缩包并提取 Xray 二进制，发布扁平文件名资产。

推荐流程：

1. **选择本仓库发布版本**：确定新的 SemVer tag，例如 `v1.1.0`，不要与上游 tag 混淆。
2. **更新版本清单**：在 `xray-version-list.json` 新增与 tag 对应的版本对象；更新各平台 URL，使路径中的 tag 和资产名与准备发布的文件一致；只为一个版本设置 `current: true`。
3. **确认上游资产映射**：若升级 Xray 上游版本，核对工作流中的 `UPSTREAM_TAG`、每个平台 zip 文件名和压缩包内部的二进制名。
4. **提交清单和工作流变更**：将变更推送到 `main`，确保目标 tag 指向包含这些变更的提交。工作流在触发提交中读取清单与上游版本配置。
5. **推送版本 tag**：tag 格式必须符合 `v主版本.次版本.修订版本`，并与清单中的 `version` 完全一致。当前工作流会拒绝不匹配的 tag 或未登记在清单中的 tag。
6. **等待 Release 工作流完成**：检查 Actions 是否成功，并确认 Release 已包含清单支持的每个平台资产。
7. **发布后复核**：核对 Release 文件名、清单 URL、tag、`current` 标记及上游版本；必要时再到面板侧验证下载与内核版本识别。

示例命令：

```bash
git switch main
git pull --ff-only
# 修改并检查 xray-version-list.json 与 .github/workflows/release.yml
git diff --check
git add xray-version-list.json .github/workflows/release.yml
git commit -m "release: add Xray kernel v1.1.0"
git push origin main

git tag v1.1.0
git push origin v1.1.0
```

请将示例中的版本替换为实际版本，并先核对 tag 尚不存在、清单已提交、工作流上游资源有效。tag 是对外发布动作，不要用本示例直接重复创建已有版本 tag。

## 手动运行工作流

工作流提供 `workflow_dispatch`，可以在 GitHub Actions 页面手动触发；该工作流没有上游版本输入参数，当前上游版本由 YAML 中固定的 `UPSTREAM_TAG` 控制。工作流的校验与上传步骤要求运行 ref 对应的 `GITHUB_REF_NAME` 符合 `vX.Y.Z`，并已在该提交的 `xray-version-list.json` 中登记。因此手动运行时应选择**已经存在的目标版本 tag**，并确认该 tag 中包含对应清单。不要从 `main` 运行后误以为工作流会创建一个新版本 tag。

当前工作流会构建并上传多平台文件，但没有统一执行每个平台二进制的运行测试，也没有生成校验和或签名文件；CI 通过并不等于已证明所有架构都能在目标设备上启动。发布者应核对上游来源、资产数量和文件大小，并在可用的目标环境进行验证。

## 许可证与安全说明

当前仓库根目录没有单独的 `LICENSE` 文件。上游 Xray-core 源代码、二进制和相关通知的许可适用范围，请以 [Xray 上游仓库](https://github.com/XTLS/Xray-core) 对应版本和实际发布包中的声明为准。重新分发可执行文件前，应核对适用的许可证文本、源码获取方式及版权通知；本 README 不能替代法律意见。

Xray 内核是网络代理软件。仅在你拥有管理权限且有权使用的设备和网络环境中部署，并遵守适用法律法规、服务条款与组织政策。软件和发布资产按“现状”提供；部署者须自行评估安全性、可用性及合规风险。本项目与 XTLS/Xray-core 上游不存在当然的官方隶属或背书关系。
