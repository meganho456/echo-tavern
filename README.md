# Echo Tavern · 回声酒馆

A sound-wizard GM game prototype + microphone emotion test. Your voice is the
magic: read the narration in character, and the tavern listens to your tone.

## Play / test

- **Game**: [index.html](index.html) — pick the soundscape + intensity that
  matches the narrator's emotion.
  Live: https://meganho456.github.io/echo-tavern/
- **Mic test**: [mic-test.html](mic-test.html) — read lines in character;
  on-device prosody analysis detects tone + intensity (10 tones × 3
  intensities) and the soundscape follows your voice.
  Live: https://meganho456.github.io/echo-tavern/mic-test.html
- **Emotion-coloured captions**: [captions.html](captions.html) — a prototype
  that colours captions by the speaker's tone + intensity, explored in a
  nonprofit/accessibility direction (following theatre without hearing).
  Live: https://meganho456.github.io/echo-tavern/captions.html
- **Multiplayer** (one phone each, room code, 2–6 players) lives with the
  tabletop edition:
  https://meganho456.github.io/echo-tavern-tabletop/app/multiplayer.html

How to play the game: listen to (or read) the narrator's line, decide which
emotion it carries, then choose the matching soundscape and intensity. In the
mic test, allow microphone access and read each line out loud — try the same
line calm, joyful, then furious, and watch the detected tone change.

## Privacy

Audio is analysed entirely on your own device and never leaves it — nothing
is uploaded. In multiplayer, only the judged tone is sent to friends in your
room, never a recording.

Engine: https://github.com/meganho456/echo-tavern-ser (clean-room SER, MIT)

---

## 中文说明

声音法师 GM 游戏原型 + 麦克风情绪测试。声音即魔法：入戏念出旁白，酒馆会听你的语气。

### 试玩

- **游戏**：[index.html](index.html) — 选出与旁白情绪相符的音景 + 强度。
  线上：https://meganho456.github.io/echo-tavern/
- **麦克风测试**：[mic-test.html](mic-test.html) — 入戏朗读台词；设备端韵律分析
  判断语气 + 强度（10 种语气 × 3 档强度），音景随你的声音变化。
  线上：https://meganho456.github.io/echo-tavern/mic-test.html
- **情绪彩色字幕**：[captions.html](captions.html) — 按说话者的语气 + 强度给字幕
  上色的原型，往公益/无障碍方向探索（不靠听觉也能跟上戏剧）。
  线上：https://meganho456.github.io/echo-tavern/captions.html
- **多人联机版**（每人一台手机、房间码、2–6 人）在桌游版仓库：
  https://meganho456.github.io/echo-tavern-tabletop/app/multiplayer.html

玩法：听（或读）旁白台词，判断其中的情绪，再选对应的音景和强度。麦克风测试里
允许麦克风权限，大声念出台词——同一句分别用平静、欢乐、愤怒念，看看判定如何变化。

### 隐私

语音分析全在自己设备上完成，不上传录音。多人联机时只把判定出的语气发给同房间
朋友，不发送录音。

引擎：https://github.com/meganho456/echo-tavern-ser （clean-room SER，MIT）
