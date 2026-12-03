---
title: Create a conversion event for [!DNL ChatGPT Ads]
description: Learn how to create a pixel-based conversion event to track or optimize ChatGPT Ads campaigns.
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
# Create a conversion event for [!DNL ChatGPT Ads]

*Beta feature*

A conversion event defines a website action to measure for your [!DNL ChatGPT Ads] campaigns. When you configure a [campaign](campaign-manage.md#campaign-settings), you can select conversion events to define which website actions count as conversions for the campaign.

Before you create an event, [create a tracking pixel](conversion-pixel-create.md) for the same conversational ad account to use as the source of the conversion activity.

1. In the main menu, click **[!UICONTROL Conversational Ads Beta]**.

1. In the submenu, click **[!UICONTROL Conversions]**.

1. In the upper right, select an advertiser and a [!DNL ChatGPT Ads] account.

1. Click the **[!UICONTROL Conversion Events]** tab.

1. Click **[!UICONTROL Create event]**.

1. Specify the event settings:

   * **[!UICONTROL Conversion name]:** Enter a name of 1-30 characters. This name appears in reporting and campaign setup.

   * **[!UICONTROL Data source]:** Select the pixel that sends the event.

   * **[!UICONTROL Base event]:** Select the action to track, such as *Order created* or *Lead created*. To specify a custom action, select **[!UICONTROL Enter custom event]**, and then enter the **[!UICONTROL Custom event name]**. Use 1-64 lowercase letters, numbers, underscores (`_`), or hyphens (`-`). A custom event name can't be a built-in event name or `custom`.

   * **[!UICONTROL Attribution window]:** Select *7 days*, *14 days*, or *30 days* (the default).

1. Click **[!UICONTROL Create event]**.

>[!MORELIKETHIS]
>
>* [About [!DNL ChatGPT Ads] in DSP](about.md)
>* [Create a tracking pixel](conversion-pixel-create.md)
>* [Manage conversational ad campaigns](campaign-manage.md)
