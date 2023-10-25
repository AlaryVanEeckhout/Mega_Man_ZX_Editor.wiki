In this game the dialogue scripts are stored in files named with the prefix "talk_"
Each half-word(two bytes, or hexadecimal digits) corresponds to a char in the game's encoding(has similarities with [ASCII](https://en.wikipedia.org/wiki/American_Standard_Code_for_Information_Interchange)).<br>
Some of them(>0xEF) have special behaviors and are not interpreted as chars to draw on screen.<br>

This table shows all chars that differ from the [ASCII table](https://www.rapidtables.com/code/text/ascii-table.html)(chars 0x00 to 0x1F from the normal ASCII table are excluded, which means char 0x00~0x5E/0x80~0xDF for this table += 0x20 for the normal/extended ASCII table)

| Value | Description | Additional Notes |
| - | - | - |

| 0xF0 | Last chars of font | Sets next char to the char at the index of 0xF0 + value(arrowleft, arrowright, arrowchoice) |
| 0xF1 | Set color | Interprets the next half-word as a color index(white, red, blue, green, gray). values greater than 4 have weird effects. |
| 0xF2 | Set placement | Interprets the next half-word as an indicator for the "placement"(top, bottom, left, right) of the current dialogue box. |
| 0xF3 | Set mugshot | Interprets the next half-word as a mugshot index to set that mugshot for the current dialogue box |
| 0xF4 | ??? | |
| 0xF5 | ??? | |
| 0xF6 | set 2 choices* | Interprets the next half-word as an indicator of something. I'm not sure what, though. |
| 0xF7 | ??? | |
| 0xF8 | Set name | Interprets the next half-word as a name index to set the name associated with the current dialogue box |
| 0xF9 | ??? | Seems to interpret the next two half-words as arguments |
| 0xFA | Player name | writes the player's name. Useful to reduce the amount of space used in a dialogue. Note that this character doesn't seem to be used in the original game. |
| 0xFB | 3 choices* | sets this page's three lines as choices that can be selected. |
| 0xFC | Newline | if this value isn't used at the end of each line, the next characters will overlap those from the previous line |
| 0xFD | New page | |
| 0xFE | End dialogue | |
| 0xFF | ??? | Behaves like 0xFE, but is used for other purposes. |

*Note: due to choices having an arrow in front of them, you should leave two spaces at the start of each line that corresponds to a choice, so that the arrow doesn't overwrite any text in that zone.