[model adjustment lua scripts](https://github.com/GameDJ/MMZX_Adjustments_Lua)

Here are values that I found myself while tweaking the MMZX script:
| Description | Address | Additional notes |
| --- | --- | --- |
| obtained models | 0x021045D2 | 00 = hu + x; +00000001 = zx; +00000002 = hx; +00000008 = lx; +00000020 = fx; +00000080 = px; +00000200 = hx; <br>+00000800 = lx; +00002000 = fx; +00008000 = px; +00020000 = ox; +00080000 = hu; |
| jump state | 0x0214FB1A | 00=idle, 01=jumping/sliding/walking, 02=falling/walljumping/dashing (probably used in-game for wether or not you can jump again) |