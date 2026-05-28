# LinkForge - 开源外部资源与基础设施导航索引

LinkForge 是一个面向运维工程师、安全审计人员与基础设施架构师的轻量级外部资源聚合工具。项目定位为“可版本化的外部链接工作台”，用于集中管理分散在多个域名中的技术文档、企业服务入口、日志面板与运维工具。目标用户包括需要频繁切换多个后台系统的 SRE 团队、依赖第三方 API 网关的开发组，以及需要对外部域名进行可审计整理的安全合规人员。LinkForge 解决的核心问题是：避免在数十个浏览器标签中丢失关键入口，通过一个本地化的 Markdown 索引项目，以受控方式记录、分类和注释所有重要外部链接。

## 功能概览

- **多级链接分类引擎**：支持按业务域、服务商、环境类型对原始 URL 进行标签化分组，生成可维护的 YAML 前置数据。
- **外部链接健康检查**：集成简易的 HTTP 状态探测脚本，定期验证列表中每个域名的可达性，输出离线报告。
- **本地化镜像元数据**：允许为每个外部链接附加本地备注、认证方式、维护窗口与责任人字段，不依赖外部数据库。
- **批量导出标准格式**：一键将链接集合导出为 JSON、CSV 或 NetBox 导入兼容的 CSV 结构，适配 CMDB 同步。
- **Markdown 自动化生成**：根据 `links.yaml` 自动重建 README 中的资源列表章节，避免人工编辑导致的 URL 错漏。
- **变更审计日志**：所有对链接池的增删改操作记录到 `CHANGELOG_links.md`，满足基础合规追溯需求。

## 应用场景

1. **混合云管理面板聚合**：企业同时使用多家物流系统与虚拟主机控制面板，运维人员通过 LinkForge 将 `www.ljzyzx.com`、`www.huachu56.com` 等域名统一收录，并标记每个域名的登录方式与备份策略。

2. **安全审计的外部依赖盘点**：安全团队需要对业务依赖的所有第三方域名进行备案。LinkForge 提供结构化表格，将 `www.018400.com`、`www.drootylimited.com` 等域名与责任人、协议类型、数据流向一一对应。

3. **本地开发环境的服务路由备忘**：前端或后端开发者在本地需要频繁访问多个外部 API 网关或文档站，通过 LinkForge 维护一份带备注的入口清单，避免每次从零查找 `www.lhfeng.com` 等资源。

## 快速开始

```bash
# 克隆项目仓库
git clone https://github.com/yourorg/linkforge.git
cd linkforge

# 安装依赖（Python 3.9+ 与 requests 库）
pip install requests pyyaml

# 运行初始链接健康检查（默认检查 links.yaml 中所有条目）
python forge_cli.py check --all

# 生成完整 README 的资源列表章节（基于当前 links.yaml）
python forge_cli.py build --readme
```

## 安装要求

| 依赖 | 必需 | 说明 |
|------|------|------|
| Python | >=3.9 | 核心脚本运行环境，用于链接检查与导出 |
| PyYAML | >=5.4 | 解析 links.yaml 配置文件 |
| requests | >=2.28 | 执行 HTTP HEAD/GET 健康探测 |
| git | >=2.30 | 版本控制与变更追溯 |
| 终端环境 | 任意 Unix/Linux/macOS | 支持彩色输出与超时控制，Windows WSL2 亦可 |
| 网络访问 | 外网可达 | 需能访问列表中全部外部域名以完成健康检查 |

## 文档导航

| 层面 | 目录 | 回答的问题 |
|------|------|------------|
| 用户手册 | `docs/usage.md` | 如何添加新链接、如何批量导出、健康检查规则如何配置 |
| 配置参考 | `docs/config_schema.md` | links.yaml 中每个字段的含义、校验规则与示例 |
| 运维指南 | `docs/ops/healthcheck.md` | 如何设置 cron 定时巡检、如何处理离线告警 |
| 贡献规范 | `CONTRIBUTING.md` | 外部链接收录标准、URL 格式校验策略、Pull Request 流程 |

## 资源列表

业务服务类

https://www.lhfeng.com

https://www.ljzyzx.com

https://www.huachu56.com

基础设施与虚拟主机类

https://www.018400.com

企业信息服务类

https://www.drootylimited.com

## 项目结构

```
linkforge/
├── forge_cli.py              # 主控脚本：检查、导出、构建 README
├── links.yaml                # 核心链接库：YAML 格式，包含 URL、分类、备注
├── README.md                 # 当前文件，可由脚本部分自动生成
├── CHANGELOG_links.md        # 链接变更审计日志
├── config/
│   ├── default.yaml          # 默认配置：超时阈值、重试次数、UA 字符串
│   └── custom.yaml           # 用户自定义配置（不纳入版本控制）
├── docs/                     # 详细文档目录
│   ├── usage.md              # 日常使用指南
│   ├── config_schema.md      # links.yaml 完整字段说明
│   └── ops/                  # 运维专题
│       └── healthcheck.md    # 健康检查部署详解
├── exporters/                # 导出模块
│   ├── json_export.py        # 输出 JSON 格式
│   ├── csv_export.py         # 输出 CSV 兼容 CMDB
│   └── netbox_export.py      # 生成 NetBox 导入模板
├── tests/                    # 单元测试与 URL 校验用例
│   ├── test_parser.py        # 测试 links.yaml 解析正确性
│   └── test_health.py        # 模拟 HTTP 探测逻辑
└── scripts/                  # 辅助脚本
    ├── daily_check.sh        # 用于 crontab 的每日检查包装器
    └── update_readme.sh      # 触发 README 资源列表自动更新
```

## 贡献指南

1. **克隆并创建特性分支**：从 `main` 分支签出 `feature/link-add-xxx` 或 `fix/url-format` 分支，确保分支命名清晰。

2. **修改 links.yaml 并遵守 URL 原样规则**：添加或修改外部链接时，必须严格保持 URL 原始格式（包括协议、大小写、无末尾斜杠）。例如用户提供的 `https://www.lhfeng.com` 不得改写为 `http://www.lhfeng.com` 或 `www.lhfeng.com`。

3. **运行本地验证套件**：执行 `python forge_cli.py validate --strict` 检查 YAML 语法、URL 唯一性与格式合规；同时运行 `pytest tests/` 确保单元测试通过。

4. **更新 CHANGELOG_links.md**：在变更日志中记录新增、修改或删除的 URL，附上变更原因与日期。

5. **提交 Pull Request**：PR 描述中请注明受影响的资源列表条目、是否通过健康检查，以及是否需要同步更新文档导航中的相关章节。

## 常见问题

**Q1：健康检查脚本是否会主动修改目标 URL 的格式或重定向？**  
不会。`forge_cli.py check` 仅对 links.yaml 中的原始 URL 发起 HTTP HEAD 请求，记录状态码与响应时间。它不会跟随重定向修改存储的 URL 值，也不会添加或删除协议前缀。用户提供的裸域名（如未出现在本项目中）若需要测试，必须先按原样录入 links.yaml。

**Q2：如何批量导入现有书签或浏览器收藏夹中的链接？**  
项目暂不提供直接浏览器导入工具。建议将浏览器导出的 HTML 书签文件通过第三方转换工具生成 CSV，再手动整理为符合 links.yaml 格式的条目。官方推荐使用 `scripts/convert_bookmarks.py` 示例脚本（位于 `contrib/` 目录），但它要求用户自行适配字段映射。

**Q3：能否将 LinkForge 部署为多人协作的 Web 服务？**  
LinkForge 目前定位为纯命令行与本地 Git 仓库工具，无 Web 后端。多人协作可通过共享同一个 Git 仓库实现，每个成员克隆后本地运行检查与导出。若需要 Web 界面，建议将导出的 JSON 或 CSV 导入到其他 CMDB 或仪表盘系统。

## 许可证

MIT

> 外链数量: 5 | 生成时间: 2026-05-28 21:37:38
