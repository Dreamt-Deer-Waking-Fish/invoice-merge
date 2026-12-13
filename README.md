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

## 离线增强包与赞助支持

本项目网页版永久免费开源（MIT 协议）。如果你需要：
- 断网可双击运行的离线增强工具包
- Python 批量电子发票重命名（按「日期_金额_发票号」归档）与重复发票号去重校验脚本
- 企业标准差旅/费用报销汇总 Excel 公式模板

可在「小星火」支持作者（微信/支付宝 ¥9.90 即买即下）：
👉 [https://xiaostarfire.com/creators/novadev-studio/products/invoice-merge-pro-v1/](https://xiaostarfire.com/creators/novadev-studio/products/invoice-merge-pro-v1/)

## 本地运行

直接双击 `index.html` 或使用任意静态服务器打开即可：

```bash
python -m http.server 8080
```

## License

MIT License
