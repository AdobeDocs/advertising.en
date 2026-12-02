---
title: Manage [!DNL ChatGPT Ads] conversational ad campaigns
description: Learn how to create and manage [!DNL ChatGPT Ads] campaigns, ad groups, and chat card ads, a beta feature that places ads inside AI assistant conversations.
product_v2:
  - id: a829a185-511f-4bf8-8dcf-9e684f8011cf
    internal-label: Advertising
feature_v2:
  - id: ee30758d-9ffe-4cd7-8f26-0d4394f041f6
    internal-label: Demand Side Platform
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
---
# Manage [!DNL ChatGPT Ads] conversational ad campaigns, ad groups, and ads

*Beta feature*

Manage [!DNL ChatGPT Ads] campaigns, ad groups, and chat card ads within a [conversational ads account](account-manage.md).

You're billed for [!DNL ChatGPT Ads] usage at the end of the month with your other invoices. For billing questions, contact your Adobe Account Team.

## The [!UICONTROL Conversational Ads Beta] > [!UICONTROL Campaigns] view {#campaign-views-about}

The [!UICONTROL Conversational Ads Beta] > [!UICONTROL Campaigns] view includes three tabs: [!UICONTROL Campaigns], [!UICONTROL Ad Groups], and [!UICONTROL Ads]. Each tab lists the campaigns, ad groups, or ads for the selected account, along with performance data for the selected date range. Performance data at the campaign, ad group, and ad level includes [!UICONTROL Impressions], [!UICONTROL Clicks], [!UICONTROL Conversions], [!UICONTROL Media Cost], [!UICONTROL Total Cost], [!UICONTROL CTR], [!UICONTROL Avg CPC], and [!UICONTROL Avg CPM].

[!UICONTROL Media Cost] is the media spend. [!UICONTROL Total Cost] includes media spend, [!DNL Adobe] technology fees, and estimated tax. Cost values are in the [!DNL ChatGPT Ads] account's currency.

### Available actions

<!-- * [Refresh information about your campaigns](#refresh) -- Add topic below. -->

* [Create](#campaign-create) or [edit](#campaign-edit) a campaign

* [Create](#ad-group-create) or [edit](#ad-group-edit) an ad group for an existing campaign

* [Create](#ad-create) or [edit](#ad-edit) an ad for an existing ad group

* [Activate or pause a campaign, ad group, or ad](#pause-activate)

* [Archive a campaign, ad group, or ad](#archive)

* [Drill down from campaigns to ad groups and ads](#drill-down)

* [Refresh the campaign, ad group, or ad list](#refresh)

## Campaigns

### Create a [!DNL ChatGPT Ads] conversational ad campaign {#campaign-create}

When you create a campaign, you can optionally create its first ad group and ad. Each step creates that entity as soon as you click **[!UICONTROL Next]**, so you can't go back to a previous step&mdash;if you need to change something afterward, edit it once the wizard is closed.

For a campaign with the [!UICONTROL Conversions] objective, first [create a conversion event](conversion-event-create.md) for the account.

1. In the main menu, click **[!UICONTROL Conversational Ads Beta]**.

1. In the submenu, click the **[!UICONTROL Campaigns]** tab.

1. In the upper right, select an advertiser and a [!DNL ChatGPT Ads] account.

1. In the upper right, click **[!UICONTROL Create] > [!UICONTROL Campaign]**.

1. Specify the [campaign settings](#campaign-settings).

1. Click **[!UICONTROL Next]** to save the campaign settings.

1. Do any of the following:

   * If you don't want to create an ad group for the campaign, then click **[!UICONTROL Close]**.

     >[!TIP]
     >
     >To create an ad group or ad later, see "[Create an ad group](#ad-group-create)" or "[Create an ad](#ad-create)."

   * (Optional) Create an ad group:
   
     1. Specify the [ad group settings](#ad-group-settings).
     
     1. Click **[!UICONTROL Next]** to save the ad group settings.

     1. (Optional) If you don't want to create an ad for the campaign, then click **[!UICONTROL Close]**.

   * (Optional after you've created an ad group) Create an ad:

     1. Specify the [ad settings](#ad-settings).
     
     1. Click **[!UICONTROL Create ad]**.

### Edit [!DNL ChatGPT Ads] conversational ad campaign settings {#campaign-edit}

1. In the main menu, click **[!UICONTROL Conversational Ads Beta]**.

1. In the submenu on the left, click **[!UICONTROL Campaigns]**.

1. In the upper right, select an advertiser and a [!DNL ChatGPT Ads] account.

1. (If necessary) Above the data table, click the **[!UICONTROL Campaigns]** tab.

1. Hold the cursor over the row and click **[!UICONTROL ...] > [!UICONTROL Edit]**.

1. Edit the [campaign settings](#campaign-settings).

1. Click **[!UICONTROL Save]**.

### [!DNL ChatGPT Ads] conversational ad campaign settings {#campaign-settings}

**[!UICONTROL Campaign name]:** A unique name for the campaign. The name must include at least three characters.

**[!UICONTROL Campaign type]:** (Read-only) *Standard* is the only available type.

**[!UICONTROL Objective]:** The metric on which to focus the campaign: *Reach*, *Clicks*, or *Conversions*. The objective determines the available [ad group bid strategies](#ad-group-settings). You can't change the objective after you create the campaign.

**[!UICONTROL Billing event]:** (Campaigns with the [!UICONTROL Conversions] objective only) How you're charged: *Clicks (CPC)* (the default) or *Impressions (CPM)*. You can't change the billing event after you create the campaign. Campaigns with the [!UICONTROL Reach] objective are billed for impressions, and campaigns with the [!UICONTROL Clicks] objective are billed for clicks.

**[!UICONTROL Conversion event]** or **[!UICONTROL Conversion events]:** The account's [conversion events](conversion-event-create.md) to use for the campaign:

* Campaigns with the [!UICONTROL Conversions] objective require one event to optimize toward. You can't change the event after you create the campaign.

* Campaigns with the [!UICONTROL Reach] or [!UICONTROL Clicks] objective can optionally track multiple events. You can change the selected events later.

**[!UICONTROL Enable Tracking]:** Whether to enable landing page suffix-based tracking for the campaign. New campaigns use the [account's tracking setting](account-manage.md#account-settings) by default. You can change the tracking setting for an individual campaign.

When you enable tracking, DSP manages the `ef_id` tracking parameter in the landing page suffix that it sends to [!DNL OpenAI]. For accounts with an Adobe Analytics integration, DSP also manages the AMO ID (`s_kwcid`) parameter. For Adobe Analytics measurement, you can confirm the [!DNL Analytics] report suites to which the [!DNL ChatGPT Ads] account data is sent in [the account settings](account-manage.md#account-settings).

The [!UICONTROL Enable Tracking] setting is separate from the [!DNL OpenAI] tracking pixel and conversion events.

**[!UICONTROL Landing page suffix]:** (Optional) Additional parameters to append to the landing page URL, such as `utm_source=chatgpt&utm_medium=cpc`. Enter parameters as `key=value` pairs separated by `&`, without a leading `?` or `&` and without spaces.

**[!UICONTROL Locations]:** (Optional) One or more countries, states, or cities to target. To target all supported locations except any exclusions, leave this setting empty. To find a location, enter at least two characters in the name, and then select the location in the search results.

**[!UICONTROL Excluded locations]:** (Optional) One or more countries, states, or cities in which you don't want to run ads. Search for and select locations in the same way as for [!UICONTROL Locations].

**[!UICONTROL Platforms]:** The platforms on which to run ads: *Android app*, *Android web*, *Desktop web*, *iOS app*, and *iOS web*. All platforms are selected by default. Select at least one platform.

**[!UICONTROL Include audience]:** (Optional) One or more [custom audiences](audience-manage.md) to target. Only ready audiences with at least 25,000 matched users can be included.

**[!UICONTROL Exclude audience]:** (Optional) One or more [custom audiences](audience-manage.md) to exclude. Audiences must be ready, but there's no minimum matched-user count for exclusions. You can't both include and exclude the same audience.

**[!UICONTROL Budget type]:** *Daily budget* or *Lifetime budget*.

**[!UICONTROL Budget]:** The budget for the specified budget type, in the account's currency. The value must be greater than zero (0).

**[!UICONTROL Start date]:** The date the campaign starts, in the account's timezone.

**[!UICONTROL Set an end date]:** (Optional) Allows you to specify an end date for the campaign. When you select this option, specify the **[!UICONTROL End date]**.

## Ad groups

### Create a [!DNL ChatGPT Ads] ad group for an existing campaign {#ad-group-create}

1. In the main menu, click **[!UICONTROL Conversational Ads Beta]**.

1. In the submenu, click the **[!UICONTROL Campaigns]** tab.

1. In the upper right, select an advertiser and a [!DNL ChatGPT Ads] account.

1. In the upper right, click **[!UICONTROL Create] > [!UICONTROL Ad Group]**.

1. Specify the [ad group settings](#ad-group-settings), including the parent campaign.

1. Click **[!UICONTROL Create ad group]**.

## Edit a [!DNL ChatGPT Ads] ad group {#ad-group-edit}

1. In the main menu, click **[!UICONTROL Conversational Ads Beta]**.

1. In the submenu on the left, click **[!UICONTROL Campaigns]**.

1. In the upper right, select an advertiser and a [!DNL ChatGPT Ads] account.

1. Above the data table, click the **[!UICONTROL Ad Groups]** tab.

1. Hold the cursor over the row and click **[!UICONTROL ...] > [!UICONTROL Edit]**.

1. Edit the [ad group](#ad-group-settings) settings.

1. Click **[!UICONTROL Save]**.

### [!DNL ChatGPT Ads] ad group settings {#ad-group-settings}

**[!UICONTROL Parent campaign]:** (Ad groups for existing campaigns only) The campaign to which the ad group belongs.

**[!UICONTROL Ad group name]:** A unique name for the ad group. The name must include at least three characters.

**[!UICONTROL Bid strategy]:** (Campaigns with the [!UICONTROL Clicks] or [!UICONTROL Conversions] objective only) How bids are set:

* **[!UICONTROL Autobid]:** (The default for new ad groups) Automatically sets bids to get the most clicks or conversions, depending on the campaign objective, within the campaign budget.

* **[!UICONTROL Target CPC]:** (Campaigns with the [!UICONTROL Clicks] objective only) Optimizes toward an average cost per click.

* **[!UICONTROL Target CPA]:** (Campaigns with the [!UICONTROL Conversions] objective only) Optimizes toward an average cost per conversion.

Existing ad groups that use a manual maximum bid also show [!UICONTROL Manual: Max bid]. The bid amount is read-only and is kept unless you switch to [!UICONTROL Autobid], [!UICONTROL Target CPC], or [!UICONTROL Target CPA], as applicable.

**[!UICONTROL Target CPC]** or **[!UICONTROL Target CPA]:** (When you select a target bid strategy) The average amount you want to pay per click or conversion, in the account's currency. The value must be greater than zero (0). Individual clicks or conversions may cost more or less than the target; the target isn't a maximum bid.

**[!UICONTROL Maximum CPM bid]:** (Campaigns with the [!UICONTROL Reach] objective only) The maximum amount you'll pay for 1,000 impressions, in the account's currency. The value must be greater than zero (0). Higher bids may win more auctions.

**[!UICONTROL Context hints]:** (Optional) A description of the conversations, topics, or keywords for which your products or services are relevant. These hints guide matching but aren't exact-match targeting rules.

## Ads

### Create a [!DNL ChatGPT Ads] chat card ad for an existing ad group {#ad-create}

1. In the main menu, click **[!UICONTROL Conversational Ads Beta]**.

1. In the submenu, click the **[!UICONTROL Campaigns]** tab.

1. In the upper right, select an advertiser and a [!DNL ChatGPT Ads] account.

1. In the upper right, click **[!UICONTROL Create] > [!UICONTROL Ad]**.

1. Specify the [ad settings](#ad-settings), including the parent campaign and ad group.

1. Click **[!UICONTROL Create ad]**.

## Edit a [!DNL ChatGPT Ads] chat card ad {#ad-edit}

1. In the main menu, click **[!UICONTROL Conversational Ads Beta]**.

1. In the submenu on the left, click **[!UICONTROL Campaigns]**.

1. In the upper right, select an advertiser and a [!DNL ChatGPT Ads] account.

1. Above the data table, click the **[!UICONTROL Ads]** tab.

1. Hold the cursor over the row and click **[!UICONTROL ...] > [!UICONTROL Edit]**.

1. Edit the [ad](#ad-settings) settings.

1. Click **[!UICONTROL Save]**.

### [!DNL ChatGPT Ads] chat card ad settings {#ad-settings}

**[!UICONTROL Parent campaign]** and **[!UICONTROL Parent ad group]:** (Ads in existing ad groups only) The campaign and ad group to which the ad belongs.

**[!UICONTROL Ad name]:** A unique name for the ad. The name must include at least three characters.

**[!UICONTROL Ad URL (Link)]:** The landing page URL, starting with `http://` or `https://`.

**[!UICONTROL Title (headline)]:** The ad headline. The title must be between 3-50 characters. **Note:** The title may be truncated in some placement types.

**[!UICONTROL Description]:** The body text of the ad. The description must be between 3-100 characters.

**[!UICONTROL Ad image]:** A JPG or PNG image to include in the ad. To upload an image, click (new ads) **[!UICONTROL Upload image (PNG/JPG)]** or **[!UICONTROL Change image]**, and then locate and select a file on your device or network.

**[!UICONTROL Preview]:** A preview of the ad, based on the ad settings.

## Activate or pause a [!DNL ChatGPT Ads] campaign, ad group, or ad {#pause-activate}

1. In the main menu, click **[!UICONTROL Conversational Ads Beta]**.

1. In the submenu on the left, click **[!UICONTROL Campaigns]**.

1. In the upper right, select an advertiser and a [!DNL ChatGPT Ads] account.

1. On the **[!UICONTROL Campaigns]**, **[!UICONTROL Ad Groups]**, or **[!UICONTROL Ads]** tab, find the row.

1. In the **[!UICONTROL Active]** column, do one of the following:

   * To activate a paused item, turn on the toggle (to the right).

   * To pause an active item, turn off the toggle (to the left).

## Archive a [!DNL ChatGPT Ads] campaign, ad group, or ad {#archive}

Archiving permanently removes the campaign, ad group, or ad from the [!UICONTROL Conversational Ads] views.

1. In the main menu, click **[!UICONTROL Conversational Ads Beta]**.

1. In the submenu on the left, click **[!UICONTROL Campaigns]**.

1. In the upper right, select an advertiser and a [!DNL ChatGPT Ads] account.

1. On the **[!UICONTROL Campaigns]**, **[!UICONTROL Ad Groups]**, or **[!UICONTROL Ads]** tab, hold the cursor over the row and click **[!UICONTROL ...] > [!UICONTROL Archive]**.

## Drill down from [!DNL ChatGPT Ads] campaigns to ad groups and ads {#drill-down}

* Click a campaign row to view only its ad groups on the **[!UICONTROL Ad Groups]** tab, or click an ad group row to view only its ads on the **[!UICONTROL Ads]** tab.

To remove the filter and see all rows in the view, click **X** in the filter above the data table.

## Refresh the campaign, ad group, or ad list {#refresh}

Redisplay the list of campaigns, ad groups, or ads when other users may have made changes or additions.

1. In the main menu, click **[!UICONTROL Conversational Ads Beta]**.

1. In the **[!UICONTROL Campaigns]**, **[!UICONTROL Ad Groups]**, or **[!UICONTROL Ads]** view, click **[!UICONTROL Refresh]** above the data table.

>[!MORELIKETHIS]
>
>* [About [!DNL ChatGPT Ads] in DSP](about.md)
>* [Manage conversational ad accounts](account-manage.md)
>* [Create a conversion event](conversion-event-create.md)
>* [Manage custom audiences](audience-manage.md)
>* [View change history](change-history-view.md)
