# Graph Report - MacOS-developer-platform-agent  (2026-12-15)

## Corpus Check
- 104 files · ~133,304 words
- Verdict: corpus is large enough that graph structure adds value.
- Unclassified: 6 file(s) not represented in the graph (top: .example 2, (none) 1, .jsonl 1)

## Summary
- 1178 nodes · 2221 edges · 81 communities (47 shown, 34 thin omitted)
- Extraction: 92% EXTRACTED · 8% INFERRED · 0% AMBIGUOUS · INFERRED: 179 edges (avg confidence: 0.89)
- Token cost: 0 input · 0 output

## Community Hubs (Navigation)
- KnowledgeGraph
- engine.py
- IronClawClient
- EventBus
- config.yaml
- package.json
- test_knowledge_tools.py
- secrets.py
- main.py
- integrations
- ToolRegistry
- get_session()
- EmbeddingStore
- create_app()
- init_db()
- TestEnvironment
- logging
- _register_tools()
- api.ts
- TestMacOSPaths
- test_workflow_loader.py
- embeddings.py
- compilerOptions
- .handle_message()
- args
- test_backend_orchestrator.py
- test_event_gateway.py
- gmail.py
- test_platform_e2e.py
- build_failed.yaml
- feeds/page.tsx
- markets/page.tsx
- test_platform_models.py
- _log_event()
- .get_messages()
- jira_integration.py
- react
- types.py
- confluence.py
- jenkins.py
- httpx
- app/page.tsx
- TestBackendToolRegistry
- jira_created.yaml
- models.py
- server.py
- test_embeddings.py
- SlackCommandGateway
- ModelSelector.tsx
- TestServiceHealth
- launcher.py
- full_app()
- TestDashboardAPI
- conversations/page.tsx
- events/page.tsx
- workflow-runs/page.tsx
- pytest
- TestDashboardReadsWebhookData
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
- `TestOrchestratorPipeline` --uses--> `Orchestrator`  [INFERRED]
  tests/integration/test_platform_e2e.py → backend/agent/orchestrator.py
- `TestWebhookToEventStore` --uses--> `Event`  [INFERRED]
  tests/integration/test_platform_e2e.py → backend/database/models.py
- `TestGitHubWebhook` --uses--> `Event`  [INFERRED]
  tests/unit/test_event_gateway.py → backend/database/models.py
- `TestOrchestratorPipeline` --uses--> `ToolOutput`  [INFERRED]
  tests/integration/test_platform_e2e.py → backend/database/models.py
- `TestOrchestratorHandleMessage` --uses--> `ToolOutput`  [INFERRED]
  tests/unit/test_backend_orchestrator.py → backend/database/models.py

## Import Cycles
- None detected.

## Communities (81 total, 34 thin omitted)

### Community 0 - "KnowledgeGraph"
Cohesion: 0.06
Nodes (13): KnowledgeGraph, ConfluenceIndexer, _github_headers(), GitHubIndexer, JenkinsIndexer, JiraIndexer, RepositoryIntelligenceIndexer, _upsert_document() (+5 more)

### Community 1 - "engine.py"
Cohesion: 0.06
Nodes (20): AgentLog, WorkflowRun, _get_nested(), _log_to_db(), _render_template(), repl(), _resolve_args(), WorkflowEngine (+12 more)

### Community 2 - "IronClawClient"
Cohesion: 0.07
Nodes (7): IronClawClient, client(), TestHealth, TestInterpret, TestPlan, TestSelectTools, TestSummarize

### Community 3 - "EventBus"
Cohesion: 0.06
Nodes (13): EventBus, _consume(), env_secrets(), event_bus(), memory(), _reset_db_globals(), _reset_secrets_cache(), tmp_workflow_dir() (+5 more)

### Community 4 - "config.yaml"
Cohesion: 0.04
Nodes (45): agent, max_tokens, name, system_prompt, temperature, version, database, echo (+37 more)

### Community 5 - "package.json"
Cohesion: 0.06
Nodes (37): dependencies, next@^14.1.0, react@^18.2.0, react-dom@^18.2.0, recharts@^3.8.0, devDependencies, autoprefixer@^10.4.17, postcss@^8.4.33 (+29 more)

### Community 6 - "test_knowledge_tools.py"
Cohesion: 0.08
Nodes (9): KnowledgeTools, _sqlite_in_memory(), TestExplainSystem, TestFindRelatedDocs, TestFindRepo, TestKnowledgeToolDefinitions, TestSearch, TestTraceCommit (+1 more)

### Community 7 - "secrets.py"
Cohesion: 0.07
Nodes (8): AppSecrets, get_secrets(), redact(), RedactingFilter, TestAppSecrets, TestRedact, TestRedactingFilter, TestVerifyWebhookSignature

### Community 8 - "main.py"
Cohesion: 0.10
Nodes (10): _build_ironclaw(), cli(), index(), main(), reindex_embeddings(), run(), _start_cloudflared(), _start_ironclaw() (+2 more)

### Community 9 - "integrations"
Cohesion: 0.06
Nodes (31): api_token, enabled, url, user, enabled, token, webhook_secret, credentials_file (+23 more)

### Community 10 - "ToolRegistry"
Cohesion: 0.13
Nodes (6): _register_knowledge_tools(), ToolEntry, ToolRegistry, ToolSchema, TestOrchestratorPipeline, registry()

### Community 11 - "get_session()"
Cohesion: 0.09
Nodes (16): get_session(), api_chat_delete(), api_chat_messages(), api_chat_sessions(), api_conversations(), api_document_detail(), api_documents(), api_event_detail() (+8 more)

### Community 12 - "EmbeddingStore"
Cohesion: 0.14
Nodes (7): Document, Embedding, EmbeddingStore, TestKnowledgePipeline, TestEmbeddingStore, TestDocumentModel, TestEmbeddingModel

### Community 13 - "create_app()"
Cohesion: 0.13
Nodes (11): ChatMessage, create_app(), api_chat_send(), api_model_config_get(), api_model_config_post(), _check_ironclaw(), _get_model_config_path(), _llm_chat() (+3 more)

### Community 14 - "init_db()"
Cohesion: 0.17
Nodes (7): Event, _get_database_url(), get_engine(), init_db(), TestDatabaseConnectivity, _use_sqlite(), TestEventModel

### Community 17 - "_register_tools()"
Cohesion: 0.19
Nodes (9): _api(), comment_on_pr(), create_branch(), create_issue(), get_repo_activity(), _get_token(), search_repos(), summarize_pull_request() (+1 more)

### Community 18 - "api.ts"
Cohesion: 0.22
Nodes (17): ChatPage(), MessageBubble(), WorkflowsPage(), ChatMessageItem, ChatSessionSummary, createChatSession(), deleteChatSession(), fetchApi() (+9 more)

### Community 20 - "test_workflow_loader.py"
Cohesion: 0.10
Nodes (5): TestLoadAllWorkflows, TestLoadProjectWorkflows, TestLoadWorkflow, TestWorkflowAction, TestWorkflowDefinition

### Community 21 - "embeddings.py"
Cohesion: 0.15
Nodes (5): _cosine_similarity(), get_embeddings(), _get_embeddings_ollama(), _get_embeddings_openai(), TestCosineSimilarity

### Community 22 - "compilerOptions"
Cohesion: 0.11
Nodes (17): compilerOptions, allowJs, esModuleInterop, incremental, isolatedModules, jsx, lib, module (+9 more)

### Community 23 - ".handle_message()"
Cohesion: 0.21
Nodes (3): TestOrchestratorExecuteTool, TestOrchestratorHandleMessage, TestOrchestratorMemory

### Community 24 - "args"
Cohesion: 0.12
Nodes (16): actions, args, description, on_failure, tool, channel, github_url, owner (+8 more)

### Community 25 - "test_backend_orchestrator.py"
Cohesion: 0.18
Nodes (5): Orchestrator, ToolOutput, ironclaw_mock(), orchestrator(), _sqlite_in_memory()

### Community 26 - "test_event_gateway.py"
Cohesion: 0.13
Nodes (7): client(), _sqlite_in_memory(), TestGitHubWebhook, TestGmailWebhook, TestHealthEndpoint, TestJenkinsWebhook, TestJiraWebhook

### Community 27 - "gmail.py"
Cohesion: 0.20
Nodes (7): extract_action_items(), _get_credentials_path(), _get_service(), _get_token_path(), read_emails(), send_email(), summarize_thread()

### Community 28 - "test_platform_e2e.py"
Cohesion: 0.18
Nodes (4): _stop_all_children(), _stop_child(), memory(), _sqlite_in_memory()

### Community 29 - "build_failed.yaml"
Cohesion: 0.13
Nodes (14): actions, args, description, on_failure, tool, build_number, channel, job (+6 more)

### Community 30 - "feeds/page.tsx"
Cohesion: 0.21
Nodes (14): EmailRow(), FeedsPage(), LinkedInPost(), NotConfigured(), Tab, XPost(), EmailMessage, FeedPost (+6 more)

### Community 31 - "markets/page.tsx"
Cohesion: 0.23
Nodes (13): ASSET_ORDER, ChartTooltip(), formatLargeNumber(), formatPrice(), MarketsPage(), PriceCard(), PriceChart(), PriceChartProps (+5 more)

### Community 32 - "test_platform_models.py"
Cohesion: 0.23
Nodes (6): Base, KnowledgeEdge, KnowledgeNode, _sqlite_in_memory(), TestAllTablesCreated, TestKnowledgeGraphModels

### Community 33 - "_log_event()"
Cohesion: 0.27
Nodes (9): verify_webhook_signature(), github_webhook(), gmail_webhook(), jenkins_webhook(), jira_webhook(), slack_webhook(), _log_event(), _make_event() (+1 more)

### Community 35 - "jira_integration.py"
Cohesion: 0.28
Nodes (6): _api(), create_ticket(), _get_config(), get_ticket_details(), link_github_issue(), update_ticket()

### Community 36 - "react"
Cohesion: 0.19
Nodes (10): LevelFilter, logLineColor(), LogsPage(), load(), ToolsPage(), fetchLogs(), fetchTools(), LogEntry (+2 more)

### Community 37 - "types.py"
Cohesion: 0.20
Nodes (3): AgentEvent, EventSource, TestAgentEvent

### Community 38 - "confluence.py"
Cohesion: 0.26
Nodes (5): _api(), create_page(), _get_config(), search_docs(), summarize_page()

### Community 39 - "jenkins.py"
Cohesion: 0.26
Nodes (5): _api(), fetch_build_logs(), get_build_status(), _get_config(), trigger_build()

### Community 40 - "httpx"
Cohesion: 0.27
Nodes (5): _api(), _get_token(), read_channel_history(), respond_to_command(), send_message()

### Community 41 - "app/page.tsx"
Cohesion: 0.24
Nodes (10): integrationNames, StatusPage(), StatusValue, toStatus(), Status, StatusCard(), StatusCardProps, statusDotClass() (+2 more)

### Community 42 - "TestBackendToolRegistry"
Cohesion: 0.17
Nodes (3): TestBackendToolRegistry, TestToolEntry, TestToolSchema

### Community 43 - "jira_created.yaml"
Cohesion: 0.18
Nodes (10): actions, args, on_failure, tool, channel, text, description, enabled (+2 more)

### Community 45 - "server.py"
Cohesion: 0.20
Nodes (4): ChatSession, api_chat_new(), health(), _now_iso()

### Community 46 - "test_embeddings.py"
Cohesion: 0.27
Nodes (3): _chunk_text(), _sqlite_in_memory(), TestChunking

### Community 48 - "ModelSelector.tsx"
Cohesion: 0.31
Nodes (7): ModelSelector(), handleSave(), PROVIDERS, AvailableModel, fetchModelConfig(), ModelConfig, updateModelConfig()

### Community 51 - "full_app()"
Cohesion: 0.29
Nodes (3): client(), full_app(), _sqlite_in_memory()

### Community 53 - "conversations/page.tsx"
Cohesion: 0.47
Nodes (5): ConversationsPage(), MessageBubble(), Conversation, fetchConversations(), Message

### Community 54 - "events/page.tsx"
Cohesion: 0.47
Nodes (5): EventsPage(), load(), payloadPreview(), Event, fetchEvents()

### Community 55 - "workflow-runs/page.tsx"
Cohesion: 0.53
Nodes (5): formatDuration(), statusBadge(), WorkflowRunsPage(), fetchWorkflowRuns(), WorkflowRun

## Knowledge Gaps
- **34 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `create_app()` connect `create_app()` to `test_platform_models.py`, `engine.py`, `_log_event()`, `secrets.py`, `main.py`, `get_session()`, `EmbeddingStore`, `server.py`, `init_db()`, `logging`, `full_app()`, `test_event_gateway.py`, `test_platform_e2e.py`?**
  _High betweenness centrality (0.041) - this node is a cross-community bridge._
- **Are the 7 inferred relationships involving `create_app()` (e.g. with `AgentConversation` and `AgentLog`) actually correct?**
  _`create_app()` has 7 INFERRED edges - model-reasoned connections that need verification._
- **Should `KnowledgeGraph` be split into smaller, more focused modules?**
  _Cohesion score 0.058385093167701865 - nodes in this community are weakly interconnected._
- **Why does `get_session()` connect `get_session()` to `KnowledgeGraph`, `_log_event()`, `engine.py`, `test_platform_models.py`, `ToolRegistry`, `models.py`, `server.py`, `init_db()`, `create_app()`, `logging`, `EmbeddingStore`, `test_embeddings.py`, `embeddings.py`, `.handle_message()`, `test_backend_orchestrator.py`, `test_event_gateway.py`, `test_platform_e2e.py`?**
  _High betweenness centrality (0.041) - this node is a cross-community bridge._
- **Are the 9 inferred relationships involving `KnowledgeGraph` (e.g. with `KnowledgeEdge` and `KnowledgeNode`) actually correct?**
  _`KnowledgeGraph` has 9 INFERRED edges - model-reasoned connections that need verification._
- **Should `engine.py` be split into smaller, more focused modules?**
  _Cohesion score 0.059322033898305086 - nodes in this community are weakly interconnected._
- **Why does `_register_tools()` connect `_register_tools()` to `jira_integration.py`, `confluence.py`, `jenkins.py`, `main.py`, `httpx`, `ToolRegistry`, `gmail.py`?**
  _High betweenness centrality (0.032) - this node is a cross-community bridge._