---
title: About report destinations
description: Learn about managing delivery locations for your custom reports.
feature: DSP Custom Reports
exl-id: f1cc7a0d-13cb-4a27-816b-897f373984a6
TQID: 'https://experienceleague.adobe.com/l9Fbughu2gYhR6rZujlWI0NNXtvMXtk3flVcmYZTceQ'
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
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
---
# About report destinations

You can create and manage delivery locations, called *[!DNL report destinations]*, for your custom reports. Once you configure report destinations, you can set up each of your custom reports to be delivered to one or more locations of a single destination type. Once you save a report, you can't change the destination type.

## Available [!UICONTROL Destination Types]

* [!DNL Amazon Simple Storage Service] ([!DNL S3])
* FTP
* FTP SSL (in beta)
* [!DNL Google Sheets]: The saved destination contains service-account credentials. Each report specifies its target spreadsheet and worksheet separately, and the report form accepts one active target. To use the delivered data in [!DNL Google Data Studio] dashboards, see "[Use custom report data in Google Data Studio](/help/dsp/reports/report-google-data-studio.md)."
* SFTP

>[!NOTE]
>
> You can also deliver your custom reports to email recipients, which don't require a saved report destination. You can specify email recipients, instead of saved destinations, within the report settings.
 
## The [!UICONTROL Report Destinations] View

The [!UICONTROL Report Destinations] view shows all of your existing destinations and the number of reports linked to each. You can filter the list by destination type. 

You can create new destinations, and edit and delete existing destinations, from this view.

>[!NOTE]
>
>Updating the credentials for your existing report destinations doesn't interrupt report delivery as long as the credentials are valid.

![Report Destinations](/help/dsp/assets/report-destinations.png)

>[!MORELIKETHIS]
>
>* [Create a report destination](/help/dsp/reports/report-destinations/report-destination-create.md)
>* [Report destination settings](/help/dsp/reports/report-destinations/report-destination-settings.md)
>* [Edit a [!UICONTROL Report Destination]](/help/dsp/reports/report-destinations/report-destination-edit.md)
>* [Delete a report destination](/help/dsp/reports/report-destinations/report-destination-delete.md)
