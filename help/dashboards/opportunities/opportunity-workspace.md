---
title: Opportunity Workspace
description: Learn how to use Opportunity Workspace to plan, execute, and track AI visibility optimization initiatives, and measure outcomes with the Impact Measurement Engine.
---

# Opportunity Workspace

Opportunity Workspace is the central place for planning, executing, and tracking AI visibility optimization initiatives.

An optimization initiative is represented as a **Strategy**, which groups related opportunities together around a common optimization goal. Strategies provide a single workspace to organize work, assign ownership, monitor progress, and measure outcomes.

Opportunity Workspace supports both automated and manual optimization workflows, enabling teams to manage optimization efforts across onsite and offsite opportunities.

Use Opportunity Workspace to:

* Organize related optimization opportunities into strategies.
* Prioritize and coordinate optimization work.
* Assign ownership and track implementation progress.
* Monitor the status of optimization initiatives.
* Measure optimization outcomes using the **Impact Measurement Engine** for supported opportunity types.

## Strategies

A strategy represents a complete optimization initiative.

Each strategy contains the information needed to plan, execute, and monitor an optimization, including:

* Strategy details and objectives
* Associated opportunities
* Target URLs
* Monitored prompts
* AI platforms
* Optimization goal
* Current status
* Progress and outcomes

Strategies provide a single view of optimization progress from planning through completion.

## Using Opportunity Workspace

Opportunity Workspace supports three optimization workflows.

### Automated optimization with Impact Measurement Engine

For supported opportunity types, such as **Recover Content Visibility (RCV)**, Opportunity Workspace provides a fully automated optimization workflow.

When you deploy an RCV opportunity from the **Opportunities** page, Adobe Brand Visibility automatically creates a strategy in Opportunity Workspace. The strategy includes the optimization objective, associated URLs, monitored prompts, optimization goal, and baseline measurements.

As the optimization progresses, Opportunity Workspace automatically updates the strategy and tracks each stage of the optimization lifecycle:

* Baseline collected
* Optimization deployed
* Measuring impact
* Experiment complete

Once sufficient post-deployment data has been collected, the **Impact Measurement Engine** measures the optimization results and surfaces key outcomes directly within the strategy, including improvements to metrics such as Content Visibility and Citation Rate.

![Strategy impact summary](/help/dashboards/opportunities/assets/opportunity-workspace-impact-summary.png)

![Strategy impact detail](/help/dashboards/opportunities/assets/opportunity-workspace-impact-detail-1.png)
![Strategy impact detail](/help/dashboards/opportunities/assets/opportunity-workspace-impact-detail-2.png)

This workflow provides an end-to-end optimization experience-from recommendation through verified business impact-with minimal manual effort.

#### Impact Measurement Engine

The Impact Measurement Engine works together with Opportunity Workspace to validate the effectiveness of supported optimization initiatives.

When an optimization is deployed through an automated workflow, Adobe Brand Visibility:

1. Captures baseline performance before optimization.
1. Tracks deployment of the optimization.
1. Continuously measures performance using the same monitored prompt set.
1. Compares post-deployment results with the original baseline.
1. Reports verified improvements directly within Opportunity Workspace.

This allows teams to move beyond implementing recommendations and understand whether an optimization resulted in measurable improvements to AI visibility.

#### Frequently asked questions

**How long do optimization measurements take?**

Recover Content Visibility experiments typically complete in about two weeks. During this time, Impact Measurement Engine continuously evaluates the deployed optimization before generating the impact analysis.

**How should I select URLs for optimization?**

For meaningful results, we recommend including at least 20 URLs from the *High Impact URLs* filter in each deployment. The *High Impact URLs* filter identifies pages most likely to benefit from the optimization. For Recover Content Visibility, these are pages that AI agents struggle to read and that have sufficient agentic traffic for reliable measurement.

A larger sample size helps account for the natural variability of AI responses and produces more reliable results. For Trial customers, we recommend deploying the maximum 50 URLs in a single deployment when possible.

**Do I have to use the High Impact URLs filter to deploy optimizations?**

No. You can optimize any pages. However, deployments that include *High Impact URLs* are more likely to qualify for impact measurement and produce meaningful results.

**How does Impact Measurement Engine measure optimization impact?**

When you deploy a supported opportunity like Recover Content Visibility, Impact Measurement Engine automatically generates a dedicated set of measurement prompts tailored to the selected URLs. These prompts measure the current performance of the pages before they are optimized, and are then rerun throughout the post-optimization period to quantify changes in AI responses.

**Where can I view the measurement prompts? Do these count towards my Prompt quota?**

Measurement prompts used for the experiment are available in the corresponding Strategy within Opportunity Workspace. These prompts are created specifically for the experiment and remain active only during the measurement period.

To ensure an unbiased assessment, they are kept separate from your Prompt Library, do not count towards your Prompt quota, and automatically retire when the measurement period ends. This ensures your ongoing Brand Presence metrics remain unaffected by the experiments.

**What kind of insights does Impact Measurement Engine provide?**

For Recover Content Visibility deployments, Impact Measurement Engine primarily reports changes in Citation Rate and Content Visibility, along with additional insights such as top-performing URLs, newly cited URLs, and prompts that showed improved performance. These insights are available in the corresponding Strategy created in Opportunity Workspace.

**Does the impact analysis provide insights on every URL in the deployment?**

No. Every selected page is optimized, but Impact Measurement Engine can only measure pages with sufficient data to produce reliable results. The analysis uses a representative subset of your deployed URLs to reflect the overall optimization impact.

**Could seasonality affect the analysis results?**

No. Impact Measurement Engine evaluates a fixed set of measurement prompts before and after deployment, ensuring an apples-to-apples comparison. While seasonality may influence metrics such as website traffic or page popularity, it does not affect Citation Rate or Content Visibility improvements reported by the impact analysis.

**Why don't I see an impact analysis for my deployment?**

Impact analysis is generated only for eligible deployments. To qualify, a deployment should:

* Include at least 20 URLs from the *High Impact URLs* filter
* Be for a supported opportunity, such as Recover Content Visibility.

If these criteria aren't met, your pages are still optimized but an impact analysis may not be generated.

**Can I edit my pages during the measurement period?**

We recommend avoiding additional content changes to the pages included in the deployment during the measurement period. Keeping these pages unchanged helps ensure any measured improvement can be confidently attributed to the deployed optimization.

### Create and manage strategies manually

Opportunity Workspace can also be used to organize optimization initiatives that are not automatically managed by Adobe Brand Visibility.

Create a strategy, define an optimization goal, add one or more opportunities, and use the workspace to coordinate implementation across your team.

This workflow enables you to:

* Group related opportunities into a single initiative.
* Assign work to team members.
* Track implementation progress.
* Monitor the overall status of a strategy.

While implementation progress can be tracked within Opportunity Workspace, optimization results must be evaluated manually.

### Manage offsite optimization initiatives

Opportunity Workspace can also be used to coordinate offsite optimization efforts, such as **Brand Claims** and **Earned Content** opportunities.

Create a strategy around a specific claim or recommendation and use Opportunity Workspace to organize work, assign ownership, and monitor completion across teams.

Because these optimizations occur outside your owned digital properties, Adobe Brand Visibility does not automatically measure optimization outcomes. Opportunity Workspace provides a centralized place to coordinate execution and manually track progress.
