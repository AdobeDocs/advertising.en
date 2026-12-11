---
title: Implement [!DNL Microsoft Advertising] shopping campaigns
description: Learn about the workflow for setting up [!DNL Microsoft Advertising] shopping campaigns.
exl-id: fd10237b-864d-4808-8644-3fcb18edebde
feature: Search Campaign Management
TQID: 'https://experienceleague.adobe.com/2SXWaNmPPcXmljB2DUKq9DNWgPv9Qb-0t3SJcdO6aR8'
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
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
---
# Implement [!DNL Microsoft Advertising] shopping campaigns

Ads in shopping campaigns use data about products in your existing [!DNL Microsoft Merchant Center] product feed, instead of keywords, to decide how and where to show your ads.

[!DNL Microsoft] shopping campaigns target the [!DNL Microsoft Advertising Shopping Network]. The settings for shopping campaigns include a specified country in which the products are sold and a priority ([!DNL High], [!DNL Medium], or [!DNL Low]). You can optionally filter your inventory to advertise products with specific attributes, and target or exclude specific locations and device types.

You can control which products are shown with your shopping ads by setting up multi-level *[product groups](/help/search-social-commerce/manage/product-groups-manage.md)* at the ad group level. Product groups are based on any product attributes (category, product type, brand, condition, product ID, and custom labels), and you can create up to seven levels of product groups to include or exclude from bidding, not including "[!UICONTROL All Products]." You can set bids at the lowest level of product groups, using the same bid for all matching products. When the same product is included in more than one campaign, [!DNL Microsoft Advertising] uses the campaign-level priority first to determine which campaign (and associated bid) is eligible for the ad auction. When all of the campaigns have the same priority, the campaign with the highest bid is eligible.

## Steps to set up [!DNL Microsoft Advertising] shopping campaigns

You can set up shopping campaigns by using [inventory feed templates](/help/search-social-commerce/legacy-ui/campaign-management/inventory-feeds/inventory-feeds-about.md) for [!DNL Microsoft Advertising] (legacy UI), by using [bulksheets](/help/search-social-commerce/set-up/bulksheets/about.md), or individually. The following instructions include links to creating individual entities.

1. Set up your [!DNL Microsoft Merchant Center] account and populate it with product data.

1. [Allow Search, Social, & Commerce to download data from the [!DNL Microsoft Merchant Center] account](/help/search-social-commerce/legacy-ui/campaign-management/accounts/merchant-account-manage.md#create-merchant-account) in the legacy UI.

   To add a merchant center account, [switch to the legacy UI](/help/search-social-commerce/getting-started/ui-switch.md). In the new UI, [!UICONTROL Library] > [!UICONTROL Products] provides read-only views of existing merchant center accounts and products.

1. [Create a campaign](/help/search-social-commerce/manage/campaigns/campaign-manage.md#campaign-create) with **[!UICONTROL Campaign Type]** set to **[!UICONTROL Shopping Network]** on the [!UICONTROL Basic Settings] tab.

1. [Create an ad group](/help/search-social-commerce/manage/ad-groups/ad-group-manage.md#ad-group-create) within the campaign, and set the default **[!UICONTROL Bid]** on the [!UICONTROL Budget Options] tab.

   You can override the default bid for individual product groups.

1. Create product groups for the ad group:

   1. [Create an "[!UICONTROL All Products]" product group](/help/search-social-commerce/manage/product-groups-manage.md#product-group-create-all-products).
   
   1. (Optional) [Create child product groups](/help/search-social-commerce/manage/product-groups-manage.md#product-group-create-child).

   1. (Optional) Create [product ads](/help/search-social-commerce/manage/ads/ad-manage.md#ad-create) with [promotion lines to potentially include in each shopping ad](/help/search-social-commerce/manage/ads/ad-settings-microsoft-product.md) within the ad group.

      Microsoft Advertising dynamically generates the ad copy and the landing page URL for each ad.

      >[!NOTE]
      >
      >Even if the ad group doesn't include ad entities, [!DNL Microsoft Advertising] still displays ads for the products.

1. (Optional) To track clicks on the ad, create a tracking URL using the [tracking template format for shopping ads](/help/search-social-commerce/tracking/formats-click-tracking-microsoft.md). The best practice is to add the tracking URL to **[!UICONTROL Tracking Template]** in the account, campaign, or product group settings. For easier maintenance, add it at the highest level possible.

   Alternately, you can add the tracking URL to the product data within the [!DNL Microsoft Merchant Center] account. To do so, include the tracking URL, together with the value in the "link" or "mobile_link" field, as appropriate, in a custom column "[bingads_redirect](https://help.ads.microsoft.com/#apex/3/en/51084)" within the product feed. The value in the "bingads_redirect" field replaces the values in the "link" and "mobile_link" fields. URLs generated using this method don't include any tracking parameters specified in the Search, Social, & Commerce account or campaign settings.

1. Monitor performance by [generating](/help/search-social-commerce/reports/management/report-manage.md) the "[[!UICONTROL Product Group Report]](/help/search-social-commerce/reports/management/basic-advanced/product-group-report.md)."

1. As necessary:

   1. [Edit the campaign settings](/help/search-social-commerce/manage/campaigns/campaign-manage.md#campaign-edit) to adjust the campaign budget.
   
      If the campaign is part of a portfolio, then the portfolio setting "[!UICONTROL Auto adjust campaign budget limits]" allows Search, Social, & Commerce to optimize the budgets for all campaigns in the portfolio.

   1. [Adjust the maximum bid for existing product groups](/help/search-social-commerce/manage/product-groups-manage.md#node-edit-maxcpc), [delete product groups](/help/search-social-commerce/manage/product-groups-manage.md#node-delete) for which you no longer want to create ads, or add a [new "[!UICONTROL All Products]" product group](/help/search-social-commerce/manage/product-groups-manage.md#product-group-create-all-products) or [new child product groups](/help/search-social-commerce/manage/product-groups-manage.md#product-group-create-child) to create ads for additional products.

>[!NOTE]
>
>* See the required fields for managing [!DNL Microsoft Shopping] campaigns and product groups using [bulksheets](/help/search-social-commerce/set-up/bulksheets/bulksheet-data-formats/bulksheet-data-microsoft.md) and [inventory feed templates](/help/search-social-commerce/legacy-ui/campaign-management/inventory-feeds/ad-templates/template-microsoft-shopping.md) (legacy UI).
>* For more information about [!DNL Microsoft Shopping] campaigns, see the [[!DNL Microsoft Advertising] documentation](https://help.ads.microsoft.com/#apex/3/en/50903).
