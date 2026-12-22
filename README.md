> **本仓库已迁移 → [`lingdawork/dsh-plugin-skyport-kit`](https://github.com/lingdawork/dsh-plugin-skyport-kit)**
> 本仓仅作只读存档，后续开发、Issue 与 Release 全部在新仓进行；npm 包名不变（`@lingda-ai/dsh-plugin-skyport-kit`），已发布版本可继续安装。
>
> **This repository has moved → [`lingdawork/dsh-plugin-skyport-kit`](https://github.com/lingdawork/dsh-plugin-skyport-kit)**. This repo is a read-only archive; development, issues and releases continue in the new repo. The npm package name is unchanged (`@lingda-ai/dsh-plugin-skyport-kit`).

> **收录声明 / Listing statement**：本项目授权 [DSH Plugin](https://dsh-plugin.org/) 收录本仓库，并在该站展示插件信息。
> This project authorizes [DSH Plugin](https://dsh-plugin.org/) to list this repository and display its plugin information.
> 分类 / Category：UI 与体验（`interface`）

# 空港套件 Skyport Kit · 单机五件一次装齐

> **空港套件 · Skyport Agent Ops**
> 本仓是套件的**入口元包**：一次装齐单机可自足的五块面板——空港（总览）· 账本（成本）· 航油（预算）· 黑匣子（回放）· 机库（回滚）。套件另有两件：塔台（值守）单机可用但按需单独装；链路（审计归集）必须接 Hub 控制台，故不默认装入。
> 五件共用同一份价格表、同一套审计口径。
> **能力边界**：装完即单机可用，无需任何服务端；跨机归集与集中策略需 Hub，由「链路 / hublink」接入。
>
> 同套件：[账本](https://github.com/lingda-ai/dsh-plugin-ledger) · [航油](https://github.com/lingda-ai/dsh-plugin-quota) · [黑匣子](https://github.com/lingda-ai/dsh-plugin-replay) · [塔台](https://github.com/lingda-ai/dsh-plugin-tower) · [链路](https://github.com/lingda-ai/dsh-plugin-hublink) · [机库](https://github.com/lingda-ai/dsh-plugin-vault) · [空港](https://github.com/lingda-ai/dsh-plugin-skyport)
>
> *The entry bundle for the Skyport suite: five standalone panes in one install — overview, cost ledger, budget, replay and rollback. Watchtower installs separately; the audit relay needs the Hub console, so it is never bundled by default. One price table, one audit trail.*

`@lingda-ai/dsh-plugin-skyport-kit` 是一个 **bundle 包**（只带 `dsh.bundle.patch`，没有 `apply`）：装它一个，五块面板一起上。

| 岗位 | 包 | 看什么 | 元包 |
|---|---|---|---|
| 空港 Skyport | `@lingda-ai/dsh-plugin-skyport` | 今天这台机器怎么样（一屏结论） | ✅ |
| 账本 Ledger | `@lingda-ai/dsh-plugin-ledger` | 会话/日/月成本记账与快照 | ✅ |
| 航油 Fuel | `@lingda-ai/dsh-plugin-quota` | 本周期还剩多少额度、到线怎么处理 | ✅ |
| 黑匣子 Blackbox | `@lingda-ai/dsh-plugin-replay` | 单会话逐步花了多少、缓存省了多少 | ✅ |
| 机库 Hangar | `@lingda-ai/dsh-plugin-vault` | 最近备份、当前配置与哪份快照不同 | ✅ |
| 塔台 Tower | `dsh-plugin-tower` | 谁在跑、谁卡住、谁等你放行 | 单独装 |
| 链路 HubLink | `dsh-plugin-hublink` | 用量/策略/权限判定上报到 Hub | 需 Hub，单独装 |

## 在 DSH Desktop 里长什么样

![空港 · 今日总览](docs/assets/panel.png)

> 真实渲染：元包装完后的总览面板。实测环境：DeepSeek Harness 0.2.3-alpha.3 的 web profile + 本插件 0.1.x，安装步骤、验证结论与踩坑记录见 [dsh-desktop/docs/verified-install.md](https://github.com/lingda-ai/dsh-desktop/blob/main/docs/verified-install.md)。

包内五件：[空港](https://github.com/lingda-ai/dsh-plugin-skyport)、[账本](https://github.com/lingda-ai/dsh-plugin-ledger)、[航油](https://github.com/lingda-ai/dsh-plugin-quota)、[黑匣子](https://github.com/lingda-ai/dsh-plugin-replay)、[机库](https://github.com/lingda-ai/dsh-plugin-vault)。塔台与链路不在元包里，按需单独装。

## 安装（一条命令）

```bash
dsh plugin --profile web add @lingda-ai/dsh-plugin-skyport-kit
```

然后正常启动 DSH（web profile 直接用 `dsh --profile <名字> --no-open --port <端口>`），
右栏默认是收起的，点右上角「打开右侧边栏」，再从「新标签页」里选中对应面板。

## 塔台与链路怎么装

```bash
# 塔台：多会话值守，单机即可用
dsh plugin --profile web add dsh-plugin-tower

# 链路：先把 Hub 地址准备好再装，否则插件会拒绝启动（避免半配置状态下无限堆积 spool）
dsh plugin --profile web add dsh-plugin-hublink
```

链路不默认进元包是刻意的：它必须先在 Hub 控制台领取一次性 token 并写入 `hubUrl`，
否则启动即失败。元包不该把"装完就报错"的东西塞给所有人。

## 也可以只装一个

元包只是省事；想单独用某一块，直接装那个包即可：

```bash
dsh plugin add @lingda-ai/dsh-plugin-skyport
```

## 兼容性

面板实测于 DSH `0.2.2-rc.5` + Node 24.22（右栏 tab 全部注册、面板渲染正常）。
DSH `0.1.x` 未验证（本机宿主客户端包装不齐，属环境问题）。Node 口径见各包 `engines`，
DSH 0.2.x 本体要求 Node ≥ 24.9，以其声明为准。

## 语言

跟随宿主界面语言（宿主设置里切语言，面板即时跟着切），只维护中英两本字典，
其它语种回落英文；全判不出来时兜底中文。账本（ledger）目前只有中文文案。
