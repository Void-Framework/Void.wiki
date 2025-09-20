# Admin Guide

This page helps server administrators install, configure, and operate RedstoneFlux in production. It also documents the available admin commands.

## Installation

1. Ensure your server runs a supported Paper or Folia version.
2. Place the RedstoneFlux plugin JAR into the server’s plugins folder.
3. Start the server to generate default configuration and initialize the energy system.
4. Verify the plugin loaded successfully in console, and that commands are available.

## Commands

The admin command root is typically:

- Base command: `/energy-admin`
- Permission root: `energy.admin`

Use `/energy-admin` and tab-completion to discover subcommands.

Subcommands:

- list
  - Usage: `/energy-admin list`
  - Permission: `energy.admin.list`
  - Description: Lists all known networks with their IDs and chunk coordinates.

- show
  - Usage: `/energy-admin show <network>`
  - Permission: `energy.admin.show`
  - Description: Shows details for a specific network (chunk, key, components, and more).
  - Notes: The `<network>` argument supports tab-completion and resolves a known network ID.

- delete
  - Usage: `/energy-admin delete <network>`
  - Permission: `energy.admin.delete`
  - Description: Deletes a specific network.
  - Warning: This action is irreversible. Ensure you target the correct network.

- deleteAll
  - Usage: `/energy-admin deleteAll`
  - Permission: `energy.admin.deleteAll`
  - Description: Deletes all networks.
  - Warning: This is a destructive operation. Use with extreme caution, ideally during maintenance.

- reload
  - Usage: `/energy-admin reload`
  - Permission: `energy.admin.reload`
  - Description: Reloads the plugin’s configuration to apply changes (e.g., toggling debug).

Tips:
- Tab-completion helps discover valid network identifiers for commands that accept `<network>`.
- If a command is not found or is denied, verify your permissions with your permission plugin’s verbose mode.

## Permissions

Common permission nodes:
- `energy.admin` — Base admin permission for the command root.
- `energy.admin.list` — Access to list networks.
- `energy.admin.show` — Access to show a specific network.
- `energy.admin.delete` — Access to delete a specific network.
- `energy.admin.deleteAll` — Access to delete all networks.
- `energy.admin.reload` — Access to reload plugin settings.

Grant these nodes to your admin role as appropriate. For finer control, assign only the specific subcommand nodes.

## Maintenance and Observability

- Network updates: Run continuously in the background.
- Periodic saves: Networks are persisted regularly to reduce data loss.
- Cleanup routines: Orphaned or stale networks are pruned on a schedule.

You can invoke manual maintenance through commands (e.g., list/show before/after changes; cleanup/save flows are generally automated).

## Troubleshooting

- “Unknown command” or “no permission”: Confirm the plugin is enabled and your user/group has the correct nodes.
- Network not found: Ensure you used the correct network ID; use `/energy-admin list` or tab-completion for hints.
- State seems stale: Allow scheduled saves to run or restart the server. If issues persist, check logs and consider reporting with full details.
