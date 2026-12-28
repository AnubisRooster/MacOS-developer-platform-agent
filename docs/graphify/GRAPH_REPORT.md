# Graph Report - MacOS-developer-platform-agent  (2026-12-28)

## Corpus Check
- 104 files · ~133,579 words
- Verdict: corpus is large enough that graph structure adds value.
- Unclassified: 6 file(s) not represented in the graph (top: .example 2, (none) 1, .jsonl 1)

## Summary
- 1178 nodes · 2256 edges · 93 communities (56 shown, 37 thin omitted)
- Extraction: 91% EXTRACTED · 9% INFERRED · 0% AMBIGUOUS · INFERRED: 208 edges (avg confidence: 0.9)
- Token cost: 0 input · 0 output

## Community Hubs (Navigation)
- package.json
- IronClawClient
- test_event_gateway.py
- get_session()
- loader.py
- secrets.py
- ToolRegistry
- .get_tool_definitions()
- test_platform_e2e.py
- .upsert_node()
- main.py
- KnowledgeGraph
- logging
- test_platform_models.py
- TestEnvironment
- models.py
- _register_tools()
- api.ts
- pathlib
- TestMacOSPaths
- init_db()
- Event
- .publish()
- compilerOptions
- types.py
- _upsert_document()
- args
- .handle_message()
- EventBus
- _log_event()
- Document
- build_failed.yaml
- feeds/page.tsx
- markets/page.tsx
- full_app()
- .get_messages()
- gmail.py
- jira_integration.py
- WorkflowEngine
- react
- jenkins.py
- app/page.tsx
- conftest.py
- slack.py
- _cosine_similarity()
- EmbeddingStore
- jira_created.yaml
- _api()
- _chunk_text()
- endpoints
- SlackCommandGateway
- config.yaml
- integrations
- ModelSelector.tsx
- agent
- embeddings
- jenkins
- jira
- server
- conversations/page.tsx
- events/page.tsx
- workflow-runs/page.tsx
- confluence
- database
- slack
- TestDashboardReadsWebhookData
- TestWebhookToEventStore
- test_redis_event_bus.py
- redis
- client()
- next.config.js
- start.sh
- build.sh
- setup.sh
- stop.sh
- test.sh

## God Nodes (most connected - your core abstractions)
1. `get_session()` - 68 edges
2. `create_app()` - 64 edges
3. `init_db()` - 45 edges
4. `KnowledgeGraph` - 35 edges
5. `run()` - 34 edges
6. `_register_tools()` - 30 edges
7. `EventBus` - 28 edges
8. `fetchApi()` - 22 edges
9. `Document` - 21 edges
10. `EmbeddingStore` - 21 edges

## Surprising Connections (you probably didn't know these)
- `memory()` --uses--> `ConversationMemory`  [INFERRED]
  tests/conftest.py → backend/agent/memory.py
- `memory()` --uses--> `ConversationMemory`  [INFERRED]
  tests/unit/test_conversation_memory.py → backend/agent/memory.py
- `TestWebhookToEventStore` --uses--> `Event`  [INFERRED]
  tests/integration/test_platform_e2e.py → backend/database/models.py
- `TestGitHubWebhook` --uses--> `Event`  [INFERRED]
  tests/unit/test_event_gateway.py → backend/database/models.py
- `TestWorkflowTriggerPipeline` --uses--> `WorkflowRun`  [INFERRED]
  tests/integration/test_platform_e2e.py → backend/database/models.py

## Import Cycles
- None detected.

## Communities (93 total, 37 thin omitted)

### Community 0 - "package.json"
Cohesion: 0.06
Nodes (37): dependencies, next@^14.1.0, react@^18.2.0, react-dom@^18.2.0, recharts@^3.8.0, devDependencies, autoprefixer@^10.4.17, postcss@^8.4.33 (+29 more)

### Community 1 - "IronClawClient"
Cohesion: 0.10
Nodes (8): IronClawClient, _build_ironclaw(), client(), TestHealth, TestInterpret, TestPlan, TestSelectTools, TestSummarize

### Community 2 - "test_event_gateway.py"
Cohesion: 0.05
Nodes (12): main(), _setup_packaged_env(), TestServiceHealth, client(), _sqlite_in_memory(), TestDashboardAPI, TestGitHubWebhook, TestGmailWebhook (+4 more)

### Community 3 - "get_session()"
Cohesion: 0.08
Nodes (26): get_session(), create_app(), api_chat_delete(), api_chat_messages(), api_chat_new(), api_chat_send(), api_chat_sessions(), api_conversations() (+18 more)

### Community 4 - "loader.py"
Cohesion: 0.07
Nodes (12): load_all_workflows(), load_workflow(), _parse_actions(), _parse_trigger(), WorkflowAction, WorkflowDefinition, TestWorkflowLoader, TestLoadAllWorkflows (+4 more)

### Community 5 - "secrets.py"
Cohesion: 0.06
Nodes (8): AppSecrets, get_secrets(), redact(), RedactingFilter, TestAppSecrets, TestRedact, TestRedactingFilter, TestVerifyWebhookSignature

### Community 6 - "ToolRegistry"
Cohesion: 0.09
Nodes (8): _register_knowledge_tools(), ToolEntry, ToolRegistry, ToolSchema, registry(), TestBackendToolRegistry, TestToolEntry, TestToolSchema

### Community 7 - ".get_tool_definitions()"
Cohesion: 0.08
Nodes (6): TestExplainSystem, TestFindRelatedDocs, TestFindRepo, TestKnowledgeToolDefinitions, TestSearch, TestTraceCommit

### Community 8 - "test_platform_e2e.py"
Cohesion: 0.12
Nodes (9): ConversationMemory, Orchestrator, AgentConversation, ToolOutput, TestOrchestratorPipeline, ironclaw_mock(), orchestrator(), _sqlite_in_memory() (+1 more)

### Community 9 - ".upsert_node()"
Cohesion: 0.14
Nodes (3): TestEdgeOperations, TestGraphQueries, TestNodeOperations

### Community 10 - "main.py"
Cohesion: 0.12
Nodes (6): cli(), main(), _start_cloudflared(), _start_ironclaw(), _stop_all_children(), _stop_child()

### Community 11 - "KnowledgeGraph"
Cohesion: 0.15
Nodes (8): KnowledgeGraph, ConfluenceIndexer, GitHubIndexer, JenkinsIndexer, JiraIndexer, RepositoryIntelligenceIndexer, index(), TestKnowledgePipeline

### Community 12 - "logging"
Cohesion: 0.14
Nodes (3): get_embeddings(), _get_embeddings_ollama(), _get_embeddings_openai()

### Community 13 - "test_platform_models.py"
Cohesion: 0.14
Nodes (9): AgentMemory, Base, KnowledgeEdge, KnowledgeNode, WorkflowRun, _sqlite_in_memory(), TestAllTablesCreated, TestKnowledgeGraphModels (+1 more)

### Community 15 - "models.py"
Cohesion: 0.15
Nodes (5): AgentLog, CachedSummary, ChatMessage, ChatSession, _log_to_db()

### Community 16 - "_register_tools()"
Cohesion: 0.15
Nodes (10): _api(), comment_on_pr(), create_branch(), create_issue(), get_repo_activity(), _get_token(), search_repos(), summarize_pull_request() (+2 more)

### Community 17 - "api.ts"
Cohesion: 0.22
Nodes (17): ChatPage(), MessageBubble(), WorkflowsPage(), ChatMessageItem, ChatSessionSummary, createChatSession(), deleteChatSession(), fetchApi() (+9 more)

### Community 18 - "pathlib"
Cohesion: 0.15
Nodes (4): _sqlite_in_memory(), graph(), _sqlite_in_memory(), _sqlite_in_memory()

### Community 20 - "init_db()"
Cohesion: 0.14
Nodes (7): init_db(), reindex_embeddings(), run(), webhook_server(), _workflows_dir(), memory(), _sqlite_in_memory()

### Community 21 - "Event"
Cohesion: 0.15
Nodes (6): Event, _get_database_url(), get_engine(), TestDatabaseConnectivity, _use_sqlite(), TestEventModel

### Community 23 - "compilerOptions"
Cohesion: 0.11
Nodes (17): compilerOptions, allowJs, esModuleInterop, incremental, isolatedModules, jsx, lib, module (+9 more)

### Community 24 - "types.py"
Cohesion: 0.15
Nodes (4): AgentEvent, EventSource, TestAgentEvent, TestEventSource

### Community 26 - "args"
Cohesion: 0.12
Nodes (16): actions, args, description, on_failure, tool, channel, github_url, owner (+8 more)

### Community 29 - "_log_event()"
Cohesion: 0.23
Nodes (11): verify_webhook_signature(), github_webhook(), gmail_webhook(), health(), jenkins_webhook(), jira_webhook(), slack_webhook(), _log_event() (+3 more)

### Community 30 - "Document"
Cohesion: 0.20
Nodes (5): Document, Embedding, TestEmbeddingStore, TestDocumentModel, TestEmbeddingModel

### Community 31 - "build_failed.yaml"
Cohesion: 0.13
Nodes (14): actions, args, description, on_failure, tool, build_number, channel, job (+6 more)

### Community 32 - "feeds/page.tsx"
Cohesion: 0.21
Nodes (14): EmailRow(), FeedsPage(), LinkedInPost(), NotConfigured(), Tab, XPost(), EmailMessage, FeedPost (+6 more)

### Community 33 - "markets/page.tsx"
Cohesion: 0.23
Nodes (13): ASSET_ORDER, ChartTooltip(), formatLargeNumber(), formatPrice(), MarketsPage(), PriceCard(), PriceChart(), PriceChartProps (+5 more)

### Community 34 - "full_app()"
Cohesion: 0.16
Nodes (3): full_app(), TestWorkflowTriggerPipeline, TestWorkflowEngine

### Community 36 - "gmail.py"
Cohesion: 0.24
Nodes (6): _get_credentials_path(), _get_service(), _get_token_path(), read_emails(), send_email(), summarize_thread()

### Community 37 - "jira_integration.py"
Cohesion: 0.28
Nodes (6): _api(), create_ticket(), _get_config(), get_ticket_details(), link_github_issue(), update_ticket()

### Community 38 - "WorkflowEngine"
Cohesion: 0.27
Nodes (6): _get_nested(), _render_template(), repl(), _resolve_args(), WorkflowEngine, handler()

### Community 39 - "react"
Cohesion: 0.19
Nodes (10): LevelFilter, logLineColor(), LogsPage(), load(), ToolsPage(), fetchLogs(), fetchTools(), LogEntry (+2 more)

### Community 40 - "jenkins.py"
Cohesion: 0.26
Nodes (5): _api(), fetch_build_logs(), get_build_status(), _get_config(), trigger_build()

### Community 41 - "app/page.tsx"
Cohesion: 0.24
Nodes (10): integrationNames, StatusPage(), StatusValue, toStatus(), Status, StatusCard(), StatusCardProps, statusDotClass() (+2 more)

### Community 42 - "conftest.py"
Cohesion: 0.26
Nodes (7): env_secrets(), event_bus(), memory(), _reset_db_globals(), _reset_secrets_cache(), tmp_workflow_dir(), tool_registry()

### Community 43 - "slack.py"
Cohesion: 0.27
Nodes (5): _api(), _get_token(), read_channel_history(), respond_to_command(), send_message()

### Community 45 - "EmbeddingStore"
Cohesion: 0.33
Nodes (4): EmbeddingStore, KnowledgeTools, _sqlite_in_memory(), tools()

### Community 46 - "jira_created.yaml"
Cohesion: 0.18
Nodes (10): actions, args, on_failure, tool, channel, text, description, enabled (+2 more)

### Community 48 - "_api()"
Cohesion: 0.24
Nodes (5): _api(), create_page(), _get_config(), search_docs(), summarize_page()

### Community 50 - "endpoints"
Cohesion: 0.20
Nodes (10): health, interpret, plan, select_tools, summarize, ironclaw, endpoints, retries (+2 more)

### Community 52 - "config.yaml"
Cohesion: 0.22
Nodes (8): edge_types, node_types, knowledge, graph, workflows, auto_load, default_timeout, dir

### Community 53 - "integrations"
Cohesion: 0.22
Nodes (9): enabled, token, webhook_secret, credentials_file, enabled, token_file, integrations, github (+1 more)

### Community 54 - "ModelSelector.tsx"
Cohesion: 0.31
Nodes (7): ModelSelector(), handleSave(), PROVIDERS, AvailableModel, fetchModelConfig(), ModelConfig, updateModelConfig()

### Community 55 - "agent"
Cohesion: 0.33
Nodes (6): agent, max_tokens, name, system_prompt, temperature, version

### Community 56 - "embeddings"
Cohesion: 0.33
Nodes (6): embeddings, chunk_overlap, chunk_size, dimensions, model, provider

### Community 57 - "jenkins"
Cohesion: 0.33
Nodes (6): jenkins, api_token, enabled, url, user, webhook_secret

### Community 58 - "jira"
Cohesion: 0.33
Nodes (6): jira, api_token, enabled, url, user, webhook_secret

### Community 59 - "server"
Cohesion: 0.33
Nodes (6): server, host, log_dir, log_level, port, workers

### Community 60 - "conversations/page.tsx"
Cohesion: 0.47
Nodes (5): ConversationsPage(), MessageBubble(), Conversation, fetchConversations(), Message

### Community 61 - "events/page.tsx"
Cohesion: 0.47
Nodes (5): EventsPage(), load(), payloadPreview(), Event, fetchEvents()

### Community 62 - "workflow-runs/page.tsx"
Cohesion: 0.53
Nodes (5): formatDuration(), statusBadge(), WorkflowRunsPage(), fetchWorkflowRuns(), WorkflowRun

### Community 63 - "confluence"
Cohesion: 0.40
Nodes (5): api_token, enabled, url, user, confluence

### Community 64 - "database"
Cohesion: 0.40
Nodes (5): database, echo, path, pool_size, url

### Community 65 - "slack"
Cohesion: 0.40
Nodes (5): slack, app_token, bot_token, enabled, signing_secret

### Community 69 - "redis"
Cohesion: 0.50
Nodes (4): redis, consumer_group, stream_key, url

## Knowledge Gaps
- **37 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `create_app()` connect `get_session()` to `test_event_gateway.py`, `secrets.py`, `test_platform_e2e.py`, `main.py`, `test_platform_models.py`, `models.py`, `init_db()`, `Event`, `_log_event()`, `Document`, `full_app()`, `client()`?**
  _High betweenness centrality (0.041) - this node is a cross-community bridge._
- **Are the 7 inferred relationships involving `create_app()` (e.g. with `AgentConversation` and `AgentLog`) actually correct?**
  _`create_app()` has 7 INFERRED edges - model-reasoned connections that need verification._
- **Should `package.json` be split into smaller, more focused modules?**
  _Cohesion score 0.0627177700348432 - nodes in this community are weakly interconnected._
- **Why does `get_session()` connect `get_session()` to `test_event_gateway.py`, `ToolRegistry`, `test_platform_e2e.py`, `KnowledgeGraph`, `logging`, `test_platform_models.py`, `models.py`, `pathlib`, `init_db()`, `Event`, `_upsert_document()`, `.handle_message()`, `_log_event()`, `Document`, `full_app()`, `WorkflowEngine`, `EmbeddingStore`, `TestWebhookToEventStore`?**
  _High betweenness centrality (0.040) - this node is a cross-community bridge._
- **Are the 12 inferred relationships involving `KnowledgeGraph` (e.g. with `KnowledgeEdge` and `KnowledgeNode`) actually correct?**
  _`KnowledgeGraph` has 12 INFERRED edges - model-reasoned connections that need verification._
- **Should `IronClawClient` be split into smaller, more focused modules?**
  _Cohesion score 0.0951219512195122 - nodes in this community are weakly interconnected._
- **Why does `_register_tools()` connect `_register_tools()` to `ToolRegistry`, `main.py`, `init_db()`, `gmail.py`, `jira_integration.py`, `jenkins.py`, `slack.py`, `_api()`?**
  _High betweenness centrality (0.033) - this node is a cross-community bridge._