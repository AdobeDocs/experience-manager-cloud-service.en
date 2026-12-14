---
title: AI-Assisted Code Migration to AEM as a Cloud Service
description: Overview of the AEM Cloud Migration Skill and MCP, an AI agent solution that reads BPA findings and migrates AEM 6.x code to AEM as a Cloud Service, pattern by pattern.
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

# AI-Assisted Code Migration to AEM as a Cloud Service {#cloud-migration-skill-overview}

The **AEM Cloud Migration** solution is an agent-based toolset that guides developers through migrating AEM 6.x, AMS, or on-premise Java code and OSGi configurations to **AEM as a Cloud Service (AEMaaCS)**. It works inside any AI-enabled IDE that supports agent skills and the Model Context Protocol (MCP).

The following demo video provides a quick end-to-end walkthrough of the AEM Cloud Migration solution and is included for reference.

>[!VIDEO](https://video.tv.adobe.com/v/3491438?learn=on)

The solution consists of two components:

| Component | Role |
|-----------|------|
| **Migration Skill** | Orchestrates the migration workflow, it sources Best Practices Analyzer (BPA) findings, identifies affected files in your project, and applies code transformations pattern by pattern. Works with a local BPA CSV export or with the AEM MCP Server (recommended). |
| **AEM MCP Server** | Connects your IDE agent to Cloud Acceleration Manager (CAM), enabling it to fetch BPA findings directly without a CSV export. Recommended over a local CSV for the most up-to-date findings. |

>[!IMPORTANT]
>
>The domain-specific **Cloud Migration MCP** server is deprecated. Its capabilities are now part of the [AEM MCP Server](/help/ai-in-aem/mcp-support/using-mcp-with-aem-as-a-cloud-service.md#aem-mcp-server), and new features and fixes are shipped only to the AEM MCP Server. See [Moving from the Deprecated Cloud Migration MCP](/help/journey-migration/cloud-migration-skill/using-cloud-migration-mcp.md#migrate-from-cloud-migration-mcp).

## Prerequisites {#prerequisites}

- An AEM project (Maven or Gradle) open in your IDE
- One of the following BPA finding sources (strongly recommended, not required for manual flows):
  - A **BPA CSV export** from your AEM instance
  - A **Cloud Acceleration Manager project** with an uploaded BPA report and the AEM MCP Server configured

## The Migration Skill {#migration-skill}

The migration skill is an agent skill for AI-enabled IDEs. It orchestrates a **one-pattern-per-session** workflow: you name the pattern to fix, point the agent at your BPA findings, and the agent reads the relevant transformation rules, locates the affected files in your project, and applies the changes in batches of five, pausing for your review after each batch.

### Start With a Migration Runbook {#migration-runbook}

Before fixing anything, ask the agent to *"Review my code for AEMaaCS migration."* Instead of editing code, the skill generates a **read-only `migration-runbook.md`** at your project root. The runbook covers **every** migration pattern the skill can address, listing the affected files, per-pattern finding counts, and a copy-paste prompt to start each fix.

The runbook is the recommended entry point for a whole-project assessment: it gives you a prioritized, no-surprises picture of the migration effort before any file is changed. When you later start a pattern session, the agent reuses the findings already recorded in the runbook, so no re-scan is required.

>[!NOTE]
>The runbook only covers the patterns the migration skill can address (those listed under [Supported Patterns](#supported-patterns)). Migration work handled outside these skills—such as repository structure or content transfer—is not included. See [How They Fit Into the Migration Journey](#migration-journey) for the complementary tools.

### Supported Patterns {#supported-patterns}

**Code and configuration patterns**

| Pattern | What it fixes |
|---------|--------------|
| `scheduler` | `sling.commons.scheduler`-based jobs incompatible with AEMaaCS's stateless runtime |
| `resourceChangeListener` | `ResourceChangeListener` implementations requiring Cloud Service updates |
| `replication` | Legacy `Replicator` API calls replaced by `ContentDistribution` equivalents |
| `eventListener` | OSGi `EventListener` implementations updated for AEMaaCS event semantics |
| `eventHandler` | Synchronous OSGi `EventHandler` services adapted for Cloud Service |
| `assetApi` | Deprecated `AssetManager` and DAM API calls replaced with supported equivalents |
| `guavaCache` | Guava cache (`com.google.common.cache.*`) usage swapped for the Cloud Service–supported Caffeine cache |
| `inputStream` | `java.io.InputStream` usage triaged by risk: unclosed streams fixed automatically, memory, filesystem, and binary-streaming issues proposed for your review |
| `htlLint` | `data-sly-test` redundant constant comparison warnings in HTL templates |
| `oakIndex` (beta) | Legacy `_oak_index` definitions converted to AEM as a Cloud Service–compatible Oak index definitions using Adobe's Index Converter, renamed to the Cloud Service versioned index naming (`<name>-custom-<n>`), with a datatype compatibility check |
| OSGi configs | `.cfg.json` conversion, runmode scoping, Cloud Manager secrets/env-var extraction, and unsupported run mode (URC) detection and safe reordering |

**Legacy UI and template modernization patterns**

| Pattern | What it fixes |
|---------|--------------|
| `lui` (dialog migration) | Classic UI / ExtJS (`cq:Dialog`) and Coral 2 dialogs converted to Coral 3 Touch UI dialogs |
| `cdw` (custom design widgets) | Custom ExtJS widgets (`cq:Widget` xtypes) mapped to Coral 3 or scaffolded as Granite UI components |
| Template modernization | Static templates converted to editable templates, with AEM Modernize Tools structure, component, and policy rewrite rules generated. Detects and classifies both legacy and custom static templates, including nested template folders |

**Dispatcher configuration**

| Pattern | What it fixes |
|---------|--------------|
| `dispatcherConversion` | AMS or on-premise Apache HTTPD and Dispatcher configurations converted to the AEM as a Cloud Service structure |

See [Dispatcher Conversion](/help/journey-migration/cloud-migration-skill/using-cloud-migration-skill.md#dispatcher-conversion) for the workflow.

**Migration validation (beta)**

| Capability | What it does |
|---------|--------------|
| Validate a migration | Builds and deploys migrated code to a local AEM as a Cloud Service SDK, then checks the migration contract and bundle and component state through the AEM Quickstart MCP. It never edits your source code. |

See [Validate a Migration](/help/journey-migration/cloud-migration-skill/using-cloud-migration-skill.md#validate-migration) for the workflow.

The skill delegates all code transformation steps to the companion `code-assessment` skill. Both are distributed together as the `aem-cloud-service` skill package; install the package once to get both.

### Getting Started {#getting-started-skill}

1. Install the `aem-cloud-service` skill package (which includes both the migration and `code-assessment` skills) from the [Adobe Skills repository](https://github.com/adobe/skills). For per-IDE install commands, see [Local Development with AI Tools](/help/ai-in-aem/local-development-with-ai-tools.md#install-skills).
2. Open your AEM project as the workspace root in your IDE.
3. Obtain BPA findings: export a CSV from BPA or configure the AEM MCP Server (see below).
4. Start a session with your agent using one of these prompts:

   **Assess the whole project first (generates the read-only runbook):**

   ```
   Review my code for AEMaaCS migration
   ```

   **BPA CSV:**

   ```
   Use the migration skill: scheduler only, BPA CSV at ./reports/bpa.csv
   ```

   **CAM via MCP:**

   ```
   Fix replication findings from project <projectname>/<projectId>.
   ```

   **Manual (no BPA):**

   ```
   Migrate event listener in core/src/main/java/com/example/Listener.java
   ```

   **OSGi configs:**

   ```
   Scan my config files and create Cloud Manager environment secrets or variables.
   ```

   **HTL lint:**

   ```
   Fix htlLint in ui.apps - scan for data-sly-test redundant constant warnings.
   ```

   **Guava cache:**

   ```
   Fix guavaCache findings using BPA CSV at ./reports/bpa.csv
   ```

   **InputStream:**

   ```
   Fix inputStream findings using BPA CSV at ./reports/bpa.csv
   ```

   **Dispatcher conversion:**

   ```
   Convert my AMS / on-prem Dispatcher config to AEM as a Cloud Service.
   ```

   **Oak index conversion (beta):**

   ```
   Fix oakIndex findings using BPA CSV at ./reports/bpa.csv
   ```

   **Validate a migration (beta):**

   ```
   Validate my scheduler migration on the local Cloud SDK.
   ```

>[!NOTE]
>The skill processes one pattern per session. If your BPA report contains multiple patterns, the agent asks you to pick one before starting.

For full pattern reference and session management guidance, see [Using the Cloud Migration Skill](/help/journey-migration/cloud-migration-skill/using-cloud-migration-skill.md).

## Cloud Migration MCP capabilities {#cloud-migration-mcp}

AEM Cloud Migration capabilities are available through the [AEM MCP Server](/help/ai-in-aem/mcp-support/using-mcp-with-aem-as-a-cloud-service.md#aem-mcp-server), a [Model Context Protocol](https://modelcontextprotocol.io) server that connects your IDE agent to Cloud Acceleration Manager. When configured, the migration skill can fetch BPA findings directly from your CAM project without requiring a CSV download.

These capabilities replace the deprecated Cloud Migration MCP server (`https://mcp.adobeaemcloud.com/adobe/mcp/cloud-migration`). New features and fixes are shipped only to the AEM MCP Server.

### What the MCP Provides {#mcp-tools}

| Operation | Description |
|-----------|-------------|
| `list-cam-projects` | Returns the CAM projects of your Adobe organization, so you can confirm which project the agent uses. |
| `list-bpa-findings-by-pattern` | Returns BPA findings for a specific code migration pattern from the latest BPA report in a CAM project. |
| `list-bpa-findings-by-severity` | Returns all BPA findings at a given severity (`CRITICAL`, `MAJOR`, `ADVISORY`, `INFO`), sorted by count. Useful for prioritizing which patterns to work on first. |

These operations are invoked automatically by the migration skill; you do not call them directly.

### Getting Started {#getting-started-mcp}

1. In your IDE's MCP configuration, add the AEM MCP Server URL: `https://mcp.adobeaemcloud.com/adobe/mcp/aem`, or use an existing entry with that URL.
2. When prompted, sign in with your Adobe ID to authenticate against Cloud Acceleration Manager.
3. The migration skill can now fetch BPA findings directly from your CAM projects.

If your IDE is still configured with the deprecated Cloud Migration MCP server, replace its URL with the AEM MCP Server URL. For detailed setup, moving from the deprecated server, and troubleshooting, see [Using AEM MCP Server Cloud Migration Capabilities](/help/journey-migration/cloud-migration-skill/using-cloud-migration-mcp.md).

## How They Fit Into the Migration Journey {#migration-journey}

The skill and MCP complement the other tools in the **Implementation Phase**:

- **Best Practices Analyzer**: produces the findings that drive the skill. See [Using Best Practices Analyzer](/help/journey-migration/best-practices-analyzer/using-best-practices-analyzer.md).
- **Cloud Acceleration Manager**: hosts BPA reports and tracks overall migration progress. See [Getting Started with CAM](/help/journey-migration/cloud-acceleration-manager/using-cam/getting-started-cam.md).
- **Refactoring Tools**: handles repository structure and dispatcher configuration modernization. See [Refactoring Tools Overview](/help/journey-migration/refactoring-tools/overview-refactoring-tools.md).
- **Content Transfer Tool**: migrates repository content from AEM 6.x to AEMaaCS.

See the [Implementation Phase overview](/help/journey-migration/implementation.md) for the full picture.
