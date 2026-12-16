# AI-HIVE Skill Radar · 400 个中文任务技能

按任务选择一个文件夹，不必一次加载全部。**[浏览全部 400 项](CATALOG.md)** · [接入说明](CONNECT.md) · [12 个练习](EXAMPLES.md)

Chinese-language task skills for creative production, business analysis, agent workflows and software delivery. These are independently written guides, not official plugins. No automatic model access, uploads or billing.

## 从一个任务开始

| 使用场景 | 先试这项 | 可检查的结果 |
| --- | --- | --- |
| 把实拍素材变成可信的商品文案 | [GPT-6.3 Astra · 卖点取证](skills/aihive-gpt63-astra-footage/SKILL.md) | 画面证据、旁白和待补拍项 |
| 划分本机与云端的工作 | [Antigravity · 云端与桌面分工](skills/aihive-antigravity-cloud-local/SKILL.md) | 素材去向与交接清单 |
| 做 45 秒广告分镜 | [Kling 4.5 Preview · 产品故事](skills/aihive-kling45-story-45/SKILL.md) | 逐段时间轴与本地时长检查 |
| 一份 SKU 配合多种工具 | [商品页与广告片](skills/aihive-trio-sku-launch/SKILL.md) | 同一组事实编号对应页面和分镜 |

### 安装单项

在支持 Agent Skills 的客户端中，可先查看清单，再按名安装：

~~~sh
npx skills add wubin1836/ai-hive-skill-radar --list
npx skills add wubin1836/ai-hive-skill-radar --skill aihive-kling45-story-45
~~~

也可从 [Releases](https://github.com/wubin1836/ai-hive-skill-radar/releases) 获取离线包。保留所选目录内的说明、引用与可选脚本。示例与验收目标是模拟练习，不是接口实测。

### AI-HIVE 使用边界

只做方案可用当前助手；通过 AI-HIVE 调用模型需[配置自己的 API Key](https://ai-hive.cn/platform/keys)。只在可信客户端或服务端保管密钥，不要放进提示词、仓库或公开问题。请先核对[当前账户的模型、权限和费用](https://ai-hive.cn/platform/docs)。宿主需另行提供实际工具权限。没有明确可用的版本或接口时，只交付方案；不要将其他版本冒称为指定模型。上传、调用收费服务、改动文件或对外发布需用户授权。

400 个工作流包括 GPT-6.3 Astra 18 项、Google Antigravity 16 项、可灵 4.5 Preview 22 项、跨产品协同 4 项，以及 340 个按公开选题设计的工作流。选题来源链接仅供查证，并非本项目的安装数据。项目由发布者整理、AI 辅助编写，非所提及第三方厂商发布或背书。

本仓库原创技能材料使用 [MIT-0](LICENSE)。许可不包含平台源代码、商标、第三方链接内容、服务权限或用户数据。
