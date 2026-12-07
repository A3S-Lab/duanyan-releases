<p align="center">
  <a href="https://a3s-lab.github.io/duanyan-releases/"><img src="https://a3s-lab.github.io/duanyan-releases/wordmark.svg" alt="书生·端砚" width="320"></a>
</p>

<h3 align="center">懂科研的 AI 伙伴</h3>

<p align="center">
  聚合五大执行引擎与异构多智能体协作，贯通本地数据、远程集群、实验仪器与命令行，<br>
  从提出问题到交付结论，每个科学发现都有据可查。
</p>

<p align="center">
  <a href="https://github.com/A3S-Lab/duanyan-releases/releases/latest"><img src="https://img.shields.io/github/v/release/A3S-Lab/duanyan-releases?label=%E6%9C%80%E6%96%B0%E7%89%88%E6%9C%AC&color=0169CC" alt="最新版本"></a>
  <img src="https://img.shields.io/badge/macOS%20%C2%B7%20Windows%20%C2%B7%20Linux-%E6%A1%8C%E9%9D%A2%E7%AB%AF-555" alt="macOS · Windows · Linux">
  <img src="https://img.shields.io/badge/%E7%A7%91%E5%AD%A6%E6%8A%80%E8%83%BD-886-0169CC" alt="886 个科学技能">
  <img src="https://img.shields.io/badge/%E5%AE%9E%E9%AA%8C%E8%AE%BE%E5%A4%87-32%2B-0169CC" alt="32+ 台实验设备">
</p>

<p align="center">
  <a href="https://github.com/A3S-Lab/duanyan-releases/releases/latest"><b>下载最新版</b></a> ·
  <a href="https://a3s-lab.discovery.intern-ai.org.cn/apps/science-discovery/"><b>在线体验</b></a> ·
  <a href="https://a3s-lab.github.io/duanyan-releases/"><b>项目主页</b></a> ·
  <a href="https://a3s-lab.github.io/duanyan-releases/manual.html"><b>用户手册</b></a> ·
  <a href="https://github.com/A3S-Lab/duanyan-releases/releases"><b>更新日志</b></a>
</p>

<p align="center">
  <a href="https://a3s-lab.github.io/duanyan-releases/"><img src=".github/homepage.png" alt="端砚：异构多智能体深度攻关耐旱位点" width="900"></a>
</p>

---

## 为什么是端砚

科研里的 AI 常常停在“给建议”：代码要自己跑，文献要自己核，集群作业要自己盯。端砚把这些都接过来——
说清楚研究问题，它先拟计划，拿不准时先问你，然后**调用真正的科学软件把结果算出来**，一直做到交付，
回答里的每个论断都连着原文、运行记录和结果文件。

- **本地数据优先**：数据、文献、知识库和对话都留在自己电脑上，需要算力时才交给你的服务器
- **五引擎异构协作**：Codex、Claude Code、Pi、a3scode、dsh 各用所长，独立门禁复验交付
- **干湿闭环**：本机分析、集群计算、仪器测量接进同一个任务，结果回到本机进入下一轮
- **开箱即用**：13 个学科科学包、886 个市场技能、38 个 MCP 服务，Python、R、PLINK 等按需自动安装
- **随处可用**：桌面应用、终端对话界面和 `duanyan-cli`，还能被 Codex / Claude Code 直接调度

## 一个对话，四种场景

<table>
  <tr>
    <td width="50%" valign="top">
      <img src=".github/readme/scene-analysis.gif" alt="数据分析：株高 GWAS 与基因组预测">
      <p><b>数据分析</b>　“对株高做 GWAS，再用 GBLUP 估计育种值，五折交叉验证。”端砚依次调用 plink2、GCTA、HIBLUP，给出显著位点和预测精度，每一步都可复查。</p>
    </td>
    <td width="50%" valign="top">
      <img src=".github/readme/scene-agents.gif" alt="多智能体：耐旱位点深度攻关">
      <p><b>多智能体</b>　<code>/boost</code> 让 Codex 出初稿、Claude Code 在干净上下文里独立质询、Pi 定向修复、dsh 门禁复验，讨论记录和代码差异全部归档。</p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <img src=".github/readme/scene-remote.gif" alt="远程算力：集群上跑 1000 次置换检验">
      <p><b>远程算力</b>　“在集群上用 8 张 A100 跑 1000 次置换检验。”上传、提交 Slurm、远端清理先请你确认，跑完自动回到这条对话。</p>
    </td>
    <td width="50%" valign="top">
      <img src=".github/readme/scene-lab.gif" alt="自主实验台：Cu2+ 标准曲线">
      <p><b>自主实验台</b>　“配 5 个浓度梯度的 Cu²⁺ 标准溶液，测 520 nm 吸光度。”天平、注射泵、移液机器人、光谱仪按计划逐步调用，读数全程记录。</p>
    </td>
  </tr>
</table>

## 异构多智能体，协同攻克科研难题

<p align="center"><img src=".github/readme/agents-teamwork.gif" alt="长程工程：需求契约、里程碑与门禁验收" width="860"></p>

选一个协作模式，端砚自动编排不同引擎与模型，隔离写入边界，独立门禁把关交付。

| 模式 | 适合 |
| --- | --- |
| **蜂群** `/swarm` | 多路并行调研，结果汇入共享讨论板 |
| **子智能体** `/subagent` | 把一个子任务隔离委派出去 |
| **深度攻关** `/boost` | 难题需要独立质询、定向修复和复验 |
| **长程工程** `/teamwork` | 长周期工程：需求契约、里程碑快照、对抗门禁、合并交付 |
| **假设锦标赛** `/tournament` | 多轮生成、审稿、两两对局与进化，给出假设排名和研究综述 |

- **成员各选引擎与模型**：Codex 写分析、Claude Code 质询、Pi / dsh 跑验证
- **四级写入隔离**：只读、独立沙箱、独占文件、`git worktree`；成员在独立副本改文件，逐行审查后再合入
- **独立对抗门禁**：每个里程碑由干净上下文的 Critic / Auditor 复验
- **后台照常推进**：主回合结束后成员继续工作，审批、提问和完成都会发桌面通知
- **专家档案复用**：自动发现 `.agents/agents/*.md`，一键套用团队模板

## 本机、集群、实验台，一线贯通

分析在本机，计算上集群，测量交给仪器，结果再回到本机进入下一轮。端砚把整个闭环接进同一个任务，数据和记录一路跟着走。

<p align="center"><img src=".github/readme/connect.png" alt="本机分析、集群计算、仪器测量的闭环" width="860"></p>

### 本地研究，远程计算

<img src=".github/readme/cloud.png" alt="远程资源面板" width="400" align="right">

- 读取 `~/.ssh/config`，已有主机直接出现，GPU、CPU、内存和磁盘占用一眼看清
- 支持 Slurm：分区、机时账号、walltime 写进主机说明，提交作业时照着来
- 删文件、结束进程前列出命令和影响范围，等你点头
- 训练、比对跑完或失败，端砚自动回到原对话接着处理
- 连接 MinIO、Ceph、AWS S3、阿里云 OSS、腾讯云 COS、华为云 OBS，只把选中的文件取进任务

<br clear="right">

### 直接操作实验仪器

<img src=".github/readme/lab.png" alt="自主实验台" width="400" align="right">

- 6 类实验台、32+ 台设备、412 个设备工具：天平、移液机器人、光谱仪、恒电位仪、质谱、示波器、锁相放大器……
- 协议覆盖 SCPI、Modbus、EPICS、SiLA2，内置 PyLabRobot 等仿真台，离线也能验证流程
- 按计划逐步完成称量、配液、滴定和测量，限幅由设备端强制
- 每次设备调用的参数和读数都有记录，可回放、可复核

<br clear="right">

## 专业科学软件与技能市场，开箱即用

<img src=".github/readme/packs.png" alt="已接入的科学软件与数据库" width="420" align="right">

**13** 个学科领域 · **886** 个市场科学技能 · **299** 个内置技能 · **38** 个 MCP 服务

- **按学科整理成科学包**：生物育种、生物信息、化学信息、多组学、质谱分析、临床研究、材料科学、地球科学、神经科学、物理、数学、统计、科研方法
- **专业软件按需安装**：HIBLUP、GCTA、PLINK 2、Beagle、BLAST、BWA、AlphaFold、ESM、RDKit、pymatgen、Qiskit、Astropy……
- **数据源直接可查**：PubMed、arXiv、Semantic Scholar、OpenAlex、UniProt、Ensembl、KEGG、Reactome、ChEMBL、Materials Project……
- **技能市场**：接入 SkillsWiki，中文描述任务即可检索，0.4 秒一键安装，输入 `@` 即用
- **一键优化**：流式改写你的问题，并推荐还没装的技能

<br clear="right">

## 每个结论都有据可查

<img src=".github/readme/evidence.png" alt="引用连着原文段落" width="440" align="right">

- 回答里的每个论断都连着出处：知识库里的那一节原文、哪次运行、哪个结果文件
- 独立文献检索页并行查询 Crossref、PubMed、arXiv、bioRxiv、OpenAlex，引用可核验原文
- 知识库直接导入 PDF 与 Office 文件夹，检索结果带页码
- 交付前逐项核对数据和方法，写明哪些已确认、哪些仍需你判断
- 工作区检查点可对比、可恢复；蛋白三维结构可交互查看

<br clear="right">

## 终端与命令行

<img src=".github/readme/cli-team.gif" alt="duanyan-cli 调度多智能体团队" width="440" align="right">

桌面版自带命令行，复用内置运行时，不用另装 Node.js。

- **终端对话**：在任意目录敲 `duanyan`，就以这个目录为工作区开始对话；`/team` 组建团队，`Alt+S` 打开团队看板
- **脚本调度**：`duanyan-cli` 输出 JSON 事件流，可 `--detach` 后台续跑，适合接进自动化流程
- **接进外部智能体**：一条命令装成 Codex / Claude Code 的 Skill，在外部对话里直接指挥端砚的工作区、团队、集群与仪器
- **任务双向互导**：桌面任务可交给外部智能体，CLI 跑完的任务也能导回桌面继续审阅

<br clear="right">

```bash
duanyan                                          # 终端对话界面
duanyan-cli doctor                               # 检查与桌面端的连接
duanyan-cli agent-skill install --agent codex    # 或 --agent claude
```

## 引擎与模型

| | |
| --- | --- |
| **执行引擎** | Codex、Claude Code、Pi、a3scode、dsh（DeepSeek Harness） |
| **模型服务** | DeepSeek、OpenAI、Claude、阿里云百炼、智谱、Kimi（API 或订阅），以及自建的兼容接口 |
| **复用订阅** | 本机已登录的 Codex、Claude Code 可直接使用；团队成员没配 API Key 时自动用本机订阅 |

## 下载安装

| 平台 | 安装包 |
| --- | --- |
| macOS（Apple 芯片） | `.dmg` |
| Windows 10 / 11 x64 | `Online-Setup-….exe`（在线安装器）、`Setup-…-x64.exe`（完整安装版）或 `Portable-…-x64.exe`（免安装） |
| Linux x86_64 | `.AppImage` 或 `.deb` |

- 海外用户在 [Releases](https://github.com/A3S-Lab/duanyan-releases/releases/latest) 下载；国内用户推荐从[项目主页下载区](https://a3s-lab.github.io/duanyan-releases/#download)走 A3S Lab 镜像
- 各平台的最新可用版本以项目主页为准
- 安装版在「设置 → 关于」一键检查并自动更新；便携版回到这里下载新版

## 三步开始

1. **接入模型**：在「设置 → 模型」添加一个模型服务，或直接复用本机已登录的 Codex / Claude Code
2. **选择工作文件夹**：数据、代码、图表和结果文件都放在这里
3. **描述你的问题**：上传数据后直接说研究目标；不确定怎么写时点「一键优化」

更多用法见[用户手册](https://a3s-lab.github.io/duanyan-releases/manual.html)。

## 常见问题

<details>
<summary><b>我的数据会传到哪里？</b></summary>

工作文件保存在本机。使用远程模型、在线检索或外部服务时，相关内容会发给你配置的服务。处理敏感数据前，请先确认单位的要求。
</details>

<details>
<summary><b>不知道该用哪种多智能体模式？</b></summary>

直接用默认的单智能体即可。需要多路并行调研选 `/swarm`；只想隔离委派一个子任务选 `/subagent`；难题需要独立质询和复验选 `/boost`；长周期工程选 `/teamwork`。
</details>

<details>
<summary><b>没有集群或实验仪器也能用吗？</b></summary>

可以。数据分析、文献调研和知识库都在本机完成；集群和仪器是按需接入的。实验台内置 PyLabRobot 等仿真台，没有真机也能先验证流程。
</details>

<details>
<summary><b>怎么在 Codex 或 Claude Code 里调用端砚？</b></summary>

安装桌面版后 `duanyan-cli` 会自动配置好。运行 `duanyan-cli agent-skill install --agent codex` 或 `--agent claude`，外部智能体就能操作端砚的工作区、科学包、多智能体团队与实验仪器。
</details>

---

<p align="center">上海人工智能实验室 · 书生·端砚</p>

<sub>本仓库只存放桌面端安装包，源码保持私有；Release 附带的 Source code 压缩包只含本 README。安装包由源码仓库的发布脚本镜像到这里，请勿手工改动。项目主页的版本号、更新内容和下载链接由 GitHub Actions 在每次 Release 发布后自动刷新。</sub>
