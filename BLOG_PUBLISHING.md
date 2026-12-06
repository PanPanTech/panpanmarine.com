# PanPan Marine 博客发布手册

主入口：https://www.panpanmarine.com/blog/ 。博客服务海外工业采购，围绕设备选型、隧洞检测、清洗与清淤三个主题持续积累内容。产品页负责规格和询价，博客负责解释采购问题，Resources 保留工具性资料和清单。

## 发布方式

1. 在 `content/blog/` 复制 `_template.json`，改名为文章英文 slug；也可以提供 Markdown 初稿，再转换到此格式。
2. 填写标题、描述、直接答案、章节 HTML、FAQ、来源、图片和内链。图片文件放在 `dist/assets/`，`image` 只填写文件名。所有性能数字注明来源、适用版本和条件。
3. 草稿保持 `status: draft`。审核后改为 `published`，填写实际发布日期和更新日期。仅有实质内容更新时修改 `updated_at`。
4. 运行 `python build.py`，启动 `python -m http.server 4173 --directory dist --bind 127.0.0.1`，再运行 `python validate.py`。检查桌面、手机菜单、表格、图片和询价入口。
5. 提交并合并到 GitHub `main`；GitHub Actions（`.github/workflows/pages.yml`）自动构建并发布到 GitHub Pages。旧的 Sites 托管已不再使用。
6. 检查线上文章、博客列表、RSS 和 sitemap。文章发布后再在 Search Console 中观察发现、收录和相关查询表现。

生成器会更新全站 Blog 导航、首页最近三篇文章、应用页相关文章、博客列表、主题页、RSS 和 sitemap。每篇文章有独立 URL、canonical、日期、作者、目录、BlogPosting、FAQPage 和面包屑结构化数据。主题页不足三篇时保留浏览入口但设置 noindex。没有可视化后台或自动定时发布功能；这些内容文件是现阶段的编辑入口。

## 定时发布

文章 JSON 的 `status` 设为 `published`、`published_at` 设为未来日期即可提前入库：构建只收录 `published_at` 不晚于当天的文章，GitHub Actions 每天 00:05 UTC（北京时间 08:05）自动重建一次，文章在当天自动上线并进入 sitemap 和 RSS。本地预览未来文章用 `BLOG_BUILD_DATE=YYYY-MM-DD python build.py`，预览后删除 dist/blog 下的未来文章目录再提交，以免提前公开。正文里只能链接发布日期不晚于本文的文章，后发文章上线后再回头补链。

分类：equipment-selection、tunnel-inspection、cleaning-dredging、offshore-subsea、surface-water。只有已有文章的分类才生成分类页和导航。

## 外链红线

全站（产品页、博客、案例、来源列表）**禁止链接到制造商网站**（boyagongdao.com、roboocean.com 等），也不写厂家网址或联系方式，避免客户绕过 PanPan Marine 直接联系厂家。引用厂家资料时只写文字来源（例如 "Manufacturer product information: A-80"，`url` 留空），需要链接时指向站内对应的产品页或案例页。`validate.py` 会检查，出现厂家域名即校验失败。

## 首批与后续选题

| 顺序 | 主题 / 核心关键词 | 目的 | 发布前需要的资料 |
|---|---|---|---|
| 已发布 | industrial inspection ROV selection | 设备初筛 | 厂家版本参数、应用边界 |
| 已发布 | flooded tunnel inspection procurement | 项目准备 | 路线、验收与交付字段 |
| 已发布 | underwater cleaning vs dredging | 工艺初筛 | 沉积物、泵管与分离设备条件 |
| 4 | ROV payload capacity | 解释载荷与整机配置 | 各版本载荷定义与附件重量 |
| 5 | R30 vs R45 inspection ROV | 产品比较 | 同一日期的配置表及适用场景 |
| 6 | ROV depth rating and operating conditions | 避免只按深度选型 | 密封、传感器及线缆配置说明 |
| 7 | flooded tunnel inspection report | 帮助定义验收 | 可公开脱敏报告与原始数据样例 |
| 8 | tunnel inspection ROV tether management | 解释系统采购范围 | 厂家布放回收与绞车方案说明 |
| 9 | industrial ROV total cost of ownership | 项目预算 | 真实备件、培训及维护报价范围 |
| 10 | underwater trash rack cleaning | 细分应用 | 栅间距、材质、附着物及现场照片 |
| 11 | dredging pump pipeline selection | 解释系统匹配 | 输送距离、扬程、粒径、固含量与泵曲线 |
| 12 | underwater sediment removal project brief | 提升询盘质量 | 沉积物分析、体积和处理去向 |

建议初期每月完成两篇有真实依据的文章，并根据询盘问题调整次序。关键词是选题方向，未宣称搜索量。现有 camera-vs-sonar 资源页继续更新，不另外复制同题薄文章。不要把厂家案例写成 PanPan Marine 自有交付，也不要把规划建议写成保证性能。

## 质量与效果

先回答问题，再解释适用条件、比较方法、采购所需数据和下一步。每篇至少连接到相关应用、产品或资料页，并设置项目咨询入口。FAQ 必须在页面上可见并与结构化数据一致。来源优先厂家原始资料及官方技术说明，避免虚构工程师署名、认证、客户评价或海外服务网点。

SEO/GEO 以可抓取、可理解、可核对的内容为基础；标记本身不保证排名、富媒体结果或 AI 引用。观察有效询盘、相关搜索展示、点击和被引用情况，避免仅追求文章数量。

## 2026-12 起排期（依据 GSC 2026-08-24 ~ 11-23）

GSC 显示 work-class / observation-class ROV、ROV 机械手与工具、水下爬行器有真实曝光；问句型文章排名 3–7 但曝光少。下一批优先写有曝光支撑、能导向产品页的题目。每篇写完先 `status: draft`，资料核实后再改 `published` 并填 `published_at`（每周二、周四各一篇）。

| 计划日期 | slug（暂定） | 核心关键词 | 导向页面 | 发布前需要的资料 |
|---|---|---|---|---|
| 2026-12-10（已起草 draft） | light-work-class-rov-guide | light work class rov | R-150、R-400、工具页 | 核实 R-150 完整配置与可挂载工具清单后改 published |
| 2026-12-12 | rov-manipulator-arm-selection | rov manipulator / 5 function manipulator | /equipment/rov-tools-accessories/、R-150 | 各 F-ARM 型号重量、水中重量、负载、接口 |
| 2026-12-15 | rov-mooring-chain-inspection-guide | rov mooring inspection / rov mooring chain inspection | R-45、R-150 | 系泊链检测传感器、测厚/尺寸核验方式（2026-12 GSC 新增 131 曝光） |
| 2026-12-17 | r30-vs-r45-inspection-rov | R30 vs R45 inspection ROV | R-30、R-45 | 同一日期的两型配置表 |
| 2026-12-22 | underwater-inspection-crawler-vs-rov | subsea crawler / underwater inspection crawler | A-30、A-400 | 爬行器附着方式、坡度和流速限制 |
| 2026-12-24 | work-class-rov-cost | work class rov price / cost | R-400、R-2000 | 系统组成与报价区间（如无法公开则只写成本构成） |
| 2026-12-29 | hydraulic-rov-tools-guide | rov tooling / hydraulic rov tools | 工具配件页、R-400 | 各工具液压压力、流量、所需动力单元 |
| 2027-01-05 | flooded-tunnel-inspection-report | tunnel inspection report | AD-400、隧洞案例 | 可公开的脱敏报告样例 |
| 2027-01-07 | dredging-pump-pipeline-selection | dredging pump pipeline | AD-100 | 输送距离、扬程、粒径、泵曲线 |

不追：underwater scrubber installation（船舶尾气洗涤塔）、海缆路由测量服务类词、消费级水下无人机。
