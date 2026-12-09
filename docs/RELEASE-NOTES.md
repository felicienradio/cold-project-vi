Julia's Launcher 0.4.20: Online's time of day and weather are the same for everybody, players run and sprint, a kicked player dies before leaving; 0.4.19: Online vehicles drive like real cars, a kicked player leaves the game, new accounts start at $0; 0.4.18: Online comes back by itself after a drop or a server restart; 0.4.17: Online no longer stops after a minute; 0.4.16: Online shows the game again, in your language; 0.4.15: the shader cache really leaves C:; 0.4.14: Online accounts, your money kept by the server; 0.4.13: a fix for the white ONLINE window on a scaled screen; 0.4.12: your games' FPS are measured again; 0.4.11: the shader cache follows the drive you picked; earlier versions: github.com/felicienradio/cold-project-vi/releases.

- ONLINE (Online client 0.10.0), now through the game's own commands: the time of day and the weather are the server's, the same for everybody (admins can set them for all). Other players run and sprint when they do, instead of always walking. A player kicked or banned dies in game (the game's own death screen) before the game closes. The names of these commands come from ScriptHook VI's NativeDB by adraenor (CC BY 4.0), now in the credits.

- ONLINE, vehicles (Online client 0.9.0): the other players' cars are now driven by the game's own physics (wheels, suspension, slopes) and only steered back onto where the player really is, instead of being placed again every frame. Your car is sent from its centre, not from your seat, so it no longer looks shifted. When someone gets out, their car stays parked where they left it for a minute instead of vanishing, and they take it back if they get in again. Your way of moving (walk, run, sprint, jump, driving) is now sent too, for the animations to come.
- ONLINE: a player kicked or banned by an admin now leaves the game a few seconds later (before, they stayed in a story game on the shared save); the launcher says why. The boxes drawn over the game (chat, F6) are switched off: everything shown in game is to go through the game's own HUD once its commands are known.
- ONLINE: new accounts start with $0 instead of $5,000.

- ONLINE: when the connection drops or the server restarts, the game now comes back on the server by itself within a few seconds, without leaving the game. The launcher must stay open: it asks for a new ticket for the game (Online client 0.7.0). After a ban or a kick by an admin, nothing comes back.

- ONLINE: the game stopped about a minute in (error -1073741819). The Online client's box crashed drawing an empty text, the distance of a player whose position is not known yet. Fixed in the Online client 0.6.2.

- ONLINE: the game stayed a white window with its picture in a small box at the bottom left, and never reached the city. larp draws the game in the first visible window of the program, and the Online client's chat box (topmost) was taken for it. The box (Online client 0.6.1) now only appears once you are in the city, and goes away completely when it has nothing to show.
- ONLINE: the game was in the language of whoever shared the starting save. Your own game settings (language, subtitles) from the story are now used.
- NVIDIA: 'device removed' crashes (-2005270523) come from the driver's shader memory (512 MB) filling up. Setup has a new step, 'Bigger shader memory in the NVIDIA driver', that sets 2048 MB for larp.exe (LarpCity's own nv-profile; Windows asks for permission).
- Setup no longer shows the old build-from-source steps (Rust, Visual Studio, Build VIctory, Belobug's AMD engine): their buttons could only fail since larp became the only engine.

- Storage: after "Move to another drive", an engine shader cache could still stay on C:. It was only moved when the launcher opened, so not if the game was already running, and an empty folder left on C: kept it there for good. Now it is moved after each game too, and an empty leftover no longer counts. Nothing is compiled again.

- Online, next step: each player now has an account on the server, kept between games: your money (5,000 $ to start), your play time and where you left off. F6 shows your money beside the ping (Online client 0.6.0). Money is not spent in game yet: this is the base the jobs, shops and rewards will build on.

- ONLINE: on a screen scaled to 125 % or 150 %, the game could stay a white window with its picture small in a corner. The Online client (0.5.1) no longer makes its own window before the game's, which kept the game from choosing its scaling.
- If the launcher closes on its own, what happened is sent to us at its next start, so we can fix it without asking you for files.

- FPS: since LarpCity's engine (0.4.8), the launcher no longer read your games' FPS from its log, so "Your last game" and the website's real figures stayed on the old engine. Each game of 3 minutes or more is measured again, and the website now shows LarpCity's games only.

- Storage: after "Move to another drive", the shader cache of the engine stayed on C:. It now follows the drive you picked: an old one is moved there once when the launcher starts, and the shaders are kept, nothing is compiled again.
- Online client 0.5.0: other players glide smoothly instead of jumping at every packet, the same at any FPS, and take much less bandwidth once the server is updated.

- ONLINE no longer starts the game as if for the very first time (a long white window): it now uses the same game storage as story mode, as it already did for the shaders and pipelines. Nothing is compiled again; your story saves and the online saves stay apart.

- Online, next step: the launcher now carries the Online client that runs inside the game (put beside larp for an ONLINE game only; a story game is untouched). In game, T opens the chat and F6 the players; the Online tab shows what the client is doing while the game runs. Online stays closed for now: follow the Discord.
- Radeon: frame generation can now be the AMD driver's (AMD Fluid Motion Frames) instead of FSR's 2x, which draws a dark patch on the road in front of a driven car on Radeon cards. Pick it on Play: Off, AMD driver or FSR 2x.
- The game's window is called "Julia's Launcher - GTA 6" and shows the GTA VI icon in the taskbar and Alt+Tab.
- Credits: larp (LarpCity) and worldsmith by worldsmithh, whose game addresses and methods Online uses.

- One engine from now on: LarpCity's larp v1.3.0 (github.com/larpcity/larp, GPL-3.0), its NVIDIA package or its AMD package on a Radeon card, picked by your card (or by you on Play and Hardware & ID). The edupode and Belobug engines are gone.
- It downloads once (133 MB, checked against LarpCity's official SHA-256). Its first start prepares the shaders (10-30 minutes), then it starts in seconds. Your saves stay where they are.
- DLSS by default on an NVIDIA card, FSR on the others; LarpCity's F10 menu and its trainer are on. Settings > Controls now writes LarpCity's own controls.ini, the same file as F10 > Controls in the game; your larp-amd keys move over once. Pad button remapping is not in LarpCity, so the Controller tab is hidden.
- Linux: no new package this time; the 0.4.7 one stays the Linux download for now.

- Online, first step: a new Online tab (and ONLINE on Home, beside STORY MODE) lists our servers, open or closed, how many players are on each and who, and the ping from your PC. JOIN starts the game on that server once Online opens: it is closed for now, follow the Discord.
- Online keeps its own folder: your story saves are never touched. It starts from a save just after Chapter 1 (thanks edupode).
- Discord shows the GTA VI logo while you are in the launcher or in game.

- The controller buttons you set in Controls now work in the game, on Xbox, PS5 and PS4 controllers: larp-amd downloads once more (128 MB) with them, checked as before.

- A new look, Leonida night: night navy and one cyan, the pages as tabs in a bar across the top, and Home made over: the picture across the whole window, the title at the left, PLAY and your engine in a dock at the bottom beside your last game, what's new and the community. It opens once in this look; the other themes stay in the Theme menu (top right).
- Controls (it was Controller): change your keys, mouse buttons and controller buttons right in the launcher. Click an action, press the new key or button: saved at once, used at the next game. With pictures of your keyboard (in its own layout, AZERTY too), your mouse and your controller.
- Xbox, PS5 and PS4 controllers each have their own buttons, and the one plugged in is recognised. Keyboard and mouse work now; larp-amd uses the controller's buttons from its next update.
- New icons, and fixes: the console buttons of Saves, the corners of the Discord band, «0 GB VRAM» on shared memory, greyed buttons readable again.

- larp-amd is faster: our version adds 42 performance improvements from LARP (LarpCity) to larp-amd 4.6.1, less work for the graphics card and the processor. It downloads once more (127 MB), checked as before.
- The website's FPS page (vi.felicien.xyz/#fps) is made over: filters, the key figures (average, max, min, 1% low), FPS over time, how the PCs spread, comparisons by card, preset, upscaler, frame generation and more, in real graphs.
- To fill it, each game now sends the settings it really ran with (resolution, render scale, upscaler and its mode, frame generation, console, FPS cap) and its average, max, min and 1% low FPS.

- How many FPS on a PC like yours? The website (vi.felicien.xyz) now has an FPS simulator and the real figures: median FPS, how the PCs spread, by series and by graphics card, from the players' own games.
- To make those figures, hardware and FPS sharing is now on by default (no name, no IP; never logs, settings or paths). You are told once and can turn it off there, or any time in Settings > Engine & hardware. A player who had answered Don't ask again stays off.
- Games on larp-amd (Radeon) are now measured too: until now only the edupode engine's FPS counted.

- A Discord account is now needed to use Julia's Launcher: sign in once with Discord when it opens (the browser opens Discord, then come back). It stays signed in; signing out brings the sign-in screen back.
- Home puts the community first: a Discord band under the picture (join the server, share a screen, the live chat, who is signed in and how many players are online), a Discord button beside PLAY, and the latest screens in two rows of three with Share mine.
- A new logo, Julia Launcher: in the launcher, as its icon, and on the website and its panel.

- The launcher, the website (vi.felicien.xyz) and its panel now share one look: Leonida is made over in the portal's style (neutral greys, one pink accent, small corners, lighter titles). It opens once in this look; the other themes stay in the rail's Theme menu.
- Home: a row of the latest screens shared on the website. Click one to see it full size; See all opens Community, On the website opens vi.felicien.xyz.
- Home's pictures are a backdrop only: no more title or caption over them.
- The website is in English, French, Spanish and German, with a guide from download to PLAY.

- Community (the new people icon in the rail): the players' screens, shared saves and a live chat, from the portal at vi.felicien.xyz. Import a shared save in one click (yours are copied aside first); like, report, or delete your own.
- Sign in with Discord (Community) to share a screen or your save and to write in the chat; reading needs no account. Share my save now goes to the portal.
- Discord shows "Playing GTA VI · In game" (Rich Presence) while you play, and the game's window is called GTA VI instead of Americas (taskbar, Alt+Tab, Discord).
- Home: a slideshow of GTA VI pictures with slow zoom and crossfades, how many players are online, and news from the portal; the launcher's look animates more smoothly.
- Errors, reports and hardware now go to our own server (vi.felicien.xyz) instead of a borrowed one. The launcher tells it every minute that it is open (and whether a game runs) to count the players online: no name, no IP kept.
- A new interface, made for GTA VI: a Home page with PLAY, the official trailers and what is new, a rail of icons at the left and every setting under Settings.
- Settings > Graphics: larp-amd's picture made simple (quick preset, console, AMD FSR and its quality, frame generation, the FPS cap, textures, anti-freeze, mouse and keyboard), no file to edit.
- Settings gathers Graphics, Game & presets, Performance, Engine & hardware, Shaders and Setup as tabs; Controller, Updates and Help have their own place.
- A new look, Leonida (a sunset, hot pink and mint), the default once; the other themes stay in the rail's Theme menu.

- A third engine beside edupode and Belobug's: larp-amd by iceboerg00 (https://github.com/iceboerg00/larp-amd, GPL-3.0), larp's fork tuned for Radeon RX 6000, 7000 and 9000. Setup downloads commit 6b5c936 (amd-4.6.1) and builds larp.exe once into engines\larp.
- Not picked by the player, the engine is the best for the card: larp-amd on a Radeon card, edupode on the others. A player who picked an engine keeps it; one the launcher had moved to Belobug's on its own goes to larp-amd. Two early ends of edupode on a Radeon now move it to larp-amd.
- larp-amd reads its own LARP_* switches (game, cache and data folders, output size, 60 FPS, borderless, language); its cache is apart (cache-larp), the saves are shared. Its shaders are made at its first start, so Setup's preparation and the pipelines before and after a game are skipped. Series X from 12 GB of video memory, Series S below, as larp-amd's own launcher.
- With larp-amd, F10 is its graphics menu and F9 its FPS; the edupode engine's frame generation and F8 cheats are not used with it.

- The save editor (Hardware & ID > Edit saves) is Xbox Game Trainer 1.6.0 and F8 is its DLL, both taken from its latest release when the launcher was built (by edupode, https://github.com/edupode/Xbox-game-trainer).
- What this is: pick any value in Everything and the editor says what it is (the clock, a character's bars and skills, the money, an inventory item, a car's record...), what kind of value it holds, which part of the save and tab it belongs to, and how to find out safely when nobody knows yet (compare two saves). About 100 of the save's keys and 20 of its parts explained, plus the 513 names the editor knows.
- Six languages: the save editor and Xbox Game Trainer's own window in English, Portuguese, French, Spanish, German and Italian, picked from a menu at the top right.
- FPS for the players' averages (Hardware & ID, sent only with hardware sharing on): the launcher now notes every 2.5 seconds whether the game's window is in front and the PC on mains power, and the log's FPS lines of time it was not (the game alt-tabbed or minimised, a laptop on battery) are left out of the game's median. Nothing else changes in how it is counted; a game never seen in front counts as before.
- No engine change since 0.3.60.

- The save editor (Hardware & ID > Edit saves) is Xbox Game Trainer 1.5.0 and F8 is its DLL, both taken from its latest release when the launcher was built (by edupode, https://github.com/edupode/Xbox-game-trainer).
- Everything: every value of a save (about 160,000 on our test saves) in a tree you can search, with the game's hashed names shown where the editor knows them (513 names, such as bank_checking). Change a value, copy or remove a list item, undo; the changes are written with the tabs' own by Save changes, after a copy of the save.
- Compare with another save: every value that differs between two saves; a double-click jumps to it. The way to find what a mission or a purchase changes.
- New save from this one: a new slot (a free one of SARC0001 to SARC0014) made from the open save, with a title and, if the box stays on, every tab at its most; the original is not touched. Made and checked against the format the engine writes (folder, header, manifest); not yet loaded from the game's menu by us: tell us if it does not show there.
- F8 cheats as in 0.3.60, made by edupode: no other launcher has cheats or a save editor built in (money up to $50,000,000 kept in saves, invincible, infinite ammo, any vehicle or weapon, teleports, chaos and the rest).
- The engine is the edupode engine, our own, based on VIctory (Marvisak's repository was taken down on 1 Dec 2026); no change to it since 0.3.60.

- More FPS outdoors on every mode: the copies into the card's memory and the sending go to a thread of their own (VICTORY_SUBMIT_SPLIT), and texture refreshes make memory read-only with the shared lock let go (VICTORY_PORT_GUARD, renderer port 6). Both from sixmoon 845f2d3, with credit to Biskwit, Belobug and trustno1-coder (GPL-3.0). On the outer deck, a player's own settings, RTX 5070 Ti Laptop, no frame generation: 46.9 -> 44.6 ms a frame with the first, 46.1 -> 43.3 with the second. Off under Wine (Linux). Two faults in them found while testing and fixed (a write lost when a refresh raced the guard, and a crash when a fault took no lock).
- The memory watch's journal read in batches and the sweep of guarded memory every 15 s (Leila's ports): the median frame about 1 ms faster in two alternating pairs of runs, pictures right.
- Lists of what waits for the card in several queues, one per thread (VICTORY_RETIRED_QUEUES, 16 by default): 4.5% of the submitting thread was waiting for one lock, some 20,000 times a frame.
- 4-6 GB cards: the budget planned with keeps 512 MB of headroom on cards under 7.5 GB (from Darner aa2bd4b, DonatelloCANNCAN); the buffers the CPU writes for the card stay in the PC's memory on 2-8.5 GB cards (VICTORY_UPLOAD_PC), since with Resizable BAR NVIDIA's driver put them in the card's own; texture views no longer ask for levels a cut-down copy has not (the "device removed" with VICTORY_TEXTURE_MAX=256 on an RTX 3050 Laptop, after Darner e3dc83a). Opt-in: VICTORY_RESIDENCY_PRIORITY (Darner e3dc83a) and VICTORY_TITLE_AFFINITY (the title's busiest threads on the fast cores of processors with two kinds, Darner e3dc83a).
- The shader cache deletes, on a thread of its own, translations nothing used for 21 days of the cache's own use (VICTORY_SHADERS_KEEP_DAYS; 0 keeps them all): every new build and setting wrote its own beside the old ones, 78,000 files and 2.8 GB after a week.
- Save editor (Hardware & ID > Edit saves) is Xbox Game Trainer 1.4.0: each character's levels, capacity bars, skills and specials, weapons and ammo, the wardrobe, garages and car upgrades, challenges, awards, stunts, the 62 cheats, collectibles, map places, robberies, hoops, gyms and the compendium, based on Save Garage by NotHGM (GPL-3.0). An edited save loaded in the game on our test.

- F8 is Xbox Game Trainer 1.3.1 (by edupode, https://github.com/edupode/Xbox-game-trainer), taken from its latest release when the launcher was built; 0.3.58 carried 1.1.1 (test 2).
- MONEY (PLAYER): type an amount and press Enter (a minus takes money away), or +$1,000,000. The cash goes into the character's pocket at once, through the game's own inventory record; the HUD shows the new figure at the next pickup or load. The game cuts a pocket to $20,000 when a save loads: the trainer lifts that limit when the game starts (before a save loads), to $50,000,000 a box (the game adds money in 32-bit numbers: higher limits made the bank show a negative account limit). Seen in a game: $320,000 in the pocket and $982,480 at home loaded back. Load such a save with F8's DLL in (the launcher's default): without it the pocket goes back to $20,000.
- New in F8: explosion ahead, blow up the cars around, pop the heads around (a fireball now; close by it kills you too); never fall over, invisible, breathe under water, super jump, heal fast, drunk, no gravity, everyone ignores you, dry off, call off the police reports; bulletproof tyres, the car repairs itself, faster car, unbreakable car, car always clean, make this car yours, unlock the cars around; bodyguards, people run from you, put out the fires around; GO TO PLACE starts with the home mailbox, the home safe and a product stash.
- Seen working in pictures: money, drunk, explosions, blowing up the cars, putting out fires, invisible, super jump. The others ran without errors and are still to be seen clearly.
- Xbox Game Trainer's own launcher (XboxGameTrainer.exe) also has a save editor (pocket and home cash of each character, JSON export and import, a copy before every change); it is not in Julia's Launcher.

- Linux and Steam Deck: the release has a Linux zip (and an AppImage) with Julia's Launcher for Linux, a native window that finds Proton (Steam's, GE, CachyOS) or Wine, keeps its own prefix and starts the same Windows engine with a mode's settings; the settings that are slow or break under Wine are set apart for it (see linux/README.md). Not yet played on a real Linux PC by us: tell us how it runs.
- 1440p, 2K and 4K: the game kept its own 1920x1080 whatever was chosen. Now the engine writes the chosen size into the game's settings and the launcher starts it as the Series X for those sizes, whose memory for the screen is laid out for them (on the Series S profile 1440p and 4K stopped at start, out of the game's own memory for the screen). Checked: 4K at about 18-19 FPS at home on our test PC, the game's screen 3840x2160. 8K stays at 1080p for now.
- The AMD alternative engine (Belobug's, GPL-3.0): its repository was taken down on 1 December, so Setup now downloads the same commit (4eb6cfdf) from public copies that still hold it. If none answers, the log says to use the edupode engine, which runs on Radeon cards too.
- Advanced Tweaks: VICTORY_ASK_FIRST (each frame's question to Windows about written memory begun on a thread of its own, from the NVIDIA build), VICTORY_BATCH_TRUST (passes that write nothing no longer cut indirect draw lists, from jaxe) and VICTORY_SCRATCH_CHUNK_KB (command scratch blocks, 1024 recommended, from jaxe). On our driving route, the three together: 18.5 FPS against 17.0 and 16.1-17.2 in the base runs. Off unless you turn them on.
- Fixed: a texture copy past its destination's edges, and the stats panel larger than the window, stopped the game at start with a large output ("a host command list did not close").
- The launcher's texts name the game's files neutrally.

- Every mode in two versions (Play page, beside the mode's description): 1 as it was, the most FPS; 2 smoother. Version 2 leaves memory the game writes over and over open for 15 ms instead of closing and reopening it each time (VICTORY_GUARD_HOT=15). On our route test (house, the avenue on foot, driving, the bridges; every mode run as the launcher starts it) version 2 had fewer and shorter stutters in four of the five modes (Fastest: 2 against 8, the longest 194 ms against 568; Sharp: 2 against 6, the longest 220 ms against 1,389; Ultra Low 4 against 3), with no crash in any of the 10 runs, and the FPS stayed within the spread of the runs. Also on Belobug's AMD engine. Version 2 counts apart in the FPS stats (Hardware & ID).
- Advanced Tweaks (Custom): more steps for every value (world 378p-1080p, textures, buffers, batches), FPS clock 30/40/45/60/120/none, graphics quality in one choice, people and traffic as a slider. The engine's switches: first the ones every preset needs for good FPS (on; turning one off shows a red warning and waits 5 seconds), then the others, each with what it does, the value we recommend and how far it has been tried (numbers as a slider with a number box). Profile codes carry them and still set nothing else.
- Save library (Hardware & ID): keep any number of saves, tick which are in the game (one per slot) and pick one for the next game. Your saves are backed up before each game, and what you save comes back to the library after it. Nothing changes until you use it.
- F8 cheats as always. They are now Xbox Game Trainer (by edupode, https://github.com/edupode/Xbox-game-trainer), a DLL the launcher puts beside the engine before each game; the same trainer also runs on other VIctory builds.
- Output resolutions (Play page): 1080p, 1440p, 2K (2048x1152), 4K and 8K (7680x4320, experimental: a 16 GB card or more, and the preset's scale on top). Belobug's AMD engine stays at 1080p at most.
- Fewer ambient people and cars on the lighter modes (Fastest and Modest 60%, Ultra Low 30%; Beefy and Sharp 100%), through the game's own density functions: more FPS where the CPU is the limit. Missions' and story people stay.
- Fixed: the start crash on PCs whose Visual C++ runtime lacks std::_Random_device (c0000409, 1 game in 20); "card removed" (887a0005) on 4-8 GB cards (video memory reserved at three quarters of the card, at most 1 GB of the game's buffers on it).
- Frame generation: turning it off stays off (the automatic settings no longer turn it back on).
- The game in Brazilian Portuguese on a Portuguese PC (the game has no European Portuguese).
- The engine is built with full optimisation for the release.

- SPAWN VEHICLE: the game's vehicle cheat loads a model that is not in memory and waits for it, here on one of the game's workers; the game hung (a white screen) and stopped itself (image+0x2215c35): ASCOT PARAGON and INVETERO COQUETTE D10 in players' reports, AIRGATOR AIRBOAT 09 here. The model is now asked of the streamer first (REQUEST_MODEL) and the cheat runs once it is in (15 s at most). The airboat: loaded in 0.6 s, the player in it, the game on.
- CHAOS, being tested: ARM EVERYONE AROUND (a weapon collection of the game for each person within 60 m), RIOT (each fights another) and EVERYONE ATTACKS YOU, through the game's script natives (TASK_COMBAT_PED and the like), called the way the script VM calls them, each checked against the hash it holds. Ran without a crash with 17 to 40 people; the fights themselves are not yet seen in a picture.
- The natives' handlers and names: rage.tools (its handler table for this very build) and ScriptHook VI's NativeDB (CC BY 4.0).

- GIVE ALL WEAPONS gave 46 to 64 items in one call and the game stopped itself a few seconds later, in a worker, through its fatal-error path (image+0x2215c35, a write to 0): all three reports of players who used it in 0.3.54. Given one every 300 ms, the game took 7 of 93 at home: the other 0.3.54 checks all passed before the first was in, so the inventory was filled past its slots. Now it gives one at a time, only what still fits; GIVE WEAPON also checks for a free slot.
- The weapon lists (GIVE WEAPON, GIVE ALL) leave out UNARMED, the balls, the camera, binoculars, metal detector, fishing rod, gas can, Easter egg, flashlight and disc, the 13 items with no name, and repeated names: 131 entries became 93.
- Tested in a game at home (in the opening scene): GIVE ALL gave 7 and the game went on for minutes after; the players' games stopped within seconds.
