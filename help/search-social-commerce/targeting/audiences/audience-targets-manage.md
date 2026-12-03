---
title: Manage audience targets for [!DNL Google Ads] and [!DNL Microsoft Advertising]
description: Learn how to manage audience targets and their bid adjustments for Google Ads and Microsoft Advertising.
feature: Search Campaign Management
product_v2:
  - id: a829a185-511f-4bf8-8dcf-9e684f8011cf
    internal-label: Advertising
feature_v2:
  - id: aed5e38a-3e62-42fa-8d16-cd080729b2a0
    internal-label: Search, Social, & Commerce
  - id: 76ac9ff6-5d89-5acb-bc0b-875761bb3320
    internal-label: Search Campaign Management
subfeature_v2:
  - id: f3d33161-c519-436e-bbbd-730ba428736b
    internal-label: Campaign management
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
---
# Manage audience targets for [!DNL Google Ads] and [!DNL Microsoft Advertising]

*[!DNL Google Ads] and [!DNL Microsoft Advertising] accounts only*

>[!NOTE]
>
>The procedures on this page don't apply to [!DNL ChatGPT Ads]. To target custom audiences in a [!DNL ChatGPT Ads] campaign, select them in "[!UICONTROL Include audience]" setting in the [campaign settings](/help/search-social-commerce/manage/campaigns/campaign-settings-chatgpt.md), rather than in the [!UICONTROL Targets] view.

[!DNL Google Ads] campaigns and ad groups, and [!DNL Microsoft Advertising] ad groups, can target specific [audiences](audience-manage.md) from the same ad network. The ad network determines how large an audience must be to be targetable.

An audience target associates an existing audience with a campaign or ad group. You can edit the bid adjustment and status of existing targets.

>[!NOTE]
>
>[Audience exclusions](audience-exclusions.md) always override targets.

## About the [!UICONTROL Targets] view {#audience-targets-view-about}

The [!UICONTROL Targeting] > [!UICONTROL Audiences] > [!UICONTROL Targets] view lists the audience targets in the filtered view for the selected advertiser.

Viewing the data requires the [!UICONTROL View Audiences] permission. Creating, editing, changing the status of, and deleting targets require the [!UICONTROL Edit Audience Targets] permission.

### Available actions

* [Configure audience targets](#audience-targets-create)

* [Edit audience target bid adjustments and status](#audience-targets-edit)

* [Change the status of, or delete, audience targets](#audience-targets-status)

* [Copy all data in selected rows to your clipboard](#copy-to-clipboard)

## Configure audience targets {#audience-targets-create}

Creating targets requires the [!UICONTROL Edit Audience Targets] permission.

1. In the main menu, click **[!UICONTROL Targeting] > [!UICONTROL Audiences]**, and then click the **[!UICONTROL Targets]** tab.

1. Click **[!UICONTROL Create Target]**.

1. In **[!UICONTROL Basic Settings]**, select the ad network and account.

1. Select one or more audiences from the account. You can search the list.

   [!DNL Google Ads] customer match audiences are available only for search and shopping campaigns.

1. Select at least one campaign or ad group to target:

   * To select a campaign, click the selection circle next to it in the **[!UICONTROL Campaigns]** column.

   * To select individual ad groups, click the arrow next to a campaign to display the **[!UICONTROL Adgroups]** column, and then click the selection circle next to each applicable ad group.

   * To find specific campaigns or ad groups, click the filter icon in the applicable column heading and enter search text.

   Your selections appear under **[!UICONTROL Included]** in the **[!UICONTROL Selection]** area. You can select campaigns and their ad groups independently.

1. Click **[!UICONTROL Review and Save]**.

1. Review the selections. To make changes, click **[!UICONTROL Edit]** in the applicable section.

1. Click **[!UICONTROL Create]**.

To optionally set a bid adjustment after creating the targets, [edit the targets](#audience-targets-edit).

## Edit audience target bid adjustments and status {#audience-targets-edit}

You can edit one or more audience targets at a time. Your changes apply to all selected targets.

You can also edit a single target's bid adjustment directly in the data table by clicking its value in the **[!UICONTROL Bid Adjustment]** column.

>[!NOTE]
>
>Search, Social, & Commerce automatically optimizes the bid modifier when the parent campaign uses the CPC bid strategy and is in a portfolio configured to auto-optimize bid adjustment values for audience targets. Bid modifiers for [!DNL Microsoft Advertising] dynamic remarketing audience targets aren't optimized.

1. In the main menu, click **[!UICONTROL Targeting] > [!UICONTROL Audiences]**, and then click the **[!UICONTROL Targets]** tab.

1. Select the check box next to each target to edit.

   For tips on selecting multiple rows, see "[Select multiple rows](/help/search-social-commerce/common-tasks/navigation-editing-selection/multiple-rows-select.md)."

1. In the bulk actions toolbar, click **[!UICONTROL Edit]**.

1. Edit the [audience target settings](#audience-targets-edit-settings).

   Leave a field unchanged to retain the existing value.

1. Click **[!UICONTROL Save]**.

## Change the status of, or delete, audience targets {#audience-targets-status}

You can pause an active audience target to disable bidding for that target, and later resume bidding by activating it. You can also delete active or paused targets.

1. In the main menu, click **[!UICONTROL Targeting] > [!UICONTROL Audiences]**, and then click the **[!UICONTROL Targets]** tab.

1. (Optional) Filter the list to include specific audience targets.

1. Select the check box next to each target whose status you want to change.

1. In the bulk actions toolbar, click one of the following:

   * **[!UICONTROL Activate]** to activate the selected targets.

   * **[!UICONTROL Pause]** to pause the selected targets.

   * **[!UICONTROL Delete]** to delete the selected targets.

1. In the confirmation message, click **[!UICONTROL Confirm]**.

## Copy all data in selected rows to your clipboard {#copy-to-clipboard}

Copy the visible information in selected rows, according to the applied filters and columns visible in the view. The information is saved as tab-separated values (TSV).

1. Select the check box next to each row whose data you want to copy.

1. In the bulk actions toolbar, click **[!UICONTROL Copy]**.

## Audience target settings {#audience-targets-edit-settings}

*Existing audience targets* 

**[!UICONTROL Bid Modifier]:** How to change the audience bid adjustment:

* *[!UICONTROL Set To]:* Replace the existing bid adjustment with the specified percentage.

* *[!UICONTROL Increase]:* Increase the existing value by the specified percentage.

* *[!UICONTROL Decrease]:* Decrease the existing value by the specified percentage.

For [!UICONTROL Increase] and [!UICONTROL Decrease], enter a nonnegative value.

For a set value, 0% doesn't adjust the bid. Other supported values range from -90% to 900%. For example, if the keyword-level bid is 1 USD and the audience bid adjustment is 50%, the bid for that audience increases to 1.50 USD.

**[!UICONTROL Status]:** Select **[!UICONTROL Active]** to enable bidding or **[!UICONTROL Paused]** to disable bidding for the target.

When you edit a single target, its current status is selected. When you edit multiple targets, the field initially shows **[!UICONTROL No change]**.

**[!UICONTROL Project Name]:** An optional name for the editing job, available in **[!UICONTROL ADDITIONAL DETAILS]**. A name is generated automatically, which you can change.

**[!UICONTROL Description]:** An optional description of the editing job, available in **[!UICONTROL ADDITIONAL DETAILS]**.

>[!MORELIKETHIS]
>
>* [Manage audiences](audience-manage.md)
>* [Manage audience exclusions for [!DNL Google Ads] and [!DNL Microsoft Advertising]](audience-exclusions.md)
