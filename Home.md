## Main Menu Overview 
This tool never modifies your files — it only copies and compares them.

This is the main interface of **AutomationZ Config Diff**. [![ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/R6R51QD7BU)

From this menu you can:
- Create configuration snapshots
- Compare two snapshots
- Open snapshot and report folders
- Use the tool interactively or via CLI

This tool is **read-only**.  
It never modifies server files — it only copies and compares them.

[![Config_Diff_Set_name.png](https://i.postimg.cc/x8Ytps1q/Config_Diff_Set_name.png)](https://postimg.cc/JD6NG5JW)
## Creating a Snapshot

A snapshot is a full copy of selected configuration files at a specific moment in time.

You are asked to enter a snapshot name:
- Leave it empty to use a timestamp
- Or enter a descriptive name (recommended)

### Examples
- before_update
- after_update
- loot_working
- loot_broken

Clear naming makes comparisons much easier later.

[![Config_Diff_name_Set.png](https://i.postimg.cc/cCZXkDLL/Config_Diff_name_Set.png)](https://postimg.cc/ygQmkyRM)
## Snapshot Creation Result

Once confirmed, AutomationZ Config Diff:
- Copies all configured files
- Preserves folder structure
- Logs each copied file as `[OK]`

Snapshots are stored safely in the `snapshots/` folder.
Nothing on your server is changed.

[![Config_Diff_Available_Snapshots.png](https://i.postimg.cc/L5RNQy8H/Config_Diff_Available_Snapshots.png)](https://postimg.cc/2bcQV7WJ)
## Available Snapshots

This screen shows all snapshots currently stored on disk.

Each snapshot represents a full configuration state at a moment in time.

Snapshots are located in:
snapshots/

You can create as many snapshots as you like.

[![Config_Diff_Available_Snapshots_chosen.png](https://i.postimg.cc/kG9fYjg9/Config_Diff_Available_Snapshots_chosen.png)](https://postimg.cc/XGHfpk5D)
## Selecting Snapshots to Compare

You must select:
- Snapshot A → baseline (older or working state)
- Snapshot B → new or changed state

The comparison always runs from A → B.

This allows the tool to detect:
- Added values
- Removed values
- Changed values

[![Config_Diff_Available_Snapshots_report_written.png](https://i.postimg.cc/nrZ0Sdhn/Config_Diff_Available_Snapshots_report_written.png)](https://postimg.cc/wyfX7QNr)
## Diff Report Generated

After comparison, a Markdown report is generated automatically.

The report is saved in:
reports/

Example filename:
diff_before_update__VS__after_update.md

The report clearly shows:
- + Added entries
- - Removed entries
- ⚠ Changed values

This is ideal for debugging broken configs.

[![Config_Diff_locate_snapshots_reports_folders.png](https://i.postimg.cc/D0FBpCwh/Config_Diff_locate_snapshots_reports_folders.png)](https://postimg.cc/HcZwV9Mv)
## Opening Snapshot & Report Folders

This option opens the relevant folders automatically:

- snapshots/ → stored configuration states
- reports/ → generated diff reports

Useful if you want to inspect files manually or share reports.

[![Config_Diff_CLI_Examples.png](https://i.postimg.cc/7hDmtBZw/Config_Diff_CLI_Examples.png)](https://postimg.cc/1nCGfrFj)
## Command-Line Usage

AutomationZ Config Diff also works via CLI.

Examples:

python app/main.py init
python app/main.py snapshot --name before_update
python app/main.py diff --a before_update --b after_update

This is useful for:
- Power users
- Linux servers
- Automation scripts

## Typical Use Case (DayZ / Game Servers)

Use this tool when:
- Loot suddenly breaks
- A mod update changes behavior
- A DayZ update alters configs
- You want proof of what changed

### Recommended Workflow
1. Take snapshot before changes
2. Update server or modify configs
3. Take snapshot after changes
4. Compare snapshots
5. Read report and fix issues confidently

# AutomationZ Config Diff

AutomationZ Config Diff is a snapshot and comparison tool for server configuration files.

It helps server admins:
- Track changes
- Debug broken configs
- Compare backups safely
- Understand exactly what changed

✔ No server access required  
✔ No DayZ mods required  
✔ Works offline  
✔ Safe and read-only  

### 💚 Support my projects

AutomationZ tools are built for server owners by a server owner.  
If these tools save you time or help your community, consider supporting development.

☕ Ko-fi: https://ko-fi.com/dannyvandenbrande  
💬 Discord: https://discord.gg/6g8EPES3BP  

Created by **Danny van den Brande**  
DayZ AutomationZ

- AutomationZ Mod Update Auto Deploy (steam workshop)
- AutomationZ Restart Companion (works together with Mod Update Auto Deploy)
- AutomationZ Uploader
- AutomationZ Scheduler
- AutomationZ Server Backup Scheduler
- AutomationZ Server Health
- AutomationZ Config Diff 
- AutomationZ Admin Orchestrator
- AutomationZ Log Cleanup Scheduler
- AutomationZ_Restart_Loop_Guard
