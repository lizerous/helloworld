# Cadence 技术分享会 · 2026 年 12 月 17 日

面向芯片设计和验证工程师，整理了 10 场报告，涵盖规格生成、验证、调试、物理实现和签核。每章分别列出工具能力、输入条件、实现与使用方式、案例收益和适用边界，最后给出一项可以在团队内复测的试验。

## 阅读与下载

- [下载 85 页 PDF 合集](https://github.com/lizerous/helloworld/raw/refs/heads/master/Cadence/2026-12-17/Reports/Cadence_AI%E5%8E%9F%E7%94%9F%E8%8A%AF%E7%89%87%E8%AE%BE%E8%AE%A1%E4%B8%8E%E9%AA%8C%E8%AF%81_%E5%B7%A5%E7%A8%8B%E5%B8%88%E6%8A%A5%E5%91%8A.pdf)。第 2 页为可点击目录，第 83–84 页是跨章对照表与 FIFO 试验，第 85 页为录音和照片索引。
- 离线分享包按章节分成三份，每份都含独立 PDF 与带原声的 HTML。可单独解压使用。

| 章节 | 分享包 | 内容 |
| --- | --- | --- |
| 01–03 | [设计与签核 · 39 MB](https://github.com/lizerous/helloworld/raw/refs/heads/master/Cadence/2026-12-17/Reports/Cadence_01-03_%E8%AE%BE%E8%AE%A1%E4%B8%8E%E7%AD%BE%E6%A0%B8.zip) | AI 引擎、RTL 生成、跨域签核 |
| 04–06 | [验证与调试 · 32 MB](https://github.com/lizerous/helloworld/raw/refs/heads/master/Cadence/2026-12-17/Reports/Cadence_04-06_%E9%AA%8C%E8%AF%81%E4%B8%8E%E8%B0%83%E8%AF%95.zip) | 形式验证、UVM、覆盖率、回归调试 |
| 07–10 | [实现与约束 · 27 MB](https://github.com/lizerous/helloworld/raw/refs/heads/master/Cadence/2026-12-17/Reports/Cadence_07-10_%E5%AE%9E%E7%8E%B0%E4%B8%8E%E7%BA%A6%E6%9D%9F.zip) | 功耗、ECO、时序和电源意图 |

若下载全部三包，可将各章 HTML 放到同一文件夹，再把 [离线阅读入口](https://github.com/lizerous/helloworld/raw/refs/heads/master/Cadence/2026-12-17/Reports/%E5%88%86%E7%AB%A0%E6%8A%A5%E5%91%8A/00_%E9%98%85%E8%AF%BB%E5%85%A5%E5%8F%A3.html) 保存到该文件夹，用浏览器打开。

- 也可以按下表单独下载任意章节。将原声版 HTML 文件保存到本地，用浏览器打开即可回听、放大图片和翻页。10 章共收录 60 段原声，合计约 39 分钟。

## 按工程问题选读

| 章 | 专题 | 关键问题 | 合集页码 | 下载 |
| --- | --- | --- | ---: | --- |
| 01 | AI 与 EDA 引擎 | 怎样分开衡量模型成本、工具运行和验证质量？ | 3–11 | [PDF](https://github.com/lizerous/helloworld/raw/refs/heads/master/Cadence/2026-12-17/Reports/%E5%88%86%E7%AB%A0%E6%8A%A5%E5%91%8A/%E5%88%86%E7%AB%A0PDF/01_AI%E4%B8%8EEDA%E5%BC%95%E6%93%8E.pdf) · [原声版](https://github.com/lizerous/helloworld/raw/refs/heads/master/Cadence/2026-12-17/Reports/%E5%88%86%E7%AB%A0%E6%8A%A5%E5%91%8A/01_AI%E4%B8%8EEDA%E5%BC%95%E6%93%8E.html) |
| 02 | 从规格到 RTL | 吞吐、延迟和面积如何影响 Stratus 的硬件选择？ | 12–20 | [PDF](https://github.com/lizerous/helloworld/raw/refs/heads/master/Cadence/2026-12-17/Reports/%E5%88%86%E7%AB%A0%E6%8A%A5%E5%91%8A/%E5%88%86%E7%AB%A0PDF/02_%E4%BB%8E%E8%A7%84%E6%A0%BC%E5%88%B0RTL.pdf) · [原声版](https://github.com/lizerous/helloworld/raw/refs/heads/master/Cadence/2026-12-17/Reports/%E5%88%86%E7%AB%A0%E6%8A%A5%E5%91%8A/02_%E4%BB%8E%E8%A7%84%E6%A0%BC%E5%88%B0RTL.html) |
| 03 | RTL 与跨域签核 | 换了时钟与复位条件，历史豁免还成立吗？ | 21–29 | [PDF](https://github.com/lizerous/helloworld/raw/refs/heads/master/Cadence/2026-12-17/Reports/%E5%88%86%E7%AB%A0%E6%8A%A5%E5%91%8A/%E5%88%86%E7%AB%A0PDF/03_RTL%E4%B8%8E%E8%B7%A8%E5%9F%9F%E7%AD%BE%E6%A0%B8.pdf) · [原声版](https://github.com/lizerous/helloworld/raw/refs/heads/master/Cadence/2026-12-17/Reports/%E5%88%86%E7%AB%A0%E6%8A%A5%E5%91%8A/03_RTL%E4%B8%8E%E8%B7%A8%E5%9F%9F%E7%AD%BE%E6%A0%B8.html) |
| 04 | 形式验证 | 反例不再出现，为什么仍然未决？ | 30–37 | [PDF](https://github.com/lizerous/helloworld/raw/refs/heads/master/Cadence/2026-12-17/Reports/%E5%88%86%E7%AB%A0%E6%8A%A5%E5%91%8A/%E5%88%86%E7%AB%A0PDF/04_%E5%BD%A2%E5%BC%8F%E9%AA%8C%E8%AF%81.pdf) · [原声版](https://github.com/lizerous/helloworld/raw/refs/heads/master/Cadence/2026-12-17/Reports/%E5%88%86%E7%AB%A0%E6%8A%A5%E5%91%8A/04_%E5%BD%A2%E5%BC%8F%E9%AA%8C%E8%AF%81.html) |
| 05 | UVM 与覆盖率 | 24 个缺口清零，新增测试实际命中了几项？ | 38–46 | [PDF](https://github.com/lizerous/helloworld/raw/refs/heads/master/Cadence/2026-12-17/Reports/%E5%88%86%E7%AB%A0%E6%8A%A5%E5%91%8A/%E5%88%86%E7%AB%A0PDF/05_UVM%E4%B8%8E%E8%A6%86%E7%9B%96%E7%8E%87.pdf) · [原声版](https://github.com/lizerous/helloworld/raw/refs/heads/master/Cadence/2026-12-17/Reports/%E5%88%86%E7%AB%A0%E6%8A%A5%E5%91%8A/05_UVM%E4%B8%8E%E8%A6%86%E7%9B%96%E7%8E%87.html) |
| 06 | 回归调试 | 如何从失败日志重放实例、波形与首个偏差？ | 47–54 | [PDF](https://github.com/lizerous/helloworld/raw/refs/heads/master/Cadence/2026-12-17/Reports/%E5%88%86%E7%AB%A0%E6%8A%A5%E5%91%8A/%E5%88%86%E7%AB%A0PDF/06_%E5%9B%9E%E5%BD%92%E8%B0%83%E8%AF%95.pdf) · [原声版](https://github.com/lizerous/helloworld/raw/refs/heads/master/Cadence/2026-12-17/Reports/%E5%88%86%E7%AB%A0%E6%8A%A5%E5%91%8A/06_%E5%9B%9E%E5%BD%92%E8%B0%83%E8%AF%95.html) |
| 07 | RTL 物理预估 | 能否在布局前把拥塞风险追到 RTL 结构？ | 55–63 | [PDF](https://github.com/lizerous/helloworld/raw/refs/heads/master/Cadence/2026-12-17/Reports/%E5%88%86%E7%AB%A0%E6%8A%A5%E5%91%8A/%E5%88%86%E7%AB%A0PDF/07_RTL%E7%89%A9%E7%90%86%E9%A2%84%E4%BC%B0.pdf) · [原声版](https://github.com/lizerous/helloworld/raw/refs/heads/master/Cadence/2026-12-17/Reports/%E5%88%86%E7%AB%A0%E6%8A%A5%E5%91%8A/07_RTL%E7%89%A9%E7%90%86%E9%A2%84%E4%BC%B0.html) |
| 08 | 工程变更 ECO | 逻辑等价的补丁为什么可能无法布线？ | 64–69 | [PDF](https://github.com/lizerous/helloworld/raw/refs/heads/master/Cadence/2026-12-17/Reports/%E5%88%86%E7%AB%A0%E6%8A%A5%E5%91%8A/%E5%88%86%E7%AB%A0PDF/08_%E5%B7%A5%E7%A8%8B%E5%8F%98%E6%9B%B4ECO.pdf) · [原声版](https://github.com/lizerous/helloworld/raw/refs/heads/master/Cadence/2026-12-17/Reports/%E5%88%86%E7%AB%A0%E6%8A%A5%E5%91%8A/08_%E5%B7%A5%E7%A8%8B%E5%8F%98%E6%9B%B4ECO.html) |
| 09 | 时序约束 SDC | 顶层与模块的路径如何匹配、比较和定位？ | 70–78 | [PDF](https://github.com/lizerous/helloworld/raw/refs/heads/master/Cadence/2026-12-17/Reports/%E5%88%86%E7%AB%A0%E6%8A%A5%E5%91%8A/%E5%88%86%E7%AB%A0PDF/09_%E6%97%B6%E5%BA%8F%E7%BA%A6%E6%9D%9FSDC.pdf) · [原声版](https://github.com/lizerous/helloworld/raw/refs/heads/master/Cadence/2026-12-17/Reports/%E5%88%86%E7%AB%A0%E6%8A%A5%E5%91%8A/09_%E6%97%B6%E5%BA%8F%E7%BA%A6%E6%9D%9FSDC.html) |
| 10 | 低功耗验证 | 更新后的 UPF 还符合最初的电源意图吗？ | 79–82 | [PDF](https://github.com/lizerous/helloworld/raw/refs/heads/master/Cadence/2026-12-17/Reports/%E5%88%86%E7%AB%A0%E6%8A%A5%E5%91%8A/%E5%88%86%E7%AB%A0PDF/10_%E4%BD%8E%E5%8A%9F%E8%80%97%E9%AA%8C%E8%AF%81.pdf) · [原声版](https://github.com/lizerous/helloworld/raw/refs/heads/master/Cadence/2026-12-17/Reports/%E5%88%86%E7%AB%A0%E6%8A%A5%E5%91%8A/10_%E4%BD%8E%E5%8A%9F%E8%80%97%E9%AA%8C%E8%AF%81.html) |

## 资料范围

- 同目录下的 01 至 09 号文件夹保留了由 249 张现场照片整理出的 145 页投影片。斜纹或保留的遮挡表示未能从同页照片恢复。
- 第 6 场录音只覆盖前半场，后半场案例主要依据投影片。第 10 场仅留存报幕和开场录音，没有现场照片。
- 现场数据按讲者和投影片披露的口径整理，未经独立复测。工程解读和试验方案为整理者建议。
