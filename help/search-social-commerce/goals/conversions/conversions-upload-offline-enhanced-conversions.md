---
title: (New UI) Upload offline conversion data for enhanced conversions
description: Learn how to upload first-party, offline conversion data to map to [!DNL Google Ads] enhanced conversions for leads and [!DNL Microsoft Advertising] enhanced conversions.
feature: Conversions
product_v2:
  - id: a829a185-511f-4bf8-8dcf-9e684f8011cf
    internal-label: Advertising
feature_v2:
  - id: e6916c1b-e939-4e0b-99f5-768e83e1e99f
    internal-label: Conversion tracking
  - id: aed5e38a-3e62-42fa-8d16-cd080729b2a0
    internal-label: Search, Social, & Commerce
subfeature_v2:
  - id: d068b149-b9d1-421c-9033-a51495366ddc
    internal-label: Conversions
---
# Upload offline conversion data for enhanced conversions

*[!DNL Google Ads] and [!DNL Microsoft Advertising] accounts only*

You can upload your first-party, offline conversion data &mdash; including hashed email addresses and telephone numbers &mdash; to map to your existing [[!DNL Google Ads] enhanced conversions for leads](/help/search-social-commerce/legacy-ui/admin/conversion-metrics/conversion-action-google.md) and [[!DNL Microsoft Advertising] enhanced conversions](https://help.ads.microsoft.com/#apex/ads/en/60178). All uploaded data is synced in real-time to the ad network.

## (New UI) Upload data for enhanced conversions

*Beta feature*

1. In the main menu, click **[!UICONTROL Goals] > [!UICONTROL Conversions]**.

1. Click the **[!UICONTROL Other Networks]** tab.

1. Above the data table, click **[!UICONTROL Set up Conversion]**.

1. Specify the data upload settings:

   1. On the [!UICONTROL Basic Details] tab:
   
      1. Select the [!UICONTROL Setup Method] *[!UICONTROL Data Upload]*.
   
      1. Select the [!UICONTROL Platform]: *[!UICONTROL Google]* or *[!UICONTROL Microsoft]*.

      1. Click **[!UICONTROL Next]**.

   1. On the [!UICONTROL Configure] tab:

      1. (Optional) To download a template with all [required data fields](#enhanced-conversions-leads-data) in [!DNL Microsoft Excel] format, click **[!UICONTROL Download Template]**, and then download the file according to your browser's normal procedure.

         You can edit the file to include your data and save your changes, and then upload the file to the specified ad network account.

      1. Select the ad network account to which the data will be uploaded.

      1. In the [!UICONTROL Upload Conversion File] box, do either of the following:

         * Drag a file into the box.

         * Click **[!UICONTROL Browse File]**, and then select a file to upload from your device or network.

   1. Click **[!UICONTROL Review and Save]** to review the settings.

   1. Click **[!UICONTROL Upload]**.

## (Legacy UI) Upload data for enhanced conversions

1. In the main menu, click **[!UICONTROL Search, Social, & Commerce] > [!UICONTROL Admin] > [!UICONTROL Conversions]**, and then click the **[!UICONTROL Upload]** tab.

1. Select the ad network, and then the account.

1. (Optional) To download a template with all [required data fields](#enhanced-conversions-leads-data) in [!DNL Microsoft Excel] format, click **[!UICONTROL View Template]**, and then download the file according to your browser's normal procedure.

   You can edit the file to include your data and save your changes, and then upload the file in the next step.

1. Click **[!UICONTROL Choose File]**, and then select a file to upload from your device or network.

## Required data for uploaded files {#enhanced-conversions-leads-data}

### Data above the table

`Parameters:TimeZone=insert_timezone`

Enter the account's time zone either in this location or in the "[!UICONTROL Conversion Time]" column for each row. Use either a\) ([!DNL [!DNL Google Ads] only]) the [supported time zone ID format](https://developers.google.com/google-ads/api/data/codes-formats#timezone_ids) or b\) the GMT offset, as indicated by + or - and the 4-digit time difference (such as -0500 for New York, +0100 for Berlin, or +0000 for Greenwich Mean Time).

### Table columns and values for [!DNL Google Ads]

| Column | Description |
| ------ | ----------- |
| [!UICONTROL Email] | The user's email address, which must be hashed using the SHA-256 algorithm. Each row must include either an [!UICONTROL Email] value or a [!UICONTROL Phone Number] value. |
| [!UICONTROL Phone Number] | The user's telephone number, which must be hashed using the SHA-256 algorithm. It must include a country code, and it may contain dashes and other symbols. Each row must include either an [!UICONTROL Email] value or a [!UICONTROL Phone Number] value. |
| [!UICONTROL Conversion Name] | (Required) The name of the conversion action. |
| [!UICONTROL Conversion Time] | (Required) The time the conversion event occurred in a [supported time format](https://support.google.com/google-ads/answer/7014069#prepare_data). If you don't include the account's time zone ID in the `Parameters:TimeZone=insert_timezone` line above the data table, then include the time zone for each row using either a\) the [supported time zone ID format](https://developers.google.com/google-ads/api/data/codes-formats#timezone_ids) or b\) the GMT offset, as indicated by + or - and the 4-digit time difference (such as -0500 for New York, +0100 for Berlin, or +0000 for Greenwich Mean Time).|
| [!UICONTROL Conversion Value] | (Required) The numeric conversion value. |
| [!UICONTROL Conversion Currency] | The currency code for the conversion event. |
| [!UICONTROL Ad User Data] | (Applicable for data pertaining to users in the European Economic Area (EEA) or United Kingdom (UK)) Indicates if user consent was given for sending user data to [!DNL Google] for ad personalization purposes. Values may include `Granted`, `Denied`, or \[null\] (which is sent to [!DNL Google Ads] as `Unspecified`). **Note:** [!DNL Google Ads] doesn't currently enforce consent for enhanced conversions for leads, but it may do so in the future. |
| [!UICONTROL Ad Personalization] | (Applicable for data pertaining to users in the European Economic Area (EEA) or United Kingdom (UK)) Indicates if user consent was given for sending user data to [!DNL Google] for advertising purposes. Values may include `Granted`, `Denied`, or \[null\] (which is sent to [!DNL Google Ads] as `Unspecified`). **Note:** [!DNL Google Ads] doesn't currently enforce consent for enhanced conversions for leads, but it may do so in the future. |

### Table columns and values for [!DNL Microsoft Advertising]

For more instructions for formatting and hashing the data, see the [!DNL Microsoft Ads] documentation on [Enhanced conversions](https://help.ads.microsoft.com/#apex/ads/60178).

| Column | Description |
| ------ | ----------- |
| [!UICONTROL Email] | The user's email address, which must be hashed using the SHA-256 algorithm. Each row must include either an [!UICONTROL Email] value or a [!UICONTROL Phone Number] value. |
| [!UICONTROL Phone Number] | The user's telephone number, which must be hashed using the SHA-256 algorithm. It must include a country code, and it may contain dashes and other symbols. For enhanced offline conversions, each row must include either an [!UICONTROL Email] value or a [!UICONTROL Phone Number] value. |
| [!UICONTROL Conversion Name] | (Required) The name of the conversion action. |
| [!UICONTROL Conversion Time] | (Required) The time the conversion event occurred. If you don't include the account's time zone ID in the `Parameters:TimeZone=insert_timezone` line above the data table, then include the time zone for each row using the GMT offset, as indicated by + or - and the 4-digit time difference (such as -0500 for New York, +0100 for Berlin, or +0000 for Greenwich Mean Time). For a list of time zones for various cities, see [https://learn.microsoft.com/en-us/advertising/guides/time-zones](https://learn.microsoft.com/en-us/advertising/guides/time-zones), but make sure that you use the format specified here instead of the format in the time zone list.|
| [!UICONTROL Conversion Value] | (Required) The numeric conversion value. |
| [!UICONTROL Conversion Currency] | The currency code for the conversion event. |

>[!MORELIKETHIS]
>
>* [Implement [!DNL Google Ads] enhanced conversions for leads](/help/search-social-commerce/legacy-ui/campaign-management/special-workflows/google-enhanced-conversions-leads.md)
>* [Implement [!DNL Microsoft Advertising] enhanced offline conversions](/help/search-social-commerce/legacy-ui/campaign-management/special-workflows/microsoft-enhanced-conversions.md)
>* [Create a conversion action for a [!DNL Google Ads] enhanced conversion for leads](/help/search-social-commerce/legacy-ui/admin/conversion-metrics/conversion-action-google.md)
>* [Upload Search, Social, & Commerce-tracked conversion metrics to [!DNL Google Ads]](/help/search-social-commerce/legacy-ui/tools/conversion-metrics-upload-to-google.md)
