---
name: Load on Demand
description: 'Load on demand in Syncfusion Angular TreeGrid - remote root loading, fetching child rows when a parent expands, hasChildMapping, loadChildOnDemand, and custom binding.'
---

# Load on Demand

Load on demand sends only the root records at first. The TreeGrid requests the child rows of a parent the first time the user expands that parent. Use it for remote hierarchies that are too large to load in one request.

## When to Use

Use load on demand when you need to:
- Bind a remote `DataManager` to a hierarchy with thousands of records
- Fetch child rows only when the user opens a parent
- Show a parent's expand icon before its children are loaded

Use `loadChildOnDemand: false` when the server returns the whole tree and you want the grid to build it on the client.

## Table of Contents

- [How the Requests Work](#how-the-requests-work)
- [Configure Remote Load on Demand](#configure-remote-load-on-demand)
- [Mark Parents with hasChildMapping](#mark-parents-with-haschildmapping)
- [Turn Load on Demand Off](#turn-load-on-demand-off)
- [Custom Binding](#custom-binding)
- [Limits](#limits)

## How the Requests Work

1. **First request:** the grid asks for records where `parentIdMapping` is `null`. Only root records come back.
2. **Parent check:** each root that has children gets an expand icon. The icon comes from the `hasChildMapping` field. Without that field, the grid sends a second request for the parent ids and marks the roots that match.
3. **Expand request:** when the user expands a remote parent, the grid sends a request filtered by `parentIdMapping` equal to the parent's `idMapping` value. A spinner shows while it runs.
4. **Cached rows:** collapsing hides the child rows. Expanding again shows them without another request.

## Configure Remote Load on Demand

Bind a `DataManager` and set the id fields. `loadChildOnDemand` defaults to `true`, so you do not need to set it.

```typescript
import { Component } from '@angular/core';
import { DataManager, UrlAdaptor } from '@syncfusion/ej2-data';

@Component({
  selector: 'app-remote-tasks',
  template: `
    <ejs-treegrid
      [dataSource]='dataManager'
      idMapping='TaskID'
      parentIdMapping='ParentID'
      hasChildMapping='isParent'
      [loadChildOnDemand]='true'
      (actionFailure)='onFailure($event)'>
      <e-columns>
        <e-column field='TaskID' headerText='ID' width='90' isPrimaryKey='true'></e-column>
        <e-column field='TaskName' headerText='Task' width='250'></e-column>
      </e-columns>
    </ejs-treegrid>
  `
})
export class RemoteTasksComponent {
  public dataManager: DataManager = new DataManager({
    url: '/api/tasks',
    adaptor: new UrlAdaptor()
  });

  onFailure(args: any): void {
    console.error('Load failed', args);
  }
}
```

The server must filter by the query. For the first request, it must return rows where `ParentID` is `null`. For an expand request, it must return rows where `ParentID` equals the parent's `TaskID`. A server that ignores the filter returns every row as a root.

## Mark Parents with hasChildMapping

`hasChildMapping` names a boolean field on each record. A truthy value gives the row an expand icon before its children are loaded.

```json
[
  { "TaskID": 1, "TaskName": "Planning", "ParentID": null, "isParent": true },
  { "TaskID": 2, "TaskName": "Scope", "ParentID": 1, "isParent": false }
]
```

Without `hasChildMapping`, the grid must send the extra request for parent ids. Set the field when your server can return it, because it saves that request.

## Turn Load on Demand Off

With `loadChildOnDemand: false`, the grid flattens the remote response with the normal hierarchy builder. Parent rows render expanded, with their children already in place. Use this when the server returns the complete tree for each request and you want `expandAll` and `collapseAll` to work on the client.

```typescript
<ejs-treegrid [dataSource]='dataManager' idMapping='TaskID' parentIdMapping='ParentID' hasChildMapping='isParent' [loadChildOnDemand]='false'>
```

## Custom Binding

With a custom binding, the response is an object. Its `result` holds the root records and `count` holds the total. Set `loadChildOnDemand` and the id fields as above.

```typescript
public data: Object = {
  result: [
    { TaskID: 1, TaskName: 'Planning', isParent: true },
    { TaskID: 2, TaskName: 'Build', isParent: true }
  ],
  count: 2
};
```

The first parent starts collapsed when `loadChildOnDemand` is `true`.

## Limits

- **Expanded state and paging:** with custom binding, each page request replaces the data. Expanded rows collapse after paging away and back. Save the expanded ids in your app if the user must keep them.
- **Expanded event payload:** the spec does not confirm the exact `expanded` payload for remote data with `loadChildOnDemand`. Read the fields you need from the record, not from the event args.
- **Collapse requests:** the TreeGrid source calls `updateChildOnDemand` on every collapse for on-demand data. The spec marks this as a known gap. Do not depend on collapse triggering a request.
- **Row identity:** the TreeGrid gives each record in a remote response its own `uniqueID`. Records that lack an `index` field get a random index. Always send an `idMapping` field.
- **Test coverage:** most remote tests in the TreeGrid suite are commented out. Test your own server contract end to end.

## Best Practices

1. Always set `idMapping` and `parentIdMapping` for remote hierarchies.
2. Return `hasChildMapping` from the server so the grid can show expand icons without extra requests.
3. Have the server honour the `parentIdMapping` filter. Do not rely on the grid to filter.
4. Handle `actionFailure` so the user sees an error when a child request fails. The spec confirms that the event fires with the error.
