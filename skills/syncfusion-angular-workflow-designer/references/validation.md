# Validation in Angular Workflow Designer

The designer validates before every run. Errors stop the run; warnings and info messages don't. The canvas marks problems on steps and the execution log lists them.

## Validate a workflow

`validateWorkflow` validates the current workflow without running and returns `WorkflowValidationResult`.

| Property | Description |
|---|---|
| `isValid` | `true` when there are no errors (warnings/info don't affect it). |
| `messages` | `WorkflowValidationMessage[]`. |

`WorkflowValidationMessage`:

| Property | Description |
|---|---|
| `severity` | `'Error'`, `'Warning'`, or `'Info'`. |
| `code` | Stable code such as `'CYCLE'`. |
| `message` | Localized description. |
| `stepId`, `connectionId`, `propertyPath` | Location: affected step or connection and, for a setting, its path such as `'props.url'`. |

Example: validate on a button click and log the messages.

```ts
const result = this.workflow?.validateWorkflow();
result?.messages.forEach(m => console.log(m.severity, m.code, m.message, m.stepId));
```

## Validation codes

All are errors except `UNREACHABLE_STEP` and `CREDENTIAL_LOOKS_LIKE_KEY` (warnings).

| Area | Codes | Description |
|---|---|---|
| Identifiers | `ID_REQUIRED`, `ID_DUPLICATE`, `ID_INVALID` | Missing, duplicated, or invalid identifier. See [workflow-steps.md](workflow-steps.md#identifier-rules). |
| Triggers | `TRIGGER_REQUIRED`, `TRIGGER_INCOMING` | No trigger, or a connection ends at a trigger. |
| Connections | `CONNECTION_ENDPOINT`, `CONNECTION_SELF`, `CONNECTION_DUPLICATE`, `SOURCE_PORT_INVALID`, `TARGET_PORT_INVALID`, `FANOUT`, `MERGE_TOPOLOGY` | Invalid, duplicated, unsupported port, or shared output port. See [connections.md](connections.md#connection-rules). |
| Flow | `CYCLE`, `UNREACHABLE_STEP` | Loops back outside a Loop step; step unreachable from any trigger (warning). |
| Required settings | `REQUIRED_PROP`, `URL_PROTOCOL` | Missing required setting; URL not `http`/`https`. |
| Conditions | `CONDITION_REQUIRED`, `CONDITION_FIELD`, `CONDITION_OPERATOR`, `CONDITION_VALUE`, `CONDITION_VALUE_TYPE` | Condition rule missing or incomplete. |
| Switch | `SWITCH_BRANCH`, `SWITCH_BRANCH_NAME`, `SWITCH_BRANCH_UNIQUE` | No branches, or branch name missing/duplicated. |
| Set Variable | `SET_VARIABLE_REQUIRED`, `SET_VARIABLE_NAME`, `SET_VARIABLE_UNIQUE`, `SET_VARIABLE_TYPE`, `SET_VARIABLE_VALUE`, `SET_VARIABLE_MATH`, `SET_VARIABLE_ZERO` | Variable missing, misnamed, duplicated, wrong value type, or invalid calculation (e.g. division by zero). |
| Form input | `FORM_FIELDS`, `FORM_FIELD_NAME`, `FORM_FIELD_TYPE`, `FORM_FIELD_UNIQUE`, `FORM_FIELD_OPTIONS` | No fields, or field missing name/type/options, or duplicate. |
| Custom fields | `CUSTOM_FIELD_REQUIRED`, `CUSTOM_FIELD_MIN_LENGTH`, `CUSTOM_FIELD_MAX_LENGTH`, `CUSTOM_FIELD_MIN`, `CUSTOM_FIELD_MAX`, `CUSTOM_FIELD_PATTERN`, `CUSTOM_FIELD_PATTERN_INVALID` | Custom step field missing a required value or failing length, number, or regex rules. |
| Scheduled trigger | `SCHEDULE_TYPE`, `SCHEDULE_INTERVAL` | Invalid schedule type or interval. Problems with dates, time zone, or cron expression are reported in the execution log when the run starts. |
| Webhook trigger | `WEBHOOK_METHOD`, `WEBHOOK_PATH`, `WEBHOOK_AUTH`, `WEBHOOK_AUTH_MODE`, `WEBHOOK_AUTH_HEADER`, `WEBHOOK_AUTH_SIG_HEADER`, `WEBHOOK_RESPONSE_CODE` | Webhook setting missing or invalid. |
| Other steps | `DELAY_DURATION`, `DELAY_DYNAMIC`, `LOOP_MAX`, `APPROVE_REVIEWERS`, `APPROVE_REQUEST_FIELDS` | Invalid/missing setting on Delay, Loop, or Approve. |
| Expressions and secrets | `EXPRESSION_SYNTAX`, `SECRET_FORBIDDEN`, `CREDENTIAL_LOOKS_LIKE_KEY` | Invalid expression; secret value in a setting; credential reference looks like a raw API key (warning). |

> `CONDITION_TYPE_MISMATCH` and `CONDITION_INVALID_VALUE` are not validation codes. They are runtime errors raised when a condition runs with a value of the wrong type (for example `'5'` with `GreaterThan`) and appear in the execution log. See Value types in [workflow-steps.md](workflow-steps.md#value-types).

## Validation on import

`loadWorkflow` rejects a workflow with a structural error. The promise rejects with a `WorkflowImportError` whose code is `IMPORT_INVALID_STRUCTURE`; its `messages` property lists the problems. Structural codes: `ID_REQUIRED`, `ID_DUPLICATE`, `ID_INVALID`, `CONNECTION_ENDPOINT`, `CONNECTION_SELF`, `CONNECTION_DUPLICATE`, `SOURCE_PORT_INVALID`, `TARGET_PORT_INVALID`, `CYCLE`, `MERGE_TOPOLOGY`, `TRIGGER_INCOMING`.

N> Content problems (missing settings, invalid expressions) don't block import; validation reports them, so a workflow saved mid-edit can always be reopened.

```ts
import type { WorkflowImportError } from '@syncfusion/ej2-workflow-designer';

this.workflow?.loadWorkflow(json).catch((e: WorkflowImportError) => console.log(e.code, e.messages));
```
