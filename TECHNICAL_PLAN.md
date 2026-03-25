# 技术方案

## 整体架构

三层分离，零后端，纯前端。

### 数据层
- 简历内容以 JSON 格式存储
- 持久化方案：localStorage（MVP）→ IndexedDB（支持多份简历）
- JSON Schema 定义简历数据结构，确保 AI 和渲染层的数据契约

### AI 层
- Claude Skills 文件：定义如何结构化简历内容、如何操作网站
- 浏览器插件：Claude 通过插件控制网站 DOM，填入/修改内容
- 用户安装 Skills + 浏览器插件即可使用

### 渲染层
- React 前端 + @react-pdf/renderer
- 一套组件同时渲染屏幕预览和 PDF 输出
- 编辑器：用户可手动微调 AI 生成的内容

## 技术栈

| 层 | 技术选型 |
|---|---|
| 前端框架 | React + TypeScript |
| PDF 渲染 | @react-pdf/renderer |
| 样式 | Tailwind CSS（编辑器 UI）+ react-pdf 样式（PDF） |
| 构建 | Vite |
| 部署 | Vercel / Cloudflare Pages（静态托管） |
| 数据存储 | localStorage / IndexedDB |
| AI 接口 | Claude Skills + 浏览器插件 |

## 核心技术难点：中文字体

### 问题

@react-pdf/renderer 对中文字体支持存在已知问题：
- CJK 字体（如 Noto Sans CJK、思源黑体）在 react-pdf 中经常无法正常工作
  （参考 GitHub issues: #867, #933, #267, #323）
- 没有动态字体回退（font fallback）机制，必须在样式定义时预指定字体
- 中文字体文件体积巨大（思源黑体完整版 ~16MB），直接加载会导致首次渲染极慢

### 解决方案

#### 方案 A：字体子集化（推荐）
1. 构建时使用 fonttools/pyftsubset 或 cn-font-split 对字体进行子集化
2. 只保留简历中实际使用的字符（通常 < 2000 字）
3. 子集化后字体文件可从 16MB 降至 < 500KB
4. 运行时根据简历内容动态生成子集（需轻量后端或 WASM 方案）

#### 方案 B：定制 react-pdf
1. Fork @react-pdf/renderer
2. 修改字体加载和渲染管线，添加 CJK 原生支持
3. 实现字体回退链：中文字体 → 英文字体 → 系统字体
4. 风险：维护成本高，与上游同步困难

#### 方案 C：混合方案
1. 预制 3-5 个常用中文字体的子集版本（覆盖 GB2312 常用 6763 字）
2. 每个子集约 1-2MB，可接受的加载时间
3. 对于子集外的罕见字，fallback 到在线字体服务
4. 平衡了体积、覆盖率和工程复杂度

**推荐方案 C** — 预制子集覆盖 99% 场景，罕见字 fallback，工程量可控。

### 候选中文字体

| 字体 | 许可证 | 特点 |
|---|---|---|
| 思源黑体 (Source Han Sans) | OFL | Google/Adobe 开源，覆盖全 CJK |
| 思源宋体 (Source Han Serif) | OFL | 适合正式文档 |
| 霞鹜文楷 (LXGW WenKai) | OFL | 手写风格，辨识度高 |
| 阿里巴巴普惠体 | 免费商用 | 现代感，适合互联网简历 |

## 付费导出实现

### 纯前端方案
- 免费：完整编辑和预览体验
- 付费卡点：点击"导出 PDF"时触发付费流程
- 支付集成：微信支付 / 支付宝（需轻量支付回调服务）
- 付费验证后，前端生成 PDF 并下载

### 防白嫖
- PDF 生成逻辑本身在前端（@react-pdf/renderer）
- 技术用户可能绕过付费直接调用渲染
- 务实策略：接受少量技术用户白嫖，大多数用户不会/不愿绕过
- 可选加强：免费导出带水印，付费去水印

### 支付服务（唯一需要后端的部分）
- 极轻量：只需一个支付回调 API
- 可用 Cloudflare Workers / Vercel Edge Functions
- 无状态，不存储用户数据，不违背"零后端"理念

## 开发阶段

### Phase 1: MVP（1-2 周）
- [ ] JSON Schema 设计（简历数据结构）
- [ ] React 项目搭建（Vite + TypeScript）
- [ ] 基础编辑器 UI
- [ ] @react-pdf/renderer 集成
- [ ] 中文字体子集化 POC
- [ ] 屏幕预览 + PDF 导出

### Phase 2: AI 集成（1 周）
- [ ] Claude Skills 文件编写
- [ ] 浏览器插件方案选型与集成
- [ ] AI 操作网站的完整流程打通

### Phase 3: 商业化（1 周）
- [ ] 支付集成（微信/支付宝）
- [ ] 导出付费逻辑
- [ ] 落地页设计与部署

### Phase 4: 打磨（持续）
- [ ] 更多简历模板
- [ ] 内容优化 Skills 迭代
- [ ] 用户反馈驱动改进
