---
title: Traffic Filter Rules including WAF Rules
description: Configuring Traffic Filter Rules including Web Application Firewall (WAF) Rules.
exl-id: 6a0248ad-1dee-4a3c-91e4-ddbabb28645c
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

# Traffic filter rules including WAF rules {#traffic-filter-rules-including-waf-rules}

Traffic filter rules block or allow requests at the CDN layer, which is useful in scenarios such as the following:

* Restricting access to specific domains to internal company traffic, before a new site goes live.
* To be less susceptible to volumetric DoS attacks, establish rate limits.
* Preventing IP addresses known to be malicious from targeting your pages.


Many of these traffic filter rules are available to all AEM as a Cloud Service Sites and Forms customers. As *standard traffic filter rules*, they operate on request properties: IP, hostname, path, and user agent. Standard traffic filter rules include rate limit rules to guard against traffic spikes.

A subcategory of traffic filter rules requires either an Extended Security (formerly named WAF-DDoS Protection) or Extended Security for Healthcare (formerly named Enhanced Security) license. These powerful rules are known as WAF (Web Application Firewall) traffic filter rules (or *WAF rules*) and have access to the [WAF Flags](#waf-flags-list) described later in this article.

All traffic filter rules, standard and WAF, share a common configuration syntax, described in [Rules Syntax](/help/implementing/dispatcher/cdn-configuring-traffic.md#configuration-syntax) in the *Configuring Traffic at the CDN* article.

Traffic filter rules can be deployed via Cloud Manager config pipelines to dev, stage, and production environment types. The configuration file can be deployed to Rapid Development Environments (RDEs) using command line tooling.

To gain expertise on this feature quickly, [complete a tutorial](#tutorial).

>[!NOTE]
>For additional CDN traffic configuration options—such as editing requests/responses, declaring redirects, and proxying to non-AEM origins—see the [Configuring Traffic at the CDN](/help/implementing/dispatcher/cdn-configuring-traffic.md) article.


## How this article is organized {#how-organized}

This article is organized into the following sections:

* **Traffic protection overview:** Learn how you are protected from malicious traffic.
* **Suggested process for configuring rules:** Read about a high-level methodology for protecting your website.
* **Setup:** Discover how to set up, configure, and deploy traffic filter rules, including the advanced WAF rules.
* **Rules syntax:** Read about how to declare traffic filter rules in the `cdn.yaml` configuration file. This includes both the traffic filter rules available to all Sites and Forms customers, and the subcategory of WAF rules for those who license that capability.
* **Rules examples:** To get started, see examples of declared rules.
* **Rate limit rules:** Learn how to use rate limiting rules to protect your site from high volume attacks.
* **Traffic Filter Rules Alerts:** Configure alerts to be notified when your rules are triggered.
* **Default Traffic Spike at Origin Alert:** Get notified when there is a surge of traffic at the origin suggestive of a DDoS attack.
* **CDN logs:** See what declared rules and WAF Flags match your traffic.
* **Dashboard Tooling:** Analyze your CDN logs to come up with new traffic filter rules.
* **Recommended Starter Rules:** A set of rules to get started with.
* **Tutorial:** Information about the feature, including how to use dashboard toolings to declare the appropriate rules.

## Traffic protection overview {#traffic-protection-overview}

In the current digital landscape, malicious traffic is an ever-present threat. Adobe recognizes the gravity of the risk and offers several approaches to protect customer applications and mitigate attacks when they occur.

At the edge, the Adobe Managed CDN absorbs DoS attacks at the network layer (layers 3 and 4), including flood and reflection/amplification attacks.

By default, Adobe takes measures to prevent performance degradation due to bursts of unexpectedly high traffic beyond a certain threshold. If there is a DoS attack that impacts site availability, Adobe's operations teams are alerted and take steps to mitigate.

Customers take proactive measures to mitigate application layer attacks (layer 7) by configuring rules at various layers of the content delivery flow.

For example, at the Apache layer, customers configure either the [Dispatcher module](https://experienceleague.adobe.com/en/docs/experience-manager-dispatcher/using/configuring/dispatcher-configuration#configuring-access-to-content-filter) or [ModSecurity](https://experienceleague.adobe.com/en/docs/experience-manager-learn/foundation/security/modsecurity-crs-dos-attack-protection) to limit access to certain content.

As this article describes, traffic filter rules deploy to the Adobe Managed CDN using Cloud Manager's [config pipelines](/help/operations/config-pipeline.md). Beyond *standard traffic filter rules* (IP, path, headers, rate limits), customers license *WAF rules*.

## Suggested process {#suggested-process}

The following is a high-level recommended end-to-end process for determining the right traffic filter rules:

1. Configure non-production and production config pipelines, as described in the [Setup](#setup) section.
1. Customers who have licensed the *WAF traffic filter rules* enable them in Cloud Manager.

    >[!IMPORTANT]
    >
    >Licensing WAF rules *does not* activate them. The feature stays inactive until **WAF-DDOS Protection** is checked on the **Security** tab in Cloud Manager. See [Create Production Programs](/help/implementing/cloud-manager/getting-access-to-aem-in-cloud/creating-production-programs.md) or [Edit Programs](/help/implementing/cloud-manager/getting-access-to-aem-in-cloud/editing-programs.md) to enable the feature.

1. Read and complete the tutorial to understand how to use traffic filter rules, including WAF rules if they've been licensed. The tutorial walks you through deploying rules to a dev environment, simulating malicious traffic, downloading the [CDN logs](#cdn-logs), and analyzing them in [dashboard tooling](#dashboard-tooling).
1. Copy the recommended starter rules to `cdn.yaml` and deploy the configuration to the production environment, with some of the rules in log mode.
1. After collecting some traffic, analyze the results using [dashboard tooling](#dashboard-tooling) to see if there were any matches. Look out for false positives, and make any necessary adjustments, ultimately enabling all the starter rules in block mode.
1. If necessary, add custom rules based on analysis of the CDN logs, first testing with simulated traffic on dev environments before deploying to stage and production environments in log mode, then block mode.
1. Monitor traffic on an ongoing basis, changing the rules as the threat landscape evolves.

## Setup {#setup}

1. Create a file `cdn.yaml` with a set of traffic filter rules, including WAF rules. For example:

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
             - reqProperty: tier
               matches: "author|publish"
             - reqProperty: path
               equals: '/block/me'
         action: block
   ```

    See [Using Config Pipelines](/help/operations/config-pipeline.md#common-syntax) for a description of the properties above the `data` node. The `kind` property value should be set to *CDN* and the version should be set to `1`.


1. If WAF rules are licensed, you *must* enable the feature in Cloud Manager. Licensing WAF rules does not activate them. The feature stays inactive until **WAF-DDOS Protection** is checked on the Security tab in Cloud Manager.

    Enable the feature for both the new and existing program scenarios as described in the following:

   1. To configure WAF on a new program, check the **WAF-DDOS Protection** check box on the **Security** tab when you [create a production program](/help/implementing/cloud-manager/getting-access-to-aem-in-cloud/creating-production-programs.md).

   1. To configure WAF on an existing program, [edit your program](/help/implementing/cloud-manager/getting-access-to-aem-in-cloud/editing-programs.md). On the **Security** tab, check the **WAF-DDOS Protection** option to enable the feature, or uncheck it to disable the feature. You can change this setting at any time.

      To confirm the feature is *active* after you enable it, inspect the [CDN logs ](#cdn-logs) once traffic is flowing to the site. Look for log entries that include a `rules` property containing a `waf` attribute. For example:
      
      `"rules": "*waf=*" `
      
      This attribute appears once WAF is active, even before any WAF rules are deployed.
  
1. Create a config pipeline in Cloud Manager, as described in the [config pipeline article](/help/operations/config-pipeline.md#managing-in-cloud-manager). The pipeline references a top level `config` folder with the `cdn.yaml` file placed somewhere below, see [Using Config Pipelines](/help/operations/config-pipeline.md#folder-structure).

## Traffic filter rules syntax {#rules-syntax}

To match patterns such as IP, user agent, headers, hostname, geo, or URL, you can configure *traffic filter rules*.

The general rule syntax—the `when` condition structure with its getters and predicates, shared by all CDN rule types—is described in [Rules Syntax](/help/implementing/dispatcher/cdn-configuring-traffic.md#configuration-syntax) in the *Configuring Traffic at the CDN* article. This section explains the parts specific to traffic filter rules: their actions, WAF flags, and rate limits.

Customers with an Extended Security or Extended Security for Healthcare license configure *WAF rules* that reference [WAF flags](#waf-flags-list).

Here's an example of a set of traffic filter rules, which also includes a WAF rule.

```
kind: "CDN"
version: "1"
data:
  trafficFilters:
    rules:
      - name: "path-rule"
        when:
          allOf:
            - { reqProperty: path, equals: /block-me }
            - { reqProperty: tier, equals: publish }
        action:
          type: block
      - name: "Enable-SQL-Injection-and-XSS-waf-rules-globally"
        when: { reqProperty: path, like: "*" }
        action:
          type: block
          wafFlags: [ SQLI, XSS]
```

The format of the traffic filter rules in the `cdn.yaml` file is described below. See some [other examples](#examples) in a later section, and a separate section on [Rate Limit Rules](#rate-limit-rules).


| **Property**   | **Most traffic filter rules**  | **WAF traffic filter rules**  | **Type**  | **Default value**  | **Description**  |
|---|---|---|---|---|---|
| name  | X  | X  | `string`  | -  | Rule name (64 chars long, can only contain alphanumerics and - )  |
| when  | X  | X  | `Condition`  | -  | The basic structure is:<br><br>`{ <getter>: <value>, <predicate>: <value> }`<br><br>See [Condition Structure](/help/implementing/dispatcher/cdn-configuring-traffic.md#condition-structure) in *Configuring Traffic at the CDN* for getters, predicates, and how to combine multiple conditions.  |
| action  | X  | X  | `Action` | log  | log, allow, block, or Action object. Default is log |
|  rateLimit | X  |   | `RateLimit`  | not defined  | Rate limiting configuration. Rate limiting is disabled if not defined.<br><br>There is a separate section further below describing the rateLimit syntax, along with examples.  |

### Action structure {#action-structure}

An `action` can either be a string specifying the action (allow, block or log), or an object composed of both the action type (allow, block or log) and options like wafFlags and/or status.

**Action Types**

Actions are prioritized according to their types in the following table, which is ordered to reflect the order actions are executed:

| **Name**  | **Allowed Properties**  | **Meaning**  |
|---|---|---|
|  **allow** | `wafFlags` (optional), `alert` (optional)  | if wafFlags is not present, stops further rule processing and proceeds to serving response. If wafFlags is present, it disables specified WAF protections and proceeds to further rule processing. <br>If alert is specified, an Actions Center notification is sent if the rule is triggered 10 times in a 5-minute window. Once an alert is triggered for a particular rule, it does not fire off again until the next day (UTC). |
|  **block** | `status, wafFlags` (optional and mutually exclusive), `alert` (optional)  | if wafFlags is not present, returns HTTP error bypassing all other properties, error code is defined by status property or defaults to 406. If wafFlags is present, it enables specified WAF protections and proceeds to further rule processing. <br>If alert is specified, an Actions Center notification is sent if the rule is triggered 10 times in a 5-minute window. Once an alert is triggered for a particular rule, it does not fire off again until the next day (UTC). |
| **log**  | `wafFlags` (optional), `alert` (optional)  | logs the fact that the rule was triggered, otherwise does not affect the processing. wafFlags has no effect. <br>If alert is specified, an Actions Center notification is sent if the rule is triggered 10 times in a 5-minute window. Once an alert is triggered for a particular rule, it does not fire off again until the next day (UTC). |

### WAF flags list {#waf-flags-list}

The `wafFlags` property, used in the licensable WAF traffic filter rules, references the following:

#### Malicious traffic

| **Flag ID**  | **Flag Name** | **Description**  |
|---|---|---|
| ATTACK | Attack | An aggregation of the following attack signals: `SQLI`, `XSS`, `USERAGENT`, `BACKDOOR`, `CMDEXE`, `CMDEXE-NO-BIN`, `TRAVERSAL`, and `LOG4J-JNDI`. A request is flagged if it matches any of these signals. See the [Recommended WAF rules section](#recommended-waf-starter-rules) for how this flag may be used effectively. |
| ATTACK-FROM-BAD-IP | Attack from bad IP | Similar to the ATTACK flag, but "logically AND-ed" with the `BAD-IP` flag so a request is flagged if it matched both ATTACK and BAD-IP. See the [Recommended WAF rules section](#recommended-waf-starter-rules) for how this flag may be used effectively. |
| SQLI  | SQL Injection  | SQL Injection is the attempt to gain access to an application or obtain privileged information by executing arbitrary database queries.  |
| BACKDOOR  |  Backdoor | A backdoor signal is a request which attempts to determine if a common backdoor file is present on the system.  |
| CMDEXE  | Command Execution  | Command Execution is the attempt to gain control or damage a target system through arbitrary system commands by means of user input.  |
| CMDEXE-NO-BIN  | Command Execution except on `/bin/`  | Provide same level of protection as `CMDEXE` while disabling false-positive on `/bin` due to AEM architecture.  |
| XSS  |  Cross Site Scripting | Cross-Site Scripting is the attempt to hijack a user's account or web-browsing session through malicious JavaScript code.  |
| TRAVERSAL  | Directory Traversal  | Directory Traversal is the attempt to navigate privileged folders throughout a system in hopes of obtaining sensitive information.  |
| USERAGENT  |  Attack tooling |  Attack Tooling is the use of automated software to identify security vulnerabilities or to attempt to exploit a discovered vulnerability. |
| LOG4J-JNDI  | Log4J JNDI  |  Log4J JNDI attacks attempt to exploit the [Log4Shell vulnerability](https://en.wikipedia.org/wiki/Log4Shell) present in Log4J versions earlier than 2.16.0 |
| CVE | CVE | Flag to identify CVE (Common Vulnerabilities and Exposures). Is always combined with a flag `CVE-<CVE Number>`. Contact Adobe to learn more about which CVEs that Adobe protects you from.|

#### Suspicious traffic

| **Flag ID**  | **Flag Name** | **Description**  |
|---|---|---|
| ABNORMALPATH  | Abnormal Path  | Abnormal Path indicates that the original path differs from the normalized path (for example, `/foo/./bar` is normalized to `/foo/bar`)  |
| BAD-IP | Bad IP | Identifies requests originating from IP addresses known to be malicious, either due to inclusion in the `SANS`, `TORNODE` or `SIGSCI-IP` datasets, or because the IP was flagged after prior malicious behavior was detected on the site. |
| BHH  | Bad Hop Headers | Bad Hop Headers indicate an HTTP smuggling attempt through either a malformed Transfer-Encoding (TE) or Content-Length (CL) header, or a well-formed TE and CL header  |
| CODEINJECTION | Code Injection | Code Injection is the attempt to gain control or damage a target system through arbitrary application code commands by user input. |
| COMPRESSED | Compression Detected    | The POST request body is compressed and cannot be inspected. For example, if a `Content-Encoding: gzip` request header is specified and the POST body is not plain text. |
| RESPONSESPLIT  | HTTP Response Splitting  | Identifies when CRLF characters are submitted as input to the application to inject headers into the HTTP response  |
| NOTUTF8  | Invalid Encoding  | Invalid Encoding can cause the server to translate malicious characters from a request into a response, causing either a denial of service or XSS  |
| MALFORMED-DATA  | Malformed Data in the request body  | A POST, PUT, or PATCH request body that is malformed according to the "Content-Type" request header. For example, if a "Content-Type: application/x-www-form-urlencoded" request header is specified and contains a POST body that is json. This is often a programming error, automated or malicious request. Requires agent 3.2 or higher.  |
| SANS  | Malicious IP Traffic  | [SANS Internet Storm Center](https://isc.sans.edu/) list of reported IP addresses that engaged in malicious activity.  |
| NO-CONTENT-TYPE  | Missing "Content-Type" request header  | A POST, PUT, or PATCH request that does not have a "Content-Type" request header. By default application servers should assume "Content-Type: text/plain; charset=us-ascii" in this case. Many automated and malicious requests may be missing "Content Type".  |
| NOUA  | No User Agent  | Indicates a request contained no "User-Agent" header or the header value was not set.  |
| NULLBYTE  | Null Byte | Null bytes do not normally appear in a request and indicate that the request is malformed and potentially malicious. |
| OOB-DOMAIN | Out-of-Band Domain    | Out-of-Band domains are generally used during penetration testing to identify vulnerabilities in which network access is allowed. |
| PRIVATEFILE  | Private files  | Private files are confidential in nature, such as an Apache `.htaccess` file, or a configuration file which could leak sensitive information  |
| SCANNER  |  Scanner | Identifies popular scanning services and tools  |

#### Miscellaneous traffic

| **Flag ID**  | **Flag Name** | **Description**  |
|---|---|---|
| DATACENTER  | Datacenter | Identifies the request as coming from a known hosting provider. This type of traffic is not commonly associated with a real end user. |
| DOUBLEENCODING  | Double Encoding  |  Double Encoding checks for the evasion technique of double encoding html characters |
| JSON-ERROR  | JSON Encoding Error  | A POST, PUT, or PATCH request body that is specified as containing JSON within the "Content-Type" request header but contains JSON parsing errors. This is often related to a programming error or an automated or malicious request.  |
| TORNODE  |  Tor Traffic | Tor is software that conceals a user's identity. A spike in Tor traffic can indicate an attacker trying to mask their location.  |
| XML-ERROR  | XML Encoding Error  | A POST, PUT, or PATCH request body that is specified as containing XML within the "Content-Type" request header but contains XML parsing errors. This is often related to a programming error or an automated or malicious request.  |

## Considerations {#considerations}

* When two conflicting rules are created, the allowed rules always take precedence over the block rules. For example, if you create a rule to block a specific path and a rule to allow one specific IP address, requests from that IP address on the blocked path are allowed.

* If a rule is matched and blocked, the CDN responds with a `406` return code.

* Access to Package Manager, and to changes to workflow models and launchers, is controlled by `globalSettings`, not by traffic filter rules. An `allow` rule does not restore it. See [Restricted access to Package Manager and workflow configuration at the CDN](/help/security/restricted-access-package-manager-workflow.md).

* The configuration files contain no secrets because they are readable by anyone who has access to the git repository.

* IP allowlists defined in Cloud Manager take precedence over Traffic Filters Rules.

* WAF rule matches only appear in CDN logs for CDN misses and passes, not hits.

## Rules examples {#examples}

Some rule examples follow. See the [rate limit section](#rate-limit-rules) further down for examples of rate limit rules.

**Example 1**

This rule blocks requests coming from **IP 192.168.1.1**:

```
kind: "CDN"
version: "1"
data:
  trafficFilters:
     rules:
       - name: "block-request-from-ip"
         when: { reqProperty: clientIp, equals: "192.168.1.1" }
         action:
           type: block
```

**Example 2**

This rule blocks requests to path `/helloworld` on publish with a User-Agent containing Chrome:

```
kind: "CDN"
version: "1"
data:
  trafficFilters:
    rules:
      - name: "block-request-from-chrome-on-path-helloworld-for-publish-tier"
        when:
          allOf:
          - { reqProperty: path, equals: /helloworld }
          - { reqProperty: tier, equals: publish }
          - { reqHeader: user-agent, matches: '.*Chrome.*'  }
        action:
          type: block
```

**Example 3**

This rule blocks requests on publish that contain the query parameter `foo`, but allows every request coming from IP 192.168.1.1:

```
kind: "CDN"
version: "1"
data:
  trafficFilters:
    rules:
      - name: "block-request-that-contains-query-parameter-foo"
        when:
          allOf:
            - { queryParam: url-param, equals: foo }
            - { reqProperty: tier, equals: publish }
        action:
          type: block
      - name: "allow-all-requests-from-ip"
        when: { reqProperty: clientIp, equals: 192.168.1.1 }
        action:
          type: allow
```

**Example 4**

This rule blocks requests to path `/block-me` on publish, and blocks every request that matches a `SQLI` or `XSS` pattern. This example includes a WAF traffic filter rule, which references the `SQLI` and `XSS` [WAF Flags](#waf-flags-list), and thus requires a separate license.

```
kind: "CDN"
version: "1"
data:
  trafficFilters:
    rules:
      - name: "path-rule"
        when:
          allOf:
            - { reqProperty: path, equals: /block-me }
            - { reqProperty: tier, equals: publish }
        action:
          type: block
      - name: "Enable-SQL-Injection-and-XSS-waf-rules-globally"
        when: { reqProperty: path, like: "*" }
        action:
          type: block
          wafFlags: [ SQLI, XSS]
```

**Example 5**

This rule blocks access to OFAC countries:

```
kind: "CDN"
version: "1"
data:
  trafficFilters:
    rules:
      - name: block-ofac-countries
        when:
          allOf:
            - reqProperty: tier
              matches: "author|publish"
            - reqProperty: clientCountry
              in:
                - SY
                - BY
                - MM
                - KP
                - IQ
                - CD
                - SD
                - IR
                - LR
                - ZW
                - CU
                - CI
        action: block
```

## Rate limit rules

Sometimes it is desirable to block traffic if it exceeds a certain rate of incoming requests, based on a specific condition. Setting a value for the `rateLimit` property limits the rate of those requests that match the rule condition.

Rate limit rules cannot reference WAF flags. They are available to all Sites and Forms customers.

Rate limits are calculated per CDN POP. As an example, assume that POPs in Montreal, Miami, and Dublin experience traffic rates of 80, 90, and 120 requests per second respectively. And, the rate limit rule is set to a limit of 100. In that case, only the traffic to Dublin is rate limited.

Rate limits are evaluated based on either traffic hitting the edge, traffic hitting the origin, or the number of errors.

### rateLimit structure {#ratelimit-structure}

| **Property**  | **Type**  | **Default**  | **MEANING**  |
|---|---|---|---|
|  limit |  integer from 10 to 10000     |  required |  Request rate (per CDN POP) in requests per second for which the rule is triggered. |
|  window | integer enum: 1, 10 or 60  | 10  | Sampling window in seconds for which request rate is calculated. The accuracy of counters depends on the size of the window (bigger window bigger accuracy). For example, one can expect 50% accuracy for the 1-second window and 90% accuracy for the 60-second window. |
|  penalty | integer from 60 to 3600  | 300 (5 minutes) | A period in seconds for which matching requests are blocked (rounded to the nearest minute).  |
|  count | all, fetches, errors | all | evaluate based on edge traffic (all), origin traffic (fetches), or the number of errors (errors). |
|  groupBy | array[Getter] | none | rate limiter counter is aggregated by a set of request properties (for example, clientIp).  |

### Examples {#ratelimiting-examples}

**Example 1**

This rule blocks a client for 5 minutes when it exceeds an average of 60 req/sec (per CDN POP) in the last 10 sec:

```
kind: "CDN"
version: "1"
data:
  trafficFilters:
    rules:
    - name: limit-requests-client-ip
      when:
        reqProperty: tier
        matches: "author|publish"
      rateLimit:
        limit: 60
        window: 10
        penalty: 300
        count: all
        groupBy:
          - reqProperty: clientIp
      action: block
```

**Example 2**

Block requests on path /critical/resource for 60 seconds when it exceeds an average of 100 requests to origin per second (per CDN POP) on a time window of ten seconds:

```
kind: "CDN"
version: "1"
data:
  trafficFilters:
    rules:
      - name: rate-limit-example
        when:
          allOf:
            - { reqProperty: path, equals: /critical/resource }
            - { reqProperty: tier, equals: publish }
        action:
          type: block
        rateLimit: { limit: 100, window: 10, penalty: 60, count: fetches }
```

For additional code snippets for advanced scenarios, see the [CDN Configuration Snippets for Common Scenarios](/help/implementing/dispatcher/cdn-configuration-snippets-common-scenarios.md) article.

## CVE rules {#cve-rules}

If WAF is licensed, Adobe automatically applies blocking rules to protect against many known CVEs (Common Vulnerabilities and Exposures) and new CVEs are added soon after being discovered. Customers do not configure CVE rules themselves.

If a traffic request matches a CVE, it appears in the corresponding CDN log entry.

Contact Adobe support if there are questions about a particular CVE or if there is a particular CVE rule that your organization wants to disable.

## Traffic filter rules alerts {#traffic-filter-rules-alerts}

A rule can be configured to send an Actions Center notification if it is triggered ten times within a 5-minute window. Such a rule alerts you when certain traffic patterns occur so that you can take any necessary measures. Once an alert is triggered for a particular rule, it does not trigger again until the next day (UTC).

Learn more about [Actions Center](/help/operations/actions-center.md), including how to set up the required Notification Profiles to receive emails.

![Actions Center Notification](/help/security/assets/traffic-filter-rules-actions-center-alert.png)


The alert property can be applied to the action node for all action types (allow, block, log).

```
kind: "CDN"
version: "1"
data:
  trafficFilters:
    rules:
      - name: "path-rule"
        when:
          allOf:
            - { reqProperty: path, equals: /block-me }
            - { reqProperty: tier, equals: publish }
        action:
          type: block
          alert: true
```

## Default traffic spike at origin alert {#traffic-spike-at-origin-alert}

An [Actions Center](/help/operations/actions-center.md) email notification alerts you when high traffic from the same IP address hits the origin, suggesting a DDoS attack.

If this threshold is met, Adobe blocks traffic from that IP address; take additional measures to protect your origin, such as configuring rate limit traffic filter rules. See the [Blocking DoS and DDoS attacks using traffic rules tutorial](#tutorial-blocking-DDoS-with-rules) for a guided walkthrough.

The system enables this alert by default, but you can disable it using the *defaultTrafficAlerts* property, set to false. Once the alert is triggered, it does not trigger again until the next day (UTC).

   ```
   kind: "CDN"
   version: "1"
   data:
     trafficFilters:
      defaultTrafficAlerts: false
   ```

## CDN logs {#cdn-logs}

AEM as a Cloud Service provides access to CDN logs, which are useful for use cases including cache hit ratio optimization, and configuring traffic filter rules. CDN logs appear in the Cloud Manager **Download Logs** dialog, when selecting the Author or Publish service.

CDN logs are delayed up to five minutes.

The `rules` property describes what traffic filter rules are matched, and has the following pattern:

```
"rules": "match=<matching-customer-named-rules-that-are-matched>,waf=<matching-WAF-rules>,action=<action_type>"
```

For example:

```
"rules": "match=Block-Traffic-under-private-folder,Enable-SQL-injection-everywhere,waf="SQLI,SANS",action=block"
```

The rules behave in the following manner:

* The customer-declared rule name of any matching rules is listed in the `match` attribute.
* The `action` attribute determines whether the rules block, allow, or log.
* If the WAF is licensed and enabled, the `waf` attribute lists any WAF flags (for example, SQLI) that were detected. This behavior is true regardless of whether the WAF flags were listed in any rules. This logging is to provide insight into potential new rules to declare.
* If no customer-declared rules match and no waf rules match, the `rules` property is blank.

As noted earlier, WAF rule matches only appear in CDN logs for CDN misses and passes, not hits.

The example below shows a sample `cdn.yaml` and two CDN log entries:


```
kind: "CDN"
version: "1"
data:
  trafficFilters:
    rules:
      - name: "path-rule"
        when: { reqProperty: path, equals: /block-me }
        action: block
      - name: "Enable-SQL-Injection-and-XSS-waf-rules-globally"
        when: { reqProperty: path, like: "*" }
        action:
          type: block
          wafFlags: [ SQLI, XSS ]
```

```
{
"timestamp": "2023-05-26T09:20:01+0000",
"ttfb": 19,
"cli_ip": "147.160.230.112",
"cli_country": "CH",
"rid": "974e67f6",
"req_ua": "Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/605.1.15 (KHTML, like Gecko) Version/14.0.3 Safari/605.1.15",
"host": "example.com",
"url": "/block-me",
"method": "GET",
"res_ctype": "",
"cache": "PASS",
"status": 406,
"res_age": 0,
"pop": "PAR",
"rules": "match=path-rule,action=blocked"
}
```

```

{
"timestamp": "2023-05-26T09:20:01+0000",
"ttfb": 19,
"cli_ip": "147.160.230.112",
"cli_country": "CH",
"req_ua": "Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/605.1.15 (KHTML, like Gecko) Version/14.0.3 Safari/605.1.15",
"rid": "974e67f6",
"host": "example.com",
"url": "/?sqli=%27%29%20UNION%20ALL%20SELECT%20NULL%2CNULL%2CNULL%2CNULL%2CNULL%2CNULL%2CNULL%2CNULL%2CNULL%2CNULL--%20fAPK",
"method": "GET",
"res_ctype": "image/png",
"cache": "PASS",
"status": 406,
"res_age": 0,
"pop": "PAR",
"rules": "match=Enable-SQL-Injection-and-XSS-waf-rules-globally,waf=SQLI,action=blocked"
}
```

### Log format {#cdn-log-format}

Below is a list of the field names used in CDN logs, along with a brief description.

 | **Field Name**  | **Description**  |
 |---|---|
 | *timestamp*  | The time the request started, after TLS termination.  |
 | *ttfb*  | Abbreviation for *Time To First Byte*. The time interval between the request started up to the point before the response body started being streamed. |
 | *cli_ip*  |  The client IP address. |
 | *cli_country* | Two-letter [ISO 3166-1](https://en.wikipedia.org/wiki/ISO_3166-1) alpha-2 country code for the client country. |
 | *rid* |  The value of the `X-Request-ID` request header. If the client or an upstream CDN sends a valid `X-Request-ID` header, that value is kept. Otherwise, a unique ID is generated. Because a client can reuse the same value across requests, *rid* is not guaranteed to be unique per request. |
 | *req_ua* |  The user agent responsible for making a given HTTP request. |
 | *host*  | The authority that the request is intended for.   |
 | *url*  | The full path, including query parameters.  |
 | *method*  |  HTTP method sent by the client, such as "GET" or "POST". |
 | *res_ctype*  | The Content-Type used to indicate the original media type of the resource.  |
 | *cache*  |  State of the cache. Possible values are HIT, MISS, or PASS |
 | *status*  | The HTTP status code as an integer value.  |
 | *res_age*  | The amount of time (in seconds) a response has been cached (in all nodes).  |
 | *pop*  | Datacenter of the CDN cache server.  |
 | *rules*  | The name of any matching rules.<br><br>Also indicates if the match resulted in a block. <br><br>For example, "`match=Enable-SQL-Injection-and-XSS-waf-rules-globally,waf=SQLI,action=blocked`"<br><br>Empty if no rules matched.  |

## Dashboard tooling {#dashboard-tooling}

Adobe provides a mechanism to download dashboard tooling onto your computer to ingest CDN logs downloaded via Cloud Manager. To analyze your traffic and help determine the appropriate traffic filter rules to declare, including WAF rules, use this tooling.

Dashboard tooling can be cloned directly from the [AEMCS-CDN-Log-Analysis-Tooling](https://github.com/adobe/AEMCS-CDN-Log-Analysis-Tooling) GitHub repository.

[A tutorial](#tutorial) is available for concrete instructions on how to use the dashboard tooling.

## Recommended starter rules {#recommended-starter-rules}

Adobe suggests starting with the traffic filter rules below and then refining over time. *Standard rules* are available with a Sites or Forms license, while *WAF rules* require an Extended Security (formerly named WAF-DDoS Protection) or Extended Security for Healthcare (formerly named Enhanced Security) license.

### Recommended standard rules {#recommended-nonwaf-starter-rules}

Start with these rules:

1. rate limit (Log Mode):
   * log when traffic from a given IP exceeds a rate limit. Change to block mode after validating that no alerts are received; if alerts were received, it indicates that the limit value was too low.
2. specific countries (Block Mode):
   * block traffic from certain countries (modify the country codes based on your business requirements)

```
kind: "CDN"
version: "1"
data:
  trafficFilters:
    rules:
    #  Block client for 5m when it exceeds an average of 100 req/sec to origin on a time window of 10sec
    - name: limit-origin-requests-client-ip
      when:
        reqProperty: tier
        equals: 'publish'
      rateLimit:
        limit: 100
        window: 10
        count: fetches
        penalty: 300
        groupBy:
          - reqProperty: clientIp
      action: log
    #  Block client for 5m when it exceeds an average of 500 req/sec on a time window of 10sec
    - name: limit-requests-client-ip
      when:
        reqProperty: tier
        equals: 'publish'
      rateLimit:
        limit: 500
        window: 10
        count: all
        penalty: 300
        groupBy:
          - reqProperty: clientIp
      action: log
      alert: true
    # Block requests coming from OFAC countries
    - name: ofac-countries
      when:
        allOf:
          - { reqProperty: tier, in: ["author", "publish"] }
          - reqProperty: clientCountry
            in:
              - SY
              - BY
              - MM
              - KP
              - IQ
              - CD
              - SD
              - IR
              - LR
              - ZW
              - CU
              - CI
      action: block

```

### Recommended WAF rules {#recommended-waf-starter-rules}

Add the following rules to your existing configuration:

1. ATTACK-FROM-BAD-IP Flag (Block Mode):
   * Immediately block traffic that both matches suspicious patterns (including several in the [WAF flags list](#waf-flags-list)) and originates from IP addresses known to be malicious.
   * The ATTACK-FROM-BAD-IP flag satisfies both conditions (pattern match and known malicious IP), minimizing the risk of false positives. Thus, you can apply this rule in blocking mode safely and immediately.
2. ATTACK Flag (Log Mode):
   * Initially log (rather than block) traffic that matches suspicious patterns but does not originate from known malicious IP addresses. This cautious approach of logging rather than blocking helps avoid inadvertently blocking legitimate traffic (false positives).
   * To verify that legitimate requests are not being flagged incorrectly, analyze CDN logs after deploying this rule. Once you are confident that no legitimate traffic is impacted, switch to block mode.

>[!NOTE]
>
> Experience indicates that false positives associated with the ATTACK flag are rare. Therefore, a practical strategy is to block all suspicious traffic immediately and use CDN log analysis to identify and introduce allow rules for legitimate traffic. Each organization evaluates its own tolerance for risk, weighing the benefits of greater protection against the risk of inadvertently blocking legitimate requests.

```
    # blocks likely attack traffic, which also comes from suspected IPs
    - name: attacks-from-bad-ips-globally
      when:
        reqProperty: tier
        in: ["author", "publish"]
      action:
        type: block
        wafFlags:
          - ATTACK-FROM-BAD-IP
    # log likely attack traffic, and later switch to block mode if false positives aren't observed
    - name: attacks-from-any-ips-globally
      when:
        reqProperty: tier
        in: ["author", "publish"]
      action:
        type: log
        wafFlags:
          - ATTACK
```

### Legacy recommended WAF rules {#previous-waf-starter-rules}

Prior to July 2025, Adobe recommended the WAF rules listed below, which are still valid and effective in defending against malicious traffic. See the tutorial for considerations around migrating to the new recommended rules.

+++ Expand to see the legacy recommended WAF rules.

```
    # Enable recommended WAF protections (only works if WAF is licensed enabled for your environment)
    - name: block-waf-flags-globally
      when:
        reqProperty: tier
        in: ["author", "publish"]
      action:
        type: log
        wafFlags:
          - TRAVERSAL
          - CMDEXE-NO-BIN
          - XSS
          - LOG4J-JNDI
          - BACKDOOR
          - USERAGENT
          - SQLI
          - SANS
          - TORNODE
          - NOUA
          - SCANNER
          - PRIVATEFILE
          - NULLBYTE
```

+++

## Tutorial {#tutorial}

To gain practical knowledge and experience around traffic filter rules, including WAF rules, work through [a series of tutorials](https://experienceleague.adobe.com/en/docs/experience-manager-learn/cloud-service/security/traffic-filter-and-waf-rules/overview).

The tutorials include:

* An overview of standard and WAF traffic filter rules.
* To block attacks, including Denial of Service (DoS), configure the recommended standard and WAF traffic filter rules.
* Deploying rules using the Cloud Manager config pipeline.
* Testing your rules using tools to simulate malicious traffic.
* Analyzing results using the Log Analysis Tooling.
* Best practices.
