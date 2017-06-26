There is a collection of utility notecards which support some vital and optional features of nPose.  The list of provided utility notecards are listed below:

| Utility                           | Description | Contents |
|-----------------------------------|-----------|--------|
|`SET:Utilities:Admin{owner}`       | | |
|`SET:Utilities:Admin:Adjust`       | | `LINKMSG\|201` |
|`SET:Utilities:Admin:PosDump`      | | `LINKMSG\|204` |
|`SET:Utilities:Admin:StopAdjust`   | | `LINKMSG\|205` |
|`SET:Utilities:Admin:Unsit`        | | `PLUGINMENU\|npose_unsit\|occupied` |
|`SET:Utilities:ChangeSeat{seated}` | This notecard contains the command to tell nPose to bring up a menu with available seats | `PLUGINMENU\|npose_changeseat` |
|`SET:Utilities:Offsets`            | This notecard contains the command to tell nPose to pull the Offsets menu | `PLUGINMENU\|npose_offset` |
|`SET:Utilities:Swap1-2`            | This notecard contains the command to tell nPose to swap the sitters in seats 1 and 2 | `LINKMSG\|202\|1,2` |
|`SET:Utilities:Sync`               | This notecard contains the command to tell nPose to sync all animations for the seated Avatars | `LINKMSG\|206` |
|`SET:Utilities:UsedMemory`         | This notecard contains the command to tell all scripts to report their used memory stats | `LINKMSG\|34334` |

These notecard names are not fixed and can be changed at the builders' desire and menu path.  The contents are required to initiate their function.

These notecards are not required and can be omitted at the builders' desire.  For example: If a build will only have two sitters, then the Swap button is useful and the ChangeSeats button would be far less useful and can be omitted.