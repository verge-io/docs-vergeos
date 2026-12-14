---
title: "Work with tables"
description: "Sort, filter, page, and resize the tables used throughout VSM, including Alerts, Tasks, Systems, and Inventory."
semantic_keywords:
  - "VSM sort filter tables"
  - "VSM table paging resize columns"
  - "VSM Alerts Tasks Inventory tables"
use_cases:
  - sort_table_rows
  - filter_table_rows
  - page_through_results
  - resize_table_columns
tags:
  - vsm
  - tables
  - sorting
  - filtering
  - paging
  - user-interface
categories:
  - VSM
  - Platform Overview
---

# Work with tables

Operational tables, including Alerts, Tasks, Actions, Audit, Systems, Inventory, and the tables in Settings, share the same controls. A table shows only the controls that apply to its data.

**Applies to:** Both

- **Sort:** Select a column header to sort ascending, select it again for descending, and select it a third time to return to the default order. Where a sort list appears above the table, it offers the same choices.
- **Filter:** On tables that show a complete or explicitly labeled set of rows, type in **Filter rows** and press Enter, or select a column's filter icon, enter a value, and select **Apply** or press Enter. A text filter applies only when you submit it. Press Escape to close a column filter without applying it. **Reset filters and sort** clears that table's controls. The row count shows how many returned rows match.
- **Page:** Large server-backed lists, such as Alerts, Tasks, Actions, Audit, Systems, and Inventory, load 50 rows at a time. Use **Previous** and **Next**; where shown, **Reset page** returns to the first page. Changing the sort or a filter also returns to the first page. Sorting these lists orders the complete matching result, not only the loaded page.
- **Fit the window:** Until you change a column width, a table fills the width of the window and adjusts when the window or a side panel changes size. Columns with longer values get more room. When the window is too narrow for every header on one line, headers wrap between words before the table scrolls sideways.
- **Resize:** Drag the divider on a column's right edge. Only that column changes width; columns to its right move over, and spare space stays empty at the end of the table. From then on, the table keeps your widths instead of fitting the window. While you drag, a guide line and the new width (for example, *Target 412 px*) appear. Double-click a divider to fit the widest visible value, header included. To use the keyboard, focus the divider: Left and Right arrows change the width by 8 px (Shift: 40 px), Enter fits the column to its content, and Home sets the minimum. A column can't be narrower than the longest word in its header. Resizing never sorts the column or opens a row.
- **Width options:** Select **Columns** above the right end of the table, or right-click a column header, to **Fit all columns to content** or **Fit table to window**. **Fit table to window** discards your widths and returns the table to fitting the window. A header's right-click menu can also fit or reset that column alone.

Cells stay on one line. Long values end in an ellipsis; hover over the cell to see the full value. When the table is wider than the window, it scrolls sideways and the first column stays in place. A shadow at the edge shows that more columns are off-screen.

Sort and filter choices are part of the page URL, so they survive a refresh and Back/Forward navigation and are included in a copied link. Column widths you set are stored in your current browser. On pages that offer **Save view**, a saved view also keeps the column widths you set, so opening it applies them on any browser. A view saved while the table fits the window keeps fitting the window.

Some tables show a subset, such as the top-ranked workloads or the latest returned delivery attempts. The label next to the row count names that subset. Sorting and filtering reorder or narrow those rows only and do not create a new fleet-wide ranking.
