# Melon Patch

<img src="images/icon.png" width="128" alt="Melon Patch icon">

A Quest app that adds a mod loader to your own copy of the game, with multiplayer built in. The patching all happens on the headset.

**[Download MelonPatch.apk](https://github.com/xavier162/melon-patch/releases/latest/download/MelonPatch.apk)** | **[Join the Discord](https://discord.gg/4aGQHS8sKF)** for help, mods and people to play with

## What you need

- **A Meta Quest.** I've tested it on a Quest 3.
- **Your own copy of the game from the Meta store**, installed and started at least once.
- **Developer mode turned on.** You turn it on for your headset in the Meta Horizon phone app; Meta asks you to register as a developer first, which is free.
- **SideQuest** or another way to install an APK. You need this once. After that, Melon Patch tells you when there is a new version and you tap to update.
- **Wi-Fi** if you want to keep your saves and mods.

## How to use it

1. Install the APK on your Quest and open **Melon Patch** from Unknown Sources.
2. Patch the game. **Keep my saves** uses wireless debugging: you type in a 6-digit code once. Leave **Never ask for a code again** ticked and you won't have to do that again.
3. Download your mods on the headset and open **Mods** in Melon Patch. It lists the mods it finds in your Downloads: install them one by one, or tick several and install them together. For files in another place, press **Choose files**.
4. Start the game. The first start takes a minute or two, longer than usual: leave the headset on and wait. After that it starts normally.

**To update:** press **Check for updates** on the start page. If there is something new, one **Update** button does it all, in the right order: Melon Patch itself, the mod loader in your game, then your mods. Newer mods in your Downloads count too. Melon Patch closes once while it updates itself: open it again and it goes on by itself. Your saves, mods and settings stay.

**In the game,** the Mods page tells you when a newer Melon Patch is out. For that, the game reads one small file from this GitHub page once each time you start it. It sends nothing about you. You can switch it off there: **Tell me about updates**.

**Public rooms** run through Epic's servers, so other players don't see your internet address. **Private rooms** connect you directly to the people in them, so only give your room code to people you trust.

**When the game gets an update:** press **Restore original**, update the game in the store, start it once, then patch it again. Your saves, your mods and their settings stay in Melon Patch and go back in by themselves.

**Don't uninstall Melon Patch while your game is not patched.** Your mods and saves are waiting in it. There is a second copy in the Download folder, and a newly installed Melon Patch asks if you want to use it.

**If you played in between,** there are two sets of saves. Melon Patch shows the date of both and asks which ones you want. The other set is kept in Download, and you can put it in later: **Debug log**, then **Other saves**.

## If it doesn't find your game

Press **Choose another game** and pick it from the list. Only games made with Unity 6 can be patched; for the others the list says why not. Melon Patch is made for one game, so in another one mods may do nothing, or the game may not start. Online games can ban you for changed files. **Restore original** brings the unchanged game back, but log-ins and saves that a game keeps outside its own folder are lost.

## What "Never ask for a code again" does

The Quest turns wireless debugging off by itself when it restarts or changes Wi-Fi, and forgets paired devices after 7 days. With this ticked, Melon Patch gives itself Android's permission to change protected settings and does two things with it:

- it turns wireless debugging on when it needs it, and off again afterwards if it was off before
- it switches the 7 days off. This counts for every computer you ever paired with this headset, not only for Melon Patch

**To take it back:** open **Debug log** and press **Ask for a code again**. That puts the 7 days back the way they were and gives the permission back. Do this before you uninstall Melon Patch, because the 7 days don't come back by themselves.

## Licence

Free to use, but not open source: please share the link to this page, not the file. See [LICENSE](LICENSE). The app has some open-source parts by other people; those are listed, with their source, in [OpenSourceParts.zip](https://github.com/xavier162/melon-patch/releases/latest/download/OpenSourceParts.zip).

By watermeloncat. Unofficial fan project, not made by or linked to the game's developer.
