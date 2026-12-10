# Banjo-Kazooie

[My save file archive](saves/)

[Hex Workshop Bookmarks](bookmarks/)

*Italics = later notes, checked against the [decompilation](https://github.com/n64decomp/banjo-kazooie) and [BKSaveEditor](https://github.com/MaikelChan/BKSaveEditor), then verified on every dump in `saves/`. ✓ = original note confirmed.*

### Save layout

| Thing                    | Range     | Length | *Actual*                                       |
|--------------------------|-----------|--------|------------------------------------------------|
| Metadata ?               | 000 - 007 | 8      | *Slot A header (magic, file #, jiggies 02-07)* |
| Save 3                   | 008 - 077 | 70     | *Rest of slot A*                               |
| ???                      | 078 - 07F | 8      | *Slot B header*                                |
| Save 2                   | 080 - 0EF | 70     | *Rest of slot B*                               |
| Copy of 'Metadata ?'     | 0F0 - 0F7 | 8      | *Slot C header*                                |
| Copy of last loaded save | 0F7 - 167 | 70     | *Rest of slot C (from 0F8)*                    |
| ???                      | 168 - 16F | 8      | *Slot D header*                                |
| Save 1                   | 170 - 1DF | 70     | *Rest of slot D*                               |
| Stop N Swap?             | 1E0 - 1FF | 20     | *✓ Global block: S'n'S items u32 at 1E0, checksum 1FC* |

*There are 4 interchangeable 0x78-byte slots for 3 files plus 1 spare, so any file can be in any slot. The dumps are 2048 bytes, but only 000-1FF is used.*

### Quirks

Save validation happens at game select screen, the only save that can be validated is the one that was last loaded, the game compares the save with a copy at 0F7 - 167. 1F8 - 167 doesnt get cleared if data is invalid and will only be overridden on the next save.

*There is no copy. A save writes the file to a free slot, then zeroes the first 8 bytes (one EEPROM write) of its old slot. The rest of the old slot is left stale, which is the "copy" you saw. A slot is valid only if 000 = 0x11 and its checksum matches.*

The last file loaded is located at 001 as an unsigned integer

*001 is the file number (1-3) stored in that slot.*

The stop n swap? area is the only area validated on boot.

*It has its own checksum at 1FC.*

### Offset dump

So far all offsets are for in game save file 3 (subtract 8 for it to be reletive to the start of the save (I'll fix this later))

*These offsets are already relative to the slot start, so no subtraction is needed.*

*Full slot layout:*

| *Offset*  | *Contents*                                                              |
|-----------|-------------------------------------------------------------------------|
| *00*      | *Magic 0x11 (00 = invalid)*                                             |
| *01*      | *File number*                                                           |
| *02 - 0E* | *Jiggies, bitfield*                                                     |
| *0F - 11* | *Honeycomb pieces, bitfield*                                            |
| *12 - 21* | *Mumbo tokens collected, bitfield*                                      |
| *22 - 29* | *Note high scores, u64: 9 levels × 7 bits, MM highest, lair skipped*    |
| *2A - 3F* | *Level times, 11 × u16*                                                 |
| *40 - 64* | *File progress flags, bitfield*                                         |
| *65 - 69* | *Item counts (below)*                                                   |
| *6A - 6D* | *Moves learned, u32 bitfield*                                           |
| *6E - 71* | *Moves used (tutorial text shown), u32 bitfield*                        |
| *72 - 73* | *Padding*                                                               |
| *74 - 77* | *Checksum*                                                              |

*Bitfields: ID N is byte `start + (N-1)/8`, bit `N % 8`, so ID 8 is bit 0 of the first byte. For example, `3.OrangeSwitch` sets jiggy 8 (MM orange pads) at 002 bit 0. ID names are in the decomp's [enums.h](https://github.com/n64decomp/banjo-kazooie/blob/master/include/enums.h) (`jiggy_e`, `honeycomb_e`, `mumbotoken_e`, `file_progress_e`).*

**Spendable Items**

| Event            | Offest |
|------------------|--------|
| Mumbo Tokens     | 065    |
| Eggs             | 066    |
| Red Feathers     | 067    |
| Gold Feathers    | 068    |
| Jiggys           | 069    |

*✓ All five.*

**Totals (UI_16 Counts in seconds)**

| Event               | Offest    |
|---------------------|-----------|
| SM Time             | 0E3 - 0E4 |
| GL Time             | 034 - 035 |
| MM Time             | 02A - 02B |
| TTT Time            | 02C - 02D |
| CC Time             | 02E - 02F |
| BGS Time            | 030 - 031 |
| FP Time             | 032 - 033 |
| GV Time             | 036 - 037 |
| MMM Time            | 03C - 03D |
| RBB Time            | 03A - 03B |
| CCW Time            | 03E - 03F |

*✓ Except SM, which is actually 03E - 03F, and CCW, which is 038 - 039.*

**Moves**

| Move        | Offset | Bit       |
|-------------|--------|-----------|
| Talon Trot  | 06B    | Bit 0 = 1 |
| Beak Buster | 06D    | Bit 2 = 1 |

*✓ Both. Moves learned is a u32 at 06A, bit = `ability_e` in the decomp's [abilityprogress.h](https://github.com/n64decomp/banjo-kazooie/blob/master/include/core2/abilityprogress.h), e.g. Eggs = bit 6 (`1c.MOVE.Egg`).*

**Mumbos Mountian Collectables**

| Thing            | Offset | Changes / Data Type |
|------------------|--------|---------------------|
| MM Notes         | 022    | UI_8                |
| MM Stonehenge MT | 040    | Bit 4 = 1           |

*MM Notes: ✓, but it is only the low 7 bits of 022, part of the packed u64.*
*Stonehenge MT: 040 bit 4 is actually the progress flag for "Mumbo token text shown". The token itself is 012 bit 2.*

### *Checksum*

*It covers 00-73 of a slot (1E0-1FB for the global block) and is stored big endian:*

```python
def bk_checksum(data):
    M = (1 << 64) - 1
    seed, shift, c1, c2 = 0x8F809F473108B3C1, 0, 0, 0
    def step(b):
        nonlocal seed
        seed = (seed + (b << (shift & 15))) & M
        seed = ((seed << 63 & M) >> 31 | (seed << 31 & M) >> 32) ^ ((seed << 44 & M) >> 32)
        seed ^= (seed >> 20) & 0xFFF
        return seed & 0xFFFFFFFF
    for b in data:
        c1 ^= step(b); shift += 7
    for b in reversed(data):
        c2 ^= step(b); shift += 3
    return c1 ^ c2
```
