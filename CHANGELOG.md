# Changelog

All notable changes to zCrates.

## 1.3.0 — Commands on Paper's Brigadier

### Changed

- **Commands are registered through Paper's Brigadier API** (CommandsAPI `platform-paper`) instead of
  the Bukkit command map. The client now knows the shape of every `/zcrates` command: arguments are
  coloured, a wrong value is flagged before it is sent, and a player who lacks a command's permission
  no longer sees it. Messages, permissions and tab completion are unchanged.
- `/zcrates place <crate> <displayType> <displayValue>`: `displayValue` takes the rest of the line. A
  Brigadier word refuses `:`, so a namespaced or ItemsAdder id (`minecraft:zombie`, `pack:block`) has
  to be read as free text to keep working.

### Dependencies

- CommandsAPI 5.3.0 → 5.7.0 (`platform-paper`). Since 5.4.0 the library no longer checks for updates
  when the command manager is created: the "CommandsAPI is up to date" line is gone from the log.
- Structura 2.2.1 → 2.11.1. Since 2.8.0, validation also descends into nested records: a value that
  breaks a constraint deep inside a configuration (a list element, a map value) is now reported at
  load time instead of being accepted. The update check no longer calls a newer version outdated.
- snakeyaml is no longer shaded: Structura uses the server's copy.
