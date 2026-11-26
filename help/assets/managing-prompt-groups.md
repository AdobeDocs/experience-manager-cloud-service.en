---
title: How to manage prompt groups and access permissions in AEM?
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
# Manage prompt groups and access permissions for BAM {#manage-bam-prompt-access}

Brand Aware Metadata (BAM) prompt groups let administrators organize related prompts and control who can access or manage them. Prompt groups organize related prompts, while ACEs control which users or user groups can access and manage them. For more details on how to create prompts and generate asset metadata, see [Generate Brand-Aware Metadata](brand-aware-metadata.md).

Access Control Entries (ACEs) associate users or supported user groups with prompt-group privileges. Supporting AEM repository permissions are also required for operations that use metadata schemas or processing profiles. Granting prompt-group access alone does not provide all the permissions required for those workflows. For more information on how to configure BAM and generate metadata, see [Brand-Aware Metadata best practices](brand-aware-metadata-best-practices.md).

## Before you begin {#before-you-begin}

Ensure you have:
* Access to an AEM Assets as a Cloud Service with BAM enabled.
* Access Control Entries (ACEs) and the appropriate AEM repository permissions to perform prompt-related operations.

## Prompt groups and default permissions {#prompt-groups-default-access}

A prompt group is a logical collection of prompts within Adobe Experience Manager (AEM). Prompt groups provide a way to organize related prompts and define access permissions for the same. For example, you can create separate prompt groups for different use cases and purposes.

The default prompt group is automatically available in AEM. Administrators can use it without creating additional groups or configuring additional prompt-group ACEs. Creating additional prompt groups is optional and is necessary when administrators want to organize prompts into logical collections or manage them separately. By default, administrators have full access to all prompts and prompt groups, including read, write, delete, and other prompt management operations.

Non-administrators who need access to prompts must have the read permission on the default prompt group. Administrators can grant read permissions by creating an ACE for a user or an Adobe Admin Console user group. Depending on the required level of access, they can also assign permissions to create, edit, or delete prompts in specific prompt groups.

The following privileges are mapped to prompt group permissions.

<table>
    <tbody>
    <tr>
    <td><strong>Privileges on ACE</strong></td>
    <td><strong>Type of access</strong></td>
    </tr>
    <tr>
    <td>jcr:all</td>
    <td>All privileges, including read, write, and delete.</td>
    </tr>
    <tr>
    <td>jcr:read</td>
    <td> Read access to prompts.</td>
    </tr>
    <tr>
    <td>rep:write</td>
    <td> Write and delete access to prompts.<br /> </td>
    </tr>
    </tbody>
   </table>

## Grant access to a prompt group {#grant-prompt-group-access}

You can configure the prompt-group Access Control Entries (ACEs) at `/var/dam/brand-aware-metadata`. A single Access Control Entry (ACE) can be used to grant a user or an Adobe Admin Console user group access to multiple prompt groups. Administrators can configure a single ACE and specify multiple prompt groups using the `autogen:promptGroup` restriction.

1. In AEM, navigate to **[!UICONTROL Tools]** > **[!UICONTROL Security]** > **[!UICONTROL Permissions]**.
![Prompt-group](assets/prompt.png)
1. Select the user or the user group that needs access and click **[!UICONTROL Add ACE]**.
![Add ACE](assets/add.png)
1. Add a new ACE for the path `/var/dam/brand-aware-metadata`. Select `jcr:read` and `rep:write` to add the privileges and set the `autogen:promptGroup` restriction from **[!UICONTROL Restrictions]** to default.
1. Click **[!UICONTROL Add]**.
![Adding ACE](assets/adding.png)

Once the ACE is added, AEM automatically creates a prompt group with the specified name. This eliminates the need to create prompt groups separately, as their creation is driven by the access control configuration.

Access Control Entries (ACEs) can be assigned to either user or user groups to manage access to prompt groups. However, when assigning an ACE to a user group, the group must be created and managed through the Adobe Admin console.

>[!NOTE]
>
>AEM-native user groups are not supported for prompt group access control. This is because prompts are managed by a service that operates outside the AEM environment, and AEM-native user groups cannot be resolved or accessed by external services.

## Additional repository permissions for managing prompts {#additional-repository-permissions}

In addition to the Access Control Entries (ACEs) configured for prompt groups, you must have the appropriate AEM repository permissions to perform certain prompt-related operations. These permissions control access to supporting the AEM resources, such as metadata schemas and processing profiles.

Depending on the operations you need to perform, administrators must grant the following permissions for metadata schemas and processing profiles.

### Permissions for Metadata Schemas {#permissions-for-metadata-schemas}

To edit prompts, you must have the appropriate permissions to access metadata schemas in AEM. Administrators must ensure that you have the required access to the metadata schema resource path. Without these permissions, you may be unable to read or modify prompts, even if you have been granted access through a prompt group ACE. The ACE path is `/conf/global/settings/dam/adminui-extension/metadataschema` and the required permissions are `jcr:read` and `jcr:readAccessControl`. 

### Permissions for processing profiles {#permissions-for-processing-profiles}

To assign prompts to a processing profile or remove prompts from an existing processing profile, you must have additional permissions to access and manage processing profiles in AEM. These permissions are required in addition to the metadata schema permissions and the ACEs configured for prompt groups. The ACE path is `/conf/global/settings/dam/processing` and the required permissions are `jcr:read` and `rep:write`.

## Limitations of nested user groups {#limitations-of-nested-user-groups}

Nested user groups are not supported for prompt group access control. Permissions cannot be assigned or inherited through nested group relationships, even when the groups originate from the Adobe Admin console. To ensure that permissions are evaluated correctly, administrators must assign ACEs directly to individual users or Adobe Admin Console user groups, without relying on nested group memberships.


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