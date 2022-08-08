This is a document covering the inner-workings of the scripting language used in the script files (in `scr.bin`) of Suzumiya Haruhi no Heiretsu. These script files control the main interactive scenes in the game. This is possibly a common scripting language used in Shade games on the Wii.

# Parameters
| Code | Length (bytes) | Type | Notes |
|------|----------------|------|-------|
| 00 | 4 | `addr` | 32-bit integer address to another command in the script; line numbers are used when actually writing the script |
| 01 | 2 | `short` (`string`) | Much like type 15 (varIndex), this is short that indexes into the script variables but is reserved only for dialogue lines (literal strings). |
| 02 | Specified by first two bytes | `if` | A conditional statement, the exact structure of which is described below |
| 03 | 12 | `time` (`(int, int, int)`) | Time in frames or seconds. Internally, an initial control code (0x200 for duration in frames & 0x201 for duration in seconds) followed by a standard control structure. In code, use `time_f` for frames and `time_s` for seconds |
| 04 | 16 | `Vector2` | Two 8-byte integer control structures representing `x` and `y` in a two-dimensional coordinate system |
| 05 | 8 | `int` | Standard control structure |
| 06 | 8 | `enum Transition` | Specifies a particular type of camera transition; full list found in [`FT_EFCT_ST`](https://github.com/haroohie-club/HeiretsuTranslationUtility/wiki/Scripting-Language/#ft_efct_st-13) |
| 07 | 16 | `addrIndexed` | A 32-bit integer address to another command in the script (line numbers are used when actually writing the script). This is then followed by a 32-bit integer representing a boolean, followed by a standard 8-byte command structure integer. The exact function of this is described in the [`VJUMP`](https://github.com/haroohie-club/HeiretsuTranslationUtility/wiki/Scripting-Language/#vjump-1e) command. |
| 08 | 8 | `degrees` | An integer angle measured in degrees |
| 09 | 8 | `enum Expression` | Standard 8-byte control structure representing a particular facial expression |
| 0A | 4 | `bool` | 32-bit integer used as a boolean |
| 0B | 8 | `Volume` | Standard 8-byte control structure representing the volume of a sound |
| 0C | 8 | `int Color` | Standard 8-byte control structure representing an ARGB color |
| 0D | 8 | `enum Character` | References a particular character model |
| 0E | 8 | `0Eint` | |
| 0F | 16 | Unknown | |
| 10 | 8 | `PreVec` | An index into an array of 512 pre-calculated `Vector3`s which are defined in the map's map data file. |
| 11 | 8 * (first four bytes) + 4 | Unknown | |
| 12 | 8 | `float`| Stored as an integer and calculated through a convoluted process |
| 13 | 8 | Unknown | |
| 14 | 24 | `Vector3` | 3 `float`s corresponding to (x, y, z) |
| 15 | 2 | `short` (`varIndex`) | Index into script variables |
| 16 | 8 * (first four bytes) + 4 | `int[]` | Array of standard control structures |
| 17 | 8 | Unknown | |
| 18 | 8 | Unknown | |
| 19 | 8 | `19int` |  |
| 1A | 8 | Unknown | |
| 1B | 8 | Unknown | |
| 1C | 2 | Unknown | |
| 1D | Specified by first four bytes | `LIPSYNC` | An array of lip sync data. |
| 29 | 8 | `TearsBool` | A boolean value only used by the `FACE` command to specify whether tears should appear in the facial expression or not |
| 2A | 8 | `BlushBool` | A boolean value only used by the `FACE` command to specify whether blush should appear in the facial expression or not |

Parameters frequently have their values determined by a standard control structure (one integer followed by a value). The most basic example of this can be seen in parameter type 0x05. The control codes effects are as follows:

| Control Code | Short Name | Return Value |
|--------------|------------|--------------|
| 0x300 (0) | Literal | Literal integer value supplied |
| 0x302 (2) | Direct memory | Value at memory address `0x801FBA00 + 4 * (value - 0x2E3E)` |
| 0x303 (3) | Mapped memory | Several possible memory locations based on `value` provided |
| 0x304 (4) | Variable | The value of a variable which the `value` parameter indexes in the script variables |

## Entities/Characters

Additionally, many commands have the option to specify the entity they're performing the action on. This is denoted in the signatures as `COMMAND<ENTITY>`. Typically, the entities are type `Character` enums.

## Conditionals

Conditionals (parameter type 02) have the following structure:

* The first two bytes describe the length of the full array in bytes
* The second two bytes describe the number of conditions in the conditional

Each condition is structured as two condition-specification bytes followed by two integers to compare. The condition specification bytes are described in the following tables:

### Comparator Byte (First)
Defines the comparison operator between the two bytes.

| Byte | Function |
|:----:|:--------:|
| 0x83 | `value1 == value2` |
| 0x84 | `value1 != value2` |
| 0x85 | `value1 > value2` |
| 0x86 | `value1 < value2` |
| 0x87 | `value1 >= value2` |
| 0x88 | `value1 <= value2` |
| 0x89 | `value` |

### Combining Byte (Second)
Defines how the condition should be combined with the next condition.

| Byte | Function |
|:----:|:--------:|
| 0x80 | `condition1 && condition2` |
| 0x81 | `condition1 \|\| condition2` |
| 0x82 | `condition1` |

## Float Calculation
Floats are calculated by way of the following algorithm:

```csharp
int startingInt;
ulong F2 = 0x4330000080000000L;
ulong F0 = 0x3F50000000000000L;
uint adjustedInt = (uint)startingInt ^ 0x80000000;
ulong f1 = (F2 & 0xFFFFFFFF00000000L) | adjustedInt;
double d1 = BitConverter.UInt64BitsToDouble(f1) - BitConverter.UInt64BitsToDouble(F2);
double d31 = d1 * BitConverter.UInt64BitsToDouble(F0);
float final = (float)d31
```

## Lip Sync Data
Lip sync data is contained in a byte array composed of two-byte lip sync components. Each component is structured with an initial byte describing mouth shape and a second byte describing the number of frames to hold that mouth shape. The mount shape bytes are as follows:

| Byte | Code | Mouth Shape |
|------|------|-------------|
| 01 | s | Closed mouth |
| 02 | a | Mouth pronouncing the Japanese vowel "a" (あ) |
| 03 | i | Mouth pronouncing the Japanese vowel "i" (い) |
| 04 | u | Mouth pronouncing the Japanese vowel "u" (う) |
| 05 | e | Mouth pronouncing the Japanese vowel "e" (え) |
| 06 | o | Mouth pronouncing the Japanese vowel "o" (お) |
| 07 | n | Closed mouth (unused in actual game) |
| F0 | N | Closed mouth (unused in actual game) |

Using this code, lip sync data can be interpreted as a string such as `o2e4o3e11u3s3o7u3s4i3u4s3o3s7a6s5i3a3s3i4e9s1`. These strings are seen as vestigial script objects throughout the game's scripts.

# Commands
Commands and their formal parameters are specified in `SCRCOMMANDS` (the second file in `scr.bin`). Parameters are prefixed with either `00` (required) or `80` (optional).

## `BACK` (00)
Parameter Code(s): 8006
## `CBACK` (01)
Parameter Code(s): 
## `END` (02)
Parameter Code(s): 

**Signature: `END()`**

Immediately ends instruction execution for the current script block and moves player to the LOOP state.

## `LOOP_END` (03)
Parameter Code(s): 

**Signature: `LOOP_END()`**

Immediately ends instruction execution in the LOOP script block and restarts it.

## `FREE` (04)
Parameter Code(s): 8019, 8006

**Signature: `FREE([19int unknown], [06int unknown])`**

"Frees" the camera to the default position and return the player to the LOOP state where characters are selectable. The parameters are unknown and are never used in game.

## `EXIT` (05)
Parameter Code(s): 

Immediately ends instruction execution for the current script block and moves player to the LOOP state. Difference between this command and `END` must be researched further.

## `EV_MODE` (06)
Parameter Code(s): 000A, 8019

**Signature: `EV_MODE(bool evModeOn, [19int unknown])`**

Turns on (`EV_MODE(TRUE)`) or off (`EV_MODE(FALSE)`) "event mode." The common macro for this is:
```
EV_START(evtId)
EV_MODE(TRUE)
WAIT()
EV_MODE(FALSE)
```

In "event mode," the screen is letterboxed and dialogue name markers are not shown. The pause menu is also disabled.

The optional parameter's function is currently unknown. It is only seen in the form `EV_MODE(FALSE, lit 2)`.

## `SITU_SET_ST` (07)
Parameter Code(s): 8006

**Signature: `SITU_SET_ST([Transition transition])`**

Starts "situation mode." Certain commands may only be used when between `SITU_SET_ST` and `SITU_SET_END`. Setting `transition` to 500 (0x1F4) will cause a fade to black to occur during camera transitions, and setting it to other values functions as in [`FT_EFCT_ST`](https://github.com/haroohie-club/HeiretsuTranslationUtility/wiki/Scripting-Language/#ft_efct_st-13).

## `SITU_SET_END` (08)
Parameter Code(s): 

**Signature: `SITU_SET_END()`**

Ends "situation mode."

## `DISP_RST` (09)
Parameter Code(s): 8019

**Signature: `DISP_RST([19int unknown])`**

Function unknown.

## `SAVE` (0A)
Parameter Code(s): 

**Signature: `SAVE()`**

Displays a prompt to save the game.

## `LOOP_ADV` (0B)
Parameter Code(s): 8019
## `SCENE_SET` (0C)
Parameter Code(s): 0005, 8005

**Signature: `SCENE_SET(int secondFlagVal, [int firstFlagVal])`**

Sets two byte scene flags (`0x801F2C0B` is set the second value and `0x801F2C0C` is set to the first). If the second value is not provided, `0x801F2C0B` is left unset. In practice, both values are always provided and are always literals.

## `CON` (0D)
Parameter Code(s): 0001, 8005

**Signature: `CON(string text, [int unknown])`**

Function unknown. Removed in the release version of the game.

## `PRINT` (0E)
Parameter Code(s): 0001, 8005

**Signature: `PRINT(string text, [int unknown])`**

At one point, most likely printed text to the screen or debug log, but has been removed in the release version of the game.

## `LOG` (0F)
Parameter Code(s): 000A

**Signature: `LOG(bool state)`**

At one point, likely turned on script logging. However, this function is defunct in the release version of Heiretsu.

## `FI` (10)
Parameter Code(s): 0003, 8019

**Signature: `FI(time duration, [19int asynchronous])`**

Plays a fade in effect. `duration` controls the the length of the fade, while `asynchronous` sets whether execution will wait for the fade to finish (`19lit 0`) or continue while it plays (`19lit 1`). The default is asynchronous.

## `FO` (11)
Parameter Code(s): 0003, 8019

**Signature: `FO(time duration, [19int asynchronous])`**

Plays a fade out effect. `duration` controls the the length of the fade, while `asynchronous` sets whether execution will wait for the fade to finish (`19lit 0`) or continue while it plays (`19lit 1`). The default is asynchronous.

## `FADE` (12)
Parameter Code(s): 0003, 000C, 8019

**Signature: FADE(time duration, color color, [19int asynchronous])`**

Plays a fade effect to a specified `color` that takes a specified `duration`. To return the screen to normal, have the final fade effect be to a fully transparent color (e.g. `color lit 00000000`). This effect defaults to being asynchronous; set `asynchronous` to `19lit 0` to make it play synchronously.

## `FT_EFCT_ST` (13)
Parameter Code(s): 8006

**Signature: `FT_EFCT_ST([Transition transition])`**

Establishes the transition to be used by `CAM_SET`. Defaults to a hard cut, but there are 15 different varieties that can be specified with `transition`.

| Index | Transition |
|:-----:|------------|
| 0 | Hard cut |
| 1 | Cross dissolve |
| 2 | Push right |
| 3 | Push left |
| 4 | Push up |
| 5 | Push down |
| 6 | Wipe right |
| 7 | Wipe left |
| 8 | Wipe up |
| 9 | Wipe down |
| 10 | Horizontal blinds |
| 11 | Vertical blinds |
| 12 | Center out |
| 13 | Show chosen settings background (red) |
| 14 | Show chosen settings background (black ) |

Likely stands for "Fade Transition Effect Start."

## `FT_EFCT_END` (14)
Parameter Code(s): 

**Signature: `FT_EFCT_END()`**

Ends `FT_EFCT` mode.

## `OL` (15)
Parameter Code(s): 

**Signature: `OL()`**

Equivalent to [`FT_EFCT_ST(06lit 1)`](https://github.com/haroohie-club/HeiretsuTranslationUtility/wiki/Scripting-Language/#ft_efct_st-13). Stands for "overlap."

## `OL_END` (16)
Parameter Code(s): 

**Signature: `OL_END()`**

Equivalent to `FT_EFCT_END()`.

## `WIPE` (17)
Parameter Code(s): 8006

**Signature: `WIPE([Transition transition])`**

Equivalent to [`FT_EFCT_ST`](https://github.com/haroohie-club/HeiretsuTranslationUtility/wiki/Scripting-Language/#ft_efct_st-13).

## `WIPE_END` (18)
Parameter Code(s): 

**Signature: `WIPE_END()`**

Equivalent to `FT_EFCT_END`.

## `BLUR` (19)
Parameter Code(s): 0005

**Signature: `BLUR(int unknown)`**

As best I can tell, has no effect.

## `FLEN` (1A)
Parameter Code(s): 0005

**Signature: `FLEN(int unknown)`**

As best I can tell, has no effect.

## `WAIT` (1B)
Parameter Code(s): 8003

**Signature: `WAIT([time int timeToWait])`**

Waits an amount of time before executing the next command. The only time it is used without parameters is during events, when it simply waits the duration of the event before executing the next command.

## `TEXT` (1C)
Parameter Code(s): 0001, 0004, 0003, 8006

**Signature: `TEXT(string text, Vector2 position, time duration, [Transition unknown])`**

Displays a string `text` on the screen at position `position` for `duration`. Parameter `unknown` seems to have no effect.

(N.B. The disassembly of this function is difficult to understand as it only calls `GetParam` for the duration and nothing else. Strange.)

## `JUMP` (1D)
Parameter Code(s): 0000, 8002

**Signature: `JUMP(addr address, [if conditional])`**

**In Your Code: `JUMP(lineNumber, [if conditional])`**

Jumps to a specified instruction address, or in its more human-readable state, to a particular line of code. The `conditional` parameter makes it so it jumps only if a particular condition is met.

## `VJUMP` (1E)
Parameter Code(s): 0005, 0007

**Signature: `VJUMP(int index, (addr address, useAlways, int addressIndex))`**

**In Your Code: `VJUMP(int index, (lineNumber, useAlways, int addressIndex))`**

`VJUMP` essentially allows for more complicated switch/if-else statements. Despite having only one indexed addressed parameter listed in the parameter codes, multiple are accepted. Provided an `index` (which should always be a variable or memory address), this command goes through each indexed address in order and selects the first one whose `addressIndex` matches `index` or who has `useAlways` set to true. It then jumps to that address. If no suitable candidate is found, no jump occurs.

`VJUMP` is most commonly used with [`CMNT`](https://github.com/haroohie-club/HeiretsuTranslationUtility/wiki/Scripting-Language/#cmnt-2e), [`SELECT`](https://github.com/haroohie-club/HeiretsuTranslationUtility/wiki/Scripting-Language/#select-2f), [`CMNT2`](https://github.com/haroohie-club/HeiretsuTranslationUtility/wiki/Scripting-Language/#cmnt2-30), or [`SELECT2`](https://github.com/haroohie-club/HeiretsuTranslationUtility/wiki/Scripting-Language/#cmnt2-30) parameters. Invocations tend to look like:

```
SELECT2("甲板にしよう", "レストランにしよう", "プールにしよう")
VJUMP(memm 4098, (523, FALSE, lit 0), (526, FALSE, lit 1), (543, FALSE, lit 2))
```

Where `memm 4098` seems to correspond to the result of the `SELECT` and each of the jump addresses corresponds to a choice.

## `CALL` (1F)
Parameter Code(s): 0000, 8002

**Signature: `CALL(addr address, [if conditional])`**

**In Your Code: `CALL(lineNumber, [if conditional])`**

`CALL` functions very similarly to [`JUMP`](https://github.com/haroohie-club/HeiretsuTranslationUtility/wiki/Scripting-Language/#jump-1d) with one twist: `CALL` preserves its location on the stack. When `CALL`ing into a different command block than the one you're currently in, instruction execution will return to the line directly after the `CALL` invocation after that `CALL`ed command block has completed.

## `TASK` (20)
Parameter Code(s): 0015, 8002

**Signature: `TASK($scriptBlock, [if conditional])`**

Executes an entire `scriptBlock` asynchronously, optionally with a `conditional`.

## `SET` (21)
Parameter Code(s): 0005, 0005

**Signature: `SET(int varToSet, int value)`**

Straightforwardly, sets a variable or area in memory to a particular value. While the second parameter is a standard control structure, the first has a unique method for lookup:

| Control Code | Function |
|--------------|----------|
| 0x302 | Sets memory address `0x801FBA00 + 4 * (varToSet - 0x2E3E)` to `value` |
| 0x304 | Sets a variable indexed by `varToSet` into the script variables to `value` |

## `ADD` (22)
Parameter Code(s): 0005, 0005

**Signature: `ADD(int varToIncrement, int value)`**

Same as [`SET`](https://github.com/haroohie-club/HeiretsuTranslationUtility/wiki/Scripting-Language/#set-21) but increments `varToIncrement` rather than sets it.

## `SUB` (23)
Parameter Code(s): 0005, 0005

**Signature: `SUB(int varToDecrement, int value)`**

Same as [`SET`](https://github.com/haroohie-club/HeiretsuTranslationUtility/wiki/Scripting-Language/#set-21) but decrements `varToDecrement` rather than sets it.

## `MW` (24)
Parameter Code(s): 000A

**Signature: `MW(bool unknown)`**

This command sets a memory value, but it is unknown what effect that has on the game.

## `TW` (25)
Parameter Code(s): 0001, 801D, 8019, 8015

**Signature: `TW<CHARACTER>(string dialogue, [lip[] lipSyncData], [19int namePlate], [$voiceFile])`**

**T**alk **W**ait, i.e., display `dialogue` and then wait for a button press before advancing to the next command. When a `CHARACTER` is provided, that character's name plate will be displayed above the dialogue line and be animated with provided `lipSyncData`. If no `CHARACTER` is provided, the line will be treated as Kyon's monologue. Will also play a provided `voiceFile`. If `namePlate` is set to 0 (default is 1), the character's name plate will not be displayed.

## `TNW` (26)
Parameter Code(s): 0001, 801D, 8019, 8015

**Signature: `TNW<CHARACTER>(string dialogue, [lip[] lipSyncData], [19int namePlate], [$voiceFile])`**

**T**alk **N**o **W**ait, i.e., exactly like [`TW`](#tw-25) except that it proceeds to the next command as soon as the text has finished rendering on the screen. Note that this means it will cut off voice files and lip sync animations as well.

## `TDEL` (27)
Parameter Code(s): 

**Signature: `TDEL()` or `TDEL<ENTITY>()`**

Unknown function at this time.

## `TOPIC` (28)
Parameter Code(s): 0015, 800A, 8019, 8005

`TOPIC` is an alias for [`TOPIC_GET`](https://github.com/haroohie-club/HeiretsuTranslationUtility/wiki/Scripting-Language#topic_get-29).

## `TOPIC_GET` (29)
Parameter Code(s): 0015, 800A, 8019, 8005

**Signature: `TOPIC_GET(short varIndex, [bool asynchronous], [19int dontDisplayToast], [int messageIndex])`**

**In Your Code: `TOPIC_GET($topic, [bool asynchronous], [19int dontDisplayToast], [int messageIndex])`**

* Gives the player the topic referenced by `varIndex`/`topic`.
* By default, this pops a message saying the topic was received; to disable this, set `dontDisplayToast` to 1.
* By default, these toasts display synchronously (i.e., instruction execution halts for the duration they are displayed on the screen). To show them asynchronously and allow instructions to continue executing, set `asynchronous` to `TRUE`.
* The `messageIndex` parameter controls which message is displayed in the topic toast. There are nine options in all:

| Index | Message | Translation |
|-------|---------|-------------|
| 0 | $TOPICを獲得！| |
| 1 | $TOPICの目的がわかった | |
| 2 | $TOPICの正体が判明…… | |
| 3 | $TOPIC！| |
| 4 | $TOPICを経験した | |
| 5 | $TOPICを認識！ | |
| 6 | $TOPICを発見！ | |
| 7 | $TOPIC完了！ | |
| 8 | $TOPICを迎えた！ | |

## `TOPIC_CHANGE` (2A)
Parameter Code(s): 0015, 0015, 800A, 8019, 8005

**Signature: `TOPIC_CHANGE($newTopic, $originalTopic, [bool asynchronous], [19int dontDisplayToast], [int messageIndex]`**

This command changes `originalTopic` into `newTopic`. Note that once a topic has been changed, you cannot change it back. If the player does not have `originalTopic`, this command will fail silently.

Two toasts are displayed when this command is run (and `dontDisplayToast` is not set to 1); they are displayed asynchronously if `asynchronous` is set. The toasts displayed are controlled by `messageIndex`; the following values are possible:


| Index | 1st Message | 2nd Message | Translation |
|-------|-------------|-------------|-------------|
| 0 | $TOPIC1が……！| $TOPIC2に変化した！ | |
| 1 | $TOPIC1し…… | $TOPIC2に成功した！ | |
| 2 | $TOPIC1の原因を究明 | $TOPIC2した！ | |
| 3 | $TOPIC1を補正 | $TOPIC2した！ | |
| 4 | $TOPIC1を高価だと偽り | $TOPIC2させた！ | |
| 5 | $TOPIC1に対し…… | $TOPIC2と、説得した！ | |
| 6 | $TOPIC1は…… | $TOPIC2だった！ | |
| 7 | $TOPIC1を調べて…… | $TOPIC2を感じた！ | |
| 8 | $TOPIC1が消失 | $TOPIC2を思い出す | |

## `TOPIC_VANISH` (2B)
Parameter Code(s): 0015, 8005, 8019

**Signature: `TOPIC_VANISH($topic, [int messageIndex], [19int dontDisplayToast])`**

Grays out `topic` in the topics menu and prevents the player from using it. By default, displays a toast explaining this; set `dontDisplayToast` to 1 to suppress it. `messageIndex` determines what message is displayed; the possible values are as follows:

| Index | Message | Translation |
|-------|---------|-------------|
| 0 | $TOPICが消失| |
| 1 | $TOPICを思い出す | |
| 2 | $TOPICを見せる | |
| 3 | $TOPICのはずでは…… |

## `TOPIC_USING` (2C)
Parameter Code(s): 0015

**Signature: `TOPIC_USING($topic)`**

Sets `topic` as the topic currently being used and prompts the player that this has happened.

## `TOPIC_USE` (2D)
Parameter Code(s): 0015

**Signature: `TOPIC_USE($topic)`**

Unknown what this does; it is never used in the game.

## `CMNT` (2E)
Parameter Code(s): 0001, 8015, 0001, 8001, 8001, 801D

**Signature: `CMNT<CHARACTER>(string dialogue, [$voiceFile], string firstChoice, [string secondChoice], [string thirdChoice], [lip[] lipSyncData])`**

A combination of [`TW`](#tw-25) and [`CMNT2`](#cmnt2-30).

## `SELECT` (2F)
Parameter Code(s): 0001, 8015, 0001, 8001, 8001, 801D

**Signature: `SELECT<CHARACTER>(string dialogue, [$voiceFile], string firstChoice, [string secondChoice], [string thirdChoice], [lip[] lipSyncData])`**

A combination of [`TW`](#tw-25) and [`SELECT2`](#cmnt2-30).

## `CMNT2` (30)
Parameter Code(s): 0001, 8001, 8001

**Signature: `CMNT2(string firstChoice, [string secondChoice], [string thirdChoice])`**

Provides the player with a set of choices (`firstChoice`, `secondChoice`, and `thirdChoice`, presented in order from top to bottom), as well as a fourth option which is to press B and back out of the conversation entirely. If any of the choices are selected (and not the back out option), the result will be stored in `memm 4098`. This value can then be used to perform a [`VJUMP`](#vjump-1e).

## `SELECT2` (31)
Parameter Code(s): 0001, 8001, 8001

**Signature: `SELECT2(string firstChoice, [string secondChoice], [string thirdChoice])`**

Identical to [`CMNT2`](#cmnt2-30) except no "press B to back out" option is provided. It's likely for this reason that the `CMNT` commands are absent in the actual game.

## `DLG` (32)
Parameter Code(s): 0005

**Signature: `DLG(int index)`**

Displays one of the built in dialogs, specified by `index`. These are defined in mcb (FFFF/0,54)/dat-0002. The list of possible dialogs are as follows:

| Index | Dialogue | Options |
|-------|----------|---------|
| 01 | 設定を以下に変更します | はい, いいえ |
| 02 | 初期状態に戻しますか？ | はい, いいえ |
| 03 | タイトルへ戻りますか？ | はい, いいえ |
| 04 | 部室を出ますか？ | はい, いいえ |
| 05 | ピリオドを終了しますか？ | はい, いいえ |
| 06 | ループ開始点に戻りますか？ | はい, いいえ |
| 07 | スキップしますか？ | はい, いいえ |
| 08 | 終了しますか？ | はい, いいえ |
| 09 | この章の開始部にジャンプしますか？ | はい, いいえ |
| 09 | はじめからゲームを開始します | はい, いいえ |
| 10 | ダイアログテスト５ | 了解 |
| 11 | ダイアログテスト６ | 了解 |
| 12 | ダイアログテスト７ | 了解 |

The dialog result is stored in `memm 4097`.

## `NAME_CHG` (33)
Parameter Code(s): 000D, 0005

**Signature: `NAME_CHG(Character character, int nameIndex)`**

Apparently some characters have multiple names. This allows for swapping between them.

## `UI` (34)
Parameter Code(s): 0005, 000A

**Signature: `UI(int elementIndex, bool enabled)`**

Enables (`enabled`: `TRUE`) or disables (`enabled`: `FALSE`) the UI element at `elementIndex`. This is mostly used in the clubroom, though there are a few other places where index 0 (the game clock) is enabled/disabled.

## `UI_DATEPLACE` (35)
Parameter Code(s): 000A

**Signature: `UI_DATEPLACE(bool enabled)`**

Enables (`TRUE`) or disables (`FALSE`) the game clock. When `TRUE`, the game clock animates its entrance (even if it was already present).

## `BGM` (36)
Parameter Code(s): 0005, 800B, 8003, 8003

**Invocation: `BGM(int bgmIndex, [Volume volume], [time crossFade], [time wait])`**

Plays background music denoted by `bgmIndex`. Optionally, a `volume` can be specified (min 0, max 100). Additionally, a `wait` time can be specified before the sound begins (note that this wait occurs synchronously). Finally, if music is already playing, specifying a `crossFade` time will determine how long the currently playing song will fade out while the specified song fades in.

The full array of `bgmIndex` options is listed in (FFFF/0,54)/dat-0002 but is listed here for easy reference:

| Index | Track ID | Track Name |
|-------|----------|------------|
| 0 | BGM_NULL | N/A |
| 1 | BGM_THEME | N/A |
| 2 | BGM_RETRY | N/A |
| 3 | BGM_CRUISE | 船は走る |
| 4 | BGM_SUMMER | 真夏のバカンス |
| 5 | BGM_NIGHT | 夜の波音 |
| 6 | BGM_USUAL | いつもの歩調 |
| 7 | BGM_PEACE | いまここにある平和 |
| 8 | BGM_RELAX | マックスリラックス |
| 9 | BGM_JOY | 今日も最高！|
| 10 | BGM_SOS | ＳＯＳ団的日常 |
| 11 | BGM_DAYS | 超直線的行動力 |
| 12 | BGM_LETS | 徒労は絶えない |
| 13 | BGM_AGGRESS | 強引の代名詞 |
| 14 | BGM_SILENT | ホントのところ |
| 15 | BGM_FOOL | かくして俺は馬鹿を見る |
| 16 | BGM_TENSE | 緊迫 |
| 17 | BGM_MISTERY | ミステリーのはじまり |
| 18 | BGM_AMUSE | 違和感 | 
| 19 | BGM_TRAGEDY | 彼女の受難 |
| 20 | BGM_DELUSION | ホワイトデイドリーム |
| 21 | BGM_OUTER | 情報解析 |
| 22 | BGM_TPDD | 長門の力 |
| 23 | BGM_ESPER | 良い子は寝る時間 |
| 24 | BGM_AN1 | 正体 |
| 25 | JIN_IR001 | ひとまずインタラプト |
| 26 | JIN_IR002 | じっくりインタラプト |
| 27 | JIN_IR003 | あわててインタラプト |

## `BGM_STOP` (37)
Parameter Code(s): 8003

**Signature: `BGM_STOP([time fadeOut])`**

Stops the currently playing background music. By default, stops it immediately; specify `fadeOut` for a fade out time.

## `SE` (38)
Parameter Code(s): 0005, 800B, 8003

**Signature: `SE(int seIndex, [Volume volume], [time wait])

Plays the sound effect indexed to `seIndex`. Optionally, the sound can be played at a specified `volume` or delayed synchronously by a specified `wait` time.

The full list of sound effects can be found in (FFFF/0,54)/dat-0002.

## `SE_STOP` (39)
Parameter Code(s): 0005

**Signature: `SE_STOP(int seIndex)`**

Stops a currently playing sound effect specified by `seIndex`.

## `CAM_ZOOM` (3A)
Parameter Code(s): 0012, 0012

**Signature: `CAM_ZOOM(float zoomFactor, float zoomSpeed)`**

Zooms the camera in by `zoomFactor` at a rate of `zoomSpeed`. Default `zoomFactor` is 1.0; default `zoomSpeed` seems to be about `0.1`.

## `CAM_SET` (3B)
Parameter Code(s): 0005, 000D

**Signature: `CAM_SET(int cameraHorizontal, Character character)`**

Focuses the camera on a character specified by `character` from an angle & distance determined by `cameraHorizontal`. The exact mapping of integer to camera perspective is unknown at this time.

## `CAM_SET2` (3C)
Parameter Code(s): 0005, 000D, 000D

**Signature: `CAM_SET2(int cameraHorizontal, Character characterLeft, Character characterRight)`**

Much like [`CAM_SET`](#cam-set-3b) except it focuses on two characters rather than one. Note that this function will move characters in order to get them in a shot together, including along the z-axis for some reason. As a result, it can cause some very unexpected behavior when used in scenes where the blocking doesn't already accommodate for it.

## `CAM_MOVE` (3D)
Parameter Code(s): 8019, 8019, 800D, 800D, 8014, 8014, 8010, 8010, 8008, 8008, 8005, 8012

**Signature: `CAM_MOVE([19int mode], [19int predefinedView], [Character gazingCharacter], [Character unusedForSomeReason], [Vector3 gazingVector], [Vector3 viewVector], [PreVec gazingPreVec], [PreVec viewPreVec], [degrees gazingAngleDelta], [degrees viewingAngleDelta], [int cameraHorizontal], [float cameraSpeed])`**

`CAM_MOVE` is a quite complex command. Its behavior depends on `mode`. Regardless of mode, the goal of `CAM_MOVE` is to define both a "gazing point" (where the camera is looking) and a "view point" (where the camera is looking from). The speed of at which this takes place is defined by `cameraSpeed` (default 0.1).

The mode switch:
* When `mode` is 0 (default), `CAM_MOVE` defines both the gazing point and the view point.
* When `mode` is 1, `CAM_MOVE` only defines the gazing point.
* When `mode` is 2, `CAM_MOVE` places the current view point as the gazing point and then sets the view point to the provided point.
* When `mode` is 3, `CAM_MOVE` seems to switch to a `predefinedView` state.

A few notes:
* `Character`s are never valid view points; they are only valid as gazing points (despite being accepted twice??? I cannot explain this). Instead, when using `Character` in `mode` 0, provide `cameraHorizontal` as in `CAM_SET`.
* `gazingAngleDelta` and `viewingAngleDelta` must be used together and can only be used in `mode`s 1 & 2 where they will adjust the gazing or viewing point by the angle specified.

## `MAPCHG` (3E)
Parameter Code(s): 0005

**Signature: `MAPCHG(int mapIndex)`**

Never used in-game, likely because of how unwieldy it is. Switches to a map determined by cross-referencing `mapIndex` into several arrays in memory. There isn't really a good way to know which map you're changing to based on the index. Use [`MAPCHG_ID`](#mapchg_id-3f) instead.

## `MAPCHG_ID` (3F)
Parameter Code(s): 0015, 8019

**Signature: `MAPCHG_ID($mapName, 19int preserveTimeOrIgnoreFlags)**

Switches to a map identified by an ID variable. These variables are defined in (FFFF/000,062)/dat-00018 as a look-up table between the name and their `MAPCHG_SYS` values. Additionally, one can set `preserveTimeOrIgnoreFlags` to 1 to preserve the current time across the map change. Setting `preserveTimeOrIgnoreFlags` to 0 causes the normal LFLG_DISP checks to be skipped. These effects can be preserved by specifying both as in `MAPCHG_ID($mapName, 19lit 0, 19lit 1)`.

## `MAPCHG_DT` (40)
Parameter Code(s): 0005, 0005

**Signature: `MAPCHG_DT(int unused1, int unused2)`**

Soft-locks the game. At one point, may have allowed changing the map based on date/time, but this feature was probably removed when it was decided they wouldn't be encoding that information in scripts as much.

## `MAPCHG_SYS` (41)
Parameter Code(s): 0005, 0005

**Signature: `MAPCHG_SYS(int parentLoc, int childLoc)`**

Directly calls the system's internal `MapChange` function using the internal parameters. The parameters relate to the MCB IDs of the map where the map called is 4xyy where x is the `parentLoc` and yy is the `childLoc` (both in hex). For example, the title screen lives in MCB 4002 and thus is called by `MAPCHG_SYS(0, 2)`, while the first map in the game is MCB 4200 and thus is called by `MAPCHG_SYS(2, 0)`. As a fun bonus, the Special Edition main screen can be called using this function with `MAPCHG_SYS(0, 13)` as it lives in MCB 400D.

Game time will never be preserved when using this command.

## `EV_START` (42)
Parameter Code(s): 0005, 8016, 8005, 8005

**Signature: `EV_START(int eventNumber, [int[] chapters], [int allowSkip], [int otherFlags])`**

Starts playing event number `eventNumber` in the loaded MCB sub-archive. For events with multiple chapters, use `chapters` to specify which ones should play and the order they should play in (leaving off will play all chapters in order).

Setting `allowSkip` to 0 will turn off the ability to skip the cutscene. It defaults to 1. There are also other flags that can be provided, but their function is unknown.

## `EV_STOP` (43)
Parameter Code(s): 

**Signature: `EV_STOP()`**

Stops the currently playing event.

## `IR_ID` (44)
Parameter Code(s): 000D, 800E, 8018, 0005, 8001
## `IR_CHAP` (45)
Parameter Code(s): 0005
## `IR_START` (46)
Parameter Code(s): 8003, 8019, 8015, 801A, 8005
## `IR_STOP` (47)
Parameter Code(s): 
## `IRJUMP` (48)
Parameter Code(s): 0007
## `TIME` (49)
Parameter Code(s): 0005, 8019

**Signature: `TIME(int timeIncrement, [19int dontAnimateClock])`**

Increments the in-game clock by `timeIncrement` minutes. Set `dontAnimateClock` to 1 (default is 0) to suppress the fade slide time change animation.

## `HM` (4A)
Parameter Code(s): 0005, 8019

**Signature: `HM(int unknown, [19int unused])`**

Sets a flag, but it's unknown what that flag does.

## `TL_ADD` (4B)
Parameter Code(s): 0001, 0019, 800A, 0015

**Signature: `TL_ADD(string tlEntryName, 19int tlExcitement, [bool stayOnScreen], $tlFlagVariable)`**

Adds an entry to the timeline. Timeline entries and their corresponding flags are defined in (FFFF/0,83)/dat-0066. `tlExcitement` relates to how much fanfare is played when the timeline event is added: a value of 3 will cause an extra animation on the photo and a bit more sound while a value of 1 will not animate the photo and have less sound. Finally, `stayOnScreen` TRUE will force the timeline to be dismissed manually while FALSE will auto-dismiss it.

## `APPEAR` (4C)
Parameter Code(s): 800A

**Signature: `APPEAR<CHARACTER>([bool appear])`**

Makes an entity visible(`APPEAR<CHARACTER>(TRUE)`) or invisible (`APPEAR<CHARACTER>(FALSE)`). Defaults to TRUE.

## `PLACE` (4D)
Parameter Code(s): 8014, 8010

**Signature: `PLACE<CHARACTER>([Vector3 vectorLocation], [PreVec preVecLocation])`**

Places a character at a particular point in space which you can specify as either a Vector3 or a pre-calculated vector.

## `LOOK` (4E)
Parameter Code(s): 800A, 800D, 8014, 8010, 8005, 8005, 800E

**Signature: `LOOK<CHARACTER>(bool unknown, Character character, Vector3 point, PreVec preVecPoint, int unknown, int unknown, 0Eint unknown)`**

This command is an alias for the [GAZE](#gaze-4f) command.

## `GAZE` (4F)
Parameter Code(s): 800A, 800D, 8014, 8010, 8005, 8005, 800E

**Signature: `GAZE<CHARACTER>(bool actuallyLook, Character character, Vector3 point, PreVec preVecPoint, int speed, int unknown, 0Eint unknown)`**

With no parameters specified, this causes a character to look at the camera. The parameters `character`, `point`, and `preVecPoint` all specify locations for the character to look. The parameter `speed` specifies the time it takes for the look to complete (0 - never, 1 - normal, 2 - instant) and incurs a wait time while the look is executed (the default is to execute asynchronously). `actuallyLook` is pretty much unnecessary &ndash; `GAZE<CHARACTER>(TRUE, PreVec[lit 400])` seems to be equivalent to `GAZE<CHARACTER>(PreVec[lit 400])` and `GAZE<CHARACTER>(FALSE)` seems to be equivalent to `GAZE<CHARACTER>()`.

## `TURN` (50)
Parameter Code(s): 8008, 800D, 8014, 8010, 8005

**Signature: `TURN<CHARACTER>([degrees turnAngle], [CHARACTER character], [Vector3 turnTowardPoint], [PreVec turnTowardPrevec], [int speed])`**

Turns a character in a direction. `turnAngle` defines how many degrees the character should turn (rotating about the upward axis), while `character`, `turnTowardPoint`, and `turnTowardPrevec` all turn the character toward a location. `speed` represents the speed at which the turn is executed and follows the same pattern as the parameter for [`GAZE`](#gaze-4f).

## `BLINK` (51)
Parameter Code(s): 800A

**Signature: `BLINK<CHARACTER>(bool actuallyBlink)`**

Causes a character to blink. If `actuallyBlink` is set to `FALSE`, the character will not blink.

## `FACE` (52)
Parameter Code(s): 0009, 8029, 802A

**Signature: `FACE<CHARACTER>(Expression expression, TearsBool tears, BlushBool blush)`**

Changes the facial expression of `CHARACTER`. Every character has ten facial expressions (0-9). Additionally, specify `tears` or `blush` to `TRUE` to add tears or blushing effects.

## `MOTION` (53)
Parameter Code(s): 0005, 8013, 8005, 8005, 8005
## `ALGO` (54)
Parameter Code(s): 0005
## `WALK` (55)
Parameter Code(s): 
## `AWAY` (56)
Parameter Code(s): 8005
## `OMK_SND` (57)
Parameter Code(s): 
## `OMK_MDL` (58)
Parameter Code(s): 
## `OMK_EVT` (59)
Parameter Code(s): 
## `OMK_DATA` (5A)
Parameter Code(s): 
## `MAPCHG_NEXT` (5B)
Parameter Code(s): 8019
## `SET_TIME` (5C)
Parameter Code(s): 0005, 0005
## `SET_EAR` (5D)
Parameter Code(s): 000A
## `CAM_SAV` (5E)
Parameter Code(s): 
## `DISP_CHG` (5F)
Parameter Code(s): 
## `NECK` (60)
Parameter Code(s): 8019
## `ABTSE` (61)
Parameter Code(s): 0005
## `EV_CHAP_LOOP` (62)
Parameter Code(s): 0005, 0019
## `CAM_QUAKE` (63)
Parameter Code(s): 8008, 8008, 8012, 8012, 8003, 8019
## `RANDOM` (64)
Parameter Code(s): 0005, 0005, 0005
## `MOVIE_PLAY` (65)
Parameter Code(s): 8005, 8019
## `STORY_END` (66)
Parameter Code(s): 
## `MAPMDLCHG` (67)
Parameter Code(s): 0005
## `TUTORIAL` (68)
Parameter Code(s): 
## `MENU_LOCK` (69)
Parameter Code(s): 000A
## `TURN2` (6A)
Parameter Code(s): 8008, 800D, 0003, 8005
## `CAM_RESET` (6B)
Parameter Code(s): 
## `CAM_SET_PF` (6C)
Parameter Code(s): 000D, 8012
## `TALK` (6D)
Parameter Code(s): 000A, 8003
## `LOOP_CTU` (6E)
Parameter Code(s): 
## `SMENU_LOCK` (6F)
Parameter Code(s): 000A

**Signature: `SMENU_LOCK(bool lock)`**

Locks (`SMENU_LOCK(TRUE)`) or unlocks (`SMENU_LOCK(FALSE)`) the save menu. (Untested!)

## `LOOP_MIMIC` (70)
Parameter Code(s): 
## `POINT_INVALID` (71)
Parameter Code(s): 000A
## `SET_PFLAG` (72)
Parameter Code(s): 0015, 0005, 8019
## `SET_DV` (73)
Parameter Code(s): 000A
## `UI_PLACE` (74)
Parameter Code(s): 000A
## `DISP_RST_N` (75)
Parameter Code(s): 
## `TNW_NH` (76)
Parameter Code(s): 0001, 801D, 8019, 8015