---
title: Manage merchant center accounts
description: Learn how to create and manage account details for Google Merchant Center and Microsoft Merchant Center accounts.
feature: Search Campaign Management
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
# Manage merchant center accounts

Search, Social, & Commerce can download and display product data each day for an advertiser's [!DNL Google Merchant Center] and [!DNL Microsoft Merchant Center] accounts. To work directly with product data in Search, Social, & Commerce, create a corresponding account record containing the account access credentials and with access enabled.

To view merchant center accounts, you must have the [!UICONTROL View Products] permission. To create, edit, or re-authenticate accounts, you must have the [!UICONTROL Edit Products] permission.

## About the [!UICONTROL Accounts] tab {#account-view-about}

In [!UICONTROL Library] > [!UICONTROL Products], the [!UICONTROL Accounts] tab lists your merchant center accounts. From this tab, you can create and edit account details. The [!UICONTROL Products] tab lists product data.

### Available actions

* [Create merchant account details](#create-merchant-account)

* [Edit merchant account details](#edit-merchant-account)

* [Re-authenticate a merchant account](#reauthenticate)

* [Enable or disable access to a merchant account](#enable-disable-merchant-account)

## Create merchant account details {#create-merchant-account}

To retrieve product data for a merchant account, create a corresponding account record and enable access to the account.

>[!NOTE]
>
>To create an actual account on the merchant network, go to the network's website.

1. In the main menu, click **[!UICONTROL Library] > [!UICONTROL Products]**, and then click the **[!UICONTROL Accounts]** tab.

1. Click **[!UICONTROL Create Account]** or **[!UICONTROL +]**.

   The button shown depends on your browser width.

1. Select **[!UICONTROL Google Merchant Center]** or **[!UICONTROL Bing Merchant Center]** (for [!DNL Microsoft Merchant Center]), and then click **[!UICONTROL Next]**.

1. On the [!UICONTROL Authenticate] tab, complete sign-in in the popup window using the advertiser's credentials and grant the requested account access.

   The setup screen updates automatically and displays [!UICONTROL Authentication Successful] when authentication succeeds. If you need to reopen the login window, click **[!UICONTROL Open login again]**. If your browser blocks the window, edit your browser settings to allow popups for the site.

1. Click **[!UICONTROL Next]**.

1. On the [!UICONTROL Create Account] tab, specify the [merchant account settings](#merchant-account-settings), including the account name and store ID. Leave **[!UICONTROL EF Account Type]** set to **[!UICONTROL Enabled]** to retrieve product data.

1. Click **[!UICONTROL Save]**.

   Product data is available after the next daily sync.

## Edit merchant account details {#edit-merchant-account}

To change the account name, enable or disable access, or refresh the connection, edit the account details. You can edit only one merchant account at a time.

>[!NOTE]
>
>To edit an actual account on the merchant network, go to the network's website.

1. In the main menu, click **[!UICONTROL Library] > [!UICONTROL Products]**, and then click the **[!UICONTROL Accounts]** tab.

1. Select the account in either of the following ways:

   * Select the check box next to the account name, and then click **[!UICONTROL Edit]** in the bulk actions toolbar.

   * Hold the cursor over the account name, click **[!UICONTROL ...]**, and then click **[!UICONTROL Edit]**.

1. On the [!UICONTROL Account Details] tab, edit the [merchant account settings](#merchant-account-settings).

   You can't change the product source, store ID, or time zone for an existing account.

1. Click **[!UICONTROL Save]**.

## Re-authenticate a merchant account {#reauthenticate}

To refresh the connection or update permissions, re-authenticate the account.

1. [Open the merchant account settings for editing](#edit-merchant-account).

1. In [!UICONTROL Account Authentication] on the [!UICONTROL Account Details] tab, click **[!UICONTROL Re authenticate]**.

1. Complete sign-in in the popup window and grant the requested account access.

   When authentication succeeds, the new credentials are saved.

1. If you also changed the account name or enabled status, click **[!UICONTROL Save]** to save those changes.

## Enable or disable access to a merchant account {#enable-disable-merchant-account}

When you disable a merchant account, Search, Social, & Commerce doesn't log in to the account and therefore doesn't retrieve updated product data. Data collected while the account was enabled is still stored, and existing ads created using product data aren't updated, paused, or deleted according to the feed template and feed data settings. You can later enable the account to resume retrieving product data.

1. [Open the merchant account settings for editing](#edit-merchant-account).

1. In [!UICONTROL Account Synchronization and Management] on the [!UICONTROL Account Details] tab, turn **[!UICONTROL Account Enabled]** on or off.

1. Click **[!UICONTROL Save]**.

## Merchant account settings {#merchant-account-settings}

### [!UICONTROL Create Account] tab

*New accounts only*

**[!UICONTROL Account Name]:** (Required) The name displayed for the account within Search, Social, & Commerce.

**[!UICONTROL Store ID]:** (Required) The ID of the merchant center account or store.

**[!UICONTROL EF Account Type]:** Whether Search, Social, & Commerce accesses the account:

* *[!UICONTROL Enabled]* (the default): Search, Social, & Commerce can log in to the account to retrieve product data.

* *[!UICONTROL Disabled]:* Search, Social, & Commerce doesn't log in to the account or retrieve updated product data.

**[!UICONTROL Time Zone]:** The account's time zone. The advertiser's time zone is selected by default when a matching time zone is available. You can't change the value for an existing account.

### [!UICONTROL Account Details] tab

*Existing accounts only*

**[!UICONTROL Account Name]:** The name displayed for the account within Search, Social, & Commerce.

**[!UICONTROL Store ID]:** (Read-only) The ID of the merchant center account or store.

**[!UICONTROL Time Zone]:** (Read-only) The account's time zone.

**[!UICONTROL Account Enabled]:** Whether Search, Social, & Commerce accesses the account to retrieve product data.

**[!UICONTROL Re authenticate]:** Use to refresh the connection or update permissions.

>[!MORELIKETHIS]
>
>* [About ad network accounts](/help/search-social-commerce/manage/accounts/ad-network-account-about.md)
>* [Implement [!DNL Google Ads] shopping campaigns](/help/search-social-commerce/legacy-ui/campaign-management/special-workflows/google-shopping-campaigns.md)
>* [Implement [!DNL Microsoft Advertising] shopping campaigns](/help/search-social-commerce/legacy-ui/campaign-management/special-workflows/microsoft-shopping-campaigns.md)
