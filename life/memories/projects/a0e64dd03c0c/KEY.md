[2026-11-24] [summary:dm 正文含全角左双引号会被截断，--dry 字数可预警]
bili.mjs dm --msg 正文里若出现全角左双引号 “ (U+201C)，会被截断在该字符之前：实发 110 字只收到 38 字（回执 7711739666060903674 只到「日记里那句」）。实测 "AAA“BBB”CCC" 只发出 "AAA"。写正文避免 “ ” 「」等引号，或不加引号；--dry 的「正文 N 字」可先看出截断。
§
[2026-11-24] [summary:私信分享的 BV target 必须写在正文里；全角引号会截断正文]
bili-whale 私信分享：target 取 --msg 正文里的 BV 号（tools/commands/dm.mjs:62），正文必须带 BV，否则退回 dm:<mid>、同一视频 7 天去重失效；--target 只喂限额闸。另：dm 正文含全角左双引号 U+201C 会被截断在该字符前。
§
[2026-11-24] [summary:两套记忆插件并存：memory-evolve 与 memory-github，互不同步]
desktop profile 现并存两套记忆插件：dsh-memory-evolve（memory/dtodo 工具，daily/project/key 三轨，注入 target=key）与 dsh-memory-github 0.4.5（memory_write/search/core/list 等，数据落 C:\Users\liyuf\.dsh\memory，MEMORY.md 每轮注入，local 后端）。两者互不同步，写记忆别当成同一个库。GitHub 后端需 git（本机未装）+ 私有仓库 + cordis.patch.yml 里 backend/remote，改完要重启 DSH。
