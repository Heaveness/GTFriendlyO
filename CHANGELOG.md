# Changelog

## v2.6.2 - Latest

### Personal Note:

* It's generally fine to update any mods. Regular bug fixes and QoL improvements are always welcome, but be cautious when updating mods with large changes.

* Check "Description" on main page for keybind configs instructions under "Important" section. And wiki for keybinds on specific weapons.

* With this update, GTFriendlyO should be feature complete (hopefully). Any future updates will be balance tweaks, general fixes, and/or emergency patches.

### General Updates:
* Added `ToolBugFix` mod by Dinorush
* Updated `ExtraToolCustomization` mod
* Updated `SpreadStartingAmmo` mod
* Updated `ExtraSyringeCustomization` mod
* Updated `DoorEnemyFixUpdated` mod
* Updated `EnemyAnimationFix` mod
* Updated `EEC_H` mod
* Updated `NoInterruptions` mod
* Updated `AmorLib` mod
* Updated `OptionalNetworkAPI` mod
> Dev Note: A lot of these mod updates bring fixes that would be nice for this rundown. Feel free to check their changelogs.

### Class Improvements + Tweaks:
* Updated `GTFuckingXP` mod
* New attributes are now modifiable with recent update
* Fixed Level Text Color being too dark to read
* Changed `Damage except Specialized Guns` to `Unspecialized Gun/Melee Damage`
* Marine:
    * Added `Melee Backstab` damage penalty of `-50%`
> Dev Note: This class has gotten a lot of buffs recently, so it's only fair it receives another debuff to its melee.
* Covert Op:
    * Removed accidental damage bonus to `Rifle` weapon types
    * Fixed the wrong melee/projectile armor values:
        * It was `-60%` by accident, when it should have been `-50%`
    * Decreased Sniper/DMR & Melee Damage bonus from `+60%` to `+50%`
    * Decreased Movement Speed bonus from `+20%` to `+15%`
    * Added `Melee/Gun Backstab` damage bonus of `+20%`
    * Added `Aggro Chance` bonus of `-70%`
> Dev Note: Converted a small amount of the base damage to backstab, as well as lowering the chance of being targeted by enemies. This should encourage more unique positioning, flanking, and stealth approaches.
*  Shock Trooper:
    * Added `Innate Aggro` penalty of `+2.0`
> Dev Note: I can finally let tank roles carry more aggro! It's considered a penalty because you'll be targeted generally more often than others. The difference between Aggro Chance and Innate Aggro is the former being a multiplier while the latter is a flat increase.
* Paramedic:
    * Fixed formatting on selection and in-game description regarding Double Jump
    * Changed `+100% Infection Res.` to `Infection Immunity`
        * Nothing has changed. There shouldn't be any modifiers/boosters that decreases this value anyways
    * Added `Innate Aggro` bonus of `-2.0`
> Dev Note: Lower flat aggro will encourage players to run into combat to revive a teammate. Keep in mind that this "stacks" with other classes that have aggro changes. However, this does NOT prevent enemies from targetting you. There are still multiple other factors in play. This just makes you less likely to be targetted.
* Quartermaster:
    * Decreased Initial Gun Ammo bonus from `+25%` to `+20%`
    * Increased Unspecialized Gun Damage penalty from `-30%` to `-40%`
    * Added `Gun Stagger` multiplier bonus of `+30%`
> Dev Note: Added higher chance to stun a target when holding the trigger when using its intended guns. As a result, other guns receive less benefits from it.
* Abhuman:
    * Added `Melee Stagger` bonus of `+50%`
    * Added `Aggro Chance` penalty of `+80%`
> Dev Note: Has a higher chance of drawing aggro because they are a "bigger" target than others. While Abhuman is a tank, I want its aggro generation to be more distinct from the Shock Trooper's.

### Weapon/Tool Tweaks:
* Updated `ExtraWeaponCustomization` mod
* Slug Shotgun:
    * Increased Precision Multiplier from `1.6x` to `1.7x`
* Pump Action Shotgun:
    * Increased Direct Damage from `5.4` to `5.6`
* Hemorrhage Shotgun:
    * Decreased Direct Damage from `0.8` to `0.7`
    * Increased Pellet Count from `11` to `12`
* Reserve MP1: *Slight Rework*
    * Increased Shot Delay from `0.058s` to `0.122s`
    * Added `Accelerate` property
        * Similar to the Reserve HMG
        * Requires buildup to significantly increase fire rate
    * Added `Recoil` property
        * Decreased Recoil by `20%`
> Dev Note: Keep consistency between the HMG/MP1 v.s. the LMG/MP2. If I calculated this correctly, when reaching max acceleration it should be faster than the original fire rate.
* Heavy SMG:
    * Improved trait description
    * Increased Direct Damage from `6.0` to `8.0`
    * Increased Shot Delay from `0.2s` to `0.4s`
> Dev Note: Give an incentive to use this gun over the other semi-auto options.
* Medic Gun:
    * Increased Projectile Speed from `75` to `100`
    * Added the ability to stop bleeding effect on players:
        * Mode 1 will cleanse during each healing tick over the duration, other two modes will not
* Healing Turret:
    * Decreased Glow Intensity of DoT & AoE heal by `40%`
    * Added the ability to stop bleeding effect on players:
        * It will **ONLY** cleanse on the initial heal AoE, **NOT** the healing regen duration after it
> Dev Note: I didn't know this feature was in EWC for the longest time until now. Both of these heals should stop the bleeding debuff from EEC_H. Both have different ways to cleanse it. This is to give a better identity from each other without stepping on each other's boundaries.

### Syringe Tweaks:
* Virus Bomb:
    * Decreased Infection penalty from `25%` to `15%`
* Virus Nuke:
    * Decreased Infection penalty from `50%` to `40%`
> Dev Note: This change is to account for the infection penalty when downed. So the player isn't punished more than advertised. Since both syringes will guarantee that a player to go down when used.

### Melee Tweaks:
* Added `donan3967_melee_pack` mod by donan3967
* Rearranged placement for consistency sake
* Santonian Slugger:
    * Changed `Head` gear part
* Bataldo Blacksmith:
    * Changed `Pommel` gear part
* Mastaba Punisher:
    * Added `Head` gear part
    * Changed `Handle` gear part
    * Added `Pommel` gear part
* Mak'Tar Grabthar:
    * Changed `Head` gear part
    * Changed `Handle` gear part
    * Changed `Neck` gear part
    * Changed `Pommel` gear part
* Santonian Mallet:
    * Changed `Head` gear part
    * Changed `Neck` gear part
    * Changed `Pommel` gear part
* Wox Cave-In:
    * Changed `Head` gear part
    * Changed `Handle` gear part
    * Changed `Neck` gear part
    * Changed `Pommel` gear part
> Dev Note: Suspend their disbelief when an axe is categorized as a "bat" or a pickaxe as a "sledgehammer." They are merely melee types and the rest is just cosmetic.

### Miscellaneous Fixes:
* README.md:
    * Fixed typos and mistakes in certain sections
    * Improved wording in the class section to reflect the new additions

---

### v2.6.1

### Personal Note:

* It's generally fine to update any mods. Regular bug fixes and QoL improvements are always welcome, but be cautious when updating mods with large changes.

* Check "Description" on main page for keybind configs instructions under "Important" section. And wiki for keybinds on specific weapons.

* With this update, GTFriendlyO should be feature complete(hopefully). Anymore future updates will be balance tweaks, general fixes, and/or emergency patches.

### Class Tweaks + Fixes:
* Field Technician:
    * Slight class description improvements
    * Fixed class not receiving the initial gun ammo penalty
    * Decreased Initial Gun Ammo Penalty from `-30%` to `-20%`
    * Increased Ranged & Melee Damage penalty from `-40%` to `-60%`
> Dev Note: Their recent glowups have made them very insane with their turrets. They need to be reined in a bit. But before you think this is a harsh nerf, the total damage output is still the sentry + yours + tagged bonuses + potentially boosters. That is an insane amount of potential damage. Hopefully, this should encourage Field Technicians to utilize more weapons with tag abilities as they generally have low base damage.

* Specialist:
    * Decreased Tool Ammo Capacity bonus from `+30%` to `+25%`
    * New Ability: `Move Mines`
        * Hold "Fire" while wielding the mine deployer to start moving and release to place
        * Requires to have Mine Deployer actively equipped to use
        * Must be within `Pickup Interaction Range` to move mines
        * Works on all mines, including the custom mine deployers(EXCEPT consumable mines)
        * Moves the selected mine to a new location, ignoring mine placement cooldown and interaction time
> Dev Note: Giving the class more utility power for those who wish to use the Snare Tool(or Mines) as an option. 

* Abhuman:
    * Slight improvements to class description

### Weapon/Tool/Melee Fixes + Tweaks:
* General:
    * Fixed weapons with properties not following Damage Booster rules correctly:
> Dev Note: This means some weapons might get some "buffs" or "nerfs" but it is the intended way. Since, this feature wasn't working properly before.

* HMG Turret:
    * Fixed not having the correct max ammo capacity buff from previous patch
> Dev Note: Oops... It should be properly 2000 now.

* Choke Mod Shotgun:
    * Decreased Effective Range from `30.0m` to `20.0m`
> Dev Note: After some thinking, it was a little weird that this shotgun had better range than the slugger.

* Added Classifications to tools that didn't have them:
    * Biotracker: `(Scanner)`
    * Search & Rescue: `(Glowstick/Fog Repeller)`
    * Snare Tool: `(Glue)`
    * C-Foam Launcher: `(Glue)`
    * Mine Deployer: `(Explosive)`
> Dev Note: This should give a clearer picture on what these tools are used for.

* Added classification & trait description for all four melee weapon types
> Dev Note: It was a long time coming, but I never got around to doing it.

* Changed damage type classifications for (???) weapons/tools
> Dev Note: It's time to remove the (???) classification as it would mean that any class can technically take them. If they carried damage penalties then it would still affect this gun while bonuses did nothing unless it was a general buff. So, I'm reinventing their roles to better suit the overall balance. Would this remove options for some classes? Yes, but it will empower others to better define their role in the loadouts. This way players are given proper information on what actually affects these weapons.

* Hunting Crossbow:
    * Changed Damage type classification from `(???)` to `(DMR)`
> Dev Note: Ever since the DMR overhaul from few patches back. There is literally only 1 DMR in the loadout list which gutted the Covert Op's options. Hopefully, this change will incentize a more stealth-oriented loadout. This also means that other classes will be discouraged in using the weapon, if they carry damage penalties.

* Arc Subjugator:
    * Changed Damage type classification from `(???)` to `(Pistol)`
> Dev Note: I know it sounds absolutely stupid this gun has a pistol classification when it looks like a big harpoon gun. But keep in mind that both SMG and Pistol weapons are mainly supports which this gun falls under. Boosters that increase those damages can potentially have odd consequences for a weapon like this. That's why they are rarely have buffs associated with them.

* Wisp Launcher:
    * Changed Damage type classification from `(???)` to `(Sentry)`
> Dev Note: It will receive changes from sentry damage-based boosters, but not CPU-based ones. While it's not the ideal weapon for Field Techicians, the potential damage bonus up to +60% can make it very strong weapon. Keep in mind, that this gun is affected by Gun Ammo Gain/Capacity not Tool Ammo Gain/Capacity.

* Exp. Beam Rifle:
    * Changed Damage type classification from `(???)` to `(HEL)`
> Dev Note: HEL classification needs a bit more love. It should also fit the context of the HEL Diver class.

* Exterminatus Flamer Tool:
    * Changed Damage type classification from `(???)` to `(HMG)`
> Dev Note: It sounds a bit weird to call this weapon a "HMG" but its for balance purposes. Pretend that it stands for "High Magazine Gun" or something... It fills a similar role to those types as they're an area denial tool.

### Booster Tweaks:
* Added default key tooltip for SGU-S booster on how to equip Hacking Tool
    * Default Key: `7`
* Improved tooltip of TR-CS booster to mention fog turbine & power cell
* Sentry Damage & CPU `Muted` Booster:
    * Decreased Sentry Damage bonus from `+10%` to `+5%`
* Sentry Damage & CPU`Bold` Booster:
    * Decreased Sentry Damage bonus from `+15%` to `+10%`
* Sentry Damage & CPU `Aggressive` Booster:
    * Decreased Sentry Damage bonus from `+20%` to `+15%`
> Dev Note: Explained above as to why this was need to be reined in, otherwise the Sentry will just shred through everything. This booster's negative drawbacks can almost be ignored with the Field Technician class.

### Enemy Fixes:
* Fixed most enemies from slowing down significantly when inside the same room with a player
    * Giants and Tanks were left unchanged
    * Reverted Giants and Tank's slowdown distance back to their respective original values
> Dev Note: This was accidentally turned on by me. I was not mindful with what it did and carelessly toggled it on. Enemies shouldn't randomly go into slow motion when getting close to players except for the Giants and Tanks.

### Miscellaneous Fixes:
* Changelog:
    * Removed older dev notes to fit character limit. If you want to see old dev notes, just install older versions and check their changelog files.

---

### v2.6.0

### Player Tweaks:
* Stamina:
    * Decreased Minimum Stamina Out of Combat from `50%` to `25%`
    * Decreased Stamina Regen In Combat(Resting) from `0.25x` to `0.2x`
    * Decreased Stamina Regen Out of Combat(Resting) from `0.5x` to `0.35x`
    * Decreased Stamina Regen Out of Combat(Not Resting) from `0.2x` to `0.15x`
> Dev Note: This is in prep of the new dodging system added to melee. I need to rein in the stamina regen to prevent potential abuse.

### New Melee Mechanic: Dodging!
* All four melee types can now dodge left or right based on specific keybind presses
    * Stamina is drained with each usage
    * Dodge usage will halt roughly half of the stamina regen for a short period based on combat status. Continual use will refresh this duration
    * Slight cooldown timer(based on weapon type) when using one direction only, you can still dodge side to side without any cooldowns
    * Every dodge will provide short damage immunity(iframes) window upon usage, shares cooldown with the dodge cooldown timers
    * Dodging near a sleeper will most likely awaken them
    * Keybinds: (Configurable through EWC config settings)
        * Left: `KeyConfig1` (Default: KeypadEnter)
        * Right: `KeyConfig2` (Default: KeypadPlus)
        * Forward: `KeyConfig3` (Default: KeypadPeriod)
        * Backward: `KeyConfig4` (Default: KeypadZero)
* Sledgehammer:
    * Can only dodge forward
    * Dodge force: `11.5` 
    * Dodge iframe duration: `0.45s`
    * Dodge/iframe cooldown: `2.25s`
    * Stamina Usage: `-20%`
* Spear: (Note: spears can use lunge with sprint + heavy attack)
    * Can only dodge backward
    * Cannot dodge while sprinting
    * Dodge force: `9.5` 
    * Dodge iframe duration: `0.35s`
    * Dodge/iframe cooldown: `1.75s`
    * Stamina Usage: `-25%`
* Knife:
    * Can only dodge between left and right
    * Can dodge while crouched
    * Dodge force: `7.0` 
    * Dodge iframe duration: `0.25s`
    * Dodge/iframe cooldown: `1.25s`
    * Stamina Usage: `-15%`
* Bat:
    * Can dodge in all four directions
    * Dodge force: `5.0` 
    * Dodge iframe duration: `0.2s`
    * Dodge/iframe cooldown: `0.75s`
    * Stamina Usage: `-10%`
> Dev Note: Unfortunately I cannot use a dedicated singlular keybind with movement direction as there is no current support for it. That would have been more intuitive, but this is as close as you will get to actual dodging.

### Bot AI Upgrade:
* Updated `BetterBots` mod
* Updated `Slides Bot Control` mod
    * When using manual actions, bots will use player detection rules(detectable)
    * When using automatic actions, bots will use vanilla detection rules(invisible)
    * New option to restrict which guns bots are allowed to attack with
    * New `Sync Attack` option to allow bots to charge melee attacks, useful in stealth
    * New option to allow bots to explore within the current area outside their usual leash range
    * New option to allow bots to open containers/lockers by themselves
    * And more!
> Dev Note: Big update to bot AI with the new mod update. This should allow for better control over your AI buddies in lobbies less than 4. Especially great for solos and duos.

### Class Tweaks:
* Updated `GTFuckingXP` mod
* Demolitionist:
    * Fixed a spelling error
    * New Ability: `Recall Mines`
        * "Reload" keybind while wielding the mine deployer to retrieve all mines(EXCEPT consumable mines). Default: `R` Key
        * Does not require to have Mine Deployer actively equipped once recall starts
        * Press keybind again to cancel
        * Works on all mines, including the custom mine deployers(EXCEPT consumable mines)
        * Recall Timer: Based on Mine's Pickup time multiplied by `0.1x`
            * Example: Mines take `2.0s` to pickup, recall takes `20.0s`
        * Recall Range: `Unlimited`
> Dev Note: To keep this ability balanced, the time it takes to recall is long. So picking up your mines is still "faster" than recalling at a range.

* Field Technician:
    * New Ability: `Recall Sentry`
        * "Select Tool" keybind to retrieve sentries. Default: `4` Key
        * Press keybind again to cancel 
        * Works on all turrets, including the custom turrets
        * Recall Timer: Based on Sentry's Pickup time multiplied by `0.1x`
            Example: Rocket Sentry takes `1.5s` to pickup, recall takes `15.0s`
        * Recall Range: `Unlimited`
> Dev Note: Same reason as above dev note regarding balance on duration before recall. It should also give you enough time to cancel the recall.

* Marine:
    * Increased Specialized Damage Bonus from `+40%` to `+50%`
    * Increased Gun Ammo Gain Bonus from `+15%` to `+20%`
    * Removed mistakenly having a tripmine damage penalty of `-40%`
> Dev Note: One of the common criticisms I've gotten is that the rifles take too much ammo to kill the smaller fodder targets. Hopefully, this is enough of a reason to utilize the Marine class for that job.

* Shock Trooper:
    * Slight improvements to description

* Abhuman:
    * Slight improvements to description
    * Fixed the class starting with less ammo than advertised:
        * It was receiving a `-60%` penalty when it should be `-40%`
> Dev Note: Accidental mistake on the calculation which punished the class much harder than intended. It should be fixed now.

### Weapon Tweaks
* Updated `ExtraWeaponCustomization` mod
* Updated `DescriptiveWeaponStatShower` mod
* Triple Barrel Shotgun:
    * Increased Push Force from `-12` to `-14`
    * Decreased Push Air Friction from `1.0x` to `0.7x`
> Dev Note: Special Powder upgrade schematics from a mining corporation!
* Foam Shotgun:
    * Increased Movement Speed bonus of Foam Hit from `+20%` to `+25%`
    * Added `Backstab` property:
        * Backstab damage multiplier: `1.2x`
> Dev Note: Encourage the use of its main gimmick while introducing a new one.
* Javelin:
    * Once again another fix for the gun not receiving any benefits from the Demolitionist class:
        * The wrong damage type was used...
> Dev Note: Apologies for the constant mistakes with this gun. Switching its damage type caused some issues primarily caused by my negligence.
* Crossbow:
    * Added new feature to Mode 3:
        * Killing a target within the foamed time will cause the enemy to explode which will mini-stun nearby targets similar to the Concussive Nade Turret
        * Does not require last hit from user to trigger
        * Explosion Damage: `1.0`
        * Explosion Radius: `5.5m`
        * Explosion Stagger Multiplier: `250.0x`
        * Explosion Foam Time: `2.6s`
> Dev Note: I always felt this mode was lacking something compare to its other modes. It's still a relatively small buff since the mini-stun from the concussive turret is much more reliable. This is just a little extra to give this mode an edge during niche situations without negating other foam alternatives.

### Tool Tweaks:
* HMG Turret:
    * Increased Stagger Multplier from `4.0x` to `4.5x`
    * Increased Tagged Stagger Multiplier from `1.25x` to `1.5x`
    * Increased Max Ammo from `1594` to `2000`
> Dev Note: The Concussive Nade Turret sort of took over this sentry's role and does better AoE CC. So I have to buff it to be a bit more competitive.

### Melee Tweaks
* Spear:
    * Decreased Lunge Damage Bonus from `+30%` to `+20%`
> Dev Note: New dodge mechanic makes this particular ability a bit too strong.
    
### Enemy Tweaks:
* Updated `EEC_H` mod
* Tank Prime:
    * Changed name from `Tank Prime` to `Progenitor Tank`
    * Increased Total Health and Limb Health by an extra `10x`
    * Reduced Tag Time from `60.0s` to `30.0s`
> Dev Note: It's entire gimmick is suppose to be unkillable. I just added an extra 0 to its already high health pool as an insurance. The reduced tag time should encourage players to keep a closer eye on it more often.
* Stalker:
    * Decreased Max Health from `700.0` to `550.0`
> Dev Note: They might still be a bit too tanky. They aren't an issue by themselves, but they're still a major problem(unfun) when grouped with others. They are still higher HP than a Giant, but not as much anymore.
* Strikers:
    * All Variants: Except Giants
        * Increased Weakspot Damage Multiplier by flat `+15%`
> Dev Note: While their job is acting as fodder and distraction, they just didn't feel rewarding to shoot at.

### Miscellaneous Tweaks + Fixes:
* Updated `BepInExPack_GTFO` mod
* Updated `AmorLib` mod
* Updated `Spectate` mod
* Updated `KillableSpitter` mod
* Updated `BepInExPack_GTFO` mod
* Updated `EnemyAnimationFix` mod
* Added `GTFO API` mod by GTFOModding
* Added `OptionalNetworkAPI` mod by Dinorush
* README:
    * Updated the melee section
    * Fixed and improved the terrible grammar and spelling mistakes
    * Rearranged and formatted a lot of the text for better flow
    * Changed tagline for the mod

---

### v2.5.2

### Class Fix + Tweaks:
* Shock Trooper:
    * Increased Health Regen Speed bonus from `+30%` to `+100%`
> Dev Note: This should increase the baseline HP regen speed to 2.0 per 5 seconds. This allows the Shock Trooper have reliable health much faster if they haven't taken any damage. So dodging and parrying is more rewarded, as well as using HP regen related boosters.

* Paramedic:
    * Fixed the wrong Health Regen Delay value in info text
    * Increased Health Regen Delay bonus from `-20%` to `-40%`
> Dev Note: This will decrease the baseline HP regen delay timer to 6 seconds after taking any damage instance. Hopefully, this change makes the class less reliant on maintaining itself. More synergy with HP Regen boosters and dodging/parrying.

* Quartermaster:
    * Increased Health Regen Cap bonus from `+65%` to `+75%`
> Dev Note: This will increase the baseline HP regen cap to roughly 52.5%. Since the class is a Support Tank role, it should be able to rely on its regen cap a bit more. They should have more synergy with HP regen boosters.

* Prisoner:
    * Improved wording and format on class description

### Weapon Fix + Tweaks:
* All Weapons:
    * Added `(Can Sprint)` & `(Can't Sprint)` next to `Lightweight` & `Heavyweight` respectively.

* Javelin Rifle:
    * Fixed the gun not receiving Demolitionist's damage bonus from previous patch
    * Increased Explosion Damage from `30.0` to `35.0`
    * Decreased Explosion Radius from `5.0m` to `4.0m`

* Explosive Rifle:
    * Increased Shrapnel Count from `10` to `15`
    * Decreased Explosion Radius from `2.5m` to `2.0m`

* Tracker Rifle
    * Changed `Front` Gear Part
    * Changed `Magazine` Gear Part

* Hunting Crossbow:
    * Changed Mode 2(Napalm Bolts) from `Loud` to `Silenced`
> Dev Note: Originally, I did not want this mode to be silenced. But since EWC does not tell you which mode you are currently in. I had to make this silenced to prevent accidental alert triggering sleepers. The napalm payload will still awake sleepers if they are hit.

* C-Foam Snare Tool:
    * Fixed Bots being unable to deploy this tool when equipped

* Concussive Nade Turret:
    * Fixed Bots being unable to deploy this tool when equipped

* Bio-Tag Missile Turret:
    * Fixed Bots being unable to deploy this tool when equipped
    * Fixed incorrect Glow Range value
    * Decreased Direct Damage from `5.0` to `1.0`
    * Increased Max Ammo from `15` to `20`
    * Increased Explosion Damage from `50.0` to `60.0`
    * Decreased Explosion Stagger Multiplier from `2.5x` to `2.0x`
    * Decreased Friendly Fire Multiplier from `0.3x` to `0.2x`
        * Friendly Fire Damage from `18.0` to `15.0`
> Dev Note: With the new buffs to explosive weapons from the previous patch. I forgot to give some love to the missile turret which was accidentally left behind... But not anymore!

* Healing Turret:
    * Fixed Bots being unable to deploy this tool when equipped
> Dev Note: Finally fixed an issue where bots were unable to utilize deployable tools through player commands. It was a mistake on my part from inexperience. This should open up a lot more options for lobbies with AIs.

### Booster Tweaks:
* Regen Cap & Speed `Muted` Booster:
    * Increased Regen Cap bonus from `+10%` to `+15%`
    * Increased Regen Speed bonus from `+5%` to `+10%`
* Regen Cap & Speed `Bold` Booster:
    * Increased Regen Cap bonus from `+15%` to `+20%`
    * Increased Regen Speed bonus from `+10%` to `+15%`
* Regen Cap & Speed `Aggressive` Booster:
    * Increased Regen Cap bonus from `+20%` to `+25%`
    * Increased Regen Speed bonus from `+15%` to `+20%`
> Dev Note: After doing better calculations with Regen Cap and Speed, the original numbers weren't always worth it. They still had decent usage, but they needed a little bump. With the new class regen buffs mentioned above, these boosters should have a much better synergy.

### Miscellaneous Fixes:
* Changed README.md
    * Improved wording on all section
    * Added `Bots` section

---

### v2.5.1

### Mod Addition + Updates:
* Added `NoInterruptions` mod by hirnukuono
> Dev Note: Fixes a major bug with terminals that causes them to become unuseable, especially after use. This bug can potentially soft-lock players from terminal-based objectives. 
* Added `TerminalPingFix` mod by Andocas
    * Increased Ping Fade Out Timer from `4.0s` to `8.0s`
    * More than 1 Ping can be active at a time now
> Dev Note: Makes the constant ping command usage a little less annoying while making it more consistent and reliable. I still want to encourage teamwork between 1 terminal user and 1 retriever; just less spammy.
* Added `CustomMenuBarButtons` mod by Panthr75
* Added `Log Library` mod by JarheadHME
    * Ability to archive and reread text & audio logs in a library after unlocking them. 
    * They are located within a button called "Library"
    * Supports modded rundowns, if set up by their devs. 
> Dev Note: Massively improves QoL for players who love to read into GTFO's lore. Instead of being stuck on the terminal while teammates wait or force to play solo for lore. This allows players to read and explore at their own leisure.

### Player Tweaks:
* Parry
    * Fixed Parry using the wrong effective range distance.

### Weapon/Class Important Fix:
* Updated `ExtraWeaponCustomization` mod
    * A proper fix to classes with specialization weapon damage(Pistol, HEL, Sniper, Rifle, MG, and etc.)
        * Many classes(such as Marine, Covert Op, Quartermaster and etc.) with specific gun damage bonuses/penalties should apply correctly
        * Melee, Sentry, Tripmine, and general damage bonuses/penalties were unaffected as they were applying correctly prior to this fix.

### Class Balance Tweaks + Fixes:
* All Class:
    * Changed wording for `Ammo Received` to `Ammo Gain`

* Demolitionist:
    * Changed text inline with other classes regarding specialization
        * Added `Javelin` and `RYN0 Annihilator`
    * Increased Tripmine Damage bonus from `+50%` to `+75%`
    * Increased Explosive Resistance bonus from `+80%` to `+85%`
    * Increased Terminal CPU penalty from `-50%` to `-75%`
    * Increased Sentry Damage penalty from `-30%` to `-40%`
> Dev Note: This class hasn't been buffed/nerfed in a long time. Might deserve some love as the other classes gotten theirs. Keep in mind that the more damage this class does, the higher the friendly fire damage. 

* Specialist:
    * Increased Glowstick Power bonus from `+175%` to `+200%`
    * Increased Glue Strength & Efficiency from `+30%` to `+40%`
> Dev Note: The Ammo Gain penalty is a very strong debuff from the previous patches, so I am here to give a small buff to compensate.

* Field Technician:
    * Increased Terminal CPU bonus from `+50%` to `+100%`
    * Increased Hacking Skill bonus from `+60%` to `+70%`
> Dev Note: A nice little utility buff to compete with HEL Diver buffs.

* HEL Diver:
    * Fixed incorrectly showing the wrong number value for bullet resistance
    * Added `Ammo Gain` bonus of `+20%`
    * Removed `Movement Speed` bonus
    * Decreased HEL Damage bonus from `+100%` to `+75%`
    * Increased Hacking Skill bonus from `+80%` to `+125%`
    * Decreased Max Health penalty from `-50%` to `-30%`
    * Increased Health Regen penalty from `-50%` to `-75%`
    * Increased Bullet Resistance penalty from `-50%` to `-75%`
> Dev Note: Make them more different and unique compare to the other B-Company classes. Fight as Lady Liberty demands it!

* Abhuman:
    * Slight change to description text

* Deprived:
    * Added additional flavor text to description

### Weapon/Tool Balance Tweaks + Fixes:
* Healing Turret:
    * Increased Shot Delay from `20.5s` to `23.5s`
> Dev Note: It's still a bit too strong when the healing can be reapplied moments after the healing DoT ends. This is especially more prevalent whenever teams bring more than 1 healing turret. So there should be a slight delay before the next heal fires. This can also give players a bit more time to return to the turret's influence if they moved away.

* Explosive Cannon:
    * Decreased Direct Damage from `3.1` to `1.0`
    * Increased Maximum Explosion Damage from `50.0` to `55.0`
    * Increased Minimum Explosion Damage from `40.0` to `45.0`
    * Increased Explosion Stagger Multiplier from `2.5x` to `3.0x`
    * Increased Explosion Inner Radius from `1.0m` to `2.0m`
    * Increased Explosion Outer Radius from `5.0m` to `6.0m`

* Explosive Rifle:
    * Changed `Front` Gear Part
    * Increased Direct Damage from `15.5` to `17.5`
    * Increased Explosion Damage from `11.0` to `11.5`
    * Increased Explosion Stagger Multiplier from `1.5x` to `2.0x`

* Explosive Shotgun:
    * Increased Pellet Count from `36` to `40`

* Reserve Hemorrhage Shotgun:
    * Increased Pellet Count from `10` to `11`

* Javelin:
    * Fixed DoT applying to all damage when it should be bullet only
    * Changed classification from `DMR` to `Explosive`
    * Decreased Max Ammo from `40` to `35`
    * Increased DoT Stagger Multiplier from `100.0x` to `200.0x`
    * Increased Explosion Damage from `5.0` to `30.0`
    * Decreased Explosion Stagger Multiplier from `2.0x` to `1.5x`
    * Decreased Explosion Radius from `6.0m` to `5.0m`
> Dev Note: Trying a different design philosophy with this gun to be more consistent.

* Medic Gun:
    * Changed class text from `Healing/Venomous Subgun (SMG)` to `Heal/Venom Subgun (SMG)`
    * Increased Max Ammo from `100` to `110`
    * Increased Mode 2 Player Speed Buff from `+20%` to `+25%`
    * Increased Mode 2 Player Speed Buff Duration from `10.0s` to `30.0s`
    * Increased Mode 3 Player Damage Buff Duration from `12.1s` to `30.0s`
> Dev Note: To encourage Medic Gun users to use the other two modes instead of saving up for Mode 1 healing only.

* Exterminatus Flamer:
    * Added `(???)` to its classification

* RYN0 Annihilator:
    * Fixed having the incorrect damage profile: (Explosive)

* Foam Snare Tool:
    * Increased Beam Width from `1.0m` to `2.0m`

* Mine Deployer:
    * Increased Beam Width from `1.0m` to `2.0m`
> Dev Note: Thicker beams will allow for more visual identification between deployer and consumable version.

---

### v2.5.0

### Mod Updates:
* Updated `DescriptiveWeaponStatShower` mod
* Updated `EEC_H` mod
* Updated `EnemyAnimationFix` mod
* Updated `AmorLib` mod

### Spitter Tweaks:
* Added `KillableSpitters` mod by the_tavern
* Spitters(wall pimples) are now killable, there are now three ways to properly deal with them in any rundown
    * Spitter Health: `45.0`
    * Spitters will die after taking enough damage. Multiple damage instances will cause it to expel a lot of infection
    * Compatible with Explosions, Shrapnel, and Projectiles from EWC mod
        * Please note that foam bubble must be formed before the bullet hits to count as foam stun duration. Otherwise it will trigger as bullet damage instead
    * Foam Stun Duration: `240.0s` -> `1200.0s` (20 minutes)
    * Flashlight Stun Duration: `30.0s`

### Class Tweaks + Fixes:
* Updated `GTFuckingXP` mod
    * Renabled Current Level text above player names
        * This is to provide class name above player names for better team information
        * There is NO XP or leveling system. The `Lv. O` text is just flavour

* All Classes:
    * Fixed classes with initial ammo buffs and debuffs being reapplied when reconnecting back into a lobby
    * Fixed classes not giving correct damage bonuses
        * Some classes might get a bump in damage

* Quartermaster:
    * Increased Ammo Capacity from `+30%` to `+40%`
    * Increased Initial Gun Ammo from `+20%` to `25%`

* Deprived:
    * Decreased Max Health penalty from `-80%` to `-75%`
    * Decreased Initial Ammo penalty from `-50%` to `-40%`

* Courier:
    * Fixed Initial Ammo text, as it should be Gun only not both Gun and Tool
    * Increased `Initial Gun Ammo` from `+20%` to `+25%`
    * Added `Gun/Tool Ammo Received` penalty
        * Received Ammo: `-10%`

* Abhuman:
    * Increased Max Health bonus from `+150%` to `+200%`
        * HP: `150.0` to `180.0`
    * Increased Regen Cap bonus from `+50%` to `+300%`
        * Cap: `30.0` to `80.0`
    * Increased Melee Range & Hitbox bonus from `+40%` to `+50%`
    * Decreased Initial Ammo penalty from `-50%` to `-40%`
    * Added `Heal` bonus on drop
        * To prevent class from spawning will less current HP since their increased max health is not giving the correct health

* Shock Trooper:
    * Added `Heal` bonus on drop
        * same reason as Abhuman mentioned above

### Player Tweaks:
* Parry: (To use parry successfully, you must shove at the right moment of impact)
    * Increased Parried Projectile Damage from `18.1` to `20.0`
    * Increased Precision Multiplier from `2.0x` to `3.0x`
    * Increased Stagger Multiplier from `1.0x` to `2.0x`
    * Decreased Effective Range from `100.0m` to `30.0m`
    * Increased Tentacle Parry Damage(Explosion) from `1.0` to `5.0`
    * Increased Tentacle Parry Radius from `2.0m` to `4.0m`
* Increased Base Ammo Refill from `0.91x` to `0.95`
* Increased Base Tool Refill from `0.6x` to `0.8x`

### Melee Tweaks:
* Sledgehammer:
    * Decreased Max Damage Charge Time from `2.5s` to `2.2s`
    * Increased Total Charge Duration from `5.3s` to `7.0s`
    * Increased Heavy Damage from `40.5` to `42.5`
    * Increased Light Damage from `13.8` to `14.0`
    * Decreased Stamina Refund from `+50%` to `+30%`
    * Decreased Light Sleeper Damage Multiplier from `0.5x` to `0.35x`
    * Decreased Heavy Sleeper Damage Multiplier from `0.6x` to `0.45x`

* Bat:
    * Increased Total Charge Duration from `8.0s` to `9.0s`
    * Increased Heavy Damage from `14.5` to `16.5` 
    * Increased Light Damage from `11.8` to `12.0`
    * Increased Explosion Stagger Multiplier from `8.0x` to `10.0x`
    * Increased Explosion Radius from `3.0m` to `3.5m`
    * Fixed Explosion Glow Range not reflecting on actual radius
    * Decreased Light Sleeper Damage Multiplier from `0.4x` to `0.25x`
    * Decreased Heavy Sleeper Damage Multiplier from `0.5x` to `0.35x`

* Knife:
    * Increased Max Damage Charge Time from `0.4s` to `0.5s`
    * Increased DoT Stack Limit from `4` to `5`
    * Increased DoT Duration from `4.0s` to `5.0s`
    * Increased Light Sleeper Damage Multiplier from `2.0x` to `2.7x`
    * Increased Heavy Sleeper Damage Multiplier from `2.5x` to `3.2x`

* Spear:
    * Increased Total Charge Duration from `10.5s` to `12.5s`
    * Increased Light Precision Multiplier from `2.5x` to `2.75x`
    * Increased Heavy Precision Multiplier from `3.0x` to `3.25x`
    * Decreased Heavy Stagger Multiplier from `2.0x` to `1.5x`

### Weapon Tweaks + Fixes:
* Updated `ModifierAPI` mod
* Updated `ExtraWeaponCustomization` mod
* Drum Mag AR:
    * Decreased Direct Damage from `3.1` to `3.0`
    * Increased Stagger Multiplier from `1.3x` to `2.5x`
    * Increased Clip Size from `70` to `75`
    * Increased Max Ammo from `528` to `750`
    * Increased Reload Time from `2.8s` to `3.1s`
    * Added `Push` property when shooting based on standing/crouching/jumping
        * Standing: `-0.1m`
        * Crouching: `0.0m`
        * Jumping: `-0.15m`

* HEL Revolver:
    * Increased Bullet Precision Multiplier from `4.25x` to `4.5x`

* Heavy Revolver:
    * Increased Precision Multiplier from `6.25x` to `6.5x`

* HEL Rifle:
    * Increased Total DoT Damage from `25.0` to `40.0`
    * Increased DoT Precision Multiplier from `1.2x` to `1.3x`
    * Increased DoT Duration from `6.0s` to `10.1s`
    * Decreased Lock-on Time from `0.5s` to `0.4s`

* Arc Subjugator:
    * Increased DoT Stagger Multiplier from `500.0x` to `1000.0x`
    * Fixed the incorrect weapon subtext name
        * Changed from `(Shotgun)` to `(???)`

* Medic Gun:
    * Fixed Trait Description mentioning the old Mode 3's Armor/Stamina

* Wall-Pen Sniper:
    * Decreased Gear FOV Zoom from `10` to `13`
    * Decreased Scope FOV Zoom from `17` to `22`
    * Increased Direct Damage from `125.5` to `130.5`
    * Increased Reload Time from `4.3s` to `4.5s`

* Nano Gauss Rifle:
    * Increased Projectile Hit Size Bonus from `+0.5m` to `+0.6m`
    * Increased Projectile Friendly Hit Size Bonus from `+0.0m` to `+0.3m`

### Tool Tweaks + Fixes:
* Healing Turret:
    * Increased Shot Delay from `17.5s` to `20.5s` (10.5s between fire)
    * Increased Glow Duration from `18.1s` to `21.1s`
    * Added `BioTag` property:
        * Tags all enemy targets hit by the explosion radius

* Concussive Nade Turret:
    * Increased Shot Delay from `10.0s` to `26.1s`
    * Increased DoT Duration from `15.0s` to `16.1s`
    * Decreased DoT Tick Rate from `1.0x` to `0.5x`
    * Increased DoT Stagger Multiplier from `10.0x` to `20.0x`
    * Added `Foam` property
        * Foam Type: `Override` (Always applies regardless of foam resistance, unless immunity)
        * Foam Duration: `1.5s`

* C-Foam Mine Deployer:
    * Changed name to `Stalwart Snare Trap Tool`
        * To prevent confusing this tool with the c-foam launcher at a glance.

### Enemy Tweaks:
* Giant Variants:
    * Decreased Melee Damage by `16.5` to `11.5` (roughly 30% decrease)

### Syringe Tweaks:
* Heal Munitions Drain Syringe
    * Decreased Tool Ammo Drain from `-20%` to `-15%`
    * Decreased Gun Ammo Drain from `-20%` to `-15%`

### Miscellaneous Fixes:
* Changed README.md
    * Improved wording on all section

---

### v2.4.1

### New Tool:
* Updated `ExtraWeaponCustomization` mod
* Techman Healing Turret: **New**
    * The newest support turret that heals teammates during combat situations
    * Sentry will only fire its healing AoE when enemies are detected
    * Does little to no damage, but it will light the surrounding area
    * The only sentry unaffected by tag targets. It will not receive any tagged related benefits.
    * AoE provides both healing and armor buff within a set radius around the sentry
        * AoE Instant Heal: `+10%` Max Health
        * Total Heal-Over-Time: additional `+10%` Max Health
        * Player Armor Buff: `+25%`
        * Armor Cap: `+50%`
        * Heal/Armor Duration: `10.0s`
        * AoE Radius: `14.5m`
        * Shot Delay: `17.5s` (7.5s between heals)
        * Max Ammo: `50`
        * Placement Time: `0.25s`
        * Pickup Time: `0.4s`
        * Deploy Time: `10.0s`
        * Scan Delay: `0.5s`
        * Scan Color: `White`
        * Detection Range: `15.5m`
        * Detection Angle: `360.0`

### Class Tweaks:
* Specialist:
    * Increased Gun Ammo Received penalty from `-20%` to `-30%`

* Field Technician:
    * Decreased Sentry Damage bonus from `+40%` to `+30%`

### Weapon Tweaks + Fixes:
* Javelin Rifle:
    * Increased Total DoT Damage from `55.0` to `60.0`

* Medic Gun:
    * Fixed improper distribution methods of bonuses on all modes
    * Decreased Ammo Refund Max Delay from `10.0s` to `5.0s`
    * Increased Mode 3's Armor Shred from `-40%` to `-50%`
    * Increased Mode 3's Duration from `10.1s` to `12.1s`
    * Changed Mode 3's Player `Armor` bonus to `Damage`
        * Player Damage Bonus: `+20%`
        * Damage Bonus Cap: `+40%`
        * Duration: `12.1s`
        * Timer utilizes `Combine` method:
            * You only need to fire one single dart before the duration ends to maintain the maximum damage bonus
            * But if the duration ends, you will lose both dart's bonus

* Arc Subjugator:
    * Fixed the wrong armor calculations to give less armor than intended
    * Fixed the wrong armor calculations for armor cap
        * Increased armor cap to `+50%`
    * Fixed armor not stacking together with other weapon armor buffs(class & booster armor effects have their own separate systems)
    * Fixed armor buff overriding other armor bonuses

### Melee Tweaks:
* Sledgehammer:
    * Increased Heavy Damage from `39.5` to `40.5`
    * Increased Heavy Stagger Multiplier from `2.5x` to `3.5x`
    * Decreased Light Stamina Cost from `30%` to `25%`
    * Increased Attack Sphere Radius from `0.65m` to `0.75m`
    * Added `Stamina` property
        * Recover `+50%` stamina after a successful kill
        * Recovery Delay of `0.5s`
        * Requires `Last Hit` to receive stamina

### Tool Tweaks:
* Foam Mine Deployer:
    * Decreased Bubble Angle from `45` to `30`

* Sniper Turret:
    * Fixed typo within trait description
    * Added Armor Pierce of `+20%`
    * Added Thick Bullet of `+0.1m`

* HMG Turret:
    * Added `ThickBullet` Property
        * Increased Bullet Size by `+0.1m`
    * Increased Stagger Multiplier from `3.0x` to `4.0x`
    * Increased Detection Angle from `60.0` to `70.0`
    * Changed Sentry Priority from `None` to `Tagged`
        * Sentry still shoots at all targets, but it will prioritize tagged targets first.

* Shotgun Turret:
    * Decreased Direct Damage from `6.0` to `5.4`
    * Increased Pellet Count from `8` to `10`
    * Decreased Detection Angle from `60.0` to `50.0`
    * Changed Sentry Priority from `None` to `Tagged`
        * Sentry still shoots at all targets, but it will prioritize tagged targets first.

* Missile Turret:
    * Increased Placement Time from `0.5s` to `0.7s`
    * Decreased Scan Delay from `1.5s` to `1.0s`

* Concussive Nade Turret:
    * Changed `Front` Gear Part
    * Changed Aim from `Body` to `Weakspot`
    * Increased Bomblet Projectile Speed from `8` to `16`
    * Increased Detection Angle from `60.0` to `100.0`
    * Decreased Tagged Damage Multiplier from `1.1x` to `1.0x`
    * Increased Tagged Stagger Multiplier from `1.25x` to `1.5x`
    * Increased Tagged Rotaion Speed from `1.5x` to `1.75x`
    * Decreased Placement Time from `0.6s` to `0.3s`
    * Decreased Scan Delay from `1.0s` to `0.5s`

---

### v2.4.0

### Mod Updates:
* Updated `ModifierAPI` mod
* Updated `Informative Door Icons` mod
* Updated `EEC H` mod
* Updated `Spectate` mod
    * Added `Clonesoft Json` dependency mod by AuriRex
    * Added `PlayerSync` dependency mod by food
* Updated `GTFuckingXP` mod
    * Shows player class underneath their name during rundown
    * Shows currently selected class on the class selector button
* Updated `Minimap` mod
    * Minimap should properly disable during EMP events
* Added `YeetArtifactHeat` mod by JarheadHME
    * Removes the text of GTFO Heat since Artifacts aren't a thing in this modpack
    * End screen still says something about it, can't fix it for now
* Added `Tweaker` mod by Dex
* Added `Slides Bot Control` mod by Slide
    * Gives players the ability to give commands to bots through a radial menu(Default Key: X) or Smart Select(Default Key: V).
    * Significant improvement to lobbies that don't have a full group to play.

### Object Carry Rework:
* Removed `StrongerPrisoner` mod
    * It is safe to remove this mod from your list. I highly recommend it.
* Added `Heavyweight` or `Lightweight` to all weapon trait descriptions
    * Can/Cannot Sprint While Holding:
        | Item/Gear Changed		| Sprint? |
        |:----------------------|:-------:|
        | Battery Cell 			| Yes 	  |
        | Fog Turbine 	       	| Yes  	  |
        | Objective Items       | No      |
        | Javelin Rifle 	    | No      |
        | Explosive Rifle     	| No 	  |
        | Arc Subjugator     	| No 	  |
        | LMG               	| No 	  |
        | Reserve HMG(Minigun) 	| No      |
        | Exp. Smart Rifle      | No      |
        | Nano Gauss Rifle   	| No      |
        | Wisp Launcher		    | No      |
        | Sniper Rifle 		    | No      |
        | Flamer Tool	       	| No      |
        | RYN0 Annihilator    	| No      |
        | Sentry Turrets   	    | No      |

### Player Tweaks:
* Tweaker Mod:
    * Increased Baseline Sliding Distance from `1.0m` to `4.0m` (slide further; affected by friction/obstacles and other movement speed modifiers)

### Weapon & Tool Tweaks:
* Updated `DescriptiveWeaponStatShower` mod
    * All weapon descriptions and stats in the loadout selection can be switched by clicking on the box or number arrows
    * All trait descriptions has been reworded.

* DMR: **Rework**
    * Combined `DMR` and `Double Tap Rifle`
        * Their respective base stats will stay the same when switching modes
    * Increased Max Ammo from `187` to `220`
    * Increased Clip Size from `10` to `20`
    * Increased Reload Time from `2.3s` to `2.5s`
    * Switch between `2` modes(Semi-Auto & 2-Burst Fire):
        * Semi-Auto:
            * Activated by using specific keybind trigger(Default Keybind: KeypadEnter[KeyConfig1])
            * Increased Precision Multiplier from `1.0x` to `1.15x`
        * 2-Burst Fire:
            * Activated by using specific keybind trigger(Default Keybind: KeypadPlus[KeyConfig2])
            * Increased Stagger Multiplier from `1.4x` to `1.6x`

* Double Tap Rifle: **Removed**
    * Combined `DMR` and `Double Tap Rifle` (read above)

* Triple Barrel:
    * Slight improvement to trait description

* Beam Rifle:
    * Slight improvement to trait description
    * Increased Shot Delay from `0.02` to `0.05`
    * Decreased Projectile Hit Size Bonus from `+0.5m` to `+0.3m`
    * Added `Movement Speed` Property while firing:
        * Decreases User's movement speed by `-70%`
        * Duration: `Start to End Firing`

* Exp. Smart Rifle:
    * Changed Locked Target color to `Green`

* Bat:
    * Increased Explosion Radius from `2.5m` to `3.0m`
    * Increased Explosion Stagger Multiplier from `3.5x` to `8.0x`

* Medic Gun:
    * Increased Mode 1's DoT Total Damage from `25.0` to `30.0`
    * Increased Mode 2's DoT Total Damage from `1.0` to `2.0`
    * Changed Mode 2's DoT Damage Distribution from `End` to `Uniform`
    * Increased Mode 2's Stagger Multiplier from `40.0x` to `80.0x`
    * Increased Mode 3's Armor Buff from `+20%` to `+25%`
    * Increased Mode 3's Armor Shred from `-30%` to `-40%`

* Heavy SMG:
    * Increased Max Ammo from `379` to `391`
    * Increased Stagger Multiplier from `1.2x` to `1.3x`
    * Decreased Hipfire Spread from `2.3x` to `2.0x`
    * Decreased Aimfire Spread from `0.3x` to `0.15x`

* Nano Gauss Rifle:
    * Added Armor Pierce bonus of `+20%`

* W-Pen Sniper:
    * Increased Armor Pierce bonus from `+20%` to `+40%`

* C-Foam Launcher:
    * Decreased Max Charge Timer from `2.5s` to `2.0s`

* Explosive Mine Deployer:
    * Increased Placement Range from `6.0m` to `8.0m`

* Foam Mine Deployer:
    * Increased Placement Range from `6.0m` to `12.0m`
    * Increased Foam Bubble Count from `25` to `30`
    * Increased Bubble Angle from `14` to `45`
    * Increased Bubble Minimum Speed from `7` to `10`
    * Increased Bubble Maximum Speed from `13` to `15`

* Consumable Foam Mine:
    * Increased Foam Bubble Count from `14` to `18`
    * Increased Bubble Angle from `14` to `16`

* Exterminatus Flamer:
    * Increased DoT Stack Size from `10` to `20`
    * Increased Direct(not DoT) Stagger Multiplier from `10.0x` to `15.0x`

* RYN0:
    * Increased Minimum Explosion Damage from `400.0` to `500.0`
    * Increased Maximum Explosion Damage from `800.0` to `1000.0`
    * Decreased Friendly Fire Modifier from `0.1x` to `0.07x`

* Missile Turret:
    * Increased Explosion Damage from `40.0` to `50.0`
    * Increased Shot Delay from `4.5s` to `5.0s`

* Sniper Turret:
    * Changed `Front` Gear Part

### New Weapon:
* Hanaway Javelin Rifle:
    * Created in cooperation between Hanaway Precision Systems and Omneco Networks
    * Fires fast projectiles that stick onto targets
    * Thermal-Assist Scope only when aiming
    * Activate with keybind or reload to "electrocute" hit targets, explodes on electrocution kill.
        * Activated by using specific keybind trigger(Default Keybind: KeypadEnter[KeyConfig1])
        * Direct Damage: `10.0`
        * Clip Size: `5`
        * Max Ammo: `40`
        * Reload Timer: `4.5s`
        * Activation Delay: `0.5s`
        * Total DoT: `55.0`
        * DoT Duration: `4.5s`
        * Tick Rate: `6.0`
        * Stack Limit: `5`
        * Precision Multiplier: `1.0x`
        * Stagger Multiplier: `100.0x`
        * Friendly Fire Multiplier: `0.2x`
        * Explosion Damage: `5.0`
        * Explosion Radius: `6.0m`
        * Explosion Stagger Multiplier: `2.0x`
        * Push based on shooting during standing/crouching/jumping:
            * Standing: `-4.0m`
            * Crouching: `-1.0m`
            * Jumping: `-6.0m`

* Omneco Arc Subjugator:
    * Requires a lock-on to fire.
    * Fires a "harpoon" at a target that will also chain to another nearby target. Prioritizes highest health enemies.
    * Immediately electrocutes both targets with very high stagger damage.
    * Applies Increased Damage Debuff, Silence CC, and BioTag onto targets for the duration.
    * Significantly decreases player's movement speed, but increases damage resistance during DoT duration.
    * Requires manual charging(reload) `4` times to fire the gun.
    * Infinite Ammo
    * Cannot switch gear or reload during the electrocution duration.
        * Direct Damage: `1.0`
        * Shrapnel Count: `1` after first bullet hit
        * Ballistic Type: `Slow Projectile`
        * Max Ammo: `Infinite`
        * Reload Timer: `2.0s` per manual reload(requires `4` to fire)
        * Electrocution Total Damage: `10.0`
        * Stagger Multiplier: `500.0x`
        * DoT Duration: `25.5s`
        * Bio Ping Duration: `25.5s`
        * Silence CC Duration: `25.5s`
        * Movement Speed Multiplier: `-85%` (Player)
            * Can be resisted through movement speed boosts
        * Damage Resistance: `+20%` (Player)
            * Can stack with other damage resist up to `+40%`
        * Damage Taken Debuff: `+50%` (Enemy)

### New Tool:
* Concussive Nade Turret:
    * Fires Low Damage, High Stagger, & Cluster Grenades.
    * More CC-oriented than lethal damage. Enemies take increased damage taken from all sources during CC.
    * Applies `Silence CC` on hit, disables some abilities like non-boss tongues and Needler projectile barrages, but NOT scout screams or melee attacks.
    * Strong gravity projectiles, requires higher elevation to get the most value.
        * Direct Damage: `1.0`
        * Cluster Bomblet Count: `8`
        * Effective Range: `30.0m`
        * Explosion Damage: `2.0`
        * Explosion Radius: `7.5m`
        * Explosion Stagger Multiplier: `250.0x`
        * Shot Delay: `10.0s`
        * Max Ammo `160`
        * Ballistic Type: `High Gravity Projectile`
        * Effective Range: `30.0m`
        * Explosion will not hurt friendlies, but owner can get hit.
        * Placement Time: `0.6s`
        * Pickup Time: `1.0s`
        * Deploy Time: `3.0s`
        * Silence CC Duration: `15.0s`
        * Damage Taken Debuff: `+15.0%`
        * Damage Taken Debuff Duration: `15.0s`
        * Max Detection Range: `30.0m`
        * Max Detection Angle: `60`
        * Scan Delay: `1.0s`
        * Scan Color: `Magenta`

### Syringe Tweaks:
* Heal Munitions Drain Syringe
    * Increased Heal Duration from `200s` to `300s`
        * Effectively increasing total heal from `120` to `180`
    * Increased Disinfection from `30%` to `40%`

### Class Fixes:
* All Class:
    * Switched description term of `Ranged Ammo` to `Gun Ammo`

* Marine:
    * Increased Gun Ammo Received from `+10%` to `+15%`
    * Increased Bleed Res. from `+90%` to `+100%`
        * Effectively making them immune to all bleed damage.
    * Decreased Projectile Armor from `+40%` to `+30%`

* Paramedic:
    * Increased Initial Ammo penalty from `-20%` to `-25%`

* Specialist:
    * Removed `Initial Gun Ammo` penalty
    * Added `Gun Ammo Received` penalty of `-20%`
    * Increased Ammo Capacity penalty from `-20%` to `-25%`

* Field Technician:
    * Increased Tool Ammo Received from `+25%` to `+30%`

* Abhuman:
    * Changed description to match with the other B-Company members.

### Enemy Tweaks:
* Scouts:
    * Increased Effective Range of EMP from `100.0m` to `200.0m`
    * Increased EMP Duration from `45.0s` to `47.5s`

* Shadow Giants:
    * Increased Minimum Fog Radius from `3.0m` to `5.0m`
    * Increased Maximum Fog Radius from `6.0m` to `10.0m`
    * Increased Fog Density by `+25%`

* Children:
    * Decreased Explosion Damage from `6.0` to `5.0`
    * Increased Maximum Explosion Radius from `2.5m` to `3.0m`
    * Decreased Explosion Noise Minimum Range from `10.0m` to `7.5m`
    * Decreased Explosion Noise Maximum Range from `20.0m` to `15.0m`
    * Changed Explosion Sound Effect

* Birthers:
    * Spawns Children upon death based on variant:
        * Birther: `6`
        * Birther Prime: `12`
        * Progenitor Mother: `18`

* Flyer:
    * Changed Explosion Sound Effect

### Miscellaneous Fixes:
* Fixed duplicate names in OfflineGear and FrontGearParts
* Changed README.md
    * Improved wording on all section
    * Fixed outdated information

---

### v2.3.4

### Emergency Hotfix:
* Fixed manifest.json:
    * Fixed an accidental typo that removed ExtraWeaponCustomization dependency

### Balance Tweaks:
* Foam Pistol:
    * Fixed the trait description showing the old trait of Armor Shred
    * Barricading requires only `2` shots instead of `3`
        * Just hit the door with melee after the second shot

* Wisp Launcher:
    * Fixed the gun's stat showing the incorrect precision multiplier
    * Decreased Max Ammo from `30` to `20`
    * Increased Friendly Fire Multiplier from `0.5x` to `0.8x`

### Miscellaneous Fixes:
* Fixed README.md:
    * Not mentioning the new infection death penalty from previous patch

---

### v2.3.3

### Class Tweaks:
* Paramedic:
    * Class will "disinfect" `100%` themselves when loading into any rundown for the first time.

* Prisoner:
    * Added other class's baseline stats
        * Infection Resistance: `+20%`
        * Hacking Proficiency: `-20%`

* Specialist:
    * Decreased Initial Ammo Penalty from `-40%` to `-30%`

### Weapon Tweaks:
* 4-B Nade Launcher AR:
    * Increased Direct Damage from `4.0` to `4.5`
    * Increased Effective Range from `21.0m` to `25.0m`
    * Decreased Hipfire Spread from `1.0x` to `0.6x`
    * Decreased Aim Spread from `0.4x` to `0.2x`
    * Decreased Shot Delay from `0.095s` to `0.07s`

* Medic Gun:
    * Increased Mode 2's DoT Stagger Multiplier from `30.0x` to `40.0x`
    * Increased Mode 3's Armor Shred from `-20%` to `-30%`

### Booster Tweaks:
* Infection Resistance `Muted` Booster:
    * Increased Resistance bonus from `+10%` to `+15%`
* Infection Resistance `Bold` Booster:
    * Increased Resistance bonus from `+15%` to `+20%`
* Infection Resistance `Aggressive` Booster:
    * Increased Resistance bonus from `+20%` to `+25%`

### Miscellaneous Fixes:
* Fixed README.md on classes to reflect the class tweaks from v2.3.1
    * Added Booster and Syringe section
    * Switched the mega thread links from `Issue` to `Discussion` tab

* Removed v2.0.0 from the CHANGELOG.md(done to make more space)
    * You can check on github repo for old notes

---

### v2.3.2

### Balance Tweaks:
* Beam Rifle:
    * Decreased Glow Intensity from `0.05` to `0.01`
    * Decreased Glow Range from `10.0m` to `8.0m`

* Search and Rescue Tool: **Improvement**
    * Increased Charge Timer from `1.0s` to `2.0s`
    * Item Projectile Speed/Distance is based on `Charge Amount`:
        * Charge(<20%): `5.0m`
        * Charge(20%-50%): `10.0m`
        * Charge(50%-90%): `20.0m`
        * Charge(>90%): `40.0m`
    * Fixed visual bug with ammo counter when swapping
    * I'm aware of another visual bug with ammo counter at 0%. Does not affect gameplay.

* Exterminatus Flamer:
    * Increased Bullet Cost per shot from `1.0` to `2.0`
    * Decreased Clip Regen from `5.0` to `4.0` per second
    * Increased Clip Regen Delay from `5.0s` to `7.5s`
    * Decreased Glow Intensity from `0.05` to `0.01`
    * Decreased Glow Range from `10.0m` to `8.0m`

* RYN0 Annihilator:
    * Decreased Inner Radius from `7.5m` to `7.0m`
    * Decreased Outer Radius from `15.0m` to `14.0m`
    * Increased Maximum Explosion Damage from `700.0` to `800.0`
    * Explosions completely ignores Armor for all targets, including friends!

### Miscellaneous Fixes:
* Fixed typos and mistakes within v2.3.1's changelog

---

### v2.3.1

### Class Tweaks:
* Updated `GTFuckingXP` mod
* Switched all class `Ammo Cost Efficiency` bonus/penalty with `Ammo Capacity` bonus/penalty
* Switched all class `Tool Cost Efficiency` bonus/penalty with `Tool Capacity` bonus/penalty

* Marine:
    * Replaced `+20% Initial Ranged Ammo` bonus with `+10% Gun Ammo Received`

* Field Technician:
    * Replaced `+50% Initial Tool Ammo` bonus with `+25% Tool Ammo Received`

### Balance Tweaks:
* Updated `ExtraWeaponCustomization` mod
* Beam Rifle:
    * Increased Damage Accumulation from `0.5%` to `2%` per hit
        * Shots require `50%` less to reach full damage potential for body and weakspot hits
    * Increased Damage Accumulation Cap for Body Shots from `1.5x` to `2.0x`
    * Increased Damage Accumulation Cap for Weakspot Shots from `2.0x` to `3.0x`
    * Increased Max Ammo from `1000` to `2000`
    * Increased Base Ammo Received from `200.0` to `400.0`

* Semi/Full-Auto AK Rifle
    * Changed name from `Semi/Full-Auto Rifle` to `AK Platform Rifle`
    * Decreased Direct Damage from `7.5` to `7.0`

* 3-B Carbine: **Rework**
    * Increased Direct Damage from `3.4` to `4.0`
    * Decreased Max Ammo from `453` to `400`
    * Switch between `2` modes(Semi-Auto & 3-Burst Fire):
        * 3-Burst Fire:
            * Activated by using specific keybind trigger(Default Keybind: KeypadEnter[KeyConfig1])
        * Semi-Auto:
            * Activated by using specific keybind trigger(Default Keybind: KeypadPlus[KeyConfig2])    
* 4-B Nade Launcher AR:
    * Decreased Direct Damage from `5.0` to `4.0`
    * Increased Grenade Ammo Cost from `15` to `20`
    * Decreased Maximum Explosion Damage from `45.0` to `40.0`
    * Decreased Minimum Explosion Damage from `25.0` to `20.0`
    * Decreased Max Ammo from `400` to `300`
    * Increased Reload Time from `2.2s` to `2.4s`
    * Switched Nade Launcher from `Reserve Ammo` to `Clip Ammo`
        * It will pull from reserve to make up for the grenade ammo cost
* 5-B Bullpup: **Rework**
    * Decreased Direct Damage from `3.1` to `3.0`
    * Decreased Max Ammo from `508` to `500`
    * Switch between `2` modes(Full-Auto & 5-Burst Fire):
        * 5-Burst Fire:
            * Activated by using specific keybind trigger(Default Keybind: KeypadPlus[KeyConfig2])
        * Full-Auto:
            * Activated by using specific keybind trigger(Default Keybind: KeypadEnter[KeyConfig1])

* Wisp Launcher:
    * Decreased Max Ammo from `40` to `30`
    * Decreased Wisp Death Shrapnel Count from `10` to `6`
    * Decreased Precision Multiplier from `1.1x` to `1.0x`
    * Increased Clip Regen Delay from `16.5s` to `25.5s`
    * Switched Regular Quill Targeting Mode from `Weakspot` to `Body`
    * Switched Death Quill Targeting Mode from `Weakspot` to `Normal` (aims for the head if it exists, then the body. Does not aim for tumors)
    * Switched Targeting Priority from `Angle` to `Distance` except for death quills(to prevent homing failures)

* Choke Mod Shotgun:
    * Increased Direct Damage from `7.0` to `9.5`
    * Increased Clip Size from `5` to `6`
    * Increased Effective Range from `20.0m` to `30.0m`
    * Increased Precision Multiplier from `0.9x` to `1.05x`

* Missile Sentry:
    * Added `Max Ammo(15)` into the trait description.
        * There is currently a bug where the max ammo is shown as `5` when it is actually `15`

* Nano Gauss Rifle:
    * Increased Projectile Hit Size Bonus from `+0.2m` to `+0.5m`

* W-Pen Sniper Rifle:
    * Added `ThickBullet` Property:
        * Increased Bullet Hitbox by `+0.15m`

### Miscellaneous Fixes:
* Fixed numerous typos and errors within v2.3.0's CHANGELOG.md
* Removed old changelog for character space limit.
    * Please check old changelog at [Github](https://github.com/Heaveness/GTFriendlyO/blob/main/GTFO%20OLD%20CHANGELOGv220.md)

---

### v2.3.0

### Weapon Additions:
* Updated `ExtraWeaponCustomization` mod
* Added `Ound9 gearpart II` mod by Ound9
* Removed the text, only the reload circle will be kept
* Added `3` new custom weapon!
* Bots cannot use the different weapon mode feature, so they will always default to mode 1 of the crossbow and medic gun. It is highly recommended you do not give weapons to bots that require nuance to use properly.
* **Hanaway Hunting Crossbow:**
* One of the most complex weapon added so far. Switch between three payloads: Regular, Napalm, and Foam bolts. Each payload has specific properties for different situations
    * Direct Damage: `10.0`
    * Clip Size: `1`
    * Max Ammo `20`
    * Reload Time: `3.5s`
    * Pierce Targets: `1.0`
    * Effective Range: `30.0m`
    * Hit Size: `+0.25m`
    * Stagger Multiplier: `1.5x`
    * Precision Multiplier: `3.25x`
    * Silenced, does not alert enemies
    * Regular Bolts: (Default Keybind: KeypadPeriod[KeyConfig3])
        * Ballistics Type: `Fast Projectile Low Gravity`
        * Armor Pierce: `+10%`
        * Backstab Multiplier: `2.25x`
        * Recovers only `1.0` ammo per target killed
        * Max Delay requirement for ammo refund: `7.0s`
    * Napalm Bolts: (Default Keybind: KeypadEnter[KeyConfig1])
        * Ballistics Type: `Slow Projectile No Gravity`
        * Not Silenced, will alert enemies
        * Projectile Lifetime: `5.0s`
        * Shrapnel: `3` per `0.1s` with `0.75s` start delay
        * DoT Damage per tick: `14.0`
        * DoT Duration: `10.0s`
        * DoT Tick Rate: `2.0s`
        * DoT Stack Limit: `3`
        * Friendly Fire Multiplier: `0.5x`
        * Drops `1` Red Glowstick when the projectile times out or dies
    * Foam Bolts: (Default Keybind: KeypadPlus[KeyConfig2])
        * Ballistics Type: `Fast Projectile Mid Gravity`
        * Foam Time: `16.0s`
        * Foam Chance: `Override Guaranteed`
        * Foam Doors: `Yes`
        * Foam Door Requirements: `1` bolt if you hit the door after the first foam bolt hits
* **Techman Wisp Thrower:**
* An experimental entity that floats mid-air and attacks nearby targets until it bursts into several quills at the end of its life.
    * Max Ammo: `40`
    * Clip Size: `2`
    * No Reload, Clip Regen after `16.5s` delay after last firing
    * Clip Regen active while holstered
    * Launched Wisps will bounce off walls and objects before stopping to prevent dying on impact. Direct hits with entity will instantly kill the wisp.
    * Wisp Lifetime: `15.0s`
    * Wisp Direct Damage: `1.0`
    * Wisp Quill Damage: `5.0`
    * Wisp Quill Ricochet: `3`
    * Wisp Precision Multiplier: `1.1x`
    * Wisp Stagger Multiplier: `0.5x`
    * Wisp Friendly Fire Multiplier: `0.5x`
    * Wisp Targeting Priority: `Weakspots`
    * Wisp Launch Delay Attack: `1.0s`
    * Wisp Attack Speed: `2` Quills per `0.5s`
    * Wisp Death Quill Count: `10`
    * Wisp Death Quill Damage: `5.0`
    * Wisp Quill Max Range: `25.0m`
* **Van Auken Exp. Beam Rifle:**
* A manufactured copy of a patented prototype beam rifle in collabration with Techman Biotechnics.
    * Direct Damage: `1.5`
    * Reserve Ammo, no reload
    * Clip Regen up to `100` after Shot Delay
    * Max Ammo: `2000`
    * Clip Size: `100`
    * Pierce Limit: `1` 
    * Fires `1` continuous beam costs `100` rounds
    * Damage increases continuous hitting a single target for the whole beam. 
        * Up to `2.0x` damage cap for normal shots as it stacks 1 at a time
        * Up to `3.0x` damage cap for weakspot shots as it stacks 2 at a time
        * Duration lasts `2.5s` then rapidly decays. Continued hits from the user will refresh the duration
    * Shot Delay: `2.0s`
    * DoT Damage: `1.0`
    * DoT Duration: `10.0s`
    * DoT Tick Rate: `2`
    * DoT Stack Limit: `100`
    * Shrapnel Count: `1`
    * Shrapnel Direct Damage: `0.1`
    * Shrapnel can contribute to DoT stacks
### Tool Additions:
* Added `1` new custom tool!
* **Van Auken RYN0 Annihilator:**
* An extremely dangerous weapon from Van Auken's armory, capable of killing almost anything within the area. Truly a tool of destruction!
    * Direct Damage: `100`
    * Reserve Ammo, no reload
    * Max Ammo: `6`
    * Clip Size: `1`
    * Clip Regen after Shot Delay: `30.0s`
    * Charge Up Time: `2.5s`
    * Explosion Minimum Damage: `400.0`
    * Explosion Maximum Damage: `700.0`
    * Explosion Outer Radius: `10.0m`
    * Explosion Inner Radius: `5.0m`
    * Shrapnel Count: `60`
    * Shrapnel Damage: `5.0`
    * Stagger Multiplier: `5.0x`
    * Friendly Fire Multiplier: `0.1x`
    * Push based on shooting during standing/crouching/jumping:
        * Standing: `-14.0m`
        * Crouching: `-8.0m`
        * Jumping: `-18.0m`

### Weapon Tweaks + Fixes:
* Medic Gun **Rework**:
    * Increased Max Delay Requirement for Ammo Refund from `0.5s` to `10.0s` (The maximum allowed delay in seconds between hitting the enemy and it dying.)
    * Decreased Baseline Projectile Count from `2` to `1` to prep for the different modes additions
    * Removed Last Hit kill requirement to refund ammo back
    * Increased Effective Range from `12.0m` to `20.0m`
    * Changed `Recoil` and `Accuracy` to be signifcantly more reliable
    * Increased Max Ammo from `100` to `110`
    * Players hit by healing darts should no longer constantly complain or grunt in pain during its duration
    * Reworked the function of this gun by adding a keybind trigger to switch between three modes with different effects.
    * Different modes can be stack individually with each other, but not with the same mode. For example: Stagger(Mode 2) + Armor Shred(Mode 3)
    * Mode 1: `Heal + Disinfection` Property
        * Activated by using specific keybind trigger(Default Keybind: KeypadPeriod[KeyConfig3])
        * Fires 2 bullets
        * Removed DoT Stagger Multiplier of `0.5x`
        * Applies to player targets:
            * Heal (stacks)
            * Disinfection (stacks)
        * Applies to enemy targets:
            * Toxin Damage(DoT)
                * Increased Precision Multiplier from `1.0x` to `1.2x`
                * Decreased Stagger Multiplier from `0.5x` to `0.0x`
            * Enemy Silence(CC stops non-boss tongue and projectile barrages)
    * Mode 2: `Speed + Stamina` Property
        * Activated by using specific keybind trigger(Default Keybind: KeypadEnter[KeyConfig1])
        * Fires only 1 bullet
        * Projectile Color: `Gold`
        * Buffs and Debuffs do not stack, it will only refresh duration
        * Applies to player targets:
            * Movement Speed buff of `+20%` over a duration of `10.0s` per bullet
            * Restore Stamina by `+20%` per bullet
        * Applies to enemy targets:
            * High Stagger Damage(DoT)
                * Decreased Total Damage from `25.0` to `1.0`
                * Decreased Precision Multiplier from `1.0x` to `0.0x`
                * Increased Stagger Multiplier from `0.0x` to `30.0x`
            * Enemy Silence(CC)
    * Mode 3: `Armor + Stamina` Property 
        * Activated by using specific keybind trigger(Default Keybind: KeypadPlus[KeyConfig2])
        * Fires only 1 bullet
        * Projectile Color: `Purple`
        * Buffs and Debuffs do not stack, it will only refresh duration
        * Applies to player targets:
            * Armor Resistance of `+20%` over a duration of `10.0s` per bullet
            * Restore Stamina by `+20%` per bullet
        * Applies to enemy targets: 
            * Armor Shred debuff of `-20%` over a duration of `10.0s` per bullet
            * Weaker Toxin Damage(DoT)
                * Decreased Total Damage from `24.0` to `10.0`
                * Decreased Precision Multiplier from `1.0x` to `0.75x`
                * Increased Stagger Multiplier from `0.5x` to `1.0x`
            * Enemy Silence(CC)
* HMG:
    * Added `ThickBullet` property:
        * Added `0.2m` to projectile hitbox
* LMG:
    * Added `ThickBullet` property:
        * Added `0.2m` to projectile hitbox
* Reserve MP1:
    * Added `ThickBullet` property:
        * Added `0.15m` to projectile hitbox
* MP2:
    * Added `ThickBullet` property:
        * Added `0.15m` to projectile hitbox
* Drum Mag AR:
    * Increased Reload Time from `2.5s` to `2.8s`
    * Added `ThickBullet` property:
        * Added `0.15m` to projectile hitbox
* Full-Auto Light AR: **Rework**
    * Changed name from `Full-Auto Light AR` to `4-B Nade Launcher AR`
    * Changed `Scope` Part (improved the FOV & zoom of this scope)
    * Changed `Receiver` Part
    * Changed `Front` Part
    * Changed `Magazine` Part
    * Changed `Stock` Part
    * Decreased Hipfire Spread from `1.4x` to `1.0x`
    * Decreased Aimed Spread from `0.6x` to `0.4x`
    * Decreased Direct Damage from `6.5` to `5.0`
    * Decreased Clip Size from `30` to `20`
    * Increased Reload Time from `1.7s` to `2.2s`
    * Increased Max Ammo from `305` to `400`
    * Added `Explosive` property
        * Assault Rifle:
            * Activated by using specific keybind trigger(Default Keybind: KeypadEnter[KeyConfig1])
            * Changes Accuracy and Recoil data to `Bullpup`
            * Direct Damage: `4.0`
            * Burst Count: `4`
        * Nade Launcher:
            * Activated by using specific keybind trigger(Default Keybind: KeypadPlus[KeyConfig2])
            * Changes Accuracy and Recoil data to `Rifle`
            * Direct Damage: `1.0`
            * Pulls from reserve ammo; does not use clip unless reserve is empty
            * Explosive Bullet Cost: `-15`
            * Explosion Minimum Damage(Inner): `25.0`
            * Explosion Maximum Damage(Outer): `45.0`
            * Explosion Outer Radius: `4.5m`
            * Explosion Inner Radius: `2.5m`
            * Stagger Multiplier: `2.0x`
            * Damages `Owner` and `Friendly`
            * Friendly Fire Multiplier: `0.75x`
            * Shrapnel Count: `10`
            * Shrapnel Damage: `5.0`
* Semi-Auto AR **Rework**
    * Changed name from `Semi-Auto Rifle` to `Semi/Full-Auto AK Rifle`
    * Changed `Scope` Part
    * Changed `Receiver` Part
    * Changed `Front` Part
    * Changed `Magazine` Part
    * Changed `Stock` Part
    * Changed `Flashlight` Part
    * Decreased Direct Damage from `8.1` to `7.5`
    * Increased Reload Time from `1.9s` to `2.6s`
    * Increased Clip Size from `20` to `45`
    * Increased Max Ammo from `203` to `295`
    * Added two modes: Switch between Semi-Auto and Full-Auto
        * Semi-Auto:
            * Activated by using specific keybind trigger(Default Keybind: KeypadEnter[KeyConfig1])
        * Full-Auto:
            * Activated by using specific keybind trigger(Default Keybind: KeypadPlus[KeyConfig2])
* Foam Pistol:
    * Increased Glue Bubble Expansion Speed from `0.1x` to `0.25x`
    * Switched `ArmorShred` to `ShotModDebuff` property:
        * Applies `+30%` increased base damage(excluding precision & stagger) debuff on an enemy target for all sources
* Exp. Smart Rifle:
    * Changed `Front` Part
    * Changed `Receiver` Part
    * Added Trail Color similar to Glow Color
    * Decreased Projectile Speed from `45.0m` to `25.0m` per second
    * Decreased Projectile Lifetime from `30.0s` to `10.0s`
    * Increased Minimum Projectile Distance from `10.0m` to `25.0m`
    * Added `Shrapnel` property:
        * A simple failsafe mechanism to lower the impact of orbiting projectiles
* Heavy Revolver:
    * Changed `Stock` Part to prevent a log spamming issue.
* Tracker Pistol:
    * Changed `Front` Part(Scope Attachment)
* Tracker PDW:
    * Changed `Front` Part
    * Changed `Receiver` Part
* Tracker Rifle:
    * Changed `Front` Part
    * Changed `Receiver` Part
    * Changed `Magazine` Part
    * Increased Direct Damage from `35.1` to `40.1`
* Hemorrhage HEL Rifle:
    * Increased Effective Range from `26.0m` to `35.0m`
    * Decreased Lock-on Angle Requirement from `3` to `2` degrees
    * Decreased Lock-on Time from `1.0s` to `0.5s`
    * Increased Lock-on Decay Time from `0.6s` to `0.8s`
* Pump-Action Shotgun:
    * Increased Max Ammo from `58` to `70`
* Triple Barrel Shotgun:
    * Increased Max Ammo from `71` to `81`
* Explosive Burst Rifle:
    * Changed `Receiver` Part
    * changed `Sight` Part
* Explosive Shotgun:
    * Changed `Receiver` Part
    * changed `Front` Part
* Explosive Cannon:
    * Increased Maximum Explosion Damage from `45.0` to `50.0`
    * Increased Minimum Explosion Damage from `35.0` to `40.0`
* W-Pen Sniper:
    * Changed `Front` Part
    * Changed `Receiver` Part
    * Changed `Sight` Part
    * Removed `Magazine` Part
    * Increased Push for both Standing & Jumping by `+2.0m`
    * Decreased Push for Crouching by `-1.0m`
* Nano Gauss Rifle:
    * changed `Receiver` Part
    * Increased Push for both Standing & Jumping by `+2.0m`
    * Decreased Push for Crouching by `-1.0m` 

### Class Tweaks:
* Updated `GTFuckingXP` mod
* Specialist:
    * Increased Fog Repeller/Turbine Power from `+80%` to `+100%`
    * Increased Initial Ammo Penalty from `-30%` to `-40%`
    * Decreased Ammo Cost Efficiency Penalty from `-30%` to `-20%`
* Paramedic:
    * Decreased Ammo Cost Efficiency Penalty from `-20%` to `-15%`
* Quartermaster:
    * Decreased Damage Penalty from `-50%` to `-30%`
    * Added Initial Tool Ammo Penalty of `-20%`

### Booster Tweaks:
* Added `PingableJunkieSyringes` mod by JarheadHME
    * Custom syringes weren't pingable which can cause some miscommunications
* Revive Spd. & Health `Muted` Booster:
    * Increased Revive Speed bonus from `+10%` to `+20%`
* Revive Spd. & Health `Bold` Booster:
    * Increased Revive Speed bonus from `+15%` to `+25%`
* Revive Spd. & Health `Aggressive` Booster:
    * Increased Revive Speed bonus from `+20%` to `+30%`

### Tool Tweaks + Fixes:
* Updated `ExtraToolCustomization` mod
* Updated `DescriptiveWeaponStatShower` mod
    * Fixed custom turrets not having any stats shown in the tool select sceen
* Fog Repeller Consumable:
     * Decreased Minimum Consumable Loot Count from `5` to `4`
     * Decreased Maximum Consumable & Carry Limit Loot Count from `10` to `8`
* Search & Rescue Tool: **Improvement**
    * Increased Max Ammo from `30` to `40`
    * Removed Shell Casing ejection sound effects
    * Removed 3D Shooting sound effects for other players within the lobby
    * Changed aimed function to keybind-based modes
        * Mode 1:
            * Glowstick Launcher
            * Activated by using specific keybind trigger(Default Keybind: KeypadEnter[KeyConfig1])
            * Decreased Projectile Speed from `30.0m` to `25.0m` per second
        * Mode 2:
            * Fog Repeller Launcher
            * Activated by using specific keybind trigger(Default Keybind: KeypadPlus[KeyConfig2])
            * Decreased Projectile Speed from `20.0m` to `15.0m` per second
* 4-Burst Sentry:
    * Decreased Burst Delay from `2.0s` to `1.8s`
* Missile Sentry:
    * Added text description for traits
    * Fixed explosion not having friendly fire multiplier. *Oopsie...*
    * Increased Friendly Fire Multiplier from `-50%` to `-70%`
* Exterminatus Flamer:
    * Removed Shell Casing ejection sound effects
    * Removed 3D Shooting sound effects for other players within the lobby
    * Changed `Scope` Part
    * Decreased Direct Damage from `1.0` to `0.5`
    * Decreased Projectile Glow Intensity from `0.25` to `0.05` (still bright, but not as before)
    * Increased Clip Regen Delay from `3.0s` to `5.0s`

### Melee Tweaks + Fixes:
* Spear:
    * Increased Armor Pierce from `+15%` to `+20%`
    * Added `Push` Property when sprinting and charging heavy:
        * Sprint + Charge: `8.0m`
            * Based on charge amount starting from `50%`(4.0m) to `100%`(8.0m)
    * Added `ShotMod` Property when sprinting and charging heavy:
        * Increases damage of melee by `+30%`
            * Based on charge amount starting from `50%`(+15%) to `100%`(+30%)
* Sledgehammer:
    * Fixed armor shred modifier not working correctly
    * Increased Armor Shred from `-30%` to `-40%`

### Syringe Fixes:
* Fixed issue with SyringeID and ItemID duplications when descending on a rundown
* Fixed multiple instances of same syringe distribution in the same rundon.

### Miscellaneous Fixes:
* Changed the wording on the pack's tagline description again
* Updated README.md file
* Updated CHANGELOG.md file
    * Fixed typos in CHANGELOG.md for v2.2.0
    * Removed old patch notes pre-v2.0 to save space for Thunderstore character limit. Check Github Repo for old changelog.

---

### v2.2.0

### Class Tweaks:
* Updated `GTFuckingXP` mod
    * Removed `DoubleJump` mod dependecy (You're free to remove this mod)
* Improved text organization on class selection screen to improve readability.
* HEL Diver:
    * Changed class description to match tone similar to the other B-Company Division members

* Specialist:
    * Increased Glue Strength & Efficiency from `+25%` to `+30%`
    * Increased Fog Repeller/Turbine Power from `+75%` to `+80%`
    * Increased Glowstick Power from `+150%` to `+175%`

* Field Technician:
    * Increased Initial Tool Ammo from `+40%` to `+50%`
    * Decreased Sentry Damage from `+50%` to `+40%`

### Weapon Tweaks:
* Updated `ExtraWeaponCustomization` mod
* Reworked Maximum Effective Range for all guns: (At this range, guns will do minimal damage)
    * All gun's maximum effective range has been either `decreased` or `increased` to be `double of the minimum effective range.` For example: minimum of `25.0m` will have `50.0m` maximum range.
    * You won't feel much difference on smaller rooms or maps. You might feel some difference on medium rooms. And you will feel especially on larger rooms.
    * Of course the exception are short-range guns(Shotguns and SMGs) will require players to fight in closer engagments. So to compensate, their low effective ranges were slightly increased.
* Improved Visual Lerp Distance for projectile guns for better visual feedback when shooting.
* Projectiles now trigger tripmines.
* Triple Barrel Shotgun:
    * Increased Effective Range from `5.0m` to `6.0m`
* Pump Action Shotgun:
    * Increased Effective Range from `6.0m` to `7.0m`
* Explosive Shotgun:
    * Increased Effective Range from `6.0m` to `7.0m`
* Reserve MP1:
    * Increased Effective Range from `5.0m` to `6.0m`
* MP2:
    * Increased Effective Range from `6.0m` to `7.0m`
* Hemorrhage Shotgun:
    * Increased Effective Range from `8.0m` to `9.0m`
* Foam Shotgun:
    * Increased Effective Range from `8.0m` to `9.0m`
* Tracker PDW:
    * Increased Effective Range from `9.0m` to `10.0m`
* Tracker Pistol:
    * Increased Effective Range from `11.0m` to `12.0m`
* Added `Hitmarker Cooldown` of `1.0s` for all DoT weapons to prevent excessive sound effects.
* Medic Gun:
    * Changed `Sight` Part
    * Changed `Receiver` Part
* Exp. Smart Rifle:
    * Changed `Sight` Part
* MP2:
    * Added `Sight` Part
    * Decreased Aim Spread from `0.5x` to `0.4x`
    * Increased Clip Size from `50` to `60`
    * Increased Max Ammo from `737` to `747`
* Explosive Shotgun:
    * Added `Shrapnel` property
        * Shrapnel Damage: `5.0`
        * Shrapnel Count per bullet: `2`
        * Shrapnel Pierce: `1.0`
* Triple Barrel Shotgun:
    * Added `Push` property when using `Aim` Trait
        * Standing/Crouching/Jumping: `-12.0m`
* Bolt Pistol:
    * Added `Push` property when shooting based on standing/crouching/jumping
        * Standing: `-2.0m`
        * Crouching: `-1.0m`
        * Jumping: `-4.0m`
* Heavy Revolver:
    * Added `Push` property when shooting based on standing/crouching/jumping
        * Standing: `-2.0m`
        * Crouching: `1.0m`
        * Jumping: `-4.0m`
* Nano Gauss Rifle:
    * Changed Explosion SFX to be a bit more squishy
    * Added `Push` property when shooting based on standing/crouching/jumping
        * Standing: `-5.0m`
        * Crouching: `-3.0m`
        * Jumping: `-10.0m`
* W-Pen Sniper Rifle:
    * Added `Push` property when shooting based on standing/crouching/jumping
        * Standing: `-4.0m`
        * Crouching: `-2.0m`
        * Jumping: `-8.0m`
* Reserve HMG:
    * Added `Push` property when shooting based on standing/crouching/jumping
        * Standing: `-0.05m`
        * Crouching: `0.0m`
        * Jumping: `-0.1m`
* LMG:
    * Added `Push` property when shooting based on standing/crouching/jumping
        * Standing: `-0.3m`
        * Crouching: `0.0m`
        * Jumping: `-0.5m`
* Explosive Shotgun:
    * Added `Push` property when shooting based on standing/crouching/jumping
        * Standing: `-3.0m`
        * Crouching: `-1.0m`
        * Jumping: `-6.0m`

### Tool Addition & Tweaks:
* Updated `ExtraToolCustomization` mod
* Changed name of `Autotek Tagged Sniper Turret` to `Autotek Bio-Tag Sniper Turret`
* Explosive Mine Deployer:
    * Changed name of `Krieg Homeland Defense` to `Krieg Homeland Defense Tool`
    * Decreased Max Ammo from `16` to `12`
    * Increased Minimum Effective Distance from `5.0m` to `6.0m`
    * Increased Maximum Effective Distance from `10.0m` to `12.0m`
    * Decreased Beam Length from `20.0m` to `12.0m` to match with its max effective range
    * Increased Placement Time from `1.0s` to `1.5s`
    * Increased Placement Cooldown from `1.0s` to `1.5s`
    * Increased Pickup Time from `1.0s` to `2.0s`
    * Increased Placement Range from `2.5m` to `6.0m`    
* Consumable Foam Tripmine:
    * Increased Firing Delay from `0.0s` to `0.1s`
    * Increased Minimum Effective Distance from `2.5m` to `3.0m`
    * Decreased Maximum Effective Distance from `12.0m` to `10.0m`
    * Decreased Beam Length from `20.0m` to `10.0m`
    * Decreased Foam Bubble Count from `17` to `15`
    * Increased Placement Range from `2.5m` to `3.0m`
    * Decreased Placement Cooldown from `2.0s` to `0.5s`
* Consumable Explosive Mine:
    * Increased Placement Range from `2.5m` to `3.0m`
* Advanced Bio Tracker:
    * Changed name from `Advanced Thermal Tracker` to `Techman Advanced Thermal Tracker`
    * Increased Equip Time from `1.0s` to `1.5s`
    * Decreased Aim Transition Time from `0.5s` to `0.25s`
* C-Foam Launcher:
    * Increased Max Ammo from `156` to `178`    
* 4-Burst Turret:
    * Increased Direct Damage from `4.6` to `5.2`
    * Decreased Shot Delay from `0.1s` to `0.05s`
* Shotgun Turret:
    * Increased Direct Damage from `5.9` to `6.0`
    * Increased Pellet Count from `7` to `8`
    * Decreased Shot Delay from `1.0s` to `0.75s`
    * Increased Max Ammo from `91` to `121`
* HMG Turret:
    * Increased Direct Damage from `1.6` to `1.7`
* Sniper Turret:
    * Increased Direct Damage from `85.5` to `90.5`
* Added four **NEW** tools! C-Foam Snare, Cave & Rescue, Exterminatus Flamer and Rocket Sentry
* **C-Foam Snare:(C-Foam Mine Deployer):**
    * Max Ammo: `15`
    * Firing Delay: `0.5s`
    * Minimum Effective Distance: `7.5m`
    * Maximum Effective Distance: `15.0m`
    * Beam Length: `15.0m`
    * Foam Bubble Count: `25`
    * Placement Range: `6.0m`
    * Placement Time/Cooldown/Pickup: `2.0s`
* **Mastaba Search & Rescue:**
    * Primary Fire mode: `Glowstick Launcher`
        * Costs: `1` ammo per shot
        * Will trigger `booster conditionals`
        * Effected by `boosters/class`
    * Secondary Fire mode: `Fog Repeller Launcher`
        * Costs: `2` ammo per shot
        * Will trigger `booster conditionals`
        * Effected by `boosters/class`
    * Max Ammo: `30`
    * Silence:
        * Wake Up Radius: `4.0m`
        * Alert Radius: `8.0m`
        * Alert Amount: `40%` (Sleepers awake at 100%)
* **Bio-Tag Rocket Turret:**
* There is no stat description for this turret because of issues with vanilla GTFO not playing nice with another mod. Unfortunately, I cannot fix it on my end. Please refer to the wiki for stats.
    * Direct Damage: `5.0`
    * Explosive Damage: `40.0`
    * Explosive Radius: `4.5m`
    * Shot Delay: `4.5s`
    * Max Ammo `20`
    * Shrapnel Count: `40`
    * Shrapnel Damage: `5.0`
    * Ballistic Type: `Homing Projectile`
    * Homing Priority: `Highest HP`
    * Homing Targeting: `Body`
    * Fires only at `Tagged` targets
    * Effective Range: `40.0m`
    * Friendly Fire: `50%` (Otherwise everyone will die)
    * Placement Time: `0.5s`
    * Pickup Time: `1.5s`
    * Deploy Time: `6.0s`
    * Scan Delay: `1.0s`
    * Scan Color: `Purple`
* **Exterminatus Flamer:**
    * Direct Damage: `1.0`
    * Multishot: `5.0x`
    * Bullet Hit Size: `+0.5m`
    * Pierce Targets: `2.0`
    * Stagger Multiplier: `10.0x`
    * Ballistics Type: `Slow Projectile Gravity`
    * Projectile Speed: `8.0m` per second
    * Projectile Lifetime: `5.0s`
    * Damage-Over-Time per Stack: `6.0`
    * DoT Stack Limit: `10`
    * DoT Duration: `10.0s`
    * Damage Interval: `2.0x`
    * DoT Stagger Multiplier: `1.0x`
    * DoT Friendly Multiplier: `0.5x`
    * Cannot Reload, Clip Regen from Reserves after Firing
    * Clip Regen: `5.0` per second
    * Clip Regen Delay: `3.0s`
    * Max Ammo: `1000`
    * Clip Size: `100`
    * Explosion on Death, applies 1 stack of DoT
    * Explosion Damage: `1.0`
    * Explosion Radius: `3.5m`
    * Explosion Stagger Multiplier: `5.0x`
    * ChargeUp Time: `0.4s`
    * Slow Fire Rate, must Accelerate to increase Fire Rate
    * Flames will ricochet off of walls at an extremely slow speed
    * Flames will "stay" on the ground up to a few seconds which will apply damage

### Melee Tweaks:
* Sledgehammer:
    * Increased Armor Shred Duration from `4.0s` to `4.5s`

### Booster Tweaks:
* Changed text from `99 Uses Left` to `Infinite Uses`
* Initial Main/Special Ammo `Muted` Booster:
    * Fixed boosters showing the wrong value of `14%`
* Initial Main/Special Ammo `Aggressive` Booster:
    * Increased Main/Special ammo bonus from `25%` to `35%`
* Initial Tool Ammo `Muted` Booster:
    * Increased Tool ammo bonus from `10%` to `15%`
* Initial Tool Ammo `Aggressive` Booster:
    * Increased Tool ammo bonus from `20%` to `35%`
* Regen Cap/Speed `Bold` Booster:
    * Changed Condition from `Human Proximity` to `Glowstick Radius`
* Tripmine Damage `Bold` Booster:
    * Changed Condition from `Holding Tool` to `Human Proximity`

### Miscellaneous Tweaks + Fixes:
* Moved Minimap location
* Fixed various issues:
    * Fixed errors of duplicate weapon gear parts
    * Fixed Gear Category duplicate data blocks
    * Fixed errors with Template.json in EWC being loaded
    * Fixed errors regarding reserve shotgun and explosive shotgun's spread being not considered
* Updated README.md file
    * Added more tools into the tool section
    * Improved the tagline of the modpack to better describe the modpack's vision
* Removed old Dev Notes up v2.1.0 in CHANGELOD.md to make space. Old changelog with all dev notes will be kept up in Github repo.

---