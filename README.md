# 粉象购物省钱管家 · Kimi Plugin

版本 1.1.7 ｜ 维护方：粉象生活 ｜ 官网：https://ai.fenxianglife.com

## 安装

- Kimi Code（CLI / Desktop）：在会话里执行 `/plugins install https://github.com/fenxianglife-ai/kimi-plugin-fenxiang-saving-assistant`，完成后 `/reload` 或 `/new` 生效。
- 自定义插件市场：`/plugins marketplace https://github.com/fenxianglife-ai/kimi-plugin-fenxiang-saving-assistant/raw/main/marketplace.json`。
- Kimi Work 桌面端：用内置 Plugin Builder 从本仓库地址导入生成个人插件并安装。

## 提供的三类能力

1. **MCP**：`fenxiang-saving-assistant` 指向公开 Streamable HTTP 端点 `https://api.fenxianglife.com/njia/mcp`，9 个只读比价/历史价/优惠券/选品工具，免 Key 可用。
2. **Skill**：`skills/fenxiang-saving-assistant/SKILL.md`，含导购规则、证据纪律、参考文档与 Python 脚本。
3. **A2A**：通过 `fenxiang-a2a` stdio MCP 桥（`skills/fenxiang-saving-assistant/scripts/fenxiang_a2a.py mcp`）连接线上 A2A 智能体 `https://api.fenxianglife.com/njia/open/a2a`，另提供公开 Agent Card `https://api.fenxianglife.com/njia/open/a2a/.well-known/agent.json`。A2A 需要 `X-Api-Key`：请在运行环境设置 `FENXIANG_A2A_API_KEY`（在 https://ai.fenxianglife.com 自助申请）。未配置 Key 时仅 A2A 工具提示缺 Key，公开 MCP 比价不受影响。

## 依赖、网络与隐私

- 依赖：Python 3.8+（仅用标准库，无需 pip 安装）；远程 MCP 不需要本地 Python。
- 网络：只访问 `https://api.fenxianglife.com`；发送用户查询文本/链接/预算；不下单、不支付。
- 包内不含任何 API Key；不执行 hooks；不收集本地文件。
- 隐私政策：https://ai.fenxianglife.com/legal/assistant-privacy ｜ 用户协议：https://ai.fenxianglife.com/legal/assistant-terms ｜ License：MIT
