# Mori Animalese · 动森语净室声学引擎

> 零依赖、零外部音频素材、纯净室 **MIT** 许可之新版《集合啦！动物森友会》（ACNH）风中英日语音合成引擎。

## 缘起

尝闻世间桌宠多哑然无声，偶有仿《动森》絮语者，或偏电子律鸣、失却人声肌理；或借开源语音包而受 **AGPL-3.0** 协议牵绊、甚或夹带游戏拆包素材，难入 **MIT** 开源之堂。

遂遍考诸家之长，究明新版动森「首尾字音明晰、中段疾驰微糊、宛若真声快语」之声学奥义，另辟净室，以纯 JavaScript 造声门脉冲、三共振峰协同发音与辅音柔化包络，不假外求、不涉版权，聊成此库，以馈诸君。

## 五家考据

| 所考项目 | 造声之法 | 听感与动森异同 | 许可与取舍 |
| :--- | :--- | :--- | :--- |
| **[hakihakii/bibibobo](https://github.com/hakihakii/bibibobo)** | 99 行纯 JS：polyBLEP 锯齿波 + 双静态带通共振峰（5 组元音）+ 五声音阶哈希映射；英文整词缩为单音。 | 旋律清脆可爱，然无辅音爆破与摩擦、音高按乐音大跳、节奏偏缓（`130–160 ms`），听之似电子吟唱，非疾速人声。 | **MIT**，轻巧可嘉，宜作他山之石。 |
| **新版动森（ACNH）原制** | 实时音素/音节拼接 + `playbackRate` 联动变调与共振峰偏移；中文按拼音声韵母归入精简音库，辅音前导截断 $\le 20\text{–}30\text{ ms}$。 | **「首尾对、中间糊」之根由**：句首无前向掩蔽、句尾无后向掩蔽且兼标点升降调与拖长；中段以 `~50 ms` 疾速重叠交淡，前后掩蔽相叠，听者凭首尾锚点与文字字幕，遂觉真人在耳畔疾语。 | 任天堂专有素材，绝不可拆包复用。 |
| **[Pal-AI-Lab/Coopanion](https://github.com/Pal-AI-Lab/Coopanion)** | 离线以 Edge TTS 录 407 个无调普通话音节，经 Praat **TD-PSOLA** 拉平基频至 `364 Hz`、压至 `94 ms` 并仿 ACNH 频谱修 EQ（4.5 kHz 低通），打包为 `406 KB` Opus（`zh.ogg`）；中英日韩经 IPA 映射同库，前端 Web Audio 8 点曲线变速播之。 | 略提语速音高，`playbackRate` 同抬共振峰并缩音节至 `~68 ms`，辅以 35% 柔和声调，顿得新版动森神韵。 | **AGPL-3.0-or-later**，且音库源自 Edge TTS，不宜直入 MIT 项目。 |
| **[smmcat/animalese-api](https://github.com/smmcat/animalese-api)** | 将 `Coopanion` 引擎迁至 Node.js Express 离线渲为 WAV 供 HTTP 拉取（音库转为 `6 MB` `zh.wav`）。 | 听感近 `Coopanion`，惟其 `renderUnit()` 用最近邻取整重采样且缺尾音淡出，偶生锯齿与爆音。 | 上游仍承 **AGPL-3.0**，且桌宠不宜经 HTTP 落盘。 |
| **本库（`mori-animalese`）** | 净室纯 JS 声道建模：MIT `kMandarin_8105` 拼音表 + 英文多音节 G2P + Rosenberg 声门脉冲 + 三共振峰协同过渡 + 去爆音辅音包络 + 首尾明晰中段重叠调度。 | 零外部音频、零 npm 依赖，Node.js 与浏览器（含 CDP 隔离世界）输出比特一致，兼具真声质感与动森疾语韵律。 | **纯净室 MIT**，可安心嵌入各类桌宠与网页。 |

## 声学造法与精校

1. **三语前端（`src/animalese-dict.js`）**
   - **中文**：采 `mozillazg/pinyin-data`（`kMandarin_8105.txt`，MIT 许可）8,105 规范汉字，压缩为约 `32 KB` 倒排拼音声调表，按需惰性解码；虚词（`的了吗呢啊呀吧哦啦么着过`）标为弱读。
   - **英文**：净室多音节 G2P，识双字母组合（`th/sh/ch/ph/wh/ng/qu/ck/tion/sion/...`）、元音簇与静音 `e`，不再将长词压成单音。
   - **日文与数字**：内建五十音（含浊音/拗音）与语境数字读法。
2. **Klatt 风格声道合成（`src/animalese.js`）**
   - **声门激励**：以平滑 $C^1$ Rosenberg 多项式声门脉冲取代生硬锯齿波，辅以微量气声噪声。
   - **三共振峰与协同发音**：`F1 / F2 / F3` 并联谐振，支持复韵母滑动、鼻尾音共鸣（`270 Hz`）及辅音到元音 `22 ms` 共振峰位点过渡。
   - **首尾明晰、中段微糊**：句首完整起音（`+0.8 st`）、中段压缩步进并重叠交叉淡化、句尾拉长并施标点语调（`?` 上扬、`!` 提气、`…` 渐落），融 `35%` 普通话四声轮廓。
   - **去爆音精校**：将塞音/塞擦音起音改作正弦柔化包络、令声门相位恒自零点起振、将控制率细化至每 8 采样更新（`~0.33 ms`）、压低辅音噪声增益以齐平元音能量并施单音节软限幅，彻底消除「敲键盘」式尖峰爆音（峰均比由 `10.1` 降至 `5.4`）。
   - **默认调校**：默认选 **元气（Peppy）**、**语速 60%**、**音高 95%**、**音量 75%**，兼顾清晰度与俏皮感。

## 十句试听演示（7 中 3 英）

以下十句均以默认参数（**Peppy 元气 · 语速 60% · 音高 95%**）由本库实机渲染，可直接下载仓库内 WAV 聆听，或打开 [`demo/index.html`](./demo/index.html) 实时切换 5 种声线、调速调音并输入任意语句试听：

- **十句合集直听**：[`demo/samples/all_10_samples.wav`](./demo/samples/all_10_samples.wav)

| 序号 | 语种 | 场景 | 试听文本 | 音频文件 |
| :---: | :---: | :---: | :--- | :--- |
| 01 | 中文 | 日常打招呼 | 早上好呀，今天天气真不错，要不要先喝杯咖啡再写代码？ | [01_zh_greeting.wav](./demo/samples/01_zh_greeting.wav) |
| 02 | 中文 | 写代码吐槽 | 这个报错怎么又出现了，明明刚才跑测试的时候还是绿的！ | [02_zh_bug.wav](./demo/samples/02_zh_bug.wav) |
| 03 | 中文 | 动森闲聊 | 刚才路过广场的时候，看到一只小猫在太阳底下打瞌睡呢。 | [03_zh_plaza.wav](./demo/samples/03_zh_plaza.wav) |
| 04 | 中文 | 午饭选择 | 中午想吃点什么呀？拉面、烤肉，还是去楼下买个便当？ | [04_zh_lunch.wav](./demo/samples/04_zh_lunch.wav) |
| 05 | 中文 | 困倦省略 | 忙了一整天好累啊……真想立刻钻进被窝里睡到自然醒。 | [05_zh_sleepy.wav](./demo/samples/05_zh_sleepy.wav) |
| 06 | 中文 | 开心夸奖 | 太棒啦！所有测试一次性全过，今天终于可以准时下班了！ | [06_zh_praise.wav](./demo/samples/06_zh_praise.wav) |
| 07 | 中文 | 中英混排 | 我刚刚提了一个新的PR，顺便把3个小bug也一起修好了。 | [07_zh_mixed.wav](./demo/samples/07_zh_mixed.wav) |
| 08 | 英文 | Greeting | Good morning! Did you sleep well, or were you up coding all night? | [08_en_morning.wav](./demo/samples/08_en_morning.wav) |
| 09 | 英文 | Excited | No way, that actually worked on the very first try! Let's celebrate! | [09_en_excited.wav](./demo/samples/09_en_excited.wav) |
| 10 | 英文 | Cozy Chat | It is getting chilly outside... maybe we should make some hot tea and take a short break. | [10_en_cozy.wav](./demo/samples/10_en_cozy.wav) |

## 用法

```html
<script src="src/animalese-dict.js"></script>
<script src="src/animalese.js"></script>
<script>
  const player = HAGEMI.animalese.createAnimalesePlayer(window);
  // 默认：Peppy 元气，语速 60%，音高 95%，音量 75%
  player.speak('大号猫猫，听见本喵说动森语了吗？', { mood: 'happy' });
</script>
```

## 开源许可

本仓库全部源码以 **MIT License** 开源，详见 [LICENSE](./LICENSE) 与 [NOTICE.md](./NOTICE.md)。
