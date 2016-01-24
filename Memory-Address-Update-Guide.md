This guide should explain how you can find and commit new memory addresses after an update.

1. Start the game in DirectX 9 mode and log in with a character.

2. Start [Cheat Engine](http://www.cheatengine.org/) and click to the button **Select a process to open** in the menu bar.

   ![](https://raw.githubusercontent.com/MartinKuschnik/FFXIV-Zodiac-Glass/master/doc/pics/mem_update_guide/attach_to_process.jpg)

3. Select the process _0000xxxxx-ffxiv.exe_ and click **Open**.

   ![](https://raw.githubusercontent.com/MartinKuschnik/FFXIV-Zodiac-Glass/master/doc/pics/mem_update_guide/attach_to_process_2.jpg)

4. Go to [XIVDB](http://xivdb.com/) and search the weapon your char has equipped. (Check the selected language if you cannot find the weapon.)

5. The current URL should now contain the ID of the item. Remember that ID or write it down.

   ![](https://raw.githubusercontent.com/MartinKuschnik/FFXIV-Zodiac-Glass/master/doc/pics/mem_update_guide/find_weapon_id.jpg)

6. Enter that ID into the **Value** field of [Cheat Engine](http://www.cheatengine.org/) and click **First Scan**.

   ![](https://raw.githubusercontent.com/MartinKuschnik/FFXIV-Zodiac-Glass/master/doc/pics/mem_update_guide/first_scan.jpg)

7. Switch back into the game and equip another weapon.

8. Search for the ID of the newly equipped weapon by using [XIVDB](http://xivdb.com/) again.

   ![](https://raw.githubusercontent.com/MartinKuschnik/FFXIV-Zodiac-Glass/master/doc/pics/mem_update_guide/find_weapon_id_2.jpg)

9. Enter the second ID into the **Value** field of [Cheat Engine](http://www.cheatengine.org/) and click **Next Scan**.

   ![](https://raw.githubusercontent.com/MartinKuschnik/FFXIV-Zodiac-Glass/master/doc/pics/mem_update_guide/next_scan.jpg)

10. Now you should have approximately 2 addresses in the left table.

   ![](https://raw.githubusercontent.com/MartinKuschnik/FFXIV-Zodiac-Glass/master/doc/pics/mem_update_guide/addresses_from_scan.jpg)

11. Do a double-click to each address from this left table. This will pin these to the address list.

   ![](https://raw.githubusercontent.com/MartinKuschnik/FFXIV-Zodiac-Glass/master/doc/pics/mem_update_guide/addresslist_after_adding_addresses_from_scan.jpg)

12. Right-click to the first address and click to the entry **Pointer scan for this address**. Be Cardarelli with those other options. Someone can be detected by anti-cheating mechanisms.

   ![](https://raw.githubusercontent.com/MartinKuschnik/FFXIV-Zodiac-Glass/master/doc/pics/mem_update_guide/start_pointer_scan.jpg)

13. Change the **Max level** field to **2** and click **OK**.

   ![](https://raw.githubusercontent.com/MartinKuschnik/FFXIV-Zodiac-Glass/master/doc/pics/mem_update_guide/pointer_scan_options.jpg)

14. Choose a location and a name (e.p.: "%temp%pointer_scan_address_0.PTR") for the pointer list file and click **OK**.

15. Wait until the process has finished.

16. Do a double-click to all addresses to pin these to the address list.

   ![](https://raw.githubusercontent.com/MartinKuschnik/FFXIV-Zodiac-Glass/master/doc/pics/mem_update_guide/addresses_after_first_pointer_scan.jpg)

17. Do another pointer scan for each other addresses you found by the ID search (all addresses without the P->xxxxxxx in the address list).

18. Now you should have all possible addresses. All should have the value of the ID of the current equipped weapon.

   ![](https://raw.githubusercontent.com/MartinKuschnik/FFXIV-Zodiac-Glass/master/doc/pics/mem_update_guide/addresses_after_all_pointer_scans.jpg)

19. Switch back to game and log out and in again with the same char.

20. Now have a look to the address list. Some addresses should have a different value now. You can remove these addresses over the context menu.

   ![](https://raw.githubusercontent.com/MartinKuschnik/FFXIV-Zodiac-Glass/master/doc/pics/mem_update_guide/addresses_after_first_relog.jpg)

21. Restart the game, login with the same character and reattach [Cheat Engine](http://www.cheatengine.org/) but **keep the address list**. Repeat this step until you have only one pointer (P->xxxxx) with the right weapon ID or skip this step if it is already the case.

    ![](https://raw.githubusercontent.com/MartinKuschnik/FFXIV-Zodiac-Glass/master/doc/pics/mem_update_guide/addresses_final.jpg)

22. Right-click to the pointer with the right ID an choose **Change record** and **Address**.

   ![](https://raw.githubusercontent.com/MartinKuschnik/FFXIV-Zodiac-Glass/master/doc/pics/mem_update_guide/edit_pointer_address.jpg)

23. **Fork** the project and enter the new addresse into the [Zodiac Glass/FFXIV/FFXIVMemoryMap.cs](https://github.com/MartinKuschnik/FFXIV-Zodiac-Glass/blob/master/Zodiac%20Glass/FFXIV/FFXIVMemoryMap.cs) (**HEX**) and [MEMMAP](https://github.com/MartinKuschnik/FFXIV-Zodiac-Glass/blob/master/MEMMAP) (**NOT HEX**) files. Normally only the base address should be different to the old address. Otherwise you have to subtract 8 from the last address (the Image below does it wrong).

   ![](https://raw.githubusercontent.com/MartinKuschnik/FFXIV-Zodiac-Glass/master/doc/pics/mem_update_guide/addresses_to_files.jpg)

24. Create a **Pull Request**.



_(This is a early version. Please give feedback to improve it.)_