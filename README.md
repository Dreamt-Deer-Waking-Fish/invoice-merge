# 发票合合 InvoiceMerge

**纯本地、零上传的电子发票 A4 排版合并打印 & 报销台账一键导出工具（免费开源）。**

- 在线免费使用：[https://dreamt-deer-waking-fish.github.io/invoice-merge/](https://dreamt-deer-waking-fish.github.io/invoice-merge/)
- 适用场景：年底财务报销、差旅多张电子发票合并打印、快速核对发票金额与重复报销排查。

![InvoiceMerge Cover](cover.jpg)

## 核心特性

1. **100% 浏览器本地运行**：基于 `pdf-lib` 与 `pdf.js` 在前端本地完成 PDF 解析与排版，电子发票绝不上传至任何第三方服务器，保护个人与企业财务隐私。
2. **多种 A4 排版模式**：支持 A4 纵向二合一（推荐）、A4 横向四合一（省纸）、A4 原大归档，可自定义页边距并自动绘制标准财务裁剪虚线。
3. **自动提取报销台账**：自动尝试识别 PDF 电子发票中的发票号码、开票日期、价税合计与常见费用分类，支持表格内直接编辑修正，并自动预警重复发票号码。
4. **一键导出 Excel / CSV**：导出带 UTF-8 BOM 的标准报销汇总表，Excel / WPS 双击打开不乱码，自动防止 20 位发票号变成科学计数法。
5. **一键示例体验**：内置浏览器端生成的演示发票，无需准备真实发票即可立即测试排版与导出效果。

## 离线增强包 Pro v2 & ¥9.90 6 合 1 年终全家桶（无需安装 Python · 断网双击即用）

本项目网页版 **≤4 张发票永久免费开源（MIT 协议，0 外部 CDN，全量识别任意张数台账）**。如果你在公司内网/保密电脑报销，或需要 **≥5 张无限批量合并、查重归档与财务填单**，推荐 **Pro v2 离线增强包（¥9.90 永久买断）** 或同价直接带走 **¥9.90「2026 年终效率全家桶 (6 合 1)」**：
- **真·零联网单文件离线 HTML（`发票合合_Pro_真离线单文件版.html`）**：完整内嵌 `pdf-lib` / `pdf.js` / `JSZip` 引擎，**零 CDN 请求**，彻底断网双击即跑；支持不限张数批量合并、**SHA-256 文件指纹 + 发票号双重查重一键去重**、**人民币大写自动换算**，以及**浏览器内一键按「开票日期_类别_金额_发票号」规范重命名打包导出 ZIP（完全无需安装 Python！）**
- **企业级自动公式 `.xlsx` 报销单（`2026企业差旅与费用报销台账_自动大写与汇总.xlsx`）**：内置全自动人民币大写公式、`SUMIF` 费用分类统计与柱状图、`COUNTIF` 重复发票号红底预警、20 位发票号防科学计数法
- **开箱即测样本包 + 可选批量脚本**：内置 4 份真实可渲染 PDF 演示发票（含 1 份重复样本）+ 可选零依赖 Windows/Python 归档脚本

![Pro Excel Formula Preview](assets/proof_xlsx_formula.png)

- 🔥 **【最划算】¥9.90 2026 年终效率全家桶 6 合 1（含发票合合 Pro v2 + 账单体检官 Pro + SciPlot 45 套顶刊图等，免登录微信/支付宝 3 秒秒下）**：
  [https://xiaostarfire.com/creators/novadev-studio/products/novadev-2026-all-access-pass/](https://xiaostarfire.com/creators/novadev-studio/products/novadev-2026-all-access-pass/)
- 📦 **单购发票合合 Pro v2 离线增强包（¥9.90）**：
  [https://xiaostarfire.com/creators/novadev-studio/products/invoice-merge-pro-v1/](https://xiaostarfire.com/creators/novadev-studio/products/invoice-merge-pro-v1/)
- 🌍 **International Buyers (Direct Stripe Card / Apple Pay Guest Checkout — no account needed)**:
  - [6-in-1 All-Access Pass (~$1.50 USD)](https://xiaostarfire.com/creators/novadev-studio/products/novadev-2026-all-access-pass/?lang=en)
  - [InvoiceMerge Pro v2 (~$1.50 USD)](https://xiaostarfire.com/creators/novadev-studio/products/invoice-merge-pro-v1/?lang=en)

## 本地运行

直接双击 `index.html` 或使用任意静态服务器打开即可：

```bash
python -m http.server 8080
```

## License

MIT License
