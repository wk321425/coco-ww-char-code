# 鸣潮角色配置代码仓库 (Wuthering Waves Character Codes)

> **这是 OK-WW 椰果版的队伍工坊。** 椰果版「角色代码」页里的「工坊」直接读本仓库 `main` 分支的
> [`teams.json`](https://raw.githubusercontent.com/wk321425/coco-ww-char-code/main/teams.json) 和 `codes/` 下的压缩包, 不经过别的站点。
> 往 `codes/` 里放进 zip 并推送后, Actions 会自动重新生成索引, 几分钟后工坊里就能看到。
> 本仓库 fork 自 OK-WW 上游的角色代码仓库, 里面保留了其他作者当时上传的队伍。

[English Version](#-english-documentation) | [在线浏览与下载平台](https://github.com/wk321425/coco-ww-char-code) | [teams.json 全量接口](https://raw.githubusercontent.com/wk321425/coco-ww-char-code/main/teams.json)

本项目是《鸣潮》（Wuthering Waves）角色代码与配队脚本配置的静态发布与分发仓库。所有压缩包均按配队自动分组呈现，并提供静态网页浏览、直链下载以及 JSON API 数据接口。

---

## 📖 目录

- [✨ 特性亮点](#-特性亮点)
- [🤝 如何导出与提交队伍配置 (PR 教程)](#-如何导出与提交队伍配置-pr-教程)
  - [第一步：在 coco-ww 里导出队伍压缩包](#第一步在-coco-ww-里导出队伍压缩包)
  - [第二步：Fork 本仓库，上传后发起 Pull Request (网页端操作)](#第二步fork-本仓库上传后发起-pull-request-网页端操作)
  - [命令行 Git 提交方式 (进阶用户)](#命令行-git-提交方式-进阶用户)
- [📦 压缩包规范与 team.json 说明](#-压缩包规范与-teamjson-说明)
- [🌐 访问与 API 接口](#-访问与-api-接口)
- [💻 本地开发与构建](#-本地开发与构建)
- [🌐 English Documentation](#-english-documentation)

---

## ✨ 特性亮点

- **自动解析与归类**：自动扫描 `codes/` 目录下的 `.zip` 文件并解析其中的 `team.json`，按队伍自动分类。
- **全自动化 CI/CD**：通过 GitHub Actions 自动化构建，合入 PR 后无需人工干预，自动更新静态网页与 JSON 接口。
- **独立 JSON 接口**：除网页外，还为每个配队生成独立的 `teams/<team_name>.json` 及全局 `teams.json`，便于第三方工具调用。
- **确定性构建**：依赖 Git Commit 时间戳作为版本依据，避免不必要的构建冲突。

---

## 🤝 如何导出与提交队伍配置 (PR 教程)

欢迎向本项目提交新的配队配置代码！用 **coco-ww** 导出压缩包，再在 **GitHub 网页端** 提交 PR，不需要命令行。

### 第一步：在 coco-ww 里导出队伍压缩包

1. 打开 coco-ww，切到顶部的 **「角色代码」** 页。
2. 在左侧队伍列表里选中你要分享的队伍，点击左下方的 **「导出所选队伍」**：

   ![第一步：选中队伍，点击导出所选队伍](doc/export.png)

3. 在弹出的 **「导出队伍」** 窗口中填写（都要填，点 **「预览」** 能看到工坊里显示的样子）：
   - **名称 / 作者 / 版本**：名称默认是队员的英文名；作者填你的昵称或社区 ID，下次导出会记住；版本初始建议 `1.0.0`，以后再导出同一队会自动加一位
   - **队伍配置**：三张角色卡从左到右就是 1/2/3 号位（用卡片上的号位下拉互换）；每人填 **命座**、**武器**（专武 / 其他（要写武器名）/ 不限）、**精炼**、**共效**（没要求选「不要求」）；号位随意就勾 **「位置不限」**
   - **场景**：矩阵 / 深塔 / 海墟 / 刷4C 可以多选，哪都能打选「通用」
   - **说明**：第一行显示在工坊列表里，后面写实测情况、提醒等
4. 点击 **「导出」**，再选一个保存位置，coco-ww 会在那里生成 `名称_作者_版本.zip`。

   ![第二步：填写信息并导出压缩包](doc/export_dialog.png)

---

### 第二步：Fork 本仓库，上传后发起 Pull Request (网页端操作)

> ⚠️ **不要直接在本仓库里点「Add file → Upload files」。** 没有本仓库写权限的账号会看到
> `Uploads are disabled. File uploads require push access to this repository.`
> 要先 Fork 一份到自己的账号下，在自己那份里上传，再发 PR。

需要一个 GitHub 账号，先登录。

1. 打开 [本仓库](https://github.com/wk321425/coco-ww-char-code)，点右上角的 **「Fork」**，下一页直接点 **「Create fork」**：

   ![第三步：点击 Fork](doc/fork.png)

   以前 Fork 过的不用再 Fork：打开自己那份，先点 **「Sync fork」→「Update branch」** 同步到最新。

2. 在自己的 Fork（地址是 `github.com/<你的用户名>/coco-ww-char-code`）里进入 **`codes`** 文件夹，点右上角 **「Add file」→「Upload files」**：

   ![第四步：在自己的 Fork 里点 Upload files](doc/upload.png)

3. 把导出的 `.zip` 拖进上传区域，下面保持 **「Commit directly to the main branch」**，点击 **「Commit changes」**：

   ![第五步：拖入压缩包并提交](doc/commit.png)

4. 回到自己 Fork 的首页，点击 **「Contribute」→「Open pull request」**：

   ![第六步：点击 Contribute 发起 PR](doc/contribute.png)

5. 确认页面上方的 **base repository** 是 `wk321425/coco-ww-char-code`、**base** 是 `main`，点击 **「Create pull request」**。
6. PR 合并后，GitHub Actions 会自动重新生成索引，几分钟后 coco-ww 的「工坊」里就能看到你的队伍。

---

### 命令行 Git 提交方式 (进阶用户)

如果你习惯使用 Git 命令行：

```bash
# 0. 先在网页上 Fork 本仓库(见上面第二步第 1 条)
# 1. 克隆你 Fork 的仓库
git clone https://github.com/<你的用户名>/coco-ww-char-code.git
cd coco-ww-char-code

# 2. 创建并切换新分支
git checkout -b add-my-team-code

# 3. 将导出的 .zip 文件放入 codes/ 目录
# codes/Aemeath_Augusta_Baizhi_作者_1.0.0.zip

# 4. （可选）本地构建验证
npm install
npm run build

# 5. 提交并推送到你的分支
git add codes/
git commit -m "feat: add <队伍名称> character code by <作者>"
git push origin add-my-team-code

# 6. 在 GitHub 页面发起 Pull Request 即可
```

---

## 📦 压缩包规范与 team.json 说明

coco-ww 导出的 `.zip` 文件根目录下包含 `team.json` 与各角色的 Python 脚本：

```text
Aemeath_Augusta_Baizhi_作者_1.0.0.zip
├── team.json        # 队伍元数据配置文件
├── Aemeath.py       # 角色脚本
├── Augusta.py       # 角色脚本
└── Baizhi.py        # 角色脚本
```

`team.json` 数据结构如下：

```json
{
  "name": "Aemeath_Augusta_Baizhi",
  "description": "队伍说明、输出轴循环或使用注意事项",
  "author": "你的昵称或GitHub用户名",
  "version": "1.0.0",
  "team": "Aemeath, Augusta, Baizhi",
  "details": {
    "version": 1,
    "scenes": ["matrix", "tower"],
    "any_slot": false,
    "members": [
      {"char": "Aemeath", "chain": 6, "weapon": "signature", "weapon_name": "", "refine": 1, "er": 125},
      {"char": "Augusta", "chain": 0, "weapon": "other", "weapon_name": "武器名", "refine": 5, "er": 130},
      {"char": "Baizhi", "chain": 6, "weapon": "any", "weapon_name": "", "refine": null, "er": null}
    ],
    "notes": "第一行显示在工坊列表里\n实测、提醒等"
  }
}
```

`details` 是 coco-ww v2.0.2 起导出窗口填的队伍配置：`members` 按 1/2/3 号位排；`scenes` 取 `matrix`（矩阵）、`tower`（深塔）、`wastes`（海墟）、`farm4c`（刷4C）、`general`（通用）；`weapon` 取 `signature`（专武）、`other`（其他，写 `weapon_name`）、`any`（不限，`refine` 为 `null`）；`er` 为 `null` 表示共效不要求；漂泊者多一个 `form`（`spectro` / `aero` / `havoc` / `electro`）。旧版导出的包没有这一项，`description` 照常是完整的说明文字。

---

## 🌐 访问与 API 接口

| 资源 | 访问地址 | 说明 |
| :--- | :--- | :--- |
| **在线静态展示页** | [wk321425/coco-ww-char-code](https://github.com/wk321425/coco-ww-char-code) | 包含搜索、筛选与下载的前端页面 |
| **全量队伍配置接口** | `https://raw.githubusercontent.com/wk321425/coco-ww-char-code/main/teams.json` | 包含所有队伍、角色及下载直链汇总 |
| **单队伍配置接口** | `https://raw.githubusercontent.com/wk321425/coco-ww-char-code/main/teams/<队伍名>.json` | 单个队伍的详细元数据及版本下载列表 |
| **ZIP 文件直链** | `https://raw.githubusercontent.com/wk321425/coco-ww-char-code/main/codes/<文件名>.zip` | 压缩包直接下载链接 |

---

## 💻 本地开发与构建

```bash
# 安装依赖
npm install

# 生成静态页面、teams.json 与 teams/*.json
npm run build
```

---

<br/>

## 🌐 English Documentation

A static repository and download catalog for Wuthering Waves character codes and team configurations.

### Features
- **Auto Parsing & Grouping**: Automatically parses `team.json` within zip files inside `codes/` and groups them by team.
- **Dedicated Team APIs**: Generates individual `teams/<team_name>.json` APIs and a root aggregated `teams.json`.
- **Automated CI/CD**: Automatically builds and deploys to GitHub Pages (`github.com/wk321425/coco-ww-char-code`) on PR merges.
- **Deterministic Builds**: Uses Git commit timestamps to ensure idempotent builds and prevent merge conflicts.

---

### How to Export and Submit a PR (Step-by-Step)

#### Step 1: Export Zip from coco-ww
1. Open coco-ww and go to the **Character Code (角色代码)** page at the top.
2. Select your team in the list on the left and click **Export Selected (导出所选队伍)**:

   ![Step 1: Export Selected](doc/export.png)

3. Fill in the name, author and version, then the team setup (everything is required; **Preview** shows how it will look in the workshop):
   - The three character cards are slots 1/2/3 from left to right (swap them with the slot dropdown). For each character set the **chain**, **weapon** (signature / other with its name / any), **refinement** and **Energy Regen** ("No requirement" if none). Tick **Any slot order** if the order doesn't matter.
   - **Scenes**: Matrix / Tower / Wastes / 4C farming (pick several), or General.
   - **Notes**: the first line shows in the workshop list; add test results and reminders below it.

   Click **Export (导出)** and choose a folder. coco-ww writes `name_author_version.zip` there:

   ![Step 2: Fill Details and Export](doc/export_dialog.png)

---

#### Step 2: Fork, Upload & Open PR (Web UI)
> ⚠️ **Do not use "Add file → Upload files" in this repository directly.** Without push access GitHub shows
> `Uploads are disabled. File uploads require push access to this repository.`
> Fork the repository first, upload to your fork, then open a pull request.

1. Sign in to GitHub, open [this repository](https://github.com/wk321425/coco-ww-char-code), click **Fork** and then **Create fork**. If you forked before, open your fork and click **Sync fork → Update branch** instead:

   ![Step 3: Fork](doc/fork.png)

2. In your fork (`github.com/<your-name>/coco-ww-char-code`), open the **`codes`** folder and click **Add file → Upload files**:

   ![Step 4: Upload files in your fork](doc/upload.png)

3. Drag & drop your `.zip`, keep **Commit directly to the main branch**, and click **Commit changes**:

   ![Step 5: Commit the zip](doc/commit.png)

4. Back on your fork's main page, click **Contribute → Open pull request**:

   ![Step 6: Contribute](doc/contribute.png)

5. Make sure the **base repository** is `wk321425/coco-ww-char-code` and **base** is `main`, then click **Create pull request**. Once merged, GitHub Actions rebuilds the index and the team shows up in the coco-ww workshop within minutes.

---

### API Endpoints

- **Web Portal**: [https://github.com/wk321425/coco-ww-char-code](https://github.com/wk321425/coco-ww-char-code)
- **All Teams Index**: `https://raw.githubusercontent.com/wk321425/coco-ww-char-code/main/teams.json`
- **Individual Team API**: `https://raw.githubusercontent.com/wk321425/coco-ww-char-code/main/teams/<team_slug>.json`
- **Direct ZIP Download**: `https://raw.githubusercontent.com/wk321425/coco-ww-char-code/main/codes/<filename>.zip`
