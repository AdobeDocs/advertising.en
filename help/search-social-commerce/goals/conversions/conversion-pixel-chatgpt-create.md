---
title: 'Create a [!DNL ChatGPT Ads] pixel'
description: Learn how to create a pixel for a [!DNL ChatGPT Ads] account and copy its installation code.
feature: Conversions
product_v2:
  - id: a829a185-511f-4bf8-8dcf-9e684f8011cf
    internal-label: Advertising
feature_v2:
  - id: aed5e38a-3e62-42fa-8d16-cd080729b2a0
    internal-label: Search, Social, & Commerce
  - id: e6916c1b-e939-4e0b-99f5-768e83e1e99f
    internal-label: Conversion tracking
subfeature_v2:
  - id: d068b149-b9d1-421c-9033-a51495366ddc
    internal-label: Conversions
---
# Create a [!DNL ChatGPT Ads] pixel

*Ads in [!DNL ChatGPT] are a pilot feature by [!DNL OpenAI]*

A [!DNL ChatGPT Ads] pixel measures website activity for a [!DNL ChatGPT Ads] account. After you create and implement the pixel, you can use it as the data source for [conversion events](conversion-event-chatgpt-create.md). Each pixel is saved for the selected advertiser and can't be shared across advertisers.

Before you begin, [connect your ad account](/help/search-social-commerce/manage/accounts/api-accounts/api-account-manage.md#create-account) to Search, Social, & Commerce. Creating a pixel requires permission to edit conversions.

For more information about how conversion measurement works in [!DNL ChatGPT Ads] and how to improve measurement quality, see the [[!DNL ChatGPT Ads] documentation on conversion measurement](https://help.openai.com/en/articles/20001409-conversion-measurement).

1. In the main menu, click **[!UICONTROL Goals] > [!UICONTROL Conversions]**.

1. Click the **[!UICONTROL ChatGPT Ads]** tab.

1. From the **[!UICONTROL ChatGPT ad account]** list, select the account.

1. Click **[!UICONTROL Pixel]**, and then click **[!UICONTROL Create pixel]** in the upper right.

1. Enter a **[!UICONTROL Pixel name]** with 3-30 characters.

1. Click **[!UICONTROL Create pixel]**.

1. In the **[!UICONTROL Copy Pixel Code]** dialog, click ![Copy pixel code](/help/search-social-commerce/assets/clone-new.png "Copy pixel code")**[!UICONTROL Copy pixel code]** next to the code.

   To copy the **[!UICONTROL Pixel ID]** separately, click ![Copy pixel ID](/help/search-social-commerce/assets/clone-new.png "Copy pixel ID")**[!UICONTROL Copy pixel ID]** next to the ID.

1. Add the copied code to each page of your website on which you want to measure activity and conversions. Follow the [!DNL OpenAI] [conversion measurement instructions](https://help.openai.com/en/articles/20001409-conversion-measurement) to implement the pixel and the events you want to track.

Next, [create a conversion event](conversion-event-chatgpt-create.md) that uses the pixel as its data source.

>[!MORELIKETHIS]
>
>* [Create a [!DNL ChatGPT Ads] conversion event](conversion-event-chatgpt-create.md)
>* [[!DNL ChatGPT Ads] campaign settings](/help/search-social-commerce/manage/campaigns/campaign-settings-chatgpt.md)
