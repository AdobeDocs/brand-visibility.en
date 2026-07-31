---
title: Collaboration
description: Learn how to use the collaboration dashboard to invite team members into your organization's Adobe Brand Visibility workspace.
feature: Collaboration
autotag-review: '2026-07-15T17:47:48.677Z'
TQID: 'https://experienceleague.adobe.com/2qUY7hpEbvsoaPqLM05ivRdnRunbBByn-EvEQCj6T-0'
product_v2:
  - id: d830747e-f8f3-4fce-8eff-d53b333b1639
    internal-label: LLM Optimizer
feature_v2:
  - id: d1956731-2adb-4bb7-8301-2b239254ac72
    internal-label: Administration
subfeature_v2:
  - id: c8c85d42-6f96-42af-a0bc-746c341e379a
    internal-label: Collaboration
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
---

# Collaboration

Collaboration allows you to invite team members into your organization's Adobe Brand Visibility workspace so everyone can access insights and analytics from one place. By adding colleagues, you ensure that marketing, SEO, PR, and technical teams can work together seamlessly on brand visibility improvements, share findings, and take coordinated action on opportunities.

## How to invite team members

You can invite team members by adding their e-mail into the **E-mail Address** field and clicking **Send Invitation**. If they accept, they will join your organization's Adobe Brand Visibility workspace.

![Collaboration Invite](/help/dashboards/assets/collaboration.png)

<!--## ReBAC introduction

ReBAC (Relationship-Based Access Control) governs access in LLMO by modeling every permission as a relationship between a **subject** (user), a **capability**, and a **resource** (specific brand).

This is a **capabilities-based** access model, **not a traditional role-based** one: access is decided by the specific capabilities a user holds on a resource. The named roles below (LLMO Manager, Brand User, etc.) are simply convenient bundles of those capabilities.

Capabilities are issued across two **grant-only** layers that compose **additively** - a user's effective access is the union of all their grants, so there is no deny, no precedence, and no conflicts to reconcile:

* **Org-wide access** (LLMO Manager, LLMO User) - assigned by the customer's IMS org admin in the Adobe Admin Console.
* **Brand-scoped access** (Brand Manager, Brand User) - delegated inside the **LLMO application** and stored per brand, with no IMS admin needed.

LLMO defines the following capabilities:

| Capability | What it allows |
|---|---|
| `View` | Read access to the brand and its data. |
| `Onboard` | Onboard and set up a brand. |
| `Configure` | Change brand configuration and settings. |
| `Deploy` | Publish changes to the customer's production surface. Granted explicitly, never inherited. |
| `Manage Users` | Assign the brand and its capabilities to other users. |

Every access grant carries **view** as a baseline capability - you cannot manage, configure, onboard, or deploy a resource you cannot view.

### How to start

ReBAC-based access control is currently available to **paying LLMO customers only**. Roll-out follows these steps:

1. **Assign broader permission (LLMO Manager)** to the required users in the Adobe Admin Console.
1. The LLMO Manager user logs in to the application.
1. Go to Collaboration page and add members to selected brand with desired capabilities.
1. User with "Manage Users" capability on a brand can further add members in the same brand with desired capabilities.

Detailed steps are given below for each persona.

Once every required user has been added, the **feature flag is turned ON** to enforce these permissions in the application.

>[!NOTE]
>
>ReBAC enforcement is controlled by a **feature flag**. Access can be assigned before the flag is turned on; it is only **enforced in the application once the flag is ON**. To enable ReBAC for your organization, reach out to your **Adobe account manager**.

### LLMO Manager

Org-wide access granting the full LLMO capability set (incl. `Manage Users`). Assigned at the **org level** via the Adobe Admin Console.

1. Sign in to the **Adobe Admin Console** as System admin for the org.
1. Go to **Users → Roles** tab.
1. Select the **LLMO Manager** role.
1. Add the user by email → **Save**.
1. On the user's next login, their **session token** carries org-wide `Manage Users` and related permissions.

>[!NOTE]
>
>An LLMO Manager can manage brand assignments for **any** brand in the org via the LLMO application.

![Adobe Admin Console Roles page with the LLMO Manager role highlighted](/help/dashboards/assets/rebac-llmo-manager-role.png)

### LLMO User

Org-wide read-only access (`View` across all brands). Assigned at the **org level** via the Adobe Admin Console.

1. Sign in to the **Adobe Admin Console** as System admin.
1. Go to **Users → Roles** tab.
1. Select the **LLMO User** role.
1. Add the user by email → **Save**.
1. The user gets org-wide read access to every brand; no per-brand assignment is required.

![Adobe Admin Console Roles page with the LLMO User role highlighted](/help/dashboards/assets/rebac-llmo-user-role.png)

### Brand Manager

Brand-scoped access with the full capability set on a **single brand**. Assigned inside the **LLMO application** by an LLMO Manager - no IMS admin involved.

1. Log in to LLMO as an **LLMO Manager** and open the **Collaboration** page → Members tab.
1. Select the **brand** (e.g. Express).
1. Click on **Add members**.
1. Search user to add by name or email id.
1. Select user.
1. Choose capabilities and click on **save**.

>[!NOTE]
>
>Granting **Manage Users** lets that user assign this brand to other users. Every grant includes **view** as a baseline capability.

### Brand User

Brand-scoped user with selected capabilities on a brand. Assigned by a **Brand Manager** (who holds **Manage Users** on that brand) inside the LLMO application.

1. Log in as the **Brand Manager** and open the **Collaboration** page → Members tab.
1. Select the **brand** → **Add user**.
1. Choose the capabilities to grant: `view`, `configure`, `onboard`, `deploy`.
1. **Submit**.

>[!NOTE]
>
>Only an **org-level LLMO Manager** can grant **Manage Users** (mint new managers). To change capabilities later, edit the grant (it must stay a non-empty set); to remove access, delete the grant.

### FAQs

**Do brand-scoped users need an IMS/Admin Console role?**

No. Brand Manager and Brand User access is granted entirely within the LLMO application.

**What happens if a user has both org-wide and brand-scoped access?**

Both apply - effective access is the union. Grants never conflict because no layer can deny.

**Why can't a Brand Manager create another Manager?**

`Manage Users` at the org level is an org-level grant; only an LLMO Manager (via the Admin Console) can mint new managers.

**How do I revoke a user's access to a brand?**

Delete their brand grant. This is separate from editing capabilities (which must remain a non-empty set).-->
