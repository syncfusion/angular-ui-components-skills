# Accessibility in Angular Grid

## Table of Contents
- [When to Use This Skill](#when-to-use-this-skill)
- [Overview](#overview)
- [Compliance Criteria](#compliance-criteria)
- [WAI-ARIA Attributes](#wai-aria-attributes)
- [Known Accessibility Checker Issues](#known-accessibility-checker-issues)
- [Keyboard Interaction](#keyboard-interaction)
- [Prevent Default Key Actions](#prevent-default-key-actions)
- [Custom Shortcut Keys](#custom-shortcut-keys)
- [Ensuring Accessibility](#ensuring-accessibility)

## When to Use This Skill

Use this skill when you need to:
- **Look up keyboard shortcuts** for paging, focus, selection, grouping, editing, filtering, sorting and clipboard
- **Check ARIA roles and attributes** the grid renders
- **Block a default key action** with the `keyPressed` event
- **Add custom shortcuts** such as Ctrl + S to save
- **Explain accessibility checker warnings** for the grid
- **Run accessibility tests** against the grid

## Overview

The Angular Data Grid follows the Americans with Disabilities Act (ADA), Section 508, WCAG 2.2 and WAI-ARIA roles. It follows the WAI-ARIA grid pattern and supports keyboard-only navigation. Syncfusion tests it with the accessibility-checker and axe-core tools during automated testing.

Compliance does not replace testing of your own application. Custom templates, colors and shortcuts you add are your responsibility.

## Compliance Criteria

The documentation lists these criteria in a table, each marked as fully met, partly met or not met:

- WCAG 2.2 support
- Section 508 support
- Screen reader support
- Right-to-left support
- Color contrast
- Mobile device support
- Keyboard navigation support
- Accessibility checker validation
- Axe-core accessibility validation

The marks in that table are icons and were not preserved in the text source. Check the live page for the per-criterion status before stating a result. The page does not claim every criterion is met for every feature: some features only partly meet some criteria (see the known issues below, including a color-contrast warning for the toolbar search item).

## WAI-ARIA Attributes

| Attribute / role | Purpose |
|---|---|
| `role=grid` | Identifies the grid container |
| `role=row` | A row containing grid cells |
| `role=rowgroup` | A logical group of rows |
| `role=columnheader` | A header cell describing a column |
| `role=gridcell` | An individual cell |
| `role=button` | Button elements inside the grid |
| `role=search` | The toolbar search region |
| `role=presentation` | Layout-only elements that assistive technology ignores |
| `role=navigation` | The pager navigation region |
| `aria-colindex` | Column index relative to total columns |
| `aria-rowindex` | Row index relative to total rows |
| `aria-rowspan` | Number of rows a cell spans |
| `aria-colspan` | Number of columns a cell spans |
| `aria-rowcount` | Total number of rows |
| `aria-colcount` | Total number of columns |
| `aria-selected` | Selection state of a row or cell |
| `aria-expanded` | Expanded or collapsed state in hierarchical grids |
| `aria-sort` | Ascending or descending sort order |
| `aria-busy` | The element is being updated |
| `aria-owns` | Relationship between parent and child elements |
| `aria-hidden` | Hides elements from assistive technology |
| `aria-labelledby` | Accessible name for items such as filter dialog items |
| `aria-describedby` | Help text for focused header cells |

The grid renders these itself. You do not add them. The grid uses a two-table structure (header table and content table), with roles and ARIA attributes on the parent and all child elements. This structure triggers some checker warnings, but the warnings do not affect how screen readers read the grid content.

## Known Accessibility Checker Issues

- `aria-required-children`: appears for a grid with no features (it contains a textarea and grid content) and when the toolbar or grouping is enabled.
- `color-contrast`: appears when the toolbar search item is enabled.
- An explicit ARIA `role` is not valid for `<tr>`, `<th>` or `<td>` within an ARIA role `grid` per the ARIA in HTML specification.
- An element with role `button` contains descendants with role `rowgroup`, which browsers ignore.
- Content is not within a landmark element.
- Multiple elements with the `search` role do not have unique labels.
- Text contrast of 4.10 with its background is below the WCAG AA minimum for 13px text at weight 400.
- An interactive component with ARIA role `grid` has no programmatically associated name.
- An element with role `rowgroup` is not contained in or owned by an element with role `grid`, `table` or `treegrid`.

## Keyboard Interaction

Some behavior depends on which features are enabled.

### Pager

| Windows | Mac | Action |
|---|---|---|
| Tab | Tab | Focus the next pager item |
| Shift + Tab | Shift + Tab | Focus the previous pager item |
| Enter / Space | Enter / Space | Select the focused page |
| PageUp / Left Arrow | Left Arrow | Previous page |
| PageDown / Right Arrow | Right Arrow | Next page |
| Home / Ctrl + Alt + PageUp | Fn + Left Arrow | First page |
| End / Ctrl + Alt + PageDown | Fn + Right Arrow | Last page |

### Focus

| Windows | Mac | Action |
|---|---|---|
| Home | Fn + Left Arrow | Focus the first cell in the current row |
| End | Fn + Right Arrow | Focus the last cell in the current row |
| Ctrl + Home | Command + Fn + Left Arrow | Focus the first cell of the first row |
| Ctrl + End | Command + Fn + Right Arrow | Focus the last cell of the last row |
| Up / Down / Left / Right Arrow | Same | Move cell focus one cell in that direction |
| Alt + J | Alt + J | Focus the entire grid |
| Alt + W | Alt + W | Focus the grid content element |

### Selection

| Windows | Mac | Action |
|---|---|---|
| Up / Down Arrow | Same | Move selection up or down one row or cell |
| Right / Left Arrow | Same | Move selection one cell right or left |
| Shift + Up / Down / Right / Left Arrow | Same | Extend the selection in that direction |
| Enter | Enter | Move selection down one row or cell |
| Shift + Enter | Shift + Enter | Move selection up one row or cell |
| Esc | Esc | Clear all selections |
| Ctrl + A | Ctrl + A | Select all rows or cells on the current page |

### Grouping

| Windows | Mac | Action |
|---|---|---|
| Ctrl + Up Arrow | Command + Up Arrow | Collapse all visible groups |
| Ctrl + Down Arrow | Command + Down Arrow | Expand all visible groups |
| Ctrl + Space | Ctrl + Space | Group by the focused header column |
| Enter | Enter | Expand or collapse the current group, detail row or child grid when the active cell controls it |

### Print and clipboard

| Windows | Mac | Action |
|---|---|---|
| Ctrl + P | Command + P | Print the grid |
| Ctrl + C | Command + C | Copy selected rows or cells |
| Ctrl + Shift + H | Ctrl + Shift + H | Copy selected rows or cells with the header |

### Editing

| Windows | Mac | Action |
|---|---|---|
| F2 | F2 | Start editing the selected row (Normal or Dialog mode) or cell (Batch mode) |
| Enter | Enter | Save the form (Normal or Dialog); in Batch mode, save the cell and edit the next row's cell |
| Insert | Ctrl + Command + Enter | Open a new add form, based on `newRowPosition` |
| Delete | Delete | Remove the selected record |
| Tab | Tab | Move to the next editable cell; in Batch mode, save the cell and edit the next |
| Shift + Tab | Shift + Tab | Move to the previous editable cell; in Batch mode, save and edit the previous |
| Shift + Enter | Shift + Enter | In Batch mode, save the cell and edit the previous row's cell |

### Filtering and column menu

| Windows | Mac | Action |
|---|---|---|
| Alt + Down Arrow | Alt + Down Arrow | Open the filter menu (Excel, menu, checkbox) when a header is focused |
| Alt + Down Arrow | Alt + Down Arrow | Open the column menu when a header is focused |

### Reordering and sorting

| Windows | Mac | Action |
|---|---|---|
| Ctrl + Left / Right Arrow | Command + Left / Right Arrow | Move the selected header column left or right |
| Enter | Enter | Sort the focused column (ascending, descending, none) |
| Ctrl + Enter | Command + Enter | Add the focused column to multi-sorting |
| Shift + Enter | Shift + Enter | Remove sorting from the focused column |

### Mac note

On a Mac, the Command and Control keys can be swapped. If you swap them, use Command where the table says Control and Control where it says Command. For example, after the swap, group with Command + Space and expand groups with Ctrl + Down Arrow.

## Prevent Default Key Actions

Handle the `keyPressed` event and set `args.cancel = true` to stop the grid's default action for that key. The event runs on every key press.

```typescript
import { Component, OnInit } from '@angular/core';
import { FilterService, GridModule, KeyboardEventArgs, PageService, SortService } from '@syncfusion/ej2-angular-grids';
import { data } from './datasource';

@Component({
  imports: [GridModule],
  providers: [PageService, SortService, FilterService],
  standalone: true,
  selector: 'app-root',
  template: `
    <ejs-grid [dataSource]="data" (keyPressed)="keyPressed($event)">
      <e-columns>
        <e-column field="OrderID" headerText="Order ID" textAlign="Right" width="120"></e-column>
        <e-column field="CustomerID" headerText="Customer ID" width="150"></e-column>
        <e-column field="ShipCity" headerText="Ship City" width="150"></e-column>
        <e-column field="ShipName" headerText="Ship Name" width="150"></e-column>
      </e-columns>
    </ejs-grid>`
})
export class AppComponent implements OnInit {
  public data?: object[];

  ngOnInit(): void {
    this.data = data;
  }

  keyPressed(args: KeyboardEventArgs): void {
    if (args.keyCode === 13) {
      // Prevent the default Enter key action.
      args.cancel = true;
    }
  }
}
```

## Custom Shortcut Keys

The same `keyPressed` event supports custom shortcuts. The example defines:

- N adds a record.
- Ctrl + S saves with `endEdit`.
- Ctrl + D deletes a record.
- Ctrl + A selects all rows.
- Ctrl + G groups by `CustomerID`.

It also cancels the default actions of Ctrl + Space, Insert, F2, Delete and Enter. Call `preventDefault()` to stop the browser's own action (for example the browser save dialog on Ctrl + S) and set `cancel` to stop the grid's action.

```typescript
import { Component, OnInit, ViewChild } from '@angular/core';
import { FormsModule } from '@angular/forms';
import {
  EditService, EditSettingsModel, GridComponent, GridModule, GroupService,
  KeyboardEventArgs, SelectionSettingsModel, ToolbarItems, ToolbarService
} from '@syncfusion/ej2-angular-grids';
import { cascadeData } from './datasource';

@Component({
  imports: [GridModule, FormsModule],
  providers: [EditService, ToolbarService, GroupService],
  standalone: true,
  selector: 'app-root',
  template: `
    <ejs-grid #grid [dataSource]="data" (keyPressed)="keyPressed($event)" [editSettings]="editSettings"
              [toolbar]="toolbar" height="247px" allowGrouping="true" [selectionSettings]="selectionOptions">
      <e-columns>
        <e-column field="OrderID" headerText="Order ID" textAlign="Right" isPrimaryKey="true" width="100"></e-column>
        <e-column field="CustomerID" headerText="Customer ID" width="120"></e-column>
        <e-column field="ShipCountry" headerText="Ship Country" width="150"></e-column>
      </e-columns>
    </ejs-grid>`
})
export class AppComponent implements OnInit {
  public data?: object[];
  public editSettings?: EditSettingsModel;
  public toolbar?: ToolbarItems[];
  public selectionOptions?: SelectionSettingsModel;
  @ViewChild('grid') grid?: GridComponent;

  keyPressed(e: KeyboardEventArgs): void {
    const grid = this.grid as GridComponent;
    const key = e.key.toLowerCase();
    switch (key) {
      case 'n':
        e.preventDefault();
        grid.addRecord();
        break;
      case 's':
        if (e.ctrlKey) {
          e.preventDefault();
          grid.endEdit();
        }
        break;
      case 'd':
        if (e.ctrlKey) {
          e.preventDefault();
          grid.deleteRecord();
        }
        break;
      case 'a':
        if (e.ctrlKey) {
          e.preventDefault();
          grid.selectRowsByRange(0);
        }
        break;
      case 'g':
        if (e.ctrlKey) {
          e.preventDefault();
          grid.groupColumn('CustomerID');
        }
        break;
      case 'enter':
      case 'insert':
      case 'delete':
      case 'f2':
        e.preventDefault();
        e.cancel = true;
        break;
      case ' ':
        if (e.ctrlKey) {
          e.preventDefault();
          e.cancel = true;
        }
        break;
    }
  }

  ngOnInit(): void {
    this.data = cascadeData;
    this.editSettings = { allowEditing: true, allowAdding: true, allowDeleting: true };
    this.toolbar = ['Add', 'Edit', 'Delete', 'Update', 'Cancel'];
    this.selectionOptions = { type: 'Multiple' };
  }
}
```

The source sample also calls `refreshColumns()` in its Enter case and matches the Space key with the string `'" "'`. This reference uses `' '`, the value `KeyboardEvent.key` returns for Space. Test it in your target browsers.

## Ensuring Accessibility

Open the live accessibility sample from the documentation in a new window to evaluate the grid with accessibility tools. That sample enables paging, searching, toolbar with column chooser, reordering, sorting, filtering (Excel), grouping, editing, row drag and drop, a checkbox column and aggregates. Providers used: `PageService`, `SortService`, `ReorderService`, `FilterService`, `GroupService`, `AggregateService`, `ToolbarService`, `SelectionService`, `RowDDService`, `ColumnChooserService`.

For your own application:
- Run axe-core or accessibility-checker against the rendered page and compare results with the known issues above.
- Test the keyboard shortcuts listed here with a screen reader such as NVDA or JAWS.
- Check contrast again after you apply custom CSS or templates.
