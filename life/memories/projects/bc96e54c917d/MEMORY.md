[2026-11-23 13:49] B站刷视频项目候选：dsh-bili-whale(0.4.6，npm 无原版，需 GitHub 源码/镜像 mino-bili-whale 0.4.6 或 safever 0.4.9) + dsh-bili-whale-dashboard（日记后台）。关键分叉：单号能否自己给自己发 B站私信（bilitoolkit bili_send_message 待实测），决定推送形态。
§
[2026-11-23 14:20] 环境事实：desktop profile package.json 里 dsh-bili-whale 为 github: 固定 commit f1847ff；Web GUI 端口已变 1272（DSH 已重启）；pwsh 在 workspace-write 下仍因 E:\A-trail ACL 失败无法启动，连只读命令也需 danger-full-access。
§
[2026-11-23 14:24] ffmpeg 决策待定：用户倾向装。若只服务 bili-whale，放 ~/.dsh/bili-whale/bin/（静态版）；若想全局用则 winget 装 PATH 并重启 DSH。注意文本模型看不了图，抽帧路效益低。
§
[2026-11-23 14:38] ffmpeg 已就位（~/.dsh/bili-whale/bin/ffmpeg.exe，2018 构建）；已知局限：不支持 AV1 解码，B 站 AV1 视频抽帧可能失败，HEVC/AVC 正常；以后升级需 BtbN/gyan 最新静态版（当前网络下不可达）。
