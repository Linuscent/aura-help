---
title: VEX and VDR Exports
description: Preview, generate, and download a release's frozen VEX and VDR report in Aura.
sidebar:
  order: 7
---
VEX (Vulnerability Exploitability eXchange) communicates decisions about
whether vulnerabilities affect a release. A vulnerability disclosure report
(VDR) presents vulnerability information for review. Saving a technical
assessment in **Risks** does not create a VEX statement or export a report.

## Choose a release

VEX and VDR reporting is available on **Pro** and **Team**, subject to release
access and workspace permissions. Authorized readers can preview a report and
download existing revisions. Only a signed-in workspace admin or owner with
the required access can generate or withdraw a revision.

In **Products**, choose the exact release and open **Compliance workspace**
from its overview. If your deployment still uses the older navigation, open
**Compliance** and choose the **Authorized release** there. Select
**Vulnerability evidence** and check the **VEX statements** for that release.

## Preview and generate a report

1. Under **Frozen vulnerability reports**, select **Review report preview**.
   Check the proposed revision, statement count, and validation messages.
   Review the statements for the intended audience. The preview is not an
   approval or a saved revision.
2. If you have permission and are ready to create the revision, select
   **Generate and publish**. This creates an internal, frozen revision. It
   does not share the report through Trust Center or send it to anyone.
3. Check the revision and status in report history. If the result is
   uncertain, use **Inspect report history and pending operation** before
   trying again. A missing confirmation does not mean generation failed.

## Download the intended revision

Open the revision in report history and choose the format you need:

- **CycloneDX VEX JSON** for tools that read structured vulnerability
  applicability statements.
- **VDR HTML** for a human-readable vulnerability report.
- **JSON manifest** to identify the artifacts in that revision.

Check the release, revision, and intended audience before sharing. A report
communicates the findings and decisions it contains; it does not certify
security or compliance. Sharing through [Trust Center](/compliance/trust-center/)
is a separate workspace owner action.

## Related articles

- [VEX Decisions](/risks/vex-decisions/)
- [Vulnerability Evidence](/compliance/vulnerability-evidence/)
- [Trust Center](/compliance/trust-center/)
