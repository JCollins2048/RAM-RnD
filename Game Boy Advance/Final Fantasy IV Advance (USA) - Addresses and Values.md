# *Final Fantasy IV Advance* RAM Addresses
RAM addresses and values in *Final Fantasy IV Advance* (Game Boy Advance).

All values are **8-bit** unless otherwise noted.<br>Multi-byte values (**16-bit or higher**) are stored in **little-endian** format: least significant byte first, most significant byte last.

Addresses are offsets within the Game Boy Advance's EWRAM region, as presented by *RetroArch's VBA-M* core. Native GBA memory addresses can be obtained by adding `$02000000` to the listed value.

**Regional differences:** All listed addresses are for the **USA release**. To get the corresponding addresses for other regions:
- **Japan (Rev 0):** +`$10`
- **Japan (Rev 1):** -`$698`
- **Europe:** -`$980`

Exceptions to these offsets are noted in their respective sections.

## Character Stats (`0x48` Bytes Each)
```
0x0069F8 - Cecil                0x006A40 - Kain                 0x006A88 - Rosa
0x006AD0 - Rydia                0x006B18 - Cid                  0x006B60 - Tellah
0x006BA8 - Edward               0x006BF0 - Yang                 0x006C38 - Palom
0x006C80 - Porom                0x006CC8 - Edge                 0x006D10 - FuSoYa
```

### Byte Layout
#### Vitals
```
+0x00 - Current HP (16-bit)             +0x02 - Maximum HP (16-bit)
+0x04 - Current MP (16-bit)             +0x06 - Maximum MP (16-bit)
```

#### Identity
```
+0x0A - Job                             +0x0B - Level
```

#### Ability Attributes
```
+0x0C Strength (Actual)                 +0x14 Strength (Displayed)
+0x0D Agility (Actual)                  +0x15 Agility (Displayed)
+0x0E Stamina (Actual)                  +0x16 Stamina (Displayed)
+0x0F Intellect (Actual)                +0x17 Intellect (Displayed)
+0x10 Spirit (Actual)                   +0x18 Spirit (Displayed)
```

#### Combat Stats
```
+0x19 - Attack (Base)                   +0x1A - Attack (Gear)
+0x1B - Precision
+0x1C - Defense (Base)                  +0x1D - Defense (Gear)
+0x1E - Physical Evasion
+0x1F - Magic Defense (Base)            +0x20 - Magic Defense (Gear)
+0x21 - Magic Evasion
```

#### Equipment
```
+0x24 - Right Hand Item (16-bit)        +0x26 - Right Hand Quantity
+0x28 - Left Hand Item (16-bit)         +0x2A - Left Hand Quantity
+0x2C - Head Item (16-bit)
+0x2E - Body Item (16-bit)
+0x30 - Arms Item (16-bit)
```

#### Progression
```
+0x40 - Experience (24-bit)
```

### Notes
- As far as I can tell, +`0x43–0x47` are unused spacer values, always set to `$00`.
- For ability attributes, the "displayed" values update to the "actual" values after a screen transition or when changing equipment. They don't matter otherwise.
- Unlike in the Super Famicom version, Right / Left Hand Quantity only works with Arrows.

## Spell Lists (`0x18` bytes each)
### White Magic
```
0x006DC4 - Paladin              0x006DDC - White Mage (Rosa)    0x006DF4 - Summoner (Young)
0x006E0C - Sage                 0x006E24 - White Mage (Porom)   0x006E3C - Lunarian
```

### Black Magic
```
0x006E54 - Summoner             0x006E6C - Sage                 0x006E84 - Black Mage
0x006E9C - Lunarian
```

### Other Magic
```
0x006EB4 - Summons (Summoner)   0x006ECC - Ninjitsu (Ninja)
```

### Notes
- If a character is swapped to any of the Jobs listed above, they will learn from the expected spell list.

## Inventory (`0x04` bytes each)
### Party Inventory
```
0x006EE4 - Item Slot 1          0x006EE8 - Item Slot 2        0x006EEC - Item Slot 3
0x006EF0 - Item Slot 4          0x006EF4 - Item Slot 5        0x006EF8 - Item Slot 6
…
0x006F98 - Item Slot 46         0x006F9C - Item Slot 47       0x006FA0 - Item Slot 48
```

### Fat Chocobo Inventory
```
0x006FA4 - Item Slot 1          0x006FA8 - Item Slot 2        0x006FAC - Item Slot 3
0x006FB0 - Item Slot 4          0x006FB4 - Item Slot 5        0x006FB8 - Item Slot 6
…
0x007190 - Item Slot 124        0x007194 - Item Slot 125      0x007198 - Item Slot 126
```

### Byte Layout
```
+0x00 - Item Type (16-bit)              +0x02 - Item Quantity (8-bit)
```

### Notes
- Byte `0x03` of every item appears to be unused, rather than as part of a 16-bit value.

## Other Addresses
```
0x0069E6–0x0069EA - Party Slots         0x0072BC - Party Gil (32-bit)

0x0069E4 - Play Time (Minutes)          0x0069E5 - Play Time (Hours)
0x00E004 - Play Time (Frames, 16-bit)
```

### Notes
- Instead of the traditional HH:MM:SS.FF (frames) format, this game stores time in HH:MM.FFFF format. The frame counter is also far, far away from the hour and minute counters, which is unusual.
- The maximum playtime is 99:59. The frame counter continues counting from 0 to 3,599 and rolling over even after reaching this limit, without incrementing the playtime any further.
- The **Play Time (Frames)** counter does not consistently follow the regional address offsets. Its addresses are as follows:
    - **Japan (Rev 0):** `0x00E014`
    - **Japan (Rev 1):** `0x00D970` (4 bytes higher than expected)
    - **USA:** `0x00E004`
    - **Europe:** `0x00D688` (4 bytes higher than expected)

## Expected Value Ranges
### Character Stats
```
HP (Both): $0000–$270F                  MP (Both): $0000–$270F
Job: $00–$0D                            Level: $01–$63

Ability Attributes: $00–$63             Combat Stats: $00–$FF
Equipment: $0000–$4401

Experience: $00000000–$0098967F
```

### Inventory
```
Item Type: $0000–$4101                  Item Quantity: $00–$FF
```

### Other Addresses
```
Party Slots: $00–$0B                    Party Gil: $00000000–$05F5E0FF

Play Time (Minutes): $00–$3B            Play Time (Hours): $00–$63
Play Time (Frames): $0000–$0E0F
```

# Reference Values
## Items
> *Please refer to [Final Fantasy IV Advance (W) - Items Appendix.md](Final%20Fantasy%20IV%20Advance%20(W)%20-%20Items%20Appendix.md)*

## Spells
```
$00 - Empty
```

### White Magic
```
$01 - Hold                      $02 - Silence                   $03 - Confuse
$04 - Blink                     $05 - Protect                   $06 - Shell
$07 - Slow                      $08 - Haste                     $09 - Berserk
$0A - Reflect                   $0B - Holy                      $0C - Dispel
$0D - Scan                      $0E - Cure                      $0F - Cura
$10 - Curaga                    $11 - Curaja                    $12 - Esuna
$13 - Life                      $14 - Full-Life                 $15 - Mini
$16 - Teleport                  $17 - Sight                     $18 - Float
```

### Black Magic
```
$19 - Toad                      $1A - Pig                       $1B - Warp
$1C - Poison                    $1D - Fire                      $1E - Fira
$1F - Firaga                    $20 - Blizzard                  $21 - Blizzara
$22 - Blizzaga                  $23 - Thunder                   $24 - Thundara
$25 - Thundaga                  $26 - Bio                       $27 - Tornado
$28 - Quake                     $29 - Sleep                     $2A - Break
$2B - Death                     $2C - Stop                      $2D - Drain
$2E - Osmose                    $2F - Meteor                    $30 - Flare
```

### Summon
```
$31 - Goblin                    $32 - Bomb                      $33 - Cockatrice
$34 - Mind Flayer               $35 - Chocobo                   $36 - Shiva
$37 - Ramuh                     $38 - Ifrit                     $39 - Titan
$3A - Dragon                    $3B - Sylph                     $3C - Odin
$3D - Leviathan                 $3E - Asura                     $3F - Bahamut
```

### Twincast
```
$40 - Comet                     $41 - Pyro
```

### Ninjitsu
```
$42 - Flame                     $43 - Flood                     $44 - Blitz
$45 - Smoke                     $46 - Pin                       $47 - Image
```

## Jobs
```
$00 - Dark Knight               $01 - Dragoon                   $02 - White Mage (Rosa)
$03 - Summoner (Child)          $04 - Engineer                  $05 - Sage
$06 - Bard                      $07 - Monk                      $08 - Black Mage
$09 - White Mage (Porom)        $0A - Ninja                     $0B - Lunarian
$0C - Paladin                   $0D - Summoner (Adult)          $0E - None (Golbez)
```

## Party Slots
```
$00 - Cecil                     $01 - Kain                      $02 - Rosa
$03 - Rydia                     $04 - Cid                       $05 - Tellah
$06 - Edward                    $07 - Yang                      $08 - Palom
$09 - Porom                     $0A - Edge                      $0B - FuSoYa
$0E - Golbez
```

### Notes
#### Spells
- Any spell-casting Job can use any of these spells if hacked in.
- Both "Comet" (`0x40`) and "Pyro" (`0x41`) have the description "Dummy [Spell]". This is normally impossible to see, as Twincast casts either randomly.
- Entries `0x48` through `0xAD` contain various text strings relating to special skills, Summon abilities, and enemy attacks. However, that's all they are — text strings.
- Everything from `0xAE` onward is just bits of in-game text.

#### Jobs
- "Paladin" (`$0C`) and "Summoner (Adult)" (`$0D`) are set on Cecil and Rydia, respectively, at certain points of the game.
- "None" (`$0E`) appears to be a copy of either Lunarian or Sage:
  - It has the ability to use Black and White Magic, but can never learn any spells.
  - While "None" can't physically equip anything, hovering over anything a Lunarian can equip in shop menus *will* cause the "None" to play its victory / "can equip" animation.

#### Party Slots  
- Golbez is *technically* playable. However, his "stats" read from the Magic Lists coding, he lacks many necessary sprites, and will crash the game if attacking normally.
- By default, Golbez's Job is `$00` (Dark Knight), but he *does* have his own "Job", listed above. This gives him a proper portrait, but that's about it.