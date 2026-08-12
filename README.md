---
icon: home
order: 1000
---

![](/images/home/banner-1544x500.png)

# Dynamic ACF Repeater for Elementor

Build Elementor Loop Grids and Loop Carousels from rows stored in Secure Custom Fields (SCF) or Advanced Custom Fields Pro (ACF Pro).

The plugin turns each selected row into an Elementor loop item. You design the template; the plugin supplies the row context and dynamic data. It does not impose a card design or generate extra content inside your template.

Dynamic ACF Repeater for Elementor is an independent third-party plugin by WP Luna. It is not affiliated with or endorsed by Elementor.

**Current version: 2.4.9**

## What 2.3 through 2.4.9 add

Version 2.3 added opt-in row discovery controls. Version 2.4 added an editor-only Context Inspector that explains the active row pipeline without changing the Loop Item or frontend. Version 2.4.9 lets a mapped Repeater or Flexible Content row render only its own Relationship or Post Object selections:

- Search selected scalar row fields before pagination. **Pro**
- Sort by configured text, number, or date fields with stable missing-value behavior. **Pro**
- Filter number/date ranges and Flexible Content layouts. **Pro**
- Keep optional URL state isolated per Loop Grid or Loop Carousel. **Pro**
- Inspect the field provider, resolved object, row source, row count, and representative-row metadata inside Elementor. **Free and Pro**
- Inspect stable paths, layout mappings, Relationship counts, row-query state, filters, pagination, and refresh security. **Pro**
- Place a normal posts Loop Grid or Loop Carousel inside a mapped row and keep its Relationship/Post Object results scoped to that active row. **Pro**
- Preserve each row's selected post order and treat an empty row as intentionally empty. **Pro**
- Keep every new feature disabled by default and add no inspector markup to the canvas or frontend.

See [Row Search and Sorting](/row-search-sorting) and [Context Inspector](/context-inspector) for the new workflows. [Nested Repeaters](/nested-repeaters), [Flexible Content](/flexible-content), [Relationship Queries](/relationship-queries), and [Taxonomy Filters](/taxonomy-filters) remain fully supported.

## Free and Pro at a glance

| Capability | Free | Pro |
| --- | :---: | :---: |
| Top-level Repeater rows in a Loop Grid | ✓ | ✓ |
| Repeater text, textarea, image, and source-post title tags | ✓ | ✓ |
| Current post, queried object, and Options Page contexts | ✓ | ✓ |
| Editor-only Context Inspector summary | ✓ | ✓ |
| Multiple repeater-powered loop widgets on one page |  | ✓ |
| Loop Carousel support |  | ✓ |
| Nested Repeater row sources |  | ✓ |
| Flexible Content layout-to-template mapping |  | ✓ |
| Relationship and Post Object query sources |  | ✓ |
| Row-scoped Relationship/Post Object queries inside mapped rows |  | ✓ |
| Taxonomy filters |  | ✓ |
| Row search, sorting, number/date ranges, and layout filtering |  | ✓ |
| Expanded Context Inspector pipeline details |  | ✓ |
| Lightbox with optional previous/next navigation |  | ✓ |
| Extended dynamic tags and field types |  | ✓ |
| Repeater-aware display conditions and Form field options |  | ✓ |

The detailed, code-aligned comparison is in [Features](/features).

## Start here

1. Review [Installation and Requirements](/installation).
2. Follow the [Getting Started](/getting-started) quick start.
3. Use the [Top-level Repeater Guide](/usage-guide) for the complete basic workflow.
4. Continue with the [Pro Guide](/usage-guide-pro) for nested rows, Flexible Content, relationships, filters, lightbox, and other Pro features.

## Compatibility boundary

Dynamic ACF Repeater for Elementor integrates with Elementor Pro's existing classic **Loop Grid** and **Loop Carousel** widgets. Elementor Atomic Elements are not currently supported. See [Compatibility](/compatibility) for tested versions and packaging details.

## Get the plugin

- [Download the Free plugin from WordPress.org](https://wordpress.org/plugins/dynamic-elementor-acf-repeater/)
- [Start a 7-day Pro trial](https://checkout.freemius.com/mode/dialog/plugin/16334/plan/27245/?trial=paid)
- [Report a bug or request a feature](https://github.com/calculabs/elementor-acf-repeater/issues)

Need help with an existing setup? Start with [Troubleshooting](/troubleshooting).
