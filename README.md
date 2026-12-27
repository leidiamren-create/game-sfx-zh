# 游戏音效素材库 · Game SFX ZH

收录 **1,031 条 CC0 游戏音效**，按用途分为 11 类。附中文目录、离线检索脚本和 AI 调用技能，不含背景音乐。

## 音效分类

| 分类 | 数量 | 适用场景 |
| --- | ---: | --- |
| 打击碰撞 | 151 | 命中、碰撞、材质撞击 |
| 脚步 | 45 | 草地、混凝土等不同地面的走路声 |
| 界面提示 | 183 | 按钮点击、鼠标松开、悬停、开关、菜单反馈 |
| 奖励道具 | 61 | 拾取、金币、强化 |
| 跳跃移动 | 36 | 跳跃、弹跳、挥动 |
| 爆炸 | 2 | 爆破和炸弹反馈 |
| 桌游拟音 | 54 | 洗牌、发牌、掷骰子、筹码碰撞 |
| 场景拟音 | 47 | 开关门、翻书、道具操作 |
| 角色叫声 | 32 | 复古角色、怪物和机器人短叫声 |
| 复古射击 | 71 | 街机开火、激光、发射 |
| 科幻电子 | 349 | 电子提示、机器音、复古合成音 |

## 文字与语音参考

- **日语女声播报**：数字及字母、倒计时、时间与星期、方位、单位、评价与短句拼接。
- **日语应用与游戏提示**：启动和退出、加载、开始和结束、存档与读档、答题、学习、游戏提示、手机提示、ATM、维护与公共广播。
- **原游戏声音**：原游戏音效与角色语音参考。

## 使用

1. 解压 `cc0-audio-kenney.zip`、`cc0-audio-retro.zip`、`cc0-audio-expansion.zip` 和 `ai-skill-and-licenses.zip` 到仓库根目录，使目录结构为 `audio/类别/文件名`。
2. 用 Python 3.9+ 搜名字、用途或类别，不需要 API 密钥、额外依赖或网络：

```bash
python game-sfx-library/scripts/sfx.py search "打击碰撞 metal" --limit 6
python game-sfx-library/scripts/sfx.py search --category 脚步
python game-sfx-library/scripts/sfx.py copy "搜索结果里的 id" --into ./my-game/audio
python game-sfx-library/scripts/sfx.py verify
python game-sfx-library/scripts/sfx.py references
```

AI/Codex 可以直接读取 `game-sfx-library/SKILL.md` 调用命令；如需全局发现，可把整个技能目录复制进 Codex 技能目录，设置 `GAME_SFX_ROOT` 为解压后的仓库绝对路径。标签基于原文件名，最终请试听确认。

## 来源网址

- <https://soundeffect-lab.info/sound/voice/info-lady1.html>
- <https://sounds.spriters-resource.com/browse/games/page-4/?consoles%5B0%5D=2&sortby=2&dir=1>
- <https://kenney.nl/assets/interface-sounds>
- <https://kenney.nl/assets/impact-sounds>
- <https://kenney.nl/assets/digital-audio>
- <https://kenney.nl/assets/sci-fi-sounds>
- <https://kenney.nl/assets/rpg-audio>
- <https://opengameart.org/content/512-sound-effects-8-bit-style>
- <https://kenney.nl/assets/ui-audio>
- <https://kenney.nl/assets/casino-audio>
