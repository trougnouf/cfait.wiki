### **Filename: `Smart-Syntax.md`**

# Smart Input Syntax

Cfait uses a natural language parser. You can type all properties in a single line.

## Core Properties

| Symbol | Property | Description | Example |
| :--- | :--- | :--- | :--- |
| `!` | **Priority** | `1` (Critical) to `9` (Low). Normal is `5`. | `!1` |
| `@` | **Due date** | When the task must be finished. | `@tomorrow`, `@friday` |
| `^` | **Start date** | Defer task until this date. | `^next week` |
| `#` | **Tag** | Category. Supports hierarchy with `:`. | `#home`, `#project:garden` |
| `@@` | **Location** | Context/Location. Supports hierarchy. | `@@store:bakery` |
| `~` | **Duration** | Estimated time. Point or range. | `~30m`, `~1h-2h` |
| `^@` | **Start and due date** | Set both the start and due date to the same given value. | `^@2w`
| `rem:` | **Reminder** | Set a notification. | `rem:10m` (relative), `rem:8am` (absolute) |
| `url:` | **Link** | Attach a URL. | `url:https://codeberg.org` |
| `geo:` | **Coordinates** | GPS location. | `geo:53.04,-121.10` |
| `desc:`| **Description**| Add body text inline. | `desc:"Check the oil"` |

## Date Formats
Dates support natural language and relative offsets.
*   **Keywords:** `today`, `tomorrow`, `yesterday`.
*   **Offsets:** `1d`, `2w`, `1mo`, `1y`. (e.g., `@2d` is due in 2 days).
*   **Weekdays:** `@friday` (Next Friday).
*   **Next:** `@next month`, `@next year`.

## Recurrence (`@` or `rec:`)
*   **Presets:** `@daily`, `@weekly`, `@monthly`, `@yearly`.
*   **Custom:** `@every 3 days`, `@every 2 weeks`.
*   **Weekdays:** `@every mon,wed,fri`.
*   **End Date:** `@daily until 2025-12-31`.
*   **Exceptions:** `@daily except sat,sun` or `@monthly except dec`.

## Reminders (`rem:`)
*   **Relative to Due Date:** `rem:1h` (1 hour before due). Adjusts if due date changes.
*   **Relative to Now:** `rem:in 30m` (30 mins from now). Becomes an absolute timestamp.
*   **Absolute:** `rem:9am` (Today at 9am), `rem:tomorrow 5pm`.

## Calendar Override
*   `+cal`: Force create a calendar event (VEVENT) even if global settings are off.
*   `-cal`: Prevent calendar event creation even if global settings are on.

