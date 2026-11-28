Collection Log Expanded - candidate local repair
Original project: https://github.com/NotAnIronman/CollectionLog
Original BSD 2-Clause license retained in LICENSE.

Changes: NPC loot now uses RuneLite Loot Tracker's LootReceived event rather
than legacy NpcLootReceived. Existing chest routing retained. Missing item IDs
are learned from matching live drops; noted items use unnoted names/IDs.
Preloaded tables resolve available IDs; refresh retains known counts and IDs.

Requires built-in Loot Tracker enabled. This does not import past loot.
Before testing, close RuneLite and back up the entire
%USERPROFILE%\.runelite\collection-log-expanded directory elsewhere.
Disable the official Collection Log Expanded plugin to avoid duplicate tracking.
On Windows, extract this ZIP, open the project folder in a terminal, and run:
  .\gradlew.bat compileJava
If that succeeds, run:
  .\gradlew.bat run
This starts a separate development RuneLite client. Do not run both clients
against the same cache during testing. Test an initialized NPC log and one kill.
Compilation and runtime are NOT verified: the build environment here cannot
resolve/download Gradle or RuneLite dependencies. No upstream changes made.
