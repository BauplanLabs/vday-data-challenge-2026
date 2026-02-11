# Troubleshooting Guide

Common issues encountered while running the Valentine Data Challenge demo.

## Authentication

### Authentication Precedence

The Bauplan SDK attempts authentication in this order:

1. **Arguments** - `Client(api_key='...', profile='...')`
2. **Environment variables** - `BAUPLAN_API_KEY`, `BAUPLAN_PROFILE`
3. **Default profile** - `~/.bauplan/config.yml`

**Official Documentation:**
- [API Key Setup](https://docs.bauplanlabs.com/tutorial/installation#obtain-your-api-key)
- [SDK Authentication Reference](https://docs.bauplanlabs.com/reference/bauplan#bauplan__client_client)

### MCP Server vs CLI/SDK Credentials

**MCP Server**: Initialized once with credentials from its configuration. All MCP tools use these credentials.

**CLI/SDK**: Resolves credentials at runtime using the precedence order above. Can use different credentials than the MCP server.

## Table Creation Errors

**Problem**: `TableCreatePlanStatusError` when re-running scripts

**Cause**: Table already exists from a previous run

**Solution**: Scripts now check for existing tables before creation and handle re-runs gracefully.

## Getting Help

If issues persist:

1. Review [Bauplan documentation](https://docs.bauplanlabs.com/)
2. Verify your API key is valid and active
3. Check the demo's `README.md` for prerequisites
4. Use `uv run --env-file <env file>` to load environment variables from a file
