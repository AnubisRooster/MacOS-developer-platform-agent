# Graph Report - MacOS-developer-platform-agent  (2026-11-23)

## Corpus Check
- 103 files · ~133,262 words
- Verdict: corpus is large enough that graph structure adds value.
- Unclassified: 7 file(s) not represented in the graph (top: .example 2, (none) 1, .jsonl 1)

## Summary
- 1173 nodes · 2216 edges · 79 communities (39 shown, 40 thin omitted)
- Extraction: 92% EXTRACTED · 8% INFERRED · 0% AMBIGUOUS · INFERRED: 180 edges (avg confidence: 0.89)
- Token cost: 0 input · 0 output

## Community Hubs (Navigation)
- init_db()
- get_session()
- KnowledgeGraph
- run()
- ToolRegistry
- config.yaml
- package.json
- EventBus
- IronClawClient
- test_knowledge_tools.py
- integrations
- test_embeddings.py
- test_platform_e2e.py
- _register_tools()
- main.py
- TestMacOSPaths
- app/page.tsx
- pytest
- compilerOptions
- models.py
- args
- TestEnvironment
- test_event_gateway.py
- gmail.py
- build_failed.yaml
- feeds/page.tsx
- markets/page.tsx
- test_workflow_loader.py
- .get_messages()
- jira_integration.py
- api.ts
- pathlib
- confluence.py
- jenkins.py
- httpx
- fetchApi()
- conftest.py
- jira_created.yaml
- SlackCommandGateway
- RedactingFilter
- AppSecrets
- TestServiceHealth
- TestDashboardAPI
- conversations/page.tsx
- logs/page.tsx
- workflow-runs/page.tsx
- TestVerifyWebhookSignature
- react
- TestDashboardReadsWebhookData
- test_conversation_memory.py
- TestRedact
- TestLoadProjectWorkflows
- next.config.js
- start.sh
- TestSlackWebhook
- build.sh
- setup.sh
- stop.sh
- test.sh

## God Nodes (most connected - your core abstractions)
1. `get_session()` - 68 edges
2. `create_app()` - 64 edges
3. `init_db()` - 45 edges
4. `KnowledgeGraph` - 38 edges
5. `EventBus` - 30 edges
6. `_register_tools()` - 29 edges
7. `run()` - 26 edges
8. `EmbeddingStore` - 24 edges
9. `fetchApi()` - 22 edges
10. `Document` - 21 edges

## Surprising Connections (you probably didn't know these)
- `api_tools()` --indirect_call--> `orchestrator()`  [INFERRED]
  backend/webhooks/server.py → tests/unit/test_backend_orchestrator.py
- `TestWebhookToEventStore` --uses--> `Event`  [INFERRED]
  tests/integration/test_platform_e2e.py → backend/database/models.py
- `TestGitHubWebhook` --uses--> `Event`  [INFERRED]
  tests/unit/test_event_gateway.py → backend/database/models.py
- `TestWorkflowTriggerPipeline` --uses--> `WorkflowRun`  [INFERRED]
  tests/integration/test_platform_e2e.py → backend/database/models.py
- `TestWorkflowEngine` --uses--> `WorkflowRun`  [INFERRED]
  tests/unit/test_workflow_engine.py → backend/database/models.py

## Import Cycles
- None detected.

## Communities (79 total, 40 thin omitted)

### Community 0 - "init_db()"
Cohesion: 0.05
Nodes (26): AgentMemory, Base, Document, Embedding, Event, _get_database_url(), get_engine(), init_db() (+18 more)

### Community 1 - "get_session()"
Cohesion: 0.05
Nodes (44): ChatMessage, ChatSession, get_session(), verify_webhook_signature(), create_app(), api_chat_delete(), api_chat_messages(), api_chat_new() (+36 more)

### Community 2 - "KnowledgeGraph"
Cohesion: 0.06
Nodes (13): KnowledgeGraph, ConfluenceIndexer, _github_headers(), GitHubIndexer, JenkinsIndexer, JiraIndexer, RepositoryIntelligenceIndexer, _upsert_document() (+5 more)

### Community 3 - "run()"
Cohesion: 0.05
Nodes (21): AgentLog, _build_ironclaw(), run(), _workflows_dir(), _get_nested(), _log_to_db(), _render_template(), repl() (+13 more)

### Community 4 - "ToolRegistry"
Cohesion: 0.06
Nodes (14): _register_knowledge_tools(), ToolEntry, ToolRegistry, ToolSchema, ironclaw_mock(), orchestrator(), registry(), _sqlite_in_memory() (+6 more)

### Community 5 - "config.yaml"
Cohesion: 0.04
Nodes (45): agent, max_tokens, name, system_prompt, temperature, version, database, echo (+37 more)

### Community 6 - "package.json"
Cohesion: 0.06
Nodes (37): dependencies, next@^14.1.0, react@^18.2.0, react-dom@^18.2.0, recharts@^3.8.0, devDependencies, autoprefixer@^10.4.17, postcss@^8.4.33 (+29 more)

### Community 7 - "EventBus"
Cohesion: 0.09
Nodes (6): EventBus, _consume(), bus(), _no_redis(), TestEventBusFallback, handler()

### Community 8 - "IronClawClient"
Cohesion: 0.10
Nodes (7): IronClawClient, client(), TestHealth, TestInterpret, TestPlan, TestSelectTools, TestSummarize

### Community 9 - "test_knowledge_tools.py"
Cohesion: 0.08
Nodes (9): KnowledgeTools, _sqlite_in_memory(), TestExplainSystem, TestFindRelatedDocs, TestFindRepo, TestKnowledgeToolDefinitions, TestSearch, TestTraceCommit (+1 more)

### Community 10 - "integrations"
Cohesion: 0.06
Nodes (31): api_token, enabled, url, user, enabled, token, webhook_secret, credentials_file (+23 more)

### Community 11 - "test_embeddings.py"
Cohesion: 0.10
Nodes (8): _chunk_text(), _cosine_similarity(), get_embeddings(), _get_embeddings_ollama(), _get_embeddings_openai(), _sqlite_in_memory(), TestChunking, TestCosineSimilarity

### Community 12 - "test_platform_e2e.py"
Cohesion: 0.16
Nodes (5): ConversationMemory, Orchestrator, AgentConversation, ToolOutput, TestOrchestratorPipeline

### Community 13 - "_register_tools()"
Cohesion: 0.19
Nodes (9): _api(), comment_on_pr(), create_branch(), create_issue(), get_repo_activity(), _get_token(), search_repos(), summarize_pull_request() (+1 more)

### Community 14 - "main.py"
Cohesion: 0.15
Nodes (6): cli(), main(), _start_cloudflared(), _start_ironclaw(), _stop_all_children(), _stop_child()

### Community 16 - "app/page.tsx"
Cohesion: 0.16
Nodes (16): integrationNames, StatusPage(), StatusValue, toStatus(), ModelSelector(), PROVIDERS, Status, StatusCard() (+8 more)

### Community 17 - "pytest"
Cohesion: 0.14
Nodes (4): AgentEvent, EventSource, TestAgentEvent, TestEventSource

### Community 18 - "compilerOptions"
Cohesion: 0.11
Nodes (17): compilerOptions, allowJs, esModuleInterop, incremental, isolatedModules, jsx, lib, module (+9 more)

### Community 20 - "args"
Cohesion: 0.12
Nodes (16): actions, args, description, on_failure, tool, channel, github_url, owner (+8 more)

### Community 22 - "test_event_gateway.py"
Cohesion: 0.13
Nodes (7): client(), _sqlite_in_memory(), TestGitHubWebhook, TestGmailWebhook, TestHealthEndpoint, TestJenkinsWebhook, TestJiraWebhook

### Community 24 - "gmail.py"
Cohesion: 0.20
Nodes (7): extract_action_items(), _get_credentials_path(), _get_service(), _get_token_path(), read_emails(), send_email(), summarize_thread()

### Community 25 - "build_failed.yaml"
Cohesion: 0.13
Nodes (14): actions, args, description, on_failure, tool, build_number, channel, job (+6 more)

### Community 26 - "feeds/page.tsx"
Cohesion: 0.21
Nodes (14): EmailRow(), FeedsPage(), LinkedInPost(), NotConfigured(), Tab, XPost(), EmailMessage, FeedPost (+6 more)

### Community 27 - "markets/page.tsx"
Cohesion: 0.23
Nodes (13): ASSET_ORDER, ChartTooltip(), formatLargeNumber(), formatPrice(), MarketsPage(), PriceCard(), PriceChart(), PriceChartProps (+5 more)

### Community 28 - "test_workflow_loader.py"
Cohesion: 0.13
Nodes (4): TestLoadAllWorkflows, TestLoadWorkflow, TestWorkflowAction, TestWorkflowDefinition

### Community 30 - "jira_integration.py"
Cohesion: 0.28
Nodes (6): _api(), create_ticket(), _get_config(), get_ticket_details(), link_github_issue(), update_ticket()

### Community 31 - "api.ts"
Cohesion: 0.24
Nodes (10): EventsPage(), payloadPreview(), WorkflowsPage(), Event, fetchEvents(), fetchWorkflows(), IntegrationsConfig, MarketsHistoryResponse (+2 more)

### Community 33 - "confluence.py"
Cohesion: 0.26
Nodes (5): _api(), create_page(), _get_config(), search_docs(), summarize_page()

### Community 34 - "jenkins.py"
Cohesion: 0.26
Nodes (5): _api(), fetch_build_logs(), get_build_status(), _get_config(), trigger_build()

### Community 35 - "httpx"
Cohesion: 0.27
Nodes (5): _api(), _get_token(), read_channel_history(), respond_to_command(), send_message()

### Community 36 - "fetchApi()"
Cohesion: 0.32
Nodes (11): ChatPage(), MessageBubble(), ChatMessageItem, ChatSessionSummary, createChatSession(), deleteChatSession(), fetchApi(), fetchChatMessages() (+3 more)

### Community 37 - "conftest.py"
Cohesion: 0.26
Nodes (7): env_secrets(), event_bus(), memory(), _reset_db_globals(), _reset_secrets_cache(), tmp_workflow_dir(), tool_registry()

### Community 38 - "jira_created.yaml"
Cohesion: 0.18
Nodes (10): actions, args, on_failure, tool, channel, text, description, enabled (+2 more)

### Community 41 - "RedactingFilter"
Cohesion: 0.22
Nodes (3): redact(), RedactingFilter, TestRedactingFilter

### Community 43 - "AppSecrets"
Cohesion: 0.25
Nodes (3): AppSecrets, get_secrets(), TestAppSecrets

### Community 46 - "conversations/page.tsx"
Cohesion: 0.47
Nodes (5): ConversationsPage(), MessageBubble(), Conversation, fetchConversations(), Message

### Community 47 - "logs/page.tsx"
Cohesion: 0.47
Nodes (5): LevelFilter, logLineColor(), LogsPage(), fetchLogs(), LogEntry

### Community 48 - "workflow-runs/page.tsx"
Cohesion: 0.53
Nodes (5): formatDuration(), statusBadge(), WorkflowRunsPage(), fetchWorkflowRuns(), WorkflowRun

### Community 51 - "react"
Cohesion: 0.50
Nodes (4): ToolsPage(), fetchTools(), Tool, react

## Knowledge Gaps
- **40 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `get_session()` connect `get_session()` to `init_db()`, `KnowledgeGraph`, `run()`, `ToolRegistry`, `test_embeddings.py`, `test_platform_e2e.py`, `models.py`, `test_event_gateway.py`, `logging`?**
  _High betweenness centrality (0.044) - this node is a cross-community bridge._
- **Are the 7 inferred relationships involving `create_app()` (e.g. with `AgentConversation` and `AgentLog`) actually correct?**
  _`create_app()` has 7 INFERRED edges - model-reasoned connections that need verification._
- **Should `init_db()` be split into smaller, more focused modules?**
  _Cohesion score 0.051929824561403506 - nodes in this community are weakly interconnected._
- **Why does `create_app()` connect `get_session()` to `init_db()`, `run()`, `AppSecrets`, `test_platform_e2e.py`, `main.py`, `models.py`, `test_event_gateway.py`?**
  _High betweenness centrality (0.041) - this node is a cross-community bridge._
- **Are the 9 inferred relationships involving `KnowledgeGraph` (e.g. with `KnowledgeEdge` and `KnowledgeNode`) actually correct?**
  _`KnowledgeGraph` has 9 INFERRED edges - model-reasoned connections that need verification._
- **Should `get_session()` be split into smaller, more focused modules?**
  _Cohesion score 0.05010351966873706 - nodes in this community are weakly interconnected._
- **Why does `EventBus` connect `EventBus` to `pathlib`, `get_session()`, `run()`, `conftest.py`, `test_platform_e2e.py`, `main.py`, `bus.py`?**
  _High betweenness centrality (0.035) - this node is a cross-community bridge._