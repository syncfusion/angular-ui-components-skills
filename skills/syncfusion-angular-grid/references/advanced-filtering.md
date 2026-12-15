# Advanced Filtering in the Angular Grid

## Table of Contents
- [When to Use This Skill](#when-to-use-this-skill)
- [Enable Advanced Filtering](#enable-advanced-filtering)
- [Initial Filter](#initial-filter)
- [Events](#events)
- [Methods](#methods)
- [Methods Example](#methods-example)

## When to Use This Skill

Use advanced filtering when users need several conditions joined by `and` or `or`. The Grid shows a Query Builder dialog for building the conditions. For simple per-column filters, see [filtering.md](filtering.md).

## Enable Advanced Filtering

1. Set `allowAdvancedFiltering` to `true`.
2. Add `'AdvancedFilter'` to the `toolbar`. This adds a **Filter** button that opens the dialog.
3. Provide `AdvancedFilterService` and `ToolbarService`.

```typescript
import { Component, OnInit, ViewChild } from '@angular/core';
import { AdvancedFilterService, GridComponent, GridModule, SortService, ToolbarService, VirtualScrollService, LoadEventArgs } from '@syncfusion/ej2-angular-grids';
import { ticketdata } from './datasource';

@Component({
  selector: 'app-root',
  standalone: true,
  imports: [GridModule],
  providers: [ToolbarService, AdvancedFilterService, SortService, VirtualScrollService],
  template: `<ejs-grid #grid [dataSource]='data' [allowAdvancedFiltering]='true' [allowSorting]='true'
      [enableVirtualization]='true' [pageSettings]='pageSettings' [advancedFilterSettings]='advancedFilterSettings'
      height='400' rowHeight='45' [toolbar]='toolbar' (load)='onLoad($event)'>
    <e-columns>
      <e-column field='TicketID' headerText='Ticket ID' textAlign='Right' width='120' isPrimaryKey='true'></e-column>
      <e-column field='Title' headerText='Title' width='260'></e-column>
      <e-column field='Priority' headerText='Priority' width='130'></e-column>
      <e-column field='Status' headerText='Status' width='130'></e-column>
      <e-column field='DueDate' headerText='Due Date' width='140' textAlign='Right' type='date' format='yMd'></e-column>
    </e-columns>
  </ejs-grid>`
})
export class App implements OnInit {
  public data: Object[] = [];
  public toolbar: string[] = [];
  public pageSettings: Object = {};
  public advancedFilterSettings: Object = {};
  @ViewChild('grid') public grid?: GridComponent;

  public ngOnInit(): void {
    this.data = ticketdata;
    this.pageSettings = { pageSize: 50 };
    this.toolbar = ['AdvancedFilter'];
    this.advancedFilterSettings = {};
  }

  public onLoad(args: LoadEventArgs): void {
    if (args) {
      args.enableSeamlessScrolling = true;
    }
  }
}
```

## Initial Filter

Set a rule in `advancedFilterSettings.queryBuilderSettings.rule`. The Grid applies it when it loads. This rule shows only tickets with priority High and a status other than Done:

```typescript
this.advancedFilterSettings = {
  queryBuilderSettings: {
    rule: {
      condition: 'and',
      rules: [
        { field: 'Status', label: 'Status', type: 'string', operator: 'notequal', value: 'Done' },
        { field: 'Priority', label: 'Priority', type: 'string', operator: 'equal', value: 'High' }
      ]
    }
  }
};
```

Hidden columns are not in the builder by default. Set `advancedFilterSettings.includeHiddenColumns` to `true` to include them.

## Events

| Event | When it fires |
|---|---|
| `advancedFilterOpen` | The dialog opens. The arguments give access to the dialog and the Query Builder. |
| `advancedFilterClose` | The dialog closes. Set `cancel` to `true` to keep it open. |
| `advancedFilterActionBegin` | Before a filter is applied or cleared. Set `cancel` to `true` to stop the action. The arguments include the rule, the dialog and the Query Builder. |
| `advancedFilterActionComplete` | After a filter is applied or cleared. Set `cancel` to `true` to keep the dialog open. |

## Methods

Call these on the Grid instance from `@ViewChild`:

| Method | Purpose |
|---|---|
| `openAdvancedFilterDialog` | Opens the dialog. |
| `closeAdvancedFilterDialog` | Closes the dialog. |
| `applyAdvancedFilter` | Applies a rule to the Grid. |
| `clearAdvancedFilter` | Clears the filter and restores the original data. |
| `getAdvancedFilter` | Returns the current rule. |
| `setAdvancedFilter` | Sets a rule in the Query Builder. |


## Methods Example

This component opens the dialog, applies, sets, gets and clears a rule from buttons. `applyAdvancedFilter` filters the data. `setAdvancedFilter` only loads the rule into the Query Builder.

```typescript
import { Component, OnInit, ViewChild } from '@angular/core';
import { AdvancedFilterService, GridComponent, GridModule, SortService, ToolbarService, VirtualScrollService, LoadEventArgs } from '@syncfusion/ej2-angular-grids';
import { ticketdata } from './datasource';

@Component({
  selector: 'app-root',
  standalone: true,
  imports: [GridModule],
  providers: [ToolbarService, AdvancedFilterService, SortService, VirtualScrollService],
  template: `
    <div>
      <button (click)="openAdvancedFilter()">Open dialog</button>
      <button (click)="applyAdvancedFilter()">Apply rule</button>
      <button (click)="setAdvancedFilter()">Set rule</button>
      <button (click)="getAdvancedFilter()">Get rule</button>
      <button (click)="clearAdvancedFilter()">Clear filter</button>
    </div>
    <ejs-grid #grid [dataSource]='data' [allowAdvancedFiltering]='true' [allowSorting]='true'
      [enableVirtualization]='true' [pageSettings]='pageSettings' [advancedFilterSettings]='advancedFilterSettings'
      height='400' rowHeight='45' [toolbar]='toolbar' (load)='onLoad($event)'>
      <e-columns>
        <e-column field='TicketID' headerText='Ticket ID' textAlign='Right' width='120' isPrimaryKey='true'></e-column>
        <e-column field='Title' headerText='Title' width='260'></e-column>
        <e-column field='Priority' headerText='Priority' width='130'></e-column>
        <e-column field='Status' headerText='Status' width='130'></e-column>
        <e-column field='DueDate' headerText='Due Date' width='140' textAlign='Right' type='date' format='yMd'></e-column>
      </e-columns>
    </ejs-grid>`
})
export class AppComponent implements OnInit {
  public data: Object[] = [];
  public toolbar: string[] = [];
  public pageSettings: Object = {};
  public advancedFilterSettings: Object = {};
  public initialAdvancedFilterRule: Object = {};
  @ViewChild('grid') public grid?: GridComponent;

  public ngOnInit(): void {
    this.data = ticketdata;
    this.pageSettings = { pageSize: 50 };
    this.toolbar = ['AdvancedFilter'];
    this.initialAdvancedFilterRule = {
      condition: 'and',
      rules: [
        { field: 'Status', label: 'Status', type: 'string', operator: 'notequal', value: 'Done' },
        { field: 'Priority', label: 'Priority', type: 'string', operator: 'equal', value: 'High' }
      ]
    };
    this.advancedFilterSettings = {
      queryBuilderSettings: { rule: this.initialAdvancedFilterRule }
    };
  }

  public onLoad(args: LoadEventArgs): void {
    if (args) { args.enableSeamlessScrolling = true; }
  }
  public openAdvancedFilter(): void { this.grid?.openAdvancedFilterDialog(); }
  public applyAdvancedFilter(): void { this.grid?.applyAdvancedFilter(this.initialAdvancedFilterRule); }
  public setAdvancedFilter(): void { this.grid?.setAdvancedFilter(this.initialAdvancedFilterRule); }
  public getAdvancedFilter(): void { console.log(this.grid?.getAdvancedFilter()); }
  public clearAdvancedFilter(): void { this.grid?.clearAdvancedFilter(); }
}
```
