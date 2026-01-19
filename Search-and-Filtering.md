# Search & Filtering

The search bar supports text matching and some logical operators.

## Status Filters
*   `is:ready` - **Work Mode**. Shows actionable tasks (Not done, Start date passed, Not blocked).
*   `is:blocked` - Shows only tasks blocked by dependencies or the `#blocked` tag.
*   `is:active` / `is:done` / `is:started`

## Property Filters
| Operator | Description | Example |
| :--- | :--- | :--- |
| **Priority** | `!` | `!<3` (Priority 1 or 2) |
| **Duration** | `~` | `~<30m` (Shorter than 30m) |
| **Due Date** | `@` | `@<today` (Overdue), `@tomorrow` |
| **Start Date** | `^` | `^>1w` (Starts more than 1 week away) |
| **Not Set** | `!` suffix | `@<today!` (Overdue OR No due date) |

## Tag & Location
*   `#tag`: Matches tag or sub-tags (e.g., `#dev` matches `#dev:backend`).
*   `@@loc`: Matches location or sub-locations.

## Logical Combination
Combine filters with spaces (AND logic):
> `is:ready #gardening ~<2h`
> (Shows actionable gardening tasks that take less than 2 hours)

