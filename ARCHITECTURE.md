# Architecture

A macOS menu bar app that tells an Auckland commuter when to walk out of the office to catch the bus home. It is a single process with no server of its own: it imports Auckland Transport's (AT) public timetable into a local SQLite file, plans on the device, and optionally adjusts the plan with AT's live delays.

The [README](README.md) covers behaviour, [how a journey is chosen](README.md#how-the-plan-is-chosen), build, tests, files on disk and privacy. [PRODUCT.md](PRODUCT.md) and [DESIGN.md](DESIGN.md) cover product and interface rules.

## Topology

```mermaid
flowchart LR
    subgraph app["Menu bar app"]
        UI["UI"] <-->|"state and answers"| Model["AppModel"]
        Model -->|"refresh when stale"| Importer["GTFSImporter"]
        Model -->|"plan request"| Planner["JourneyPlanner"]
        Planner -->|"queries"| Store["GTFSStore"]
        Model -->|"apply delays"| Realtime["Realtime client and adjuster"]
        Model -->|"pick one"| Chooser["JourneyChooser"]
        Model -->|"recommended bus"| Notify["LeaveNotifier"]
        Model -->|"estimate"| Fallback["AppleTransitFallback"]
        Location["LocationMonitor"] -->|"fixes"| Model
    end
    Importer -->|"HEAD and download"| Feed["AT GTFS zip"]
    Importer -->|"build and swap"| DB[("gtfs.sqlite")]
    Store -->|"read only"| DB
    Realtime -->|"trip updates, with user's key"| API["AT Realtime API"]
    Fallback -->|"transit ETA"| Maps["Apple Maps"]
    UI -->|"address search, open route"| Maps
    Notify -->|"reminders"| NC["Notification Center"]
    Model <-->|"settings"| Defaults[("UserDefaults")]
```

| Part | Job | Where |
|---|---|---|
| AppModel | Owns all state, the refresh loop, the day's answers and the menu bar text | [App/AppModel.swift](NZTransportPlanner/App/AppModel.swift) |
| UI | Popover, settings, menu bar label and the floating "leave now" panel | [UI/](NZTransportPlanner/UI) |
| GTFSImporter, GTFSStore | Write and read sides of the timetable | [Core/GTFS/](NZTransportPlanner/Core/GTFS) |
| JourneyPlanner, JourneyChooser | Find direct and one-transfer journeys, then pick one | [Core/Planning/](NZTransportPlanner/Core/Planning) |
| Realtime client and adjuster | Fetch trip updates and shift or cancel journeys | [Core/Realtime/](NZTransportPlanner/Core/Realtime) |
| LeaveNotifier | Decide which reminder is due and post it | [Core/Notify/](NZTransportPlanner/Core/Notify) |
| LocationMonitor, Presence | Say whether the Mac is at the office | [Core/Presence/](NZTransportPlanner/Core/Presence) |
| AppleTransitFallback | Keyless estimate when the timetable cannot plan | [Core/Fallback/](NZTransportPlanner/Core/Fallback) |
| SettingsStore | Persist the commute and preferences | [Core/Settings/](NZTransportPlanner/Core/Settings) |

## Main flow

The refresh loop replans every 30 seconds to 5 minutes, faster as the leave time nears. Settings changes, waking from sleep and a new timetable also trigger a plan.

```mermaid
sequenceDiagram
    participant M as "AppModel"
    participant P as "JourneyPlanner"
    participant S as "GTFSStore"
    participant R as "AT Realtime API"
    participant C as "JourneyChooser"
    participant N as "LeaveNotifier"
    M->>S: "stops near office and home"
    M->>P: "stops and leave window"
    P->>S: "services, departures, later stops, feeder legs"
    P-->>M: "journeys, dominated ones removed"
    opt "key set"
        M->>R: "updates for each first bus"
        R-->>M: "delays and cancellations"
    end
    M->>C: "journeys not skipped"
    C-->>M: "recommended journey"
    opt "not away from the office"
        M->>N: "what is due?"
        N-->>M: "reminder or nothing"
        M->>N: "post it"
    end
```

The importer runs beside this loop, so the countdown keeps moving during a download.

## A day's reminders

[`ReminderSchedule`](NZTransportPlanner/Core/Notify/LeaveNotifier.swift) aims to tell the user about one bus, not every bus of the evening. "Going" and "Not today" are held by `AppModel`, outside the schedule.

```mermaid
stateDiagram-v2
    state "Open" as Open {
        state "Waiting" as Waiting
        state "Tracking one bus" as Tracking
        state "Leave-now only" as Replacement
        state "Quiet" as Quiet
        [*] --> Waiting
        Waiting --> Tracking: "first reminder due, bus leaves inside the window"
        Tracking --> Tracking: "next lead due, or plan moves to another bus"
        Tracking --> Replacement: "Next chosen"
        Tracking --> Replacement: "bus missed (first time)"
        Replacement --> Quiet: "second miss"
        Replacement --> Replacement: "Next chosen, or first miss"
    }
    state "Settled" as Settled
    Open --> Settled: "Going or Not today"
    Settled --> Open: "Undo"
```

"Undo" leaves the schedule where it was, so reminders already sent are not sent again. A new day resets everything. All of this is in memory only, so restarting the app forgets "Going", "Not today", skipped buses and which reminders were sent.

## Boundaries and constraints

| Rule | What breaks otherwise |
|---|---|
| `Core` must not depend on `App` or `UI`. The test target compiles `Core` directly, with no host app ([project.yml](project.yml)). | Tests stop compiling. |
| Timetable times, service days and day keys use `Pacific/Auckland`, whatever the Mac's zone. | Wrong services when the Mac is elsewhere. |
| GTFS times count from noon minus 12 hours, and may exceed 24:00. The planner searches today's and yesterday's service day. | Trips are an hour out on daylight saving days, or after-midnight trips vanish. |
| The preferred leave time is a clock time, not seconds after midnight. | The window is an hour out on daylight saving days. |
| The importer builds a `.staging` database and then replaces the live one. It disables SQLite journaling, which is only safe on a throwaway file. | A failed import would destroy the working timetable. |
| `GTFSStore` is an actor over a read-only connection opened with `NOMUTEX`. It is reopened after each import. | Unsafe concurrent access, or plans from the replaced file. |
| A boarding with a direct journey is never considered for a transfer. | A transfer is never offered from that boarding, even if it would get home sooner. |
| Dominated journeys are pruned before realtime and "Next" are applied. | A cancelled or skipped bus does not bring back an option it had pruned. |
| Realtime covers the first bus only. A delay that breaks the transfer drops the journey. | The second bus's times and cancellations are shown as timetabled. |
| Every non-optional field of `AppSettings` must be present in the saved JSON. A new one needs a decoder that tolerates its absence; a default value on the property is not enough. | `SettingsStore.load` fails to decode and returns empty settings, so the user loses their commute. |
| An unknown location counts as at the office. Away from it, the reminder schedule does not advance. | Users without location access get no reminders, or reminders are used up unseen. |
| If the timetable says no bus is left, show that. Estimate from Apple Maps only when the timetable cannot plan, and only for today. | The app invents a bus, often tomorrow's. |
| Permission prompts wait until the app has launched and both places are set. | Asking too early fails without a prompt. |
| Debug builds have their own bundle ID and data folder, and never read the legacy settings domain. | Testing overwrites or reads an installed copy's commute. |

## Key decisions

| Chosen | Instead of | Why |
|---|---|---|
| Menu bar label rendered to a static image, updated by the model | `TimelineView` in the `MenuBarExtra` label | Dynamic views there cause endless status item updates. |
| Reminder rules in a pure value type | Rules inside notification posting | They can be tested without posting notifications. |
