---
title: '[!DNL ChatGPT Ads] campaign settings'
description: Reference the settings for [!DNL ChatGPT Ads] campaigns.
feature: Search Campaign Management
product_v2:
  - id: a829a185-511f-4bf8-8dcf-9e684f8011cf
    internal-label: Advertising
feature_v2:
  - id: aed5e38a-3e62-42fa-8d16-cd080729b2a0
    internal-label: Search, Social, & Commerce
subfeature_v2:
  - id: f3d33161-c519-436e-bbbd-730ba428736b
    internal-label: Campaign management
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
---
# [!DNL ChatGPT Ads] campaign settings

*Ads in [!DNL ChatGPT] are a pilot feature by [!DNL OpenAI]*

## [!UICONTROL Basic Settings] tab

*New campaigns only*

**[!UICONTROL Network]:** The ad network.

**[!UICONTROL Account]:** The ad network account.

**[!UICONTROL Campaign Type]:** Where to place ads: the only option is *[!UICONTROL Standard]* to display ads in [!DNL ChatGPT].

## [!UICONTROL Campaign Details] tab

**[!UICONTROL Campaign Name]:** A campaign name that's unique within the account.

**[!UICONTROL Status]:** The display status of the campaign: *Active* or *Paused*. The default for new ad campaigns is *Active*.

**[!UICONTROL Objective]:** The campaign objective: *[!UICONTROL Reach]*, *[!UICONTROL Clicks]*, or *[!UICONTROL Conversions]*. The objective determines the available [ad group bidding options](/help/search-social-commerce/manage/ad-groups/ad-group-settings-chatgpt.md): target CPC bidding is supported for clicks, and target CPA bidding is supported for conversions. Target CPC and target CPA bidding aren't available for reach campaigns. You can't change the objective after you save the campaign.

**[!UICONTROL Billing Event]:** (Campaigns with the objective [!UICONTROL Conversions]) Whether you're charged based on *[!UICONTROL Impressions (CPM)]* or *[!UICONTROL Clicks (CPC)]*. The default for new campaigns is *[!UICONTROL Impressions (CPM)]*. The objective determines what the campaign optimizes for; the billing event determines how you're charged.

**[!UICONTROL Conversion events]:** Existing conversion events for the account to associate with the campaign:

* For a new campaign with the objective *[!UICONTROL Conversions]*, select exactly one event. You can't change the event after you save the campaign.

* For campaigns with the objective *[!UICONTROL Clicks]* or *[!UICONTROL Reach]*, you can optionally select multiple events.

You can [create a conversion event](/help/search-social-commerce/goals/conversions/conversion-event-chatgpt-create.md) from [!UICONTROL Goals] > [!UICONTROL Conversions] > [!UICONTROL ChatGPT Ads]. To view performance, [add conversion metrics to the campaign view](/help/search-social-commerce/common-tasks/data-views/ad-hoc-settings/column-set-edit-sort-icon.md).

**[!UICONTROL Location Targets]:** Supported user geographical locations to include as targets or exclude from the campaign. By default, all supported locations are targeted.

* To target all locations, don't select any locations.

* To include a location and its child locations, click the adjacent circle once.

* To exclude a location and its child locations, click the adjacent circle twice.

* To expand a location into its subcomponents (such as the regions, territories, or cities), click the location name.

* To search for a location, enter or paste at least the first three characters of the location in the input field.

**[!UICONTROL Platform Targets]:** (Optional) The device platforms on which ads can run: *[!UICONTROL Android app]*, *[!UICONTROL Android web]*, *[!UICONTROL Desktop web]*, *[!UICONTROL iOS app]*, and *[!UICONTROL iOS web]*. By default, all platforms are selected. To narrow targeting, remove the platforms you don't want to target. You must target at least one platform.

**[!UICONTROL Landing Page Suffix]:** (Optional) Any parameters to append to the end of landing page URLs to track information. Example: `param1=value1&param2=value2`.

**[!UICONTROL Include audience]:** (Optional) Existing [custom audiences](/help/search-social-commerce/targeting/audiences/audience-manage.md#audience-chatgpt-create) for the account whose users are eligible to see ads in the campaign. Only audiences that are ready and have at least 25,000 matched users are selectable. Audience sizes are shown as ranges, not exact counts.

**[!UICONTROL Exclude audience]:** (Optional) Existing [custom audiences](/help/search-social-commerce/targeting/audiences/audience-manage.md#audience-chatgpt-create) for the account whose users shouldn't see ads in the campaign. Only audiences that are ready are selectable. Ready audiences with fewer than 25,000 matched users can be excluded even though they can't be included.

Audiences that are still processing, have no matched users, or failed processing aren't available for inclusion or exclusion.

**[!UICONTROL Budget type]:** The type of campaign budget: *[!UICONTROL Daily budget]* or *[!UICONTROL Campaign total budget]*. You can't change the budget type after you save the campaign.

**[!UICONTROL Budget]:** The budget for the specified budget type, in the account's currency. The minimum is 25 for a daily budget or 100 for a campaign total budget.

<!-- **[!UICONTROL Start Date]:** -->

{{$include /help/_includes/start-date.md}}

<!-- **[!UICONTROL End Date]:** -->

{{$include /help/_includes/end-date.md}}

## [!UICONTROL Campaign Tracking] tab

**[!UICONTROL Enable Tracking]:** Whether to enable landing page suffix-based tracking from [!UICONTROL Search, Social, & Commerce Tracking] for the campaign. New campaigns initially use the account's tracking setting. You can change the setting for an individual campaign.

To send campaign data to [!DNL Adobe Analytics], also select the report suites on the [[!UICONTROL Set up Adobe Analytics] tab in the account settings](/help/search-social-commerce/manage/accounts/api-accounts/api-account-manage.md#adobe-analytics).

>[!MORELIKETHIS]
>
>* [Manage campaigns](campaign-manage.md)
>* [Create a [!DNL ChatGPT Ads] pixel](/help/search-social-commerce/goals/conversions/conversion-pixel-chatgpt-create.md)
>* [Create a [!DNL ChatGPT Ads] conversion event](/help/search-social-commerce/goals/conversions/conversion-event-chatgpt-create.md)
