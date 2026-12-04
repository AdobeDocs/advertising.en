---
title: Manage [!DNL ChatGPT Ads] conversational ad accounts
description: Learn how to create and manage ChatGPT Ads conversational ad accounts and configure account settings in DSP.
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

Create and manage [[!DNL ChatGPT Ads] conversational ad accounts in DSP](about.md)."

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

* [Refresh the account list](#account-refresh)

* [Return to the DSP main menu](#return-to-menu)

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

**[!UICONTROL Enable Tracking]:** Sets the default tracking setting for new campaigns. Enable tracking to capture and measure campaign performance using landing page suffix-based tracking. Tracking is disabled by default for new accounts. For Adobe Analytics measurement, first [confirm the advertiser's integration](about.md#analytics-tracking); then, enable tracking for the account, and select one or more [!DNL Analytics] report suites to use for tracking and reporting.

You can enable or disable tracking for an individual campaign in the [campaign settings](campaign-manage.md#campaign-settings), regardless of the account's setting.

Pixel-based conversion measurement requires a separate [tracking pixel](conversion-pixel-create.md) and [conversion event](conversion-event-create.md).

**[!UICONTROL Adobe Analytics Report Suite]:** One or more of the advertiser's available [!DNL Analytics] report suites to receive tracking and reporting data for this [!DNL ChatGPT Ads] account. This account-specific selection is separate from the advertiser's [!DNL Analytics] integration settings.

**[!UICONTROL I agree to these terms and conditions.]:** (New accounts only) A checkbox to indicate that you agree to the legal terms. Select the checkbox to create an account.

>[!MORELIKETHIS]
>
>* [About [!DNL ChatGPT Ads] in DSP](about.md)
>* [Manage conversational ad campaigns](campaign-manage.md)
