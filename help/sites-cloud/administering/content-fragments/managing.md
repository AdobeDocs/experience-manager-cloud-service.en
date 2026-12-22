---
title: Managing Content Fragments
description: Learn how to manage your AEM Content Fragments from the console and editor, to create content as the basis of your headless content, or for page authoring.
feature: Content Fragments
role: User, Developer
badgeSaas: label="AEM Sites" type="Positive" tooltip="Applies to AEM Sites)."
exl-id: bcaa9f06-b15d-4790-bc4c-65db6a2d5e56
solution: Experience Manager Sites
product_v2:
  - id: c45915cf-e157-4af7-a80d-97b905bcb3a5
    internal-label: Experience Manager Sites
feature_v2:
  - id: a642c50e-80eb-4fc1-a5d2-f3762d1f841d
    internal-label: Administration
subfeature_v2:
  - id: e9db7c79-8f65-4281-a439-c9049296d903
    internal-label: Content Fragments
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
---
# Managing Content Fragments {#managing-content-fragments}

Learn how to manage your **Content Fragments** in Adobe Experience Manager (AEM) as a Cloud Service, from the dedicated [Content Fragments console](#content-fragments-console), and [Content Fragment editor](/help/sites-cloud/administering/content-fragments/authoring.md#content-fragment-editor). These Content Fragments can be used as the basis of your headless content, or for page authoring.

>[!NOTE]
>
>This page covers the section of the console that (only) displays Content Fragments. For other panels see:
>
>* [Managing Content Fragment Models](/help/sites-cloud/administering/content-fragments/managing-content-fragment-models.md) 
>* [Viewing and Managing Assets in the Content Fragments Console](/help/sites-cloud/administering/content-fragments/assets-content-fragments-console.md)
>* [Launches for Content Fragments](/help/sites-cloud/administering/content-fragments/launches-for-content-fragments.md)

After defining your [Content Fragment Models](#creating-a-content-model) you can use these to:

* [Create your Content Fragments](#creating-a-content-fragment). 
* Then open the [Content Fragment Editor](#opening-the-fragment-editor) to [author your content and manage your Variations](#editing-the-content-of-your-fragment).
* [Manage Tags](#view-and-manage-tags)
* [View, and edit, the Properties and Metadata](#manage-properties-and-metadata)
* [View the Structure Tree](/help/sites-cloud/administering/content-fragments/authoring.md#structure-tree)

>[!NOTE]
>
>Content fragments can be used:
>
>* for [Headless Content Delivery using Content Fragments with GraphQL](/help/sites-cloud/administering/content-fragments/content-delivery-with-graphql.md),
>* when authoring pages; see [Page Authoring with Content Fragments](/help/sites-cloud/authoring/fragments/content-fragments.md).

>[!NOTE]
>
>Content Fragments are stored as **Assets**. They are primarily managed from the **Content Fragments** console, but can also be managed from the [Assets](/help/assets/content-fragments/content-fragments-managing.md) console.

## Basic Structure and Handling of Content Fragments in the Console {#basic-structure-handling-content-fragments-console}

You can use the far left panel of the [Content Fragments console](/help/sites-cloud/administering/content-fragments/overview.md#content-fragments-console) to select  **Content Fragments** as the resource type to view, browse and manage:

![Content Fragments console - navigation](/help/sites-cloud/administering/content-fragments/assets/cf-console-fragments-navigation.png)

Selecting **Content Fragments** opens the console in a new tab. 

![Content Fragments console - Overview](/help/sites-cloud/administering/content-fragments/assets/cf-managing-console-overview.png)

Here you can see that there are three main areas:

* The top toolbar
  * Provides standard AEM functionality
  * Also shows your IMS organization
  * Provides various [actions](#actions-unselected)
* The left panel
  * Here you can compress, or expand, links to the panels
  * Here you can hide, or reveal, the folder tree
  * You can select a specific branch of the tree
  * You can take [actions on a folder](#folder-actions)
  * This can be resized to show nested folders
  * As well as Content Fragments, you can:
    * View [Content Fragment Models](/help/sites-cloud/administering/content-fragments/managing-content-fragment-models.md) or [Assets](/help/sites-cloud/administering/content-fragments/assets-content-fragments-console.md); you can also compress, or expand, links to the panels
    * Create, and manage, [Launches for Content Fragments](/help/sites-cloud/administering/content-fragments/launches-for-content-fragments.md)
* The main/right panel - from here you can:
  * See the list of all Content Fragments in the selected branch of the tree:
    * Content Fragments from the selected folder, and all child folders will be shown:
      * The location is indicated by the breadcrumbs; these can also be used to change the location:
    * [Information is shown about each fragments](#information-content-fragments)
      * [You can select which columns to show](#select-columns-console)
    * [Various fields of information](#information-content-fragments) about a Content Fragment provide links; depending on the field, these can:
      * Open the appropriate fragment in the editor
      * Show information about references
      * Show information about language versions of the fragment
      * Show the **Properties** and **Metadata**
    * [Certain other fields of information](#information-content-fragments) about a Content Fragment can be used for [Fast Filtering](#fast-filtering):
      * Select a value in the column and it is immediately applied as a filter
      * Fast filtering is supported for the **Model**, **Status**, **Modified By**, **Tags** and **Published By** columns.
    * By using mouse-over on the column headers a drop-down action selector, and width sliders, will be shown. These allow you to:
      * Sort - select the appropriate action for either ascending or descending
        This will sort the entire table according to that column. Sorting is only available on appropriate columns.
      * Resize the column - using either the action, or width sliders
    * Select one, or more, fragments for further [action](#actions-selected-content-fragment)
  * Use the [Search](#searching-fragments) box
  * Open the [Filter panel](#filtering-fragments)
  * A selection of [keyboard shortcuts](/help/sites-cloud/administering/content-fragments/keyboard-shortcuts.md) are available for use in this console

## The Information provided about your Content Fragments {#information-content-fragments}

The main/right panel (table view) of the console provides a range of information about your Content Fragments. Some items also provide direct links to further actions and/or information:

* **Title**
  * A padlock icon indicates that the fragment is [checked out](#check-out-and-check-in) and locked by one user; selecting the padlock icon shows details of the account that has checked out the fragment.
  * The information (i) icon provides quick access to additional, fragment specific, information and configuration options in the right panel. 
* **Name**
  * Provides a link to open the fragment in the editor.
* **Model**
  * Information only.
  * Can be used for [Fast Filtering](#fast-filtering).
* **Folder**
  * Provides a link to open the folder in the console.
    Hovering over the folder name will show the JCR path.
* **Status**
  * Information only.
  * Can be used for [Fast Filtering](#fast-filtering).
* **Preview**
  * Information only:
    * **In sync**: Content Fragment is in-sync on the **Author** and **Preview** services.
    * **Out of sync**: Content Fragment is out-of-sync on the **Author** and **Preview** services. You need to **Publish** to **Preview** to ensure that the two instances return to being in-sync.
    * blank: The Content Fragment does not exist on the **Preview** service.
* **Modified**
  * Information only.
* **Modified By**
  * Information only.
  * Can be used for [Fast Filtering](#fast-filtering).
* **Tags**
  * Information only.
  * Shows all tags related to the Content Fragment; both Main and any variations.
  * Can be used for [Fast Filtering](#fast-filtering).
* **Published At**
  * Information only.
* **Published By**
  * Information only.
  * Can be used for [Fast Filtering](#fast-filtering).
* **Referenced By**: 
  * Visible in the right panel after selecting the  **i** icon in the **Title** field. 
  * Provides links showing all [parent references](#parent-references-fragment)  of that fragment; including referencing Content Fragments, Experience Fragments and pages. To open a specific reference, select the link.

    ![Content Fragments console - References dialog](/help/sites-cloud/administering/content-fragments/assets/cf-managing-console-references-dialog.png)

* **Language**: indicate any [Language](#language-copies-fragment) copies

  * Indicates the locale of the content fragment, together with the total number of local/[Language](#language-copies-fragment)  copies associated with the content fragment.

    ![Content Fragments console - Language indicator](/help/sites-cloud/administering/content-fragments/assets/cf-managing-console-language-indicator.png)

  * Select the count to open a dialog that displays all the language copies. To open a specific language copy, click the **Title** in the dialog.

    ![Content Fragments console - Language dialog](/help/sites-cloud/administering/content-fragments/assets/cf-managing-console-languages-dialog.png)

* **Workflows**

  * Information only

  * Select the icon for a specific fragment: 

    ![Content Fragments console - Workflows icon](/help/sites-cloud/administering/content-fragments/assets/cf-managing-console-workflows-icon.png)

    To open a dialog with detailed information about workflows (past and current) for the fragment.:

    ![Content Fragments console - Workflows dialog](/help/sites-cloud/administering/content-fragments/assets/cf-managing-console-workflows-dialog.png)

* **[Properties](#manage-properties-and-metadata)** and **[Metadata](#manage-properties-and-metadata)**


## Actions {#actions}

Within the console there is a range of actions that you can use, either directly, or after selecting a specific fragment:

* Various actions are directly [available from the console](#actions-unselected)
* You can [select one, or more, Content Fragments to show appropriate actions](#actions-selected-content-fragment)
* In the left panel you can also trigger [actions on folders](#folder-actions)

### Actions (unselected) {#actions-unselected}

Certain actions are available from the console - without selecting a specific Content Fragment:

* **[Create](#creating-a-content-fragment)** a new Content Fragment
* [Filter](#filtering-fragments) the Content Fragments according to a selection of predicates, and save the filter for future use
* [Search](#searching-fragments) the Content Fragments 
* [Customize the table view to show selected columns of information](#select-columns-console)
* Use **Open in Assets** to directly open the current location in the **Assets** console

  >[!NOTE]
  >
  >The **Assets** console is used to access assets, such as images, videos, and so on.  This console can be accessed:
  >
  >* using the **Open in Assets** link (in the Content Fragments console)
  >* directly from the global **Navigation** pane

### Actions for a (selected) Content Fragment {#actions-selected-content-fragment}

Selecting a specific fragment opens a toolbar focused on the actions available for that fragment. You can also select multiple fragments - the selection of actions will be adjusted accordingly.

![Content Fragments console - toolbar for a selected fragment](/help/sites-cloud/administering/content-fragments/assets/cf-managing-console-fragment-toolbar.png)

* **[Open in new Editor](#editing-the-content-of-your-fragment)**
* **[Publish](#publishing-and-previewing-a-fragment)** (and **[Unpublish](#unpublishing-a-fragment)**)
* **[Manage Tags](#view-and-manage-tags)**
* **[Copy](#copy-a-content-fragment)**
* **[Replace](#find-and-replace)**
* **[Preview](#publishing-and-previewing-a-fragment)**
* **Move**
* **Rename**
* **[Check Out and Check In](#check-out-and-check-in)**
* [Reuse Content Fragments using MSM](/help/sites-cloud/administering/content-fragments/msm-for-content-fragments.md) actions:
  * **[Create Live Copy](/help/sites-cloud/administering/content-fragments/msm-for-content-fragments.md#create-a-live-copy)**
  * **[Synchronize](/help/sites-cloud/administering/content-fragments/msm-for-content-fragments.md#synchronize)**
  * **[Rollout](/help/sites-cloud/administering/content-fragments/msm-for-content-fragments.md#rollout)**
* **[Delete](#deleting-a-fragment)** (only available for unpublished fragments)

>[!NOTE]
>
>Use **Open** to open the selected fragment in the *original* editor.

>[!NOTE]
>
>Actions such as Publish, Unpublish, Delete, Move, Rename, and Copy each trigger an asynchronous job. The progress of that job can be monitored via the AEM Async Jobs UI.

### Folder Actions {#folder-actions}

When the folder tree is expanded you can use the ellipse (three dots) to access and trigger actions on the folder itself.

The following actions are available:

![Content Fragments - folder actions](/help/sites-cloud/administering/content-fragments/assets/cf-managing-folder-actions.png)

* **Rename**

  Rename a folder.

* **Copy**

  Copy a folder to a new location.

* **Move**

  Move a folder to a new location.

* **Delete**

  After confirmation you can delete the folder.

* **Publish**

  After confirmation you can publish all [fragments in the folder](#publish-folder) according to your specifications.

## Creating Content Fragments {#creating-content-fragments}

Before creating your Content Fragment, the underlying Content Fragment Model must be created.

### Creating a Content Model {#creating-a-content-model}

[Content Fragment Models](/help/sites-cloud/administering/content-fragments/managing-content-fragment-models.md) must be enabled and created, prior to creating content fragments with structured content.

### Creating a Content Fragment {#creating-a-content-fragment}

To create a content fragment:

1. From the **Content Fragments** console, select **Create** (top-right).

   >[!NOTE]
   >
   >To have the location of the new fragment predefined you can navigate to the folder where you want to create the fragment, or you can specify the location during the creation process.

1. The **New Content Fragment** dialog opens, from here you can specify the:

   * **Location** - Auto-completed with the current location, but you can select a different location if necessary.
   * **Content Fragment Model** - Select the model to be used as a basis of the fragment from the drop-down list.
   * **Auto Tag** - When you select this option, all tags assigned to the Content Fragment Model are inherited by, and added to, the new Content Fragment.
   * **Title**
   * **Name** - Auto-completed based on the **Title**, but you can edit it, if necessary.
   * **Description** 

   ![New Content Fragment dialog](/help/sites-cloud/administering/content-fragments/assets/cf-managing-new-cf-dialog.png)

1. Select **Create**, or **Create and open** to persist your definition.

## Statuses of Content Fragments {#statuses-content-fragments}

During its existence a Content Fragment can have several statuses, as shown in the [Content Fragment Console](/help/sites-cloud/administering/content-fragments/overview.md#content-fragments-console) and [Content Fragment editor](/help/sites-cloud/administering/content-fragments/authoring.md):

* **New** (grey)
  A new Content Fragment has been created, but has no content as it has never edited, nor opened, in the Content Fragment editor.
* **Draft** (blue)
  Someone has either edited or opened the (new) Content Fragment in the Content Fragment Editor - but it has not yet been published.
* **Published** (green)
  The Content Fragment has been published.
* **Modified** (orange)
  The Content Fragment has been edited after it was published (but before publishing the modification). 
* **Unpublished** (red)
  The Content Fragment has been unpublished.

## Editing the Content of your Fragment (and Variations) {#editing-the-content-of-your-fragment}

>[!IMPORTANT]
>
>For full details, [see Authoring Content Fragments](/help/sites-cloud/administering/content-fragments/authoring.md)

To open your fragment for editing:

1. Use the **Content Fragments** console to navigate to the location of your content fragment.
1. Open the fragment for editing, by selecting the fragment, then **Open in new Editor** from the toolbar.

1. The fragment editor opens. Select your required **Variation** and make your changes as required (they will be auto-saved):

   ![Fragment editor](/help/sites-cloud/administering/content-fragments/assets/cf-managing-editor.png)

## Copy a Content Fragment {#copy-a-content-fragment}

**Copy** creates a copy of the selected fragment at its location.

* In the **Copy** action you can select whether to **Copy also referenced content fragments**. This allows you to copy both the selected Content Fragment and all referenced fragments. AEM:

  * Creates a copy of the selected Content Fragment at its location.
  * Creates copies of all fragments that are referenced by the selected fragment.

    The [locations that the referenced fragments are copied to](#locations-that-the-referenced-fragments-are-copied-to) depends on the option you select:

    * **Copy to the selected folder**
      When selected, the referenced fragments are copied to the same location as the original selected fragment. 

    * **Copy to their original locations**
      The referenced fragments are copied to the same location as the original referenced fragment. This is the default, and will be used when no option is selected.

* The copy of the selected fragment will reference the copies of the referenced fragments.

* A deep copy is made; so if a referenced Content Fragment also references fragments, these are copied as well.

* The **Copy** action does not affect other referenced content, such as assets or images. The reference (Content Reference) is copied as part of the new fragment, but not the asset/image content itself.

### Locations that the referenced fragments are copied to {#locations-that-the-referenced-fragments-are-copied-to}

When copying Content Fragments you can specify where referenced fragments should be copied to with **Copy also referenced content fragments** and the related options:

![Copy fragments](/help/sites-cloud/administering/content-fragments/assets/cf-managing-copy.png)

#### Copy to their original locations {#copy-to-their-original-locations}

When you select **Copy to their original locations**, the referenced fragments are copied to the same location as the original referenced fragment. This is also the default action when no selection is made.

So, if we start with:

```xml
FolderA 
    FragmentA (inside FolderA)
    |
    |___FolderB/FragmentB (referenced by FragmentA)

FolderB
   FragmentB
```

Copying FragmentA to FolderC, would result in:

```xml
FolderA 
    FragmentA (inside FolderA)
    |
    |___FolderB/FragmentB (referenced by FragmentA)

FolderB
    FragmentB
    Copy_of_FragmentB

FolderC
    Copy_of_FragmentA
    |
    |___FolderB/Copy_of_FragmentB (referenced by Copy_of_FragmentA)
```

#### Copy to the selected folder {#copy-to-the-selected-folder}

When selected, the referenced fragments are copied to the same location as the original selected fragment.

So, if we start with:

```xml
FolderA 
    FragmentA (inside FolderA)
    |
    |___FolderB/FragmentB (referenced by FragmentA)


FolderB
   FragmentB
```

Copying FragmentA to FolderC, would result in:

```xml
FolderA 
    FragmentA (inside FolderA) 
    |
    |___FolderB/FragmentB (referenced by FragmentA) 

FolderB 
    FragmentB


FolderC
   Copy_of_FragmentA
   |
   |___./Copy_of_FragmentB (referenced by FragmentA)
   Copy_of_FragmentB
```

## View and Manage Tags {#view-and-manage-tags}

From the Content Fragments console you can [manage any applied tags](/help/sites-cloud/administering/content-fragments/properties-tags-and-metadata.md#manage-tags-console) from the **Tags** column. 

To manage the tags from the console:

1. Navigate to the Content Fragment console.
1. Select a Content Fragment.
1. Select **Manage Tags** in the toolbar.
1. Use the Tag selector to select tags to apply, or remove:

   ![Manage Tags](/help/sites-cloud/administering/content-fragments/assets/cf-managing-manage-tags.png)

1. **Save** updates. This will return you to the console.

>[!NOTE]
>
>You can also view, and edit, the tags applied to a fragment using the [Properties](/help/sites-cloud/administering/content-fragments/authoring.md) tab of the editor. The information shown may differ between **Main** and any **Variations**.

>[!NOTE]
>
>See also [Properties, Tags and Metadata](/help/sites-cloud/administering/content-fragments/properties-tags-and-metadata.md).

## Manage Properties and Metadata {#manage-properties-and-metadata}

In the Content Fragments console you can view, and edit, the properties and metadata of a fragment using the information ( **i** ) icon to open the right hand panel:

![Manage Tags](/help/sites-cloud/administering/content-fragments/assets/cf-managing-properties.png)

You can define the metadata structure using [metadata forms](/help/sites-cloud/administering/content-fragments/properties-tags-and-metadata.md#metadata-forms).

>[!NOTE]
>
>You can also use the [new Content Fragment editor](/help/sites-cloud/administering/content-fragments/authoring.md).

>[!NOTE]
>
>For more information see also [Properties, Tags and Metadata](/help/sites-cloud/administering/content-fragments/properties-tags-and-metadata.md).

## Publishing and Previewing a Fragment {#publishing-and-previewing-a-fragment}

You can:

* Preview your Content Fragments:

  * With [Visualization Templates](/help/sites-cloud/administering/content-fragments/preview.md#preview-with-visualization-html-templates)

  * On the [preview](/help/sites-cloud/administering/content-fragments/preview.md#preview-instance) instance 

* Publish your Content Fragments to:

  * the **[Publish Service](/help/headless/deployment/architecture.md)** - for full, public access

  * the **[Preview Service](/help/headless/deployment/architecture.md)** - to [preview](/help/sites-cloud/administering/content-fragments/preview.md#preview-instance) the content prior to full availability

You can publish your Content Fragments using the **Publish** option for either:

* For [individually selected fragments](#publish-individually-selected-fragments)

* For all [fragments in a folder](#publish-folder)

>[!CAUTION]
>
>Publishing Content Fragments to the **Preview Service** is only available from the Content Fragments console; using the **Publish** action.

>[!NOTE]
>
>For more details about the Preview environments, see [Manage Environments](/help/implementing/cloud-manager/manage-environments.md#access-preview-service).

>[!CAUTION]
>
>If your fragment is based on a model, then you should ensure that the [model has been published](/help/sites-cloud/administering/content-fragments/managing-content-fragment-models.md#publishing-a-content-fragment-model).
>
>If you publish a content fragment for which the model has not yet been published, a selection list will indicate this and the model will be published with the fragment.

>[!CAUTION]
>
>If the Content Fragment Model contains Composite Data Fields, then the Content Fragment Models defining the structure of those Composite fields must also be published.
>
>See also [AEM Content Fragment Delivery with OpenAPI - Deliver a Composite Item](/help/headless/aem-content-fragment-delivery-with-openapi.md#deliver-a-composite-item)

>[!TIP]
>
>Content Fragments can be [published to Edge Delivery Services.](https://www.aem.live/developer/content-fragment-overlay)

### Publish individually selected fragments {#publish-individually-selected-fragments}

To publish individually selected fragments use either:

* the toolbar of the [Content Fragments console](#actions-selected-content-fragment)

  * Select one, or more, fragments from the list.

* the toolbar of the [Content Fragments editor](/help/sites-cloud/administering/content-fragments/authoring.md#content-fragment-editor)

After selecting the **Publish** action:

1. Select either of the following options to open the appropriate dialog:

   * **Now** - select either the **Publish service**, or the **Preview service**; after confirmation, the fragment will be published immediately
   * **Schedule** - in addition to the required service, you can also select the date and time when the fragment will be published

1. Provide all details in the dialog. For example, for a scheduled publish request:

   ![Publish dialog](/help/sites-cloud/administering/content-fragments/assets/cf-managing-publish-dialog.png)

   >[!NOTE]
   >
   >When necessary you will be required to specify the references to publish. By default, references also get published to the Preview service to ensure that there is no break in the content. 
  
1. Confirm the publish action.

After publication the fragment status will be updated and visible in the editor and console. If you have specified a scheduled publication, information will be shown.

>[!NOTE]
>
>In addition, when you [publish a page that uses the fragment](/help/sites-cloud/authoring/fragments/content-fragments.md#publishing); the fragment will be listed in the page references.

### Publish Folder {#publish-folder}

To select fragments from a specific folder:

1. Select the **Publish** action for the required folder.

   ![Content Fragments - folder actions](/help/sites-cloud/administering/content-fragments/assets/cf-managing-folder-actions.png)

1. A dialog will open. Here you can specify your criteria:

   ![Content Fragments - Publish criteria](/help/sites-cloud/administering/content-fragments/assets/cf-managing-folder-publish-dialog.png)

1. Select **Publish** to confirm the publish action.

After publication the fragment status will be updated and visible in the editor and console. 

## Unpublishing a Fragment {#unpublishing-a-fragment}

You can unpublish Content Fragments:

* the toolbar of the [Content Fragments console](#actions-selected-content-fragment)

  * Select one, or more, fragments from the list.

* the toolbar of the [Content Fragments editor](/help/sites-cloud/administering/content-fragments/authoring.md#content-fragment-editor)

In both cases, select **Unpublish** from the toolbar, followed by either **Now** or **Scheduled**.

When the relevant dialog opens you can select the appropriate service:

![Unpublish dialog](/help/sites-cloud/administering/content-fragments/assets/cf-managing-unpublish-dialog.png)

>[!NOTE]
>
>The **Unpublish** action will be only visible when published fragments are available.

>[!CAUTION]
>
>If the fragment is already referenced from another fragment, or from a page, you will then see a warning message and be required to confirm that you want to proceed.

## Find and Replace {#find-and-replace}

The **Replace** action is available (in the top toolbar) to find, and replace, specified text in your selected Content Fragments. 

The dialog allows you to specify the **Find** and **Replace** texts, then **Review** the potential updates. Validation criteria are checked and you are notified of any errors or conflicts. You can then can decide whether to cancel the process, change your criteria, or proceed by skipping fragments where the change provokes an error and only changing fragments where the substitution can be applied successfully:

![Confirm Find and Replace](/help/sites-cloud/administering/content-fragments/assets/cf-managing-confirm-replace.png)

>[!NOTE]
>
>If more than 20 fragments are to be updated, the operation will be performed asynchronously in batches of 20. You receive a notification when the operation starts, and when it completes you receive another notification indicating the number of resources updated.

## Check Out and Check In {#check-out-and-check-in}

AEM lets you:

* [check out](#check-out-a-content-fragment) a Content Fragment, preventing other users from working on the fragment 
* [check in](#check-in-a-content-fragment) Content Fragments, allowing other users to resume working with the fragment

When you check out a fragment it is locked (`jcr:lock`). A padlock icon in the **Title** column indicates a locked fragment. Selecting the padlock icon provides details of the account that has checked out the fragment.

You can edit, publish, unpublish, move, or delete a locked fragment. Other users cannot perform any of these actions on the fragment until you check in the fragment; though they can still change the metadata for the locked fragment.

This functionality helps prevent conflicts when multiple users collaborate on editing fragments.

>[!NOTE]
>
>To be able to check out/in a Content Fragment, you must have write access.

>[!CAUTION]
>
>It is possible to delete a folder that contains a checked out Content Fragment. 
>
>Before deleting a folder, ensure that it does not contain any Content Fragments (or other digital assets) that are checked-out by users.

>[!NOTE]
>
>As Content Fragments are stored internally as Assets, this functionality is closely related to [Check-in and check-out files in Experience Manager DAM](/help/assets/check-out-and-submit-assets.md).

### Check Out a Content Fragment {#check-out-a-content-fragment}

To check a fragment out:

1. In the **Content Fragments** console navigate to the location of the Content Fragment.
1. Select the fragment.
1. Select **Check Out** from the toolbar.
1. Confirm the **Check Out** action.

   * A padlock icon in the **Title** column indicates that the fragment is locked and can only be edited by you. 
   * If another user opens the fragment for editing, they see a message stating that they are in read-only mode.

### Check In a Content Fragment {#check-in-a-content-fragment}

To check a fragment in:

1. In the **Content Fragments** console navigate to the location of the Content Fragment.
1. Select the fragment.
1. Select **Check In** from the toolbar.
1. Confirm the **Check In** action.

### Forced (Administrator) Check In {#forced-administrator-check-in}

It can happen that the user who has checked out a Content Fragment is unavailable to check in the fragment. 

In such situations an administrator can perform the **Check In** operation.

>[!NOTE]
>
>See also Assets [Forced Check In](/help/assets/check-out-and-submit-assets.md#forced-check-in).

## Deleting a Fragment {#deleting-a-fragment}

To delete a fragment:

1. In the **Content Fragments** console navigate to the location of the content fragment.
1. Select the fragment.
1. Select **Delete** from the toolbar.
1. Confirm the **Delete** action.

>[!NOTE]
>
>The **Delete** is not available for fragments that are currently published, they must be unpublished first.

## Finding Parent References of your Fragment {#parent-references-fragment}

Details of parent references can be accessed from the

* **Parent References** tab of the right hand information panel of the Content Fragments Console
* the [parent references link in the top toolbar of the Content Fragments editor](/help/sites-cloud/administering/content-fragments/authoring.md#view-parent-references)

Both provide links that list all parent references of that fragment; including referencing Content Fragments, Experience Fragments and pages. To open a specific reference, select the link.

For example:

![Content Fragments console - References dialog](/help/sites-cloud/administering/content-fragments/assets/cf-managing-console-references-dialog.png)

## Finding Language Copies of your Fragment {#language-copies-fragment}

Details of Language Copies can be accessed from:

* the **Language** column of the [Content Fragments Console](#information-content-fragments)
* the [Language Copies tab of the Content Fragments editor](/help/sites-cloud/administering/content-fragments/authoring.md#view-language-copies)

The icon indicates the locale of the content fragment, together with the total number of locales/language copies associated with the content fragment. For example, from the console:

![Content Fragments console - Language indicator](/help/sites-cloud/administering/content-fragments/assets/cfc-console-language-indicator.png)

Select the count to open a dialog that displays all the language copies. To open a specific language copy, click the **Title** in the dialog.

![Content Fragments console - Language dialog](/help/sites-cloud/administering/content-fragments/assets/cf-managing-console-languages-dialog.png)

## Select columns shown in the console {#select-columns-console}

As with other consoles you can configure the columns that are visible, and available for action:

![Content Fragments console - column configuration](/help/sites-cloud/administering/content-fragments/assets/cf-managing-console-column-icon.png)

This will present a list of columns that you can hide or show:

![Content Fragments console - column configuration](/help/sites-cloud/administering/content-fragments/assets/cf-managing-console-column-selection.png)

## Filtering Fragments {#filtering-fragments}

The Filter panel offers:

* a selection of predicates; 
  * including content fragment models, localization, tags, status fields, among others
  * one, or more, predicates can be selected and combined to create the filter
* **Exclude sub-folder items**, giving you the option of excluding content fragments stored in sub-folders
* the opportunity to **Save** your configuration
* the option to retrieve a saved search filter for reuse

 Once selected, the **Filtering by** options are shown (under the Search box). They can be deselected from there. For example:

![Content Fragments console - Filtering](/help/sites-cloud/administering/content-fragments/assets/cf-managing-console-filter.png)

### Fast Filtering {#fast-filtering}

You can also select a predicate by clicking on a specific column value in the list. You can select one, or more, values to combine predicates. 

For example, select **Published** in the **Status** column:

>[!NOTE]
>
>Fast filtering is only supported for the **Model**, **Status**, **Modified By**, **Tags**, and **Published By** columns.

![Content Fragments console - Filtering](/help/sites-cloud/administering/content-fragments/assets/cf-managing-console-fast-filter-overview.png)

Once selected, this will be shown as a filter predicate, and the list will be filtered accordingly:

![Content Fragments console - Filtering](/help/sites-cloud/administering/content-fragments/assets/cf-managing-console-fast-filter-criteria.png)

## Searching Fragments {#searching-fragments}

The Content Fragment console supports:

* [Full-text search](#full-text-search)
* [AI search](#ai-search) (Semantic search)

Use the toggle option **AI search** to select the search method you want to use:

![Content Fragments console - select search method](/help/sites-cloud/administering/content-fragments/assets/cf-managing-console-select-search.png)

The search box also provides quick access to **Recent Content Fragments** and **Saved Searches**:

![Content Fragments console - Recent and Saved](/help/sites-cloud/administering/content-fragments/assets/cf-managing-console-search-saved.png)

### Full-text search {#full-text-search}

Full-text search allows you to search the Content Fragment content for a specific word or phrase. Entering your search terms in the search box:

![Content Fragments console - full-text search](/help/sites-cloud/administering/content-fragments/assets/cf-managing-console-full-text-search-specification.png)

Will provide the selected results:

![Content Fragments console - Search Results](/help/sites-cloud/administering/content-fragments/assets/cf-managing-console-full-text-search-results.png)

Text within composite items is searchable. When a match is found, the parent Content Fragment is returned in search results.

### AI search (Semantic search) {#ai-search}

AI (semantic) search for Content Fragments improves content discovery by enabling natural-language queries. It allows you to find fragments based on meaning and intent, instead of relying solely on exact keywords or full-text matches.

Enter your search query in the search box. For example `fruity and light roast`:

![Content Fragments console - semantic search](/help/sites-cloud/administering/content-fragments/assets/cf-managing-console-semantic-search.png)
