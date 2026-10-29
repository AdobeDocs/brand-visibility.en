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

## Why H1 and meta tags matter

Your H1 heading, page title, and meta description are among the first things search engines and AI answer engines read to understand what a page is about. Clear, well-targeted tags help your pages rank for the searches that matter, earn more clicks from search results, and be represented accurately when AI-generated answers cite your content. When these tags are missing, too long, or vague, even valuable pages can be overlooked. H1 & Meta Tags finds the pages with the most room to improve and suggests a rewrite of all three tags. It supports both SEO (ranking in traditional search) and GEO (generative engine optimization: being understood and cited by AI answer engines).

This opportunity is currently in beta. In ABV it appears as **[beta] Optimize H1 & Metatags**.

## Which pages we focus on

ABV classifies the pages on your site by search intent so effort goes where it has the most impact. H1 & Meta Tags focuses on the pages that drive your revenue. Utility pages and other excluded page types are not included.

## How we choose which pages to optimize

1. **Match each page to a keyword cluster.** ABV groups your pages into topic clusters based on the searches they serve, using search data from Semrush. The cluster supplies the page's primary keyword. Brand names (yours or your competitors') are filtered out. A page that doesn't belong to a relevant cluster is skipped rather than given a guessed keyword.
2. **Pick the best page per keyword.** When several of your pages target the same cluster, only the strongest candidate is optimized, so your own pages don't compete with each other for the same search.
3. **Check the current ranking.** The page must rank between positions 4 and 100 for its keyword. Pages in positions 4 to 20 are prioritized, because small improvements there can move a page onto the first page of results or higher on it. New pages that don't rank yet are still included, at lower priority. Pages already in the top 3 are left alone.
4. **Confirm the page can be indexed.** Before any suggestion is generated, ABV confirms the page loads, is not marked noindex, is not blocked by robots.txt, and does not redirect to another site. A rewrite can't help a page that search engines and AI answer engines can't see.
5. **Prioritize by opportunity.** Pages are ranked by search volume multiplied by the gap between the click-through rate the page could earn at a better position and the rate it earns today. Your biggest opportunities appear first.

## What it checks

For each selected page, ABV reviews the H1, title, and meta description against these targets:

| Tag | Ideal length | Maximum length |
|---|---|---|
| Title | 40 to 60 characters | 75 characters |
| Meta description | 140 to 160 characters | 175 characters |
| H1 | 70 characters or fewer | 75 characters |

The issues it flags are:

- **Missing:** the page has no H1, title, or meta description.
- **Too long or above ideal length:** the tag is longer than the maximum, or longer than the ideal range.
- **Too short:** the title is under 40 characters, or the meta description is under 140 characters.
- **Missing primary keyword:** the tag doesn't include the keyword the page is meant to rank for.
- **Multiple H1s:** the page has more than one H1 heading.

When a tag has no issue but the rewrite is still a clear improvement, the suggestion is labeled as a content optimization.

## What shapes each suggestion

- **Primary keyword:** the H1 and title include the page's primary keyword, phrased naturally rather than forced in. Related keywords from the same cluster can appear in the meta description.
- **Page content:** suggestions stay grounded in what the page actually says. Claims, products, or offers that aren't on the page are not added.
- **Brand guidelines:** when brand guidelines have been provided, they are factored into the rewrite so suggestions stay on-brand. Your existing title format (for example, a brand name after a separator) is kept.
- **Search intent:** conversion pages get commercial framing that encourages action, while informational pages stay informational.
- **Page type and locale:** H1 length is tuned to the page type (for example, shorter for a homepage), and spelling follows the page's language and region.

## What you get

A suggested H1, title, and meta description for each page, each with a short rationale explaining the change. Every suggestion is checked automatically before you see it: lengths must fall within the targets, the primary keyword must be present where expected, and terms that aren't supported by the page are flagged. A suggestion that misses the length targets gets one more attempt. If a tag can't be improved safely, its current value is kept.

For each page, the suggestions table shows the **Page**, its **Issues**, and its **Agentic Traffic (4 Weeks)**. Expand a row to see, for each tag:

- The **Primary Keyword**, the page's **Current Ranking** for it, and its **Search Volume**.
- The **Current Value** and the **Suggested Value**, marked **AI generated**.

## Review and deploy

- **Edit before you deploy:** use **Edit suggestion** to adjust any suggested value. You can also use **Open in AEM Editor** to view or edit the page in your author instance.
- **Deploy at the source:** select the suggestions you want and choose **Deploy optimizations**. ABV writes the change to your content source. On AEM as a Cloud Service, the H1, title, and meta description can all be updated. On Edge Delivery Services, the title and meta description can be updated, but the H1 cannot. Each change is tested before it is applied to your live site, and deployed suggestions move to the Fixed tab. If your site isn't connected to an AEM author instance or Edge Delivery Services content source, choosing Deploy optimizations lets you contact Adobe to set it up.
- **Manage suggestions:** choose **Mark as Fixed** if you've made the change yourself, or **Ignore Suggestions** to set suggestions aside. Ignored suggestions are kept in the **Ignored Suggestions** tab.
