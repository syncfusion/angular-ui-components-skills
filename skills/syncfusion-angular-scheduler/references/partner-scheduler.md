# Partner Scheduler (Synchronized Scroll)

Keep two Scheduler instances in step. One Scheduler reports its scroll position through the `scrollChange` event. The application forwards that position to the other Scheduler with `setScrollPosition`. Code can also scroll a Scheduler to a date, resource or event with `scrollToTarget`.

**Package**: `@syncfusion/ej2-angular-schedule`

---

## Table of Contents

- [When to Read This Reference](#when-to-read-this-reference)
- [How Synchronized Scrolling Works](#how-synchronized-scrolling-works)
- [Module Injection](#module-injection)
- [API Reference](#api-reference)
- [Minimal Working Sample](#minimal-working-sample)
- [Preventing Feedback Loops](#preventing-feedback-loops)
- [Common Scenarios and Best Practices](#common-scenarios-and-best-practices)
- [Hallucination Prevention (for AI Assistants)](#hallucination-prevention-for-ai-assistants)

---

## When to Read This Reference

Read this reference when you need to:
- Show two Schedulers that must scroll together, such as a shared time axis
- Read the current scroll offset of a Scheduler region
- Set the scroll offset of a region from code
- Scroll to a date, resource or event and wait for the scroll to finish
- Make a second Scheduler follow the first Scheduler's view and date

---

## How Synchronized Scrolling Works

The Scheduler does not link instances by itself. The application does the linking.

1. The first Scheduler raises `scrollChange` when its content scrolls. The event carries the new position.
2. The handler calls `setScrollPosition` on the second Scheduler with the same offset.
3. The second Scheduler writes the offset and raises its own `scrollChange` with cause `Programmatic`.
4. If the position is equal to the last one, the Scheduler writes nothing and raises nothing. This ends the loop after one round.

The event fires twice per scroll: once while the content moves (`isSettled: false`), and once when it stops (`isSettled: true`). Forward the position on either event. Use `isSettled` when you only need the final position.

---

## Module Injection

Inject `ScrollTracker` so the Scheduler raises `scrollChange` and accepts `setScrollPosition`. Without it, `scrollChange` never fires, and `setScrollPosition` logs a warning and does nothing. The other scroll methods (`scrollTo`, `scrollToResource`) keep working.

```typescript
import { ScheduleComponent, TimelineViews, ScrollTracker } from '@syncfusion/ej2-angular-schedule';

ScheduleComponent.Inject(TimelineViews, ScrollTracker);
```

---

## API Reference

### Event: `scrollChange`

Type: `EmitType<ScrollChangeEventArgs>`.

| Field | Type | Description |
|-------|------|-------------|
| `position` | `ScrollPosition` | The current offset: `{ top, left }` in CSS pixels, measured from the start edge. |
| `previousPosition` | `ScrollPosition` | The offset before this change. |
| `region` | `ScrollRegion` | The region that changed: `'Content'`, `'Fixed'` or `'AgendaList'`. |
| `isSettled` | `boolean` | `true` when the position has stopped changing. |
| `cause` | `ScrollCause` | What moved the content: `'User'`, `'Programmatic'`, `'Navigation'` or `'Layout'`. |

### Method: `getScrollPosition(region?)`

Returns `ScrollPosition` (`{ top, left }`) for a region. The default region is `'Content'`.

### Method: `setScrollPosition(options)`

```typescript
setScrollPosition(options: SetScrollPositionOptions): void;
```

| Option | Type | Description |
|--------|------|-------------|
| `top` | `number` | Vertical offset in CSS pixels. Omit to keep the current offset. |
| `left` | `number` | Horizontal offset in CSS pixels. Omit to keep the current offset. |
| `region` | `ScrollRegion` | Target region. Default `'Content'`. |

The value is clamped to the scrollable range.

### Method: `scrollToTarget(options)`

```typescript
scrollToTarget(options: ScrollToTargetOptions): void;
```

| Option | Type | Description |
|--------|------|-------------|
| `date` | `Date` | Scroll to the column or row that contains this date. |
| `resourceId` | `string \| number` | Scroll to the resource with this id. |
| `groupName` | `string` | The group name of the resource, to pick the right resource when ids repeat. |
| `eventId` | `string \| number` | Scroll to the event with this id. |
| `eventStart` | `Date` | Helps locate an event that is not yet loaded. |
| `navigate` | `boolean` | When `true` (default), navigate to the date if it is outside the current range. |

The method returns nothing. Wait for the settled `scrollChange` event (`isSettled: true`, cause `'Programmatic'`) to know the scroll has finished. When the target is not found, the method logs a console warning and changes nothing.

---

## Minimal Working Sample

This sample uses two timeline Schedulers that share one resource list. The first Scheduler drives the scroll and the navigation, and the second one follows.

```typescript
import { Component, ViewChild, ViewEncapsulation } from '@angular/core';
import {
  ScheduleComponent, ScheduleModule, TimelineViews, TimelineViewsService,
  ScrollTracker, ScrollChangeEventArgs, ActionEventArgs,
  GroupModel, EventSettingsModel, ResourceDetails
} from '@syncfusion/ej2-angular-schedule';

ScheduleComponent.Inject(TimelineViews, ScrollTracker);

@Component({
  selector: 'app-partner-scheduler',
  standalone: true,
  imports: [ScheduleModule],
  providers: [TimelineViewsService],
  encapsulation: ViewEncapsulation.None,
  template: `
    <ejs-schedule #scheduleObj1 width="100%" height="350px"
      currentView="TimelineDay" [selectedDate]="selectedDate" [group]="group"
      [resources]="sharedResources" [eventSettings]="eventSettings"
      (scrollChange)="onScrollChange1($event)"
      (actionComplete)="onActionComplete($event, scheduler1)">
    </ejs-schedule>

    <ejs-schedule #scheduleObj2 width="100%" height="350px"
      currentView="TimelineDay" [selectedDate]="selectedDate" [group]="group"
      [resources]="sharedResources" [eventSettings]="eventSettings"
      (scrollChange)="onScrollChange2($event)"
      (actionComplete)="onActionComplete($event, scheduler2)">
    </ejs-schedule>
  `
})
export class PartnerSchedulerComponent {
  @ViewChild('scheduleObj1') public scheduler1!: ScheduleComponent;
  @ViewChild('scheduleObj2') public scheduler2!: ScheduleComponent;

  public selectedDate: Date = new Date(2024, 0, 15);
  public group: GroupModel = { resources: ['Projects'] };

  public sharedResources: Record<string, any>[] = [
    { Id: 1, Text: 'Arcady', Color: '#8e24aa' },
    { Id: 2, Text: 'Dave', Color: '#3949ab' }
  ];

  public eventSettings: EventSettingsModel = {
    dataSource: [
      { Id: 1, Subject: 'First Task', StartTime: new Date(2024, 0, 15, 9, 0), EndTime: new Date(2024, 0, 15, 11, 0), ResourceId: 1 }
    ]
  };

  private isScheduler1Syncing: boolean = false;
  private isScheduler2Syncing: boolean = false;
  private isNavigationSyncing: boolean = false;

  public onScrollChange1(args: ScrollChangeEventArgs): void {
    this.syncScroll(args, this.scheduler2, this.isScheduler2Syncing, (v: boolean) => { this.isScheduler1Syncing = v; });
  }

  public onScrollChange2(args: ScrollChangeEventArgs): void {
    this.syncScroll(args, this.scheduler1, this.isScheduler1Syncing, (v: boolean) => { this.isScheduler2Syncing = v; });
  }

  private syncScroll(args: ScrollChangeEventArgs, target: ScheduleComponent, partnerSyncing: boolean,
                     setSyncing: (value: boolean) => void): void {
    if (partnerSyncing) {
      return;
    }
    setSyncing(true);
    target.setScrollPosition({ region: args.region, top: args.position.top, left: args.position.left });
    window.requestAnimationFrame((): void => setSyncing(false));
  }

  public onActionComplete(args: ActionEventArgs, source: ScheduleComponent): void {
    const partner: ScheduleComponent = source === this.scheduler1 ? this.scheduler2 : this.scheduler1;
    if (args.requestType === 'eventChanged' || args.requestType === 'eventCreated' || args.requestType === 'eventRemoved') {
      partner.refreshEvents();
    }
    if (args.requestType === 'viewNavigate' || args.requestType === 'dateNavigate') {
      this.syncPartnerSchedulers();
    }
  }

  private syncPartnerSchedulers(): void {
    if (this.isNavigationSyncing) {
      return;
    }
    this.isNavigationSyncing = true;
    this.scheduler2.currentView = this.scheduler1.currentView;
    this.scheduler2.selectedDate = new Date(this.scheduler1.selectedDate);
    this.scheduler2.dataBind();
    window.requestAnimationFrame((): void => { this.isNavigationSyncing = false; });
  }
}
```

The sample forwards `left` and `top` for each region. For a fixed-row or agenda region, pass `region` so the offset lands on the right element.

---

## Preventing Feedback Loops

Setting a position on the partner raises the partner's `scrollChange`. Without a guard, the two instances keep forwarding each other.

- The Scheduler stops the loop itself when the position is unchanged.
- The sample adds a flag per direction (`isScheduler1Syncing`, `isScheduler2Syncing`). It clears each flag in `requestAnimationFrame`, after the browser applies the change.
- Forward the position only on one `isSettled` value if you want fewer calls.

---

## Common Scenarios and Best Practices

### Scroll a partner to the same event

Call `scrollToTarget({ eventId: 3 })` on one Scheduler and forward the settled position. Use `navigate: false` to stay on the current date range.

### Keep the views and dates aligned

Handle `actionComplete` for `viewNavigate` and `dateNavigate` (as the sample does) and copy `currentView` and `selectedDate` to the partner.

### Save the scroll offset

Read `getScrollPosition()` when you need the current offset, for example before you save state. The `scrollTop` and `scrollLeft` values are still stored by the Scheduler for state persistence.

---

## Hallucination Prevention (for AI Assistants)

- Use `ScrollTracker` and `scrollChange`. Do not invent `synchronizedScroll`, `syncScroll()` or `scrollSync` as Scheduler members. The sample's `syncScroll` is a private method in the application.
- `setScrollPosition` takes one options object: `{ top, left, region }`. It does not take two positional numbers.
- `scrollToTarget` does not return a promise. Wait for the settled `scrollChange` event.
- Without `ScrollTracker` injected, `scrollChange` does not fire.
