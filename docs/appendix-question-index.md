[← 返回总目录](../README.md)

# 附录：原题编号速查索引与资料口径

## 原题编号与模块映射总表

| 原题编号 | 所属模块 | 公司 / 来源类型 | 核心考点摘要 | 原始来源 |
|-|-|-|-|-|
| `N-BD-01` | 模块一、二、七 | 字节 · Agent Infra 一面（第一人称自述，首发 2026-09-17） | Agent Loop、Harness 职责、LangChain/LangGraph 边界、MCP/Skill、E2B 沙箱、Memory 分类 | [牛客原帖](https://m.nowcoder.com/discuss/930155293864914944) |
| `N-BD-02` | 模块二、三、四、六 | 字节 · 抖音电商二面（第一人称自述，首发 2026-10-07） | CLI/MCP/Skill 选型与低延迟、子 Agent 分块汇总溢出、长合同切分与渐进披露、强约束事实与评估器防幻觉 | [牛客原帖](https://www.nowcoder.com/discuss/937314680270311424) |
| `N-BD-03` | 模块五 | 字节 · Agent 开发一面（第一人称自述，首发 2026-09-15） | RAG 全链路、Chunk 切分、Query 改写、混合检索与 Reranker、Function Calling vs RAG | [牛客原帖](https://www.nowcoder.com/discuss/929406267141914624) |
| `BD-2` | 模块三、四 | 字节 · 4 年经验面（第一人称自述+加工，首发 2026-09-09） | 100+ 工具路由选择、上下文窗口压缩与信息防丢失 | [牛客原帖](https://www.nowcoder.com/feed/main/detail/ee6977178cc546e386791998a8d0bcf7) |
| `BD-3` | 模块二 | 字节 · 二面流式响应（第三方转述，首发 2026-09-22） | 流式响应与流式工具 JSON 参数解析时机、SDK 四层职责拆解 | [51CTO](https://www.51cto.com/article/856685.html) |
| `BD-P` | 模块二、六 | 字节 · AI Agent 实习一面（第一人称自述，首发 2026-04-17） | 图片评测集设计与自动化提效、覆盖度/通过率/badcase 归因、Agent Skill 做 UI 自动化 | [牛客原帖](https://www.nowcoder.com/feed/main/detail/9c5a2738a6da4794b1cff45b04f1aaed) |
| `ZH-BD` | 模块二、三、四 | 字节 · 一面（知乎专栏供稿/整理，首发 2026-08-27） | Skills 管理与加载、单 vs 多 Agent 选型、Token 核算与压缩验证 | [知乎专栏](https://zhuanlan.zhihu.com/p/2076372437961281781) |
| `TX-1` | 模块三、五、七 | 腾讯 · 后端实习一面（第一人称自述，首发 2026-04-23） | 多 Agent 编排流程、RAG 知识库不停服更新、跨境汇款失败中断与重试安全 | [牛客原帖](https://www.nowcoder.com/feed/main/detail/144c6ae334b24c0aa643ed43ccfebaac) |
| `TX-2` | 模块二 | 腾讯 · 二面（第三方转述，首发 2026-06-29） | 海量 Skill 冷启动延迟、按需加载与缓存策略 | [CSDN](https://blog.csdn.net/qq359605040/article/details/162334816) |
| `N-TX-01` | 模块六、七 | 腾讯 · 元宝/内容安全实习三轮（第一人称自述，首发 2026-09-03） | 评测集构建/覆盖/人工归因、自动造集保真校验、云端 Agent 输出安全校验方案 | [牛客原帖](https://www.nowcoder.com/feed/main/detail/60f381f558a848ceac18c666268dc7da) |
| `ZH-AL` | 模块一、二、四、六、七 | 阿里星 · 算法三面（第一人称自述，首发 2026-10-07） | 自研框架动机、第三方 MCP 接入、长上下文约束退化、成功率 `38%→71%` 定义测量、跨会话污染修复、模型 vs 规则三判据 | [知乎专栏](https://zhuanlan.zhihu.com/p/2091312052023324853) |
| `AL-2` | 模块五 | 阿里 · 校招一面（第三方汇编，首发 2026-06-06） | 异构数据（图片）检索处理流程、召回率与忠实度理解 | [CSDN](https://blog.csdn.net/weixin_44151034/article/details/161729146) |
| `N-AL-1` | 模块五 | 阿里云二面（第一人称自述，首发 2026-04-22） | RAG 切分窗口设计、向量检索准确性评估校验 | [牛客原帖](https://www.nowcoder.com/feed/main/detail/b0a0fc09ba0b408c9df84d38c6d1eb83) |

## 资料边界与原归档指引

- **可信度口径**：原题库中腾讯、字节、阿里题目源自候选人公开面经或专栏整理，自述优化数据（如 `38%→71%`）不代表公司官方指标；已剔除早期 Prompt 模板对比、第三方模拟题及过时日志记录。
- **资料来源**：涵盖腾讯、字节跳动、阿里巴巴等一线工程面经整理，以及 [AI Engineer CODE 2026](https://ai.engineer/code/2026/talks) 官方大会工程实践案例。

---

上一篇：[模块八：生产级软件工程落地、推理性能与成本优化](08-production-engineering.md) ｜ [返回总目录](../README.md)
