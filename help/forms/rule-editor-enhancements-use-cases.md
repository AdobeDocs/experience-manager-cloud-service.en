---
title: This article outlines various use cases for the rule editor in an Adaptive Form based on Core Components.
description: This article explores various use cases for the rule editor in an Adaptive Form based on Core Components. It also highlights how custom functions can be used to create tailored rules for forms.
feature: Adaptive Forms, Core Components
role: User, Developer
level: Beginner, Intermediate
badgeSaas: label="AEM Forms" type="Positive" tooltip="Applies to AEM Forms)."
exl-id: 062ed441-6e1f-4279-9542-7c0fedc9b200
product_v2:
  - id: fd1f54a9-f50c-467d-8956-cebbaf4f3eb8
    internal-label: Experience Manager
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
---
# Rule Editor Enhancements and Use Cases

Rule Editor enhancements have different availability and access requirements. Check the feature-availability comparison below before configuring your environment. The prerelease enhancements described in this article also apply to Edge Delivery Services Forms. Availability depends on the form type and supported release identified in each row.

This article introduces the latest enhancements to the rule editor in Adaptive Forms. These updates are designed to help you define form behavior more easily, without writing custom code, and to create more dynamic, responsive, and personalized form experiences.

The table below lists recent enhancements to the rule editor in Adaptive Forms, along with a brief description and the key advantages of each feature:

| Enhancement    | Description     | Advantages|
|---|----|---|
| [Validation using the validate() method](#validate-method-in-function-list)     | Available in the function list to validate individual fields, panels, or the entire form.            | - Granular validation at panel, field, or form level  <br> - Better user experience with targeted error messaging <br> - Prevents progression with incomplete data <br> - Reduces form submission errors |
| [Download Dcocument of Record](#download-document-of-record)                                 | Out-of-the-box function available in the rule editor to download the Document of Record (DoR).        | - No custom development required for downloading DoR <br> - Consistent download experience across forms |
| [Dynamic variables](#support-for-dynamic-variables-in-rules)                            | Create rules using variables that change based on user input or other conditions.                     | - Enables flexible rule conditions <br> - Reduces need for duplicate logic <br> - Eliminates requirement to create hidden fields  |
| [Custom event-based rules](#custom-event-based-rules-support)                     | Define rules that respond to custom events beyond the standard triggers.                              | - Supports advanced use cases <br> - Greater control over when and how rules are executed <br> - Enhances interactivity |
| [Context-aware repeatable panel execution](#context-based-rule-execution-for-repeatable-panels)     | Rules now execute in the correct context for each repeated panel, instead of only the last instance.  | - Accurate rule application for each repeat instance <br> - Reduces errors in dynamic sections <br> - Improves user experience with repeated content |
| [Combined When conditions with the File Attachment component](#combined-when-conditions-with-the-file-attachment-component) | Create a When rule for the File Attachment component using Add Condition and AND or OR logic, so the attachment is evaluated together with other validations. | - Actions run only when attachment state and other checks evaluate as intended <br> - Fewer chained rules for upload scenarios <br> - Clearer authoring for forms that require files and validated inputs together |
| [Support for query string, UTM, and browser parameters](#url-and-browser-parameter-based-rules-in-adaptive-forms) | Create rules that adapt form behavior based on URL parameters or browser-specific values.        | - Enables personalization based on source or environment <br> - Useful for marketing or tracking-specific flows <br> - No need for extra scripting or customization |

The following comparison distinguishes the enhancements covered in this article from related Rule Editor capabilities. **GA** means generally available in the supported regular release. **Prerelease** means documented for the prerelease channel. **Early Access** requires an access request to Adobe.

| Enhancement | Availability | Access method |
|---|---|---|
| Validate fields, panels, and forms using `validate()` | Documented prerelease | Enable the prerelease channel in cloud development or sandbox environments, or prerelease mode in the local SDK. |
| Download Document of Record from the Rule Editor | Documented prerelease | Use the prerelease channel or SDK prerelease mode. The form must also be configured to generate a Document of Record. |
| Dynamic variables: Set Variable Value and Get Variable Value | Documented prerelease | Use the prerelease channel or SDK prerelease mode. Authoring still checks `FT_FORMS-19884` for the functions and additionally `FT_FORMS-19582` for top-level actions. If unavailable, ask Adobe Support to check feature-specific access and the deployed runtime. These checks do not mean every customer must request manual activation. Do not use local SDK toggle instructions for hosted cloud environments. |
| Custom event-based rules | Documented prerelease | Use the prerelease channel or SDK prerelease mode. |
| Context-aware rule execution for repeatable panels | Documented prerelease | Use the prerelease channel or SDK prerelease mode. |
| Combined When conditions for the File Attachment component | Documented prerelease | Use the prerelease channel or SDK prerelease mode. |
| Rules using query string, UTM, and browser parameters | Documented prerelease | Use the prerelease channel or SDK prerelease mode. |
| Navigate To with `EVENT_PAYLOAD` in Invoke Service handlers | GA in October 2026 for Core Components-based Adaptive Forms | Use a supported regular release containing this capability. Prerelease enrollment is not required for this GA capability. |
| Functions and mathematical expressions in Invoke Service input parameters | GA in October 2026 for Core Components-based Adaptive Forms | Use a supported regular release containing this capability. Prerelease enrollment is not required for this GA capability. |
| Retrieve values from a JSON array and bind them to fields | GA in October 2026 for Core Components-based Adaptive Forms | Use a supported regular release containing this capability. Prerelease enrollment is not required for this GA capability. |
| Direct API integration without a Form Data Model | Early Access, not GA | [Request Early Access](mailto:aem-forms-ea@adobe.com). Follow the feature's [API Integration Tool instructions](/help/forms/api-integration-in-rule-editor.md) after access is confirmed. |
| Client-side custom-function parsing for ES10+ features, including newer syntax such as optional chaining | Default-enabled for Adaptive Forms v2 (AFv2) in updated builds | Use compatible backend and authoring versions with default parser support. These builds do not require `FT_FORMS-17107` for the AFv2 parser. For older builds, contact Adobe Support rather than assuming prerelease mode alone is sufficient. This does not describe the older ECMAScript 2019 support or foundation-component forms. |
| Static imports for custom functions in Universal Editor | Part of the same client-side parser enhancement, default-enabled in updated AFv2 builds; not a separately enrolled feature | Use compatible updated backend and authoring versions and follow the [Universal Editor static-import instructions](/help/edge/docs/forms/universal-editor/rule-editor-universal-editor.md). Keep the configured entry script and import reusable modules from it. Updated builds with default parser support do not require the parser toggle; other Edge Delivery Services setup requirements still apply. |
| Form-specific custom-function scripts in Edge Delivery Services Forms | GA for Edge Delivery Services Forms | Set **Custom Function Path** in the [form configuration](/help/edge/docs/forms/universal-editor/rule-editor-universal-editor.md) to the desired script. Leave it blank to use `/blocks/form/functions.js`. Script loading still checks `FT_FORMS-12423`. If scripts do not load, ask Adobe Support to check feature availability and the environment configuration. GA does not mean every internal toggle has been removed. |

>[!NOTE]
>
> The prerelease enhancements described in this article are also applicable to the [Rule Editor of Edge Delivery Services Forms](/help/edge/docs/forms/universal-editor/rule-editor-universal-editor.md). For related capabilities in the comparison, follow the form-type and release requirements in each row.

Let's now explore each method in detail with specific use cases to help you understand how these features can be used to deliver a personalized experience for users
 
## Validate Method in Function List

Enhanced validation capabilities allowing the **validate()** method to be used in the function list to validate panels, fields, or entire forms. For example, in a multi-step loan application form, you need to validate different sections before allowing users to proceed to the next step.

**Scenario:** A financial institution offers a multi-step loan application form where users must complete different sections such as:

* Personal Details
* Employment Details
* Loan Details
* Review & Submit

Before a user moves from one step to the next, the form must validate only the fields within the current section. For example, the user should not be allowed to proceed to "Employment Details" unless all required fields in "Personal Details" are correctly filled.

**Implementation using validate() in the Rule Editor**

A **Next** button in each panel triggers a rule using the **validate()** method. The rule checks if all fields in the current panel are valid. If validation passes, the form navigates to the next panel. If not, error messages are displayed, guiding the user to correct the input.

The screenshot below displays the rule applied to the **Next** button:

![Validate Next Button](/help/forms/assets/validate-next.png)

In the above rule, the **Next** button checks whether the fields in the **Personal Details** section are valid. If the details are not valid, the focus moves to the **Name** field in the **Personal Details** panel.

![output](/help/forms/assets/valid-output.png)

>[!NOTE]
>
>You can use the **validate()** method on forms, fragments, or individual fields. When a fragment is included in a form, both the form and the fragment appear as options in the validation context. In this case, the fragment refers to the fields within it, while the form refers to the parent form where the fragment is embedded.

## Download Document of Record

Using the  **DownloadDor()** out-of-the-box (OOTB) function in the Rule Editor, allows user to download the Document of Record , if the form is configured to generate Document of Recored. 

>[!NOTE]
>
>If the form is not configured for Document of Record, an error message is displayed when the rule using the **downloadDoR()** function is applied to the button.

**Scenario**: A government agency provides a digital application form for issuing certificates. After submitting the form, applicants often require a copy of the completed form for their records or to share with another department. To improve the user experience, the agency wants to give applicants the option to download a Document of Record (DoR) immediately after submission or at any stage before final submission.

**Implementation using DownloadDor() in the Rule Editor**

A **Download** button is added to form using the Rule Editor, a rule is configured to trigger the **DownloadDor()** function when the button is clicked.

The screenshot below displays the rule applied to the **Download** button:

![Download Button rule](/help/forms/assets/download-button-rule.png)

>[!NOTE]
>
> The **Input** field allows the user to specify the file name for a downloadable document. This is an optional parameter.

If the form is configured for DoR generation, this function generates and downloads the PDF instantly, without requiring any custom function.

![Document of Record](/help/forms/assets/download-dor-output.png)

## Support for Dynamic Variables in Rules

The enhanced rule editor supports the creation and use of dynamic (temporary) variables. These variables can be set and retrieved throughout the form's lifecycle using the built-in **Set Variable Value** and **Get Variable Value** functions.
These variables:

* Are not submitted with the form data.
* Can hold intermediate or calculated values.
* Can be used in conditional logic and actions.

>[!NOTE]
>
> Dynamic variables are part of the Rule Editor enhancements documented as prerelease features. The setup depends on your environment:
>
> * **Cloud development or sandbox:** In Cloud Manager, set the environment variable `AEM_RELEASE_CHANNEL` to `prerelease`, apply it to **All** services, and select the **Variable** type. Save and wait for the environment to refresh. Check the AEM **About** page for `PRERELEASE` in the version. See [Enable the prerelease channel](/help/release-notes/prerelease.md#cloud-environments) for the complete procedure.
> * **Local AEM SDK:** Start the SDK with `-r prerelease` on its first startup. This setting is sticky; changing it requires reinstalling the SDK. See [Start the SDK in prerelease mode](/help/release-notes/prerelease.md#prerelease-mode). If your setup requires a feature-specific toggle, follow the [local SDK feature-toggle instructions](/help/forms/enable-feature-toggle.md).
> * **Staging or production:** The prerelease channel is not supported. Contact Adobe Support to confirm whether the capability is supported and available for your environment.

>[!NOTE]
>
> For a feature listed as Early Access, email [aem-forms-ea@adobe.com](mailto:aem-forms-ea@adobe.com) from your official work email address. Include your organization ID, program details (name or ID), and the specific Rule Editor enhancement you want to use.
>
> To help Adobe assess your setup, also provide the environment ID and type, the AEM build, and the Forms add-on and Core Components versions. Ask the team to confirm availability, whether a feature-specific toggle is needed, and the applicable toggle ID if one is required.
>
> For a documented prerelease feature in development or sandbox, follow the prerelease configuration instructions above. If it remains unavailable, contact Adobe Support with the same environment and version details. An Early Access request is not a substitute for configuring the prerelease channel.

>[!NOTE]
>
> The general error pattern `changes to properties.* are not supported` uses `*` to represent the property name. An equivalent template is `changes to properties.<propertyName> are not supported`. An observed example is `changes to properties.dodClick are not supported`.
>
> This means the attempted property change is not supported by the runtime in that situation. When it occurs while setting a dynamic variable, check the environment's prerelease configuration and the supported AEM Forms and Core Components versions. This error alone does not confirm that a feature toggle is disabled or rule out a product defect.
>
> If the error continues, contact Adobe Support with your environment details, AEM build, Forms add-on and Core Components versions, reproduction steps, and console error.

**Scenario**: An online shopping form allows users to select a product, enter quantity, and choose a country for shipping. The product price is a fixed value captured through a form field, while the shipping charge varies dynamically depending on the country selected.

To avoid cluttering the form with hidden fields, the business decides to store the shipping cost in a temporary variable and use it for real-time calculations.

**Implementation using Set Variable Value and Get Variable Value functions in the Rule Editor**

>[!VIDEO](https://video.tv.adobe.com/v/3471607/get-set-variable-final-video/?quality=12&learn=on)

A rule is configured on the **Address** fragment using the **Set Variable Value** function to assign a temporary variable named **extracharge**. The value of this variable changes dynamically based on the selected country. For example:

* If the user selects United States, **extracharge** is set to 500.
* For any other country, **extracharge** is set to 100.

![Set variable value](/help/forms/assets/setvalue.png)

Later, when the **Total Shipment Cost** is calculated, the **Get Variable Value** function is used to retrieve the value of **extracharge**. This value is added to the **Product Price × Product Quantity** to compute the final payable amount on the button click.

![Get variable value](/help/forms/assets/getvalue.png)

The **Total Shipment Cost** field dynamically updates to reflect both the product cost and shipping charge as the user changes the country or quantity.
![output](/help/forms/assets/getsetvalue-output.png)

>[!NOTE]
>
> You can also add **Get Variable value** function in the When condition.
> ![Get Variable Value function in When condition](/help/forms/assets/when-get-variable.png){width=50%,height=50%, align=center}

This approach enables dynamic, real-time calculations without adding extra fields to the form, keeping the structure clean and user-friendly.

## Custom Event Based Rules Support

The enhanced rule editor supports custom event handling using the **Dispatch Event** and **On Trigger Event** functions. These functions allow different parts of the form to communicate by emitting and listening to custom events, enabling cleaner, modular logic without tightly coupling actions to specific fields.

**Scenario**: A login form is built using a reusable login fragment that contains **Enter Username** and **Enter Password** fields. When a user provides valid credentials, the form validates the input and initiates the **Get OTP** process. After the user enters a valid OTP, they are redirected to the appropriate page.

Instead of binding logic directly to the fields, the form uses an event-based approach with **Dispatch Event** and **On Trigger Event** to improve modularity and maintainability.

**Implementation using Dispatch Event and On Trigger Event**

>[!VIDEO](https://video.tv.adobe.com/v/3471610/dispatch-trigger-final/?quality=12&learn=on)

The login fragment is added to the form, containing predefined fields for Username and Password. A rule is configured on the **Get OTP** button to display the **Validation Panel**, which includes the input field for entering and validating the OTP.

![Get OTP Rule](/help/forms/assets/get-otp-rule.png)

In the **Validation Panel**, a rule is configured on the Validate button. API integration is used to validate the OTP entered in the **Enter OTP** field. If validation is successful, a **Dispatch Event** named **LoggedIn** is triggered with the event payload containing the API response.

![In trigger event rule](/help/forms/assets/trigger-event-rule.png)

At the form level, a rule is configured to listen for the **LoggedIn** event. When this event is triggered, the rule displays the redirect message and takes the user to the dashboard page.

![dispatch event rule](/help/forms/assets/dispatch-event-rule.png)

When the user submits the form with correct credentials and a valid OTP, the login is successful, and the user is redirected to their dashboard.

Support for custom events allowing developers to create and trigger custom events that can be used as conditions in rule editor.

### Simplified grammar for OOTB and custom events {#simplified-grammar-for-ootb-and-custom-events}

The enhanced rule editor includes a **simplified grammar** for event-based rules that use **Dispatch Event** and **On Trigger Event**. Previously, this grammar applied only to **custom** events; out-of-the-box (OOTB) events were not supported, which often required **When** rules for OOTB triggers and **On Trigger Event** rules for custom events. OOTB events are now supported with the same simplified grammar, enabling a consistent authoring pattern without switching between **When** and **On Trigger Event** based on whether the trigger is OOTB or custom.

## Context-Based Rule Execution for Repeatable Panels

Adaptive Forms support context-aware rule execution for repeatable panels. This allows rules to apply specifically to the panel instance where the user interacts, rather than affecting all instances or defaulting to the last one.

**Scenario**: A product order form lets users add multiple products in separate panels. Each panel includes a **Number of Product** field and a **Total Cost** field. When a user updates the quantity for a product, the form should recalculate the total price, but only for that specific panel, not for all others.

**Implementation using Context-Aware Rules in the Rule Editor**

A rule is configured on the **Number of Product** field inside the repeatable product panel. 

The below screenshot displays the rule for the **Number of Product** field inside the repeatable product panel:

![number of product rule](/help/forms/assets/number-of-product-rule.png)

When the quantity is changed, the rule fetches the unit price of the selected product and calculates the total cost for that panel only. 

![Context aware rule output](/help/forms/assets/context-aware-rule-output.png)

## Combined When conditions with the File Attachment component {#combined-when-conditions-with-the-file-attachment-component}

The enhanced rule editor supports **When** rules that combine the **File Attachment** component with other conditions using **AND** or **OR** logic. **Add Condition** in the **When** clause can include file attachment state together with checks on other fields or panel validation, so an action runs only when every selected condition is met.

**Scenario**: A pet registration form collects **Pet ID**, **Pet Name**, and **Pet Category**, and includes an **Add Photo** file attachment. The form runs an action, for example, clear or refresh **Add Photo**, when the attachment changes **and** the configured conditions on the other fields (their values) are satisfied.

**Implementation using When conditions with the File Attachment component in the Rule Editor**

A rule is configured on the target object (such as **Add Photo**). The **When** section uses **Add Condition** to combine the file attachment trigger with conditions on one or more other fields, so the action depends on both the attachment and those field values.

The below screenshot displays the **When** condition with multiple conditions and **Add Condition** options:

![When rule with multiple conditions and Add Condition](/help/forms/assets/rule-editor-when-file-attachment-conditions.png)

When the **When** clause evaluates as true for the configured **AND** or **OR** logic, the rule runs the configured action.

>[!VIDEO](https://video.tv.adobe.com/v/3483735/file-attachment/?quality=12&learn=on)

When **Pet ID** contains `101`, the **Add Photo** attachment clears; similarly, when **Pet Name** contains `a`, the attachment clears.

## URL and Browser Parameter-Based Rules in Adaptive Forms

Adaptive Forms support dynamic rule execution using external parameters passed through the form URL or derived from the user's browser environment. This enables personalized and context-aware form experiences based on where the visitor came from or what device they're using.

## Allowed Parameter Types

| Parameter Type    | Supported Options   | Description  | Example Value |
| --- | --- | --- | ---|
| Query Parameter   | `ref` (only string values)                                          | Generic key-value pair in the URL after `?`         | `?ref=partner123`                          |
| UTM Parameter     | UTM Source<br>UTM Medium<br>UTM Campaign<br>UTM Term<br>UTM Content | Special query parameters used for campaign tracking | `?utm_source=google&utm_medium=email`      |
| URL Parameter     | Host name<br>Path                                                   | Extracts structural components of the form URL      | `hostname=www.example.com`, `path=/signup` |
| Browser Parameter | Browser Agent<br>Browser Language<br>Browser Platform               | Values derived from the user's browser or device    | `Browser Agent=Mozilla`, `Language=en-US`  |

**Scenario**: A lead generation form needs to tailor its welcome message depending on the traffic source. When a user lands on the form through a Google ad campaign (using utm_source=google in the URL), the form should show a custom greeting.

**Implementation using UTM Parameter**

A rule is configured on a text field that displays custom message to Google users and it uses **utm_source** parameter. 

The below screenshot displays the rule configured on text message:

![rule on text message](/help/forms/assets/utm-param-rule.png)

If the **utm_source** parameter value equals "google", a custom message as "Hello Google users, welcome to the Campaign Ad!" is shown.

![utm-param-output](/help/forms/assets/utm-param-output.png)

This allows marketers to deliver relevant content to users based on the campaign that brought them to the form without requiring manual field input or custom scripting.

These enhancements significantly expand the capabilities of the Adaptive Forms Rule Editor, providing developers with powerful tools to create more dynamic, interactive, and intelligent forms. Each enhancement addresses specific business needs while maintaining the ease-of-use that makes the Rule Editor accessible to both technical and non-technical users.

## Additional resources

{{see-also-rule-editor}}
