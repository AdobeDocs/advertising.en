---
title: Performance-based recommendations for standard ads
description: Review and download performance-based recommendations in Adobe Advertising Creative, generate flexible HTML5 ad variations, and assign new ads to experiences.
feature: Creative Experiences
product_v2:
  - id: a829a185-511f-4bf8-8dcf-9e684f8011cf
    internal-label: Advertising
feature_v2:
  - id: d0d9f2ed-c163-44e1-97a1-4ace121416b8
    internal-label: Creative
subfeature_v2:
  - id: f1a0ef49-c5d6-4fdf-b0dc-ae6685afe30b
    internal-label: Creative experiences
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
---
# Performance-based recommendations for standard ads

<!-- Verify and edit all before publishing. -->

The **[!UICONTROL Recommendations]** feature provides suggestions for changing individual ad elements, such as headlines, CTAs, and background images, in standard ads used in your experiences. Review the recommendations and their projected KPI impact, then use the [!UICONTROL Ad Variations Generator] to create new variations of eligible flexible HTML5 display creatives.

Recommendations help you decide which ad content to change. They don't automatically change your existing ads or replace the [creative rotation and optimization settings](experience-about.md#ad-serving-and-optimization) that determine which ads are served.

>[!NOTE]
>
>Projected impact is an estimate, not a guarantee of improved campaign performance.

## Availability {#availability}

<!-- This might just be during closed beta -->

The **[!UICONTROL Recommendations]** feature must be enabled for your account. The **[!UICONTROL Recommendations]** column is available in both card and table views of **[!UICONTROL Experiences]** for users with access to the feature, whether or not **[!UICONTROL Metrics]** is enabled.

Recommendation-based ad generation is available for flexible HTML5 display creatives. For an experience with decision tree targeting, the selected bundle must contain at least one flexible creative. For an experience without decision tree targeting, the selected creative must be flexible.

You can review recommendations for other standard creatives when recommendations are available, but you can't open the recommendation-based generator for a selection that contains no flexible creatives. Dynamic-ad recommendations aren't currently supported.

## View recommendations {#view-recommendations}

1. In the main menu, click **[!UICONTROL Creative]** > **[!UICONTROL Experiences]**.

1. In the **[!UICONTROL Recommendations]** column for the experience, click the information icon.

   The summary shows the total number of recommendations, the **[!UICONTROL Addressed]** and **[!UICONTROL Open]** counts, and up to three bundles or creatives with the most open recommendations.

1. Click **[!UICONTROL View all recommendations]**.

   The recommendations view opens with the **[!UICONTROL Overall]** tab selected. It shows summary counts and projected KPI impact, followed by recommendations organized according to the experience structure:

   * **With decision tree targeting:** Each **[!UICONTROL Target]** group represents a targeting branch and contains rows for its creative bundles.

   * **Without decision tree targeting:** Each **[!UICONTROL Tag]** group represents an ad tag and contains rows for its creatives.

1. Expand a bundle or creative row to review its recommendations.

   Each row includes the recommendation count and performance metrics, such as impressions, clicks, CTR, and click-through and view-through conversions. Recommendations include the suggested change and projected uplift, which may be shown as a range when affected creatives have different impact values.

1. (Optional) Click **[!UICONTROL Show more]** next to a truncated recommendation to read the full text. Click **[!UICONTROL Show less]** to collapse it.

>[!NOTE]
>
>When an experience has no open recommendations, **[!UICONTROL View all recommendations]** is disabled. The summary indicates whether recommendations aren't available yet or all recommendations have been addressed.

## Download recommendations {#download-recommendations}

1. [Open the recommendations view](#view-recommendations).

1. Do one of the following:

   * To download recommendations across the experience, click **[!UICONTROL Download]** in the header.

   * To download recommendations for one targeting branch or ad tag, click the download icon for that group.

   The recommendations are downloaded as a CSV file.

## Generate ad variations from recommendations {#generate-variations}

### Open the generator {#open-generator}

1. [Open the recommendations view](#view-recommendations).

1. Next to the applicable bundle or creative, click **[!UICONTROL Apply Recommendations]**.

   The [!UICONTROL Ad Variations Generator] opens with the source creative context. For experiences with decision tree targeting, the session is scoped to the selected targeting branch and bundle. For experiences without decision tree targeting, it's scoped to the selected ad tag and creative.

   >[!NOTE]
   >
   >If **[!UICONTROL Apply Recommendations]** is disabled, hold the cursor over the button to see the reason. The selection may contain no flexible creatives, or the targeting details needed to open the generator may be unavailable. A paused bundle alone doesn't prevent you from generating variations.

### Select and apply recommendations {#apply-recommendations}

1. In the **[!UICONTROL AI Assistant]** panel, click **[!UICONTROL Show me all the recommendations]**, or enter a request in the chat field.

   You can also click **[!UICONTROL Show me recommendations for specific creative]** to start a request for an individual creative.

1. Review the recommendation checklist. Each recommendation shows the ad element, suggested change, KPI impact, and affected sizes and languages.

   Recommendations labeled **[!UICONTROL Out of scope]** are visible but can't be selected.

1. Select the check box next to each recommendation to apply, and deselect any that you don't want to apply.

1. Click **[!UICONTROL Apply selected]**.

   The selected recommendations are sent to the AI assistant to generate ad variations. Review the resulting concepts and variations on the canvas.

1. (Optional) Refine the results by sending follow-up requests in chat. To reference a specific concept or variation, use its **[!UICONTROL Add to chat]** action.

   For general canvas and editing controls, see [Manage standard ads in Creative Studio](/help/creative/creative-studio/creative-studio-manage-standard-ads.md#generate-standard-ads). Recommendation-based sessions have different saving behavior, as described below.

### Give feedback or restore recommendations {#recommendation-feedback}

* To mark a recommendation as helpful, hold the cursor over the recommendation and click the thumbs-up button. This records feedback; it doesn't generate or activate ads.

* To hide a recommendation, hold the cursor over the recommendation and click the thumbs-down button. The request is sent to the AI assistant.

* If a checklist displays hidden recommendations with a **[!UICONTROL Restore selected]** action, select the recommendations to restore and click **[!UICONTROL Restore selected]**.

Earlier checklists become read-only when the conversation moves to another turn. Use the current checklist to select recommendations.

## Save and assign the generated ads {#save-and-assign}

>[!IMPORTANT]
>
>Saving the generated ads creates new creatives in the creative library. It doesn't automatically assign the new creatives or bundles to the experience. Complete the applicable assignment and optimization steps below before using the new ads in the experience.

### Experiences with decision tree targeting {#save-targeted}

1. When you're satisfied with the generated concepts, click **[!UICONTROL Save Standard Ads]** in the header.

   The button is disabled until at least one concept exists.

1. In the **[!UICONTROL Save Standard Ads]** dialog:

   * Review the **[!UICONTROL Advertiser]** and **[!UICONTROL Creative Library]**. They are set from the source context and aren't editable.

   * Select the concepts to save, and deselect any that you don't want to save.

   * Review or change the **[!UICONTROL Bundle name]** for each selected concept. Names are prefilled using the source bundle name followed by `-recommendations-` and a counter. Each selected concept is saved to its named bundle.

   * Review or change each variation's **[!UICONTROL Name]**, **[!UICONTROL Language]**, and click-through URLs.

   The **[!UICONTROL Attach to Bundles]** toggle isn't shown in this workflow; the saved creatives are attached to bundles.

1. Click **[!UICONTROL Save Standard Ads]**.

   The creatives and bundles are saved to the source creative library. You return to the originating experience. For a published, live decision tree, the branch's bundle assignment and optimization dialog opens.

1. If the branch's bundle assignment and optimization dialog opens:

   1. On the **[!UICONTROL Assign Bundles]** tab, select the check box next to each new bundle to assign.

   1. (Optional) On the **[!UICONTROL Creative optimisation]** tab, review or change the [rotation and scheduling settings](experience-optimization-scheduling-targeting.md#rotation-settings).

   1. Click **[!UICONTROL Save]** to save the branch changes.

   If the dialog doesn't open, [edit the experience](experience-edit-targeting.md) to [assign the bundles](experience-assign-creative-bundles.md) and [configure optimization and scheduling](experience-optimization-scheduling-targeting.md). Follow the applicable save and publish steps for the editor you're using.

### Experiences without decision tree targeting {#save-nontargeted}

1. When you're satisfied with the generated concepts, click **[!UICONTROL Save Standard Ads]** in the header.

1. In the **[!UICONTROL Save Standard Ads]** dialog:

   * Review the **[!UICONTROL Advertiser]** and **[!UICONTROL Creative Library]**. They are set from the source context and aren't editable.

   * Select the concepts to save, and deselect any that you don't want to save.

   * Review or change each variation's **[!UICONTROL Name]**, **[!UICONTROL Language]**, and click-through URLs.

   The **[!UICONTROL Attach to Bundles]** toggle isn't shown in this workflow; the creatives are saved without bundle attachment.

1. Click **[!UICONTROL Save Standard Ads]**.

   The new creatives are saved to the source creative library, and you return to the originating ad tag.

1. [Assign the new creatives to the ad tag](experience-tag-assign-creatives.md), then review the [creative optimization and scheduling settings](experience-optimization-scheduling-no-targeting.md).

>[!MORELIKETHIS]
>
>* [About experiences in Advertising Creative](experience-about.md)
>* [Manage standard ads in Creative Studio](/help/creative/creative-studio/creative-studio-manage-standard-ads.md)
>* [Generate variations of flexible HTML5 creatives](/help/creative/creative-libraries/creative-generate-variations.md)
>* [Assign and unassign creative bundles to a final node](experience-assign-creative-bundles.md)
>* [Assign creatives to an ad tag for experiences without targeting](experience-tag-assign-creatives.md)
