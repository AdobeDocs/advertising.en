---
title: Manage [!DNL ChatGPT Ads] conversational ad accounts
description: Learn how to create and manage accounts for [!DNL ChatGPT Ads] chat card ads, a beta feature that places ads inside AI assistant conversations.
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
# Manage [!DNL ChatGPT Ads] conversational ad accounts

*Beta feature*

Through Adobe DSP's integration with [!DNL OpenAI Ads], you can run [!DNL ChatGPT Ads] chat card ads, which appear inside [!DNL ChatGPT] conversations. For this feature, DSP creates a conversational ad account and buys media on your organization's behalf. You won't be able to access the ad account from ads.openai.com. Use this feature to test AI media without establishing a direct relationship with [!DNL ChatGPT Ads].

You'll manage your [!DNL ChatGPT Ads] conversational ad accounts &mdash; including its campaigns, ad groups, and ads &mdash; separately from your regular DSP campaigns, which are structured differently. You'll also [view performance data for [!DNL ChatGPT Ads] campaigns, ad groups, and ads](campaign-manage.md#campaign-views-about) separately from your DSP campaigns.

Within [!UICONTROL Conversational Ads], you can also [create tracking pixels](conversion-pixel-create.md) and [conversion events](conversion-event-create.md), [manage custom audiences](audience-manage.md), and [view the change history](change-history-view.md) for your accounts.

## Eligibility

The following determines eligibility for this feature:

* **Existing [!DNL Search, Social, & Commerce] customers:** If your advertiser already uses [!DNL Search, Social, & Commerce], then [create and manage its [!DNL ChatGPT Ads] campaigns in Search, Social, & Commerce](/help/search-social-commerce/manage/campaigns/campaign-manage.md) instead of in DSP.

* **Restricted industries:** Advertisers in all categories can create conversational ad accounts. Restricted categories, such as financial services and healthcare, require additional [!DNL OpenAI] review and are approved on a case-by-case basis. Account creation doesn't guarantee ad delivery.

If the selected advertiser isn't eligible, then the [!UICONTROL Accounts] and [!UICONTROL Campaigns] tabs indicate the reason. You can still switch to a different advertiser using the advertiser selector.

To use the feature, contact your Adobe Account Team to begin the onboarding process.

## Billing

You're billed for [!DNL ChatGPT Ads] usage at the end of the month with your other invoices, using the billing currency and billing timezone for your DSP account (regardless of the [currency and timezone used for the [!DNL ChatGPT Ads] account](#account-settings)). For billing questions, contact your Adobe Account Team.

## The [!UICONTROL Conversational Ads Beta] > [!UICONTROL Accounts] view {#accounts-view}

The [!UICONTROL Conversational Ads Beta] > [!UICONTROL Accounts] tab lists the [!DNL OpenAI] accounts for the selected advertiser. Information for each account includes:

**[!UICONTROL Status]:** Whether the account is currently serving ads: *Active* or *Paused*. You can't change an account's status; contact your Adobe Account Team if you want to pause or reactivate an account.

**[!UICONTROL Review status]:** The [!DNL OpenAI] review state: *Under Review*, *Approved*, or *Disapproved*. Hold the cursor over the status for the reason, if one is available.

**[!UICONTROL Active campaigns]:** The number of currently active campaigns in the account.

**[!UICONTROL Media Cost]:** The account's media spend.

**[!UICONTROL Total Cost]:** The account's media spend plus [!DNL Adobe] technology fees and estimated tax.

**[!UICONTROL Conversions]:** The number of conversions reported for the account.

### Available actions

* [View account limits](#account-limits)

<!-- * [Refresh information about your accounts](#refresh) -- Add topic below. -->

* [Create an account](#account-create)

* [Edit an account](#account-edit)

* [Configure [!DNL Adobe Analytics] tracking for [!DNL ChatGPT Ads]](#analytics-tracking)

* [Refresh the account list](#account-refresh)

* [Return to the DSP main menu](#return-to-menu)

## [!DNL Adobe Analytics] tracking for [!DNL ChatGPT Ads] {#analytics-tracking}

With an [!DNL Adobe Analytics for Advertising] integration, you can measure website activity associated with your [!DNL ChatGPT Ads] campaigns in [!DNL Analytics].

<!-- REVIEW QUESTION: Which ChatGPT traffic metrics and classifications are delivered to Analytics, and when does data become available? Verify end-to-end delivery before publishing any more specific reporting claims. -->

Ask your [!DNL Adobe] Account Team to confirm that the advertiser's integration and report-suite mappings are configured to receive [!DNL ChatGPT Ads] data. An administrator configures report suites in the advertiser's [!UICONTROL General] > [!UICONTROL Integrations] settings, under [!UICONTROL Report suites] > [!UICONTROL Adobe Analytics]. This configuration requires an [!UICONTROL Attribution services] connection.<!-- Not published: See the [advertiser integration settings](/help/dsp/admin/advertiser-settings.md). -->

<!-- REVIEW QUESTION: Do advertiser-level report-suite mappings automatically apply to DSP-managed ChatGPT accounts, or is additional account-level mapping or provisioning required? Current source has no report-suite picker in the ChatGPT account dialog. -->

When you create or edit an account, configure **[!UICONTROL Enable Tracking]** in the [account settings](#account-settings). You can also enable or disable tracking for individual campaigns in the [campaign settings](campaign-manage.md#campaign-settings).

This setup is separate from creating an [!DNL OpenAI] [tracking pixel](conversion-pixel-create.md) and [conversion events](conversion-event-create.md).

## Manage accounts

### View account limits {#account-limits}

An account limit caps an account's total spend over a specific date range. You can view an account's limits, but only your Adobe Account Team can create, edit, or remove the limits.

1. In the main menu, click **[!UICONTROL Conversational Ads Beta]**.

1. In the **[!UICONTROL Accounts]** view, hold the cursor over the account row and click **[!UICONTROL ...] > [!UICONTROL View account limit]**.

The [!UICONTROL Account limits] page lists each limit for the account:

**[!UICONTROL Name]:** The name of the limit.

**[!UICONTROL Amount]:** The total spend cap for the limit period.

**[!UICONTROL Period]:** The date range the limit applies to.

**[!UICONTROL Status]:** *Active*, *Upcoming*, or *Completed*.

**[!UICONTROL Media Cost]:** The amount spent so far within the limit period.

>[!NOTE]
>
>You can't edit or remove completed limits, and limit periods for the same account can't overlap.

### Create a [!DNL ChatGPT Ads] conversational ad account {#account-create}

To create more than two [!DNL ChatGPT Ads] accounts for an advertiser, contact your Adobe Account Team.

1. In the main menu, click **[!UICONTROL Conversational Ads Beta]**.

1. Do one of the following:

   * (Your first account only) On the welcome screen, click **[!UICONTROL Create an Account]**.

   * In the **[!UICONTROL Accounts]** view, select an advertiser, and then click **[!UICONTROL Create Account]**.

1. Specify the [account settings](#account-settings).

1. Select the **[!UICONTROL I agree to these terms and conditions.]** checkbox.

1. Click **[!UICONTROL Create account]**.

New accounts are created in a paused state while [!DNL OpenAI] reviews them. DSP activates the account once it's approved.

### Edit a [!DNL ChatGPT Ads] conversational ad account {#account-edit}

You can edit an account's account name, legal business name, brand name, website, favicon, and tracking setting after you create it.

1. In the main menu, click **[!UICONTROL Conversational Ads Beta]**.

1. In the **[!UICONTROL Accounts]** view, hold the cursor over the account row and click **[!UICONTROL ...] > [!UICONTROL Edit account]**.

1. Edit the [account settings](#account-settings).

1. Click **[!UICONTROL Save changes]**.

>[!IMPORTANT]
>
>Changing the legal business name, brand name, website, or favicon restarts [!DNL OpenAI]'s review for the account. The account won't serve ads again until the account is re-approved. Changing only the tracking setting doesn't restart the account review.

### Refresh the account list {#account-refresh}

Redisplay the list of accounts when other users may have made changes or additions.

1. In the main menu, click **[!UICONTROL Conversational Ads Beta]**.

1. In the **[!UICONTROL Accounts]** view, click **[!UICONTROL Refresh]** above the account list.

### Return to the DSP main menu {#return-to-menu}

* Above the main menu, click **[!UICONTROL Back to DSP]**.

### [!DNL ChatGPT Ads] conversational ad account settings {#account-settings}

**[!UICONTROL Account name]:** The name used to identify the ad account when you manage it.

**[!UICONTROL Use this as your brand and legal business name]:** Uses the account name as both the brand name and legal business name. This option is selected by default. Clear the checkbox to enter separate names.

**[!UICONTROL Legal business name]:** (When you use separate names) The organization's registered business name, as shown on official documents. [!DNL OpenAI] uses this name for verification and billing.

**[!UICONTROL Brand name]:** (When you use separate names) The name shown to people who see your ads in [!DNL ChatGPT].

Account, legal business, and brand names must each include 2-1000 characters and can't include `<` or `>`.

**[!UICONTROL Advertiser Website]:** The URL of the advertiser's website, beginning with `http://` or `https://`.

**[!UICONTROL Country]:** The country in which the organization is legally registered (not the country in which you'll run ads). It must be the same as the country used for the organization's DSP contract. You can't change this value after you save the account.

**[!UICONTROL Currency]:** (Read-only) The currency that your Adobe Account Team sets up for the [!DNL ChatGPT Ads] account. This may be different than the currency for your DSP account, which is visible elsewhere within DSP. **Note:** Regardless of this value, all usage bills will be in the *billing currency* used for the DSP account.

**[!UICONTROL Timezone]:** (Read-only) The timezone that your Adobe Account Team sets up for the [!DNL ChatGPT Ads] account. This may be different than the timezone used for your DSP account, which is visible elsewhere within DSP. **Note:** Regardless of this value, all usage bills will represent the *billing timezone* used for the DSP account.

**[!UICONTROL Favicon]:** The image displayed with the brand name in your ads. The file must be in JPG, PNG, or WEBP format and a minimum of 256x256 pixels.

To upload an icon, click **[!UICONTROL Upload favicon]** (new accounts) or **[!UICONTROL Replace favicon]** (existing accounts), and then locate and select a file on your device or network.

**[!UICONTROL Enable Tracking]:** Sets the default tracking setting for new campaigns. Tracking is disabled by default for new accounts. You can enable or disable tracking for an individual campaign in the [campaign settings](campaign-manage.md#campaign-settings), regardless of the account's setting.

For [!DNL Adobe Analytics] measurement, first confirm the advertiser's integration and report-suite mappings, and then [enable tracking for the account or individual campaigns](#analytics-tracking).

Pixel-based conversion measurement requires a separate [tracking pixel](conversion-pixel-create.md) and [conversion event](conversion-event-create.md).

**[!UICONTROL I agree to these terms and conditions.]:** (New accounts only) A checkbox to indicate that you agree to the legal terms. Select the checkbox to create an account.

>[!MORELIKETHIS]
>
>* [Manage conversational ad campaigns](campaign-manage.md)
