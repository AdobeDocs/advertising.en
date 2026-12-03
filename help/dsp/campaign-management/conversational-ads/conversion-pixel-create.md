---
title: Create a tracking pixel for [!DNL ChatGPT Ads]
description: Learn how to create a tracking pixel and copy its code to measure website activity for ChatGPT Ads.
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
# Create a tracking pixel for [!DNL ChatGPT Ads]

*Beta feature*

Create a tracking pixel to send website activity to [!DNL ChatGPT Ads]. A pixel belongs to one [conversational ad account](account-manage.md) and can't be shared across accounts. After you create the pixel, [create a conversion event that uses the pixel](conversion-event-create.md). Each campaign can specify conversion events to optimize toward or track. 

These tracking pixels are managed separately from the conversion metrics in DSP's [!UICONTROL Settings] > [!UICONTROL Conversions] view.

1. In the main menu, click **[!UICONTROL Conversational Ads Beta]**.

1. In the submenu, click **[!UICONTROL Conversions]**.

1. In the upper right, select an advertiser and a [!DNL ChatGPT Ads] account.

1. Click the **[!UICONTROL Pixels]** tab.

1. Click **[!UICONTROL Create pixel]**.

1. Enter a **[!UICONTROL Pixel name]** of 3-30 characters.

1. Click **[!UICONTROL Create pixel]**.

1. In the **[!UICONTROL Copy pixel code]** dialog, click **[!UICONTROL Copy pixel code]** to copy the code.

   You can also click **[!UICONTROL Copy pixel ID]** to copy the ID separately.

1. Click **[!UICONTROL Done]**.

1. Add the pixel code to every page of your website on which you want to measure activity.

For information about implementing the pixel and sending events, see the [!DNL OpenAI] [conversion measurement documentation](https://help.openai.com/en/articles/20001409-conversion-measurement){target="_blank"}.

Next, [create a conversion event that uses the pixel](conversion-event-create.md).

>[!MORELIKETHIS]
>
>* [About [!DNL ChatGPT Ads] in DSP](about.md)
>* [Create a conversion event](conversion-event-create.md)
>* [Manage conversational ad campaigns](campaign-manage.md)
