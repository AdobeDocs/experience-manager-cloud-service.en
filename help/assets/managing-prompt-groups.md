---
title: How to manage prompt groups and access permissions in AEM.
description: Learn how to manage prompt groups and access permissions in AEM.
badgeSaas: label="AEM Assets" type="Positive" tooltip="Applies to AEM Assets)."
exl-id: 7c5e1212-054f-46ca-9982-30e40b0482e1
feature: Smart Tags
role: User, Admin, Developer
product_v2:
  - id: fd1f54a9-f50c-467d-8956-cebbaf4f3eb8
    internal-label: Experience Manager
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
---
# Manage prompt groups and access permissions in AEM {#manage-prompt-access}

## Overview {#overview}

Adobe Experience Manager (AEM) provides a flexible, permission-based approach to organizing and managing prompts through prompt groups and Access Control Entries (ACEs). Prompt groups allow administrators to organize related prompts into logical collections, while ACEs control which users or user groups can access and manage those prompts.

A default prompt group is always available, allowing administrators to create and manage prompts without explicitly organizing them into separate groups. Additional prompt groups can be created automatically by configuring an ACE on the path `/var/dam/brand-aware-metadata` and specifying the desired group name using the `autogen:promptGroup` restriction.

ACEs can be assigned to individual users or Adobe Admin Console user groups. AEM native user groups and nested user groups are currently not supported because prompts are managed by a service outside AEM that cannot resolve these group relationships. A single ACE can also grant access to multiple prompt groups, simplifying permission management when the same users require access to several collections of prompts.

In addition to prompt group ACEs, users must have the appropriate AEM repository permissions to perform prompt-related operations. Access to metadata schemas is required to view and edit prompts, while additional permissions for processing profiles are required to assign prompts to processing profiles or remove those assignments.


## Prompt group {#prompt-group}

A prompt group is a logical collection of prompts within the AEM. Prompt groups provide a way to organize related prompts and define access permissions for the same. For example, an organization might create separate prompt groups for different teams or use cases.

| Prompt group | Description |
| --- | --- |
| Content creation prompts | Prompts used for content generation workflows. |
| Marketing prompts | Prompts used by the marketing teams. |
| Product description prompts | Prompts used for generating product descriptions. |

Access to a prompt group is managed through ACEs that associate user groups with specific permissions.

## Default prompt group and default permissions {#default-prompt-group-and-default-permissions}

### default prompt group {#default-prompt-group}

A **default** prompt group is automatically available in AEM, allowing administrators to create and manage prompts without explicitly creating a prompt group. When an administrator creates a prompt for the first time, the **default** prompt group is available as the default option. If there is no need to organize prompts into separate groups, administrators can continue using the **default** prompt group, where all newly created prompts are stored by default. Creating additional prompt groups is optional and is only necessary when administrators want to organize prompts into logical collections or manage them separately.

### Default permissions and minimum access requirements {#default-permissions}

By default, AEM administrators have full access to all prompts and prompt groups, including read, write, delete, and other prompt management operations. Administrators do not need any additional ACEs to perform these operations.

If the requirement is to allow only administrators to manage prompts, and there is no need to organize prompts into separate prompt groups or grant access to other users, no additional configuration is required. Administrators can use the **default** prompt group to create, manage, and delete prompts without explicitly configuring ACEs.

### Minimum permissions for non-administrator users {#minimum-permissions-for-non-administrator-users}

Unlike administrators, non-administrator users must be explicitly granted access to use the prompts functionality. At a minimum, every non-administrator user who needs access to prompts must have read permission on the **default** prompt group. This is the baseline permission required to access the prompts functionality, even if the user also needs access to other prompt groups. Administrators can grant this permission by creating an ACE for the individual user or an Adobe Admin Console user group. Additional permissions can then be granted based on the operations the user needs to perform, such as creating, editing, or deleting prompts within specific prompt groups.

## Creating a new prompt group {#creating-a-new-prompt-group}

A new prompt group is created automatically when an ACE is configured with the appropriate restriction. Follow these steps to create a new prompt group:

1. In [!DNL Assets], switch to **[!UICONTROL Admin view]** and navigate to **[!UICONTROL Tools]** > **[!UICONTROL Security]** > **[!UICONTROL Permissions]**.
![Prompt-group](assets/prompt.png)
1. Select the user or the user group from the drop-down that needs access and click **[!UICONTROL Add ACE]**.
![Add ACE](assets/add.png)
1. Add a new ACE for the path `/var/dam/brand-aware-metadata`. Select `jcr:read`, `rep:write`, or  `jcr:all` to add the privileges and set the `autogen:promptGroup` restriction from **[!UICONTROL Restrictions]**.
1. Click **[!UICONTROL Add]**.
![Adding ACE](assets/adding.png)

   The following privileges are mapped to the prompt group permissions.

   | Privileges on ACE | Type of access |
   | --- | --- |
   | `jcr:all` | All privileges, including read, write, and delete. |
   | `jcr:read` | Read access to the prompts. |
   | `rep:write` | Write and delete access to the prompts. |

## Supported users and user groups for Access Control Entries (ACEs) {#supported-users-and-user-groups}

ACEs can be assigned to either individual users or user groups to manage access to the prompt groups. However, when assigning an ACE to a user group, the group must be created and managed through the Adobe Admin Console.

AEM native user groups are not supported for prompt group access control. This is because prompts are managed by a service that operates outside the AEM environment, and AEM native user groups cannot be resolved or accessed by external services. Therefore, only Adobe Admin Console user groups can be used when configuring group-based ACEs.

### Limitations of nested group {#limitations-of-nested-group}

Currently, nested user groups are not supported for prompt group access control. This means that permissions cannot be assigned or inherited through nested group relationships, even when the groups originate from Adobe Admin Console.

To ensure that permissions are evaluated correctly, administrators must assign ACEs directly to individual users or Adobe Admin Console user groups, without relying on the nested group memberships.

The support for nested user groups is planned for a future release.

## Additional permissions required for managing prompts {#additional-permissions}

In addition to the ACEs configured for prompt groups, users must have the appropriate AEM repository permissions to perform certain prompt-related operations. These permissions control access to supporting AEM resources, such as metadata schemas and processing profiles.

Depending on the operations a user needs to perform, administrators must grant the following permissions.

### Permissions for metadata schemas {#permissions-for-metadata-schemas}

To  edit prompts, users must have the appropriate permissions to access metadata schemas in AEM. 

Administrators must ensure that users have the required access to the metadata schema resource path. Without these permissions, users may be unable to read or modify prompts, even if they have been granted access through a prompt group ACE.

* The resource path is `/conf/global/settings/dam/adminui-extension/metadataschema`.
* The required permissions are `jcr:read` and `jcr:readAccessControl`.

### Permissions for processing profiles {#permissions-for-processing-profiles}

To assign prompts to a processing profile or remove prompts from an existing processing profile, users must have additional permissions to access and manage processing profiles in AEM.

These permissions are required in addition to the metadata schema permissions and the ACEs configured for prompt groups.

* The resource path is `/conf/global/settings/dam/processing`.
* The required permissions are `jcr:read` and `rep:write`.

## Assigning access to multiple prompt groups using a single ACE {#assigning-access-to-multiple-prompt-groups}

A single ACE can be used to grant a user or an Adobe Admin Console user group access to multiple prompt groups. This simplifies permission management when the same set of users requires access to several prompt groups. Instead of creating separate ACEs for each prompt group, administrators can configure a single ACE and specify multiple prompt group names using the `autogen:promptGroup` restriction. This allows the selected user or user group to access multiple prompt groups through a single ACE, reducing configuration overhead and simplifying access management.

![Assigning Access to Multiple Prompt Groups](assets/autogen.png)

**See also**

* [Translate Assets](/help/assets/translate-assets.md)
* [Assets HTTP API](/help/assets/mac-api-assets.md)
* [Assets supported file formats](/help/assets/file-format-support.md)
* [Search assets](/help/assets/search-assets.md)
* [Connected assets](/help/assets/use-assets-across-connected-assets-instances.md)
* [Asset reports](/help/assets/asset-reports.md)
* [Metadata schemas](/help/assets/metadata-schemas.md)
* [Download assets](/help/assets/download-assets-from-aem.md)
* [Manage metadata](/help/assets/manage-metadata.md)
* [Manage Dynamic Media templates](/help/assets/dynamic-media/manage-dynamic-media-templates.md)
* [Manage reports in Assets view](/help/assets/manage-reports-assets-view.md)
* [Search facets](/help/assets/search-facets.md)
* [Manage collections](/help/assets/manage-collections.md)
* [Bulk metadata import](/help/assets/metadata-import-export.md)
* [Publish Assets to AEM and Dynamic Media](/help/assets/publish-assets-to-aem-and-dm.md)