# Core Hub Deployment (TRAE + vizro-MCP)

## Implementation Steps

1. **Install vizro-mcp Package**
   - Run `pip install vizro-mcp` in the TRAE environment to install the Model Context Protocol server
   - This will enable the MCP service that bridges local data with external tools

2. **Create TRAE MCP Configuration**
   - Create `.trae/mcp_config.json` file with the vizro service configuration
   - Configure the vizro-mcp server to use the existing `vizro-mcp-config.json`
   - Set environment variables for OBSIDIAN_API_KEY and ZAPIER_WEBHOOK_URL

3. **Update Requirements File**
   - Add `vizro-mcp` to `requirements.txt` to ensure the package is included in future deployments

4. **Verify Configuration**
   - Check that all configuration files are properly linked
   - Ensure the vizro-mcp server can access the Obsidian API, Zapier webhooks, and Grafana

## Expected Outcome

After implementation, the system will have a fully functional core hub that:
- Runs vizro-mcp server to manage the Model Context Protocol
- Integrates with Obsidian for local knowledge base access
- Connects to Zapier for cloud automation workflows
- Links to Grafana for visual monitoring
- Follows the complete pipeline from "local knowledge base" → "cloud automation" → "visual monitoring"

## Files to be Modified/Created

- `.trae/mcp_config.json` (new): TRAE MCP service configuration
- `requirements.txt` (update): Add vizro-mcp package

This implementation will complete the second stage of the deployment guide, establishing the core hub that connects all components of the system.

---
Tags: T30, T34, T36