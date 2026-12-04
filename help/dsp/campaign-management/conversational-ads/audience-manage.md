---
title: Manage custom audiences for [!DNL ChatGPT Ads]
description: Learn how to create and delete customer-list audiences for ChatGPT Ads campaigns.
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
# Manage custom audiences for [!DNL ChatGPT Ads]

*Beta feature*

Create custom audiences from customer lists to target or exclude people in your [!DNL ChatGPT Ads] campaigns. These audiences belong to the selected [conversational ad account](account-manage.md) and are managed separately from your regular DSP audiences.

The [!UICONTROL Conversational Ads Beta] > [!UICONTROL Audiences] view lists each audience's status, matched-user count, description, and audience ID. Matched-user counts are shown as ranges, not as the number of identifiers you uploaded.

## Create a custom audience {#audience-create}

You can't edit an audience after you create it. To use a different customer list, create a new audience and update the [campaign targeting](campaign-manage.md#campaign-settings).

### Prepare the audience file

Use a nonempty CSV or TXT file up to 500 MB. Supported identifiers include raw or SHA-256-hashed email addresses and phone numbers, and raw Android advertising IDs (GAIDs).

* **CSV:** Include headers that identify the data in each column. Supported headers are `email`, `phone_number`, `phone`, `email_sha256`, `phone_number_sha256`, and `gaid`.

* **TXT:** Include one identifier per line. You'll select the identifier type when you upload the file.

### Upload the list and create the audience

1. In the main menu, click **[!UICONTROL Conversational Ads Beta]**.

1. In the submenu, click **[!UICONTROL Audiences]**.

1. In the upper right, select an advertiser and a [!DNL ChatGPT Ads] account.

1. Click **[!UICONTROL Create audience]**.

1. Enter an **[!UICONTROL Audience name]** and an optional **[!UICONTROL Description]**.

1. For **[!UICONTROL Audience file]**, click **[!UICONTROL Choose file]**, and then locate and select the file.

1. (TXT files only) Select the **[!UICONTROL Identifier type]**: *Email*, *Phone*, *Android advertising ID (GAID)*, *Hashed Email (SHA-256)*, or *Hashed Phone (SHA-256)*.

1. Read the linked privacy policies, and then select **[!UICONTROL I agree to these privacy policies.]**.

1. Click **[!UICONTROL Create audience]**.

Processing may take some time. Click **[!UICONTROL Refresh]** to update the audience's status and matched-user count. If creation takes longer than usual, check the list again after a few minutes before you try to create the audience again.

### Use an audience in a campaign {#audience-eligibility}

Use the [!UICONTROL Include audience] and [!UICONTROL Exclude audience] fields in the [campaign settings](campaign-manage.md#campaign-settings):

* **Inclusion:** The audience must be ready and have at least 25,000 matched users.

* **Exclusion:** The audience must be ready, but there's no minimum matched-user count.

Audiences that are still processing, failed processing, or have no matched users can't be selected. You can't both include and exclude the same audience.

## Delete a custom audience {#audience-delete}

Deleting an audience archives it in [!DNL OpenAI]. You can't undo the action.

1. In the main menu, click **[!UICONTROL Conversational Ads Beta]**.

1. In the submenu, click **[!UICONTROL Audiences]**.

1. In the upper right, select an advertiser and a [!DNL ChatGPT Ads] account.

1. In the **[!UICONTROL Actions]** column for the audience, click **[!UICONTROL ...] > [!UICONTROL Delete]**.

1. In the confirmation message, click **[!UICONTROL Delete audience]**.

>[!MORELIKETHIS]
>
>* [About [!DNL ChatGPT Ads] in DSP](about.md)
>* [Manage conversational ad campaigns](campaign-manage.md)
>* [Manage conversational ad accounts](account-manage.md)
