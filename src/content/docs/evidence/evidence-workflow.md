---
title: Evidence Workflow
description: Learn the basic workflow for collecting and reviewing cybersecurity evidence in Aura.
sidebar:
  order: 2
---
The evidence workflow helps teams organize information needed for
security reviews.

A typical workflow includes:

```mermaid
flowchart LR
    subgraph gather["Gather"]
        direction TB
        A[Requirement] --> B[Evidence collection]
    end
    subgraph decide["Review and decide"]
        direction TB
        C[Review] --> D[Internal decision]
    end

    gather --> decide
```

## Working With Evidence

Teams can use evidence workflows to:

-   Gather relevant security information
-   Review available supporting data
-   Record internal decisions

## Find the release workspace in the upcoming navigation

The upcoming dashboard navigation may not yet be available in your deployment.
Open **Products → choose a product release → release overview → Compliance workspace**,
then select the **Evidence** tab. Evidence will no longer be a standalone sidebar
item. Check the selected product and release before capturing or reviewing records.

Release Compliance workflows depend on plan and permissions, with Pro and Team
access by default. Free users will see the existing **Evidence on Pro** explanation
with links to **Risks** and **Reporting**, rather than the release evidence workflow.
**Reporting** stays in primary navigation for confidential CRA case evidence; it
is separate from the release workspace described below.

## Capture a saved vulnerability assessment

Evidence workflows require Pro or Team and the applicable workspace and product
permissions. Technical vulnerability assessments remain available on all plans.

1. On **Risks**, select the exact affected component, record its assessment and
   confirm that **Save** succeeded.
2. Choose **Review evidence** to open **Compliance → Evidence** with that finding
   selected. Check the product and release before continuing.
3. Choose **Preview saved assessment for Evidence**. Review the component,
   advisory, state, justification, response, details and suppression shown.
   Unsaved drafts are not included.
4. Select the confirmation that you reviewed the saved assessment, then choose
   **Capture assessment as Evidence**.

Aura rechecks the saved assessment during capture. If it has changed, obtain and
review a new preview. If capture is unconfirmed, inspect the Evidence list before
trying again: a record may already exist. Each explicit capture creates a separate
historical record.

## Review the historical snapshot

The Evidence record retains the assessment at capture time. Editing the current
assessment does not update it, and the captured snapshot has no edit or delete
action. Its **Inspect current finding** link opens the current assessment, which
may have changed or become unavailable.

The displayed name and time describe who captured the snapshot and when, not who
originally made the assessment or when that decision was made. Older records may
show that the capture-time name was not recorded. A content hash identifies the
captured assessment content; it is not a security certification.

## Review linked requirements for a release

1. Check the selected product and release in the **Compliance workspace**.
2. Open **Evidence** and review the available records. If you can manage
   evidence, select **Review linked requirements** to open **Requirements**
   for the same release. You can also open **Requirements** directly.
3. Check the recorded applicability, each requirement's evidence state, and
   the number of linked records. For example, a current SBOM may support one
   requirement while a separate review sign-off is still missing. If the
   records cannot be read or the source is unavailable, verify access and
   availability before treating that as missing evidence.
4. Note the gaps to follow up on. When recording an internal decision, cite
   the specific records you reviewed rather than assuming the evidence list
   is attached automatically.

## Support an internal release decision

1. Open **Compliance → Overview** for the same release.
2. Enter the internal decision's status, scope and basis.
3. Explicitly select the relevant records under **Supporting Evidence (optional)**.
   Use **Refresh available Evidence** if a newly captured record is missing.
4. Choose **Record internal decision** when your review is complete. This action
   requires internal-release-decision approval permission.

Decision history retains the selected Evidence citations and captured assessment
contents. Later changes to the current finding or Evidence metadata do not rewrite
those historical citations. Evidence is not selected automatically, and capturing
it does not itself approve a release, publish a VEX document or disclose it to a
Reporting case.

## Important Note

Evidence availability does not automatically represent compliance
certification or legal approval.

Teams remain responsible for evaluating requirements and making
appropriate decisions.

## Related articles

- [Evidence Overview](/evidence/overview/)
- [Evidence Review](/evidence/evidence-review/)
- [Compliance Overview](/compliance/overview/)
