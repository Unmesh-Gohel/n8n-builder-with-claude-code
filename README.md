# n8n Workflow Builder with Claude

A project that enables AI-assisted n8n workflow building using the n8n MCP server and skills.

## Overview

This project integrates:
- **[n8n-mcp](https://github.com/czlonkowski/n8n-mcp)** - MCP server providing 20+ tools for n8n workflow management
- **[n8n-skills](https://github.com/czlonkowski/n8n-skills)** - 7 Claude skills for building flawless workflows

## Setup

### Prerequisites
- Node.js installed
- n8n Cloud account (or self-hosted n8n instance)
- Cursor IDE with Claude

### Installation

1. Clone this repository
2. Clone the n8n-skills into the project:
   ```bash
   git clone https://github.com/czlonkowski/n8n-skills.git
   ```

3. Configure MCP server in `~/.cursor/mcp.json`:
   ```json
   {
     "mcpServers": {
       "n8n-mcp": {
         "command": "npx",
         "args": ["-y", "n8n-mcp"],
         "env": {
           "MCP_MODE": "stdio",
           "LOG_LEVEL": "error",
           "DISABLE_CONSOLE_OUTPUT": "true",
           "N8N_API_URL": "https://your-instance.app.n8n.cloud",
           "N8N_API_KEY": "your-api-key"
         }
       }
     }
   }
   ```

4. Restart Cursor

## Available Tools

### Documentation & Discovery
- `search_nodes` - Search 1,084+ n8n nodes
- `get_node` - Get node documentation and schemas
- `search_templates` - Search 2,709 workflow templates
- `validate_node` / `validate_workflow` - Validate configurations

### Workflow Management (requires n8n API)
- `n8n_create_workflow` - Create workflows
- `n8n_list_workflows` - List workflows
- `n8n_update_partial_workflow` - Update workflows
- `n8n_test_workflow` - Test workflows

## Skills Reference

The n8n-skills provide expert guidance:

1. **n8n Expression Syntax** - `{{}}` patterns
2. **n8n MCP Tools Expert** - Tool usage guidance
3. **n8n Workflow Patterns** - 5 architectural patterns
4. **n8n Validation Expert** - Error interpretation
5. **n8n Node Configuration** - Node setup
6. **n8n Code JavaScript** - JS in Code nodes
7. **n8n Code Python** - Python in Code nodes

## Usage

Simply ask Claude to build workflows:
- "Create a webhook that posts to Slack"
- "Build a scheduled workflow that fetches weather data"
- "Search for templates that integrate with Google Sheets"

## License

MIT

## Credits

- [n8n-mcp](https://github.com/czlonkowski/n8n-mcp) by Romuald Członkowski
- [n8n-skills](https://github.com/czlonkowski/n8n-skills) by Romuald Członkowski
