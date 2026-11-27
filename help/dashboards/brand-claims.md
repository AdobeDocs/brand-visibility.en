---
title: Brand Claims
description: Learn how Brand Claims in Adobe Brand Visibility reveals what AI systems say about your brand and fact-checks claims against evidence, so you can identify perceptions, prioritize claims, and act.
---

# Brand Claims {#brand-claims}

Brand Claims helps you understand how AI systems describe your brand, products and services in AI-generated responses.

AI-generated responses can contain factual statements, comparisons, opinions and other assertions about your brand. Brand Claims identifies and organizes these statements, helping you understand brand perceptions, identify claims that require attention and determine appropriate actions.

Brand Claims also evaluates selected claims against evidence from your own content and external sources through **Fact Checking**. This helps you understand whether the retrieved evidence supports or contradicts the claims AI systems make about your brand.

Brand Claims complements **Brand Presence**. Brand Presence focuses on whether and how your brand appears in AI-generated responses, while Brand Claims focuses on what AI systems say about your brand.

Use Brand Claims to:

* Understand the claims and perceptions AI systems associate with your brand.
* Identify favorable, unfavorable and neutral perceptions.
* Prioritize claims that may require attention.
* Understand the sources shaping your brand's representation.
* Identify claims that are either supported or contradicted by available evidence.
* Review fact-check evidence and the associated sources.
* Review recommended actions for addressing important claims.
* Connect claims to optimization strategies and relevant offsite opportunities.

>[!NOTE]
>
>Not all claims identified by Brand Claims are fact-checked. A fact-check verdict reflects only the evidence retrieved for the claim and does not guarantee that the claim is true or false. Review the associated responses, sources and evidence when evaluating a claim and determining the appropriate action.

## How Brand Claims works {#how-it-works}

Brand Claims analyzes AI-generated responses collected through the prompts you track in **Brand Presence** and identifies individual assertions about your brand.

AI-generated responses may contain information beyond the subject of the original prompt. For example, a response to a product-related prompt may also discuss pricing, sustainability, warranty or other product attributes. Brand Claims identifies these statements when they appear in the analyzed responses.

Brand Claims does not identify claims about subjects that are absent from the analyzed responses. Maintaining relevant prompt coverage in Brand Presence is therefore important for understanding the perceptions AI systems associate with your brand.

Claims can be analyzed using the following signals:

| Signal | What it helps you understand |
|---|---|
| Sentiment | Whether the claim is favorable, unfavorable, or neutral toward your brand. |
| Category | The area of your brand or business associated with the claim. |
| Brand relevance | How directly the claim relates to your brand. |
| Claim type | The type of assertion being made about your brand. |
| Recurrence | How frequently the claim appears across AI-generated responses. |
| Sources | The sources cited by AI systems when making the claim. |
| Fact check | Whether retrieved evidence supports or contradicts the claim, or whether the claim could not be verified. |

These signals help distinguish individual statements from recurring perceptions that may require attention.

### How Fact Checking works {#how-fact-checking-works}

Fact Checking helps you understand whether the claims AI systems make about your brand are backed by evidence.

For each claim it evaluates, Fact Checking compares the claim with evidence from your own content and the open web to determine whether the evidence supports the claim, contradicts it, or does not confirm it.

>[!NOTE]
>
>Fact Checking is available only to paying customers who have access to Brand Claims.

Fact Checking uses two types of sources:

| Source | Description |
|---|---|
| Company sources | Content from your own website that is available to Adobe Brand Visibility. |
| External sources | Pages on the open web. |

For each claim selected for fact-checking, Adobe Brand Visibility:

* Searches the web for relevant pages. Search results are used to identify potential sources and are not used as evidence on their own. A limited number of pages is evaluated for each claim.
* Reads the pages and evaluates whether their content supports, refutes or is not relevant to the claim.
* Retains evidence that can be supported by direct quotations from the source page. For contradicted claims, Fact Checking also attempts to confirm whether the source page states the claim.
* Combines evidence from company and external sources to determine a verdict.

Some evidence is presented as an **AI search summary** rather than a direct quotation. These items are labeled **AI search summary** and identify the cited source. Open the cited source to review the original content.

If a fact check cannot be completed, the claim displays **Not checked**.

Fact Checking covers claims for which Brand Claims also provides recommendations.

### Fact-check verdicts {#fact-check-verdicts}

Fact Checking provides the following results:

| Result | Description | What you can do |
|---|---|---|
| Supported | Retrieved evidence supports the claim. | Consider highlighting the claim in your content. |
| Contradicted | Retrieved evidence refutes the claim. | Review the evidence and its source, then correct the source or publish clearer content where appropriate. |
| Not verified | The retrieved evidence does not confirm or refute the claim. This does not mean the claim is false. | If the claim is accurate and important to your brand, consider publishing authoritative content that clearly states it. |
| Not checked | No conclusive fact check is available for the claim. | Review the claim manually if it is important to your brand. |

The **Not verified** result is displayed as **No evidence found** when viewing an individual claim. Both labels represent the same result.

## Brand Claims overview {#overview}

The **Overview** tab provides a summary of how AI systems represent the selected brand.

![Brand Claims Overview tab showing total claims identified, recommended next steps, top claims, sentiment distribution, and primary sources](/help/dashboards/assets/brand-claims-overview.png)

At the top of the page, you can review the number of fact-checked claims identified in the latest data.

### Recommended next steps {#recommended-next-steps}

**Recommended next steps** highlights claims and associated actions that require attention.

You can:

* **Review recommendations** for prioritized claims to understand why they matter and what actions you can take.
* **View claims** associated with offsite opportunities to investigate how external sources may be influencing your brand's representation.

### Top claims {#top-claims}

**Top claims** highlights prioritized claims about your brand. Each claim can include contextual information such as its category, sentiment and fact-check verdict, where available.

Select **Details** to investigate an individual claim.

### Sentiment distribution {#sentiment-distribution}

**Sentiment distribution** shows the breakdown of favorable, neutral, and unfavorable claims identified from AI-generated responses.

Use this information to understand the overall brand perception reflected in the analyzed responses.

### Fact-check summary {#fact-check-summary}

The **Fact-check summary** card provides a consolidated view of fact-check results for evaluated claims.

![Fact-check summary card showing the number and percentage of supported, contradicted, and not verified claims, the total evaluated and the View contradicted claims button](/help/dashboards/assets/brand-claims-fact-check-summary.png)

The card displays:

* **Supported**: The number and percentage of evaluated claims supported by retrieved evidence.
* **Contradicted**: The number and percentage of evaluated claims contradicted by retrieved evidence.
* **Not verified**: The number and percentage of evaluated claims that could not be verified.
* **Total evaluated**: The total number of evaluated claims.
* **Not checked**: The number of identified claims for which no conclusive fact check is available.

The percentages are based on evaluated claims, rather than all claims identified for your brand.

Select **View contradicted claims** to open the **Brand Claims** tab with the corresponding filter applied. This option appears when at least one claim has a **Contradicted** verdict.

Fact Checking elements appear once at least one claim for the selected brand has a fact-check result.

>[!NOTE]
>
>Fact Checking only flags claims that can be backed by evidence. The results do not represent a complete list of inaccurate claims about your brand.

### Primary sources {#primary-sources}

**Primary sources** identifies sources that are shaping AI-generated perceptions of your brand.

Use this information to understand whether AI systems rely on your own content or external sources when making claims about your brand.

## Explore Brand Claims {#explore}

Select the **Brand Claims** tab to explore the claims identified for your brand.

The **All Claims** table groups similar assertions into claim clusters matching the selected filters. This allows you to explore recurring brand perceptions without reviewing every individual assertion.

![Brand Claims tab with the All Claims table grouping similar claims into clusters, with claim, evidence, top sources, and actions columns](/help/dashboards/assets/brand-claims-all-claims.png)

For each claim, you can review:

| Field | Description |
|---|---|
| Claim | The statement or perception identified about your brand, along with applicable classifications such as category, sentiment and fact-check verdict, where available. |
| Evidence | Indicates how frequently the claim appears and whether citations are associated with it, where applicable. |
| Top sources | Identifies a source associated with the claim. |
| Actions | Select **Details** to investigate the claim further. |

Use the filters at the top of the page to explore claims matching specific criteria.

### Filter claims by fact-check result {#filter-fact-check}

Use the **Fact check: All** filter to identify claims based on their fact-check result.

![Fact check filter on the Brand Claims tab listing the All, Supported, Contradicted, Not verified, and Not checked options](/help/dashboards/assets/brand-claims-fact-check-filter.png)

Available filter options include:

* **All**
* **Supported**
* **Contradicted**
* **Not verified**
* **Not checked**

Only results that match at least one claim are displayed in the filter.

You can also select the **Contradicted claims** preset filter to quickly identify claims contradicted by retrieved evidence.

The **Fact check** filter can be combined with other filters available on the **Brand Claims** tab.

Select **Details** to investigate an individual claim and review its fact-check evidence.

## View a claim {#view-a-claim}

Select **Details** for a claim to investigate it further.

![Individual claim detail view with the Overview, Recommendations, and Responses tabs](/help/dashboards/assets/brand-claims-claim-detail.png)

The claim details view includes the following tabs:

* **Overview**
* **Recommendations**
* **Responses**

### Overview {#claim-overview}

The **Overview** tab summarizes the situation associated with the claim and provides a positioning statement describing the direction for addressing it.

You can also review **Sources shaping this answer** to understand which owned or external sources contribute to the AI-generated perception.

#### Fact check {#claim-fact-check}

The **Fact check** section displays the fact-check verdict and the evidence associated with the result.

![Claim details Overview tab showing the Fact check section with a Supported verdict and its supporting evidence](/help/dashboards/assets/brand-claims-fact-check-claim-detail.png)

The section includes:

| Field | Description |
|---|---|
| Verdict | The fact-check result and an explanation of what it means. |
| Based on | Indicates whether the result is based on your website and external sources, your website only, or external sources only. |
| Evidence | Evidence associated with the fact-check result, including its relationship to the claim, source type, source link, and quoted content or AI search summary. |

If no fact check is available for a claim, the section displays **Not fact-checked**.

#### Understand fact-check evidence {#understand-evidence}

Each evidence item identifies its relationship to the claim.

| Evidence classification | Description |
|---|---|
| Supports | The evidence supports the claim. |
| Refutes | The evidence contradicts the claim. |
| Not relevant | The evidence is not relevant to evaluating the claim. |

Evidence items also identify whether the information comes from your website or an external source and provide a link to the source page.

Evidence that contradicts the claim is displayed first. The first two evidence items are displayed by default. Select **Show more** to review additional evidence when available.

If an evidence item is labeled **AI search summary**, open the cited source to review the original content.

#### Additional fact-check information {#additional-fact-check-info}

Depending on the result, the **Fact check** section may display the following messages:

| Message | Description |
|---|---|
| Web search incomplete — more evidence may exist | The web search could not be completed, and additional relevant evidence may be available. |
| Your own content supports this claim | External sources contradict the claim, but content on your website supports it. Review both sources before determining what to correct. |
| No source page identified | The page from which a contradicted claim originated could not be identified. Where possible, Adobe Brand Visibility identifies the page the claim appears to originate from. |

#### Fact-check evidence and claim sources {#evidence-vs-sources}

Fact-check evidence is separate from the other evidence and source information available in Brand Claims.

| Information | Description |
|---|---|
| Evidence in the All Claims table | Indicates how frequently a claim appears and whether citations are associated with it. |
| Sources shaping this answer | Identifies sources contributing to AI-generated responses about your brand. |
| Fact-check evidence | Identifies retrieved information used to evaluate whether a claim is supported or contradicted. |

### Recommendations {#claim-recommendations}

The **Recommendations** tab provides recommended actions for addressing the claim.

Recommendations can include:

* **Owned actions**: Actions involving content or experiences your organization controls, such as updating messaging or strengthening website content.
* **Earned actions**: Actions involving external sources that influence your brand's representation in AI-generated responses.

Recommendations are generated based on identified brand perceptions and can include reframing owned content, addressing an existing narrative, correcting sources, amplifying favorable perceptions, or monitoring claims.

#### Recommendations based on fact-check results {#recommendations-fact-check}

For fact-checked claims, recommendations are aligned with the fact-check verdict.

| Fact-check verdict | Recommended actions |
|---|---|
| Contradicted | Correct a source contributing to the claim or reframe the messaging on your own website. |
| Not verified | Publish authoritative content on your website that clearly communicates the facts. |
| Supported | Amplify or monitor the claim. |

Review the evidence associated with the fact-check verdict before determining the appropriate action.

### Responses {#claim-responses}

The **Responses** tab displays the AI-generated responses associated with the claim.

Review these responses to understand where the claim appeared and the context in which it was made.

## Create a strategy to address a claim {#create-strategy}

When a claim requires action, select **Create this Strategy** from its recommendations.

![Recommendations tab for a claim showing owned and earned actions and the Create this Strategy button](/help/dashboards/assets/brand-claims-create-strategy.png)

The strategy is added to the **Opportunity Workspace**, where you can organize recommended actions into opportunities and manage their progress.

![Opportunity Workspace showing a strategy organized into opportunities](/help/dashboards/assets/brand-claims-opportunity-workspace.png)

For example, an unfavorable perception about pricing may result in recommendations to clarify pricing information on your website and address influential third-party content. These recommendations can be organized into opportunities within a strategy.

### Act on fact-check results {#act-on-fact-check}

Use the fact-check summary, associated evidence, and recommendations to determine which claims require attention.

1. On the **Overview** tab, review the **Fact-check summary** card.
1. Identify contradicted claims using one of the following:
   * **View contradicted claims**.
   * The **Contradicted claims** preset filter.
   * The **Fact check** filter set to **Contradicted**.
1. Select **Details** for a claim and review the evidence and associated source pages.
1. Confirm whether the evidence contradicts the claim. If a source contains inaccurate or outdated information, determine whether it requires correction.
1. Open the **Recommendations** tab to review recommended actions.
1. Create a strategy where appropriate.

You can also use the **Not verified** filter to identify important claims that could benefit from clearer, authoritative content on your website.

Always review the evidence before changing content or contacting external sources.

## Explore offsite opportunities {#offsite-opportunities}

Content outside your organization's owned properties can influence AI-generated perceptions. Brand Claims identifies cited sources associated with claims and connects them to relevant offsite opportunities, where available. Supported sources include cited pages, YouTube, Reddit, and Wikipedia.

Use these opportunities to investigate how external content influences AI-generated answers about your brand.

![Brand Claims list filtered by the With opportunities preset, showing a claim influenced by cited YouTube videos](/help/dashboards/assets/brand-claims-offsite-opportunities.png)

For example, a claim influenced by YouTube content may be associated with a **Cited YouTube Visibility & Reputation Analysis**. You can review the prioritized suggestions, supporting evidence and recommended actions associated with the opportunity.

## Fact Checking — limits and good practice {#fact-checking-limits}

Keep the following considerations in mind when reviewing and acting on fact-check results.

* **Verdicts reflect retrieved evidence.** A **Supported** verdict does not prove that a claim is true, and a **Contradicted** verdict does not prove that a claim is false.
* **Not verified does not mean false.** A claim may be accurate even when supporting evidence cannot be retrieved.
* **Results are not exhaustive.** Inaccurate claims for which evidence cannot be retrieved may not be flagged.
* **Coverage is limited.** Fact Checking evaluates claims for which Brand Claims also provides recommendations. Other claims may display **Not checked**.
* **External sources must be accessible.** Pages that require authentication, block access, or cannot be retrieved may not be evaluated. This can result in a **Not checked** result or a **Web search incomplete** message.
* **Company content must be available.** If your website content is unavailable to Adobe Brand Visibility, Fact Checking may use external sources only. Some claims may display **Not checked**.
* **Results can change.** The search for evidence is repeated when claims are refreshed. Changes to available web content may result in different fact-check verdicts.
* **Review evidence before acting.** Always review the evidence and associated source pages before changing content or contacting external sources.

>[!NOTE]
>
>Fact Checking is not a substitute for legal, regulatory or compliance review.

## Frequently asked questions {#faq}

### What is Fact Checking? {#faq-what-is}

Fact Checking is part of Brand Claims. It compares claims made by AI systems about your brand with evidence from your own content and the open web.

### Why do I not see Fact Checking for my brand? {#faq-not-visible}

Fact Checking is available to paying customers who have access to Brand Claims.

Fact Checking elements appear once at least one claim for your brand has a fact-check result.

### Does Not verified mean a claim is false? {#faq-not-verified}

No. **Not verified** means that the retrieved evidence does not confirm the claim. The claim may still be accurate.

This result can occur when your own website does not clearly state the information associated with the claim.

### Why does a claim display No evidence found while the filter displays Not verified? {#faq-no-evidence-found}

These labels represent the same result.

**Not verified** is displayed in the **Fact-check summary** and **Fact check** filter. **No evidence found** is displayed on individual claims.

### Why is a claim Not checked? {#faq-not-checked}

**Not checked** indicates that no conclusive fact check is available for the claim.

The claim may be outside the set of claims selected for fact-checking, or the check may not have been completed. The specific reason is not displayed.

### What does Contradicted mean, and what should I do? {#faq-contradicted}

**Contradicted** means that retrieved evidence refutes the claim.

Select **Details** to review the evidence and associated source pages. Use the **Recommendations** tab to review the recommended actions for addressing the claim.

### Which sources are used for Fact Checking? {#faq-sources}

Fact Checking uses content from your own website that is available to Adobe Brand Visibility and pages on the open web.

### Does a Supported verdict guarantee that a claim is accurate? {#faq-supported}

No. A **Supported** verdict reflects only the evidence retrieved for the claim.

Review the associated evidence and original sources when evaluating the claim.

### Why can fact-check results change? {#faq-results-change}

Web content changes over time, and the search for evidence is repeated when claims are refreshed.

Different evidence may result in a different fact-check verdict.

### Is Fact Checking a legal or compliance check? {#faq-legal}

No. Fact Checking helps you identify and prioritize claims for review. It does not replace legal, regulatory, or compliance review.
