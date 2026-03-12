# NightPatrolMod

MelonLoader IL2CPP mod for **Schedule I**.

## In-game error fixes included in this revision

This update specifically addresses the errors shown in your screenshot:

1. **Harmony patch compile error** on `BeginFootPursuit(string playerCode)`
   - Fixed by matching the prefix argument name/signature to `playerCode`.
2. **`No PoliceStation instances found` spam**
   - Removed hard dependency on `PoliceStation` runtime lookup for spawn.
   - Spawn now clones an active `PoliceOfficer` in-scene template directly.
3. **`List<MethodInfo>` to `MethodInfo[]` compile error**
   - `AccessTools.GetDeclaredMethods(...)` is now handled as a `List<MethodInfo>`.
4. **`TimeManager.CurrentHour` missing**
   - Night-window checks now prefer `CurfewManager.Instance.IsCurrentlyActive`.
   - Fallback hour resolution uses reflection (`CurrentHour`, `Hour`, `CurrentTime`) and then `TimeManager.IsNight`.

## Behavior implemented

- Night-only spawn window: **23:00 -> 06:00**
- Explicit patrol paths are assigned on spawn for Nash, Reyes, and Cruz via a waypoint route walker, so officers continuously move on loops instead of idling in random spawn spots.
- Three officers:
  - `NightPatrol_Nash` (foot)
  - `NightPatrol_Reyes` (foot)
  - `NightPatrol_Cruz` (vehicle)
- Settings:
  - Nash speed/jump
  - Reyes speed/jump
  - Cruz foot speed/jump
  - Cruz vehicle speed
- Warning/frisk system:
  - First nightly encounter for Nash/Reyes converts to frisk.
  - Cruz uses normal vehicle pursuit.

## Build

```powershell
$env:SCHEDULE1_MANAGED_DIR = "C:\Games\Schedule I\MelonLoader\net6"
dotnet build -c Release
```
