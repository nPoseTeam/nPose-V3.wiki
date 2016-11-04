## Welcome to the nPose 3.0 wiki
All documentation here applies to the latest version of nPose 3.0 and beyond.

### What is new in nPose 3.0?
* uses only one notecard type: `SET`. The `BTN` and `DEFAULT` Notecards are no longer necessary (and are marked as deprecated)
* you can define your own text in the menu prompt
* Buttons/Path (NC names) may contain non-ASCII characters (workaround for the LL restriction) see [[NC Names]]
* Buttons/Path (NC names) may contain comments (usable for example for Button sorting) see [[NC Names]]
* Buttons/Path/ButtonPermissions (NC names) may contain macros (shortcuts) see [[NC Names]]
* No need for a "-" sign at the end of the Button name
* a new notecard called `.init` that will run once after a script reset (to set initial values) see [[NC Names]]
* an API for (Menu-)Plugins TODO:DESCRIPTION
* some new commands: `DEFAULTCARD`, `OPTION`, `UDPBOOL`, `UDPLIST`, `MACRO`, `PLUGINMENU`, `MENUPROMPT`
* a revamped changeSeat/unsit dialog (implemented as menu plugin) with a lot of options like grouping, changing only to not occupied seats and more
* removed the code for the admin menu (you may use NCs to build your own or use a separate Plugin)
* `nPose SAT-NOTSAT handler` is now `nPose Event Handler` and may be used to send some other generic events
* a few more tweaks in the representation of a menu

### Should I update existing objects to nPose 3.0?
If you are currently satisfied with your nPose 2.0 object there is no need to upgrade to nPose 3.0. We will do bug fixing in nPose 2.0. But don't expect any new features for nPose 2.0.

### Should I use nPose 3.0 in my new builds?
* if you use nPose only to play your 300+ animations, then stay with nPose 2.0.
* in nPose 3.0 Menus will have a noticeable slower response time. This is per design. If you can't accept that, then stay with nPose 2.0.
* nPose 2.0 is stable and mature. Backward compatibility was always high priority. With nPose 3.0 we want to go a more progressive way. So I wouldn't expect that you will be able to upgrade from nPose 3.0 to nPose 3.1 by simply exchange the scripts. If you can't accept that, then stay with nPose 2.0. 

In all other cases: Of course! Use it.
