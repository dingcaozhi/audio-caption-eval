# 音频 Caption 评估

- [在线试听与版本对比](https://dingcaozhi.github.io/audio-caption-eval/)：静态预览，选择仅保存在自己的浏览器，不计入团队票数。
- [Windows 内网主持人安装包](deploy/Caption-Windows-LAN.zip)：完整解压，使用 Python 3.11+，双击 `2-LAN.cmd`，按提示填写获准的内网地址和来源范围。参与者打开主持人提供的网址即可；汇总和导出在内网进行。
- [发布与验收手册（交给 Agent）](GITHUB_PAGES_PUSH.md)

旧版升级前请先停止服务，备份原 data 文件夹，解压到新的独立目录并迁移 data/votes.sqlite3。启用自动同步后，主机会检查 deploy/feed/version.json，增量读取已校验的 JSON 与音频；不会下载执行远程代码。程序本身的升级需单独安装。投票数据库不上传。

本仓库为公开发布产物，不含 Mac 的日志、请求配置和数据生成工程。仅使用允许公开的内容。
