# Graph Report - MacOS-developer-platform-agent  (2026-11-30)

## Corpus Check
- 104 files · ~132,596 words
- Verdict: corpus is large enough that graph structure adds value.
- Unclassified: 6 file(s) not represented in the graph (top: .example 2, (none) 1, .jsonl 1)

## Summary
- 1178 nodes · 2222 edges · 96 communities (57 shown, 39 thin omitted)
- Extraction: 92% EXTRACTED · 8% INFERRED · 0% AMBIGUOUS · INFERRED: 180 edges (avg confidence: 0.89)
- Token cost: 0 input · 0 output

## Community Hubs (Navigation)
- KnowledgeGraph
- get_session()
- sys
- package.json
- test_knowledge_tools.py
- IronClawClient
- secrets.py
- EmbeddingStore
- main.py
- test_platform_e2e.py
- models.py
- _register_tools()
- api.ts
- TestMacOSPaths
- .publish()
- ToolRegistry
- test_event_gateway.py
- test_platform_models.py
- pytest
- test_embeddings.py
- compilerOptions
- args
- .handle_message()
- init_db()
- run()
- gmail.py
- build_failed.yaml
- feeds/page.tsx
- markets/page.tsx
- test_workflow_loader.py
- .get_messages()
- EventBus
- jira_integration.py
- react
- index()
- confluence.py
- jenkins.py
- httpx
- .run_workflow()
- test_workflow_engine.py
- app/page.tsx
- conftest.py
- jira_created.yaml
- loader.py
- endpoints
- TestBackendToolRegistry
- SlackCommandGateway
- config.yaml
- integrations
- ModelSelector.tsx
- test_backend_orchestrator.py
- TestDashboardAPI
- agent
- embeddings
- jenkins
- jira
- server
- conversations/page.tsx
- events/page.tsx
- workflow-runs/page.tsx
- WorkflowRun
- ._get_redis()
- confluence
- database
- slack
- test_database_connectivity.py
- TestDashboardReadsWebhookData
- test_conversation_memory.py
- test_redis_event_bus.py
- TestLoadProjectWorkflows
- redis
- next.config.js
- start.sh
- full_app()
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
- `TestWebhookToEventStore` --uses--> `Event`  [INFERRED]
  tests/integration/test_platform_e2e.py → backend/database/models.py
- `TestGitHubWebhook` --uses--> `Event`  [INFERRED]
  tests/unit/test_event_gateway.py → backend/database/models.py
- `TestWorkflowTriggerPipeline` --uses--> `WorkflowRun`  [INFERRED]
  tests/integration/test_platform_e2e.py → backend/database/models.py
- `TestWorkflowEngine` --uses--> `WorkflowRun`  [INFERRED]
  tests/unit/test_workflow_engine.py → backend/database/models.py
- `TestOrchestratorHandleMessage` --uses--> `ToolOutput`  [INFERRED]
  tests/unit/test_backend_orchestrator.py → backend/database/models.py

## Import Cycles
- None detected.

## Communities (96 total, 39 thin omitted)

### Community 0 - "KnowledgeGraph"
Cohesion: 0.06
Nodes (14): KnowledgeGraph, ConfluenceIndexer, _github_headers(), GitHubIndexer, JenkinsIndexer, JiraIndexer, RepositoryIntelligenceIndexer, _upsert_document() (+6 more)

### Community 1 - "get_session()"
Cohesion: 0.06
Nodes (40): AgentLog, get_session(), verify_webhook_signature(), create_app(), api_chat_delete(), api_chat_messages(), api_chat_new(), api_chat_send() (+32 more)

### Community 2 - "sys"
Cohesion: 0.04
Nodes (5): main(), _setup_packaged_env(), TestEnvironment, TestWindowsCompatibility, TestServiceHealth

### Community 3 - "package.json"
Cohesion: 0.06
Nodes (37): dependencies, next@^14.1.0, react@^18.2.0, react-dom@^18.2.0, recharts@^3.8.0, devDependencies, autoprefixer@^10.4.17, postcss@^8.4.33 (+29 more)

### Community 4 - "test_knowledge_tools.py"
Cohesion: 0.08
Nodes (10): KnowledgeTools, _register_knowledge_tools(), _sqlite_in_memory(), TestExplainSystem, TestFindRelatedDocs, TestFindRepo, TestKnowledgeToolDefinitions, TestSearch (+2 more)

### Community 5 - "IronClawClient"
Cohesion: 0.10
Nodes (7): IronClawClient, client(), TestHealth, TestInterpret, TestPlan, TestSelectTools, TestSummarize

### Community 6 - "secrets.py"
Cohesion: 0.06
Nodes (8): AppSecrets, get_secrets(), redact(), RedactingFilter, TestAppSecrets, TestRedact, TestRedactingFilter, TestVerifyWebhookSignature

### Community 7 - "EmbeddingStore"
Cohesion: 0.12
Nodes (8): Document, Embedding, EmbeddingStore, get_embeddings(), _get_embeddings_ollama(), _get_embeddings_openai(), TestEmbeddingStore, TestEmbeddingModel

### Community 8 - "main.py"
Cohesion: 0.11
Nodes (6): cli(), main(), _start_cloudflared(), _start_ironclaw(), _stop_all_children(), _stop_child()

### Community 9 - "test_platform_e2e.py"
Cohesion: 0.14
Nodes (7): ConversationMemory, Orchestrator, AgentConversation, ToolOutput, client(), _sqlite_in_memory(), TestOrchestratorPipeline

### Community 10 - "models.py"
Cohesion: 0.15
Nodes (3): CachedSummary, ChatMessage, ChatSession

### Community 11 - "_register_tools()"
Cohesion: 0.19
Nodes (9): _api(), comment_on_pr(), create_branch(), create_issue(), get_repo_activity(), _get_token(), search_repos(), summarize_pull_request() (+1 more)

### Community 12 - "api.ts"
Cohesion: 0.22
Nodes (17): ChatPage(), MessageBubble(), WorkflowsPage(), ChatMessageItem, ChatSessionSummary, createChatSession(), deleteChatSession(), fetchApi() (+9 more)

### Community 15 - "ToolRegistry"
Cohesion: 0.15
Nodes (5): ToolEntry, ToolRegistry, ToolSchema, registry(), TestToolEntry

### Community 16 - "test_event_gateway.py"
Cohesion: 0.11
Nodes (8): client(), _sqlite_in_memory(), TestGitHubWebhook, TestGmailWebhook, TestHealthEndpoint, TestJenkinsWebhook, TestJiraWebhook, TestSlackWebhook

### Community 17 - "test_platform_models.py"
Cohesion: 0.16
Nodes (8): AgentMemory, Base, KnowledgeEdge, KnowledgeNode, _sqlite_in_memory(), TestAllTablesCreated, TestDocumentModel, TestKnowledgeGraphModels

### Community 18 - "pytest"
Cohesion: 0.14
Nodes (4): AgentEvent, EventSource, TestAgentEvent, TestEventSource

### Community 19 - "test_embeddings.py"
Cohesion: 0.16
Nodes (5): _chunk_text(), _cosine_similarity(), _sqlite_in_memory(), TestChunking, TestCosineSimilarity

### Community 20 - "compilerOptions"
Cohesion: 0.11
Nodes (17): compilerOptions, allowJs, esModuleInterop, incremental, isolatedModules, jsx, lib, module (+9 more)

### Community 21 - "args"
Cohesion: 0.12
Nodes (16): actions, args, description, on_failure, tool, channel, github_url, owner (+8 more)

### Community 24 - "init_db()"
Cohesion: 0.23
Nodes (6): Event, _get_database_url(), get_engine(), init_db(), TestDatabaseConnectivity, TestEventModel

### Community 25 - "run()"
Cohesion: 0.18
Nodes (5): _build_ironclaw(), run(), _workflows_dir(), WorkflowEngine, WorkflowDefinition

### Community 26 - "gmail.py"
Cohesion: 0.20
Nodes (7): extract_action_items(), _get_credentials_path(), _get_service(), _get_token_path(), read_emails(), send_email(), summarize_thread()

### Community 27 - "build_failed.yaml"
Cohesion: 0.13
Nodes (14): actions, args, description, on_failure, tool, build_number, channel, job (+6 more)

### Community 28 - "feeds/page.tsx"
Cohesion: 0.21
Nodes (14): EmailRow(), FeedsPage(), LinkedInPost(), NotConfigured(), Tab, XPost(), EmailMessage, FeedPost (+6 more)

### Community 29 - "markets/page.tsx"
Cohesion: 0.23
Nodes (13): ASSET_ORDER, ChartTooltip(), formatLargeNumber(), formatPrice(), MarketsPage(), PriceCard(), PriceChart(), PriceChartProps (+5 more)

### Community 30 - "test_workflow_loader.py"
Cohesion: 0.13
Nodes (4): TestLoadAllWorkflows, TestLoadWorkflow, TestWorkflowAction, TestWorkflowDefinition

### Community 32 - "EventBus"
Cohesion: 0.19
Nodes (3): EventBus, TestWorkflowTriggerPipeline, TestWorkflowEngine

### Community 33 - "jira_integration.py"
Cohesion: 0.28
Nodes (6): _api(), create_ticket(), _get_config(), get_ticket_details(), link_github_issue(), update_ticket()

### Community 34 - "react"
Cohesion: 0.19
Nodes (10): LevelFilter, logLineColor(), LogsPage(), load(), ToolsPage(), fetchLogs(), fetchTools(), LogEntry (+2 more)

### Community 35 - "index()"
Cohesion: 0.23
Nodes (3): index(), reindex_embeddings(), webhook_server()

### Community 36 - "confluence.py"
Cohesion: 0.26
Nodes (5): _api(), create_page(), _get_config(), search_docs(), summarize_page()

### Community 37 - "jenkins.py"
Cohesion: 0.26
Nodes (5): _api(), fetch_build_logs(), get_build_status(), _get_config(), trigger_build()

### Community 38 - "httpx"
Cohesion: 0.27
Nodes (5): _api(), _get_token(), read_channel_history(), respond_to_command(), send_message()

### Community 39 - ".run_workflow()"
Cohesion: 0.24
Nodes (5): _get_nested(), _render_template(), repl(), _resolve_args(), handler()

### Community 40 - "test_workflow_engine.py"
Cohesion: 0.26
Nodes (4): load_all_workflows(), load_workflow(), _sqlite_in_memory(), TestWorkflowLoader

### Community 41 - "app/page.tsx"
Cohesion: 0.24
Nodes (10): integrationNames, StatusPage(), StatusValue, toStatus(), Status, StatusCard(), StatusCardProps, statusDotClass() (+2 more)

### Community 42 - "conftest.py"
Cohesion: 0.26
Nodes (7): env_secrets(), event_bus(), memory(), _reset_db_globals(), _reset_secrets_cache(), tmp_workflow_dir(), tool_registry()

### Community 43 - "jira_created.yaml"
Cohesion: 0.18
Nodes (10): actions, args, on_failure, tool, channel, text, description, enabled (+2 more)

### Community 44 - "loader.py"
Cohesion: 0.24
Nodes (3): _parse_actions(), _parse_trigger(), WorkflowAction

### Community 45 - "endpoints"
Cohesion: 0.20
Nodes (10): health, interpret, plan, select_tools, summarize, ironclaw, endpoints, retries (+2 more)

### Community 48 - "config.yaml"
Cohesion: 0.22
Nodes (8): edge_types, node_types, knowledge, graph, workflows, auto_load, default_timeout, dir

### Community 49 - "integrations"
Cohesion: 0.22
Nodes (9): enabled, token, webhook_secret, credentials_file, enabled, token_file, integrations, github (+1 more)

### Community 50 - "ModelSelector.tsx"
Cohesion: 0.31
Nodes (7): ModelSelector(), handleSave(), PROVIDERS, AvailableModel, fetchModelConfig(), ModelConfig, updateModelConfig()

### Community 51 - "test_backend_orchestrator.py"
Cohesion: 0.32
Nodes (5): api_tools(), ironclaw_mock(), orchestrator(), _sqlite_in_memory(), TestOrchestratorMemory

### Community 54 - "agent"
Cohesion: 0.33
Nodes (6): agent, max_tokens, name, system_prompt, temperature, version

### Community 55 - "embeddings"
Cohesion: 0.33
Nodes (6): embeddings, chunk_overlap, chunk_size, dimensions, model, provider

### Community 56 - "jenkins"
Cohesion: 0.33
Nodes (6): jenkins, api_token, enabled, url, user, webhook_secret

### Community 57 - "jira"
Cohesion: 0.33
Nodes (6): jira, api_token, enabled, url, user, webhook_secret

### Community 58 - "server"
Cohesion: 0.33
Nodes (6): server, host, log_dir, log_level, port, workers

### Community 59 - "conversations/page.tsx"
Cohesion: 0.47
Nodes (5): ConversationsPage(), MessageBubble(), Conversation, fetchConversations(), Message

### Community 60 - "events/page.tsx"
Cohesion: 0.47
Nodes (5): EventsPage(), load(), payloadPreview(), Event, fetchEvents()

### Community 61 - "workflow-runs/page.tsx"
Cohesion: 0.53
Nodes (5): formatDuration(), statusBadge(), WorkflowRunsPage(), fetchWorkflowRuns(), WorkflowRun

### Community 64 - "confluence"
Cohesion: 0.40
Nodes (5): api_token, enabled, url, user, confluence

### Community 65 - "database"
Cohesion: 0.40
Nodes (5): database, echo, path, pool_size, url

### Community 66 - "slack"
Cohesion: 0.40
Nodes (5): slack, app_token, bot_token, enabled, signing_secret

### Community 72 - "redis"
Cohesion: 0.50
Nodes (4): redis, consumer_group, stream_key, url

## Knowledge Gaps
- **39 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `create_app()` connect `get_session()` to `index()`, `secrets.py`, `EmbeddingStore`, `main.py`, `test_platform_e2e.py`, `models.py`, `full_app()`, `test_event_gateway.py`, `test_platform_models.py`, `test_backend_orchestrator.py`, `init_db()`, `run()`, `WorkflowRun`?**
  _High betweenness centrality (0.041) - this node is a cross-community bridge._
- **Are the 7 inferred relationships involving `create_app()` (e.g. with `AgentConversation` and `AgentLog`) actually correct?**
  _`create_app()` has 7 INFERRED edges - model-reasoned connections that need verification._
- **Should `KnowledgeGraph` be split into smaller, more focused modules?**
  _Cohesion score 0.055533199195171024 - nodes in this community are weakly interconnected._
- **Why does `get_session()` connect `get_session()` to `KnowledgeGraph`, `EventBus`, `test_database_connectivity.py`, `EmbeddingStore`, `.run_workflow()`, `test_platform_e2e.py`, `models.py`, `test_workflow_engine.py`, `test_event_gateway.py`, `test_platform_models.py`, `test_backend_orchestrator.py`, `test_embeddings.py`, `logging`, `.handle_message()`, `init_db()`, `WorkflowRun`?**
  _High betweenness centrality (0.041) - this node is a cross-community bridge._
- **Are the 9 inferred relationships involving `KnowledgeGraph` (e.g. with `KnowledgeEdge` and `KnowledgeNode`) actually correct?**
  _`KnowledgeGraph` has 9 INFERRED edges - model-reasoned connections that need verification._
- **Should `get_session()` be split into smaller, more focused modules?**
  _Cohesion score 0.05576923076923077 - nodes in this community are weakly interconnected._
- **Why does `_register_tools()` connect `_register_tools()` to `jira_integration.py`, `confluence.py`, `jenkins.py`, `httpx`, `main.py`, `ToolRegistry`, `run()`, `gmail.py`?**
  _High betweenness centrality (0.032) - this node is a cross-community bridge._