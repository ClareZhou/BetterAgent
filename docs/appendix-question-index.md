[← 返回总目录](../README.md)

# 附录：原题编号速查索引与资料说明

## 原题编号与所在模块速查表

| 原题编号 | 在手册哪个模块 | 公司 / 资料来源 | 题目到底在考什么 | 原帖参考链接 |
|-|-|-|-|-|
| `N-BD-01` | 模块一、二、七 | 字节 · Agent Infra 一面（第一人称面经，2026-09-17） | Agent Loop 结构、Harness 核心职责、LangChain/LangGraph 区别、MCP/Skill 了解、E2B 执行沙箱、Memory 分类 | [牛客原帖](https://m.nowcoder.com/discuss/930155293864914944) |
| `N-BD-02` | 模块二、三、四、六 | 字节 · 抖音电商二面（第一人称面经，2026-10-07） | CLI/MCP/Skill 选型与低延迟、子 Agent 分块汇总防溢出、长合同切分与渐进披露、强约束下怎么防评估模型幻觉 | [牛客原帖](https://www.nowcoder.com/discuss/937314680270311424) |
| `N-BD-03` | 模块五 | 字节 · Agent 开发一面（第一人称面经，2026-09-15） | RAG 全流程与怎么提召回率、Chunk 切分思路、Function Calling 和 RAG 的分工 | [牛客原帖](https://www.nowcoder.com/discuss/929406267141914624) |
| `BD-2` | 模块三、四 | 字节 · 4 年经验 Agent 岗（面经+复盘，2026-09-09） | 100 多个工具怎么让模型找准、上下文窗口涨了怎么压、压丢了怎么救 | [牛客原帖](https://www.nowcoder.com/feed/main/detail/ee6977178cc546e386791998a8d0bcf7) |
| `BD-3` | 模块二 | 字节 · 二面流式响应（第三方复盘，2026-09-22） | 流式返回与流式工具参数 JSON 半截怎么处理、拆穿 SDK 到底帮你做了哪几层 | [51CTO](https://www.51cto.com/article/856685.html) |
| `BD-P` | 模块二、六 | 字节 · AI Agent 实习一面（第一人称面经，2026-04-17） | 图片评测集设计、自动化跑测提效、通过率与 badcase 归因、Skill 做 UI 自动化细节 | [牛客原帖](https://www.nowcoder.com/feed/main/detail/9c5a2738a6da4794b1cff45b04f1aaed) |
| `ZH-BD` | 模块二、三、四 | 字节 · 一面（知乎专栏整理，2026-08-27） | Skill 怎么管理和加载、单 vs 多 Agent 怎么选、Token 怎么算以及怎么确认压缩完了 | [知乎专栏](https://zhuanlan.zhihu.com/p/2076372437961281781) |
| `TX-1` | 模块三、五、七 | 腾讯 · 后端实习一面（第一人称面经，2026-04-23） | 多 Agent 怎么编排、RAG 知识库怎么不停服更新、跨境汇款超时中断和重试资金安全 | [牛客原帖](https://www.nowcoder.com/feed/main/detail/144c6ae334b24c0aa643ed43ccfebaac) |
| `TX-2` | 模块二 | 腾讯 · 二面（第三方转述，2026-06-29） | 海量 Skill 的冷启动延迟、按需加载与缓存策略 | [CSDN](https://blog.csdn.net/qq359605040/article/details/162334816) |
| `N-TX-01` | 模块六、七 | 腾讯 · 元宝/内容安全三轮（第一人称面经，2026-09-03） | 评测集构建与人工归因、自动造集怎么保真不瞎编、云端 Agent 输出安全校验 | [牛客原帖](https://www.nowcoder.com/feed/main/detail/60f381f558a848ceac18c666268dc7da) |
| `ZH-AL` | 模块一、二、四、六、七 | 阿里星 · 算法三面（第一人称面经，2026-10-07） | 自研框架动机、第三方 MCP 接入、长上下文约束退化、成功率 `38%→71%` 怎么测、跨会话串台修复、模型 vs 规则怎么选 | [知乎专栏](https://zhuanlan.zhihu.com/p/2091312052023324853) |
| `AL-2` | 模块五 | 阿里 · 校招一面（第三方汇编，2026-06-06） | 文档里图片表格等异构数据怎么查、召回率和忠实度怎么理解 | [CSDN](https://blog.csdn.net/weixin_44151034/article/details/161729146) |
| `N-AL-1` | 模块五 | 阿里云二面（第一人称面经，2026-04-22） | RAG 切分窗口怎么设计、向量检索准不准怎么校验 | [牛客原帖](https://www.nowcoder.com/feed/main/detail/b0a0fc09ba0b408c9df84d38c6d1eb83) |

## 资料可信度与原档查找说明

- **数据口径提醒**：上面列出的腾讯、字节、阿里真题来自候选人在公开社区发的面经或专栏整理，里面出现的项目优化数据（例如 `38%→71%`）是候选人自述，不代表公司官方考核标准；本手册已删掉早期的 Prompt 模板对比、第三方模拟题以及过时更新日志。

---

[返回总目录](../README.md) ｜ 上一篇：[模块八：工程落地与性能](08-production-engineering.md)
