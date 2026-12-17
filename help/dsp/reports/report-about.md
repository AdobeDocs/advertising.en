---
title: About custom reports
description: Learn about options for creating custom reports manually or using pre-configured report templates.
feature: DSP Custom Reports
exl-id: 321062f3-754b-4379-9587-003862c4221b
TQID: 'https://experienceleague.adobe.com/s4EiBrtWrkDbweibjuPa7KAv4s8pMtbLYEG-CEeXBdY'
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
  - id: d9510790-d834-436d-8423-8d69cd50464a
    internal-label: Ads
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: c2be0313-b3ae-45e0-b454-d20bf54b23f2
    internal-label: Measurement
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
---
# About custom reports

Custom reports allow you to customize your report data using the campaign dimensions (such as the advertiser, placement, sites, or geos) and metrics that matter most to you. You can either:

* Configure campaign performance reports at a granular level.

* Choose from pre-configured report templates, and optionally customize them further.

You can generate reports once, or schedule them daily, weekly, or monthly at 03:00 in the specified time zone according to specified criteria (such as every 15 days or on the 1st of each month). Once a report is generated, you can download it from [!UICONTROL Reports] > [!UICONTROL Custom Reports] or from linked [report destinations](/help/dsp/reports/report-destinations/report-destination-about.md) of the following types:

* [!DNL Amazon Simple Storage Service] ([!DNL S3])
* FTP
* FTP SSL <!-- (in beta) -->
* [!DNL Google Sheets]
* SFTP

>[!NOTE]
>
>You can also view on-demand data at all levels of a campaign (campaign, package, placement, or ad) [within the relevant campaign management view](/help/dsp/campaign-management/reports/campaign-reports-about.md).

## Available report types

* **[!UICONTROL Custom]:** This report is a blank template that you can use to create your own custom report using most dimensions and metrics. [!UICONTROL Conversion], [!UICONTROL Device], [!UICONTROL Geo], and [!UICONTROL Site] reports are variations of this template with pre-selected columns and dimensions for their respective use cases.

* Pre-configured Report Templates

    * **[!UICONTROL All-in Cost]**: (Advertisers with both Advertising Creative and Advertising DSP only) Use this report to see how much Advertising DSP spend was attributed to ad serving for Adobe Creative. You can view creative, attribute, target, and other data at the campaign, package, placement, and ad levels.

    * **[!UICONTROL Billing]:** Use this report to understand key billing metrics, like spend metrics for media billing, by campaign. You can view details by date and by the attributes of each included package, package flight, placement, segment, feed, or device. Data isn't available for placements that target universal IDs.

       >[!NOTE]
       >
       >This report is based on the segments to which impressions are attributed. When a user or device is served an impression that belongs to multiple segments, only one segment is credited with the impression, and spend adds up to your actual (billed) total.

    * **[!UICONTROL Content]:** Use this report to understand impression delivery and other metrics by specified content dimensions (such as genre, production quality, and content rating) so that you can optimize targeting and ensure brand safety. In addition to content dimensions, the report includes most standard dimensions, metrics, and filters. Data by content dimension is available for [!DNL FreeWheel], [!DNL Index], [!DNL Magnite], [!DNL Microsoft], [!DNL Nexxen], [!DNL Pubmatic], [!DNL Sharethrough], and [!DNL Triplelift]. Publishers pass content signals during the bidstream, subject to availability.

    * **[!UICONTROL Conversion]:** Use this report to understand how your campaigns are performing based on conversion metrics captured using Adobe Advertising conversion tracking. This report includes multi-touch attribution.

    * **[!UICONTROL Custom Creative]:** (Advertisers with Advertising Creative only) Use this report to monitor performance across your Advertising Creative ad experiences.

    * **[!UICONTROL Device]:** Use this pre-populated template to see key metrics by device-related dimensions.

    * **[!UICONTROL DSP Self-Attributed Conversions]:** Use this report to see Advertising DSP's contribution to conversions &mdash; including customer journeys where DSP played a role but a later touch (such as an Adobe Advertising search click) received last-click credit in other reports. See "[FAQs about custom reports](/help/dsp/reports/faq-reports.md)" for more information.

      **Important:** This report doesn't change the existing attribution methodology or attribution in Adobe Analytics reports. It provides a complementary DSP-specific view of conversion contribution.

    * **[!UICONTROL Frequency (by Impression)]:** Use this report to understand the distribution of impressions shown to unique viewers (for example, how many unique viewers saw one impression, two impressions, three impressions, and so on. Data is available by placement or campaign.

       >[!NOTE]
       >
       >* Data is available after 1 March 1 2019.
       >* Frequency is estimated based on a sampling of data.
       >* For some inventory, publishers don't pass along a device identifier, which prevents frequency tracking. This report includes only impressions for which a device identifier was available.

    * **[!UICONTROL Frequency (by App/Site)]:** Use this report to understand your ads' reach per app or site. You can also see how many unique users your ads reached via only a particular app or site ("distinct unique users").

       >[!NOTE]
       >
       >* Data is available after 15 November 15 2018.
       >* For some private inventory, publishers don't pass along a device identifier, which prevents frequency tracking.

    * **[!UICONTROL Geo]**: Use this pre-populated template to see key metrics by geographic dimensions.
    
    * **[!UICONTROL Household Conversions]:** Use this report to see view-through conversions at the household level based on IP address, rather than at a device/cookie level. Use the insights to measure and optimize campaign performance. See "[FAQs about custom reports](/help/dsp/reports/faq-reports.md)" for more information. Data isn't available for placements that target universal IDs. [!DNL Google Sheets] destinations aren't supported for this report type.

    * **[!UICONTROL Household Reach & Frequency]:** Use this report to see impressions, reach, and frequency for a single dimension across ad formats at a household level based on IP address, rather than at a device/cookie level. Use the insights to optimize your media mix, improve performance, and identify opportunities for incremental reach. See "[FAQs about custom reports](/help/dsp/reports/faq-reports.md)" for more information. Data isn't available for placements that target universal IDs.

    * **[!UICONTROL Margin]:** Use this report to see margin, profit, and other key spend metrics by campaign or placement. Data isn't available for placements that target universal IDs.

    * **[!UICONTROL Path to Conversion]:** Use this report to identify how to optimize budgets and personalize ads based on top-performing ad interaction sequences. The report shows the sequence of interaction points in the same household that lead to each of the selected conversion metrics in the specified data range. The report uses a specified lookback period between the first interaction and a conversion and can include one dimension:
    
      * [!UICONTROL Channel Assist Type]: Shows how the following  marketing channels have assisted the conversion process: [!UICONTROL Audio Impression], [!UICONTROL CTV Impression], [!UICONTROL Display Click], [!UICONTROL Display Impression], [!UICONTROL Native Click], [!UICONTROL Native Impression], [!UICONTROL Search Click], [!UICONTROL Video Click], or [!UICONTROL Video Impression].
      
      * [!UICONTROL Campaign ID] or [!UICONTROL Campaign Name]: Shows which campaigns have assisted the conversion process.
      
      *  [!UICONTROL Ad ID] or [!UICONTROL Ad Name] shows which DSP ads have resulted in conversions.
      
      * [!UICONTROL Ad ID & Paid Keyword (SSC)] or [!UICONTROL Ad Name & Paid Keyword (SSC)] shows which Search, Social, & Commerce keywords have resulted in conversions.
    
      Columns in the report include "[!UICONTROL Event #1]" through "[!UICONTROL Event #10],""[!UICONTROL Path Length]," "% \<Conversion Metric Name 1\>," "% \<Conversion Metric Name 2\>," and so on.
      
      Up to the 10 most recent interaction points are included. The path rows are ordered by the number of conversions.

      For a comparison of this report to reports created by [!DNL Advanced Measurement Services] and Adobe Analytics, see "[FAQs about custom reports](/help/dsp/reports/faq-reports.md)."
  
    * **[!UICONTROL Path Length]:** Use this report to track the number of user interaction points required for conversions over time so you can choose the optimal ad frequency. The report shows the number of conversions by path length (interaction points), such as how many conversions occurred after users had only one ad interaction, two ad interactions, and so on. The report can include data for multiple conversion metrics and uses a specified lookback period between the first interaction and a conversion. Columns in the report include "[!UICONTROL Path Length]," "[!UICONTROL Number of] \<Conversion Metric Name 1\>," "% \<Conversion Metric Name 1\>," \<Conversion Metric Name 2\>," "% \<Conversion Metric Name 2\>," and so on.
    
      Data is shown for each path length of up to 10; data for path lengths greater than 10 are grouped together.

    * **[!UICONTROL Segment]:** Use this pre-populated template to evaluate performance by targeted audience segment. The report includes the segment name, description, and key, and the segment provider name. You can include conversion metrics and custom goal data, but not frequency or any household-level metrics.

       >[!NOTE]
       >* If an impression matches multiple segments, then the impression and all its standard, spend, and performance metrics are attributed to each matching segment. Metrics for the combined segment rows may be higher than your campaign totals. 
       >* Conversion metrics and custom goal data for segments are available after 2 August 2019. All other data for segments is available beginning after 1 June 1 2018.

    * **[!UICONTROL Site]:** By default, includes standard metrics, total media net spend, and total billable net spend by site.
    
    * **[!UICONTROL Time to Conversion]:** Use this report to determine the optimal attribution lookback window and to identify campaigns with longer times to conversion, which may benefit from retargeting. The report shows the number of conversions by the length of time in days from the last interaction (ad exposure or click) to conversion. The report can include data for multiple conversion metrics and uses a specified lookback period between the first interaction and a conversion. Columns in the report include "[!UICONTROL Time Taken (in days)]," "[!UICONTROL Number of] \<Conversion Metric Name 1\>," "% \<Conversion Metric Name 1\>," \<Conversion Metric Name 2\>," "% \<Conversion Metric Name 2\>," and so on. Conversions that take longer than the lookback period are grouped together in one row (for example, if the report uses a 30-day lookback period, then all conversions that take longer than 30 days to occur are grouped together in a row with a "[!UICONTROL Time Taken (in days)]" value of "30+").

## Cross-account reporting {#cross-account-reporting}

Any organization with multiple DSP accounts can optionally enable cross-account data in custom reports, according to the organization's needs. For example, you can give Account A access to Account B's data, and give Account B access to Account C's (but not Account A's) data. To enable and configure this feature, contact your Adobe Account Team.

Once the feature is enabled for your organization, you can [filter](report-settings.md) any of the following report types by account:  [!UICONTROL Custom], [!UICONTROL Site], [!UICONTROL Segment], [!UICONTROL Geo], [!UICONTROL Device], [!UICONTROL Frequency (by Impression)], and [!UICONTROL Conversion].

Your account settings at [!UICONTROL Settings] > [!UICONTROL Account] indicate a) the other accounts whose data is available to your account and b) the other accounts that can access your account's data.

## The [!UICONTROL Custom Reports] view

[!UICONTROL Reports] > [!UICONTROL Custom Reports] lists your existing reports, including reports that were generated, those that are scheduled for future generation, and those that failed. The "[!UICONTROL Report Run]" column shows dates on which the report was triggered beginning on 22 August 2024. By default, all unarchived reports created by the user are listed, with the most recent on top. You can further filter the list by status, whether the report is recurring or one-time, the report type, the destination type, and the report creator. 

You can create new custom reports, edit existing reports or duplicate them to create new reports, run reports immediately, download any report instance from the last four months, and delete reports. 

## Report statuses {#custom-report-status}

* **[!UICONTROL Yet to start]:** The report has never been run.

* **[!UICONTROL Report generating]:** The report is currently being created.

* **[!UICONTROL Ready to download]:** (Recurring reports only) One or more instances of the report is available to download, and more report instances are scheduled.

* **[!UICONTROL Failed]:** The report job failed. To see why individual report instances failed for a report row, click ![the Down arrow](/help/dsp/assets/chevron-down.png "the Down arrow") next to [!UICONTROL Download]. Failed report jobs are indicated with an error icon (![error indicator](/help/dsp/assets/indicator-critical.png "error indicator")). Hold the cursor over the error icon for a description of the error.

* **[!UICONTROL Completed]:** For non-recurring reports, the report is completed. For recurring reports, all report instances are completed. You can download all reports completed in the last four months.

* **[!UICONTROL Archived]:** The report is archived and can't be run. This status is set when report generation fails multiple times for a report. Currently, you can't set this status from the user interface.

>[!MORELIKETHIS]
>
>* [Create a custom report](/help/dsp/reports/report-create.md)
>* [Download a custom report](/help/dsp/reports/report-download.md)
>* [Custom report settings](/help/dsp/reports/report-settings.md)
>* [FAQs about custom reports](/help/dsp/reports/faq-reports.md)
>* [Types of performance reports in campaign management views](/help/dsp/campaign-management/reports/campaign-reports-about.md)
>* [Available report columns](/help/dsp/reports/report-columns.md)
>* [About report destinations](/help/dsp/reports/report-destinations/report-destination-about.md)
>* [Use custom report data in Google Data Studio](/help/dsp/reports/report-google-data-studio.md)
