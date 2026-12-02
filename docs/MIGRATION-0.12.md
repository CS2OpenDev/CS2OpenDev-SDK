# Migrating to CS2OpenDev.Sdk 0.12

**Two members leave the public surface, both for one removed field.** Valve dropped
`m_flDeadOrRescuedTime` from the client `C_Hostage` class, so the property and its `SchemaNames`
constant go with it.

Measured against CS2 build 26879581 (from 26334290). Regenerate the inventory with:

```
dotnet run --configuration Release --project src/CS2OpenDev.Sdk.Exporter
```

## `C_Hostage.DeadOrRescuedTime` is gone

| Member | Native field | Last build carrying it |
|---|---|---|
| `CS2OpenSchema.Client.C_Hostage.DeadOrRescuedTime` | `m_flDeadOrRescuedTime` (`GameTime_t`) | 26445667 |
| `CS2OpenSchema.SchemaNames.C_Hostage.DeadOrRescuedTime` | same | 26445667 |

Build 26598758 removed the field with no successor. Its old offset, `0x1360`, now holds
`m_blinkTimer`, which moved down by eight bytes along with every field after it. The server-side
`CHostage` never declared the field, so nothing changes there.

There is no replacement to switch to. The field covered two moments, and each has its own source:

- Death: the `hostage_killed` game event fires when it happens.
- Rescue: the `hostage_rescued` game event fires when it completes. On `C_Hostage`,
  `m_isRescued` says whether it has happened, and `m_flRescueStartTime` is when the rescue
  started, not when it finished.

## Additions

The same span adds one type and 15 members, none of which needs action. That includes
`CCSGameRules.QueuedMatchmakingReportedRoundStatsPendingSend` (`bool`), a server-only field that
no demo carries, so `CS2OpenDev.Sdk.Entities` acknowledges it without tracking it.
