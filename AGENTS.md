# 前端维护
任何新增或修改前端页面前必须先读本项目 DESIGN.md 并使用 frontend-design-review。改前与改后分别运行 python tools/review.py --url <地址> --expect <业务选择器> --out <仓库外目录>，安装 playwright 并使用 Edge 或 --channel chromium。单独静态检查用 python tools/review.py。按业务状态补充交互，逐图检查并直接修复后重跑，记录未测项。部署前核对备份。内嵌样式需同步更新 NUC:start 与 NUC:end 之间的内容。

## 设计变更提交门槛
- 先读取 DESIGN.md，查已有技术栈/部署目标/组件库和状态契约，再按 frontend-design-review 进行最小可逆修改。
- 改前/改后以相同内容和真实业务选择器覆盖深/浅主题、390/820/1440 视口、关键断点、键盘、长文本和 200% 文本缩放；同时检查控件边界/文字对比度、状态的非颜色语义、可见焦点。录入可复现实验步骤与未测项。
- 先运行仓库现有构建和测试 / tools/review.py 静态检查；不能用仅注入 CSS 的预览代替构建部署验证。提交仅包含源文件，截图、测试数据、凭据保留仓库外；不自动发布。
