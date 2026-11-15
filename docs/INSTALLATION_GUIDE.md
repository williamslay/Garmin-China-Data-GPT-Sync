# Garmin China Sync 安装与使用说明

[English](#installation-and-usage-guide)

这份说明带你从 Garmin Personal API Key 一路完成 Cloudflare 部署、ChatGPT 连接和首次授权。需要截图时，可同时打开[Linux.do 图文原帖](https://linux.do/t/topic/3080571)。

## 开始前准备

- Garmin 中国区账号，并能登录 Garmin Connect 网页版。
- Cloudflare 账号。
- ChatGPT 账号。Codex 用户也可连接同一个远程 MCP 服务。
- GitHub 或 GitLab 账号：一键部署需要；没有时可使用[手动部署](../cloud/README.md#手动部署)。

## 第一步：创建 Garmin Personal API Key

1. 登录 Garmin Connect 网页版，进入账号设置里的 **Personal API Key** 页面。
2. 创建一个 Key。
3. 创建完成后立即复制并妥善保存。页面关闭后通常无法再次查看原 Key；遗失时需要在 Garmin Connect 删除旧 Key 并重新创建。

**不要把 Key 发到聊天、贴进 GitHub 仓库，或写进 MCP 配置文件。** 后面只在 Worker 的 HTTPS 授权页输入它。

## 第二步：用 Cloudflare 一键部署

1. 打开仓库首页，点击顶部的 **Deploy to Cloudflare** 按钮。也可以从[这里开始部署](https://deploy.workers.cloudflare.com/?url=https://github.com/williamslay/Garmin-China-Data-GPT-Sync/tree/main/cloud/worker)。
2. 登录 Cloudflare，按提示连接 GitHub 或 GitLab。
3. 勾选 **创建专用 Git 存储库**，让 Cloudflare 把 Worker 项目复制到你自己的仓库。
4. 检查部署选项：
   - KV 命名空间选 **新建**，使用默认名称即可。若账户里已有 `OAUTH_KV`，为这次 Worker 新建一个空间，避免和旧服务共用授权数据。
   - 构建命令留空。
   - 部署命令保留 `pnpm run deploy`。
   - 预览构建关闭。
   - Cloudflare Access 保护关闭。
   - 其他选项保持默认。
5. 点击 **部署**，等待所有步骤完成并显示 **Success! Build completed**。

## 第三步：复制 Worker 地址并启用正式访问

1. 在 Cloudflare 的 **Workers 和 Pages** 页面打开刚创建的 Worker。
2. 进入 **域** 页面，在 **Worker URL** 一栏找到 `*.workers.dev` 地址。
3. 打开 **生产** Worker URL 右侧开关。无需打开下面的预览 URL。
4. 复制 Worker 地址，例如 `https://your-worker.your-account.workers.dev`。添加到 MCP 时要在末尾加 `/mcp`。

如果部署日志出现 Preview URLs 提示，但部署步骤显示成功，这条提示不影响正式 Worker 地址。

## 第四步：把 Worker 添加到 ChatGPT

1. 在 ChatGPT 的插件/应用设置中选择添加自定义 MCP 服务器。
2. 名称可填写 `Garmin China Sync`。
3. Server URL 填 Worker 地址并加 `/mcp`，例如：

   `https://your-worker.your-account.workers.dev/mcp`

4. Authentication 选择 **OAuth**。
5. 如果设置页显示 Client registration，选择 **Dynamic Client Registration (DCR)**。
6. 默认权限保留 `mcp:read`，然后创建并连接服务器。

Codex 中添加远程 MCP 服务时也使用相同的 `/mcp` 地址和 OAuth 授权方式；设置页面名称可能不同。

## 第五步：输入 Key 并完成授权

首次连接会打开 Worker 的 Garmin 授权页：

1. 在 **Garmin China Personal API Key** 输入框粘贴刚创建的 Key。
2. 勾选同意项。
3. 点击一次 **验证 Key 并授权**，保持页面打开并等待返回 ChatGPT。按钮显示验证中时不要重复提交。
4. 回到 ChatGPT，确认 Garmin China Sync 显示已连接。

之后调用 Garmin 工具不需要每次重新输入 Key。若授权页停住，可先看 Cloudflare Worker 的日志；`OAuth consent approved` 和 `OAuth authorization completed` 表示 Worker 已完成授权处理，再回 ChatGPT 检查连接状态。

## 第六步：确认并开始提问

选择 Garmin China Sync 后，可以试着问：

- “列出最近 7 天每天的睡眠、HRV 和 Body Battery。”
- “总结我最近一周的运动次数、运动时长和训练负荷。”
- “比较最近两次跑步的配速和心率。”

每日摘要最多查询 31 天；活动列表最多查询 366 天、返回 100 条。当前工具提供摘要和单次活动详情，不提供 GPS 轨迹或逐秒运动采样数据。

## 费用与数据处理

一键部署本身不收费。Cloudflare 免费额度和计费规则可能调整，查看 [Workers 价格](https://developers.cloudflare.com/workers/platform/pricing/) 和 [Workers Builds 限额](https://developers.cloudflare.com/workers/ci-cd/builds/limits-and-pricing/)。

Worker 运行在你自己的 Cloudflare 账户中。Garmin Key 通过 HTTPS 授权页提交，并由 Cloudflare OAuth Provider 加密保存在 KV；运动和健康记录由 Worker 按请求从 Garmin 读取，不写入项目的 Worker 数据库。工具返回的数据会交给 ChatGPT，用于回答你的问题。详见[隐私说明](../cloud/PRIVACY.md)。不再需要连接时，可在 ChatGPT 断开授权，并在 Garmin Connect 撤销 Personal API Key。

---

## Installation and usage guide

This guide walks through creating a Garmin Personal API Key, deploying the Cloudflare Worker, connecting ChatGPT, and completing first-time authorization. The [Linux.do tutorial](https://linux.do/t/topic/3080571) includes screenshots.

### Before you start

- A Garmin China account with access to Garmin Connect on the web.
- A Cloudflare account.
- A ChatGPT account. Codex can connect to the same remote MCP service.
- A GitHub or GitLab account for one-click deployment. Without one, use the [manual deployment path](../cloud/README.md#manual-deployment).

### 1. Create a Garmin Personal API Key

1. Sign in to Garmin Connect on the web and open **Personal API Key** in account settings.
2. Create a key.
3. Copy and save it immediately. The page may not show the same key again after you close it. If you lose it, revoke it and create a replacement in Garmin Connect.

Never send the key in chat, commit it to GitHub, or put it in an MCP configuration file. Enter it only on the Worker's HTTPS authorization page.

### 2. Deploy with Cloudflare

1. Open the repository and select **Deploy to Cloudflare** at the top. Or [start deployment here](https://deploy.workers.cloudflare.com/?url=https://github.com/williamslay/Garmin-China-Data-GPT-Sync/tree/main/cloud/worker).
2. Sign in to Cloudflare and connect GitHub or GitLab when prompted.
3. Select **Create dedicated Git repository** so Cloudflare copies the Worker project into your own repository.
4. Check the deployment options:
   - Choose **Create new** for the KV namespace and keep the suggested name. Create a separate namespace for this Worker if `OAUTH_KV` already exists in your account.
   - Leave the build command empty.
   - Keep the deploy command as `pnpm run deploy`.
   - Turn off preview builds.
   - Leave Cloudflare Access protection off.
   - Keep the other settings at their defaults.
5. Select **Deploy** and wait for all stages to finish with **Success! Build completed**.

### 3. Copy the Worker URL and enable production access

1. In Cloudflare, open the new Worker from **Workers & Pages**.
2. Open **Domains** and find its `*.workers.dev` address under **Worker URL**.
3. Turn on the switch beside the **Production** Worker URL. Leave the Preview URL off.
4. Copy the Worker URL, such as `https://your-worker.your-account.workers.dev`. Add `/mcp` to the end when connecting.

A Preview URLs notice in the deployment log does not indicate a failed deployment if the build and deploy stages succeeded.

### 4. Add the Worker to ChatGPT

1. In ChatGPT's plugin or app settings, choose to add a custom MCP server.
2. Enter a name such as `Garmin China Sync`.
3. Set Server URL to your Worker URL followed by `/mcp`, for example:

   `https://your-worker.your-account.workers.dev/mcp`

4. Set Authentication to **OAuth**.
5. If Client registration appears, choose **Dynamic Client Registration (DCR)**.
6. Keep the default `mcp:read` permission and create/connect the server.

In Codex, add a remote MCP server with the same `/mcp` URL and OAuth authentication. The settings labels may differ.

### 5. Enter the key and authorize

The first connection opens the Worker's Garmin authorization page:

1. Paste the key into **Garmin China Personal API Key**.
2. Select the consent checkbox.
3. Click **Verify Key and Authorize** once. Keep the page open and wait for ChatGPT to return; do not submit again while verification is in progress.
4. In ChatGPT, confirm Garmin China Sync shows as connected.

You will not need to enter the key for every tool call. If the page appears stuck, check the Cloudflare Worker logs. `OAuth consent approved` and `OAuth authorization completed` indicate the Worker finished processing authorization; then check the connection state in ChatGPT.

### 6. Verify and ask questions

After selecting Garmin China Sync, try prompts such as:

- “List my daily sleep, HRV, and Body Battery for the last 7 days.”
- “Summarize my workouts, duration, and training load over the last week.”
- “Compare pace and heart rate for my last two runs.”

Daily summaries cover up to 31 days. Activity lists cover up to 366 days and return up to 100 records. The tools provide summaries and individual activity details, not GPS tracks or second-by-second activity samples.

### Costs and data handling

One-click deployment itself has no charge. Cloudflare quotas and pricing can change; see [Workers pricing](https://developers.cloudflare.com/workers/platform/pricing/) and [Workers Builds limits](https://developers.cloudflare.com/workers/ci-cd/builds/limits-and-pricing/).

The Worker runs in your Cloudflare account. You submit the Garmin key over HTTPS, and Cloudflare's OAuth Provider encrypts it in KV. The Worker reads health and activity records from Garmin when requested and does not write them to this project's Worker database. Data returned by the tool is sent to ChatGPT to answer your request. See the [privacy notice](../cloud/PRIVACY.md). When you no longer need access, disconnect the authorization in ChatGPT and revoke the Personal API Key in Garmin Connect.

