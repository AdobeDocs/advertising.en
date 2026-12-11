---
title: Implement [!DNL Google Ads] dynamic search ads
description: Learn about the workflow for setting up [!DNL Google Ads] dynamic search ads.
exl-id: 69e5069f-3f82-4ee3-841a-0c1292677223
feature: Search Campaign Management
TQID: 'https://experienceleague.adobe.com/2HsYFUdcvlEr9-LZHMtgS07jZ5A0DOMEj-byGZlf6aE'
product_v2:
  - id: a829a185-511f-4bf8-8dcf-9e684f8011cf
    internal-label: Advertising
feature_v2:
  - id: 76ac9ff6-5d89-5acb-bc0b-875761bb3320
    internal-label: Search Campaign Management
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
---
# Implement [!DNL Google Ads] dynamic search ads

*[!DNL Google Ads] search-only campaigns with creative-level or keyword- and creative-level tracking only*

Dynamic search ads use content from your website, instead of keywords, to decide when to show your ads. You can define the pages in your websites whose content is used to target your dynamic search ads by either setting up separate dynamic search targets for the ad group or choosing a campaign-level setting to target your ads using your website contents.

You can set up dynamic search ads either individually or by using bulksheets. The following instructions include links to creating individual entities. 

## Steps to set up [!DNL Google Ads] dynamic search ads

1. [Create a campaign](/help/search-social-commerce/manage/campaigns/campaign-manage.md#campaign-create) for dynamic search ads:

   1. On the [!UICONTROL Budget Options] tab, initially set the campaign budget to 10% of your daily search campaign spend.
   
      You can later increase the budget after the ads prove their value.

   1. (If you want [!DNL Google Ads] to show your dynamic search ads based on the content of your website) Specify the root domain in **[!UICONTROL Website Domain]** and the language for the domain in **[!UICONTROL DSA Language]** on the [!UICONTROL DSA Options] tab.

      >[!NOTE]
      >
      >Your domain must be indexed by the [!DNL Google Ads] organic search index to be targeted. Also, if the domain contains pages in multiple languages and you want to target all of them, create a separate campaign for each language.
   
      If you don't use your website domain to target your ads, then create dynamic search targets (see Step 4) for each ad group. You can create the targets [individually](/help/search-social-commerce/targeting/dynamic-search-target-manage.md#auto-target-create) or using [bulksheets](/help/search-social-commerce/set-up/bulksheets/about.md).

   1. On the [!UICONTROL Basic Settings] tab, set **[!UICONTROL Campaign Type]** to **[!UICONTROL Search Network Only]** (not the display network).
   
   1. (Optional) Exclude keywords in **[!UICONTROL Negative Keywords]** on the [!UICONTROL Additional Campaign Information] tab.
   
   1. (Optional) Configure a campaign-level **[!UICONTROL Tracking Template]** on the [!UICONTROL URL Options] tab, which overrides the account-level tracking template but can be overridden at the lower levels.
   
      (Advertisers with Adobe Analytics without server-side tracking) To include tracking for the data feed from Search, Social, & Commerce to [!DNL Analytics], add the AMO ID tracking code to the account-level [!UICONTROL Landing Page Suffix], which appends the code to the final URL. Lower-level suffixes override the account-level suffix, so include the AMO ID in any overriding suffix. See "[Adobe Advertising IDs used by [!DNL Analytics]](/help/integrations/analytics/ids.md)."

1. [Create an ad group](/help/search-social-commerce/manage/ad-groups/ad-group-manage.md#ad-group-create) within the campaign, including the following steps:

   1. On the [!UICONTROL Ad Group Details] tab, set **[!UICONTROL Ad Group Type]** to **[!UICONTROL Search Dynamic]**.
   
   1. On the [!UICONTROL Budget Options] tab, set the default **[!UICONTROL Bid]** for all ads.
   
      You can override the default bid for individual dynamic search targets, if you configure them.

   1. (Optional) Configure an ad group-level **[!UICONTROL Tracking Template]** on the [!UICONTROL URL Options] tab, which overrides any tracking templates at higher levels but can be overridden at the ad level.

1. [Create each dynamic search ad](/help/search-social-commerce/manage/ads/ad-manage.md#ad-create) within the ad group.

   Select the network, account, campaign, ad group, and ad type in [!UICONTROL Basic Settings], and then specify the [expanded dynamic search ad settings](/help/search-social-commerce/manage/ads/ad-settings-google-dsa.md).

   [!DNL Google Ads] dynamically generates the headline, the display URL, and the landing page URL for each ad. You can optionally add redirects and tracking to the ad-level **[!UICONTROL Tracking Template]** in [!UICONTROL Tracking URL], which overrides tracking templates at higher levels.

1. (Required when you don't include the root domain and the language for the domain on the [!UICONTROL DSA Options] tab of the campaign settings; optional otherwise) [Create dynamic search targets](/help/search-social-commerce/targeting/dynamic-search-target-manage.md#auto-target-create) for the ad group. You can optionally override the ad group-level bid with target-level bids.

   The targets define whether the ad network uses all or a subset of the pages in your website to target your dynamic search ads. To best track performance, configure your campaign with one ad group per dynamic search target, and include an ad group that targets all criteria.

1. As necessary, [edit the campaign settings](/help/search-social-commerce/manage/campaigns/campaign-manage.md#campaign-edit) to adjust the campaign budget and to refine traffic by excluding additional keywords from the campaign.
