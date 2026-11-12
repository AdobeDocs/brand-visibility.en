---
title: H1 & Meta Tags
description: Learn how Adobe Brand Visibility identifies pages with the most room to improve their H1, title, and meta description, and helps you review and deploy suggested rewrites.
feature: Opportunities
product_v2:
  - id: d830747e-f8f3-4fce-8eff-d53b333b1639
    internal-label: Brand Visibility
feature_v2:
  - id: e1b649f0-0a61-46e4-9082-64d5cb2576c6
    internal-label: Opportunities
subfeature_v2:
  - id: bbfc1b77-44c5-4fe8-b65f-ec160fe0d021
    internal-label: Content optimization
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
---

# H1 & Meta Tags

Your H1 heading, page title and meta description are among the first things search engines read to understand what a page is about. Clear, well-targeted tags help your pages rank for the searches that matter and earn more clicks from search results. Rankings can also matter for AI answers: for some prompts, AI answer engines run their own web searches to find sources, so pages that rank well for those searches are easier to find. When these tags are either missing or too long and vague, then even valuable pages can be overlooked. H1 & Meta Tags finds the pages with the most room for improvement and suggests rewrites for the tags. It supports both SEO (ranking in traditional search) and GEO (generative engine optimization: being discovered by AI answer engines when they search the web).

>[!NOTE]
>
>This opportunity is currently in beta. In Adobe Brand Visibility it appears as **[Beta] Optimize H1 & Metatags**.

## Requirements for using H1 & Meta Tags

H1 & Meta Tags is currently available to customers who meet **both** of the following requirements:

- **Website size:** Your website has fewer than 10,000 pages.
- **Business type:** Your business is not an e-commerce business.

## Which pages are the primary focus

Adobe Brand Visibility classifies the pages on your site by search intent: conversion, commercial (comparison and evaluation) and informational. H1 & Meta Tags covers all three and tailors each rewrite to the page intent. Navigational pages and excluded page types (such as utility pages) are not included.

## How are pages selected for optimization

1. **Match each page to a keyword cluster.** Adobe Brand Visibility groups your pages into topic clusters based on the searches they serve, using search data from Semrush. The cluster supplies the page's primary keyword. Brand names (yours or your competitor's) are filtered out. A page that doesn't belong to a relevant cluster is skipped rather than given a guessed keyword.
2. **Pick the best page per keyword.** When several of your pages target the same cluster, only the strongest candidate is optimized, so your own pages don't compete with each other for the same search.
3. **Check the current ranking.** Adobe Brand Visibility looks at pages that rank between positions 4 and 100 for their keyword, and at pages that don't rank for it yet. Pages in positions 4 to 20 are prioritized, because small improvements there can move a page onto the first page of results or higher on it. Pages that don't rank yet are included at lower priority. Pages already in the top 3 are left alone.
4. **Confirm the page can be indexed.** Before any suggestion is generated, Adobe Brand Visibility confirms the page loads, it is not marked noindex,it is not blocked by robots.txt and does not redirect to another site. A rewrite can't help a page that search engines and AI answer engines can't see.
5. **Prioritize by opportunity.** Pages are ranked by search volume multiplied by the gap between the click-through rate the page could earn at a better position and the rate it earns today. Your biggest opportunities appear first.

## What it is checked once a page is selected for optimization

For each selected page, Adobe Brand Visibility reviews the H1, title and meta description against these targets:

| Tag | Ideal length | Maximum length |
|---|---|---|
| Title | 40 to 60 characters | 75 characters |
| Meta description | 140 to 160 characters | 175 characters |
| H1 | 70 characters or fewer | 75 characters |

The issues it flags are:

- **Missing:** the page has no H1, title or meta description.
- **Too long or above ideal length:** the tag is longer than the maximum, or longer than the ideal range.
- **Too short:** the title is under 40 characters, or the meta description is under 140 characters.
- **Missing primary keyword:** the tag doesn't include the keyword the page is meant to rank for.
- **Multiple H1s:** the page has more than one H1 heading.

When a tag has no issue but the rewrite is still a clear improvement, the suggestion is labeled as a content optimization.

## What shapes each suggestion

- **Primary keyword:** the H1 and title include the page's primary keyword, phrased naturally rather than forced in. Related keywords from the same cluster can appear in the meta description.
- **Page content:** suggestions stay grounded in what the page actually says. Claims, products or offers that aren't on the page are not added.
- **Brand guidelines:** when brand guidelines have been provided, they are factored into the rewrite so suggestions stay on-brand. Your existing title format (for example, a brand name after a separator) is kept.
- **Search intent:** conversion pages get commercial framing that encourages action, while informational pages stay informational.
- **Page type:** H1 length is tuned to the page type (for example, shorter for a homepage). Suggestions are currently generated in English.

## What is delivered

A suggested H1, title and meta description for each page, each with a short rationale explaining the change. Every suggestion is checked automatically before you see it: lengths must fall within the targets, the primary keyword must be present where expected and terms that aren't supported by the page are flagged. A suggestion that misses the length targets gets one more attempt. If a tag can't be improved safely, its current value is kept.

For each page, the suggestions table shows the **Page**, **Issues** and the **Agentic Traffic (4 Weeks)**. Expand a row to see, for each tag:

- The **Primary Keyword**, the page's **Current Ranking** for it and the **Search Volume**.
- The **Current Value** and the **Suggested Value**, marked **AI generated**.

## Review and deploy

For each suggestion, you can:

- **Edit before you deploy:** use **Edit suggestion** to adjust any suggested value. You can also use **Open in AEM Editor** to either view or edit the page in your author instance.
- **Deploy at the source:** select the suggestions you want and choose **Deploy optimizations**. Adobe Brand Visibility writes the change to your content source. On AEM as a Cloud Service, the H1, title and meta description can all be updated. On Edge Delivery Services, the title and meta description can be updated but the H1 cannot. Each change is tested before it is applied to your live site, and deployed suggestions move to the Fixed tab. If your site isn't connected to an AEM author instance or Edge Delivery Services content source, choosing Deploy optimizations lets you contact Adobe to set it up.
- **Manage suggestions:** choose **Mark as Fixed** if you've made the change yourself, or **Ignore Suggestions** to set suggestions aside. Ignored suggestions are kept in the **Ignored Suggestions** tab.

## Deploying the optimization

The H1 & Meta Tags opportunity applies approved heading and metadata updates directly to your content source. The changes become part of your authored content rather than a separate version of the page served at the edge.

Deployment is available only for eligible suggestions on sites with a connected, supported content source. You must have the required permissions to update the affected content.

| Content source | Supported updates |
|---|---|
| Adobe Experience Manager as a Cloud Service | H1 heading, page title and meta description |
| Edge Delivery Services with a supported Google Docs source | Page title and meta description in the page's Metadata block. H1 deployment is not supported through this document-based workflow. |

1. Select the suggestions you want to apply.
2. Select **Deploy optimizations**.
3. Review the selected updates in the deployment review dialog.
4. Select **Deploy at source** to submit the updates.

>[!NOTE]
>
>Deploying an optimization updates the content source. It does not automatically publish the changes to your live site.

### Reviewing the source changes

Check the deployment result for each selected suggestion. If a suggestion could not be applied, review the reported reason before trying again. Keep in mind that selecting multiple suggestions does not mean every update was successfully deployed.

For AEM as a Cloud Service, open the affected page in AEM author and review the updated heading and metadata.

For supported Google Docs-based Edge Delivery Services sites, review the title and description in the source document's Metadata block. Generate or refresh the page preview through your usual workflow, then check the updated values before publishing.

>[!NOTE]
>
>Some AEM templates use the same source field for the H1 heading and page title. Changing one can also change the other. Review any shared-field information in the suggestion and check both values when reviewing the update.

### Publishing the updated content

When you are satisfied with the changes, follow your usual review, approval and publishing workflow.

For AEM as a Cloud Service, publish the updated content from AEM author. For supported Google Docs-based Edge Delivery Services sites, review the updated preview and publish the page through your usual Edge Delivery Services workflow.

Until the content is published, the changes remain in the authoring or preview environment. Once published, they become part of the public page and are available to both people and AI agents.

Check the public page's H1 heading, browser-tab title and meta description. The meta description is part of the page's metadata and is not usually visible in the page body. Search engines and AI answer engines may take time to discover the published updates.

### Reverting an optimization

To undo an optimization, restore the previous heading or metadata values in the content source using your usual content-management workflow. For AEM as a Cloud Service, restore the values in AEM author. For supported Google Docs-based Edge Delivery Services sites, restore the metadata values in the source document.

Review the restored values before publishing them. If the optimization has already been published, publish the restored content so the change is also reflected on the live site. Restoring content in the source alone does not update the published page.
