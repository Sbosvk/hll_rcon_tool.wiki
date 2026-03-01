🧭 You are here : [Wiki home](https://github.com/MarechJ/hll_rcon_tool/wiki/1_Home) / User Guide / Main interface / Settings / [Broadcast message](https://github.com/MarechJ/hll_rcon_tool/wiki/3_User-Guide---1_Main-interface---5_Settings---4_Broadcast-message)
***

![image](https://github.com/user-attachments/assets/e1089313-c596-4db3-acb8-b54a61e2dfd8)

These are the scrolling texts that are displayed in the top-left corner of the screen.

https://github.com/user-attachments/assets/a80af36c-0acd-4532-8511-31cbdfe1df81

You can set as many you want.

The leading number is the delay (in seconds) that will be observed before displaying the next message.

The message's text will be scrolled only one time (no automatic repeat).  
You'll have to repeat it yourself if you want it to stay on screen long enough.

ie :
```
Enter @admin in chat to call a moderator.     Enter @admin in chat to call a moderator.     Enter @admin in chat to call a moderator.
```

You can use variables to retrieve infos from the server :
```yaml
{servername}
{nextmap}
{maprotation}
{vips}
{randomvip}
{votenextmap_line}
{votenextmap_noscroll}
{votenextmap_vertical}
{votenextmap_by_mod_line}
{votenextmap_by_mod_vertical}
{votenextmap_by_mod_vertical_all}
{votenextmap_by_mod_split}
{total_votes}
{winning_maps_short}
{winning_maps_all}
{scrolling_votemap}
{online_mods} # (names of the moderators that are currently logged in CRCON)
{ingame_mods} # (names of the moderators that are currently playing)
```