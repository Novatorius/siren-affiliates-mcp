# Siren Affiliates MCP

Build, manage, and analyze affiliate, referral, and partner incentive programs with AI.

[Siren Affiliates](https://www.sirenaffiliates.com/) is an incentive platform for designing and managing affiliate, referral, and partner programs. The Siren Cloud MCP connector lets compatible AI assistants work with Siren through a hosted remote server.

## Connect to Siren

| | |
| --- | --- |
| Remote MCP endpoint | `https://api.sirenaffiliates.com/mcp` |
| Transport | Streamable HTTP |
| Authentication | OAuth for account operations; public tools are available without sign-in |
| Setup guide | [Connect your AI assistant to Siren Cloud](https://www.sirenaffiliates.com/documentation/cloud/ai-connector) |

Add the endpoint as a remote MCP server in an MCP-compatible client that supports Streamable HTTP and OAuth. Follow [the official connection guide](https://www.sirenaffiliates.com/documentation/cloud/ai-connector) for client-specific instructions. When prompted to access your Siren account, authenticate using the client's OAuth flow and select the appropriate organization.

No local server package is required.

## What you can do

- Explore public incentive program recipes and Siren's knowledge base.
- Design and simulate commission structures before implementing them.
- Analyze affiliate program performance and review program data.
- Plan and manage affiliate, referral, and partner programs with account permissions.

For example:

- "Help me design a referral program that rewards customers for repeat purchases."
- "Simulate a tiered affiliate commission structure before I apply it."
- "Review affiliate program performance and identify opportunities for improvement."

## Authentication and safety

Public tools can be used without signing in. Access to private Siren organization data requires OAuth and is restricted to the selected organization and the authenticated user's permissions. Account changes are previewed before being applied. The connector does not move money.

## About this repository

This repository contains connection documentation and public MCP Registry metadata for the hosted Siren Cloud connector. It is not the source code of the hosted service. The registry manifest is [server.json](server.json).

Siren Affiliates is developed by Novatorius, LLC. For questions or support, visit [Siren Affiliates](https://www.sirenaffiliates.com/) or contact [support@sirenaffiliates.com](mailto:support@sirenaffiliates.com).
