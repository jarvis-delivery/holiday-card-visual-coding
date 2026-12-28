# 节日贺卡 · Visual Coding 代码生成视频（中等）

一道完整的 Visual Coding 题，四部分齐全：

| 部分 | 路径 |
|---|---|
| 1. 原始需求 | `01-brief/brief.md` |
| 2. 输入素材 | `02-input/input-data.md` |
| 3. 参考成品 | `03-reference/index.html`（单文件，零依赖） |
| 4. 验收 rubric | `04-rubric/rubric.md` |
| 来源与授权 | `LICENSE.md` |

## 运行参考成品
直接用浏览器打开 `03-reference/index.html`（双击或 `file://` 均可），无需构建、无需联网、无需安装依赖。
可选本地服务：`python3 -m http.server 8000` 后访问 `http://localhost:8000/03-reference/`。

## 功能
- 1280×720 Canvas，6 秒动画：灯笼垂落、贺卡面板入场、四行文字依次出现、粒子飘落、收尾放射。
- 收件人/寄件人可编辑（空值兜底），3 套主题（新年红金/冬日蓝白/春日粉绿）。
- 导出 PNG 结束画面；导出 6 秒 WebM 视频（MediaRecorder，Chrome/Edge）。
- 确定性伪随机种子，同一输入渲染可复现。
