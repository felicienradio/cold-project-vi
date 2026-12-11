Julia's Launcher 1.0.9: Noclip for story mode; 1.0.8: shops and mission doors open again with Every door opens; 1.0.7: shooting in the hospital wheelchair; 1.0.6: Spotify Radio, FixFSRVI on Radeon, a crash fix; 1.0.5: VODKA 0.5.5 and LarpCity 1.3.1-rc.4; 1.0.4: phone and vehicle fixes in Online (client 0.27.1); 1.0.3: a launcher frozen by its own Activity box fixed; 1.0.2: the test bench fixed and What's new up to date; 1.0.1: the Online phone, shared police, sharper picture settings and a test bench; 1.0.0: version 1 of the launcher, with real game pictures in the Online Shop and a lighter Online client; 0.5.16: Online messages in the game's own notifications, engines started on keyboard and mouse, other players no longer floating, chat translated and with real names; 0.5.15: playing together in Online: map points and a GPS, join a friend, money on the ground, emotes, PvP with deaths and respawn; 0.5.14: outfits in Online (/outfit), vehicles made the game's own way, Online messages in the game's HUD, and no more false Online disconnections; 0.5.13: VODKA by default on NVIDIA RTX cards (much faster in the city); 0.5.12: the mouse in the game's own menus (pause menu included) on LarpCity, and VODKA 0.5.1 (faster in the city); 0.5.11: keys set in Settings > Controls kept at the next game, and a smaller, centred logo on Home; 0.5.10: keys you can really change, on LarpCity and VODKA and on any keyboard (ZQSD on AZERTY), and a broken launcher folder repaired by itself; 0.5.9: real mouse and keyboard on LarpCity (choose how you play, leave a broken controller out) and the mouse in the Online menus; 0.5.8: Online vehicles and weapon sets tried the game's own way, edupode's cheats in story mode on LarpCity, and a Saves row in Settings; 0.5.7: Discord sign-in fixed when the browser is slow to open, the Home pictures back when their folder was a broken link, and in Online the character screen on every PC (cloud PCs like Shadow included) and players in a vehicle no longer invisible.

- MODS (story mode): Noclip, by Julia's Launcher on edupode's mod kit (GPL-3.0-or-later, source in its zip). Turn it on in Mods, then F11 in game: Z/W, Q/A, S, D move where the camera looks, Space up, Ctrl down, Shift faster; it flies the car you drive too and turns itself off if you die. For players stuck behind a door or under the map. Never loaded in Online.


- MODS (story mode): edupode's "Every door opens" took the lock off every door four times a second, also the doors the game holds open or is opening itself (shop entrances, doors a mission opens when you interact); they fell shut and could not be entered. The launcher now installs a fixed build (doors 1.0.1-vi.1, GPL-3.0-or-later, source in its zip) that only unlocks doors the game holds shut, each once. It replaces edupode's 1.0.1 by itself; a newer version from edupode is used as it is. The mod is never loaded in Online.


- LARPCITY (NVIDIA GTX and Radeon): in the hospital wheelchair (chapter 1), the left mouse button shoots again. With keyboard driving on, LarpCity treated the wheelchair like a car seat, so only X or W fired. Fix by OpenTurkishLarp (larp-turkce, GPL-3.0), in our LarpCity engine with the menu mouse. The engine is downloaded again once.


- FIX: a PC with less memory could crash at every start while the shaders were being built after 1.0.5 (out of memory). The launcher no longer asks for one shader worker per processor thread: the engine picks the count from your RAM.
- MODS: Spotify Radio by c4k3ss (MIT): your Spotify as a station on the car radio wheel, through the game's own audio. Mods page, story mode only. Needs the Spotify desktop app and Windows 11.
- RADEON: FixFSRVI by P2xe1 (GPL-3.0) is in our LarpCity AMD engine: with FSR frame generation on, no more cut-off bumper, smeared road or broken shadow under your car. The AMD engine is downloaded again once (134 MB).


- ENGINES: VODKA 0.5.5 (was 0.5.1): starts in about 10 seconds once its shaders are built (warm pipeline manifest), smoother mouse camera, fixes for crashes in the background and GPU "device removed", red smoke at night, dark faces after makeup, halos around water, and an option to hide the "Compiling pipelines" bar.
- ENGINES: LarpCity 1.3.1-rc.4 (was rc.3) for NVIDIA GTX and Radeon cards, with our mouse in the game's menus: 167 fixes (keyboard, mouse and controller, shaders, crashes, memory).
- The first start after this update builds part of the shaders again, once (a few minutes): let it finish.


- ONLINE (client 0.27.1): going back to the phone's home screen keeps the app you just left selected (it always went back to Messages).
- ONLINE: a vehicle made from the admin menu that drops into water or off a ledge is taken away and made on another side of you.
- TEST BENCH: the Shop is closed with Esc (it stayed open for the rest of the test), every phone app is opened, the test's hour and weather are no longer put back by the server's at once, and the self-test's teleport and ground checks are fairer and say more.


- FIX: on some PCs (seen on a Shadow cloud PC) the launcher could stop answering ("Not responding") while writing a line in its Activity box, whose window was held by another part of the launcher. That box is now left alone when it cannot answer, and during a test bench run; every line still goes to luz\logs\launcher.log.
- TEST BENCH: when the window freezes, the test writes down what it is doing every 30 s while it lasts, and which part holds the Activity box.


- TEST BENCH: the game is started only while the test runs (a start left waiting could open an ordinary game with its questions once the test had given up), no Online message box during a test, and when the launcher's window freezes the test writes down what it was doing.
- The launcher now keeps its log in %LOCALAPPDATA%\VIctory\luz\logs\launcher.log (2 MB, one older copy), written at once from every part of the launcher.
- WHAT'S NEW: the list in the launcher (and the line at the bottom of Home) is up to date again: it still showed 0.4.6.


- ONLINE (client 0.24.0 to 0.27.0): a phone on F4 (messages, contacts, map, bank, races, shop), private messages and payments between players, races. Other players hold their weapon. The GPS puts a waypoint on the game's own map. Shared police: your wanted level is seen by the others, the server tells everyone at 2 stars, and a player who kills a wanted player in PvP gets 1,000 $ a star. On a Shadow PC a drawn mouse arrow shows over the game's menus.
- ONLINE: when the server is in maintenance, the launcher says so instead of offering JOIN, and players already in the city are told and taken out.
- GRAPHICS: DLSS is kept by the presets on NVIDIA, a Sharp preset (native/DLAA), every upscaler mode, sharpening and output resolution in Settings > Graphics. The preset is picked for your PC from the measured games of every player. A step sets NVIDIA's shader cache to unlimited.
- CONTROLS: AZERTY (ZQSD) and QWERTY (WASD) key presets for LarpCity and VODKA; "Back to the default keys" takes your keyboard's set.
- TEST BENCH: "Lancer essai.cmd" in the launcher's folder plays the Online by itself, films it and sends the video, pictures and logs to the admin panel, so bugs can be found without a player testing by hand.


- VERSION 1: Julia's Launcher reaches 1.0. The story mode runs on VODKA 0.5.1 (NVIDIA RTX cards) or LarpCity 1.3.1 (GTX and Radeon cards), with mouse and keyboard, your own keys, the mouse in the game's menus and the save library. The Online is still being built: the server is open to testers only for now.
- ONLINE (client 0.23.0): the Shop gets the game's real pictures. An admin types /studio and the client takes a photo of every vehicle in the game (the vehicle is made in front of the camera, photographed, then taken away) and sends it to the server; every player sees the new pictures without restarting.
- ONLINE: the client's window over the game works less: it redraws only when something changes, puts itself on top once a second instead of 33 times, and rests while it shows nothing. Fewer frames lost on processors with few threads.

- ONLINE (client 0.22.0): chat, players joining, money and server messages now show in the game's own notifications instead of our box and the subtitle line (our box only shows while you type, T). On keyboard and mouse, the engine of the vehicle you sit at the wheel of starts by itself (the game's start needs a pad's sticks). Other players' characters no longer stand a metre in the air. On the server: the chat shows real names instead of #1, #2, and every message is translated into your launcher's language by our own LibreTranslate (/translate off to turn it off). None of it tried in the real game yet: tell us what works.

- ONLINE (client 0.21.0), playing together: admins put places, shops, meeting points and respawn points on the map (/point add), everyone lists them with /points and is guided by /gps <place or player> (distance and direction in the game's HUD). /join <player> asks to join a friend, who answers /accept or /decline. Money dropped by an admin shows on the map and is picked up with E when you stand on it; E by a shop point opens the Shop. Emotes from the game's own scenarios: /e sit, dance, smoke, wall, drink, phone... (/e stop), seen by the players around. PvP (admins: /pvp on|off): a hit on another player lowers their health in their own game, deaths are told in the chat with who did it, and you get back up after a while (at the nearest respawn point). Admins can also set off an explosion by a player (/explode). Player names on the map are not possible yet. None of it tried in the real game yet: tell us what works.

- ONLINE (client 0.20.0): type /outfit in the chat (T) to wear the next of 353 of the game's own outfits for Jason and Lucia (/outfit prev, /outfit random, /outfit 12); other players see it. The shop and admin menu make vehicles with the game's own vehicle cheat (chiev-vi by Lechefdev). Chat, players joining, money and kicks show in the game's subtitle line (as ScriptHook VI by modpapi does). A Windows error (997) no longer cuts the line twice a minute. None of it tried in the real game yet: tell us what works. Outfit names from Menyoo DX12 (MIT, joeplenty).
- The admin panel now sees which engine your launcher runs (VODKA, LarpCity NVIDIA or AMD).

- VODKA BY DEFAULT ON NVIDIA RTX: VODKA 0.5.1 is now the engine of every NVIDIA RTX card. On a test PC (RTX A4500, 8 threads) it ran at about 26 FPS against 15-18 with LarpCity, and its slowest moments at 20 FPS against 11, while still capped at 30. GTX and Radeon cards stay on LarpCity, and an engine you picked yourself in Settings > Engine is kept. Its shaders are built at the first game: a few drops at first. On VODKA the mouse in the pause menu and DLSS frame generation are not there yet.

- MOUSE IN THE MENUS (LarpCity, NVIDIA and AMD): press Esc and the mouse pointer shows in the game's pause menu, its tabs and lists, and its dialogs. Point at an item to select it, left click to pick it, right click to go back, the wheel moves up and down, the side buttons switch tabs. Ported from Darner (GPL-3.0). The engine is downloaded again once (133 MB): LarpCity 1.3.1 with only this change; its source is on github.com/felicienradio/larp-amd.
- VODKA 0.5.1 (NVIDIA RTX, optional): skuza's new version, up to 27 % more FPS in the city when the processor holds the game back, and fixes for crackling sound and uneven frame pacing. Its shaders are compiled again once.

- CONTROLS: the keys you set in Settings > Controls are kept. On the first game after 0.5.10, its one-time conversion of older keys also ran over the keys you had just set and swapped them on AZERTY (Z with W, A with Q), so they looked not saved. Keys set from now on stay as you set them; if yours were swapped, set them again once.
- CONTROLS: the page now shows the keys as they were really saved, and a key file that cannot be written is noted in the launcher's log.
- HOME: the GTA VI logo is smaller, and JULIA'S LAUNCHER is centred under it.

- CONTROLS: the keys you set in Settings > Controls are now the keys the game uses. The page named letters by their place on a US keyboard, but the engines read the letter printed on the key: on AZERTY, pressing Z set W. Letters are now taken as your keyboard prints them, and the default keys follow your keyboard (ZQSD on AZERTY). Keys you set before are converted once.
- CONTROLS: VODKA now uses your keys too (it reads its own bindings.ini, which the launcher now writes), and "Play with: Controller" turns its mouse and keyboard off.
- CONTROLS: more keys to change: interact, focus, walk, handbrake, horn, headlights, radio; F1-F12, the numpad and punctuation can be used.
- SETUP: on some Windows 11 PCs the launcher's folder (%LOCALAPPDATA%\VIctory) was a broken link Windows refuses to open, so the engine could never be downloaded ("larp engine: Not done", "Build VIctory first"). The launcher now takes such a link away by itself (never what it points to), or puts the engines in another folder. A failed engine download is now in the error report.

- CONTROLS: mouse and keyboard now really play on LarpCity. The launcher still sent the old engine's mouse switch, which LarpCity does not read, so the game stayed on "whichever is used", where a controller that is touched, or a broken one holding a button, takes the game from the mouse and keys. Settings > Controls now has "Play with": Mouse and keyboard (always, even with a controller plugged in; the game shows the keys), Whichever I use, or Controller. Click in the game once it has loaded to let it take the mouse.
- CONTROLS: "Leave my controller out": the game reads no controller at all, even plugged in, for a broken one (a stuck button, a stick that drifts).
- ONLINE (Online client 0.18.0): the mouse works in the character screen, the F2 menu and the Shop: the wheel moves, left click takes, right click goes back, the side buttons change the Shop's category.

- ONLINE (Online client 0.17.2): vehicles (the Shop, the admin menu, players' cars) are now asked of the game the way Script Hook VI does, with the request it checked in game; the game refused the old one. If a vehicle still does not appear, the Shop gives your money back as before.
- ONLINE: weapon sets: the server now reads, 5 seconds after a set is given, which weapon you really hold, so the sets that give nothing can be found and taken out.
- CHEATS: edupode's trainer (Julia's Trainer Mod Loader 1.10.0) is now put in LarpCity's mods folder too, in story mode only (never in an Online game). Its key is chosen by the trainer itself (F8). Being tested: tell us what works.
- SAVES: Settings has a "Saves & save library" row that goes straight to your saves and the save library (they were at the bottom of Engine & hardware).

- SIGN-IN: signing in with Discord could finish in the browser and never in the launcher ("Salut ...! Go back to the launcher", and the launcher still asked to sign in). It happened when the browser took more than 2 seconds to open the page; the launcher now waits for it, even if opening the browser hangs, and writes what went wrong in its error report.
- HOME: on some Windows 11 PCs the launcher's picture folder (VIctory\portal) was a link to nowhere, and Home had no slides or tiles. The link is taken away (never what it points to), or a folder in %TEMP% is used.
- ONLINE (Online client 0.17.1): the character screen did not open on some PCs (cloud PCs like Shadow): Windows did not report the game as being in front, so the screen, the chat (T) and the F keys stayed off and you walked straight into the city. The screen now opens and shows anyway, and your character is held still from the moment you are in the city until you choose.
- ONLINE: a player whose vehicle the game cannot make yet was not shown at all: they are now shown on foot where they are.

- ENGINE: LarpCity 1.3.1 (release candidate 3) in place of 1.3.0, for NVIDIA and AMD cards: its fix for the frame rate collapsing on cards under 10 GB is on, and F10 has "Recommend settings for my PC". The first start after updating is slower once (the engine prepares its shaders again for the new larp.exe); the next ones are back to normal.
- PERFORMANCE: the game is held back by the processor on every card (LarpCity's own finding: about 20 to 30 FPS from an RTX 2070 to an RTX 4090). On a PC with 8 threads or fewer, or a slow processor (cloud PCs like Shadow), the launcher now takes work off it: objects drawn a little less far and shorter grass (fewer things to draw each frame), no crash-diagnostic data, the shader compilation no longer competing with the game for every thread, and a faster texture lookup. Only while settings are automatic, and only where you have not changed them (F10 to change them).
- REPORTS: session reports show the FPS in play and how busy the card is with LarpCity (they always said "not enough").

- ONLINE (Online client 0.17.0): CREATE YOUR CHARACTER like on a FiveM server: first name, last name, date of birth and look, then "Create and enter the city". Each character keeps its identity, its look and its own save; pick it again next time and you come back as it. The look of the character you play can be changed on the character screen.
- ONLINE: the character screen no longer lets you into the city without a character: only ENTER THE CITY does (Esc on the first page used to). It waits for the game's loading screen to end, and it covers the whole game, like a loading screen, while the game's camera cannot show your character.
- ONLINE: the character you look at is now really made in the game, where you stand, and you become it when you enter the city (changing the character did nothing before). If the game refuses, the other players still see you with that look.
- ONLINE: new keys, away from the engine's own (F5 to F10 also opened LarpCity's menus and FPS panel): F1 Shop, F2 admin menu, F3 players, T chat.
- ONLINE: vehicles are tried by themselves in the background (one appears in front of you for 6 seconds, then goes) to find out why the game does not make them yet.

- ONLINE (Online client 0.16.0): a real SHOP on F10, or LB+RB on a controller: the whole screen like a pause menu, in the launcher's look, with your money, Vehicles and Weapons tabs and a card for each item. Press Enter (A) twice to pay. When the game cannot make the vehicle, the server gives your money back by itself. Weapon sets are shown as "Soon": they are not sold until they work in game.
- ONLINE: the chat (T), the server's messages and the players list (F6) were not shown at all: they are back, and above the minimap.
- ONLINE: your Online money is shown in the status line and in the Shop. It no longer goes into the wrong game counter (it read 34 464 instead of 100 000).
- ONLINE: the F7 menu is smaller and stays above the minimap.
- ONLINE: the arrival screen waits until you are really in the city (it opened over the loading screen), and Play opens the character choice on the character itself: a second Enter no longer skips it.
- ONLINE: controllers work in the arrival screen, the F7 menu and the Shop (cross or left stick, A, B, LB/RB).
- ONLINE: dying in noclip stopped the game: noclip now turns off when you die. Admins and moderators are no longer kicked for "impossible moves" while in noclip.
- EPIC MOMENTS: screenshots are taken after 5 minutes of play, then every 8 minutes (3 per game), even in story mode.

- ONLINE (Online client 0.15.1): money is worth something now. A daily bonus at your first arrival of the day, and pay every 10 minutes you spend moving around the city. Your money is the game's own money counter.
- ONLINE: F7 opens the SHOP for every player: buy a vehicle (it appears in front of you) or a weapon set (being tested). The price is taken first and given back if your game cannot do it.
- ONLINE: the character screen offers every person of the city seen by any player, shared by the server.
- ONLINE: the chat, the typing line, the players around and the status line have the launcher's look, like the menus.

- ONLINE (Online client 0.15.0): arriving in Online now works like GTA Online. The game's own camera turns to your character, who stands on the right, and a menu in the launcher's look opens on the left: PLAY, then the character screen. Go through your own characters (another one restarts the game with its save), every person of the city seen so far (your character changes live and the other players see you like that; your save does not change), or make a new one. ENTER THE CITY lets you go. SETTINGS has the launcher's settings.
- ONLINE: the F7 admin menu has the launcher's look too.
- ONLINE: players were dropped a few seconds after arriving (the long teleport to the Online spawn). The server now waits 20 s for the connection to come back, and the game keeps trying for 20 s.
- ONLINE: the game commands the Online needs (the game's notifications, the camera, changing the character) are tried by themselves in the background, protected: one that crashes a game once is never tried again, anywhere. Nothing for players to do. Chat and server messages go into the game's own notifications once this works on your game.
- HOME: the ONLINE tile now shows how many servers are open and how many play on them, or "Servers closed" (it showed the number of people on the site).
- REPORTS: session reports now include the Online client's log.

- LOOK: the whole launcher now has one GTA VI console look: a plum night under a Leonida sunset, square pink buttons, big italic titles. The top bar is gone: every page has a title bar with BACK (Esc or B), Home opens everything. The real GTA VI logo replaces Julia's logo everywhere, the program, shortcut and installer icon included. The new VI colours are set once for everyone (Settings > Launcher > Colours to change them back).
- SETTINGS: a new Settings screen laid out like a game's pause menu: Graphics, Engine, Controls and Launcher on the left, each setting changed with Left / Right, its explanation below. Mouse, keyboard and controller (LB / RB change the category).
- CONTROLS (in Settings > Controls): the Xbox Series, DualSense (PS5) and DualShock 4 (PS4) controllers are now drawn like the real ones. With LarpCity, whose buttons cannot be changed, the controller is still shown with what each button does.
- VODKA (NVIDIA RTX only, optional): skuza's VODKA engine (GPL-3.0, a LarpCity larp fork, first on PortWatch) can now run the game instead of LarpCity: Settings > Engine > Engine. Downloaded and checked the first time it is picked; it uses LarpCity's D3D12, DLSS and FSR files.
- EPIC MOMENTS (optional, off by default): turned on in Settings > Launcher, the launcher takes the game's window when the FPS climb well over your usual (three at most a game) and keeps it in Pictures\Julia's Launcher\Moments. Signed in with Discord, it is also shared on vi.felicien.xyz, marked as an epic moment with its FPS.
- SITE: vi.felicien.xyz has the launcher's new look and the GTA VI logo.