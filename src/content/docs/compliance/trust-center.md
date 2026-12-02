---
title: Trust Center
description: Publish and manage your workspace's public security portal in Aura.
sidebar:
  order: 8
---
The **Trust Center** is Aura's public security portal and gated document access
for your workspace.

Select **Trust Center** in the left navigation to open it.

![The Trust Center showing the Publish action, navigation tabs, Branding settings, Custom domain, and Analytics.](../../../assets/screenshots/compliance/trust-center.png)

## Publish the portal

Only eligible **Pro** or **Team** workspace owners can manage and publish the
portal.

The portal starts as a draft. Select **Publish** to make it live. A public URL is
shown with **Copy** and **Open** actions; until you publish, the portal is not
live.

Publishing is a persistent workspace action. This article describes the
available settings; it does not publish the portal for you.

## Navigation tabs

The Trust Center is organised into tabs:

- **Settings** — branding, custom domain, and analytics.
- **Products**
- **Documents**
- **Content**
- **Access requests**
- **Vuln reports**

## Choose what visitors can see

In **Products**, check the product and exact release before selecting
**Publish** for that release. By default, once the portal is public, anyone can
see the vulnerability summary for a listed release. Individual vulnerability
details (CVEs) and the raw SBOM require approved access. Publishing a release
does not automatically share a [VEX or VDR report](/compliance/vex-vdr-exports/).

In **Documents**, choose a **Visibility** before you upload:

- **Public** — anyone can open the document from the published portal.
- **Gated (requires approval)** — visitors can see the listing and request
  access, but cannot open the file without approval.
- **Hidden** — the document does not appear on the visitor-facing portal.

After publishing, open the Aura-hosted address in a private window where you
are signed out. Check that the intended release and public documents are
visible, and that gated documents show **Request access**, not a public
download link. Review the portal again after changing what you share.

## Review gated access requests

Visitors select **Request access**, enter their details, and accept the
non-disclosure agreement (NDA). Review the request and NDA acceptance in
**Access requests** before choosing **Approve** or **Deny**. When approved,
the visitor receives a time-limited access link by email. Use **Revoke** to
end access before it expires.

## Branding

Under **Settings → Branding**, you can configure:

- **Company name**
- **Security contact email**
- **Primary color** (hex)
- **Logo URL**
- **Support URL**
- **Overview blurb** (Markdown)

Select **Save branding** to keep your changes.

## Custom domain

On **Team**, under **Settings → Custom domain**, you can enter a **Domain**
(for example `trust.acme.com`), save it, configure the DNS records shown, and
verify them.

Completing DNS verification does not make the root of your custom domain
serve the portal. Share the portal’s Aura-hosted address (`https://<your-aura-host>/trust/<workspace-id>`). If **Public URL**, **Copy**, or **Open** points to the custom domain after verification, use the Aura-hosted address instead.

## Analytics

The **Analytics** section shows counts for:

- Access requests
- Approvals
- Downloads
- NDA acceptances
- Vuln reports
- Revocations

## Related articles

- [Reporting](/compliance/reporting/)
- [Compliance Overview](/compliance/overview/)
- [Workspace Settings](/workspace-and-account/workspace-settings/)
- [Access and Permissions](/workspace-and-account/access-and-permissions/)
