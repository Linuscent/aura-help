---
title: Dependency Graph
description: Explore dependency relationships between software components in Aura.
sidebar:
  order: 3
---
The **Dependency graph** page provides a visual view of relationships
between software components. Open it from **Advanced → Dependency graph** in
the sidebar, or select **Dependency graph** in the release bar at the top of the
**Components** or **Risks** view.

Links show declared dependencies between components; they are not evidence of
risk propagation.

## Graph explorer

The **Graph explorer** canvas sits beside a keyboard-accessible **Loaded
nodes** panel on wide screens; on narrower layouts the panel stacks below the
canvas, where **Jump to loaded nodes** moves focus to it.

- **3D** is the default view; **2D** shows the same loaded nodes and links as a
  flat view. Switching views does not load more nodes or clear the search.
- **Fit graph**, zoom, and **Reset view** adjust the camera on loaded content.
- **Search loaded nodes** filters by name, version, package URL, or ID among
  loaded nodes only, not the full release inventory.
- **Focus** frames a node.
- **Details** opens the component details modal.
- **Expand neighbors** loads connected direct dependencies.

### Graphics requirements

Both **3D** and **2D** require WebGL. If graphics can't start or keep running,
**Interactive graph unavailable** appears; search and **Details** still work,
**Focus** is unavailable, and **Try again** retries graphics only without
reloading the graph.

## Availability

Dependency information depends on the uploaded SBOM data.

If no dependency relationships are available, the **Graph explorer** shows **No
dependencies found for this product yet** with a **Manage product and upload
SBOM** action.

## Related articles

- [Components](/inventory/components/)
- [Inventory Overview](/inventory/overview/)
- [Understanding Findings](/risks/understanding-findings/)
