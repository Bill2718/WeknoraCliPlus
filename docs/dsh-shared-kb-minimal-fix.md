# 共享知识库检索与问答

`0.1.0-shared.3` 基于官方 `@wxg-prc-cpg/dsh-weknora@0.1.0`，同时覆盖按名称选库和未点名时的默认检索。使用现有 WeKnora API，无需修改服务端或提高凭据权限。

## 如何选库

| 提问或配置 | 检索范围 |
| --- | --- |
| “星河项目验收的交付口令是什么？” | 未配置范围时，自动合并当前空间和共享列表，按知识库 ID 去重。即使只有共享库，也可直接问答。 |
| “从《工程团队资料》知识库查验收口令” | Agent 使用列表工具的可选参数 `name` 精确匹配，再把唯一匹配的 ID 传给检索或问答。重名或找不到时，工具提示 Agent 先询问。 |
| 调用指定了 `knowledge_base_ids` | 仅使用指定的库。 |
| 已配置 `knowledgeBaseIds` 或 `WEKNORA_KNOWLEDGE_BASE_IDS` | 没有显式指定库时，仅使用配置的库。希望自动查全部库时，清空默认 ID 并重新加载插件。 |
| 指定文档或使用自定义 Agent | 保留原有文档筛选和服务端 Agent 的选库规则，不自动追加共享库。 |

[客户端](../src/client.ts) 使用同一凭据调用 `GET /knowledge-bases` 和 `GET /shared-knowledge-bases`。共享库 ID 来自 `data[].knowledge_base.id`。[工具实现](../src/tools.ts) 在自动选库时保留当前空间列表缓存，每次重新读取共享列表。分享和撤权在下次自动检索时生效，无需重启。共享列表返回 403 或 404 时，仍可使用当前空间列表。两者均不可用时提示检查凭据。

## 实际查了几个库：scope 块与 verify_scope

服务端对不可读的库是**静默跳过**（ACL 失败 = `continue`，不报错），客户端无法从响应直接得知"到底查了几个库"。插件用三层方案逼近真相：

1. **每次检索附带 `scope` 块**（零额外请求）：`requested_kbs`（请求的库数）与 `hit_kb_ids`（结果里出现过的 `knowledge_base_id` 去重）求差集，加上 `meta.rerank.candidate_count`（rerank 前候选量，来自 `/knowledge-search` 响应的 `meta` 字段）。渲染页脚一行：`范围：请求 N 库 · 命中 M 库 · 候选 C · 返回 R 段`。
2. **`verify_scope: true` 按需核实**：只对未命中的库逐个 `GET /knowledge-bases/{id}`（200=可读、403/404=不可读），区分"没有相关内容"和"分享被撤销"。网络故障记为未知而非不可读，避免误报。
3. **措辞约定**：未命中 ≠ 不可读。未经探测时只说"未命中、原因未核实"；探测后才能说"不可读（分享可能已撤销）"。

新增客户端方法：`searchWithMeta()`（返回 `{ data, meta }`，`search()` 委托它保持原签名）与 `probeKnowledgeBase()`。字段命名与 WeKnora 服务端 C 方案的 `meta.scope`（requested/resolved/skipped/candidates）对齐，将来服务端支持 `scope` 参数时插件可平移切换数据来源。


## 验收步骤

1. 使用两个测试账号。甲把含独特答案标记的知识库只读共享给乙，乙开始时没有自有库。使用乙的同一把 API Key，清空默认 ID。
2. 新会话只输入业务问题，不给库名或 ID。分别检查 `weknora_search` 和普通 `weknora_ask` 的请求体、引用和答案标记。
3. 乙创建自有库后重新加载插件，确认未点名时请求同时包含两个 ID，且共享库原文仍能命中。保持进程运行，撤销分享后再次提问，确认请求不含共享库 ID。恢复分享后重新验证。
4. 分别显式传入自有库 ID 和配置默认自有库 ID，确认两种情况下请求都不追加共享库。按共享库名称提问时确认只查询目标库。

在本仓库根目录执行 `npm ci`、`npm run typecheck`、`npm test`。执行 `DSH_BIN=/path/to/dsh npm run e2e` 可复测三个模拟场景。Go 契约测试需在含本次改动的 WeKnora 主仓库运行 `go test ./packages/dsh-weknora/contract/...`（需要 C 编译器：pg_query_go 依赖 cgo）。

scope 块的验收：检索后检查 `scope.requested_kbs`/`hit_kbs`/`missed_kbs` 与渲染页脚一致；传 `verify_scope: true` 后，被撤销分享的库会出现在 `unreadable_kb_ids`，内容不相关的库核实为可读。
