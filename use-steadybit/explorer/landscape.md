---
title: Explorer landscape
navTitle: Landscape
---

# Landscape

The Landscape informs your chaos engineering journey by letting you analyze the discovered infrastructure components in more detail. You can navigate through potential targets to, for example, look for new experiments to approach a team with, or check whether other components may be affected by a reliability issue you have found.

## Drill-down targets

When using the Landscape, you have the following capabilities at hand to better understand discovered targets:

* **Environment** to define the maximum set of targets you would like to explore
* **Filter targets via query** to include targets you are interested in and exclude all targets that do not match
* **Group by** to group targets by an attribute value and bring them next to each other. You can nest subgroups as deeply as you like.
* **Size by** to size targets according to how many distinct values one of their attributes has
* **Color by** to highlight and differentiate attribute values

The first two are shared with the [Targets table](targets.md) and [Advice](advice.md): set them here and those tabs show the same set of targets. The last three change how the map is drawn, so they appear on this tab only.

![Explorer Landscape to analyze your system](../../.gitbook/assets/landscape-explorer-view.png)

For every target or group of targets, you can view the discovered target types and attributes.

![Landscape to show targets grouped by type and target's attributes](../../.gitbook/assets/explorer-landscape-details.png)

### Attribute configuration

When you use **Group by** with an attribute, you can additionally configure:

![Explorer Landscape Attribute Configuration](../../.gitbook/assets/explorer-landscape-attribute-configuration.png)

* **Show "unknown" group** controls whether a target that doesn't have a value for the chosen attribute (e.g., `k8s.deployment`) is added to the `unknown` group. If deactivated, the target will be hidden. Otherwise, you see an additional `unknown` group. Deactivating it can empty the map entirely, when no target has a value for the attribute you are grouping by — the Landscape says so and offers to show the group again.
* **Assign unmapped values to "unknown"** controls whether a target's attribute value that isn't assigned to a bucket (see below) is added to that same "unknown" group, or kept as its own group.
* **Buckets** allow you to group multiple target attribute values into one. For instance, grouping deployments named `hot-deals`, `fashion-bestseller`, and `toys-bestseller` into the bucket `products` shows them in the grouping as if all three deployments were named `products`.

Buckets are also available in the attribute configuration of **Color by**.

## Advice

Once you activate **Show advice** in the sidebar, the targets are colored depending on the worst advice state (see [Advice lifecycle](advice.md#advice-lifecycle)). You can see more details for each target by opening up the target sidebar or target details.

![Explorer Landscape showing you targets and advice](../../.gitbook/assets/advice-explorer-landscape.png)

Learn more about [advice](advice.md) in the corresponding section.

## Create experiments

Once you have identified a relevant group of targets for an experiment, you can click on that group and choose to use the target selection for an experiment. The Landscape provides the exact query so that you can copy it into an experiment design.

![Creating an experiment from the Landscape](../../.gitbook/assets/landscape-explorer-create-experiment.png)

## Saved views

A [saved view](README.md#saved-views) belongs to the whole Explorer and opens on the tab it was saved from. What the Landscape adds to it is the grouping, sizing, and coloring described above, so a view saved here reopens the map exactly as you left it.
