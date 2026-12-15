---
name: Logger
description: 'Logger in Syncfusion Angular TreeGrid - console messages for missing hierarchy mappings, rewritten Grid warnings, and the TreeGrid log method.'
---

# Logger

The TreeGrid logger writes configuration warnings to the browser console. It checks the grid setup and reports common mistakes, such as missing hierarchy mapping fields, in a message that names the TreeGrid rather than the inner Grid.

## When to Use

Read this reference when you need to:
- Understand a `[EJ2TreeGrid.Error]` message in the console
- Fix a setup that the logger reports as incomplete
- Know which messages appear only for custom binding

## Table of Contents

- [How the Logger Works](#how-the-logger-works)
- [Mapping Fields Missing](#mapping-fields-missing)
- [Message Rewriting](#message-rewriting)
- [Custom Binding Messages](#custom-binding-messages)
- [Limits](#limits)

## How the Logger Works

Every TreeGrid registers the logger. The inner Grid sends its log calls to the TreeGrid logger. The logger runs the check for that message type. When the check succeeds, it prints a message to the console.

Your app does not need to inject anything for the logger. It runs with the default setup.

## Mapping Fields Missing

The logger prints a `mapping_fields_missing` error when the hierarchy fields are incomplete. The error starts with `[EJ2TreeGrid.Error]: MAPPING FIELDS MISSING` and lists the fields.

It appears in these cases:
- `childMapping`, `idMapping` and `parentIdMapping` are all missing. The grid cannot build a hierarchy.
- `idMapping` is set without `parentIdMapping`, or the reverse.

```typescript
<!-- Logs the mapping error: no hierarchy fields are set -->
<ejs-treegrid [dataSource]='data'>
```

Fix the error by setting one complete pair:

```typescript
<!-- Nested data -->
<ejs-treegrid [dataSource]='data' childMapping='subtasks'>

<!-- Flat data -->
<ejs-treegrid [dataSource]='flatData' idMapping='TaskID' parentIdMapping='ParentID'>
```

## Message Rewriting

Grid messages mention `EJ2Grid` and Grid documentation. The logger changes them before printing:
- `EJ2Grid` becomes `EJ2TreeGrid`.
- The Hierarchy Grid and Grouping bullets are removed.
- The trailing documentation link points to the TreeGrid documentation for that message.

If you search the console output for a Grid message, search for the TreeGrid text instead.

## Custom Binding Messages

The `datasource_syntax_mismatch` message prints only when the grid uses custom binding. It appears when the data source returns an object rather than an array and the grid has a `dataStateChange` handler. In other setups, the check runs but prints nothing.

## Limits

- **Shared flag:** the logger stores its row drag-and-drop flag at module level. On a page with several TreeGrids, one grid can change the flag that another grid uses. Check each grid's messages separately.
- **Grid checks:** the content of the Grid's own checks, such as `module_missing` and `virtual_height`, belongs to the inner Grid. This reference does not list them.
- **Test coverage:** the TreeGrid suite has few logger assertions. Do not rely on the console to validate your setup in automated tests.

## Best Practices

1. Read the console on the first run of a new setup, and fix each `[EJ2TreeGrid.Error]` message before you test features.
2. Set `childMapping` for nested data, or `idMapping` with `parentIdMapping` for flat data. Set both fields of a pair.
3. Do not hide console errors in production without fixing the cause.
