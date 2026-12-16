# magpie-bohrium-scix · 玻尔·科学空间 Magpie 插件（isheng-eqi 独立仓库）

**Magpie / OpenCode 玻尔·科学空间（Bohrium SciX）插件。** 在 GitHub 搜 `magpie bohrium` 或 `magpie 玻尔` 就能找到本仓库。

- **安装：** `magpie plugin add github:isheng-eqi/magpie-bohrium-scix`
- **Provider id：** `bohrium-scix`
- **模型：** `bohrium-scix/deepseek-v4.1-flash-1214`（402 降级时平台侧为 `dsflash-high`）
- **当前版本：** 0.7.1
- **许可证：** 上游 `UNLICENSED`（版权归原作者）；本仓库不改变原许可。

搜索关键词：magpie 玻尔插件、玻尔科学空间插件、玻尔反代、Bohrium SciX Magpie plugin、402 insufficient_funds、光子到期优先、runsOutAt、DeepSeek V4.1 Flash 1214、玻尔光子看板。

## 0.7.1：自包含快照（上游仓库已消失）+ 0.7.0 看板

> **2026-12-16 状态：** 原上游 `juyou1/opencode-bohrium-scix-auth` 的 GitHub 账号/仓库已 404，原先 `dependencies` 里固定的 GitHub 依赖装不上了。为让插件继续可用、可重新安装，本仓库保留完整源码快照（`index.mjs`、`account.mjs`、`http.mjs`、`gateway.mjs`、`rate.mjs`、`rewards.mjs`、`academic-writing.mjs`、`invite-activity.mjs`、`novice-tasks.mjs`、`export-accounts.mjs`）。没有外部依赖、零运行时依赖，`magpie plugin add` 可直接安装。上游源码版权仍归原作者 juyou1，保持 `UNLICENSED` 与署名；本仓库不把它重新授权为自己的原创。

## 0.7.0/0.7.1：用户视角的额度与奖励体验

参考 WorkBuddy Plus 的舒适点（额度分笔可读、奖励入口集中、开关清楚），只使用玻尔实际可读的数据：

- **独立侧栏页面「玻尔光子看板」**：安装后在 Magpie 侧栏打开（`magpie.page`）。顶部是账号数、当前可用光子合计、最早到期日期与该批约剩；每个账号一张卡片：当前可用光子、各到期批次**约剩**、最先到期、上次领取结果。页面跟随 Magpie 深色/浅色主题，每 3.5 秒自动重读、后台每 60 秒刷新。
- **一键领取**：页面右上角「**一键领取全部账号奖励**」，每张卡还有「**领取这个号**」。点击才提交 `options.request`，后台逐个调用 `auth.checkin`（每日任务、客户端/桌面端光子补领、学术写作、邀请活跃档等，视玻尔实际可领）；结果区逐号显示成功/失败、到账光子与提醒。刷新按钮只重读额度，不领取。
- **只显示剩余，不显示原入账额**：到期批次行只写 `约剩 8,785 光子（按流水估算）`；路由窗口也只带 `runsOutAt`/`runsOut`，没有 `limit`/`amount` 原额。看板总额是**当前可用光子**估算，不展示 39,200 原始入账（页面文案「仅显示剩余，不显示原始入账」）。
- **奖励开关全部可用**：修复上游 `desktopPhotons`/`noviceClaim` 含大写被 Magpie 过滤的问题：`expiry-routing`（默认开）、`invite`（开・邀请进度与链接）、`desktop-photons`（开・桌面端光子领取）、`novice-claim`（默认关・新手任务自动完成，需用户确认）。原有卡片操作「任务中心」「邀请有礼」「领取桌面端光子」「导出账号」保留。
- **技术：** `board.mjs` 整理数据，`dashboard.mjs` 后台写运行时 `page/data.js`（不含 token/cookie；不进 Git）。页面是 Magpie 沙盒静态 HTML/CSS/JS，只读 data.js 与 `magpie.options`，不 fetch、不开端口、不把数据传给第三方。`page/data.js` 每次由后台生成。
- **边界：** `runsOut`/批次剩余是按「先到期先消耗」的**估算**，非官方财务值；`runsOutAt` 是真实入账到期日。玻尔站内单账号的批次扣减顺序未获公开确认；插件只控制 Magpie 在账号间顺序。学术写作等上游个别渠道可能报 HTML/已领取，看板会如实显示失败提醒，不伪装成功。

## 核心功能

1. **玻尔还有光子但模型网关 HTTP 402 `insufficient_funds`**：`cpa_` 网关主通道 `/chat/completions` 遇 402 自动用账号 `brmToken` 改投 SciX `dsflash-high`。
2. **六账号号池按光子到期优先**：从 `integral_page` 光子流水重建到期批次，向 Magpie 报标准窗口「限时光子（按到期）」，`smart` 先选最早到期光子账号。实测六号 `runsOutAt=2027-01-15T15:59:59.999Z`、`runsOut≈8237–8851`。**分组仍用 `routing=smart stays=auto`**。
3. **多账号**：网页 Cookie 粘贴登录 / 邮箱验证码 / 手机验证码；每个账号独立。
4. **奖励**：每日任务、签到、邀请、新手任务、客户端/桌面端光子、学术写作赠送；额度卡操作和独立看板一键领取。

## 安装 / 更新 / 使用

```powershell
magpie plugin add github:isheng-eqi/magpie-bohrium-scix
magpie plugin login bohrium-scix        # 由用户本人执行，按提示用网页 Cookie/验证码登录；重复可加多个账号
magpie quota refresh bohrium-scix
magpie quota bohrium-scix --json
```

然后打开 Magpie 侧栏的 **玻尔光子看板** 页面看总额、批次和点一键领取。若旧版已装：`magpie plugin rm github:isheng-eqi/magpie-bohrium-scix` 再 `add`。从旧版安装也同一命令更新。

分组（用 `magpie accounts bohrium-scix --json` 的 `.user` 替换账号）：

```powershell
magpie group add "V4.1 Flash · 玻尔科学空间" "models=bohrium-scix/deepseek-v4.1-flash-1214#ACCOUNT_A,bohrium-scix/deepseek-v4.1-flash-1214#ACCOUNT_B" routing=smart stays=auto
```

真实验证看 `magpie quota` 的窗口「限时光子（按到期）」、「到期批次 2027-01-15」、「到期批次 2027-03-16」。其余详见 [AGENTS.md](AGENTS.md) / [EXPIRY_ROUTING.md](EXPIRY_ROUTING.md) / [NOTES.md](NOTES.md)。

## 安全与许可

- 不包含任何账号、Cookie、JWT、API key 或邀请码；不要提交 `plugin-auth.json`、`.cookies` 或截图。页面的 data.js 只在运行时生成并在 `.gitignore`。
- 非官方逆向协议，随时可能失效；使用须遵守玻尔条款，风险自担。
- 上游代码版权归 `juyou1`（`UNLICENSED`），本仓库不改变原许可、不主张拥有上游代码；原创新增部分（到期路由、看板、文档）同仓库发布，不另行授予可转售许可。
