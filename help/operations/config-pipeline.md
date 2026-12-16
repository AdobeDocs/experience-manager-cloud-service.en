---
title: Use Config Pipelines
description: Learn how you can use config pipelines to deploy different configurations in AEM as a Cloud Service such as log forwarding settings, purge-related maintenance tasks, and various CDN configurations.
feature: Operations
role: Admin
exl-id: bd121d31-811f-400b-b3b8-04cdee5fe8fa
product_v2:
  - id: fd1f54a9-f50c-467d-8956-cebbaf4f3eb8
    internal-label: Experience Manager
feature_v2:
  - id: 8a70d214-ab7b-58c1-b001-2ed2e5d6303d
    internal-label: Operations
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
---
# Use config pipelines {#config-pipelines}

Learn how you can use config pipelines to deploy different configurations in AEM as a Cloud Service such as log forwarding settings, purge-related maintenance tasks, and various CDN configurations.

## Overview {#overview}

A Cloud Manager config pipeline deploys configurations files (created in YAML format) to a target environment. A number of features in AEM as a Cloud Service can be configured in this way, including log forwarding, purge-related maintenance tasks, and several CDN features.

For **Publish Delivery** Projects, config pipelines can be deployed via Cloud Manager to dev, stage, and production environment types. The configuration files can be deployed to Rapid Development Environments (RDEs) using [command line tooling](/help/implementing/developing/introduction/rapid-development-environments.md#deploy-config-pipeline). Use a targeted deployment [**Publish Delivery Pipeline**](/help/implementing/cloud-manager/configuring-pipelines/configuring-production-pipelines.md#targeted-deployment) ([Production](/help/implementing/cloud-manager/configuring-pipelines/configuring-production-pipelines.md#targeted-deployment) or [Non-Production](/help/implementing/cloud-manager/configuring-pipelines/configuring-non-production-pipelines.md#targeted-deployment)) when you need to configure traffic for a domain attached to a Publish Delivery environment. 

Config pipelines can also be deployed through Cloud Manager for **Edge Delivery** Projects. Use an [**Edge Delivery Pipeline**](/help/implementing/cloud-manager/configuring-pipelines/configuring-edge-delivery-pipeline.md) when the domain is attached to an **Edge Delivery Site**.

This following sections of this document give an overview of important information regarding how config pipelines can be used and how configurations for them should be structured. It describes general concepts shared across either all or a subset of the features supported by config pipelines.

* [Supported Configurations](#configurations) - A list of configurations that can be deployed with config pipelines.
* [Create and manage config pipelines](#creating-and-managing) - How to create a config pipeline
* [Common syntax](#common-syntax) - Syntax shared across configurations.
* [Folder structure](#folder-structure) - Describes the structure config pipelines expect for the configurations.
* [Secret environment variables](#secret-env-vars) - Examples of using environment variables not to disclose secrets in your configurations.
* [Secret pipeline variables](#secret-pipeline-vars) - Examples of using environment variables not to disclose secrets in your configurations fore Edge Delivery Services projects.

## Supported configurations {#configurations}

The following table offers a comprehensive list of such configurations with links to dedicated documentation describing its distinct configuration syntax and other information.

For configurations related to CDN, in addition to the linked article in the table, also consult the [CDN Configuration Snippets for Common Scenarios](/help/implementing/dispatcher/cdn-configuration-snippets-common-scenarios.md) article.

| Type   | YAML `kind` Value | Description  | Publish Delivery | Edge Delivery |
|---|---|---|---|---|
| [Traffic Filter Rules, including WAF](/help/security/traffic-filter-rules-including-waf.md) | `CDN` | Declare rules to block malicious traffic | X | X |
| [Global settings for Package Manager and workflow access](/help/security/restricted-access-package-manager-workflow.md) | `CDN` | Allow access to Package Manager and to workflow model and launcher changes from your own networks | X |  |
| [Request Transformations](/help/implementing/dispatcher/cdn-configuring-traffic.md#request-transformations)  | `CDN` | Declare rules to transform the shape of the traffic request | X | X |
| [Response Transformations](/help/implementing/dispatcher/cdn-configuring-traffic.md#response-transformations)  | `CDN` | Declare rules to transform the shape of the response for a given request | X | X |
| [Server-side Redirects](/help/implementing/dispatcher/cdn-configuring-traffic.md#server-side-redirectors)  | `CDN` | Declare 301/302-style server-side redirects | X | X |
| [Origin Selectors](/help/implementing/dispatcher/cdn-configuring-traffic.md#origin-selectors)  | `CDN` | Declare rules to route traffic to different backends, including non-Adobe applications | X | X |
| [CDN error pages](/help/implementing/dispatcher/cdn-error-pages.md) | `CDN` | Override the default error page if AEM origin cannot be reached, referencing the location of self-hosted static content in the configuration file  | X |  |
| [CDN Purge](/help/implementing/dispatcher/cdn-credentials-authentication.md#purge-API-token) | `CDN` | Declare the Purge API keys used to purge the CDN | X |  |
| [Customer-managed CDN HTTP token](/help/implementing/dispatcher/cdn-credentials-authentication.md#purge-API-token#CDN-HTTP-value) | `CDN` | Declare the value of the X-AEM-Edge-Key needed to call the Adobe CDN from a Customer CDN | X |  |
| [Basic authentication](/help/implementing/dispatcher/cdn-credentials-authentication.md#purge-API-token#basic-auth) | `CDN` | Declare the usernames and passwords for a basic auth dialog protecting certain URLs. | X | X |
| [Version Purge Maintenance Task](/help/operations/maintenance.md#purge-tasks) | `MaintenanceTasks` | Optimize the AEM repository by declaring rules around when content versions should be purged | X |  |
| [Audit log Purge Maintenance Task](/help/operations/maintenance.md#purge-tasks) | `MaintenanceTasks` | Optimize the AEM audit log for increased performance by declaring rules around when logs should be purged | X |  |
| [Workflow Purge Maintenance Task](/help/operations/maintenance.md) | `MaintenanceTasks` | Minimize the number of workflow instances to help increase the performance of the workflow engine.<br><br>See also [Regular Purging of Workflow Instances](/help/sites-cloud/administering/workflows-administering.md#regular-purging-of-workflow-instances) | X |  |
| [Log forwarding](/help/implementing/developing/introduction/log-forwarding.md) | `LogForwarding` | Configure the endpoints and credentials for forwarding logs to various destinations, including Azure Blob Storage, Datadog, HTTPS, Elasticsearch, Splunk | X | X |
| [OpenTelemetry](/help/implementing/developing/introduction/opentelemetry-apm-integration.md) | `Otel` | Send traces, metrics, and logs from your AEM application to the APM provider of your choice by declaring its OTLP/HTTPS endpoint and credential. Currently in Limited Availability: see the linked article for how to request access | X |  |
| [Registering a Client ID](/help/implementing/developing/open-api-based-apis.md) | `API` | Scope Adobe Developer Console API projects to a specific AEM environment by registering the client ID. Needed for usage of OpenAPI-based APIs that require authentication | X |  |
| [AEM Edge Functions](/help/implementing/developing/introduction/edge-functions.md) | `EdgeFunctions` | Declare AEM Edge Functions (JavaScript executed at the CDN edge), along with their named backend origins, secrets, configuration variables, and KV store. Routing of traffic to an edge function is declared separately with Origin Selectors in a `CDN` configuration. | X | X |

## Create and manage config pipelines {#creating-and-managing}

For information on how to create and configure **Publish Delivery** config pipelines, see [CI/CD Pipelines](/help/implementing/cloud-manager/configuring-pipelines/introduction-ci-cd-pipelines.md#config-deployment-pipeline). When creating a config pipeline in Cloud Manager, be sure to select a **Targeted Deployment** rather than **Full Stack Code** when configuring the pipeline. As noted earlier, configuration for RDEs is deployed using [command line tooling](/help/implementing/developing/introduction/rapid-development-environments.md#deploy-config-pipeline) rather than a pipeline.

For information on how to create and configure **Edge Delivery** config pipelines, see the [Add an Edge Delivery Pipeline](/help/implementing/cloud-manager/configuring-pipelines/configuring-edge-delivery-pipeline.md) article.

## Common syntax {#common-syntax}

Each configuration file begins with properties resembling the following example snippet:

```yaml
   kind: "CDN"
   version: "1"
   metadata: ...
   data: ...
```

| Property  | Description  | Default  |
|---|---|---|
|  `kind` | A string that determines which type of configuration, such as log forwarding, traffic filter rules, or request transformations | Required, no default |
|  `version` | A string representing the schema version | Required, no default |
| `metadata` | (Optional) This contains an array of strings  `envTypes` that determines for which environment types the configuration is processed. For **Publish Delivery** possible values are  `dev`,  `stage` and `prod`. For **Edge Delivery**, only a value of `prod` should be used. For example, if the array only includes `dev`, the configuration is not loaded on stage or prod environments, even if the configuration is deployed there. | All environment types, which is (dev, stage, prod) for Publish Delivery or just prod for Edge Delivery. |

You can use the `yq` utility to validate locally the YAML formatting of your configuration file (for example, `yq cdn.yaml`).

## Publish Delivery {#yamls-for-aem}

**Publish Delivery** configurations will be deployed to a target environment. When targeting multiple environments one can organize the different files in different ways. For example, if the array only includes `dev`, the configuration is not loaded on stage or prod environments, even if the configuration is deployed there.

```yaml
   kind: "CDN"
   version: "1"
   metadata:
    envType: ["dev"]
```

### Folder structure {#folder-structure}

A folder named `/config` or similar should be at the top of the tree, with one more YAML files somewhere in a tree below it.

For example:

```text
/config
  cdn.yaml
```

Or

```text
/config
  /dev
    cdn.yaml
```

The folder names and filenames below `/config` are arbitrary. The YAML file, however, must include a valid [`kind` property value](#configurations).

Typically, configurations are deployed to all environments. If all the property values are identical for each environment, a single YAML file is sufficient. However, it is common for property values to differ between environments, for example while testing a lower environment.

The following sections illustrate some strategies for structuring your files.

### A single config file for all environments {#single-file}

The file structure resembles the following:

```text
/config
  cdn.yaml
  logForwarding.yaml
  otel.yaml
```

Use this structure when the same configuration is sufficient for all environments and for all types of configuration (CDN, log forwarding, and so on). In this scenario, the `envTypes` array property would include all environment types.

```yaml
   kind: "CDN"
   version: "1"
   metadata:
     envTypes: ["dev", "stage", "prod"]
```

Using secret-type environment (or pipeline) variables, it is possible for [secret properties](#secret-env-vars) to vary per environment, as illustrated by the following `${{SPLUNK_TOKEN}}` reference.

```yaml
kind: "LogForwarding"
version: "1"
metadata:
  envTypes: ["dev"]
data:
  splunk:
    default:
      enabled: true
      host: "splunk-host.example.com"
      token: "${{SPLUNK_TOKEN}}"
      index: "AEMaaCS"
```

An OpenTelemetry configuration works the same way: its `authHeaderValue` must reference a secret, written with the `secrets.` prefix as in the following example. For an example for each supported APM provider, see [OpenTelemetry for AEM](/help/implementing/developing/introduction/opentelemetry-apm-integration.md#example-configuration).

```yaml
kind: "Otel"
version: "1"
metadata:
  envTypes: ["stage", "prod"]
data:
  enabled: true
  type: "generic"
  endpoint: "https://<your-otlp-endpoint>"
  authHeaderValue: "${{secrets.OTEL_CUSTOMER_AUTH}}"
  metrics: true
  logs: true
```

### A separate file per environment type {#file-per-env}

The file structure resembles the following:

```text
/config
  cdn-dev.yaml
  cdn-stage.yaml
  cdn-prod.yaml
  logForwarding-dev.yaml
  logForwarding-stage.yaml
  logForwarding-prod.yaml
  otel-dev.yaml
  otel-stage.yaml
  otel-prod.yaml
```

Use this structure when there may be differences in property values. In the files, one would expect the `envTypes` array value to correspond with the suffix. For example,`cdn-dev.yaml` and `logForwarding-dev.yaml` with a value of `["dev"]`, `cdn-stage.yaml` and `logForwarding-stage.yaml` with a value of `["stage"]`, and so on.

### A folder per environment {#folder-per-env}

In this strategy, there is a separate `config` folder per environment, with a separate pipeline declared in Cloud Manager for each.

This approach is particularly useful if you have multiple dev environments, where each has unique property values.

The file structure resembles the following:

```text
/config/dev1
  cdn.yaml
  logForwarding.yaml
  otel.yaml
/config/dev2
  cdn.yaml
  logForwarding.yaml
  otel.yaml
/config/prod  
  cdn.yaml
  logForwarding.yaml
  otel.yaml
```

A variation of this approach is to maintain a separate branch per environment.

## Edge Delivery Services {#yamls-for-eds}

Edge Delivery config pipelines do not have separate development, staging, and production environments. In Publish Delivery environments, changes progress through dev, stage, and prod tiers. By contrast, an Edge Delivery config pipeline applies configuration directly to all domain mappings registered in Cloud Manager for an Edge Delivery site.


Thus, deploy a simple file structure like:

```text
/config
  cdn.yaml
  logForwarding.yaml
```

If a rule needs to differ per Edge Delivery site, use the syntax *when* to distinguish the rules from each other. For example, notice that the domain matches dev.example.com in the snippet below, which can be distinguished from the domain `www.example.com`.

```
kind: "CDN"
version: "1"
data:
  trafficFilters:
    rules:
    # Block simple path
    - name: block-path
      when:
        allOf:
          - reqProperty: domain
            equals: "dev.example.com"
          - reqProperty: path
            equals: '/block/me'
      action: block
```

If including the *envTypes* metadata field, only the value **prod** should be used (omitting the envTypes metadata field is also fine). For the *tier* reqProperty, only the value **publish** should be used.  

## Configuration secrets  {#secret-in-configuration}

So that sensitive information need not be stored in source control, configuration files support referencing secrets from Config pipeline variables or from Environment variables. For some configurations, including log forwarding, secret variables are mandatory for certain properties. See [Configuring CDN credentials and authentication](/help/implementing/dispatcher/cdn-credentials-authentication.md) for details on using secrets in CDN configuration.

The following snippet is an example of how the secret variable `${{SPLUNK_TOKEN}}` is used in the configuration.

   ```
   kind: "LogForwarding"
   version: "1"
   data:
     splunk:
       default:
         enabled: true
         host: "splunk-host.example.com"
         token: "${{SPLUNK_TOKEN}}"
         index: "AEMaaCS"
   ```



### Secret pipeline variables {#secret-pipeline-vars}

The **prefered way** is to use Cloud Manager pipeline variables of type **secret** so sensitive information need not be stored in source control. The **Step Applied** select box should use the **deploy** option. 

For details on how to use pipeline variables, see [Pipeline Variables in Cloud Manager](/help/implementing/cloud-manager/configuring-pipelines/pipeline-variables.md).


### Secret environment variables {#secret-env-vars}

Use secret environment variables when you want to have different secret values per environment. 

For details on how to use environment variables, see [Cloud Manager Environment Variables](/help/implementing/cloud-manager/environment-variables.md).

>[!NOTE]
>
>Using secret environment variables is more cumbersome and involves strict discipline: environment variables are not deployed together with the config pipeline. You must deploy them before running the pipeline, and you must not remove them while the pipeline configuration still references them. This is why pipeline secrets are preferred.


