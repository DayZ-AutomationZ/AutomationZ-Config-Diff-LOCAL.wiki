## Main Menu Overview

This is the main interface of **AutomationZ Config Diff**.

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


