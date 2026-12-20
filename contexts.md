---
order: 560
icon: people
---

# Repeater Contexts

The Repeater context identifies the SCF/ACF object that owns the selected row source. It is separate from the Loop Item template and from Elementor's visual preview source.

Find **Repeater Context** in the Loop Grid or Loop Carousel **Query** panel after enabling the ACF row source.

## Available contexts

| Setting | Edition | Resolves to |
| --- | --- | --- |
| Automatic | Free and Pro | Queried term or author, Elementor preview post, current post, or the normal queried object |
| Current Post | Free and Pro | `get_the_ID()` |
| Queried Object | Free and Pro | The current queried post, author, or taxonomy term |
| ACF Options Page | Free and Pro | The SCF/ACF `options` object |
| Current User | Pro | The logged-in user as `user_ID` |
| Specific Record | Pro | One saved post, page, user, term or Options page, chosen by name or manual ID |

## Automatic resolution

Automatic is the safe default. It resolves in this order:

1. A queried taxonomy term or author.
2. Elementor's current preview post.
3. The current WordPress post.
4. Another compatible queried object, when available.

When Automatic resolves a normal source object but the selected Repeater has no rows, the row provider preserves the plugin's historical **Options Page fallback**. Choosing a context explicitly does not silently switch to Options.

## Choose a specific record

For example, a product page can reuse a Repeater stored on a separate Material library page. In Pro 2.7.0 or later, open the destination Loop Grid or Loop Carousel.

1. Under **Query**, enable **Use ACF Rows** and choose the Repeater.
2. Set **Repeater Context** to **Specific Record**.
3. Choose a **Record Type**. For the library, choose **Post, page or custom post**, type part of the page title and select the matching page. For a term, first choose the taxonomy, such as Category. For a fixed profile, choose User. The Options page needs no search.
4. Open **Content → Troubleshooting** and enable [Context Inspector](/context-inspector). Confirm the record name and row count. Turn off the inspector, save and reopen the page.

![The Elementor Query panel showing Specific Record and a selected Material library page](/images/tab-rows/picker.png)

The picker uses public, published posts without a password. A cleared selection or a record that becomes unavailable produces an empty result. Select a replacement to restore the rows. The widget keeps its own source when you change the Loop Item’s preview page.

Try this with the [materials tabs example](/tab-rows).

## Explicit object IDs

Existing explicit IDs continue to work. To enter one yourself, choose **Specific Record → Enter an ID manually** and fill in **Explicit ACF Object ID**.

| Object | Example |
| --- | --- |
| Post | `123` |
| User | `user_12` |
| Taxonomy term | `category_34` or `product_cat_34` |
| Options Page | `options` |

The taxonomy prefix must be the actual taxonomy slug. The object must exist or the context remains unresolved.

## Common uses

### Theme Builder single template

Use **Automatic** or **Current Post**. Set Elementor's preview source to a populated post so the editor can display rows.

### Taxonomy archive

Store the Repeater on the taxonomy term and use **Automatic** or **Queried Object**. The plugin passes `taxonomy_termID` to SCF/ACF.

### Author archive or user profile

Use **Queried Object** on an author archive, **Current User** for the logged-in account, or an explicit `user_#` value for a fixed profile.

### Global site content

Use **ACF Options Page** when rows live in global SCF/ACF options rather than on a post.

## Context and aggregate queries

With **Automatic** selected, leave **Query Current Post Only** enabled to read one resolved source. Disable it to collect rows from Elementor’s source-post query. **Specific Record** always reads the selected source.

Check both settings when a grid shows more rows than expected.
