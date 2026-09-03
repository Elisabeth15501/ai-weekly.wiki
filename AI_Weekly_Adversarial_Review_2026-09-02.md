# ai-weekly 对抗式代码审查（第二轮 · 2026-09-02）

> 审查对象：`scripts/aiweekly/{insights,market,leaderboard,leaderboard_fetch,leaderboard_sources,render}.py`、`scripts/{generate_site,publish,refresh_deploy,deploy_ghpages}.py`、`delivery/{feishu_bot,feishu_connector}.py`
> 方法：critical-code-reviewer（零容忍视角），逐文件精读 + 恶意输入假设。
> 与旧审查（`AI_Weekly_Adversarial_Review.md`，2026-08-10）的关系：**旧审查已覆盖 HTML 存储型 XSS（H1/H2）并修复**；本轮聚焦其**未覆盖的分发链路与自动化**——飞书卡片、凭据推送、脏数据健壮性。结论：HTML 面安全；**分发与部署链路有必须修的坑**。

---

## Summary（BLUF）

引擎核心质量高（区域感知回退、凭据不落盘、校验 24/24、HTML 已 `html.escape`）。但**分发链路（飞书卡片）和自动部署的静默降级**两块有确定性 bug。最严重的不是代码崩，而是**你以为每日在刷新的实时榜其实从没推上去**（`refresh_deploy` 在非 Windows 环境静默退化成"请手动 push"）。

---

## Critical Issues（Blocking）

**C1 · 飞书卡片未转义不可信 RSS 内容（`delivery/feishu_bot.py`）**
- `_md_escape()` 定义在 32–41 行，**全仓库零调用**（grep 仅有定义 + pyc）。它本该做的转义从没发生。
- `build_headline_card` 把 `title`/`summary` 直接拼进 `lark_md`：
  - 头条链接 `f"[{title}]({url})"`（87 行）——若 `title` 含 `]`/`[` 或 `url` 含 `)`/空格，markdown 链接断裂，整段渲染乱掉。
  - `summary` 经 `_truncate` 后原样进 `_..._`，含 `_`/`*` 即被飞书当成*斜体/粗体*。
- 失败模式：某条新闻标题带 `_`（如 "GPT-5_Pro"、"a_b_test"）或部分匹配 `*` → 卡片排版错乱；极端情况链接语法破坏导致该 `div` 元素渲染失败。
- 修复：构造前对 `title/summary` 做 lark_md 转义（转义 `[ ] ( ) * _ ~ \`` 为字面量，或加 `\` 前缀），URL 做合法性校验/`urlencode`；删掉无用 `_md_escape` 或在全路径接入（注意它现在实现也是错的，见 N1）。

---

## Required Changes

**R1 · `publish.py:73` 排序时 `float(score)` 无保护 → 脏数据直接崩**
```python
ranked = sorted(items, key=lambda x: float(x.get("score") or 0), reverse=True)
```
`x.get("score") or 0` 只对 `None/0/""` 兜底；若 `score` 是 `"N/A"`、`"high"` 这类**真值字符串**，`float()` 抛 `ValueError`，`build_report` 整体崩溃、推送失败。
注意：73 行下方 76–79 行对单条 `score` 有 try/except，**两处不一致**——排序这步漏了。
修复：
```python
def _safe_score(x):
    try: return float(x.get("score") or 0)
    except (TypeError, ValueError): return 0.0
ranked = sorted(items, key=lambda x: _safe_score(x), reverse=True)
```

**R2 · 关键词 6 槽截断吃掉 P2 保送词（`publish.py:105-109` + `feishu_bot.py:122`）**
```python
keywords = [k.get("term","") for k in (report.get("keywords") or []) if k.get("term")][:6]
```
硬截断 `[:6]`。你专门做的 P2「牛来保送」机制只保证牛来**进列表**，但默认词频排序下它排 7–8，到卡片被截掉——**P2 在飞书分发链路里实际不可见**。我这次用「重新生成 `insights.json` 时把牛来排到首位」绕过，但脚本本身是错的。
修复：截断前先按 `_PRIORITY_ALIASES` 重排，或 publish 接收已排好序的 keywords。

**R3 · `refresh_deploy.py:70-73` 把 PAT 写进进程命令行参数**
```python
["git", "-c", f"url.https://{user}:{token}@github.com/.insteadOf=https://github.com/", "push", ...]
```
token 出现在 `argv` → 多用户/共享主机上任何本地用户都能用 `ps`/`/proc` 读到 PAT（泄露即全仓库可写）。当前是你单机 Windows，风险低，但**一旦搬到 CI/共享 runner 就是明文泄密**。
`_run` 那层不会打印 token（push 是单独 `subprocess.call`，没走 `_run`），这点做对了；但 argv 暴露仍在。
修复：改用 `GIT_CONFIG_COUNT`/`GIT_CONFIG_KEY_*` + `GIT_CONFIG_VALUE_*`（仍进环境，但比 argv 好），或临时 `GIT_ASKPASS` 脚本从 stdin/环境变量读 token，绝不把 token 放进可见字符串。

**R4 · `refresh_deploy.py:54-58` Windows-only 凭据 + 静默退化 → "实时榜"可能从未真正部署**
`git-credential-wincred` 只在 Windows 存在。每日自动化 `b318cad6` 跑这个脚本：若自动化运行环境不是带 Windows 凭据管理器的那台机器（Linux runner、其他用户上下文），`git-credential-wincred get` 抛异常 → 被 `except` 吞掉 → 返回 `False` → 打印"请手动 `git push origin gh-pages`"然后 **exit 0**。
后果：你以为每日在刷新实时榜，实际上**本地 gh-pages 提交了但从没推上去**，Pages 永远是第一次那版。典型的"假装在跑"式静默失败。
修复：① 在自动化说明里明确它**必须绑定那台 Windows 机器**运行；② 加多 fallback（env `GITHUB_TOKEN`、ssh-agent）；③ 推不出去时**非零退出 + 明确告警**，而非吞成 exit 0 让人误以为成功。

**R5 · 排行榜 `canon_key`/`_norm_model` 后缀剥离过激进 → 模型去重碰撞**
根因：你上次手补 `glm-5.3`/`glm-5.3-flash` 别名，正是因为 `_norm_model` 把 `-flash` 当变体后缀剥掉，使 `GLM-5.3` 与 `GLM-5.3-Flash` 撞成同一 `glm53`。这是**打地鼠式修复**——任何 "Base" + "Base-Suffix" 新组合（如未来 `Qwen3` vs `Qwen3-Max`、`Hy4` vs `Hy4-preview`）都会再撞，每撞一次手改 `model_aliases.json`。
修复：要么让 `canon_key` 后缀感知（保留区分 token，如 `glm53~flash`），要么把"已知需区分家族"集中进别名并**在 CI 加一条自动检测碰撞的测试**，别靠人工发现。

**R6 · `feishu_connector.py:123` 整张卡片 JSON 当一个 `--content` argv 传**
```python
cmd = [node, run_js, "im", "+messages-send", target_flag, target_value,
       "--msg-type", "interactive", "--content", card_json]
```
Windows `CreateProcess` 命令行上限约 **8191 字符**。满配卡片（5 头条 + 3 看点 + 各自 summary + 受众）JSON 很容易逼近甚至超过，导致 spawn 失败、发送无提示报错。
修复：卡片 JSON 经**临时文件或 stdin** 传给 lark-cli，而非 argv。

---

## Suggestions

**S1 · `insights.py:474-489` 优先级别名插入逻辑绕且脆弱**
`present` 在插入前从 `ranked` 算一次、插入后再 `present.add(...)`，再 `ranked = ranked[:top_n]`——可读性差、易在后续改动引入 off-by-one。建议抽成 `def _apply_priority_alias(ranked, cands, top_n)` 并单测覆盖。

**S2 · `leaderboard_sources.py` 抓取累计延迟**
各源 timeout 40–120s（已确认有 timeout，不会死挂），但 7 个源串行最长可达 ~10 分钟。建议并发 fetch + 单源失败隔离，避免一个慢源拖垮整份周报生成。

**S3（已澄清，非问题）· HTML XSS**
旧审查 H1/H2 已修复：`render.py` 对 LEAD、URL、JSON blob 均做了 `_json_script_safe`/`_safe_url`/`escapeHtml`，新闻 title/summary 经 JS `escapeHtml` 渲染。本轮未再发现 HTML 注入点。✅

---

## Noted（顺手记）

**N1 · `_md_escape` 的零宽空格 hack 本身就是错的（`feishu_bot.py:40`）**
```python
out = text.replace("**", "\u200b**\u200b")  # 保护成对加粗
```
只插零宽空格、不转义单 `_`/`*`，既护不住真想护的，又往文本塞不可见字符（影响搜索/复制）。且它根本没被调用（见 C1）。直接重写成真正的 lark_md 转义器，或在 C1 修复里一并替换。

**N2 · `publish.py:212` 推送异常 `except Exception ... # noqa: BLE001`**
best-effort 上报没问题，但你们自己的 `validate_report.py` 会查"裸/过宽 except"——这类 `# noqa` 应配一条"为何必须吞"的注释，否则风格检查迟早报。

---

## Verdict

**Request Changes.** 无致命逻辑错误，但 C1（飞书卡片未转义）与 R4（自动化静默不推）会在真实使用里咬人；R1/R2 是脏数据/特性失效的确定性 bug。建议先修 C1、R1、R2、R4，其余排期。

## Next Steps

1. 我可以直接出补丁：C1（lark_md 转义器 + 全路径接入）、R1（safe_score）、R2（保送词优先截断）、R4（多 fallback + 推失败非零退出）。
2. 也可先就单条（如 C1 或 R4）讨论取舍再动手。
3. 要不要我把上述修复落成一个 branch 提交，方便你 review 后合？
