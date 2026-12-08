---
title: Use custom report data in Google Looker Studio
description: Learn how to deliver DSP custom report data to Google Sheets for use in Google Looker Studio.
feature: DSP Custom Reports
---
# Use custom report data in [!DNL Google Looker Studio]

You can deliver DSP custom report data to [!DNL Google Sheets] and use the native [!DNL Google Sheets] connector in [!DNL Google Looker Studio] to build dashboards. DSP delivers the report data to a spreadsheet; [!DNL Looker Studio] reads the spreadsheet rather than connecting directly to DSP.

<!-- Author review before publication: Confirm release availability and end-to-end delivery. The supplied delivery plan specifies clear-and-overwrite, but the delivery implementation wasn't found. Verify empty results, formats, metadata/header removal, numeric/date handling, size limits, and delivery-error notifications. Verify report editing and copying: the inspected UI loads existing subscriptions without restoring the spreadsheet and worksheet metadata used to save Google Sheets targets. -->

## Prerequisites

* A [!DNL Google Cloud] service account with a valid JSON key and permission to edit the target spreadsheet. See the "[!UICONTROL Google Sheets] destination settings" in "[Report destination settings](/help/dsp/reports/report-destinations/report-destination-settings.md#google-sheets)."
* An existing [!DNL Google Sheets] spreadsheet and worksheet for the report data.
* Access to [!DNL Google Looker Studio] using a [!DNL Google] account that can read the spreadsheet.

Use a dedicated worksheet for DSP delivery. Keep enrichment data and formulas in separate worksheets, and don't configure different reports to write to the same worksheet.

## Configure report delivery

1. Follow the procedure in "[Create a report destination](/help/dsp/reports/report-destinations/report-destination-create.md)" to create a [!DNL Google Sheets] destination using the [service-account credentials](/help/dsp/reports/report-destinations/report-destination-settings.md#google-sheets).

1. Follow the procedure in "[Create a custom report](report-create.md)" to configure the report data and schedule. Select **[!UICONTROL Google Sheets]** as the **[!UICONTROL Destination Type]**, and complete the [[!UICONTROL Google Sheets] delivery settings](report-settings.md#google-sheets-delivery) to specify the target spreadsheet and worksheet.

1. After the report runs, verify that the expected data is available in the spreadsheet.

## Connect the spreadsheet to [!DNL Looker Studio]

1. In [!DNL Looker Studio], create a data source using the native [!DNL Google Sheets] connector.

1. Select the spreadsheet and worksheet containing the report data.

1. Check that the selected range contains a single row of column headers followed by the report data. Exclude report-description rows, such as a report name or generation timestamp, if present.

1. Verify the field types for dates and numeric metrics, and use the data source in a [!DNL Looker Studio] report.

For connector instructions, see "[Connect to Google Sheets](https://docs.cloud.google.com/looker/docs/studio/connect-to-google-sheets)" in the [!DNL Google] documentation.

DSP report generation and [!DNL Looker Studio] data freshness are separate. A DSP report schedule controls when new data is delivered to the spreadsheet; it doesn't guarantee that an open dashboard immediately displays the new data.

## Troubleshooting

* **The destination can't be saved:** Check the [service-account key requirements](/help/dsp/reports/report-destinations/report-destination-settings.md#google-sheets).
* **The saved destination isn't listed:** Check the [[!UICONTROL GCP Key] settings](report-settings.md#google-sheets-delivery) for account requirements and instructions to refresh the list.
* **The spreadsheet isn't updated:** Check the report status, spreadsheet ID, and exact worksheet name. Verify that the worksheet still exists and that the service account still has permission to edit the spreadsheet. If you still don't receive the expected data, contact your Adobe Account Team.
* **The dashboard shows older data:** Check the latest data in the spreadsheet before investigating the data source's freshness settings in [!DNL Looker Studio].
* **Dates or metrics have incorrect field types:** Check the source values and field types in [!DNL Looker Studio]. Keep the report's column names and order consistent with the dashboard's data source.
* **The service-account key changes:** Follow the procedure in "[Edit a report destination](/help/dsp/reports/report-destinations/report-destination-edit.md)" using the [updated credentials](/help/dsp/reports/report-destinations/report-destination-settings.md#google-sheets).

>[!MORELIKETHIS]
>
>* "[About custom reports](report-about.md)"
>* "[Custom report settings](report-settings.md)"
>* "[About report destinations](/help/dsp/reports/report-destinations/report-destination-about.md)"
>* "[Report destination settings](/help/dsp/reports/report-destinations/report-destination-settings.md)"
