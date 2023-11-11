In this game the dialogue scripts are stored in files named with the prefix "talk_".<br>
Each byte(or pair of hexadecimal digits) corresponds to a char in the game's encoding(has similarities with [ASCII](https://en.wikipedia.org/wiki/American_Standard_Code_for_Information_Interchange)).<br>
Some of them(>0xEF) have special behaviors and are not interpreted as chars to draw on screen.<br>

This table shows all chars that differ from the [ASCII table](https://www.rapidtables.com/code/text/ascii-table.html)(chars 0x00 to 0x1F from the normal ASCII table are excluded, which means char 0x00-0x5E/0x80-0xDF for this table += 0x20 for the normal/extended ASCII table)

| Value | Description | Additional Notes |
| - | - | - |
| 0x5f | ⠂ | |
| 0x60 | € | |
| 0x61 | | unknown char, empty in font |
| 0x62 | 𐄀 | |
| 0x63 | | unknown char, empty in font |
| 0x64 | ⠤ | |
| 0x65 | ┅ | |
| 0x66 | | unknown char, empty in font |
| 0x67 | | unknown char, empty in font |
| 0x68 | ˆ | |
| 0x69 | | unknown char, empty in font |
| 0x6a | š | |
| 0x6b | ⟨ | |
| 0x6c | Œ | |
| 0x6d | | unknown char, empty in font |
| 0x6e | Ž | |
| 0x6f | | unknown char, empty in font |
| 0x70 | | unknown char, empty in font |
| 0x71 | ‘ | |
| 0x72 | ’ | |
| 0x73 | “ | |
| 0x74 | ” | |
| 0x75 | • | |
| 0x76 | | unknown char, empty in font |
| 0x77 | | unknown char, empty in font |
| 0x78 | ˜ | |
| 0x79 | ™ | |
| 0x7a | š | |
| 0x7b | ⟩ | |
| 0x7c | œ | |
| 0x7d | | unknown char, empty in font |
| 0x7e | ž | |
| 0x7f | Ÿ | |
| 0x80 |   | empty in font |
| 0x81 | ¡ | |
| 0x82 | ¢ | |
| 0x83 | £ | |
| 0x84 | ¤ | empty in font |
| 0x85 | ¥ | empty in font |
| 0x86 | ¦ | empty in font |
| 0x87 | § | empty in font |
| 0x88 | ¨ | |
| 0x89 | © | |
| 0x8a | ª | |
| 0x8b | « | |
| 0x8c | ¬ | empty in font |
| 0x8d |  | empty in font |
| 0x8e | ® | |
| 0x8f | ¯ | empty in font |
| 0x90 | ° | |
| 0x91 | ± | |
| 0x92 | ² | empty in font |
| 0x93 | ³ | empty in font |
| 0x94 | ´ | |
| 0x95 | µ | empty in font |
| 0x96 | ¶ | empty in font |
| 0x97 | · | |
| 0x98 | ¸ | empty in font |
| 0x99 | ¹ | empty in font |
| 0x9a | º | |
| 0x9b | » | |
| 0x9c | ¼ | empty in font |
| 0x9d | ½ | empty in font |
| 0x9e | ¾ | empty in font |
| 0x9f | ¿ | |
| 0xa0 | À | |
| 0xa1 | Á | |
| 0xa2 | Â | |
| 0xa3 | Ã | |
| 0xa4 | Ä | |
| 0xa5 | Å | |
| 0xa6 | Æ | |
| 0xa7 | Ç | |
| 0xa8 | È | |
| 0xa9 | É | |
| 0xaa | Ê | |
| 0xab | Ë | |
| 0xac | Ì | |
| 0xad | Í | |
| 0xae | Î | |
| 0xaf | Ï | |
| 0xb0 | Ð | |
| 0xb1 | Ñ | |
| 0xb2 | Ò | |
| 0xb3 | Ó | |
| 0xb4 | Ô | |
| 0xb5 | Õ | |
| 0xb6 | Ö | |
| 0xb7 | × | |
| 0xb8 | Ø | |
| 0xb9 | Ù | |
| 0xba | Ú | |
| 0xbb | Û | |
| 0xbc | Ü | |
| 0xbd | Ý | |
| 0xbe | Þ | |
| 0xbf | ß | |
| 0xc0 | à | |
| 0xc1 | á | |
| 0xc2 | â | |
| 0xc3 | ã | |
| 0xc4 | ä | |
| 0xc5 | å | |
| 0xc6 | æ | |
| 0xc7 | ç | |
| 0xc8 | è | |
| 0xc9 | é | |
| 0xca | ê | |
| 0xcb | ë | |
| 0xcc | ì | |
| 0xcd | í | |
| 0xce | î | |
| 0xcf | ï | |
| 0xd0 | ð | |
| 0xd1 | ñ | |
| 0xd2 | ò | |
| 0xd3 | ó | |
| 0xd4 | ô | |
| 0xd5 | õ | |
| 0xd6 | ö | |
| 0xd7 | ÷ | |
| 0xd8 | ø | |
| 0xd9 | ù | |
| 0xda | ú | |
| 0xdb | û | |
| 0xdc | ü | |
| 0xdd | ỳ | |
| 0xde | þ | |
| 0xdf | ÿ | |
| 0xe0 | DPAD<br> (LEFT HALF) | |
| 0xe1 | DPAD<br> (RIGHT HALF) | |
| 0xe2 | BUTTON A<br> (LEFT HALF) | |
| 0xe3 | BUTTON A<br> (RIGHT HALF) | |
| 0xe4 | BUTTON B<br> (LEFT HALF) |
| 0xe5 | BUTTON B<br> (RIGHT HALF) | |
| 0xe6 | BUTTON X<br> (LEFT HALF) |
| 0xe7 | BUTTON X<br> (RIGHT HALF) | |
| 0xe8 | BUTTON Y<br> (LEFT HALF) |
| 0xe9 | BUTTON Y<br> (RIGHT HALF) | |
| 0xea | BUTTON L<br> (LEFT HALF) |
| 0xeb | BUTTON L<br> (RIGHT HALF) | |
| 0xec | BUTTON R<br> (LEFT HALF) |
| 0xed | BUTTON R<br> (RIGHT HALF) | |
| 0xee | 🡅 | |
| 0xef | 🡇 | |
| 0xF0 | Last chars of font | Sets next char to the char at the index of 0xF0 + value(0x00 => 🡄, 0x01 => 🡆, and 0x02 => ⯈) |
| 0xF1 | Set color | Interprets the next half-word as a color index(white, red, blue, green, gray). values greater than 4 have weird effects. |
| 0xF2 | Set placement | Interprets the next half-word as an indicator for the "placement"(top, bottom, left, right) of the current dialogue box. |
| 0xF3 | Set mugshot | Interprets the next half-word as a mugshot index to set that mugshot for the current dialogue box |
| 0xF4 | ??? | |
| 0xF5 | ??? | |
| 0xF6 | set 2 choices* | Interprets the next half-word as an indicator of something. I'm not sure what, though. |
| 0xF7 | ??? | |
| 0xF8 | Set name | Interprets the next half-word as a name index to set the name associated with the current dialogue box |
| 0xF9 | ??? | Seems to interpret the next two half-words as arguments |
| 0xFA | Player name | writes the player's name. Useful to reduce the amount of space used in a dialogue. Note that this character doesn't seem to be used in the intro of the game, but it appears to be otherwise always used in dialogues. |
| 0xFB | 3 choices* | sets this page's three lines as choices that can be selected. |
| 0xFC | Newline | if this value isn't used at the end of each line, the next characters will overlap those from the previous line |
| 0xFD | New page | |
| 0xFE | End dialogue | |
| 0xFF | ??? | Behaves like 0xFE, but is used for other purposes. |

*Note: due to choices having an arrow in front of them, you should leave two spaces at the start of each line that corresponds to a choice, so that the arrow doesn't overwrite any text in that zone.