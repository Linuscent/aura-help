---
title: SBOM Ingestion
description: Learn how automated SBOM ingestion feeds product release analysis in Aura.
sidebar:
  order: 1
---
SBOM ingestion sends a Software Bill of Materials to an existing Aura product
and creates a release for analysis. On **Advanced → SBOM ingestion** in Aura,
**Repository setup** connects a repository for automated SBOM workflows,
**Manual workflows** offers ready-to-use CI snippets, and **Upload API
reference** documents direct API uploads; you can also upload a CycloneDX file
manually inside a product.

## Workflow

The general workflow is:

```mermaid
flowchart LR
    subgraph ingest["Ingest"]
        direction TB
        A[SBOM file] --> B[Ingestion]
    end
    subgraph process["Process"]
        direction TB
        C[Release creation] --> D[Component analysis]
    end

    ingest --> process
```

## Repository setup

**Repository setup** generates an SBOM in your own CI and proposes the
configuration in a pull or merge request. Aura never builds your source or
merges the change. In **Repository setup**, **Connect a provider**, then
**Configure a workflow**, then **Review and authorize**.

Connections are private to your Aura account and workspace:

- **GitHub** requires repository administrator access.
- **GitLab.com** requires Maintainer access and the OAuth API scope to create
  files, merge requests, and protected CI variables.

If a provider shows **Unavailable**, ask your Aura administrator to configure
the GitHub App or GitLab.com OAuth and repository encryption on the Aura server.
Availability depends on that server’s configuration.

**Disconnect** only stops Aura from accessing the provider. To stop ingestion,
revoke the setup key in **Account → API keys**, or remove its CI secret and
workflow.

## Upload API reference

The API reference documents the direct upload endpoint and does not require
repository setup:

- **Endpoint:** `POST /api/sbom/upload`
- **Authentication:** `Authorization: Bearer <AURA_API_TOKEN>`
- **Required body fields:**
  - `projectId` — the Aura project ID;
  - `sbomContent` — the CycloneDX JSON/XML or SPDX 2.3 JSON file contents as a
    string.

SPDX JSON is converted for analysis; some relationship and custom-license detail
may be absent.

## Manual workflows

**Manual workflows** lists **GitHub Actions**, **GitLab CI**, **Bitbucket
Pipelines**, and **Jenkins**; they do not require repository setup.

The **GitHub Actions** section provides a reference workflow for GitHub
pipelines that uploads an SBOM to Aura on push to `main`:

```yaml
name: Upload SBOM to Aura

on:
  workflow_dispatch:
  push:
    branches: [main]

jobs:
  upload-sbom:
    runs-on: ubuntu-latest
    env:
      AURA_API_TOKEN: ${{ secrets.AURA_API_TOKEN }}
      AURA_BASE_URL: https://<AURA_HOST>
      AURA_PROJECT_ID: <AURA_PROJECT_ID>
      SBOM_FILE_PATH: sbom.cdx.json
    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Build upload payload
        id: payload
        run: |
          sbomContent=$(jq -Rs . < "$SBOM_FILE_PATH")
          payload=$(jq -n --arg projectId "$AURA_PROJECT_ID" --argjson sbomContent "$sbomContent" '{ projectId: $projectId, sbomContent: $sbomContent }')
          echo "payload=$payload" >> "$GITHUB_OUTPUT"

      - name: Upload SBOM to Aura
        run: |
          curl --fail --show-error --silent -X POST "$AURA_BASE_URL/api/sbom/upload" -H "Authorization: Bearer $AURA_API_TOKEN" -H "Content-Type: application/json" --data "$PAYLOAD"
        env:
          PAYLOAD: ${{ steps.payload.outputs.payload }}
```

Replace `<AURA_HOST>`, `<AURA_PROJECT_ID>`, and the SBOM file path with your own
values, and store the API token as a GitHub secret.

## Supported Data

SBOM ingestion can provide information about:

-   Components
-   Versions
-   Dependencies
-   Software relationships

## Important Note

An accepted upload creates the basis for analysis; it does not mean processing
has finished. Each accepted upload creates a distinct release, even when the
content or declared version is unchanged. If you lose the upload response or a
CI job times out, inspect the product's releases before trying again. The
generated workflows do not automatically retry uploads.

## Review and authorize

When your Aura administrator has configured a provider, workspace owners and
admins can connect GitHub.com or GitLab.com under **SBOM ingestion**. Select an
existing product and lockfile, preview the proposed files, then explicitly
authorize creating a workspace API key, installing a CI secret and opening a
pull or merge request. Aura does not merge it automatically.

Previews expire after **15 minutes**. If the repository or generated workflow
configuration changes, select **Preview file changes** again and review the new
files before authorizing setup. Previewing does not create an API key or write
to the provider.

Generation runs in your CI environment using sbomify; a sbomify account is not
required. Newly generated workflows use these triggers:

- **GitHub:** The workflow runs automatically on every push to the default
  branch detected during setup, even if it is unprotected. Tag pushes do not
  trigger it automatically. Manual runs skip unprotected branches and tags.
- **GitLab:** The job runs automatically on protected tag pushes. You can start
  a manual run from the web UI on a protected branch or tag.

Older installed workflows keep their configured triggers. A repository
connection does not change the release-per-upload behavior.

:::caution[Review the credential trust boundary]
The generated credential is a personal, full-role workspace API key, not an
upload-only key. Every GitHub repository writer can access its repository
secret through another workflow, even before Aura's pull request is merged.
GitLab setup uses a protected CI variable and requires trusting maintainers and
actors able to run protected-ref pipelines. Read the provider guide before
authorizing setup.
:::

Connections are private to your Aura account in the workspace. **Disconnect**
does not revoke the upload key or remove the provider workflow/secret. To stop
uploads, revoke the specific key through **Account → API keys**. Keys also stop
working on expiry or loss of the owner's required workspace access.

Automatic setup allows one setup per repository in each workspace, including a setup
that needs inspection. It does not currently create multiple product mappings
for the same repository. Ask your administrator to reconcile an existing setup
instead of trying to create a duplicate.

Aura accepts CycloneDX JSON/XML and SPDX 2.3 JSON. SPDX is converted for analysis; dependency relationships are not reconstructed, and some source details may be absent. Prefer CycloneDX when a complete dependency graph is important. An accepted upload creates a release but does not mean analysis is complete.

## Related articles

- [GitHub Actions Integration](/integrations/github-actions/)
- [GitLab CI Integration](/integrations/gitlab-ci/)
- [API Ingestion](/integrations/api-ingestion/)
- [Upload an SBOM](/sbom/upload-sbom/)
