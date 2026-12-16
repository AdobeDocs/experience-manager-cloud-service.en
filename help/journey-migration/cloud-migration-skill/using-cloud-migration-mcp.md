---
title: Using AEM MCP Server Cloud Migration Capabilities
description: Learn how to configure the AEM MCP Server in your AI-enabled IDE and use its Cloud Migration capabilities to fetch Best Practices Analyzer findings from Cloud Acceleration Manager during a migration session.
feature: Migration
role: Developer
product_v2:
  - id: fd1f54a9-f50c-467d-8956-cebbaf4f3eb8
    internal-label: Experience Manager
feature_v2:
  - id: 5be0fc8f-1cff-5c3e-bb92-2903a56a3de6
    internal-label: Migration
role_v2:
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
---

# Using AEM MCP Server Cloud Migration Capabilities {#using-cloud-migration-mcp}

AEM Cloud Migration capabilities are available through the [**AEM MCP Server**](/help/ai-in-aem/mcp-support/using-mcp-with-aem-as-a-cloud-service.md#aem-mcp-server), a hosted [Model Context Protocol (MCP)](https://modelcontextprotocol.io) server that connects your IDE agent to **Cloud Acceleration Manager (CAM)**. Once configured, the [AEM Cloud Migration Skill](/help/journey-migration/cloud-migration-skill/overview-cloud-migration-skill.md) can fetch Best Practices Analyzer findings directly from your CAM project without requiring a CSV export.

## MCP Server URL {#server-url}

```
https://mcp.adobeaemcloud.com/adobe/mcp/aem
```

Add this URL to your IDE's MCP configuration to connect.

>[!IMPORTANT]
>The domain-specific Cloud Migration MCP server endpoint (`https://mcp.adobeaemcloud.com/adobe/mcp/cloud-migration`) is deprecated. Its capabilities are now part of the AEM MCP Server, and new features and fixes are shipped only to the AEM MCP Server. Update existing configurations to use the AEM MCP Server URL above, as described in [Moving from the Deprecated Cloud Migration MCP](#migrate-from-cloud-migration-mcp).

## What It Provides {#what-it-provides}

The AEM MCP Server's Cloud Migration category is enabled by default and provides read-only access through the following operations, which the migration skill invokes automatically during a session. They call Cloud Acceleration Manager, not your AEM author, so no AEM environment URL is needed.

| Operation | Description |
|-----------|-------------|
| `list-cam-projects` | Returns the CAM migration projects of your Adobe organization (ID and name). Used to confirm the project before findings are fetched. |
| `list-bpa-findings-by-pattern` | Returns the classes, or dialog paths for dialog patterns, flagged for a migration pattern (`scheduler`, `assetApi`, `eventListener`, `resourceChangeListener`, `eventHandler`, `guavaCache`, `inputStream`, `lui`, `luiCoral2`, `cdw`, or `all`) from the latest BPA report in a CAM project. Each pattern list is capped at 500 findings. |
| `list-bpa-findings-by-severity` | Returns all BPA findings at a given severity (`CRITICAL`, `MAJOR`, `ADVISORY`, `INFO`) from the latest BPA report, sorted by descending count. Useful for prioritizing which patterns to address first. |

Identify the project by its 24-character project ID or by its project name. The AEM MCP Server runs these operations through its generic tools (`lookup-api-spec` and `read-api`); the migration skill handles this for you, so you do not call them directly.

To confirm that the Cloud Migration category is available to your organization, ask your agent:

```
List AEM capabilities with the AEM MCP Server
```

## Prerequisites {#prerequisites}

* A **Cloud Acceleration Manager** project with an uploaded BPA report. See [CAM Readiness Phase](/help/journey-migration/cloud-acceleration-manager/using-cam/cam-readiness-phase.md).
* An **Adobe ID** with access to that CAM project.
* An AI-enabled IDE that supports remote MCP servers.

## Setup {#setup}

1. In your IDE's MCP configuration, add an AEM MCP Server entry with the URL `https://mcp.adobeaemcloud.com/adobe/mcp/aem`, or use an existing entry with that URL.
2. Save or activate the configuration so your IDE connects to the server.
3. When prompted, sign in with your **Adobe ID** to complete authentication.
4. Once authenticated, the migration skill can use the Cloud Migration capabilities in sessions.

For IDE-specific configuration steps, refer to the guides under [Setting Up MCP with AEM](/help/ai-in-aem/mcp-support/using-mcp-with-aem-as-a-cloud-service.md#setup-overview).

>[!NOTE]
>You must sign in with the Adobe ID that has access to your CAM projects. If you see an authorization error, verify that your account has the appropriate permissions in Cloud Acceleration Manager.

## Moving from the Deprecated Cloud Migration MCP {#migrate-from-cloud-migration-mcp}

If your IDE is configured with the deprecated Cloud Migration MCP server, switch to the AEM MCP Server:

1. In your IDE's MCP configuration, replace `https://mcp.adobeaemcloud.com/adobe/mcp/cloud-migration` with `https://mcp.adobeaemcloud.com/adobe/mcp/aem`. If the AEM MCP Server is already configured, remove the Cloud Migration MCP entry instead.
2. Restart or reconnect the MCP server in your IDE and sign in with your Adobe ID.
3. Update the `aem-cloud-service` skill package from the [Adobe Skills repository](https://github.com/adobe/skills) so the migration skill uses the AEM MCP Server.

The AEM MCP Server replaces the tools of the deprecated server as follows:

| Deprecated Cloud Migration MCP tool | AEM MCP Server operation |
|-------------------------------------|--------------------------|
| `fetch-cam-bpa-findings-by-pattern` | `list-bpa-findings-by-pattern` |
| `fetch-cam-bpa-findings-by-importance` | `list-bpa-findings-by-severity` |
| (none) | `list-cam-projects` |

Your prompts do not change. Unlike the deprecated tools, the AEM MCP Server operations have no `environment` parameter: they read the Cloud Acceleration Manager environment that matches your Adobe ID sign-in.

If the AEM MCP Server is not connected, the migration skill can still use the deprecated server and tells you that it is deprecated. Plan to move to the AEM MCP Server, as the deprecated server receives no new patterns or fixes.

## Using the MCP in a Migration Session {#using-in-session}

With the AEM MCP Server connected, start a migration session in your IDE with a prompt such as:

```
Fetch scheduler findings for project <name>/<id>.
```

The agent:

1. Confirms the CAM project with you. If you give a project name, the agent lists your CAM projects and asks you to confirm the matching project ID.
2. Fetches the BPA findings for that project and pattern once
3. Proceeds with the batch-by-batch migration workflow

If a pattern has more than 500 findings, the agent tells you how many of the total were returned and asks whether to continue with those or to provide a BPA CSV export for the full list.

>[!IMPORTANT]
>Always confirm the project from the list before the agent proceeds. Findings are not fetched until you have explicitly selected a project.

### Prioritizing by severity {#by-severity}

To see a count-sorted summary of your BPA report findings before starting pattern migration:

```
Show me CRITICAL findings from CAM for project <name>/<id>.
```

Use this to decide which patterns to prioritize in your sessions.

## Troubleshooting {#troubleshooting}

**IDE cannot connect to the MCP server**

* Verify the URL is entered exactly as shown above, with no trailing slash
* Restart your IDE after saving the MCP configuration

**Authentication fails**

* Ensure you are signing in with the Adobe ID that has access to your CAM projects

**Cloud Migration capabilities are not available**

* Ask your agent to *"List AEM capabilities with the AEM MCP Server"* and check that Cloud Migration is listed. If it is not, the category may be disabled for your organization; contact Adobe Support.
* If a request fails with a message that starts with *"The MCP Server is restricted and isn't able to"*, the operation is not enabled for your organization. The agent shows this message unchanged and does not retry; follow the instructions in the message or contact Adobe Support.

**Agent reports that the Cloud Migration MCP is deprecated**

* Your IDE is still using the deprecated Cloud Migration MCP server. Follow [Moving from the Deprecated Cloud Migration MCP](#migrate-from-cloud-migration-mcp).

**No BPA report found**

* Verify that a BPA report has been uploaded to the selected CAM project. See [Using Best Practices Analyzer](/help/journey-migration/best-practices-analyzer/using-best-practices-analyzer.md).

## What's Next {#whats-next}

With the MCP configured, see [Using the Cloud Migration Skill](/help/journey-migration/cloud-migration-skill/using-cloud-migration-skill.md) for a full reference on migration patterns and session management.
