# Audio Caption 发布手册 · 给接手的 Agent

> **可直接转交：** 在 Mac 的 audio-caption 工作目录读取 GITHUB_PAGES_PUSH.md。只发布已经完成并获准公开的评估数据，同时更新 GitHub Pages 和 Windows 增量源。先运行预检，校对新增版本、条数与文件范围；收到用户推送授权后执行正式发布。不要生成新 Caption、修改 Prompt、上传配置或投票库。分别回报 Git、Windows 数据源、Pages 三项验收结果，未通过的单独说明。

## 先分清两个网址

- GitHub Pages 是**静态试听与对比**：https://dingcaozhi.github.io/audio-caption-eval/ 。赞踩标记只在当前浏览器保存，不汇总，不需要外部投票服务。
- 团队评估使用 Windows 主持人提供的内网网址。服务启动后，若启用了自动同步，约每 60 秒读取一次 GitHub 数据清单，按需下载有变化的 JSON 和新音频。页面提示后刷新。投票与统计留在公司主机，不上传。
- 目标是公开仓库 dingcaozhi/audio-caption-eval，origin/main。禁止发布不允许公开的音频、Prompt、对话和回答。只有 GitHub 发布仓库副本、没有 Mac 源工程时，不能从零生成新版本。

## 日常发布：已有新 Caption

在原 Mac 项目根目录执行。当前工作区位于桌面 work/code/audio-caption；若路径不同请按实际情况调整。每个命令都要检查退出码，失败即停。下列代码块假设使用同一个 shell。

```bash
cd "$HOME/Desktop/work/code/audio-caption" || exit 1
PY="$HOME/miniconda3/envs/py311/bin/python"
git -C github_pages status -sb
git -C github_pages log -1 --oneline
"$PY" -B windows-lan/publish.py
```

最后一条是只读预检，不会 push。核对打印的新增回答、版本、音频名和提交范围。若报告本地 HTML 与日志不一致，先查清原因。只在确认主日志是需要发布的数据且本地页面无手工改动时，才重新生成：

```bash
"$PY" -B scripts/render_log_html.py --mask-base-url
"$PY" -B windows-lan/publish.py
```

主数据是 scripts/gemini_audio_search.log 和 test_audio/。独立实验目录里的结果必须经人工审核、去重后合入主日志；没有入主日志就不会发布。发布时保留原记录，不重新编号。Windows 只包含有效回答，静态页保留历史错误，二者记录总数可能不同。

有变化且用户已明确同意公开时执行下列命令，或双击 Mac 根目录「发布内网评估.command」。看到确认提示后再输入 y；回车取消。不要将确认输入硬编码在无人值守脚本中。

```bash
"$PY" -B windows-lan/publish.py --publish
```

此命令检查仓库、历史记录、文件内容和远端 HEAD，按需写入、指定路径暂存、提交及正常推送，并复查远端 main。不要先执行 pages_sync.py prepare，避免把工作区变成未提交状态。若无变化，不创建空提交。推送成功后先通知用户，再验收。

## 仅当 Windows 主程序或界面改变时

普通新增音频或 Prompt 版本不重打 ZIP。若需要更新主持人软件，在预检和用户确认的前提下运行以下命令（打包需要 Node、Python 3.11 和 windows-lan 中随附的 Waitress wheel）。如果评估页模板也有变化，先重新生成本地 HTML。

```bash
"$PY" -B windows-lan/build.py
"$PY" -B windows-lan/test_votes.py
"$PY" -B windows-lan/test_update.py
"$PY" -B windows-lan/publish.py --installer
# 确认上述全部通过且确实要更新安装包时，才执行下一条：
"$PY" -B windows-lan/publish.py --installer --publish
```

只允许发布 index.html、test_audio/ 中新增的引用音频、deploy/feed/version.json、按摘要命名的分片；仅明确升级程序时再包含 deploy/Caption-Windows-LAN.zip。文档单独审核提交。不要上传 scripts/、logs/、原始配置、Windows data/、浏览器标识、数据库或凭据。不要使用 git add . 或强推。

## 验收

```bash
git -C github_pages status -sb
git -C github_pages rev-parse HEAD
GIT_TERMINAL_PROMPT=0 git -C github_pages ls-remote origin refs/heads/main
"$PY" -B windows-lan/publish.py
"$PY" -B scripts/pages_sync.py verify
```

本地 HEAD 与远端 main 应一致；日常预检应无待发变化。verify 检查 Pages 首页逐字节一致、无远程投票请求，以及所有音频的前 64 字节。再按下面的命令独立检查 Windows 数据源（不会写入投票）：

```bash
"$PY" -B - <<'PY'
import sys, json
from pathlib import Path
sys.path.insert(0,'windows-lan')
from lan_feed import download, INDEX, MAX_PART, sha
raw=download(INDEX,1024**2)
if raw != (Path('github_pages')/INDEX).read_bytes(): raise SystemExit('清单尚未匹配')
meta=json.loads(raw)
for h in meta['parts']:
    if sha(download('deploy/feed/'+h+'.json',MAX_PART))!=h: raise SystemExit('分片不一致')
print('清单与数据分片已验证',len(meta['parts']),len(meta['audio']))
PY
```

检查通过表示远端内容已就绪，不等于某台公司电脑已经下载。若要确认 Windows 实际更新，请主持人检查窗口版本和数据条数，或用 4-Update.cmd 主动检查。

## 异常处理

- Git 返回 session ID：继续等待同一个进程。连接中断时先确认是否仍在推送，再查远端 HEAD。若本机保留 windows-lan/.pending-push，保留它，核对提交后重跑同一发布命令；工具会优先处理待确认提交。不要重复建提交。
- 仓库脏、来源不明的提交、远端领先、同名音频不同、旧数据被重写：停止并报告，不能自动覆盖、reset、clean、rebase 或强推。禁止打印或索要 Token。仅网络异常可有限重试，身份/权限错误交由用户处理。
- Git 成功但 Pages 或清单仍是旧内容：等 15、30、60 秒重新验收，不重复发布。分别报告失败文件、错误类型和已成功的部分。
- 更新后旧 Windows 主程序仍不刷新：旧快照包没有同步能力，需要主持人手动升级一次。先停服务并备份 data，解压新包到独立目录，再复制原 data/votes.sqlite3，双击 2-LAN.cmd 并启用自动同步。切勿提交 data 目录。
