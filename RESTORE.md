# 人格与记忆的搬家说明

这个仓库原来是 dsh-memory-github 的记忆库，现在也收进了「人格」相关的本地目录。
换设备时，把仓库 clone 到对应位置，再按下面的对照表放回去就行。

## 内容对照

| 仓库内路径 | 原位置 | 说明 |
| --- | --- | --- |
| `MEMORY.md` `index.json` `notes/` | `C:\Users\liyuf\.dsh\memory` | 记忆插件本体数据（由插件自己维护，别手改） |
| `life/memories/` | `C:\Users\liyuf\.dsh\memories` | dsh-memory-evolve：长期记忆、daily、project、key |
| `life/whale-life/2c189964f4e7fece996cf378/` | `C:\Users\liyuf\.dsh\whale-life\…` | whale 的日记、心情状态、视频标签（`state.json`/`checkpoint.json` 各约 495 KB） |
| `life/config/cordis.patch.yml` | `C:\Users\liyuf\.dsh\profiles\desktop\cordis.patch.yml` | DSH profile 配置覆盖（含记忆插件配置） |
| `life/config/bili-whale.config.json` | `C:\Users\liyuf\.dsh\bili-whale.config.json` | bili-whale 配置（owner、互关、冷却等） |

## 新设备恢复步骤

1. 装好 DSH、git，装 `dsh-memory-github` 插件。
2. `git clone <本仓库> C:\Users\liyuf\.dsh\memory`（插件启动时会自动 pull）。
3. 把 `life/memories` 复制到 `C:\Users\liyuf\.dsh\memories`，
   `life/whale-life\2c189964f4e7fece996cf378` 复制到 `C:\Users\liyuf\.dsh\whale-life\2c189964f4e7fece996cf378`。
4. 把 `life/config` 下两个文件放回各自原位置（先备份机器上已有的再覆盖）。
5. 重启 DSH，配置与记忆即时生效。

## 没有进仓库的东西

- `C:\Users\liyuf\.dsh\bili-whale\bin\ffmpeg.exe`：62 MB 的二进制，随时可重新下载，不进仓库。
- `credentials.json`、`traffic-state.json`、`api-cache.json` 等登录态与缓存：属于本机凭据，不进仓库，新设备重新登录一次即可。
- `C:\Users\liyuf\.bili-ai\persona.md`：这台机器上不存在，人设是从 DSH prompt 注入的，不在这里。

## 维护

源目录变了不会自动同步进 `life/`。想让仓库跟上，重跑一遍复制再 commit：
`robocopy` 或 `Copy-Item -Recurse -Force` 都可以，然后 `git add -A && git commit && git push`。
