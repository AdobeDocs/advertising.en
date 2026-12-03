---
title: Manage audiences
description: Learn about the audience library and how to manage supported audiences for [!DNL Google Ads], [!DNL Microsoft Advertising], and [!DNL ChatGPT Ads].
feature: Search Campaign Management
product_v2:
  - id: a829a185-511f-4bf8-8dcf-9e684f8011cf
    internal-label: Advertising
feature_v2:
  - id: aed5e38a-3e62-42fa-8d16-cd080729b2a0
    internal-label: Search, Social, & Commerce
  - id: 76ac9ff6-5d89-5acb-bc0b-875761bb3320
    internal-label: Search Campaign Management
subfeature_v2:
  - id: f3d33161-c519-436e-bbbd-730ba428736b
    internal-label: Campaign management
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: f4e6943a-c91a-4134-a2c7-f4f20cfff2f0
    internal-label: Privacy
---
# Manage audiences

*[!DNL Google Ads], [!DNL Microsoft Advertising], and [!DNL ChatGPT Ads] accounts only*

An audience is a group of users that you can use as a [target](audience-targets-manage.md) or an [exclusion](audience-exclusions.md) for supported campaigns and ad groups on the same ad network. The ad network determines how large an audience must be to be targetable.

For [!DNL ChatGPT Ads], select audiences to include or exclude in the [campaign settings](/help/search-social-commerce/manage/campaigns/campaign-settings-chatgpt.md), rather than in the [!UICONTROL Targets] and [!UICONTROL Exclusions] views.

## About the [!UICONTROL Library] view {#audience-view-about}

The [!UICONTROL Targeting] > [!UICONTROL Audiences] > [!UICONTROL Library] view lists the audiences for the selected advertiser.

### Audiences by network

Use the **[!UICONTROL Network]** menu to choose which audiences to view:

* **[!UICONTROL All Other Network]:** [!DNL Google Ads] and [!DNL Microsoft Advertising] audiences, including:

  * **[!DNL Google Ads]:** Customer data-based, in-market, and similar audiences.

  * **[!DNL Microsoft Advertising]:** Remarketing, dynamic remarketing, custom, customer match, in-market, and similar audiences.

* **[!UICONTROL ChatGPT Ads]:** Customer-list audiences that belong to individual [!DNL ChatGPT Ads] accounts.

### Required permissions

* **[!UICONTROL View Audiences]:** View audience data.

* **[!UICONTROL Edit Audience Library]:** Create and edit supported audiences, select rows, and delete supported audiences.

### Available actions

* [Create a [!DNL ChatGPT Ads] custom audience from a customer list](#audience-chatgpt-create)

* [Create a customer match audience from a customer data list](#audience-customer-list-create)

* [Create a [!DNL Google Ads] audience from [!DNL Adobe] audiences](#audience-adobe-create)

* [Create a Microsoft Advertising dynamic remarketing audience](#audience-dynamic-create)

* [Update a customer match audience using a customer data list](#audience-customer-list-edit)

* [Edit a dynamic remarketing audience](#audience-dynamic-edit)

* [Delete a dynamic remarketing audience](#audience-delete)

* [Copy all data in selected rows to your clipboard](#copy-to-clipboard)

## Audience data sources {#audience-data-sources}

You can use audiences based on the following data sources:

* **Adobe audience segments:** Advertisers with opted-in Adobe Audience Manager or Adobe Analytics accounts can use [!DNL Google Ads] customer match audiences based on their existing [!DNL Adobe] segments.

  * For advertisers with [!DNL Analytics] accounts who don't also have Audience Manager, the audiences use user IDs from [!DNL Analytics] segments shared with Adobe CX Enterprise.

  * For advertisers with Audience Manager accounts, the audiences use user IDs from Audience Manager segments that have Search, Social, & Commerce as a destination. These can include [!DNL Analytics] segments published to Adobe CX Enterprise and segments created using the Adobe CX Enterprise Audience Library.

  The [!DNL Google Ads] account must be [eligible for customer match](https://support.google.com/adspolicy/answer/6299717) and opted in for [user ID segments](https://support.google.com/google-ads/answer/9199250). The advertiser account in Search, Social, & Commerce must also be configured to allow the creation of customer match audiences. Contact your Adobe Account Team to enable the feature.

  [!DNL Adobe] segment data and cookie sync files for customer data-based audiences are synced to [!DNL Google Ads] daily.

* **Adobe Campaign email lists:** Your Adobe Account Team can help you set up a workflow to create and update a [!DNL Google Ads] customer match audience from an email list in [!DNL Campaign]. The workflow is configured in [!DNL Campaign], not in the audience library. See "[Create a customer match audience from an Adobe Campaign email list](/help/search-social-commerce/legacy-ui/campaign-management/campaigns/google-audience-from-campaign-email-list.md)."

* **Customer data lists:** Advertisers with eligible [!DNL Google Ads] or [!DNL Microsoft Advertising] accounts can use customer match audiences based on CSV files containing primary identifiers from their customer relationship management (CRM) systems. [!DNL ChatGPT Ads] accounts support [custom audiences created from CSV or TXT customer lists](#audience-chatgpt-create).

* **Dynamic remarketing lists:** Advertisers with [!DNL Microsoft Advertising] accounts can use audiences based on users who recently interacted with their products, such as product viewers or past buyers. These audiences require the ad network's JavaScript conversion- and audience-tracking tag on the relevant webpages.

  Dynamic remarketing audiences can be used with shopping campaigns on the search and audience networks to retarget users with product ads, and with search campaigns to retarget users with text ads and dynamic search ads.

  >[!NOTE]
  >
  >Bid modifiers for dynamic remarketing audience targets aren't optimized in portfolios with the [!UICONTROL Auto-optimize Bid Adjustment Values] setting.

>[!NOTE]
>
>For [!DNL Google Ads] and [!DNL Microsoft Advertising] audiences, Search, Social, & Commerce doesn't store customer data that you upload or customer data from [!DNL Adobe] segments used to create or edit an audience.

## Create a [!DNL ChatGPT Ads] custom audience from a customer list {#audience-chatgpt-create}

*Ads in [!DNL ChatGPT] are a pilot feature by [!DNL OpenAI]*

Create a custom audience from a customer list to target or exclude people in your [!DNL ChatGPT Ads] campaigns. Creating an audience requires the [!UICONTROL Edit Audience Library] permission.

You can't edit a [!DNL ChatGPT Ads] audience after you create it. To use a different customer list, create a new audience and update the [campaign settings](/help/search-social-commerce/manage/campaigns/campaign-settings-chatgpt.md).

### Prepare the audience file

Use a CSV or TXT file up to 500 MB. Supported identifiers include raw or SHA-256-hashed email addresses and phone numbers, and raw Android advertising IDs (GAIDs).

* **CSV:** Include headers that identify the data in each column. Supported headers are `email`, `phone_number`, `phone`, `email_sha256`, `phone_number_sha256`, and `gaid`.

* **TXT:** Include one identifier per line, without a header row. You'll select the identifier type when you upload the file.

### Upload the list and create the audience

1. In the main menu, click **[!UICONTROL Targeting] > [!UICONTROL Audiences]**, and then click the **[!UICONTROL Library]** tab.

1. Select **[!UICONTROL ChatGPT Ads]** from the **[!UICONTROL Network]** menu.

1. Click **[!UICONTROL Create Audience]**.

1. In **[!UICONTROL Basic Settings]**, select [!DNL ChatGPT Ads] and the account.

1. In **[!UICONTROL Audience Details]**, enter an **[!UICONTROL Audience Name]** and an optional **[!UICONTROL Description]**.

1. Read the linked [!DNL Adobe] and [!DNL ChatGPT] privacy policies, and then select the check box to indicate that you agree to their terms.

1. For **[!UICONTROL Audience file]**, select the file from your device or network.

1. (TXT files only) Select the **[!UICONTROL Identifier type]**: *[!UICONTROL Email]*, *[!UICONTROL Phone]*, *[!UICONTROL Android advertising ID (GAID)]*, *[!UICONTROL Hashed Email (SHA-256)]*, or *[!UICONTROL Hashed Phone (SHA-256)]*.

1. Click **[!UICONTROL Upload File]** and wait for the upload to finish.

1. Click **[!UICONTROL Review and Save]**.

1. Review the settings. To change a setting, click **[!UICONTROL Edit]** in the applicable section.

1. Click **[!UICONTROL Create]**.

Processing may take some time. In the [!UICONTROL Library] view, click **[!UICONTROL Refresh]** to update the audience data.

After processing, select the audience in **[!UICONTROL Include audience]** or **[!UICONTROL Exclude audience]** in the [campaign settings](/help/search-social-commerce/manage/campaigns/campaign-settings-chatgpt.md). The audience must belong to the same account as the campaign and meet the eligibility requirements for inclusion or exclusion.

## Create a customer match audience from a customer data list {#audience-customer-list-create}

*[!DNL Google Ads] and [!DNL Microsoft Advertising] accounts that are eligible for customer match only*

For [!DNL Microsoft Advertising], the file can include email addresses. For [!DNL Google Ads], the file can include email addresses, mailing addresses, telephone numbers, user IDs, or mobile device IDs.

1. Prepare a CSV file of up to 10 MB with the customer data in the required format.

   First and last names, email addresses, and telephone numbers must be hashed using SHA-256. Follow the ad network's formatting requirements for the selected identifier type. See the [Google Ads formatting guidelines](https://support.google.com/google-ads/answer/7476159) or the [Microsoft Advertising instructions for preparing customer match lists](https://help.ads.microsoft.com/#apex/ads/en/56921).

1. In the main menu, click **[!UICONTROL Targeting] > [!UICONTROL Audiences]**, and then click the **[!UICONTROL Library]** tab.

1. Select **[!UICONTROL All Other Network]** from the **[!UICONTROL Network]** menu.

1. Click **[!UICONTROL Create Audience]**.

1. In **[!UICONTROL Basic Settings]**, select the ad network and account.

1. In **[!UICONTROL Data Source]**, select the customer-list option.

1. Enter the **[!UICONTROL Audience Name]** and select the **[!UICONTROL Data Upload Type]**:

   * ([!DNL Microsoft Advertising]) **[!UICONTROL Emails]**.

   * ([!DNL Google Ads]) **[!UICONTROL Emails, Phones, and/or Mailing Addresses]**, **[!UICONTROL User IDs]**, or **[!UICONTROL Mobile Device IDs]**.

     Use user ID lists only when the [!DNL Google Ads] account is eligible and opted in for user ID segments.

1. (Mobile device ID lists only) Select the **[!UICONTROL OS Type]** and enter the **[!UICONTROL App ID]**.

   For an Android app, use its package name in [!DNL Google Play], such as `com.example.game` from `https://play.google.com/store/apps/details?id=com.example.game`. For an iOS app, use its application ID from the [!DNL App Store], such as `id284882215`. Your development team can provide the ID.

1. In **[!UICONTROL Select File]**, select the CSV file from your device or network.

1. Select the check box to indicate that you agree with the [!DNL Adobe] and ad network privacy policies.

1. ([!DNL Google Ads]; optional) If you do business in the European Economic Area (EEA) or United Kingdom (UK) and have collected all required user consents, select the consent check box to send the consent status as **[!UICONTROL GRANTED]** for advertising and ad personalization.

   If you leave the check box unselected, the consent status is sent as **[!UICONTROL UNSPECIFIED]**. [!DNL Google Ads] ignores data for EEA and UK users with an unspecified consent status, which can cause data discrepancies and performance issues.

1. Click **[!UICONTROL Upload File]** and wait for the upload to finish.

1. Configure any remaining audience settings, including **[!UICONTROL Membership Days]** when available.

   Membership days specify how long users<!-- cookies --> remain in the audience. Follow the limits shown in the form for the selected account and audience type.

1. Click **[!UICONTROL Review and Save]**.

1. Review the settings. To change a setting, click **[!UICONTROL Edit]** in the applicable section.

1. Click **[!UICONTROL Create]**.

The ad network may take up to 24 hours to process the file. See the [Google Ads documentation on customer match and its limitations](https://support.google.com/displayvideo/answer/9539301).

## Create [!DNL Google Ads] customer match audiences from [!DNL Adobe] audiences {#audience-adobe-create}

*Advertisers with an Adobe Advertising-Adobe Audience Manager or Adobe Advertising-Adobe Analytics integration only*

A separate [!DNL Google Ads] audience is created for each selected [!DNL Adobe] segment. Each new audience has the same name as the original [!DNL Adobe] audience. You can't edit these audiences in the library.

1. Complete the prerequisites:

   1. Ask an [!DNL Adobe] administrator or account manager to enable customer match audiences for the advertiser.

   1. Implement the [Adobe Experience Platform Identity Service](https://experienceleague.adobe.com/docs/id-service/using/home.html){target="_blank"} version 2.0 or higher.

   1. Deploy the following tag as high as possible on the advertiser's webpages from which the audience should be tracked:

      `<script src="//pixel.everesttech.net/rlsa/<Advertising_Cloud_UserID>" type="text/javascript"> </script>`

      Replace `Advertising_Cloud_UserID` with the advertiser's unique numeric user ID.

   1. Have an authorized user [configure synchronization with the advertiser's organization account in Adobe CX Enterprise](/help/search-social-commerce/legacy-ui/admin/sync-adobe-audiences.md).

1. In the main menu, click **[!UICONTROL Targeting] > [!UICONTROL Audiences]**, and then click the **[!UICONTROL Library]** tab.

1. Select **[!UICONTROL All Other Network]** from the **[!UICONTROL Network]** menu, and then click **[!UICONTROL Create Audience]**.

1. In **[!UICONTROL Basic Settings]**, select [!DNL Google Ads] and the account.

1. In **[!UICONTROL Data Source]**, select the [!DNL Adobe] audience option.

   If the form prompts you to contact your Adobe Account Manager, the feature isn't enabled for the advertiser. You can't continue until it's enabled.

1. In **[!UICONTROL Adobe Audience]**, select one or more available segments. You can search the list.

1. Select the available customer list user ID option in **[!UICONTROL Audience Type]**.

1. Select the check box to indicate that you agree with the [!DNL Adobe] and ad network privacy policies.

1. Configure any remaining audience settings, including **[!UICONTROL Membership Days]** when available.

   Follow the limits shown in the form for the selected account and audience type.

1. Click **[!UICONTROL Review and Save]**, review the settings, and then click **[!UICONTROL Create]**.

Search, Social, & Commerce automatically pushes a [!DNL Google] tracking URL back to each source segment so that [!DNL Google] can track the audience. [!DNL Google] may take up to 24 hours to process the audience.

>[!TIP]
>
>For real-time segmentation, use Audience Manager-created audiences. [!DNL Analytics] segments synced to Adobe CX Enterprise may have smaller populations because they're synced daily. Users who qualify for a segment may not be included until the next day.

## Create a Microsoft Advertising dynamic remarketing audience {#audience-dynamic-create}

You can create multiple dynamic remarketing audiences using the same tracking tag.

1. Implement the [Microsoft Advertising universal event tracking (UET) tag with the required product ID and page type parameters](https://help.ads.microsoft.com/#apex/ads/en/56910/1/#exp85) on the relevant webpages. Identify the tag's name.

1. In the main menu, click **[!UICONTROL Targeting] > [!UICONTROL Audiences]**, and then click the **[!UICONTROL Library]** tab.

1. Select **[!UICONTROL All Other Network]** from the **[!UICONTROL Network]** menu, and then click **[!UICONTROL Create Audience]**.

1. In **[!UICONTROL Basic Settings]**, select [!DNL Microsoft Advertising] and the account.

1. In **[!UICONTROL Data Source]**, select the dynamic remarketing list option.

1. Enter the **[!UICONTROL Audience Name]**.

1. In **[!UICONTROL Tag Name]**, select the UET tag on the webpages whose users comprise the audience.

1. In **[!UICONTROL Whom to add to your audience]**, select **[!UICONTROL General Visitors]**, **[!UICONTROL Product Searchers]**, **[!UICONTROL Product Viewers]**, **[!UICONTROL Past Buyers]**, or **[!UICONTROL Shopping Cart Abandoners]**.

1. Configure any remaining audience settings, including **[!UICONTROL Membership Days]** when available. Follow the limits shown in the form.

1. Click **[!UICONTROL Review and Save]**, review the settings, and then click **[!UICONTROL Create]**.

Dynamic remarketing audiences are eligible for targeting once they include at least 300 users.

## Update a customer match audience using a customer data list {#audience-customer-list-edit}

*[!DNL Google Ads] and [!DNL Microsoft Advertising] accounts only*

You can update customer match audiences created from data files, but not [!DNL Google Ads] audiences created from [!DNL Adobe] audiences. You can add or delete members, or replace all existing members. You can't edit multiple library audiences at once or change the **[!UICONTROL Audience Name]**, **[!UICONTROL Data Source]**, or **[!UICONTROL Data Upload Type]**.

1. Prepare a CSV file of up to 10 MB in the required format, using the same data type as the original list.

   First and last names, email addresses, and telephone numbers must be hashed using SHA-256. Follow the ad network's formatting requirements for the selected identifier type. See the [Google Ads formatting guidelines](https://support.google.com/google-ads/answer/7476159) or the [Microsoft Advertising instructions for preparing customer match lists](https://help.ads.microsoft.com/#apex/ads/en/56921).

1. In the main menu, click **[!UICONTROL Targeting] > [!UICONTROL Audiences]**, and then click the **[!UICONTROL Library]** tab.

1. Select **[!UICONTROL All Other Network]** from the **[!UICONTROL Network]** menu.

1. Select the check box next to one audience, and then click **[!UICONTROL Edit]** in the bulk actions toolbar.

1. (Mobile device ID lists only) Select the **[!UICONTROL OS Type]** and enter the **[!UICONTROL App ID]** again, using the same app and operating system as the original list.

1. In **[!UICONTROL Select Action]**, select:

   * **[!UICONTROL Add]:** Add members from the uploaded file who aren't already in the audience.

   * **[!UICONTROL Delete]:** Remove members in the uploaded file from the audience.

   * **[!UICONTROL Replace]:** Replace all existing audience members with the uploaded data.

1. In **[!UICONTROL Select File]**, select the CSV file, accept the privacy policies, and configure the applicable consent setting.

   A new file upload and acceptance of the privacy policies are required each time you update the audience.

1. Click **[!UICONTROL Upload File]** and wait for the upload to finish.

1. Click **[!UICONTROL Review and Save]**, review the settings, and then click **[!UICONTROL Update]**.

The ad network may take a while to process audience updates.

## Edit a dynamic remarketing audience {#audience-dynamic-edit}

You can change a [!DNL Microsoft Advertising] dynamic remarketing audience's name, UET tag, and visitor type. You can't edit multiple library audiences at once.

1. In the main menu, click **[!UICONTROL Targeting] > [!UICONTROL Audiences]**, and then click the **[!UICONTROL Library]** tab.

1. Select **[!UICONTROL All Other Network]** from the **[!UICONTROL Network]** menu.

1. Select the check box next to one dynamic remarketing audience, and then click **[!UICONTROL Edit]** in the bulk actions toolbar.

1. Edit the **[!UICONTROL Audience Name]**, **[!UICONTROL Tag Name]**, or **[!UICONTROL Whom to add to your audience]**.

1. Configure any other settings that are editable in the form.

1. Click **[!UICONTROL Review and Save]**, review the settings, and then click **[!UICONTROL Update]**.

## Delete a dynamic remarketing audience {#audience-delete}

You can delete [!DNL Microsoft Advertising] dynamic remarketing audiences one at a time. You can't delete other [!DNL Google Ads] or [!DNL Microsoft Advertising] audience types from the library.

1. In the main menu, click **[!UICONTROL Targeting] > [!UICONTROL Audiences]**, and then click the **[!UICONTROL Library]** tab.

1. Select **[!UICONTROL All Other Network]** from the **[!UICONTROL Network]** menu.

1. Select the check box next to one dynamic remarketing audience.

1. In the bulk actions toolbar, click **[!UICONTROL Delete]**.

1. In the confirmation message, click **[!UICONTROL Confirm]**.

## Copy all data in selected rows to your clipboard {#copy-to-clipboard}

Copy the visible information in selected rows, according to the applied filters and columns visible in the view. The information is saved as tab-separated values (TSV).

1. Select the check box next to each row whose data you want to copy.

1. In the bulk actions toolbar, click **[!UICONTROL Copy]**.

>[!MORELIKETHIS]
>
>* [Manage audience targets for [!DNL Google Ads] and [!DNL Microsoft Advertising]](audience-targets-manage.md)
>* [Manage audience exclusions for [!DNL Google Ads] and [!DNL Microsoft Advertising]](audience-exclusions.md)
