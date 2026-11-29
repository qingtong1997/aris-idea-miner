# aris-idea-miner

一个可在 Claude Code 和 Codex 使用的学术选题 skill。它把 A+B、老问题新解与异常驱动的选题方式接到 [ARIS](https://github.com/wanshuiyin/Auto-claude-code-research-in-sleep) 的文献调研、独立查新、小实验和复议阶段。适合端云协作、多智能体以及其他已有成熟基线的方向。

## 调用

在 Claude Code 的研究项目会话中输入：

```text
/aris-idea-miner 快筛端云协作。请独立找成熟瓶颈和新工具，优先考虑 A+B 与老问题新解。只查文献，最后允许零个候选。
```

进一步深入时可以这样写：

```text
/aris-idea-miner 接续上轮报告，只对前两题做系统查新。优先检索去掉 Agent 术语后的经典方法，列明最近邻、可验证差异和最便宜的判别实验。
```

Codex 中用 `$aris-idea-miner` 加同样的请求。默认协作偏好为 Haiku 5.5 出题和拍板，Codex 整理材料，GPT-6.2 Astra xhigh 审核；这些角色须由当前宿主实际提供。要用 Haiku 主持，可在已配置该模型的终端运行 `claude --model claude-haiku-5-5`，再输入上面的命令。该模型 ID 须与供应商配置一致。在 Claude Code 中使用外部 Codex 审稿需要可用的 reviewer 后端，在 Codex 中使用 Haiku 需要可调用的 Claude 客户端。下载 skill 本身不会开通模型服务。

## 安装和更新

仓库根目录就是 skill 目录。可将仓库直接克隆到 `~/.claude/skills/aris-idea-miner`，或克隆到 `~/.codex/skills/aris-idea-miner`。私有仓库需要对仓库有读取权限的 GitHub 账号。已有开发工作区时，推荐让两个客户端指向同一份克隆。

下面是 Windows PowerShell 示例。在仓库根目录中执行，只为尚未安装的客户端创建目录联接：

```powershell
$source = (Resolve-Path '.').Path
if (!(Test-Path -LiteralPath (Join-Path $source 'SKILL.md'))) { throw '请在 skill 仓库根目录运行' }
foreach ($client in @('.claude', '.codex')) {
    $parent = Join-Path (Join-Path $env:USERPROFILE $client) 'skills'
    New-Item -ItemType Directory -Force -Path $parent | Out-Null
    $link = Join-Path $parent 'aris-idea-miner'
    if (!(Test-Path -LiteralPath $link)) {
        New-Item -ItemType Junction -Path $link -Target $source | Out-Null
    }
}
```

macOS 和 Linux 可用目录符号链接。在仓库根目录执行：

```sh
mkdir -p ~/.claude/skills ~/.codex/skills
for parent in ~/.claude/skills ~/.codex/skills; do
  target="$parent/aris-idea-miner"
  if [ ! -e "$target" ] && [ ! -L "$target" ]; then ln -s "$PWD" "$target"; fi
done
```

在新的研究项目会话中调用。维护时在仓库根目录编辑、提交和推送，获取远端更新用 `git pull --ff-only`。联接或符号链接安装会随工作副本一起更新。

## 文件

- [SKILL.md](SKILL.md) 包含触发条件、流程、模型分工和交付标准。
- [查新与证据](references/search.md) 给出跨领域查重方法及证据字段。
- [先导与复议](references/pilot.md) 说明怎样冻结判别实验、解释阴性与未定结果。
- 可搭配独立安装的 ARIS。此仓库维护自己的调研指令，通过宿主调用已安装的 ARIS 阶段。研究报告应保存在当前研究项目中。
