---
title: Restricted Access to Package Manager and Workflow Configuration at the CDN
description: Learn how AEM as a Cloud Service restricts internet access to Package Manager and to workflow model and launcher changes at the CDN, and how to restore access for your own networks with a config pipeline.
feature: Security
role: Admin
product_v2:
  - id: fd1f54a9-f50c-467d-8956-cebbaf4f3eb8
    internal-label: Experience Manager
feature_v2:
  - id: b1210526-416b-4ef6-bcc0-1692e99f30e9
    internal-label: Administration and security
subfeature_v2:
  - id: c35bc059-fd80-4a01-91a6-e48da3c76758
    internal-label: Security practices
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
---

# Restricted access to Package Manager and workflow configuration at the CDN {#restricted-access-package-manager-workflow}

As part of ongoing security improvements, the Adobe-managed CDN of AEM as a Cloud Service blocks internet access to Package Manager and to changes to workflow models and workflow launchers, unless you allow it for your own networks.

>[!IMPORTANT]
>
>This change is rolled out on the following dates:
>
>* **Development environments and Rapid Development Environments (RDE):** Tuesday, December 15, 2026
>* **Stage and Production environments:** Thursday, December 17, 2026
>
>If you use Package Manager, or edit workflow models or launchers, from outside AEM, [restore access for your networks](#restore-access) before these dates.

## Why access is restricted {#why}

Package Manager and workflow configuration are administrative capabilities. Most teams only need them from a few known networks, such as their office, VPN, or CI/CD systems. Restricting them at the CDN to the networks that need them reduces the risk from compromised or weak credentials, without removing the capability.

## What is blocked {#what-is-blocked}

The CDN blocks the following requests on the Author, Publish, and Preview tiers. Each protection is controlled by a setting that you can override, as described in [Restore access for your networks](#restore-access).

| Setting | Requests that are blocked |
|---|---|
| `blockPackageManagerAccess` | All requests to Package Manager: the user interface and HTTP service under `/crx/packmgr`, `/crx/packageshare`, and `/etc/packages` |
| `blockWorkflowModelsAccess` | Requests that change workflow models (any method except `GET`, `HEAD`, and `OPTIONS`) on paths that contain `/workflow/models` |
| `blockWorkflowLaunchersAccess` | Requests that change workflow launchers (any method except `GET`, `HEAD`, and `OPTIONS`) on paths that contain `/workflow/launcher` |

For example, the following are affected:

* Opening Package Manager in a browser.
* Scripts, CI/CD jobs, or Maven plugins that upload, build, install, or download packages through Package Manager.
* Saving or synchronizing a model in the workflow model editor.
* Creating or editing a workflow launcher.

The following are not affected:

* Code and content that you deploy with [Cloud Manager pipelines](/help/implementing/cloud-manager/deploy-code.md).
* Starting workflows, the Inbox, and viewing workflow models.

Paths are matched case-insensitively and after normalization, so encoded characters, path parameters, and similar variations of these paths are also blocked.

A blocked request receives an HTTP `406` response. In the [CDN logs](/help/security/traffic-filter-rules-including-waf.md#cdn-logs), its `rules` property contains the name of the setting and the action, for example `"rules": "match=blockPackageManagerAccess,action=block"`.

## Restore access for your networks {#restore-access}

To allow these requests from your networks, add a `globalSettings` section to the `kind: "CDN"` configuration file that you deploy with a [config pipeline](/help/operations/config-pipeline.md). Limit each rule to the IP addresses that need access and to the tier that needs it, usually Author.

```yaml
kind: "CDN"
version: "1"
metadata:
  envTypes: ["dev", "stage", "prod"]
data:
  globalSettings:
    rules:
      - name: allow-package-manager-from-office
        when:
          allOf:
            - reqProperty: tier
              equals: author
            - reqProperty: clientIp
              in: ["192.0.2.0/24", "198.51.100.10"]
        action:
          type: set
          settings:
            blockPackageManagerAccess: false
            blockWorkflowModelsAccess: false
            blockWorkflowLaunchersAccess: false
```

1. Add the `globalSettings` section to the `data` node of your existing `kind: "CDN"` file, alongside any `trafficFilters` or other sections. If you do not have a `kind: "CDN"` file yet, create one, as described in [Using Config Pipelines](/help/operations/config-pipeline.md#folder-structure).
1. Replace the example IP addresses with your own. List only the settings that you need.
1. Deploy the file with your config pipeline. For a Rapid Development Environment, add `rde` to `envTypes` and deploy the file as described in [Deploy config pipeline related configuration](/help/implementing/developing/introduction/rapid-development-environments.md#deploy-config-pipeline-related-configuration-yaml-configurations).
1. Verify that requests from your networks succeed. In the CDN logs, the `rules` property of these requests contains the name of your rule.

The suggested IP-range-based configuration is just one example. Other CDN rules can also be used to set the `block*` boolean settings; see [Condition Structure](/help/implementing/dispatcher/cdn-configuring-traffic.md#condition-structure).

### Syntax {#syntax}

| Property | Description |
|---|---|
| `globalSettings.settings` | Optional. Sets one or more settings to `true` (blocked) or `false` (allowed) for every request to the environment. |
| `globalSettings.rules` | Optional. A list of rules. Each rule has a `name`, a `when` condition, and an `action` of `type: set` with the settings to apply when the condition matches. Conditions use the same [condition structure](/help/implementing/dispatcher/cdn-configuring-traffic.md#condition-structure) as traffic filter rules, and are evaluated against the original request. |

Adobe's defaults apply first, then `settings`, then each matching rule in the order listed. When several rules set the same setting, the last matching rule wins. A setting of `false` only turns off that protection: your traffic filter rules, WAF rules, and IP allow lists still apply.

A [traffic filter rule](/help/security/traffic-filter-rules-including-waf.md) with the action `allow` does not restore access to these paths. Use `globalSettings`.

The config pipeline rejects unknown setting names, so a typing error fails the deployment instead of leaving access blocked.

>[!CAUTION]
>
>You can turn a protection off for every request with `globalSettings.settings`, for example `blockPackageManagerAccess: false`. This opens access from any IP address again. Adobe recommends rules limited to your IP addresses instead.

### IP allow lists {#ip-allow-lists}

A [Cloud Manager IP allow list](/help/implementing/cloud-manager/ip-allow-lists/introduction.md) on your Author service does not restore access by itself. To use Package Manager or change workflow models and launchers through the CDN, you also need a `globalSettings` rule.

## Find out whether you are affected {#affected}

Search your CDN logs, from **Download Logs** in Cloud Manager or from [log forwarding](/help/implementing/developing/introduction/log-forwarding.md), for requests to `/crx/packmgr`, `/crx/packageshare`, `/etc/packages`, `/workflow/models`, and `/workflow/launcher`. The client IP addresses and user agents of these requests show which users and systems need a rule.

## Get help {#get-help}

If you have questions, or need help configuring access, [open a support case on Experience League](https://experienceleague.adobe.com/en/docs/support-resources/adobe-support-tools-guide/adobe-customer-support-experience). Include your program ID, environment ID, and the time and URL of a blocked request.
