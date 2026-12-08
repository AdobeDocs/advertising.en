---
title: FAQs about custom reports
description: Learn more about custom reports, including household reports and conversion path analysis reports.
exl-id: 3ffd178e-de41-4663-b85f-bd8ce3eb0dad
TQID: https://experienceleague.adobe.com/3AN4vKu3BF-c4jwMusI402Z7lTLY0Nf30uwLZWBUE1E
product_v2:
  - id: a829a185-511f-4bf8-8dcf-9e684f8011cf
    internal-label: Advertising
feature_v2:
  - id: ee30758d-9ffe-4cd7-8f26-0d4394f041f6
    internal-label: Demand Side Platform
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: c2be0313-b3ae-45e0-b454-d20bf54b23f2
    internal-label: Measurement
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
---
# FAQs about custom reports

## [!DNL Google Sheets] and [!DNL Data Studio]

### Does [!DNL Data Studio] connect directly to DSP?

No. DSP delivers custom report data to [!DNL Google Sheets]. You connect the spreadsheet to [!DNL Data Studio] using its native [!DNL Google Sheets] connector. See "[Use custom report data in Google Data Studio](google-data-studio.md)."

### Does a new DSP report immediately refresh my dashboard?

DSP report delivery and [!DNL Data Studio] data freshness are separate. Check the latest data in the spreadsheet and the data source's freshness settings in [!DNL Data Studio].

### Can I enrich the report data with data from other sources?

Yes. Use a dedicated worksheet for DSP delivery, and keep enrichment data and formulas in separate worksheets. Don't configure different reports to write to the same delivery worksheet.

## Conversion reports

### How do the [!UICONTROL Conversion] report and the [!UICONTROL DSP Self-Attributed Conversions] report differ?

Both reports use the same dimensions, metrics, and attribution models, including click-through and view-through breakdowns.

In most reports, including the [!UICONTROL Conversion] report, a conversion is credited to the last click before the conversion. When a customer sees a DSP ad and later clicks a search ad before converting, that DSP exposure often doesn't appear in your conversion numbers.

The [!UICONTROL DSP Self-Attributed Conversions] report, however, connects conversions back to the DSP impressions and clicks that preceded them so that you can understand DSP's broader contribution to the journey. Think of this report as a complementary view of DSP's contribution, not a correction to the [!UICONTROL Conversion] report. It's most useful for advertisers who use both Advertising DSP and Advertising Search, Social, & Commerce.

Because the two reports use different methods to connect conversions to ads, their metric totals won't match. This is expected, not a discrepancy.

## Household reports

### The [!UICONTROL Household Reach & Frequency] report

#### How are [!UICONTROL Household Reach & Frequency] reports different from other custom reports?

The [!UICONTROL Household Reach & Frequency] report measures reach, impression, and frequency across various dimensions at a household level based on IP address. The other custom reports are generated at the device or cookie level.

For example, even if one impression is served to three devices within one household, the Unique Household Reached metric is one.

##### Supported dimensions

The [!UICONTROL Household Reach & Frequency] report supports the [following dimensions](/help/dsp/reports/report-columns.md): "[!UICONTROL Campaign]," "[!UICONTROL Package]," "[!UICONTROL Placement]," "[!UICONTROL Site/Apps]" (which doesn't provide access to overlap metrics), "[!UICONTROL Media Type]," "[!UICONTROL Feed Type]," "[!UICONTROL Device]," "[!UICONTROL Publisher]," "[!UICONTROL Audience]," "[!UICONTROL Creative Length]," and user-created placement "[!UICONTROL Tags]." |

##### Supported metrics

The [available metrics](/help/dsp/reports/report-columns.md) include:

* Overlap metrics: [!UICONTROL Frequency Overlap], [!UICONTROL Measurable Impressions (Overlap)], and [!UICONTROL Unique Household (Overlap)].

  Overlap metrics are the values that occur only for the reported dimension or combination of dimensions, and not for other dimensions. <!-- For example, it might show the ?? -->

* Non-overlap metrics: [!UICONTROL Frequency], [!UICONTROL Incremental Household Reached], [!UICONTROL % Incremental Household Reached], [!UICONTROL Impressions], [!UICONTROL Measurable Impressions], and [!UICONTROL Unique Household Reached]

Conversion metrics and custom goals aren't supported.

#### What's the difference between the overlap and non-overlap metrics?

The following figure shows three metrics (Unique Household Reached, Incremental Household Reached, and Incremental Household (Overlap)) for three campaigns (A, B, and C).

![Illustration of household overlap metrics](/help/dsp/assets/household-overlap-metrics-illustration.png "Illustration of household overlap metrics")

* Unique Household Reached (Total) provides the Unique Household reached by each of the campaigns or the total area of each of the circles. In the figure, Unique Household Reached by A = Incremental Household Reached by A + (A+B) + (A+C) +(A+B+C)

* Incremental Household Reached is the Unique Household that's been reached only by a campaign. In the figure, Incremental Household Reached by A, B, C are the Incremental Household Reached by A, B, C respectively.

* Incremental Household (Overlap) is the Unique Household reached by the campaign or combination of campaigns. In the figure, the Incremental Household Reached by A, C is A+C.

#### Workflow

Follow the normal steps to [create a custom report](report-create.md).

The [!UICONTROL Household Reach & Frequency] report can include only one dimension. It also can include either a) overlap metrics by any dimension except for Site/Apps or b) non-overlap metrics, but not both.

#### What are some limitations of the [!UICONTROL Household Reach & Frequency] report?

Reports with overlap metrics output intersections of up to three values. For example, if you use the metric [!UICONTROL Unique Household (Overlap)] for 10 placements, then you can see the unique households reached by individual placements, common households reached by a combination of any two placements, and common households reached by combinations of any three placements. You can't see common households reached by four or more placements.

For dimensions other than campaign, package, or placement, the report supports up to 10 values in each dimension. For example, to generate a [!UICONTROL Unique Household Reached] report for the [!UICONTROL Audience] dimension, the number of unique audiences should be less than or equal to 10. If you include more then 10 unique audiences, then a blank report is generated. 

#### Why are the frequency and unique reach values different between my [!UICONTROL Custom] reports and the [!UICONTROL Household Reach & Frequency] report?

These metrics in [!UICONTROL Household] reports are calculated using the actual count of IP addresses, whereas the metrics in the [!UICONTROL Custom] report use estimated numbers calculated using models. However, the discrepancy should be less than 10%.

#### How do I configure the report for the [!UICONTROL Placement Tags] dimension?

To create tags for the placement, [open the placement settings](/help/dsp/campaign-management/placements/placement-edit.md) and enter values in the [[!UICONTROL Placement Tags] field](/help/dsp/campaign-management/placements/placement-settings.md).

When a placement includes multiple tags, the report considers the entire string as one tag. The report includes one row for each unique string.

### The [!UICONTROL Household Conversions] report

#### Can I deliver [!UICONTROL Household Conversions] reports to [!DNL Google Sheets]?

No. [!DNL Google Sheets] destinations aren't supported for [!UICONTROL Household Conversions] reports.

#### Which attribution methods are supported in [!UICONTROL Household Conversions] report?

Two types of attribution methods are supported:

* [!UICONTROL Unique]: Counts the number of times a dimension value (such as a device or placement) was on the path to conversion. 

* [!UICONTROL Multi-Touch Attribution (MTA)]:  Distributes the credit of each conversion based on the frequency of occurrence of the dimension value (such as a device or placement) on the path to conversion. For example, if there were total of 10 impressions before conversion, with 8 on CTV and 2 on Mobile, then 80% of the credit (0.8) is given to CTV screens and 0.2 to Mobile.

#### How does household conversion reporting differ from CTV view-through reporting in Adobe Analytics?

* In [!DNL Analytics], the [!DNL CTV View-Through Conversion] report shows the number of conversions for which a CTV impression was the last touchpoint before the conversion. In contrast, the DSP [!UICONTROL Household Conversions] report shows the number of unique households that were exposed to a CTV impression at any point within the defined lookback window prior to conversion.

* In [!DNL Analytics], attribution logic assigns conversions exclusively to the last touchpoint from Adobe Advertising. In contrast, the DSP [!UICONTROL Household Conversions] report supports additional attribution models, *[!UICONTROL Unique]* and *[!UICONTROL Multi-Touch Attribution (MTA)]*.

* [!DNL Analytics] report data is particularly valuable to analyze by marketing channels, site engagement metrics, and so on. The DSP [!UICONTROL Household Conversions] report offers more granular insights by allowing conversion data to be split by various dimensions, such as media type and publisher.

### [!UICONTROL Household Reach & Frequency] and [!UICONTROL Household Conversions] reports vs. data from [!DNL Advanced Measurement Services]

For advanced reporting on household-based reach and frequency or conversions, the [[!DNL Strategic Advertising Consulting] team](/help/dsp/introduction/advanced-measurement-services.md) can provide highly customizable reports along with holistic strategic recommendations. For more information about [!DNL Advanced Measurement Services], contact your Adobe Account Team.

#### If I'm already using [!DNL Advanced Measurement Services], why should I use the [!UICONTROL Household Reach & Frequency] and [!UICONTROL Household Conversions] reports?

The [!UICONTROL Household Reach & Frequency] and [!UICONTROL Household Conversions] reports empowers clients to pull household-level reach, frequency, and conversion metrics respectively autonomously in real time.

#### Can I use both the [!UICONTROL Household Reach & Frequency] and [!UICONTROL Household Conversions] reports and [!DNL Advanced Measurement Services]?

The ideal use case is to use both the [!UICONTROL Household] report and the [!DNL Advanced Measurement Services] reporting and consulting services together. Consider the [!UICONTROL Household] report as transactional, meant to inform day-to-day optimizations, and [!DNL Advanced Measurement Services] as more strategic, meant to inform holistic learnings and takeaways tied to overarching business objectives.

## Conversion path analysis reports

### How does the [!UICONTROL Path to Conversion] report compare to reports created by [!DNL Advanced Measurement Services] and Adobe Analytics Analysis Workspace?

| | [!UICONTROL Path to Conversion] Report | Advanced Measurement Services Halo Effect on Search Reporting | Reports in Analysis Workspace |
| --- | --- | --- |---|
| Customer Value | Generate a self-serve custom report to understand which paths of the ad journey led to more conversions to boost optimization | Understand the influence of connected TV (CTV) tactics on search clicks | Understand the influence of your holistic Adobe Advertising investment, alongside other marketing channels, on search clicks |
| Household Level | Yes | Yes | No |
| Is CTV Supported? | Yes | Yes | Yes |
| Attribution Methodology | The last-touch event (impression or click) must be within the lookbook window. | Uniques | Last-touch |
| | Interaction points more than 30 days before the last-touch event are considered for the conversion path. | (CTV receives credit, regardless of where the CTV exposure occurs in the user's path-to-click) | (CTV gets credit if the impression is the last event in the lookback window AND there is no paid click from other formats either before or after CTV exposure) |
| Level of Reporting | Granular | Granular | Broad |
| | (Channel Type, Creative/Ad, Keyword, Paths, Length, Time-To-Conversion) | (CTV Tactic, CTV App/Publisher) | (Adobe Advertising & Other Marketing Channels) |
| Marketing Channels | DSP + Search (from Search, Social, & Commerce) | DSP + Search (from Search, Social, & Commerce) | Marketing Channels not tracked by the Adobe Advertising clickthrough EF ID (such as Organic Search, Organic Social, Email, and Affiliate |
| Conversion Metrics supported | Metrics tracked using the Adobe Advertising event pixel (AMO ID) and Adobe Analytics tracking | Clicks (no conversions) | Metrics tracked using Adobe Analytics tracking |

For more information about the Advanced Measurement Services Halo Effect on Search Reporting, see "[Advanced measurement solutions](/help/dsp/introduction/advanced-measurement-services.md)."

>[!MORELIKETHIS]
>
>* [About custom reports](/help/dsp/reports/report-about.md)
>* [Create a custom report](/help/dsp/reports/report-create.md)
>* [Edit a custom report](/help/dsp/reports/report-edit.md)
>* [Custom report settings](/help/dsp/reports/report-settings.md)
>* [Available report columns](/help/dsp/reports/report-columns.md)
