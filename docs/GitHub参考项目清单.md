# 万花筒产品化 · GitHub 参考项目清单

> 检索时间：2026-12-09。以下项目按用途分类，只列真正相关的，不列 awesome 清单类仓库。
> 目标：继续做「万花筒主 App」（民族文化学习 + AI 创作 + 公益闭环）。

## 一、能直接拿来搭底座

| 项目 | Star | 用途 | 链接 |
| --- | --- | --- | --- |
| create-expo-stack | 2.5k | CLI 初始化 Expo App，可选 Expo Router、Nativewind、Supabase/Firebase | https://github.com/roninoss/create-expo-stack |
| create-t3-turbo | 6.1k | T3 Stack + Expo 全栈 monorepo 模板，适合 Web + App 共用 | https://github.com/t3-oss/create-t3-turbo |
| react-native-expo-turbo-saas-kit | 138 | Expo 52+ / React Native / Supabase SaaS 启动包 | https://github.com/makerkit/react-native-expo-turbo-saas-kit |
| supabase-nextjs-template | 317 | Next.js 15 + Supabase + 完整 RN/Expo 移动模板，含 i18n EN/PL/ZH | https://github.com/Razikus/supabase-nextjs-template |

建议：你现在已经是 Expo Web + Supabase，优先看 **create-expo-stack** 和 **react-native-expo-turbo-saas-kit**，主要借鉴目录结构、鉴权、RLS 写法。

## 二、内容与素材（最值得看）

| 项目 | Star | 用途 | 链接 |
| --- | --- | --- | --- |
| chinese-traditional-patterns | 370 | **100 张高清中国传统纹样**，含 `patterns.json` / `patterns.csv`、中英名称、寓意、视觉关键词 | https://github.com/dososo/chinese-traditional-patterns |
| feiyiAi | 36 | 基于 LLaMA-2 的非遗创意传承平台，Vue3 前端，含非遗数字化展示、智能问答、社区 | https://github.com/TaoCha109/feiyiAi |
| ICHStudy-wx | 10 | 非遗研学微信小程序，看信息架构和课程/研学流程 | https://github.com/Felicityty/ICHStudy-wx |
| theHappyOld | 4 | 非遗研学小程序，参考学习路径设计 | https://github.com/666joy/theHappyOld |
| IntangibleCulturalHeritage | 29 | 非遗文化中心 App 交互设计 Demo | https://github.com/xiaoyvyv/IntangibleCulturalHeritage |

**重点提醒**：`chinese-traditional-patterns` 采用双许可——代码/数据结构是 MIT，但纹样图片和文案是 **CC BY-NC 4.0，仅限非商业用途且须署名**。如果以后要商业化，需要联系作者授权，或只使用其结构与字段名。非遗类小项目 star 普遍很低，适合看交互和页面组织，不适合直接复用代码。

## 三、语音 / 方言能力

| 项目 | Star | 用途 | 链接 |
| --- | --- | --- | --- |
| sherpa-onnx | 16.5k | 离线 STT/TTS/VAD，支持 Android/iOS/嵌入式，12 种语言绑定 | https://github.com/k2-fsa/sherpa-onnx |
| react-native-sherpa-onnx | 49 | **React Native TurboModule 封装**，离线/流式语音识别与合成，MIT | https://github.com/XDcobra/react-native-sherpa-onnx |
| FunASR | 21k | 中文语音识别工具箱，支持流式 ASR、VAD、标点、说话人分离 | https://github.com/modelscope/FunASR |
| CosyVoice | 24.7k | 多语种语音生成，含粤语等中文方言，可做传承人语音合成 | https://github.com/QwenAudio/CosyVoice |
| vosk-api | 15.3k | 离线语音识别，Android/iOS 可用 | https://github.com/alphacep/vosk-api |

建议：如果只做轻量方言交换，直接接 `react-native-sherpa-onnx` + Paraformer/SenseVoice 模型；不要在 App 里自己训模型。CosyVoice 适合做"传承人语音讲故事"的增强功能，先不做进 MVP。

## 四、公益捐赠流程参考

| 项目 | Star | 用途 | 链接 |
| --- | --- | --- | --- |
| liberapay.com | 2k | 循环捐赠平台完整源码，参考"定期捐赠 → 透明反馈"流程 | https://github.com/liberapay/liberapay.com |
| givewp | 368 | WordPress 捐赠插件，产品层面参考捐赠表单与进度反馈 | https://github.com/impress-org/givewp |

说明：GitHub 上缺少和中国公益场景完全匹配的开源 App，这两个只用于借鉴流程与信息设计，不建议直接搬代码。

## 五、推荐组合（最小可行技术栈）

1. **脚手架**：create-expo-stack（Expo Router + Nativewind + Supabase）
2. **数据层**：沿用现有 Supabase 表结构（`profiles` / `energy_transactions` / `works` / `donations`）
3. **纹样库**：把 `chinese-traditional-patterns` 的 `patterns.json` 导入 Supabase，作为课程和 AI 创作的素材源
4. **AI 创作**：调用图像生成 API 做风格化，不自建模型
5. **方言（可选）**：react-native-sherpa-onnx + 离线中文 ASR 模型
6. **公益闭环**：自己实现能量流水 + 感谢信，参考 liberapay 的"捐赠回响"交互

## 六、许可证注意

- `chinese-traditional-patterns`：图片/文案 CC BY-NC 4.0（非商业 + 署名），代码 MIT。
- `react-native-sherpa-onnx`：SDK 本身 MIT，但内置 FFmpeg 等 LGPL 组件，分发二进制时需遵守 LGPL。
- `CosyVoice`：Apache 2.0。
- `FunASR`：MIT。
- 其余模板多为 MIT，实际商用前再逐一确认。
