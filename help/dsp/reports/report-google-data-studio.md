---
title: Use custom report data in [!DNL Google Data Studio]
description: Learn how to deliver DSP custom report data to [!DNL Google Sheets] for use in [!DNL Google Data Studio].
feature: DSP Custom Reports
---
# Use custom report data in [!DNL Google Data Studio]

You can deliver DSP custom report data to [!DNL Google Sheets] and use the native [!DNL Google Sheets] connector in [!DNL Google Data Studio] to build dashboards. DSP delivers the report data to a spreadsheet; [!DNL Google Data Studio] reads the spreadsheet rather than connecting directly to DSP.

<!-- Author review before publication: Confirm release availability and end-to-end delivery. The supplied workflow specifies replacement rather than appending; the delivery implementation wasn't found for independent verification. Verify empty results, formats, metadata/header removal, numeric/date handling, size limits, and delivery-error notifications. Verify report editing and copying: the inspected UI loads existing subscriptions without restoring the spreadsheet and worksheet metadata used to save Google Sheets targets. -->

[!DNL Google Sheets] destinations aren't supported for [!UICONTROL Household Conversions] reports.

## Prerequisites

* A [!DNL Google Cloud] service account with a valid JSON key and permission to edit the target spreadsheet. See the "[!UICONTROL Google Sheets] destination settings" in "[Report destination settings](/help/dsp/reports/report-destinations/report-destination-settings.md#google-sheets)."
* An existing [!DNL Google Sheets] spreadsheet and worksheet for the report data.
* Access to [!DNL Google Data Studio] using a [!DNL Google] account that can read the spreadsheet.

Use a dedicated worksheet for DSP delivery. Keep enrichment data and formulas in separate worksheets, and don't configure different reports to write to the same worksheet.

## Configure report delivery

1. Follow the procedure in "[Create a report destination](/help/dsp/reports/report-destinations/report-destination-create.md)" to create a [!DNL Google Sheets] destination using the **[!UICONTROL GCP Key (JSON content)]** for the service account. See the [credential requirements](/help/dsp/reports/report-destinations/report-destination-settings.md#google-sheets).

1. Follow the procedure in "[Create a custom report](report-create.md)" to configure the report data and schedule delivery. Select **[!UICONTROL Google Sheets]** as the **[!UICONTROL Destination Type]**, choose the saved destination from **[!UICONTROL GCP Key]**, and enter the **[!UICONTROL Spreadsheet ID]** and **[!UICONTROL Sheet Name]**. See the [delivery settings](report-settings.md) for field requirements.

1. After the report runs, verify that the expected data is available in the spreadsheet.

Each delivery replaces the existing report data in the target worksheet rather than appending new rows.

## Connect the spreadsheet to [!DNL Google Data Studio]

To create dashboards and visualizations in [!DNL Google Data Studio], follow [!DNL Google]'s instructions in "[Connect to Google Sheets](https://docs.cloud.google.com/data-studio/connect-to-google-sheets)" to connect [!DNL Google Data Studio] to the worksheet that's configured in your DSP report's delivery settings.

Before building the dashboard, check the delivered DSP output. If report-description rows (such as a report name or generation timestamp) appear above the column headings, then leave those rows outside the connector's data range. Confirm that DSP dates and metrics are interpreted correctly in the data source.

DSP report generation and [!DNL Google Data Studio] data freshness are separate. A DSP report schedule controls when new data is delivered to the spreadsheet; it doesn't guarantee that an open dashboard immediately displays the new data.

## Troubleshooting

* **The destination can't be saved:** Check the [service-account key requirements](/help/dsp/reports/report-destinations/report-destination-settings.md#google-sheets).
* **The saved destination isn't listed:** Check the [[!UICONTROL GCP Key] settings](report-settings.md#google-sheets-delivery) for account requirements and instructions to refresh the list.
* **The spreadsheet isn't updated:** Check the report status, spreadsheet ID, and exact worksheet name. Verify that the worksheet still exists and that the service account still has permission to edit the spreadsheet. If you still don't receive the expected data, contact your Adobe Account Team.
* **The dashboard shows older data:** Check the latest data in the spreadsheet before investigating the data source's freshness settings in [!DNL Google Data Studio].
* **Dates or metrics have incorrect field types:** Check the source values and field types in [!DNL Google Data Studio]. Keep the report's column names and order consistent with the dashboard's data source.
* **The service-account key changes:** Follow the procedure in "[Edit a report destination](/help/dsp/reports/report-destinations/report-destination-edit.md)" using the [updated credentials](/help/dsp/reports/report-destinations/report-destination-settings.md#google-sheets).

>[!MORELIKETHIS]
>
>* "[About custom reports](report-about.md)"
>* "[Custom report settings](report-settings.md)"
>* "[About report destinations](/help/dsp/reports/report-destinations/report-destination-about.md)"
>* "[Report destination settings](/help/dsp/reports/report-destinations/report-destination-settings.md)"
