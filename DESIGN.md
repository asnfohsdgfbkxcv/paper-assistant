# 文本排版 · 界面约定

Vue 与 Naive UI。工具条分组、编辑先于预览，保持原布局开关。复测长文输入、实时输出、剪贴板和主题。

采用 [Material 3 自适应布局](https://m3.material.io/foundations/layout/canonical-examples/overview) 的列表与详情、主区与辅助区模型，适合多宽度 Web 工作台。参考 [Apple HIG 布局](https://developer.apple.com/design/human-interface-guidelines/layout) 处理安全区域、可读宽度、文字缩放与触控，不叠加第二套控件风格。

## 组件和令牌
编辑 public/tokens.css 定义语义，nuc.css 实现屏幕样式。旧版样式保留兼容，新增组件必须引用令牌。4px 基准，8/12px 控件内距，16/24px 分组，32/48px 分区。系统中文字体，辅助 14、正文 16、标题 24/32，行高 1.5。单层白底或深灰蓝表面，细线分组，控件圆角 8，面板 16。保留应用标识，操作图标需有可访问名称。蓝色主操作，次操作描边，橙色提示、紫色辅助须配文字。表格仅区内横滚，弹窗限宽居中。控件触屏目标 44px，键盘焦点可见。

## CSS 像素
小于 600 使用紧凑单列工作流，600 起增大沟槽，840 起主辅分栏，1200 起扩展内容列，1600 起限制最大宽度。密集数据优先保留列语义。

## 验收
按 AGENTS.md 运行脚本。真实浏览器在 390、820、1440 保存同一状态前后截图，另查断点两侧、长文本、放大、键盘、触摸和暗色支持。确认无页面横溢、遮挡、断链和控制台异常。逐图复核层级、对齐与留白，修复后同路径复拍。不得把登录页当作业务验收。测试数据与凭据不可提交。

## 设计体系选择及应用边界（2026-12-27）
- Material Design 3 是主体系：保持既有自适应工作台、4px 基础刻度与 600/840/1200/1600 CSS 像素项目断点；不要为仿某个产品改写已验证的流程或引入第二个组件库。
- [Apple HIG 布局](https://developer.apple.com/design/human-interface-guidelines/layout) 与 [深色模式](https://developer.apple.com/design/human-interface-guidelines/dark-mode) 仅用于安全区域、动态文字、触控和色彩语义；尊重系统或应用已有主题切换。
- [Fluent 2 布局](https://fluent2.microsoft.design/layout) 参考高频工具动作、清晰的主次操作和键盘使用；[Atlassian Design Tokens](https://atlassian.design/foundations/tokens/design-tokens) 参考原始值/语义/组件三级映射。不要逐组件拼混不同设计风格。
- [Carbon 间距](https://www.carbondesignsystem.com/building-blocks/foundations/spacing/overview) 与 [Ant Design 详情页](https://ant.design/docs/spec/detail-page/) 仅作为数据密集型表格/详情的参考；此项目不是台账应用，不强加密集数据样式。
- [WCAG 2.2 AA](https://www.w3.org/TR/WCAG22/) 验收：普通文字对比度 ≥4.5:1、大号文字 ≥3:1，重要图标、必要控件边界及焦点 ≥3:1；不要依赖红绿颜色传意，状态使用蓝/橙/紫加上文本或图标。
- Token 层将内容色、主操作填充/悬停、边界与一般分割线分别表达；深浅主题中白色按钮文字的背景不可复用高亮文字色，控件边界不应与装饰分割线混用。新样式须使用语义令牌，不能直接复用原始色值。不强行改变旧库内部令牌，必要映射写在 nuc.css。
- 控件触摸目标优先 44 CSS px（WCAG 最小目标 24 CSS px 有条件例外），不得遮挡键盘焦点；支持 320/390 手机、820 平板、1440 桌面及关键断点两侧；至少复核正常、空白、错误/禁用、深浅、长文本和 200% 文本缩放，检查局部滚动和页面溢出。
- 以真实业务入口和合成测试数据验收，截图、构建日志、回归结果保存在仓库外。若不能完成浏览器、构建或真实设备检查，必须明确未验证，不得将静态检查视为通过。

本项目补充：保留 Vue/Naive UI 及现有两栏/单栏布局，编辑器优先；让合成长文本输入后产生可比对的格式化输出，验证复制、主题及布局开关。禁止为视觉改动改变文本处理规则。
