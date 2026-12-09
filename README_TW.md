# 果粒短劇助手 · 短劇批次剪輯去重與包裝工具

[简体中文](README.md) | **繁體中文** | [English](README_EN.md)

![Release](https://img.shields.io/github/v/release/lingxiaoyiyu-hub/GuLi-Release?label=%E7%89%88%E6%9C%AC)
![下載量](https://img.shields.io/github/downloads/lingxiaoyiyu-hub/GuLi-Release/total?label=%E4%B8%8B%E8%BC%89%E9%87%8F)
![平台](https://img.shields.io/badge/%E5%B9%B3%E5%8F%B0-Windows%2010%2F11%20x64-0078d4)

> 專為短劇 / 漫劇推廣打造的 Windows 桌面一體化工作台：支援 **全劇智慧重組分集**、**雲端 8 項動態畫面降痕去重**、**AI 黃金三秒高光開篇（本機離線語音提詞 + 視覺終審）**、**AI 智慧挑封面與結尾定格自動裁切**、**片尾引導卡 / 中文旁白 / 6 種四角浮水印**。單條 ffmpeg 濾鏡圖一次編碼出片，支援 GPU 硬體加速，免安裝單檔，下載即用。

![果粒短劇助手 主介面](assets/ui.png)

## ⬇ 立即下載

**[下載 果粒短劇助手_v1.2.0.exe（GitHub Releases）](https://github.com/lingxiaoyiyu-hub/GuLi-Release/releases/download/v1.2.0/GuLi_v1.2.0.exe)**
（138.7 MB ｜ Windows 10/11 64 位元 ｜ 免安裝單檔，內建 ffmpeg ｜ SHA256: `3e7450b2f0632c64117b63c7448b4e414369ff9912f6f87df528b867862e7d38`）

> 備用高速鏡像（魔搭直鏈不限速）：[果粒短劇助手_v1.2.0.exe（ModelScope）](https://www.modelscope.cn/models/lingxiaoyiyu/guli-releases/resolve/master/%E6%9E%9C%E7%B2%92%E7%9F%AD%E5%89%A7%E5%8A%A9%E6%89%8B_v1.2.0.exe)
> 官方網站：<https://xcbot.cyou/> ｜ 魔搭發佈頁：<https://www.modelscope.cn/models/lingxiaoyiyu/guli-releases>

## 核心功能亮點

- **全劇智慧重組分集 · 結尾定格自動裁切**：自動依集數掃描整部劇並串接成單一時間軸，依目標時長區間（如 620–630 秒）滾動切分、掐頭去尾、尾段併回與變速；內建 `freezedetect` 自動裁掉每集末尾靜止幀，兩集銜接自然不卡頓。
- **雲端 8 項動態畫面降痕（輕 / 中 / 重三檔）**：裁切微旋、透視摺疊、緩慢推拉、電影級調色銳化暗角、護字幕隱形微粒、模糊畫框與進度條、分段變速與幀率微動、音訊微擾與中繼資料洗牌；每集獨立動態配方，一次編碼提速約 2 倍。
- **AI 高光開篇（黃金三秒）· AI 智慧挑封面**：內建免費離線 `Whisper.net` 本機語音提詞先篩選衝突高光，再交由您自備的 OpenAI 相容視覺模型終審，直接從前 3 集最強高光起切順播；並支援 AI 挑選出最具張力的直式封面幀。
- **成片包裝與 6 種四角浮水印**：自動避字幕取幀加封面文字、片尾引導卡配中文語音旁白；可選 6 種印章風格浮水印隨機四角輪換（預設關閉）。
- **GPU 硬體加速 · 斷點續跑 · 線上更新**：自動偵測 NVIDIA NVENC / AMD AMF / Intel QSV，支援 4–8 路併發與進度落盤斷點續跑。

![AI 高光模型設定](assets/ai_settings.png)

![浮水印 6 種風格](assets/wm_random.jpg)

![卡密登入視窗](assets/login.png)

## 常見問題

- **SmartScreen 或防毒軟體誤報？** 請點選「更多資訊」→「仍要執行」，單檔自解壓結構未加商業簽章，加入信任清單即可。
- **更換電腦如何處理？** 卡密採一機一碼授權，換機或重灌系統請將新機器碼發給客服解綁（保留原剩餘天數）。
- **完整更新日誌**：請參閱 [CHANGELOG.md](CHANGELOG.md)。

## 免責聲明

本工具僅供個人學習、影音剪輯技術研究與合規推廣使用，請遵守各平台規範與著作權法規，素材版權歸原權利人所有。
