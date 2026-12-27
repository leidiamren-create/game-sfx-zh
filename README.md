# 游戏音效素材库 · Game SFX ZH

按使用场景分类的 **926 条 CC0 游戏音效**，同时提供中文搜索、JSON 目录和供 AI 读的技能。音频来自 Kenney 五套原包和 Juhani Junkala（SubspaceAudio）的 512 Retro SFX。不是 BGM 库。

## 使用

1. 解压 `cc0-audio-kenney.zip`、`cc0-audio-retro.zip` 和 `ai-skill-and-licenses.zip` 到仓库根目录，使目录结构为 `audio/类别/文件名`。
2. 用 Python 3.9+ 搜名字、用途或类别，不需要 API 密钥、额外依赖或网络：

```bash
python game-sfx-library/scripts/sfx.py search "打击碰撞 metal" --limit 6
python game-sfx-library/scripts/sfx.py search --category 脚步
python game-sfx-library/scripts/sfx.py copy "搜索结果里的 id" --into ./my-game/audio
python game-sfx-library/scripts/sfx.py verify
python game-sfx-library/scripts/sfx.py references
```

AI/Codex 可以直接读取 `game-sfx-library/SKILL.md` 调用命令；如需全局发现，可把整个技能目录复制进 Codex 技能目录，设置 `GAME_SFX_ROOT` 为解压后的仓库绝对路径。标签基于原文件名，最终请试听确认。

## 来源及许可

- Kenney：[Interface Sounds](https://kenney.nl/assets/interface-sounds)、[Impact Sounds](https://kenney.nl/assets/impact-sounds)、[Digital Audio](https://kenney.nl/assets/digital-audio)、[Sci-fi Sounds](https://kenney.nl/assets/sci-fi-sounds)、[RPG Audio](https://kenney.nl/assets/rpg-audio)。
- Juhani Junkala / SubspaceAudio：[512 Sound Effects (8-bit style)](https://opengameart.org/content/512-sound-effects-8-bit-style)。
- 音频逐条标记 [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/)，保留原许可文件（原包有提供时）、作者、原文件名及出处。未转换音频，按文件内容去重。
- [効果音ラボ](https://soundeffect-lab.info/agreement/)和 [The Sounds Resource](https://sounds.spriters-resource.com/page/help/) **只列原站页面**。前者禁止素材再分发、直链、AI 训练；后者没有原游戏版权所有者的授权可转给使用者。不把这两站素材混入下载包或 AI 选音池。
