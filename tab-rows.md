---
order: 630
icon: browser
---

# Tab Rows

**Pro 2.7.0 and later · Loop Grid**

Turn a Repeater into a set of native Elementor tabs. Each row supplies a title and a panel. Editors can add a tab by adding a row in WordPress.

![A Loop Grid showing Oak, Linen and Stone as tabs with the Oak panel selected](/images/tab-rows/tabs-desktop.png)

## Build a materials guide

Create a Repeater with two Text subfields, **Material** and **Description**. Add the following rows to a page called *Material library* and save it.

| Material | Description |
| --- | --- |
| Oak | Quarter-sawn oak reveals a fine ribbon of grain. |
| Linen | Flax fibers soften with each wash. |
| Stone | Honed limestone has a soft matte surface. |

### Design one tab

1. Create an Elementor **Loop Item**. In its page settings, select your Repeater under **ACF Row Schema for Loop** and preview the Material library page.
2. Add the current Elementor **Tabs** widget. Keep one tab and remove the extra sample tabs.
3. Open the tab title’s Dynamic Tags chooser, select **ACF Repeater Text**, and choose **Material**.
4. Add a Text Editor inside the panel. Bind its content to **ACF Repeater Text → Description**. Place any other row content inside the panel as well.
5. Style the tab and save the Loop Item. The preview should show Oak and its description.

### Show all three rows

1. Add a **Loop Grid** to the destination page, select the saved Loop Item, and set one column.
2. Open **Query**, enable **Use ACF Rows**, and select the Repeater under **ACF Row Source**.
3. Set **Repeater Context → Specific Record**. Choose **Post, page or custom post**, search for *Material library*, and select the result. [See how the record picker works](/contexts#choose-a-specific-record).
4. Under **Content → Tab Rows**, enable **Treat rows as tabs**. Save and view the page.

Select Linen to see the flax description. Use the arrow keys to move between tabs, **Home** to return to Oak, and **End** to select Stone. Check the phone layout at your Tabs widget’s breakpoint.

![The same three tabs stacked on a phone with the Oak description visible](/images/tab-rows/tabs-mobile.png)

## How the group behaves

- The first matching row supplies the tab styling. The titles follow the order of the rows currently rendered by the grid.
- Set the grid’s page size high enough to show all the tabs you want together. A different page of results creates a new set of tabs.
- Use one dedicated Loop Item. Rows with multiple tabs or another widget alongside Tabs keep their separate layout.
- Each grid has its own selection. Turning off **Treat rows as tabs** restores the individual row widgets.

For a list where readers can expand questions, see [Accordion Rows](/accordion-rows). For missing titles or separate tab lists, see [Troubleshooting](/troubleshooting#tab-rows-stay-separate).
