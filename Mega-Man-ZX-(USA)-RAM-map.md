I found this [model adjustment lua script](https://github.com/GameDJ/MMZX_Adjustments_Lua/blob/main/MMZX%20Adjustments%20by%20Meta_X.lua)(not made by me) that contains many RAM addresses.

Here is the map of any useful RAM addresses I(or other people) found(WIP, currently at: adr_px_kunai_angles):
| Address | Description | Additional notes |
| --- | --- | --- |
| 0x020F73AC | definite model | model equipped; values are same as model |
| 0x021045D2 | obtained models | 00 = hu + x; +00000001 = zx; +00000002 = hx; +00000008 = lx; +00000020 = fx; +00000080 = px; +00000200 = hx; <br>+00000800 = lx; +00002000 = fx; +00008000 = px; +00020000 = ox; +00080000 = hu; |
| 0x02108228 | current room | |
| 0x0214FB12 | player direction | 8F for left and 9F for right; like for the other two direction values, pressing directionnal button will reset direction while pressed. |
| 0x0214FB19 | grounded state | 0=ground, 1=air, 2=wall |
| 0x0214FB1A | jump state | 00=idle, 01=jumping/sliding/walking, 02=falling/walljumping/dashing (probably used in-game for wether or not you can jump again) |
| 0x0214FB1B | jump state1 | 00=jumping/sliding, 01=falling/walljumping, 02=walk, 03=landing, 0A=idle |
| 0x0214FB5A | player gfx direction | 00 for left and 10 for right |
| 0x0214FB5C | player gfx offset direction | 00 for left and 01 for right |
| 0x0214FB64 | x pos | 4 bytes |
| 0x0214FB68 | y pos | 4 bytes |
| 0x0214FB6D | x vel | |
| 0x0214FB71 | y vel | |
| 0x0214FB72 | y vel is going up 1 | |
| 0x0214FB73 | y vel is going up 2 | |
| 0x0214FBB2 | player hp | |
| 0x0214FBC6 | | current horizontal room screen ? |
| 0x0214FBD2 | far from higher ceiling | 00 when player touches ceiling, 01 else |
| 0x0214FC2D | overdrive | 0x40 for inactive(is also set to value when attacking and inactive); 0x41 for active and hasn't attacked yet; 0x43 for has attaked once or more and active; 0x42 for stopped attacking and inactive |
| 0x0214FC36 | last ability id | Refers to the current attack id. refreshes each time you use an "ability". Changes to FF if tranforms to Hu |
| 0x0214FC37 | | dashslash speed / frames left until buster animation ends (starts when is-currently-fireing-projectile part of the animation ends)? |
| 0x0214FC38 | main charge | charge time indicator (stops at max charge level, 0x60) |
| 0x0214FC39 | sub charge | charge time indicator (stops at max charge level, 0x60) |
| 0x0214FC48 | action id | |
| 0x0214FC74 | model | model selected; 0=hu, 1=x, 2=zx, 3=hx, 4=fx, 5=lx, 6=px, 7=ox |
| 0x0214FC95 | HX WE | |
| 0x0214FC96 | FX WE | |
| 0x0214FC97 | LX WE | |
| 0x0214FC98 | PX WE | |
| 0x0214FCAC | equipped chips | |
| 0x0214FD3C | jump state2 | 01 is on ground |
| 0x0214FD3E | ceiling touched | 01 when touched, 0x81 when 'special' ceiling touched, 00 else |
| 0x0214FD44 | jump state3 | same behavior as above but becomes 0B instead of 01 |
| 0x0214FD46 | ceiling touched1 | same behavior as ceiling touched but becomes 02 instead of 01 |
| 0x02150270 | player hp? |
| 0x02150271 | current model WE | |
| 0x02150275 | current model WE cap | |
| 0x021506F4 | LX sled 3 vel |
| 0x021507C4 | LX sled 2 vel |
| 0x02150894 | LX sled 1 vel |
| 0x021602B7 | is model X available(changes on death only;00 = no 80 = yes) |
| 0x02160494 | Model when entering room |