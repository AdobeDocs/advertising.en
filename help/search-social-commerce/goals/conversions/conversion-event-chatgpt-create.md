---
title: 'Create a [!DNL ChatGPT Ads] conversion event'
description: Learn how to create a conversion event for a [!DNL ChatGPT Ads] account and associate it with a campaign.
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
# Create a [!DNL ChatGPT Ads] conversion event

*Ads in [!DNL ChatGPT] are a pilot feature by [!DNL OpenAI]*

A conversion event defines the action you want to measure, such as a purchase or a registration. Create the event for a [!DNL ChatGPT Ads] account, and then associate it with a campaign.

Before you begin, [create and implement a pixel](conversion-pixel-chatgpt-create.md) for the account. Creating a conversion event requires permission to edit conversions.

## Create a conversion event

1. In the main menu, click **[!UICONTROL Goals] > [!UICONTROL Conversions]**.

1. Click the **[!UICONTROL ChatGPT Ads]** tab.

1. From the **[!UICONTROL ChatGPT ad account]** list, select the account.

1. Click **[!UICONTROL Conversion Events]**, and then click **[!UICONTROL Create conversion event]** in the upper right.

1. Specify the [conversion event settings](#conversion-event-settings).

1. Click **[!UICONTROL Create event]**.

Creating an event in Search, Social, & Commerce doesn't implement the event on your website. Follow the [!DNL OpenAI] [conversion measurement instructions](https://help.openai.com/en/articles/20001409-conversion-measurement) to send the corresponding event from your website.

## Conversion event settings {#conversion-event-settings}

**[!UICONTROL Conversion name]:** A name with 1-30 characters. The name appears in reporting and campaign setup.

**[!UICONTROL Data source]:** The pixel that sends the event. Select an existing pixel for the account. If no pixels are available, [create a pixel](conversion-pixel-chatgpt-create.md) first.

**[!UICONTROL Base event]:** The action to track, such as *[!UICONTROL Order created]* or *[!UICONTROL Registration completed]*.

To specify a custom event, select *[!UICONTROL Enter custom event]* and enter the event name. Use 1-64 lowercase letters, numbers, underscores, or hyphens. The name can't be a built-in event name and must match the custom event sent from your website.

**[!UICONTROL Attribution window]:** The period used to attribute conversions to ad interactions: *[!UICONTROL 7 days]*, *[!UICONTROL 14 days]*, or *[!UICONTROL 30 days]*. The default is *[!UICONTROL 30 days]*.

## Associate the event with a campaign

When you [create or edit a campaign](/help/search-social-commerce/manage/campaigns/campaign-manage.md), select the event in **[!UICONTROL Conversion events]** on the **[!UICONTROL Campaign Details]** tab.

* For a new campaign with the objective *[!UICONTROL Conversions]*, select exactly one event. You can't change the event after you save the campaign.

* For campaigns with the objective *[!UICONTROL Clicks]* or *[!UICONTROL Reach]*, you can optionally select multiple events.

To view conversion performance, [add the conversion metrics to the campaign view](/help/search-social-commerce/common-tasks/data-views/ad-hoc-settings/column-set-edit-sort-icon.md).

>[!MORELIKETHIS]
>
>* [Create a [!DNL ChatGPT Ads] pixel](conversion-pixel-chatgpt-create.md)
>* [[!DNL ChatGPT Ads] campaign settings](/help/search-social-commerce/manage/campaigns/campaign-settings-chatgpt.md)
