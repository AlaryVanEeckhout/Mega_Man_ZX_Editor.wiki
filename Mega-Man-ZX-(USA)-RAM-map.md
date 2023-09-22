Many RAM addresses were found in this [model adjustment lua script](https://github.com/GameDJ/MMZX_Adjustments_Lua/blob/main/MMZX%20Adjustments%20by%20Meta_X.lua)(not made by me).

Here are values that I found myself while tweaking the MMZX script:
| Address | Description | Additional notes |
| --- | --- | --- |
| 0x021045D2 | obtained models | 00 = hu + x; +00000001 = zx; +00000002 = hx; +00000008 = lx; +00000020 = fx; +00000080 = px; +00000200 = hx; <br>+00000800 = lx; +00002000 = fx; +00008000 = px; +00020000 = ox; +00080000 = hu; |
| 0x0214FB12 | player direction | 8F for left and 9F for right; like for the other two direction values, pressing directionnal button will reset direction while pressed. |
| 0x0214FB1A | jump state | 00=idle, 01=jumping/sliding/walking, 02=falling/walljumping/dashing (probably used in-game for wether or not you can jump again) |
| 0x0214FB1B | jump state1 | 00=jumping/sliding, 01=falling/walljumping, 02=walk, 03=landing, 0A=idle |
| 0x0214FB5A | player gfx direction | 00 for left and 10 for right |
| 0x0214FB5C | player gfx offset direction | 00 for left and 01 for right |
| 0x0214FB64 | x pos | 4 bytes |
| 0x0214FBC6 | | current horizontal room screen ? |
| 0x0214FBD2 | far from higher ceiling | 00 when player touches ceiling, 01 else |
| 0x0214FC37 | | dashslash speed / frames left until buster animation ends (starts when is-currently-fireing-projectile part of the animation ends)? |
| 0x0214FD3C | jump state2 | 01 is on ground |
| 0x0214FD3E | ceiling touched | 01 when touched, 0x81 when 'special' ceiling touched, 00 else |
| 0x0214FD44 | jump state3 | same behavior as above but becomes 0B instead of 01 |
| 0x0214FD46 | ceiling touched1 | same behavior as ceiling touched but becomes 02 instead of 01 |