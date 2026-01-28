# n8n Workflow Builder

This project enables Claude to build high-quality n8n workflows using the n8n MCP server and n8n skills.

## Environment

- **n8n Instance**: n8n Cloud (https://unmeshgohel.app.n8n.cloud)
- **MCP Server**: n8n-mcp (czlonkowski/n8n-mcp)
- **Skills**: n8n-skills (czlonkowski/n8n-skills) - cloned in `./n8n-skills/`

## Available MCP Tools

### Documentation & Discovery

| Tool | Purpose |
|------|---------|
| `tools_documentation` | Access MCP tool documentation (START HERE!) |
| `search_nodes` | Full-text search across 1,084 nodes (filter by core/community/verified) |
| `get_node` | Retrieve node details (minimal/standard/full modes, docs, search_properties, versions) |
| `validate_node` | Validate node configuration (minimal/full modes, runtime/ai-friendly/strict profiles) |
| `validate_workflow` | Complete workflow validation including AI Agent checks |
| `search_templates` | Search 2,709 templates (by keyword/nodes/task/metadata) |
| `get_template` | Retrieve complete workflow JSON from templates |

### Workflow Management

| Tool | Purpose |
|------|---------|
| `n8n_create_workflow` | Create new workflows |
| `n8n_get_workflow` | Retrieve existing workflows (full/details/structure/minimal modes) |
| `n8n_update_full_workflow` | Full workflow update (complete replacement) |
| `n8n_update_partial_workflow` | Partial workflow update (17 operation types!) |
| `n8n_delete_workflow` | Delete workflows |
| `n8n_list_workflows` | List all workflows |
| `n8n_validate_workflow` | Validate by workflow ID |
| `n8n_autofix_workflow` | Auto-fix common workflow errors |
| `n8n_deploy_template` | Deploy templates directly to n8n instance |
| `n8n_workflow_versions` | Version history and rollback |

### Execution Management

| Tool | Purpose |
|------|---------|
| `n8n_test_workflow` | Test/trigger workflows (auto-detects trigger type) |
| `n8n_executions` | List, get, or delete execution records |

### System

| Tool | Purpose |
|------|---------|
| `n8n_health_check` | Check n8n API connectivity and features |
| `ai_agents_guide` | Comprehensive AI workflow guidance |

## Available Skills (in ./n8n-skills/skills/)

These skills provide expert guidance and activate automatically based on context:

1. **n8n Expression Syntax** (`n8n-expression-syntax/`)
   - Correct `{{}}` patterns and variable access
   - Critical: Webhook data is under `$json.body`
   - Common mistakes and fixes

2. **n8n MCP Tools Expert** (`n8n-mcp-tools-expert/`) - HIGHEST PRIORITY
   - Effective use of MCP server tools
   - nodeType formats: `nodes-base.*` (search/validate) vs `n8n-nodes-base.*` (workflows)
   - Smart parameters (branch="true", case=0)
   - Validation profiles

3. **n8n Workflow Patterns** (`n8n-workflow-patterns/`)
   - 5 proven architectural approaches
   - Webhook Processing, HTTP API, Database, AI Agents, Scheduled Tasks

4. **n8n Validation Expert** (`n8n-validation-expert/`)
   - Interpret and resolve validation errors
   - Auto-sanitization behavior
   - False positives handling

5. **n8n Node Configuration** (`n8n-node-configuration/`)
   - Operation-aware node setup
   - Property dependencies

6. **n8n Code JavaScript** (`n8n-code-javascript/`)
   - JavaScript in Code nodes
   - Data access: `$input.all()`, `$input.first()`, `$json`
   - Built-in functions: `$helpers.httpRequest()`, `DateTime`

7. **n8n Code Python** (`n8n-code-python/`)
   - Python with limitations awareness
   - No external libraries (no requests, pandas, numpy)
   - Standard library only

## Core Principles

### 1. Silent Execution
Execute tools without commentary. Only respond AFTER all tools complete.

### 2. Parallel Execution
When operations are independent, execute them in parallel for maximum performance.

### 3. Templates First
ALWAYS check templates before building from scratch (2,709 available).

### 4. Multi-Level Validation
Use `validate_node(mode='minimal')` → `validate_node(mode='full')` → `validate_workflow` pattern.

### 5. Never Trust Defaults
ALWAYS explicitly configure ALL parameters that control node behavior. Default values are the #1 source of runtime failures.

## Workflow Building Process

### 1. Start
Call `tools_documentation()` for best practices.

### 2. Template Discovery Phase (FIRST)
```javascript
// Search by metadata
search_templates({searchMode: 'by_metadata', complexity: 'simple'})

// Search by task
search_templates({searchMode: 'by_task', task: 'webhook_processing'})

// Search by keyword (default)
search_templates({query: 'slack notification'})

// Search by node types
search_templates({searchMode: 'by_nodes', nodeTypes: ['n8n-nodes-base.slack']})
```

### 3. Node Discovery (if no suitable template)
```javascript
// Search for nodes
search_nodes({query: 'slack', includeExamples: true})

// Get node details (standard is default, recommended)
get_node({nodeType: 'nodes-base.slack'})

// Get documentation
get_node({nodeType: 'nodes-base.slack', mode: 'docs'})
```

### 4. Validation Phase
```javascript
// Quick required fields check
validate_node({nodeType: 'nodes-base.slack', config: {...}, mode: 'minimal'})

// Full validation with profile
validate_node({nodeType: 'nodes-base.slack', config: {...}, profile: 'runtime'})

// Complete workflow validation
validate_workflow(workflowJson)
```

### 5. Building Phase
- If using template: `get_template(templateId, {mode: "full"})`
- Build from validated configurations
- EXPLICITLY set ALL parameters
- Connect nodes with proper structure
- Add error handling

### 6. Deployment
```javascript
// Create workflow
n8n_create_workflow(workflow)

// Validate deployed workflow
n8n_validate_workflow({id})

// Auto-fix if needed
n8n_autofix_workflow({id})

// Activate
n8n_update_partial_workflow({
  id,
  operations: [{type: "activateWorkflow"}]
})

// Test
n8n_test_workflow({workflowId})
```

## Critical: nodeType Formats

**Two different formats for different tools!**

### Format 1: Search/Validate Tools
```javascript
"nodes-base.slack"
"nodes-base.httpRequest"
"nodes-langchain.agent"
```
Tools: `search_nodes`, `get_node`, `validate_node`, `validate_workflow`

### Format 2: Workflow Tools
```javascript
"n8n-nodes-base.slack"
"n8n-nodes-base.httpRequest"
"@n8n/n8n-nodes-langchain.agent"
```
Tools: `n8n_create_workflow`, `n8n_update_partial_workflow`

## Expression Syntax Reference

```javascript
// Access input data
{{ $json.fieldName }}

// Webhook data (CRITICAL: data is under body!)
{{ $json.body.email }}

// Access previous node output
{{ $('NodeName').item.json.field }}

// Access all items from a node
{{ $('NodeName').all() }}

// Conditional logic
{{ $json.status === 'active' ? 'yes' : 'no' }}

// Date/time
{{ $now.toISO() }}
{{ $today.format('yyyy-MM-dd') }}
```

## Smart Parameters for Connections

### IF Node Routing
```javascript
// Route to TRUE branch
{type: "addConnection", source: "IF", target: "Handler", branch: "true"}

// Route to FALSE branch
{type: "addConnection", source: "IF", target: "Handler", branch: "false"}
```

### Switch Node Routing
```javascript
{type: "addConnection", source: "Switch", target: "Handler", case: 0}
```

## Safety Rules

- **NEVER edit production workflows directly** - Always create copies
- **NEVER deploy without validation** - Use `validate_workflow` first
- **NEVER skip testing** - Always test with realistic data
- **NEVER use default values blindly** - Configure parameters explicitly

## Quality Standards

### Before Creating
- Search templates for existing patterns
- Understand all required node configurations
- Plan error handling strategy

### During Building
- Validate nodes as you add them
- Use proper n8n expression syntax
- Follow established workflow patterns
- Iterate (avg 56s between edits - don't try to build in one shot!)

### Before Deployment
- Run `validate_workflow` with strict profile
- Test with representative data
- Verify error handling works
- Activate using `activateWorkflow` operation

## Most Popular n8n Nodes

1. **n8n-nodes-base.code** - JavaScript/Python scripting
2. **n8n-nodes-base.httpRequest** - HTTP API calls
3. **n8n-nodes-base.webhook** - Event-driven triggers
4. **n8n-nodes-base.set** - Data transformation
5. **n8n-nodes-base.if** - Conditional routing
6. **n8n-nodes-base.manualTrigger** - Manual workflow execution
7. **n8n-nodes-base.respondToWebhook** - Webhook responses
8. **n8n-nodes-base.scheduleTrigger** - Time-based triggers
9. **@n8n/n8n-nodes-langchain.agent** - AI agents
10. **n8n-nodes-base.googleSheets** - Spreadsheet integration

## Common Mistakes to Avoid

- Using expressions inside Code nodes (use variables instead)
- Forgetting `$json.body` for webhook data access
- Not handling empty/null values
- Skipping validation before deployment
- Editing production workflows directly
- Using wrong nodeType prefix for the tool
- Not specifying validation profile
- Building workflows in one shot instead of iterating

## Skill Files Reference

For detailed guidance, consult the skill files in `./n8n-skills/skills/`:

| Skill | Main File | Reference Files |
|-------|-----------|-----------------|
| Expression Syntax | `SKILL.md` | `COMMON_MISTAKES.md`, `EXAMPLES.md` |
| MCP Tools Expert | `SKILL.md` | `SEARCH_GUIDE.md`, `VALIDATION_GUIDE.md`, `WORKFLOW_GUIDE.md` |
| Workflow Patterns | `SKILL.md` | `webhook_processing.md`, `http_api_integration.md`, `database_operations.md`, `ai_agent_workflow.md`, `scheduled_tasks.md` |
| Validation Expert | `SKILL.md` | `ERROR_CATALOG.md`, `FALSE_POSITIVES.md` |
| Node Configuration | `SKILL.md` | `DEPENDENCIES.md`, `OPERATION_PATTERNS.md` |
| Code JavaScript | `SKILL.md` | `DATA_ACCESS.md`, `BUILTIN_FUNCTIONS.md`, `COMMON_PATTERNS.md`, `ERROR_PATTERNS.md` |
| Code Python | `SKILL.md` | `DATA_ACCESS.md`, `STANDARD_LIBRARY.md`, `COMMON_PATTERNS.md`, `ERROR_PATTERNS.md` |
