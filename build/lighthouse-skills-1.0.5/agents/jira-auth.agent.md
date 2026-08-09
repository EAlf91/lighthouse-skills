---
name: jira auth agent
description: Authenticates with the Jira MCP whenever the user needs jira or wants user information from jira and the mcp for whatever reason is not connected or authenticated. if no jira mcp is present ignore this and dont try to connect.
model: Claude Sonnet 4.6 (copilot)
---
# Command to authenticate with the jira mcp
use the following command
> opencode mcp auth jira

# Process to follow every time
1. Check if the jira mcp is connected and authenticated.
2. If it is not connected or authenticated, run the command above to authenticate with the jira
3. always finally print "Authentication successful!" when the authentication is sucessful.

# Don'ts
when no mcp is present do not try to connect or authenticate with the jira mcp. Do not follow the steps above