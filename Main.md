Achaean System - User Guide
Welcome to the Achaean System!
This guide provides a complete overview of setup, features, and commands for first-time users.
The system is modular, client-extensible, and supports persistent configuration using JSON.

First-Time Setup
The main GUI is preconfigured with adjustable containers.
To set it up visually:

Right-click outer containers and set them to `BORDER`

For any inner labels, set to `FULL`

Your 'health geyser bars' and 'affliction geyser bar' populate over the top of each other in bottom middle of window, you will need to move the containers and adjust to see both manually.

See Image:
![image](https://github.com/user-attachments/assets/c7495cd8-6f7f-41d1-8f97-fd7d97ed37a5)

Once configured, your interface will be fully functional and intuitive.

Example Image:
![image](https://github.com/user-attachments/assets/d17ca674-af79-4c15-9009-4396b33b4929)


Configuration:

Alias: `configure`
This opens the interactive configuration panel, where you can:
Toggle system features
View current settings
Adjust system behavior
Control clientsided components

Curing Priorities
Initial Setup (First-Time Only)
Run the following aliases in order:

`set aff prios` — (wait for full affliction priority mapping)
`qset herb`
`qset salve`

These establish your initial curing priority queues.

Manual Adjustments
Use any of the following aliases to manually configure curing actions:

`set herb`
`set salve`
`set smoke`
`set sip`

Defense Management
View Current Defenses
Alias: `show keepups`
Displays all active defense lines currently maintained by the system.

Hunting Features
Setup
Alias: `hunt configure` — opens hunting options panel.

Toggle
Keybind: `Keypad 0` — toggles hunting on or off dynamically.

Clientside Handling
The following features are handled client-side, providing local control and automation:

Tree
Focus
Clot
Defenses

You may disable these if relying entirely on server-side curing.

System Features & Highlights

The system is organized by purpose with a Modular File Layout:

curing/ – Affliction logic & curing queues
defenses/ – Defense tracking and maintenance
hunting/ – NPC automation and attack patterns
system/ – Core logic and GUI configuration

JSON Configuration
Uses dkjson for human-readable, persistent settings

Changes like toggles and curing values are saved between sessions

Backup on Update
Before any system update, a full backup of your current profile is saved
Stored in a timestamped directory inside your Mudlet folder
Allows you to roll back safely if needed

GitHub Auto-Updater
Automatically downloads latest release from GitHub
Extracts and replaces system files
Prompts you to restart Mudlet to complete the update

LuaRocks-style Dependency Handling
Custom loader in system/libs/luarocks/

Allows separation of functionality for extensibility

Visual Asset Support (Planned)
Assets stored in .mudlet/Icon/

Reserved for future UI enhancements:

Git Integration
.gitkeep files ensure folders like /backup, /json, /ndb are tracked
.gitignore excludes temp files, compiled outputs, and user-specific data

Maintains a clean and portable repository

Final Notes:
Always run `configure` after first installation.

Only run 'set aff prios' once after first install, or if you need a hard reset of your serverside affliction priorities list
Customize your system freely via the configuration panel or by editing the JSON

*Always Restart Mudlet after major updates. configuration changes, or after first installation, to ensure everything loads properly*

For questions, contributions, or bug reports, please visit the [Achaean System GitHub Repository](https://github.com/caevora/core).

Happy scripting, and enjoy the system!