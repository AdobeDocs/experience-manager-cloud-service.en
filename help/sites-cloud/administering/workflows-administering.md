---
title: Administering Workflow Instances
description: Learn how to Administer Workflow Instances using the workflow console
feature: Administering
role: Admin
badgeSaas: label="AEM Sites" type="Positive" tooltip="Applies to AEM Sites)."
exl-id: d2adb5e8-3f0e-4a3b-b7d0-dbbc5450e45f
solution: Experience Manager Sites
product_v2:
  - id: c45915cf-e157-4af7-a80d-97b905bcb3a5
    internal-label: Experience Manager Sites
feature_v2:
  - id: 5ef752af-d616-5b23-8312-06964e46b208
    internal-label: Administering
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
---
# Administering Workflow Instances {#administering-workflow-instances}

The workflow console provides several tools for administering workflow instances to ensure that they are executing as expected.

A range of consoles are available for administering your workflows. Use the [global navigation](/help/sites-cloud/authoring/basic-handling.md#global-navigation) to open the **Tools** pane, then select **Workflow**:

* **Models**: Manage workflow definitions
* **Instances**: View and manage running workflow instances
* **Launchers**: Manage how workflows are to be launched
* **Archive**: View history of workflows that completed successfully
* **Failures**: View history of workflows that completed with errors
* **Auto-Assign**: Configure Auto-Assigning workflows to templates

>[!NOTE]
>
>The CDN blocks changes to workflow models and launchers from the internet unless you allow them for your own networks. See [Restricted access to Package Manager and workflow configuration at the CDN](/help/security/restricted-access-package-manager-workflow.md).

## Monitoring the Status of Workflow Instances {#monitoring-the-status-of-workflow-instances}

1. Using Navigation select **Tools**, then **Workflow**.
1. Select **Instances** to display the list of running workflow instances currently in progress.
1. On the top rail, in the right corner, the workflow instances show **Running workflows**, **Status**, and **Details**.
1. **Running workflows** shows the number of running workflows, and their status. for example, in the given images, shown are the number of **Running workflows** and the **Status** of AEM instance:

   * **Status: Healthy** 
     ![status-healthy](/help/sites-cloud/administering/assets/status-healthy.png)

   * **Status: Unhealthy** 
     ![status-unhealthy](/help/sites-cloud/administering/assets/status-unhealthy.png)

1. For **Status details** of workflow instances, click **Details**, to show the **number of running workflows instances**, **completed workflow instances**, **aborted workflow instances**, **failed workflow instances**, and so forth. for example, below are the given images that show **Status details** with:

   * **Status details: Healthy** 
     ![status-details-healthy](/help/sites-cloud/administering/assets/status-details-healthy.png)

   * **Status details: Unhealthy**
     ![status-details-unhealthy](/help/sites-cloud/administering/assets/status-details-unhealthy.png)

   >[!NOTE]
   >
   > To maintain workflow instance healthy, follow best practices at [regular purging of workflow instances](#regular-purging-of-workflow-instances) or [workflow best practices](https://experienceleague.adobe.com/docs/experience-manager-65/developing/extending-aem/extending-workflows/workflows-best-practices.html).

## Search Workflow Instances {#search-workflow-instances}

1. Using Navigation select **Tools**, then **Workflow**.
1. Select **Instances** to display the list of workflow instances currently in progress. On the top rail, in the left corner, select **Filters**. Alternatively, you can use the keystrokes alt+1. The following dialog is displayed:

   ![wf-99-1](/help/sites-cloud/administering/assets/wf-99-1.png)

1. In the Filter dialog, select the workflow search criteria. You can search based on these inputs:

   * Payload path: Select a specific path
   * Workflow model: Select a workflow model
   * Assignee: Select a workflow Assignee
   * Type: Task, Workflow item or Workflow Failure
   * Task Status: Active, Complete, or Terminated
   * Where I Am: Owner AND Assignee, Owner only, Assignee only
   * Start Date: Start date before or after a specified date
   * End Date: End date before or after a specified date
   * Due Date: Due date before or after a specified date
   * Updated Date: Updated date before or after a specified date

## Suspending, Resuming, and Terminating a Workflow Instance {#suspending-resuming-and-terminating-a-workflow-instance}

1. Using Navigation select **Tools**, then **Workflow**.
1. Select **Instances** to display the list of workflow instances currently in progress.

   ![wf-96-1](/help/sites-cloud/administering/assets/wf-96-1.png)

1. Select a specific item, then use **Terminate**, **Suspend**, or **Resume**, as appropriate; confirmation, and/or further details are required:

   ![wf-97-1](/help/sites-cloud/administering/assets/wf-97-1.png)

   >[!NOTE]
   >
   >
   >To terminate or abort a workflow, it must be in a state of waiting for user intervention, such as in a Participant Step. Attempting to abort a workflow that is currently executing jobs (active threads that are under execution) may not produce the expected results.


## Viewing Archived Workflows {#viewing-archived-workflows}

1. Using Navigation select **Tools**, then **Workflow**.

1. Select **Archive** to display the list of workflow instances that completed successfully.

   ![archived-instances](/help/sites-cloud/administering/assets/archived-instances.png)

   >[!NOTE]
   >
   >
   >The abort status is considered as a successful termination as it occurs as a result of user action; for example:
   >
   >* use of the **Terminate** action
   >* when a page, that is subject to a workflow, is (force) deleted, then the workflow is terminated.

1. Select a specific item, then **Open History** to see more details:

   ![wf-99](/help/sites-cloud/administering/assets/wf-99.png)

## Fixing Workflow Instance Failures {#fixing-workflow-instance-failures}

When a workflow fails, AEM provides the **Failures** console to allow you to investigate and take appropriate action once the original cause has been handled:

* **Failure Details**
  Opens a window to show the **Failure Message**, **Step, and **Failure Stack**.

* **Open History**
  Shows details of the workflow history.

* **Retry Step** Executes the Script Step component instance again. Use the Retry Step command after you have fixed the cause of the original error. For example, retry the step after you fix a bug in the script that the Process Step executes.
* **Terminate** Terminate the workflow if the error has caused an irreconcilable situation for the workflow. For example, the workflow can rely on environmental conditions such as information in the repository that are no longer valid for the workflow instance.
* **Terminate and Retry** similar to **Terminate** except that a new workflow instance is started using the original payload, title, and description.

To investigate failures, then resume or terminate the workflow afterwards, use the following steps:

1. Using Navigation select **Tools**, then **Workflow**.

1. Select **Failures** to display the list of workflow instances that did not complete successfully.
1. Select a specific item, then the appropriate action:

 ![workflow-failure](/help/sites-cloud/administering/assets/workflow-failure.png)

## Regular Purging of Workflow Instances {#regular-purging-of-workflow-instances}

Minimizing the number of workflow instances increases the performance of the workflow engine, so you can regularly purge completed or running workflow instances from the repository.

Configure **Adobe Granite Workflow Purge Configuration** to purge workflow instances according to their age and status. You can also purge workflow instances of all models or of a specific model.

You can also create multiple configurations of the service to purge workflow instances that satisfy different criteria. For example, create a configuration that purges the instances of a particular workflow model when they are running for much longer than the expected time. Create another configuration that purges all completed workflows after some days to minimize the size of the repository.

To configure the service, you can configure the OSGi Configuration Files see [OSGi configuration files](/help/implementing/deploying/configuring-osgi.md). The following table describes the properties that you need for either method.

>[!NOTE]
>For adding the configuration to the repository, the service PID is:
>`com.adobe.granite.workflow.purge.Scheduler`
>Because the service is a factory service, the name of the `sling:OsgiConfig` node requires an identifier suffix, for example:
>`com.adobe.granite.workflow.purge.Scheduler-myidentifier`

| Property Name (Web Console) | OSGi Property Name | Description |
|--- |--- |--- |
| Job Name | `scheduledpurge.name` | A descriptive name for the scheduled purge. |
| Workflow Status | `scheduledpurge.workflowStatus` | The status of the workflow instances to purge. The following values are valid:<br><br>- COMPLETED: Completed workflow instances are purged.<br>- RUNNING: Running workflow instances are purged. |
| Models To Purge | `scheduledpurge.modelIds` | The ID of the workflow models to purge.<br>The ID is the path to the model node, for example:<br> `/conf/global/settings/workflow/models/dam/update_asset/jcr:content/model` <br><br> Specify no value to purge instances of all workflow models.<br>To specify multiple models, click the `+` button in the Web Console. |
| Workflow Age | `scheduledpurge.daysold` | The age of the workflow instances to purge, in days. |
| Workflow Payload Package | `scheduledpurge.purgePackagePayload`| Indicates whether the payload package should be purged; `true` or `false`. |


## Setting the Maximum Size of the Inbox {#setting-the-maximum-size-of-the-inbox}

You can set the maximum size of the inbox by configuring the **Adobe Granite Workflow Service**, see [add an OSGi configuration to the repository](/help/implementing/deploying/configuring-osgi.md). The following table describes the property that you configure.

>[!NOTE]
>For adding the configuration to the repository, the service PID is:
>`com.adobe.granite.workflow.core.WorkflowSessionFactory`.

| Property Name (Web Console) |OSGi Property Name |
|---|---|
| Max Inbox Query Size |granite.workflow.inboxQuerySize |

## Using Workflow variables for customer owned datastores {#using-workflow-variables-customer-datastore}

Data processed by workflows is stored in the Adobe provided storage (JCR). This data can be sensitive in nature. You may want to save all the user-defined metadata/data in your own managed storage instead of Adobe provided storage. These sections describe how to set up these variables for external storage.

### Set the model to use external storage of metadata {#set-model-for-external-storage}

At the level of workflow model, a flag is provided to indicate that the model (and its runtime instances) has external storage of metadata. Workflow variables will not be persisted in JCR for the workflow instances of the models marked for external storage. 

The property *userMetadataPersistenceEnabled* is stored on the *jcr:content node* of the workflow model. This flag is persisted in workflow metadata as *cq:userMetaDataCustomPersistenceEnabled*.

The illustration below shows how to set the flag on a workflow.

 ![workflow-externalize-config](/help/sites-cloud/administering/assets/workflow-externalize-config.png)

### APIs for metadata in external storage {#apis-for-metadata-external-storage}

To store the variables externally you must implement the APIs that the workflow exposes.

UserMetaDataPersistenceContext

The following samples show you how to use the API.

``` 

@ProviderType
public interface UserMetaDataPersistenceContext {
 
    /**
     * Gets the workflow for persistence
     * @return workflow
     */
    Workflow getWorkflow();
 
    /**
     * Gets the workflow id for persistence
     * @return workflowId
     */
    String getWorkflowId();
 
    /**
     * Gets the user metadata persistence id
     * @return userDataId
     */
    String getUserDataId();
}
``` 

UserMetaDataPersistenceProvider

``` 
/**
 * This provider can be implemented to store the user defined workflow-data metadata in a custom storage location
 */
@ConsumerType
public interface UserMetaDataPersistenceProvider {
 
   /**
    * Retrieves the metadata using a unique identifier
    * @param userMetaDataPersistenceContext
    * @param metaDataMap of user defined workflow data metaData
    * @throws WorkflowException
    */
   void get(UserMetaDataPersistenceContext userMetaDataPersistenceContext, MetaDataMap metaDataMap) throws WorkflowException;
 
   /**
    * Stores the given metadata to the custom storage location
    * @param userMetaDataPersistenceContext
    * @param metaDataMap metadata map
    * @return the unique identifier that can be used to retrieve metadata. If null is returned, then workflowId is used.
    * @throws WorkflowException
    */
   String put(UserMetaDataPersistenceContext userMetaDataPersistenceContext, MetaDataMap metaDataMap) throws WorkflowException;
 
} 
```
