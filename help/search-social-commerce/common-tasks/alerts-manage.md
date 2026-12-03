---
title: (New UI) Manage custom alerts
description: Learn how to create, configure, pause, activate, delete, view, and export custom alerts and alert templates.
feature: Search Alerts
product_v2:
  - id: a829a185-511f-4bf8-8dcf-9e684f8011cf
    internal-label: Advertising
feature_v2:
  - id: d26a7c77-52b3-5c68-80ee-315aaaaee689
    internal-label: Search Alerts
---
# (New UI) Manage custom alerts

Create alert templates to identify when any portfolio, account, campaign, ad group, ad, keyword, or product group meets specific conditions &mdash; such as a performance metric &mdash; during a specified period and then generate an alert. Alerts are available for a single advertiser. Alerts include all columns in the relevant default view. For example, campaign-level alerts include all columns in the default [!UICONTROL Campaigns] view.

You can create alert templates from either the [!UICONTROL Alert Templates] tab in the [!UICONTROL Custom Alerts] panel or from the top of any page.

When an alert instance is triggered for an alert template:

* The specified recipients receive an email notice. When the alert contains up to 1000 records, the email notice includes a [CSV](/help/search-social-commerce/glossary.md#c-d) file with the alert data, including data for all entities that triggered the alert.

* The alert is listed on the [!UICONTROL Triggered Alerts] tab in the [!UICONTROL Custom Alert Templates] panel.<!-- Not available as of 5/22 for alerts triggered the day before:  A downloadable report is available for ten days after the alert is triggered. -->

<!-- This doesn't seem to be true as of 5/22 -- check on this behavior:    * The alert is listed in the [!UICONTROL Notifications] center in the applicable entity view, which is available from the right toolbar. Notifications remain in the [!UICONTROL Notifications] center unless you delete them or mark them as read. -->

## The [!UICONTROL Custom Alerts] view

To open the [!UICONTROL Custom Alerts] panel, click ![Custom Alert](/help/search-social-commerce/assets/custom-alert.png "Custom Alert") in the upper right.

The [!UICONTROL Custom Alerts] panel includes the [!UICONTROL Alert Templates] view, which lists all alert templates created for the account and from which you can create, edit, pause, reactivate, and delete alert templates. The [!UICONTROL Triggered Alerts] view lists the generated alert instances.

## Available actions

* [View triggered alerts](#alert-view)

* [View custom alert templates](#alert-template-view)

* [Create a custom alert template](#alert-template-create)

* [Edit a custom alert template](#alert-template-edit)

* [Pause a custom alert template](#alert-template-pause)

* [Activate a custom alert template](#alert-template-activate)

* [Delete a custom alert template](#alert-template-delete)

<!-- Not available as of 5/22:  * [Export data for triggered alerts](#alert-export-data) -->

## View triggered alerts {#alert-view}

1. In the upper right of any page, click ![Custom Alert](/help/search-social-commerce/assets/custom-alert.png "Custom Alert").

1. Click the **[!UICONTROL Triggered Alerts]** tab.

1. (Optional) Filter the list to include alerts for a specific entity type, or search for a text string within the template name. Search queries aren't case-sensitive.

## View custom alert templates {#alert-template-view}

1. In the upper right of any page, click ![Custom Alert](/help/search-social-commerce/assets/custom-alert.png "Custom Alert"), which opens to the [!UICONTROL Alert Templates] tab.

1. (Optional) Filter the list to include alerts for a specific entity type, or search for a text string within the template name. Search queries aren't case-sensitive.

1. (Optional) To view all criteria for an alert template, click the number of criteria (such as ![Example custom alert criteria button](/help/search-social-commerce/assets/custom-alert-criteria.png "Example custom alert criteria button").

## Create a custom alert template {#alert-template-create}

New alert templates have the status "[!UICONTROL Active]."

1. Do either of the following:

   * In the upper right of any page, click ![Custom Alert](/help/search-social-commerce/assets/custom-alert.png "Custom Alert") > **[!UICONTROL Create Custom Alert]**.
   
   * In the upper right of any page, click ![Custom Alert](/help/search-social-commerce/assets/custom-alert.png "Custom Alert") > **[!UICONTROL View Custom Alerts]**, which opens to the [!UICONTROL Alert Templates] tab. Click **[!UICONTROL Create Alert]**.

1. In the [!UICONTROL Create Custom Alert] form, specify the [alert settings](#alert-template-settings): **[!UICONTROL Alert name]**, **[!UICONTROL What entity to monitor?]**, **[!UICONTROL Alert me when]**, **[!UICONTROL Data Window]**, and **[!UICONTROL Notify me]**.

1. Click **[!UICONTROL Create Alert]**.

## Edit a custom alert template {#alert-template-edit}

1. In the upper right, click ![Custom Alert](/help/search-social-commerce/assets/custom-alert.png "Custom Alert") > **[!UICONTROL View Custom Alerts]**, which opens to the [!UICONTROL Alert Templates] tab.

1. (Optional) Filter the list to include alerts for a specific entity type, or search for a text string within the template name. Search queries aren't case-sensitive.

1. Next to the template name, click ![Edit](/help/search-social-commerce/assets/edit-new.png "Edit").

1. In the [!UICONTROL Edit Custom Alert] form, edit the [alert settings](#alert-template-settings), including the **[!UICONTROL Alert name]** and the settings under **[!UICONTROL Alert me when]**, **[!UICONTROL Data Window]**, and **[!UICONTROL Notify me]**.

   You can't change the monitored entity type when editing an alert template.

1. Click **[!UICONTROL Update Alert]**.

## Pause a custom alert template {#alert-template-pause}

1. In the upper right, click ![Custom Alert](/help/search-social-commerce/assets/custom-alert.png "Custom Alert") > **[!UICONTROL View Custom Alerts]**, which opens to the [!UICONTROL Alert Templates] tab.

1. (Optional) Filter the list to include alerts for a specific entity type, or search for a text string within the template name. Search queries aren't case-sensitive.

1. In the template row, select *[!UICONTROL Paused]*.

## Activate a custom alert template {#alert-template-activate}

1. In the upper right, click ![Custom Alert](/help/search-social-commerce/assets/custom-alert.png "Custom Alert") > **[!UICONTROL View Custom Alerts]**, which opens to the [!UICONTROL Alert Templates] tab.

1. (Optional) Filter the list to include alerts for a specific entity type, or search for a text string within the template name. Search queries aren't case-sensitive.

1. In the template row, select *[!UICONTROL Active]*.

## Delete a custom alert template {#alert-template-delete}

You can delete only the alert templates that you created.

1. In the upper right, click ![Custom Alert](/help/search-social-commerce/assets/custom-alert.png "Custom Alert") > **[!UICONTROL View Custom Alerts]**, which opens to the [!UICONTROL Alert Templates] tab.

1. (Optional) Filter the list to include alerts for a specific entity type, or search for a text string within the template name. Search queries aren't case-sensitive.

1. In the template row, click ![Delete](/help/search-social-commerce/assets/delete-new.png "Delete").

1. In the confirmation message box, click **[!UICONTROL Delete]**.

## Custom alert template settings {#alert-template-settings}

| Section | Parameter | Description |
|--- |--- |--- |
|  | [!UICONTROL Alert name] | A unique name for the alert. It must include at least five characters. |
|  | [!UICONTROL What entity to monitor?] | (New alert templates only) The entity type to be evaluated: <i>[!UICONTROL Portfolio]</i>, <i>[!UICONTROL Campaign]</i>, <i>[!UICONTROL Ad Group]</i>, <i>[!UICONTROL Keyword]</i>, <i>[!UICONTROL Ad]</i>, <i>[!UICONTROL Account]</i>, or <i>[!UICONTROL Product Group]</i>. |
| [!UICONTROL Alert me when] | \[Defined conditions\] | The conditions for triggering the alert at the time specified under [!UICONTROL Notify me]. The available columns vary by the entity type. All conditions are joined using the Boolean function AND, which means that all specified conditions must be met.<ul><li><p>To define a condition, do the following:</p><ol><li><p>In the [!UICONTROL Select Condition] menu, select a column name. Optionally type a text string to filter the column names.</p></li><li><p>Define the condition on the column:</p><ul><li><p>(Conditions without input fields) Click ![Down arrow](/help/search-social-commerce/assets/arrow-down-expand.png "Down arrow") next to the second menu, and then select the check boxes next to each value to include.</p></li><li><p>(All other conditions with input fields) Select an operator from the second menu, and then enter the applicable value.</p><p>For example, if you've selected the [!UICONTROL Clicks] column and want to return only rows with more than 100 clicks, then select [!UICONTROL greater than] and enter 100 in the input field.</p><p>Depending on the data type, available operators may include <i>[!UICONTROL greater than]</i>, <i>[!UICONTROL less than]</i>, <i>[!UICONTROL equals]</i>, <i>[!UICONTROL contains]</i>, <i>[!UICONTROL doesn't contain]</i>, <i>[!UICONTROL starts with]</i>, <i>[!UICONTROL ends with]</i>, <i>[!UICONTROL no value]</i>, <i>[!UICONTROL has value]</i>, <i>[!UICONTROL before]</i>, <i>[!UICONTROL after]</i>, or <i>[!UICONTROL no date]</i>.</p><p>For supported numeric metrics, you can also select [!UICONTROL increases by] or [!UICONTROL decreases by] to compare performance across date ranges. These operators aren't available for properties such as [!UICONTROL Budget]. Enter a positive amount to identify an increase or decrease of at least that amount, and select the [!UICONTROL Date comparison format] described below.</p><p>**Note:** Text values aren't case-sensitive. For example, if you filter by campaigns with "loan" in the name, then the results could include "Consumer Loans" and "loan applications."</p></li></ul></li></ol></li><li><p>To add another condition, click [!UICONTROL Add Condition] and define the condition in the new row.</p></li><li><p>To remove a condition, click ![Delete](/help/search-social-commerce/assets/delete.png "Delete") next to the condition.</p></li></ul> |
| [!UICONTROL Alert me when] | [!UICONTROL Date comparison format] | (When at least one condition uses [!UICONTROL increases by] or [!UICONTROL decreases by]) How to express the change between the selected period and the comparison period:<ul><li><i>[!UICONTROL Variance(#)]</i> (the default): Express the change as a numeric value. Comparison condition values show a # suffix.</li><li><i>[!UICONTROL Percentage(%)]</i>: Express the change as a percentage. Comparison condition values show a % suffix.</li></ul>The selected format applies to all metrics using date comparison in the alert. It doesn't affect other conditions. Changing the format doesn't convert the values you've entered; review and adjust the comparison condition values as needed. |
| [!UICONTROL Data Window] | [!UICONTROL Select date range] | The rolling date range for which to evaluate the conditions for the alert. Metrics are evaluated in aggregate across the date range. Select a preset, from *[!UICONTROL Yesterday]* to *[!UICONTROL Last 180 Days]*, or select *[!UICONTROL Custom]* to specify a [!UICONTROL Window length] and [!UICONTROL Starting from] offset. Custom windows are relative intervals, not fixed calendar dates, and move forward as the alert runs.<br><br>For conditions that use [!UICONTROL increases by] or [!UICONTROL decreases by], Search, Social, & Commerce automatically selects the immediately preceding comparison period of the same length. For example, it compares [!UICONTROL Last 7 Days] with [!UICONTROL Previous 7 Days]. A custom window of seven days is compared with the seven days immediately before that window. |
| [!UICONTROL Data Window] | [!UICONTROL Window length] | (When [!UICONTROL Custom] is selected) The number of days in the rolling interval. Enter a whole number of at least 1. The initial value is 7 days. |
| [!UICONTROL Data Window] | [!UICONTROL Starting from] | (When [!UICONTROL Custom] is selected) The offset, in days, used to position the rolling interval. Enter a whole number of at least 1. The initial value is 1 day. Review the calculated interval shown below the custom-window fields. Saved values are restored when you edit the alert template. |
| [!UICONTROL Notify me] | [!UICONTROL Trigger frequency] | How often the alert checks for the specified conditions and, when all conditions are met, sends email notifications. Select [!UICONTROL Daily], [!UICONTROL Weekly], or [!UICONTROL Every month], and then select the applicable day and time. **Note:** This value doesn't affect the evaluation period. |
| [!UICONTROL Notify me] | [!UICONTROL Email Recipients] | (Editable only by the creator of the alert template; read-only for everyone else) Registered Search, Social, & Commerce users to which to send notifications when an alert is triggered. By default, the name for your user account is selected. Optionally add or remove users with access to the advertiser's data.<br><br>When the alert includes up to 1000 records, a CSV version of the alert is attached to the email message. |

<!-- Confirm the intended Starting from offset before adding a dated example. The current UI derives the window start by adding Window length and Starting from, rather than treating Starting from as the window's ending date. -->

<!--

Not available as of 5/22:

## Export data for triggered alerts {#alert-export-data}

You can export data for a triggered alert or data for the most recently triggered alert for an alert template as a [!DNL Microsoft Excel] workbook ([XLS](/help/search-social-commerce/glossary.md#w-x) file), a tab-separated values ([TSV](/help/search-social-commerce/glossary.md#s-t)) file, or a comma-separated values ([CSV](/help/search-social-commerce/glossary.md#c-d)) file. Downloadable reports are available for ten days after the alert is triggered and are then automatically deleted.

1. Do either of the following:

   * (To export data for the most recently triggered alert for an alert template) In the upper right, click ![Custom Alert](/help/search-social-commerce/assets/custom-alert.png "Custom Alert") > **[!UICONTROL View Custom Alerts]**, which opens to the [!UICONTROL Alert Templates] tab.

   * (To export data for a specific triggered alert) In the upper right, click ![Custom Alert](/help/search-social-commerce/assets/custom-alert.png "Custom Alert"). Click **[!UICONTROL Triggered Alerts]**.

1. In the [!UICONTROL Export] column next to the template or report name, click the name of a format, and then open or save the file according to your browser's normal procedure:

   * **[!UICONTROL XLS]:** For an [!DNL Excel] workbook with a single worksheet (XLS). The report includes one worksheet, labeled at the top with the parameters, with one row for each included component when data for the component is available. Rows with no data are omitted. Basic reports include a total for each numeric column.

   * **[!UICONTROL TSV]:** For a TSV file. The report includes the parameters and one row for each included component.

   * **[!UICONTROL CSV]:** For a CSV file. The report includes the parameters and one row for each included component.

-->
