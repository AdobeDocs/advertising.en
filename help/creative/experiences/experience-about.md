---
title: About experiences in Advertising Creative
description: Learn how to configure personalized ad experiences and optimize ad elements based on performance.
feature: Creative Experiences
exl-id: 91d4b4e5-c646-4485-8149-89f41dc9c3e6
TQID: 'https://experienceleague.adobe.com/eX9wJedhnS994mEpRna6vL2En7vVXEYWp1xs-hz6iBo'
product_v2:
  - id: a829a185-511f-4bf8-8dcf-9e684f8011cf
    internal-label: Advertising
feature_v2:
  - id: ee30758d-9ffe-4cd7-8f26-0d4394f041f6
    internal-label: Demand Side Platform
  - id: d0d9f2ed-c163-44e1-97a1-4ace121416b8
    internal-label: Creative
subfeature_v2:
  - id: fef5c122-6482-4d17-a8ce-4e70b906f1f4
    internal-label: Audiences
  - id: f1a0ef49-c5d6-4fdf-b0dc-ae6685afe30b
    internal-label: Creative experiences
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
---
# About experiences in Advertising Creative 2.0

Each ad experience can include one ad type (standard display, standard video, dynamic display, or dynamic video). [!DNL Advertising Creative 2.0] provides two different ad experience structures for the ads in a single creative library.

* **Experiences with decision tree targeting:** [!DNL Creative] allows you to configure personalized ad experiences throughout the customer journey using a decision tree model. You can customize all ad elements &mdash; images, headlines, offers, and landing pages &mdash; based on the target audience.

  For example, you could specify the same creative bundle for people in Chicago and New York City who are in a specific Adobe Analytics audience segment but send people in Chicago to different landing pages than New Yorkers. You could also specify a different bundle for people in the segment who live anywhere except Chicago and New York City, and a third bundle for other people who aren't in the segment.

  Targeting options include:

    * Your audience segments from Adobe Audience Manager, Adobe Analytics, and Advertising DSP; any other first-party segments imported for the account; your custom segments from Advertising DSP; third-party segments provided by Advertising DSP; and any existing Advertising DSP audiences built in Audience Library 
    
    * Specific geographical locations, including countries, states, DMAs within the United States, cities, and zip codes
    
    * Viewers for which specific key-value pairs (data pass targets) are passed from the DSP, publisher, or partner (such as SKU=01234567890123 or Cart=empty)
    
    * [!DNL Creative] retargeting pixels and specified attribute values
    
    * Specific device types, operating systems, and browsers

  Once you create a target audience branch in the decision tree, you can pair the target audience with potential creatives by assigning creative bundles to the branch. For each experience, you can customize optimization and scheduling for the creative bundles and change the default landing pages and tracking URLs<!-- later: and any flexible attributes --> for individual creatives in each bundle.

  The default AI-driven decision tree editor (Beta) allows you to describe the tree or changes you want to the AI agent, review the result, and edit the interactive canvas directly. You can also use the existing manual editor. Both editors configure the same type of targeted experience. See [The decision tree layout](experience-decision-tree.md) and [Edit an experience with decision tree targeting](experience-edit-targeting.md).

* **Experiences without decision tree targeting:** [!DNL Creative] optimizes the ad elements for the ad experience without narrowing the audience. For each experience, you specify start and end dates and some default settings, but much of the workflow isn't directly within the experience. Instead of adding creatives directly to the experience, use [!UICONTROL Tag Manager] to create an ad tag for each ad size for the experience and then add creatives to it, configure creative optimization and scheduling, and customize the landing pages and tracking URLs<!-- later: and any flexible attributes -->.

>[!NOTE]
>
> Because the two types of experiences have different workflows, you can't change a non-targeted experience to a targeted experience nor a targeted experience to a non-targeted experience.

## Ad serving and optimization

<!-- MORE -->
<!-- When multiple ad variants qualify for an impression -->

[!DNL Creative] serves first-party ads and triggers third-party ads for the experience based on the specified targeting (when applicable), scheduling, ad rotation, and optimization goal options as well as the available ad inventory.

* **Scheduling:** (Optional) Schedule specific creatives to run during specified, sequential time periods.

* **Ad rotation:** Rotate the creatives algorithmically according to the specified optimization goal; according to a specified bundle sequence; or according to relative weights.

* **Optimization goal:** Optimize ad elements for either the best click-through rate or an existing [Advertising DSP custom goal](/help/dsp/optimization/custom-goal.md)

  [!DNL Creative] optimizes ad experiences by giving impression share to the best performing assets in the experience. For experiences that are targeted to specific audiences, ads can be optimized based on the performance of the individual ad elements for the target audience sets. For experiences without specific audience targets, the ad elements are optimized based solely on the performance of the individual ad elements.

 For example, you can schedule Creative 1 to run during the first two weeks to optimize for click-through rate and Creative 2 to run during the following two weeks to optimize for a specified custom goal.

## Implementing and managing experiences

Once you create a live experience (with all required ad elements), you can [generate a JavaScript or iframe tag for the entire experience](experience-tag-export.md). You can upload the experience tag as an ad to a campaign in Adobe Advertising DSP or implement it as an ad in a third-party DSP.

>[!NOTE]
>
>Hierarchical targeting behavior may vary by DSP. Advertising DSP applies ad-level targeting on top of placement-level targeting.

## Performance data for your experiences

The following performance data are available:

* When you enable the [!UICONTROL Metrics] option in the [!UICONTROL Creative] > [!UICONTROL Experiences] view, each experience card or row indicates the number of impressions and clicks that the experience received.

  ![Metrics option](/help/creative/assets/metrics-option.png "Metrics option")

* You can [view detailed performance data for any experience](experience-performance-details.md) from the [!UICONTROL Experiences] view.

* To monitor performance across your experiences, create a [Custom creative report](/help/creative/reports/report-manage.md).

## Performance-based recommendations {#recommendations}

<!-- May need to add:  When the feature is enabled for your account, t -->

The **[!UICONTROL Recommendations]** column in the **[!UICONTROL Experiences]** view opens suggestions for changing individual elements in standard ads. Review the suggested changes and their projected impact on your key performance indicators, download recommendations, or generate variations of eligible flexible HTML5 display creatives.

Recommendations don't automatically change your ads or creative rotation settings. After saving generated ads, assign the new creatives or bundles to the experience. See [Performance-based recommendations for standard ads](experience-performance-based-recommendations.md).

## Alert indicators

An [!UICONTROL Alerts] column indicates when an experience, or any child creative under it, has an issue. A [!UICONTROL Pulse Panel] icon to the right of the toolbar indicates if any alerts are available for the experience, including any of its child creatives. See "[View alerts](/help/creative/reports/alerts-view.md)" for more information.

## Experience statuses {#experience-statuses}

The status of an experience is set automatically, except for *Deleted,* which you set manually.

| Status | Description |
| ------ | ----------- |
| [!UICONTROL Live] | The experience includes all the required elements, so you can generate an experience tag to implement as an ad in a DSP. A live experience may be scheduled to start in the future. |
| [!UICONTROL Draft] | All branches of the experience aren't assigned creatives, so the experience is incomplete, and you can't generate an experience tag. |
| [!UICONTROL Processing] | A previously live experience was edited but is now incomplete. You can't generate an experience tag for it. **Note:** If you already implemented an experience tag for the experience, then the previously live version can still be served. If you later complete the experience &mdash; making it live again &mdash; then the new version can be served using the existing tag implementation. |
| [!UICONTROL Deleted] | The experience was deleted from [!DNL Creative] and is no longer visible in the [!UICONTROL Experiences] views. |

>[!NOTE]
>
>You can change the status of an ad within a DSP without affecting the experience status in [!DNL Creative].

## The [!UICONTROL Experiences] view

The [!UICONTROL Experiences] view shows all of your targeted and non-targeted experiences. You can see the experience names, status, start and end dates, number and dimensions of the assigned creatives or creative bundles, and whether the experience includes dynamic ads. When you enable the [!UICONTROL Metrics] option in the [!UICONTROL Experiences] view, each experience card or row indicates the number of impressions and clicks that the experience received. When you're in card mode, you can scroll through the creatives in an experience with multiple creatives using the < and > buttons.

You can create and manage your experiences, create and rename ad experience tags, and export the tags in JavaScript and iframe formats for implementation on your DSPs. Advertisers with Advertising DSP can optionally upload ad tags directly to an Advertising DSP campaign.

### Available actions

The following are key actions available. For a full list, see the table of contents for the Creatives > Experiences chapter.

* [Download data within the view](experience-download-view.md)

* [Create](/help/creative/experiences/experience-create-targeting.md) and [edit](/help/creative/experiences/experience-edit-targeting.md) an experience with targeting

* [Create](/help/creative/experiences/experience-create-no-targeting.md), [edit](/help/creative/experiences/experience-edit-no-targeting.md), and [manually create an ad tag](/help/creative/experiences/experience-tag-create-manually.md) for an experience without targeting

* [Clone](experience-clone.md) an experience

* [Preview](experience-preview.md) an experience

* [Share a demo URL](experience-share-demo-url.md) for an experience

* [Export ad tags for an experience](experience-tag-export.md), including optionally uploading ad tags directly to an Advertising DSP campaign

* [Delete](experience-delete.md) an experience

>[!MORELIKETHIS]
>
>* [Create an experience with decision tree targeting](experience-create-targeting.md)
>* [Create an experience without targeting](experience-create-no-targeting.md)
