This is the list of(mostly just graphics) addresses I found(and managed to identify at least a bit) using Crystaltile2<br>
Reference for enemy and character names: https://megaman.fandom.com/wiki/Mega_Man_ZX_database<br>
Addresses are roughly 0x2CC00 after JP addresses
| Address | Description | Additional Notes |
| - | - | - |
| 00004000 | Start of arm9.bin |
| 0000C8A9 | alignment when drawing scaled and rotated sprites | 00=don't draw; 01=left align; 02=center align(normal); 03=additive left align; 04=additive center align; |
| 0000EF89 | npc ai related stuff | 00=freak out when enemy killed; 20=enemies don't respawn(+some other side effects); 2c=normal; 80=crash when enemy in sight; ff=crash at intro cutscene; |
| 0000F0F8 | what should happen if player is paralyzed twice in a row | 00=die; 5B=normal; 80=crash?; FF=receive knock back; |
| 00014EA4 | universal scale divider of 3d models(00 makes 3d models not display) |
| 00016118 | something to do with "Continue" option in title screen |
| 0001F785 | something to do with item count in pause menu's items screen |
| 000466A8 | 00=If you go somewhere in area-H, you disappear???; A0=normal |
| 00093400 | Start of arm9 overlay table |
| 00094400 | Start of arm9 overlays |
| 0014DE4B | End of arm9 overlays |
| 0014E000 | Start of arm7.bin |
| 00176800 | Start of fnt.bin |
| 00177A00 | Start of fat.bin |
| 00178A00 | Start of banner.bin | offset 0x20, GBA 4bpp, 32x32 pixels, image pattern=ObjH-1234 |
| 00301450 | boss explosions |
| 00584A84 | credits gfx | GBA 4bpp |
| 00618398 | Area-E tileset | GBA 8bpp |
| 00718248 | subscreen UI(JP) | GBA 4bpp |
| 00722A48 | subscreen UI | GBA 4bpp |
| 00728688 | subscreen "M.E.G.A. SYSTEM" |
| 007F9E00 | Start of face.bin | Mugshots, GBA 8bpp, 6x7 images |
| 007FA9E0 | Dialogue mugshots | GBA 8bpp |
| 00863E00 ~ 864D48 | Start of font_pal.bin | English Font, NDS 1bpp, 8x16 pixels per tile |
| 00864E00 | Start of g01.bin | Graphics, GBA 8bpp |
| 0086E720 | Area G tileset? |
| 00889458 | Area G tileset2? |
| 0088BBD8 | Flames bg animation frame0 |
| 0088FC18 | Flames bg animation frame1 |
| 00893C58 | Flames bg animation frame2 |
| 00897C98 | Flames bg animation frame3 |
| 0089BCD8 | Flames bg animation frame4 |
| 008A3000 | Start of g02.bin |
| 008C2400 | Start of g03.bin | Graphics, GBA 8bpp |
| 008D4F20 | Flames bg animation frame0 |
| 008D8F60 | Flames bg animation frame1 |
| 008DCFA0 | Flames bg animation frame2 |
| 008E0FE0 | Flames bg animation frame3 |
| 008E5020 | Flames bg animation frame4 |
| 008EB400 | Start of g04.bin |
| 008F7E00 | Start of g05.bin |
| 00936C00 | Start of g_back_usa.bin | Save menu, GBA 8bpp |
| 0094CA00 | Start of g_over_usa.bin | Game over, GBA 8bpp |
| 0094CA84 | "Retry Mission"(unselected) |
| 0094D504 | "GAME OVER" |
| 0094DEC4 | "Retry Mission"(selected) |
| 0094E704 | "Abort M"(Abort Mission, selected) |
| 0094EC44 | "Abort M"(Abort Mission, unselected) |
| 0094F184 | "Abort Quest"(selected) |
| 0094F944 | "Abort Quest"(unselected) |
| 00950084 | "Continue From Save Point"(selected) |
| 00950C84 | "Continue From Save Point"(unselected) |
| 00951904 | "Exit Game" (selected) |
| 00952084 | "Retry Quest" (selected) |
| 00952744 | "Exit Game" (unselected) |
| 00952DC4 | "Retry Quest" (unselected) |
| 00953644 | Game over background |
| 0095E62C | Unknown bold text with bars over and under(?) | GBA 8bpp |
| 0098FFA0 | Security door animals |
| 00B8E000 | Start of j04.bin | Graphics, GBA 8bpp |
| 00BA2230 | Meteor with tentacles??? |
| 00C13600 | Start of k02.bin | Graphics, GBA 8bpp |
| 00C18BB4 | Lava? |
| 00C1DC00 | Start of k03.bin | Graphics, GBA 8bpp |
| 00C39978 | Lava animations part2? |
| 00C3EB78 | Lava with walls? + containers |
| | |
| 00C9F600 | Start of l01.bin | Graphics, GBA 8bpp |
| 00CC00EC | Slither Inc. Sphenalauncher spawner |
| 00D6B400 | Start of lmlevel.bin |
| 00D6B424 | "Lv 1 2 3 4 VICTORY!" | GBA 8bpp, tile width 4 |
| 00D6F000 | Start of lmlevel_usa.bin |
| 00D6F024 | "Lv 1 2 3 4 VICTORY!" | GBA 8bpp, tile width 4 |
| 00E03600 | Start of miss.bin |
| 00E03630 | Area/Mission select menu | GBA 8bpp |
| 00E08800 | Start of miss_usa.bin |
| 00E08830 | Area/Mission select menu | GBA 8bpp |
| 00E0DA00 | model.bin | The game's 3d models(unused) |
| 00E0DA18 | z_ring00_01_bmerge6 | possibly the ring with "X" on it in title screen |
| 00E114B8 | z_ring00_01_bmerge7 | possibly the ring with "Z" on it in title screen |
| 00E15334 | z_ring00_01_yajirusi00 | arrows in the title screen cutscene(yajirusi means arrow) |
| 00E5F1D0 | Area-D background effects(?) and explosions/smoke |
| 00F09004 | Start of obj_fnt.bin | Sprites&Background, mostly GBA 4bpp |
| 00F09818 | Common Sprites, generic explosion | GBA 8bpp |
| 00F0C818 | Dash effect | GBA 8bpp |
| 00F0DA18 | entering water effect? | GBA 8bpp |
| 00F0E218 | small dust effect? | GBA 8bpp |
| 00F0F318 | emotion bubbles | GBA 8bpp |
| 00F0FB18 | Mission icon(Giro Express logo) | GBA 8bpp |
| 00F11D18 | Generic enemy/player projectile | GBA 8bpp |
| 00F1246C | Common sprites 2? |
| 00F13440 | Model Z(boss) slashes |
| 00F14394 | Model Z(boss) projectiles |
| 00F151E8 | [Eyeballoon](https://megaman.fandom.com/wiki/Eyeballoon) |
| 00F1815C | [Crickaleap](https://megaman.fandom.com/wiki/Crickaleap) |
| 00F18FB0 | [Galleon Hunter](https://megaman.fandom.com/wiki/Galleon#Galleon_Hunter) |
| 00F1D1F8 | [Presto Cannon](https://megaman.fandom.com/wiki/Presto_Cannon) |
| 00F200EC | [Tornado Fencer](https://megaman.fandom.com/wiki/Tornado_Fencer) |
| 00F22140 | [Sphenalauncher](https://megaman.fandom.com/wiki/Sphenalauncher)'s missiles |
| 00F22E74 | Area H smoke? |
| 00F23DC8 | [Cutting Gyro](https://megaman.fandom.com/wiki/Cutting_Gyro) |
| 00F2541C | [Auto Counter ECO](https://megaman.fandom.com/wiki/Auto_Counter#Auto_Counter_ECO) |
| 00F272F0 | [Mechadragon](https://megaman.fandom.com/wiki/Mechadragon) |
| 00F27AC4 | box getting destroyed |
| 00F28418 | Model Fx one-use gate buttons |
| 00F28A0C | [Giga Aspis](https://megaman.fandom.com/wiki/Giga_Aspis)'s body fragments |
| 00F2B480 | [Giga Aspis](https://megaman.fandom.com/wiki/Giga_Aspis)'s tail spike | GBA 8bpp |
| 00F2C4B4 | Rocks and bubbles |
| 00F2D17C | Platform |
| 00F2E6B0 | Area E electric barrier wheel |
| 00F310EC | Background ship parts? |
| 00F323A0 | [Chain Anchor](https://megaman.fandom.com/wiki/Chain_Anchor) |
| 00F331F4 | Mechanism of some sort. might be related to [Rayfly](https://megaman.fandom.com/wiki/Rayfly) |
| 00F34028 | [Rayfly](https://megaman.fandom.com/wiki/Rayfly)'s containers |
| 00F3609C | [Rayfly](https://megaman.fandom.com/wiki/Rayfly)'s destructible containers |
| 00F368F0 | [Galleon Sledder](https://megaman.fandom.com/wiki/Galleon_Sledder) thrusters and projectiles|
| 00F391E4 | Big rock and weird shapes and particles |
| 00F3A4B8 | [Bee Rockets](https://megaman.fandom.com/wiki/Bee_Rockets) |
| 00F3D0E0 | Burnable spiky plant obstacle | GBA 8bpp |
| 00F3D914 | Cat | GBA 8bpp |
| 00F3E6D8 | Broken pipes(?) |
| 00F3FD6C | Small rock? |
| 00F40040 | Common destructible block(4x4 images) |
| 00F40814 | Area-G Fire |
| 00F41768 | [King Flyer](https://megaman.fandom.com/wiki/King_Flyer#Mega_Man_ZX)'s right(front) propeller |
| 00F4305C | [King Flyer](https://megaman.fandom.com/wiki/King_Flyer#Mega_Man_ZX)'s left(back) propeller |
| 00F448B0 | [Fly Chopper](https://megaman.fandom.com/wiki/Fly_Chopper) |
| 00F45804 | Smoke ball? |
| 00F46958 | [Hivolt](https://megaman.fandom.com/wiki/Hivolt_the_Raptoroid) hands |
| 00F4832C | [Hivolt](https://megaman.fandom.com/wiki/Hivolt_the_Raptoroid) attacks |
| 00F4C300 | Circles(???) |
| 00F4D254 | [Tentalamia](https://megaman.fandom.com/wiki/Tentalamia) attacks(yellow tentacle and red tentacle) |
| 00F4FD08 | [Tentalamia](https://megaman.fandom.com/wiki/Tentalamia) attacks(blue tentacle and [Bora Bora](https://megaman.fandom.com/wiki/Bora_Bora)) |
| 00F510DC | [Tentalamia](https://megaman.fandom.com/wiki/Tentalamia) projectiles |
| 00F52E10 | [Tentalamia](https://megaman.fandom.com/wiki/Tentalamia)'s tentacle body fragments |
| 00F53344 | Elevator |
| 00F54798 | Launch pod? |
| 00F55728 | "MISSION FAILED" | Each letter is only present once |
| 00F56248 | "MISSION START" | Each letter is only present once |
| 00F56B68 | "GAME OVER" | Each letter is only present once |
| 00F57688 | "MISSION COMPLETE" | Each letter is only present once |
| 00F584DC | AREA text |
| 00F5B55C | Disk numbers/letters |
| 00F5BA90 | [Omega](https://megaman.fandom.com/wiki/Omega) projectiles? |
| 00F5DD64 | Rocks |
| 00F5E0B8 | [Omega](https://megaman.fandom.com/wiki/Omega)'s charge particles? |
| 00F5E98C | Basic item set |
| 00F5FD60 | [Protectos](https://megaman.fandom.com/wiki/Protectos_the_Goreroid) missile |
| 00F60F34 | [Protectos](https://megaman.fandom.com/wiki/Protectos_the_Goreroid) explosions/bombs |
| 00F67D88 | [Hover Cannon](https://megaman.fandom.com/wiki/Hover_Cannon) + projectiles |
| 00F6A75C | Rocks(?) | GBA 8bpp |
| 00F6B010 | Rocks(?)2 | GBA 8bpp |
| | |
| 00F6DB6C | Mini Mettaur and [Remettaur](https://megaman.fandom.com/wiki/Remettaur) |
| 00F6EB60 | [Pattrolaur](https://megaman.fandom.com/wiki/Pattrolaur)
| 00F704B4 | [Warp Prism](https://megaman.fandom.com/wiki/Warp_Prism) |
| | |
| 00F73A30 | Rock tile? |
| 00F73BE4 | witch doll |
| 00F73E38 | Pause menu graphics |
| 00F75C54 | Pause menu elements and weapons |
| 00F77BB0 | [Marine General](https://megaman.fandom.com/wiki/Marine_General)
| | |
| 00F807BC | Revolver lobster enemy |
| 00F84C58 | Exploding hopper enemy |
| 00F86D80 | [Valkyraffe](https://megaman.fandom.com/wiki/Valkyraffe)
| 00F94C0C | Model P first boss bomb |
| 00F98050 | Area-H train |
| 00F9AD58 | Popcornthrower enemy |
| 00F9C9E0 | Model L first boss part |
| 00FA1D9C | Bursting lava |
| 00FAFD54 | Big sphere |
| 00FC76A8 | Turret platform |
| 00FC877C | Underwater turret mgoon |
| 00FCAD70 | Model P second boss bomb |
| 00FCCAE4 | Maverick goon(rlauncher) |
| 00FCEE8C | Electric capsule enemy |
| 00FCFF60 | Turtle enemy |
| 00FD2D28 | Mouse enemy |
| 00FD50DC | Bat enemy |
| 00FD72E4 | "MEGA MAN"(title screen) | GBA 8bpp |
| 00FD944C | Possibly title screen related |
| 00FDBE0C | Title screen menus |
| 00FDE460 | Title screen cursor |
| 00FDEA14 | [Electric Dart](https://megaman.fandom.com/wiki/Electric_Dart) carapace |
| 00FE16E8 | [Electric Dart](https://megaman.fandom.com/wiki/Electric_Dart) |
| 00FE373C | [Galleon Wing](https://megaman.fandom.com/wiki/Galleon_Wing) |
| 00FE4610 | [Lurerre](https://megaman.fandom.com/wiki/Lurerre_the_Abysroid) missile |
| 00FE4F64 | Ladder |
| 00FE5B38 | [Prometheus](https://megaman.fandom.com/wiki/Prometheus) aura |
| 00FE6878 | [Prometheus](https://megaman.fandom.com/wiki/Prometheus)'s skulls |
| 00FE7A98 | [Prometheus](https://megaman.fandom.com/wiki/Prometheus)'s orbs |
| 00FE80F8 | [Prometheus](https://megaman.fandom.com/wiki/Prometheus) spike rays |
| 00FE8D38 | [Prometheus](https://megaman.fandom.com/wiki/Prometheus) spikes(vertical) |
| 00FE9AD8 | [Prometheus](https://megaman.fandom.com/wiki/Prometheus) spikes(horizontal) |
| 00FEA998 | [Prometheus](https://megaman.fandom.com/wiki/Prometheus) spikes2(vertical) |
| 00FEB458 | [Prometheus](https://megaman.fandom.com/wiki/Prometheus) spikes2(horizontal) |
| 00FEC318 | [Prometheus](https://megaman.fandom.com/wiki/Prometheus) fire |
| 00FEDBB0 | [Prometheus](https://megaman.fandom.com/wiki/Prometheus) slashes |
| 00FF0124 | [Orehawk](https://megaman.fandom.com/wiki/Orehawk) |
| | |
| 00FF46F8 | [Orehawk](https://megaman.fandom.com/wiki/Orehawk) projectile? |
| 00FF4C6C | [Steephinx](https://megaman.fandom.com/wiki/Steephinx) |
| 00FFA934 | [Diadrake](https://megaman.fandom.com/wiki/Diadrake) |
| 00FFDF88 | [Diadrake](https://megaman.fandom.com/wiki/Diadrake) projectiles? |
| 01009CD0 | [Serpent (2nd form)](https://megaman.fandom.com/wiki/Serpent#Second_form) |
| 0100B304 | [Model W Core](https://megaman.fandom.com/wiki/Model_W?file=Model-W_Core.png#Model_W) |
| 0101DD1C | Chips |
| 01014E04 | Wheel enemy |
| 0102A400 | Circus lamp |
| 0102E604 | Circus toy grabber |
| 01031604 | Minigame diamond |
| 0103E484 | Guardian soldier |
| 01043150 | [Serpent](https://megaman.fandom.com/wiki/Serpent) |
| | |
| 010770D0 | Model Fx bulletedit |
| 0107AE04 | save data text |
| | |
| 0107E418 | Model Zx(tripleslash) |
| | |
| 01088F20 | Model Hx enemy radar gfx |
| 01089194 | Biometel Model W |
| | |
| 010A68F0 | Model Fx bullet edittext |
| 010A79E4 | Pause menu selectable UI and health |
| 010A99C8 | X/Zx projectiles |
| 010ABB08 | Zx slashes |
| 010C51B8 | Hx slashes |
| 010D88B0 | Lx slashes |
| 010F2578 | Ox slashes |
| 0110FD04 | Model select Blogo |
| 011104D4 | Biometal |
| | |
| 01112FF8 | Vent |
| 0112EA04 | Aile |
| 01149B44 | Model X |
| 0116C204 | Model Zx |
| 011A3624 | Model Hx |
| 011C0A04 | Model Lx |
| 011D3C04 | Model Hx |
| 01219C04 | Model Lx(Part2) |
| 012471EC | Model Px |
| 01267370 | Px attack animations |
| 01279D2C | Model Ox |
| 0129A20C | Model Ox attack animations |
| 012BD754 | Weapon charge particles |
| 012BEB5C | Weapon charge particles(secondary)|
| 012BF390 | Dash "sonic" effect |
| 012BF864 | [cyber-elf](https://megaman.fandom.com/wiki/Cyber-elf) trail |
| 012C0098 | [cyber-elf](https://megaman.fandom.com/wiki/Cyber-elf) |
| 012C06BC | transform aura(Vent) |
| 012C1B40 | transform aura(Aile) |
| 012C2FB8 | transform aura(Model X) |
| 012C6164 | transform aura(Model Zx) |
| 012C941C | transform aura(Model Hx) |
| 012CC5C8 | transform aura(Model Fx) |
| 012CF894 | transform aura(Model Lx) |
| 012D2CC0 | transform aura(Model Px) |
| 012D5FCC | transform aura(Model Ox) |
| 012D9348 | [Model Z](https://megaman.fandom.com/wiki/Girouette#Giro_(Model_Z)) |
| 012F238C | [Model Z](https://megaman.fandom.com/wiki/Girouette#Giro_(Model_Z))'s slashes |
| 012FC1AC | [Sphenalauncher](https://megaman.fandom.com/wiki/Sphenalauncher) |
| 013014E0 | [Crushpactor](https://megaman.fandom.com/wiki/Crushpactor)'s upper body |
| 0130313C | [Crushpactor](https://megaman.fandom.com/wiki/Crushpactor)'s lower body + wheels |
| 013073E4 | [Crushpactor](https://megaman.fandom.com/wiki/Crushpactor)'s spiked roller + mechanical arm |
| 0131193C | [Crushpactor](https://megaman.fandom.com/wiki/Crushpactor)'s mechanical arm(part2) |
| 013128F8 | [Crushpactor](https://megaman.fandom.com/wiki/Crushpactor)'s lower body + wheels(part2) |
| 01313594 | [Crushpactor](https://megaman.fandom.com/wiki/Crushpactor)'s laser cannon |
| 01314628 | [Crushpactor](https://megaman.fandom.com/wiki/Crushpactor)'s laser cannon(destroyed) |
| 013148AC | [Crushpactor](https://megaman.fandom.com/wiki/Crushpactor)'s laser | 8x8 images |
| 0131F0FC | Model Fx gate |
| 01323124 | City truck |
| 01323E6C | [Giga Aspis](https://megaman.fandom.com/wiki/Giga_Aspis)'s head part |
| 01326138 | [Lava Demon](https://megaman.fandom.com/wiki/Lava_Demon)'s upper body | 8x8 images |
| 01336378 | [Lava Demon](https://megaman.fandom.com/wiki/Lava_Demon)'s spawning laser |
| 01338FB8 | [Lava Demon](https://megaman.fandom.com/wiki/Lava_Demon)'s lava animations |
| 013501A8 | [Lava Demon](https://megaman.fandom.com/wiki/Lava_Demon)'s lower body |
| 0135F9F8 | [Galleon Hunter](https://megaman.fandom.com/wiki/Galleon#Galleon_Hunter)'s body |
| 0135FFD8 | [Galleon Hunter](https://megaman.fandom.com/wiki/Galleon#Galleon_Hunter)'s head |
| 013607BC | [Lava Demon](https://megaman.fandom.com/wiki/Lava_Demon)'s lava animations(part2) |
| 01369984 | [King Flyer](https://megaman.fandom.com/wiki/King_Flyer#Mega_Man_ZX)'s body and head |
| 0136E0F8 | [Hivolt](https://megaman.fandom.com/wiki/Hivolt_the_Raptoroid)'s body animations |
| 013736B8 | [Hivolt](https://megaman.fandom.com/wiki/Hivolt_the_Raptoroid)'s dash animation |
| 01379338 | [Hivolt](https://megaman.fandom.com/wiki/Hivolt_the_Raptoroid)'s slashes |
| 013887B8 | [Hivolt](https://megaman.fandom.com/wiki/Hivolt_the_Raptoroid)'s lasers from above body animation |
| 01392778 | [Hivolt](https://megaman.fandom.com/wiki/Hivolt_the_Raptoroid)'s silhouette |
| 01394458 | [Omega](https://megaman.fandom.com/wiki/Omega) |
| 013A92D4 | [Omega](https://megaman.fandom.com/wiki/Omega)'s slashes |
| 013B41F8 | Health bars + icons |
| 013B6608 | pipes tileset? | GBA 8bpp |
| 013BA0D0 | wall tileset? | GBA 8bpp |
| 013BEF18 | Area-G and Area-I doors | GBA 8bpp |
| 013C53C0 | [Protectos](https://megaman.fandom.com/wiki/Protectos_the_Goreroid) |
| 013E819F | default type door(background) | GBA 8bpp |
| 013EB3B4 | drill + big propulsion effect |
| 013EC198 | [Transerver](https://megaman.fandom.com/wiki/Teleportation?so=search#Transerver) computer |
| 013F41DC | [Transerver](https://megaman.fandom.com/wiki/Teleportation?so=search#Transerver) teleporter |
| 01408218 | [Transerver](https://megaman.fandom.com/wiki/Teleportation?so=search#Transerver) computer teleport animation??? |
| 01413964 | [Fistleo](https://megaman.fandom.com/wiki/Fistleo_the_Predatoroid) |
| 014363CC | [Frostybear](https://megaman.fandom.com/wiki/Frostybear) |
| 01442BD4 | [Powmettaur](https://megaman.fandom.com/wiki/Met#Powmettaur) |
| 01445834 | [Powmettaur](https://megaman.fandom.com/wiki/Met#Powmettaur)'s intro animation |
| 01445F44 | [Hurricaune](https://megaman.fandom.com/wiki/Hurricaune_the_Wolveroid) |
| 01469F00 | [Hurricaune](https://megaman.fandom.com/wiki/Hurricaune_the_Wolveroid)'s projectiles |
| 0146F50C | [Purprill](https://megaman.fandom.com/wiki/Purprill_the_Mandroid) |
| 0148FDCC | [Purprill](https://megaman.fandom.com/wiki/Purprill_the_Mandroid)'s spinning animation |
| 01495EB0 | [Purprill](https://megaman.fandom.com/wiki/Purprill_the_Mandroid)'s bomb |
| 01496250 | explosion of [Purprill](https://megaman.fandom.com/wiki/Purprill_the_Mandroid)'s bomb | 8x8 image |
| 0149C198 | [Giro](https://megaman.fandom.com/wiki/Girouette) |
| 014A0538 | [Giro](https://megaman.fandom.com/wiki/Girouette)'s [Cyber-elf](https://megaman.fandom.com/wiki/Cyber-elf)? |
| 014A0758 | [Giro](https://megaman.fandom.com/wiki/Girouette)'s Cyber-elf-to-humanoid transformation |
| 014A1CF8 | [Giro](https://megaman.fandom.com/wiki/Girouette)'s [Cyber-elf](https://megaman.fandom.com/wiki/Cyber-elf) trail |
| 014A2018 | [Giro](https://megaman.fandom.com/wiki/Girouette) ducking under his bike and watching Vent/Aile fall |
| 014A2C1C | Intro cutscene birds |
| 014A39DC | [Prairie](https://megaman.fandom.com/wiki/Prairie) |
| 014A91FC | [Prairie](https://megaman.fandom.com/wiki/Prairie)'s Stuffed animal |
| 014AA090 | [Giro](https://megaman.fandom.com/wiki/Girouette) and [Vent](https://megaman.fandom.com/wiki/Vent)/[Aile](https://megaman.fandom.com/wiki/Aile)'s bike, respectively | Giro's bike is in one piece, while the player's bike is in multiple chunks. This is probably due to the player's bike having an explosion animation, contrarily to Giro's bike. |
| 014AAE04 | Biometal Model X |
| 014AE6F4 | [Carrelet](https://megaman.fandom.com/wiki/Guardians#Carrelet)|
| 014AE954 | [Thon](https://megaman.fandom.com/wiki/Guardians#Thon) |
| 014AEDF4 | [Congre](https://megaman.fandom.com/wiki/Guardians#Congre) |
| 014AF574 | [Hareng](https://megaman.fandom.com/wiki/Guardians#Hareng) |
| 014AF814 | [Scombrésoce](https://megaman.fandom.com/wiki/Guardians#Scombr%C3%A9soce) |
| 014AFAB4 | [Truite](https://megaman.fandom.com/wiki/Guardians#Truite) |
| 014B0414 | [Sardine](https://megaman.fandom.com/wiki/Guardians#Sardine) |
| 014B13F0 | [Fleuve](https://megaman.fandom.com/wiki/Guardians#Fleuve) |
| 014B32B0 | [Serpent(1st form)](https://megaman.fandom.com/wiki/Serpent#First_form)(8x8 tiles) |
| 014DB54C | [Leganchor](https://megaman.fandom.com/wiki/Leganchor_the_Gelroid)'s face |
| 014E237C | [Prometheus](https://megaman.fandom.com/wiki/Prometheus)(Boss) |
| 014FB6F4 | [Heat Face](https://megaman.fandom.com/wiki/Face#Heat_Face) |
| 01502210 | [Lurrere](https://megaman.fandom.com/wiki/Lurerre_the_Abysroid)'s fish part |
| 0150F004 | Pandora |
| 01514C04 | Biometal Model Z+H |
| 01518604 | Biometal Model P+H |
| | |
| 01574404 | Pandora(Boss) |
| | |
| 015B6004 | Model Fx(ladder+shootup) |
| | |
| 015C3404 | Pandora projectiles |
| 015C73C4 | End of obj_fnt.bin |
| 02162400 | Start of sub_usa.bin | GBA 8bpp |
| 0216269C | Pause menu  graphics |
| | |
| 0217C4BC | Vent pause menu mugshots |
| 02230800 | Start of title.bin | GBA 8bpp |
| 022410E4 | Vent/aile Model Zx (title screen cutscene) |
| 02248EE4 | Title screen cutscene Vent & aile Model X |
| 02251024 | Title screen Vent/aile Model Zx |
| 0225CD64 | Character select Vent and Aile |
| 02279600 | Start of title_usa.bin | GBA 8bpp |
| 02287ED4 | Vent/aile Model Zx (title screen cutscene) |
| 0228FCD4 | Title screen cutscene Vent & aile Model X |
| 02297E14 | Title screen Vent/aile Model Zx | image 32x24 tiles of 8 pixels |
| 022A3E14 | Character select Vent and Aile |
| 0231C990 | Model W core dithering??? |
| 0236C804 | cyber-elf graphics |