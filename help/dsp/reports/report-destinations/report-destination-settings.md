---
title: Report destination settings
description: See the details required for your report destinations, by destination type.
feature: DSP Custom Reports
exl-id: 1437ceea-111a-4c2e-a439-037b3a35865c
TQID: 'https://experienceleague.adobe.com/VB5UY9vm147LQJMKKyGOlhZdNcq6mVDYTT0Ef4RcwVs'
product_v2:
  - id: a829a185-511f-4bf8-8dcf-9e684f8011cf
    internal-label: Advertising
feature_v2:
  - id: ee30758d-9ffe-4cd7-8f26-0d4394f041f6
    internal-label: Demand Side Platform
  - id: a8f4be51-fec2-5e52-b41e-a611c28e444c
    internal-label: DSP Custom Reports
subfeature_v2:
  - id: cc3b7f3c-58f0-4ba4-b808-391002930fd4
    internal-label: Custom reports
  - id: e8b92199-d82f-4b20-9fc3-ffe694f93ce5
    internal-label: Planner
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
---
# Report destination settings

The details required for non-email report destinations vary by destination type.

>[!NOTE]
>
> You can also deliver your custom reports to email recipients, which don't require a saved report destination. You can specify email recipients, instead of saved destinations, within the report settings.

## [!UICONTROL FTP]

**[!UICONTROL Name]:** A name to help you identify the destination.

**[!UICONTROL Server]:** The host name for the server.

**[!UICONTROL Port]:** The port number to use on the server. The default is *[!UICONTROL 21]*.

**[!UICONTROL Username]:** The user name to sign in to the server.

**[!UICONTROL Password]:** The password to sign in to the server.

**[!UICONTROL Path (Optional)]:** The server path to which the files are uploaded.

## [!UICONTROL FTP SSL]

**[!UICONTROL Name]:** A name to help you identify the destination.

**[!UICONTROL Server]:** The host name for the server.

**[!UICONTROL Port]:** The port number to use on the server. The default is *[!UICONTROL 21]*.

**[!UICONTROL Username]:** The user name to sign in to the server.

**[!UICONTROL Password]:** The password to sign in to the server.

**[!UICONTROL Path (Optional)]:** The server path to which the files are uploaded.

## [!UICONTROL Google Sheets] {#google-sheets}

**[!UICONTROL Name]:** A name to help you identify the destination.

**[!UICONTROL GCP Key (JSON content)]:** The complete JSON key content for the [!DNL Google Cloud] service account used for report delivery, not a file name or path. The key must be a valid service-account key that [!DNL Google] accepts. When you save the destination, DSP validates the key with [!DNL Google] but doesn't check access to the report's target spreadsheet or worksheet.

Expand **[!UICONTROL How to create a GCP key]** for instructions to enable the [!DNL Google Sheets API], create a service account, download its JSON key, and share the spreadsheet with the service account as an *[!UICONTROL Editor]*.

Share each target spreadsheet with the service-account email address, which is the `client_email` value in the JSON key, and grant permission to edit it. If you replace the key with credentials for a different service account, then grant the new service account access to all spreadsheets used by linked reports.

If the key is rejected, check that the JSON content is complete and ask your [!DNL Google Cloud] administrator whether the key has been disabled, deleted, or revoked. If [!DNL Google] verification times out or is unavailable, try saving again.

>[!IMPORTANT]
>
>The JSON key contains private credentials. Don't include it in reports, spreadsheets, or screenshots.

The destination stores only the credentials. Specify the target spreadsheet and worksheet in the [report settings](/help/dsp/reports/report-settings.md#google-sheets-delivery). For the complete workflow for using the delivered data in [!DNL Google Data Studio] dashboards, see "[Use custom report data in Google Data Studio](/help/dsp/reports/report-google-data-studio.md)."

## [!UICONTROL S3]

**[!UICONTROL Name]:** A name to help you identify the destination.

**[!UICONTROL S3 Bucket URL]:** The full path to the folder on the [!DNL Amazon Simple Storage Service] (S3) bucket to which the report is uploaded. Example: `s3://dsp_account/reports`

**[!UICONTROL Access Key ID]:** The Access Key ID to the ([!DNL Amazon S3]) bucket (provided by [!DNL Amazon]).

**[!UICONTROL Secret Access Key]:** The Secret Access Key to the ([!DNL Amazon S3]) bucket (provided by [!DNL Amazon]).

## [!UICONTROL SFTP]

**[!UICONTROL Name]:** A name to help you identify the destination.

**[!UICONTROL Server]:** The host name for the server. 

**[!UICONTROL Port]:** The port number to use on the server. The default is *[!UICONTROL 21]*.

**[!UICONTROL Username]:** The user name to sign in to the server.

**[!UICONTROL Password]:** The password to sign in to the server.

**[!UICONTROL Path (Optional)]:** The server path to which the files are uploaded.

>[!MORELIKETHIS]
>
>* [About report destinations](/help/dsp/reports/report-destinations/report-destination-about.md)
>* [Create a report destination](/help/dsp/reports/report-destinations/report-destination-create.md)
>* [Edit a [!UICONTROL Report Destination]](/help/dsp/reports/report-destinations/report-destination-edit.md)
>* [Delete a report destination](/help/dsp/reports/report-destinations/report-destination-delete.md)
