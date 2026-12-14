# InspirAI Skill Market

> This fork is archived. Use [inspirai-store/skill-market](https://github.com/inspirai-store/skill-market) for current plugins and updates, including apple-gift-card.

A collection of AI-powered plugins for Claude Code.

## Installation

Add this marketplace to your Claude Code:

```bash
claude plugin marketplace add inspirai-store/skill-market
```

Or in Claude Code interactive mode:
```
/plugin marketplace add inspirai-store/skill-market
```

Then browse and install plugins:
```
/plugin
```

## Available Plugins

| Plugin | Description |
|--------|-------------|
| [gen](./plugins/gen-skill/) | 通用素材生成 - AI 图片/视频/音频/文本/截图，支持多 Provider |
| [apispec](./plugins/apispec-skill/) | API 规范管理工具 - 跨项目 API 文档的初始化、更新、查询与搜索 |
| [aliyun](./plugins/aliyun-skill/) | 阿里云资源管理 - ECS、OSS、DNS、RDS、ACK、ACR、SLB、AI |
| [wxm](./plugins/wxm-skill/) | 微信小程序开发调试 - 编译、截图、日志、测试与 UI 迭代 |
| [deploy](./plugins/deploy-skill/) | 智能部署 - 自动检测策略，预检查、发布、监控一体化 |
| [audit](./plugins/skill-audit/) | Skill 重叠分析 - 检测功能重复，辅助精简配置 |
| [evo](./plugins/evo-skill/) | 技能自我进化 - 检测流程问题信号，生成报告，引导改进 |
| [chplg-devtools](./plugins/chplg-devtools-skill/) | Chrome 扩展调试 - 收集日志、错误、网络请求，MCP 集成查询 |
| [apple-gift-card](./plugins/apple-gift-card-skill/) | 美区 Apple 电子礼品卡 · Amazon 下单与查单、邮件领取、访问受限排查和 App Store 兑换 |

### Install Apple Gift Card from the maintained marketplace

```bash
claude plugin marketplace add inspirai-store/skill-market
claude plugin install apple-gift-card@skill-market
```

## Install a specific plugin

```bash
claude plugin install gen@skill-market
```

## License

MIT
