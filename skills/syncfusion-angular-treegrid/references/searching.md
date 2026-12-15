---
name: Searching
description: 'Searching in Syncfusion Angular TreeGrid - global search across columns, column-level search.'
---

# Searching

Search functionality enables users to quickly find records across all columns or specific columns.

## When to Use

Use searching when you need to:
- **Global search** — Search across multiple columns at once
- **Real-time filtering** — Filter as users type in a search box
- **Quick data discovery** — Help users find records without complex filter UIs
- **Partial text matching** — Find records containing search terms
- **Search highlighting** — Highlight matching text in results
- **Hierarchical search** — Search across parent and child records
- **Combine with other features** — Use search alongside filtering and sorting

## Global Search

```typescript
import { Component, ViewChild } from '@angular/core';
import { TreeGridComponent, ToolbarService } from '@syncfusion/ej2-angular-treegrid';

@Component({
  selector: 'app-treegrid',
  template: `    
    <ejs-treegrid 
      #treegrid
      [dataSource]='data'
      [childMapping]='childMapping'
      [toolbar]='["Search"]'>
      <e-columns>
        <e-column field='TaskID' headerText='Task ID' width='90'></e-column>
        <e-column field='TaskName' headerText='Task Name' width='250'></e-column>
        <e-column field='Duration' headerText='Duration' width='100'></e-column>
      </e-columns>
    </ejs-treegrid>
  `,
  providers: [ToolbarService]

})
export class AppComponent {
  @ViewChild('treegrid') treegrid!: TreeGridComponent;  
  public data: Object[] = [];
  public childMapping: string = 'subtasks';
}
```

## Search Hierarchy Mode

`searchSettings.hierarchyMode` decides which parent and child rows appear with a match. It applies while the search text is not empty. The TreeGrid uses it instead of `filterSettings.hierarchyMode` for search.

| Mode | Rows shown for a match |
|------|------------------------|
| `Parent` (default when unset) | The match, its ancestors. Siblings that do not match are hidden. |
| `Child` | The match and its descendants. No ancestor rows. |
| `Both` | The match, its ancestors, and its descendants. |
| `None` | Only the matched rows. A match with no visible ancestor shows at level 0, with no indentation. |

```typescript
<ejs-treegrid
  [dataSource]='data'
  childMapping='subtasks'
  [toolbar]='["Search"]'
  [searchSettings]='{ hierarchyMode: "Child" }'>
```

Set `searchSettings` in the template or in code. To change the mode at run time, assign a new object and call `dataBind()`:

```typescript
@ViewChild('treegrid') treegrid!: TreeGridComponent;

setSearchMode(mode: 'Parent' | 'Child' | 'Both' | 'None'): void {
  this.treegrid.searchSettings = { hierarchyMode: mode };
  this.treegrid.dataBind();
}
```

Search runs through the inner grid. Call `treegrid.search(text)` from code when the search box is outside the toolbar.

The TreeGrid source does not set a default for `searchSettings.hierarchyMode`. Its code treats an unset value as `Parent`. Set the mode yourself so your behaviour does not depend on that default.

For remote data, the spec does not confirm how the server handles hierarchy in search results. Apply the same mode on the server, or test the result in your app.
