Many RAM addresses were found in this [model adjustment lua script](https://github.com/GameDJ/MMZX_Adjustments_Lua).

Here are values that I found myself while tweaking the MMZX script:
| Description | Address | Additional notes |
| --- | --- | --- |
| obtained models | 0x021045D2 | 00 = hu + x; +00000001 = zx; +00000002 = hx; +00000008 = lx; +00000020 = fx; +00000080 = px; +00000200 = hx; <br>+00000800 = lx; +00002000 = fx; +00008000 = px; +00020000 = ox; +00080000 = hu; |
| jump state | 0x0214FB1A | 00=idle, 01=jumping/sliding/walking, 02=falling/walljumping/dashing (probably used in-game for wether or not you can jump again) |
| jump state | 0x0214FB1B | 00=jumping/sliding, 01=falling/walljumping, 02=walk, 03=landing, 0A=idle |
| jump state | 0x0214FD3C | 01 is on ground |
| jump state | 0x0214FD44 | same behavior as above but becomes 0B instead of 01 |
| x pos | 0x0214FB64 | 4 bytes |
| player direction | 0x0214FB12 | 8F for left and 9F for right; like for the other two direction values, pressing directionnal button will reset direction while pressed. |
| player gfx direction | 0x0214FB5A | 00 for left and 10 for right |
| player gfx offset direction | 0x0214FB5C | 00 for left and 01 for right |
| far from higher ceiling | 0x0214FBD2 | 00 when player touches ceiling, 01 else |
| ceiling touched | 0x0214FD3E | 01 when touched, 0x81 when 'special' ceiling touched, 00 else |
| ceiling touched | 0x0214FD46 | same behavior as ceiling touched but becomes 02 instead of 01 |
| | 0x0214FBC6 | current horizontal room screen ? |
| | 0x0214FC37 | dashslash speed / frames left until buster animation ends (starts when is-currently-fireing-projectile part of the animation ends)? |
