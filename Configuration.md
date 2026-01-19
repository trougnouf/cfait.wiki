# Configuration

On **Android**, settings are managed via the **Settings (Gear Icon)** screen.
On **Desktop (Linux/Windows/macOS)**, configuration is stored in a TOML file. The GUI modifies this file.

## Config File Location
*   **Linux:** `~/.config/cfait/config.toml`
*   **Windows:** `%APPDATA%\cfait\config\config.toml`
*   **macOS:** `~/Library/Application Support/cfait/config.toml`

## Reference (`config.toml`)

```toml
# Connection
url = "https://your-server.com/remote.php/dav/"
username = "your_user"
password = "your_password"
allow_insecure_certs = false

# UI & Behavior
default_calendar = "local://default" # or a remote href
hide_completed = false
hide_fully_completed_tags = true
theme = "RustyDark" # Options: Light, Dark, Auto, Dracula, Nord, etc. This only applies to the GUI.

# Sorting Logic
sort_cutoff_months = 2        # Tasks beyond 2 months are ranked lower
urgent_days_horizon = 1       # Tasks due within 1 day are "Urgent"
urgent_priority_threshold = 1 # Priorities <= 1 are "Urgent"
default_priority = 5          # 0 becomes 5 internally
start_grace_period_days = 1   # Future tasks show up 1 day before start

# Notifications
auto_reminders = true         # Remind on Due/Start if no alarms exist
default_reminder_time = "09:00"
snooze_short_mins = 60
snooze_long_mins = 1440

# Calendar Integration
create_events_for_tasks = false      # Create VEVENTs for tasks with dates
delete_events_on_completion = false  # Delete VEVENT when task is done

# Aliases (Global Templates)
[tag_aliases]
"#gardening" = ["#fun", "@@home"]
"@@aldi" = ["#groceries"]
```
