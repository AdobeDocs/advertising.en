---
title: About [!DNL ChatGPT Ads] in DSP
description: Learn about ChatGPT Ads in DSP, including eligibility, onboarding, Adobe Analytics tracking, billing, and campaign management.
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
# About [!DNL ChatGPT Ads] in DSP

*Beta feature*

Through [!DNL Adobe] DSP's integration with [!DNL OpenAI Ads], you can run [!DNL ChatGPT Ads] chat card ads, which appear inside [!DNL ChatGPT] conversations. For this feature, DSP creates a conversational ad account and buys media on your organization's behalf. You won't be able to access the ad account from ads.openai.com. Use this feature to test AI media without establishing a direct relationship with [!DNL ChatGPT Ads].

You'll manage your [!DNL ChatGPT Ads] conversational ad accounts &mdash; including their campaigns, ad groups, and ads &mdash; separately from your regular DSP campaigns, which are structured differently. You'll also [view performance data for [!DNL ChatGPT Ads] campaigns, ad groups, and ads](campaign-manage.md#campaign-views-about) separately from your DSP campaigns.

Within [!UICONTROL Conversational Ads], you can also [create tracking pixels](conversion-pixel-create.md) and [conversion events](conversion-event-create.md), [manage custom audiences](audience-manage.md), and [view the change history](change-history-view.md) for your accounts.

## Eligibility {#eligibility}

The following determines eligibility for this feature:

* **Existing [!DNL Search, Social, & Commerce] customers:** If your advertiser already uses [!DNL Search, Social, & Commerce], then [create and manage its [!DNL ChatGPT Ads] campaigns in Search, Social, & Commerce](/help/search-social-commerce/manage/campaigns/campaign-manage.md) instead of in DSP.

* **Restricted industries:** Advertisers in all categories can create conversational ad accounts. Restricted categories, such as financial services and healthcare, require additional [!DNL OpenAI] review and are approved on a case-by-case basis. Account creation doesn't guarantee ad delivery.

If the selected advertiser isn't eligible, then the [!UICONTROL Accounts] and [!UICONTROL Campaigns] tabs indicate the reason. You can still switch to a different advertiser using the advertiser selector.

To use the feature, contact your [!DNL Adobe] Account Team to begin the onboarding process.

## [!DNL Adobe Analytics] tracking for [!DNL ChatGPT Ads] {#analytics-tracking}

With an [!DNL Adobe Analytics for Advertising] integration, you can measure website activity associated with your [!DNL ChatGPT Ads] campaigns in [!DNL Analytics]. DSP sends the following information to [!DNL Analytics]: your aggregate campaign metrics (impressions, clicks, and media spend) and click-level trackers (including the unique identifier [ef_id] and ad-level identifiers [ad ID, ad group ID, campaign ID, and ad account ID]).

Ask your [!DNL Adobe] Account Team to confirm that the advertiser's integration is configured to receive [!DNL ChatGPT Ads] data. To track and report campaign data, you'll specify the [!DNL Analytics] report suites for each [!DNL ChatGPT Ads] account instead of using the report suites already specified for the advertiser's [!DNL Analytics] integration.

When you create or edit an account, enable tracking and specify the report suite in the [account settings](account-manage.md#account-settings). You can also enable or disable tracking for individual campaigns in the [campaign settings](campaign-manage.md#campaign-settings).

This setup is separate from creating an [!DNL OpenAI] [tracking pixel](conversion-pixel-create.md) and [conversion events](conversion-event-create.md).

## Billing {#billing}

You're billed for [!DNL ChatGPT Ads] usage at the end of the month with your other invoices, using the billing currency and billing timezone for your DSP account (regardless of the [currency and timezone used for the [!DNL ChatGPT Ads] account](account-manage.md#account-settings)). For billing questions, contact your [!DNL Adobe] Account Team.

>[!MORELIKETHIS]
>
>* [Manage [!DNL ChatGPT Ads] conversational ad accounts](account-manage.md)
>* [Manage [!DNL ChatGPT Ads] conversational ad campaigns, ad groups, and ads](campaign-manage.md)
