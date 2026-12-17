---
title: Implement [!DNL Google Ads] performance max campaigns
description: Learn about the workflow for setting up [!DNL Google Ads] performance max campaigns.
exl-id: 4208774c-e4dd-499d-987e-933fe073c04f
feature: Search Campaign Management
TQID: 'https://experienceleague.adobe.com/2vNnyo0W66ZuIZ3cY1nlSYWTjEPOiNXkc-ppbuxNMnI'
product_v2:
  - id: a829a185-511f-4bf8-8dcf-9e684f8011cf
    internal-label: Advertising
feature_v2:
  - id: 76ac9ff6-5d89-5acb-bc0b-875761bb3320
    internal-label: Search Campaign Management
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
---
# Implement [!DNL Google Ads] performance max campaigns

In [!DNL Google Ads] performance max campaigns, you don't set up ad groups, ads, or keywords. Instead, within the campaign settings, you specify one or more asset groups, which include headlines, descriptions, and uploaded images, logos, and [!DNL YouTube videos]. [!DNL Google Ads] automatically combines the assets to serve ads based on the channel (such as [!DNL YouTube], [!DNL Gmail], or [!DNL Search]).

You can view your existing performance max campaigns, with performance data in table and trend chart format, in the [!UICONTROL Manage] > [!UICONTROL Campaigns] view. Campaign-level performance data is also available in reports and in Adobe Analytics (for advertisers with an [Analytics integration](/help/integrations/analytics/overview.md)). Asset group performance data is available in the "[[!UICONTROL Google Asset Group Performance Report]](/help/search-social-commerce/reports/management/specialty/google-asset-group-performance-report.md)." To view performance data for performance max campaigns in [!DNL Analytics], the campaign must use the [upgraded AMO ID tracking code](https://experienceleague.adobe.com/en/docs/analytics/components/dimensions/amo-id#dimension-items) (which tracks the campaign ID and ad group ID).

>[!NOTE]
>
>* You can upload images and logos or select them from your [!UICONTROL Asset Library]. Links to [!DNL Google Merchant Center] product feeds aren't supported.
>* Only required settings are available. For optional settings, log in to the [!DNL Google Ads] editor.
>* Support for listing groups isn't available. To manage and view data for listing groups, log in to the [!DNL Google Ads] editor.

## Steps to set up [!DNL Google Ads] performance max campaigns

You can set up performance max campaigns individually from the [!UICONTROL Manage] > [!UICONTROL Campaigns] view.

1. [Create a campaign](/help/search-social-commerce/manage/campaigns/campaign-manage.md#campaign-create) with **[!UICONTROL Campaign Type]** set to **[!UICONTROL Performance Max]** on the [!UICONTROL Basic Settings] tab.

   Specify the settings on the [!UICONTROL Campaign Details], [!UICONTROL Budget Options], [!UICONTROL Campaign Targeting], and [!UICONTROL URL Options] tabs. On the [!UICONTROL Additional Campaign Information] tab, optionally enter **[!UICONTROL Negative Keywords]**, enter **[!UICONTROL Negative Websites]**, and/or override the **[!UICONTROL Campaign Tracking]** options.

1. In the [!UICONTROL Asset Groups] section within the campaign settings, create asset groups and specify assets for the campaign:

   1. Specify the settings for the first asset group, including images, logos, and optional [!DNL YouTube] videos. You can upload images and logos or select them from your [!UICONTROL Asset Library]; for videos, you can enter URLs or select videos from your [!UICONTROL Asset Library].
   
      See [descriptions of the asset group settings](/help/search-social-commerce/manage/campaigns/campaign-settings-google.md) to understand the requirements and specifications.

   1. Add additional asset groups as needed.

1. Click **[!UICONTROL Review and Save]**, review the settings, and then click **[!UICONTROL Create]**.

1. (Optional) Add the campaign to a hybrid portfolio for optimization.

## Best practices

* Organize each asset group around a common theme, such as a product category or service type. You can combibe assets in the same group to create an ad, so make sure they work together. Provide a variety of high-quality text, image, and video assets to support more ad formats and inventory. See the [!DNL Google Ads] help "[How asset groups work](https://support.google.com/google-ads/answer/10724748?hl=en)."

* Run new campaigns for at least six weeks to give [!DNL Google Ads] machine learning time to gather data and optimize performance before evaluating results. Avoid frequent changes to budgets, bid strategies, or campaign status during this initial learning period. See the [!DNL Google Ads] help "[Optimization tips for Performance Max campaign for all business types](https://support.google.com/google-ads/answer/11385582?hl=en)."

## Interaction with search campaigns

Performance max campaigns complement keyword-based search campaigns. [!DNL Google Ads] determines which eligible ad serves when multiple campaigns in the same account can match a search:

* An eligible exact match keyword that's identical to the search term has priority over performance max campaigns. This isn't a blanket preference for search keywords of every match type.

* Identical phrase and broad match keywords and performance max search themes have the next level of priority. For candidates that aren't identical to the search term, [!DNL Google Ads] considers relevance. When candidates have equal priority, the ad with the highest ad rank is prioritized.

* For searches eligible for both [!DNL AI Max] search term matching and performance max, [!DNL Google Ads] uses ad rank to select the ad that serves.

These preferences depend on eligibility. Budget restrictions, targeting, low search volume, or disapproved ads or landing pages can prevent a search campaign from serving. The preferences also don't apply to shopping ad formats.

For details and exceptions, see the [!DNL Google Ads] help "[About ad group and asset group prioritization within a Google Ads account](https://support.google.com/google-ads/answer/2756257?hl=en)" and "[Frequently asked questions about AI Max for Search campaigns](https://support.google.com/google-ads/answer/15913066?hl=en)."

## Performance max for travel goals in [!DNL Google Ads]

[!DNL Google Ads] also offers performance max for travel goals to help hotels drive bookings across its advertising channels. These campaigns use property-specific asset groups and can suggest images, headlines, descriptions, and URLs from hotel data. You can create property lists in [!DNL Google Ads] or link an existing [!DNL Hotel Center] account, and use property-specific reporting to evaluate each hotel's performance. Set up travel goal campaigns directly within [!DNL Google Ads]. For property-specific setup and reporting, see the [!DNL Google Ads] help "[About Performance Max for travel goals](https://support.google.com/google-ads/answer/12200336?hl=en)" and "[About travel goals onboarding](https://support.google.com/google-ads/answer/12415140?hl=en)."
