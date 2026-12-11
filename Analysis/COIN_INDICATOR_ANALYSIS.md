# VCCS Coin Indicator Lamps Analysis
## 100 Yen & 10 Yen Coin Indicators

### Overview
This analysis identifies the protocol messages from VM ROOT to HEAD that control the two coin indicator lamps:
- **100 yen coin indicator** (100円)
- **10 yen coin indicator** (10円)

The messages have a consistent frame shape, but this log does not establish that either payload byte is a direct lamp-state field. In particular, identical payload values recur across the user-marked lamp states.

---

## Message Format

The non-price messages considered here follow this pattern:
```
Timestamp  VM ROOT  - HEAD     : --------	---  B  08:00 - 09:01   0E  02   BB BB
                                                                           ^^  ^^
                                                              Payload byte 1  Payload byte 2
```

**Message Structure:**
- `0E 02` - Frame fields shown by the logger before the two payload bytes
- Payload byte 1: values include `E1`, `E2`, `E3`, and `E6`
- Payload byte 2: values include `F8`, `FF`, `FE`, `FC`, `06`, `FA`, and `FB`

These are observed byte positions only; their protocol meanings are not decoded by this log.

---

## State Transitions

### STATE 1: Both Lamps ON (100 yen + 10 yen)
**Marked at line 11: "needs 100 and 10"**

First observation:
- **Line 49** (00:41:36:044): `E1 F8`
- **Line 61** (00:41:36:456): `E3 FF`
- **Line 86** (00:41:37:666): `E3 FE`
- **Line 94** (00:41:37:956): `E1 FC`

### STATE 2: 100 Yen Lamp OFF, 10 Yen Lamp ON
**Marked around line 310: "100 yen cleared"**

Observations after 100 yen lamp is cleared (line 310+):
- **Line 365** (00:43:17:983): `E6 06` ← New state
- **Line 368** (00:43:18:183): `E3 FE`
- **Line 369** (00:43:18:283): `E2 FF`
- **Line 373** (00:43:18:385): `E1 FE`
- **Line 446** (00:43:23:485): `E1 FA`
- **Line 447** (00:43:23:495): `E3 FF`
- **Line 507** (00:43:27:003): `E3 FE`
- **Line 511** (00:43:27:203): `E1 FE`

`E6 06` appears after this annotation, but it is not unique to this interval: it occurs again at line 627, still before the later “add 10 yen coins” annotation at line 761. It should not be treated as a proven lamp-state code.

### STATE 3: 10 Yen Lamp Also OFF
**Marked at line 761: "add 10 yen coins"**

The following non-price messages occur after line 761:
- **Line 828** (00:45:30:933): `E1 FB`
- **Line 840** (00:45:31:332): `E3 FE`
- **Line 842** (00:45:31:532): `E1 FF`
- **Line 906** (00:45:37:045): `E1 FB`
- **Line 916** (00:45:37:233): `E3 FF`
- **Line 957** (00:45:39:933): `E3 FE`
- **Line 959** (00:45:40:132): `E1 FF`

Lines 627–635 precede line 761 and therefore must not be used as evidence for this final state. Line 635 is the `$: 0000` price message and is excluded from the non-price message list.

---

## What the Byte Repetition Means

The earlier proposed mapping of the second payload byte's bits to the two lamps is not supported and should be withdrawn:

- `FE` appears in the initial interval (both lamps marked on), after the 100-yen lamp is marked cleared, and after the 10-yen lamp is marked off.
- `FF` also appears in all three intervals.
- Therefore, neither `FE` nor `FF`, interpreted as a standalone state byte, distinguishes these lamp states. A fixed bit-to-lamp mapping on this byte alone cannot explain the annotations.
- `E6 06` is observed after the line-310 annotation and again at line 627, before the line-761 annotation. It is not unique to the line-310 interval.

This does not rule out a bit field used with additional context (for example, another command byte, message sequence, or stateful protocol behavior). The trace alone is insufficient to identify such a mapping. The first payload byte also has not been decoded; assigning meanings to `E1`–`E6` from these observations would be speculative.

### Polarity: Active-Low Is Possible

The earlier proposed `1 = ON` interpretation was an unjustified assumption. The user's observations from other analyses of this machine make `0 = ON` (active-low) a plausible alternative, but this log alone does not establish either polarity. Reversing the polarity would change how individual bits are interpreted; it would not make a repeated byte such as `FE` or `FF` uniquely identify different lamp states when treated as a standalone state snapshot. A bit field could still be part of a larger command or contextual sequence.

---

## Error Handling & State Recovery

The log shows error conditions marked with VCCS KBD messages:

VCCS KBD messages and the inline `Bad Command` / `Failed` annotations occur in this trace, but their presence does not establish that the `VM ROOT - HEAD` payload bytes encode lamp state. The visible HEAD message bytes recur across user-marked states, including periods surrounding the errors and later activity. The log therefore does not prove which HEAD message causes a lamp to extinguish or restore, nor whether a reset restores a lamp state.

---

## Conclusions

### Supported by This Log
- There are 23 non-price `VM ROOT - HEAD` messages in the listed set, each with two payload bytes following `0E 02`.
- The operator annotations mark three lamp conditions: both lamps on before line 310, the 100-yen lamp cleared after line 310, and the 10-yen lamp also cleared after line 761.
- The same second-byte values, notably `FE` and `FF`, occur in all three annotated intervals.

### Not Established
- Which payload byte or bits control either lamp.
- Whether a lamp-control bit is active-high or active-low.
- Whether a payload value is a direct state snapshot, a command, or part of a larger stateful exchange.
- Which specific message is responsible for a lamp changing or being restored after an error.

The original bit-to-lamp assignment was an unsupported inference and is withdrawn. To establish a mapping, compare controlled captures where one lamp changes at a time, keeping other actions and protocol context fixed, and include the full exchange around the transition.

### Recommended Next Steps:
1. Capture a live session while changing only one lamp state at a time.
2. Record the full protocol exchange and independently confirm each physical lamp state.
3. Test both bit polarities against the controlled captures before assigning meanings to either payload byte.

---

## Complete Message List

| Line | Timestamp | First Byte | Second Byte | State | Notes |
|------|-----------|-----------|-------------|-------|-------|
| 49 | 00:41:36:044 | E1 | F8 | Both ON | Initial |
| 61 | 00:41:36:456 | E3 | FF | Both ON | |
| 86 | 00:41:37:666 | E3 | FE | Both ON | |
| 94 | 00:41:37:956 | E1 | FC | Both ON | |
| 365 | 00:43:17:983 | E6 | 06 | Transition | 100 yen OFF |
| 368 | 00:43:18:183 | E3 | FE | 100 OFF | |
| 369 | 00:43:18:283 | E2 | FF | 100 OFF | |
| 373 | 00:43:18:385 | E1 | FE | 100 OFF | |
| 446 | 00:43:23:485 | E1 | FA | 100 OFF | |
| 447 | 00:43:23:495 | E3 | FF | 100 OFF | |
| 507 | 00:43:27:003 | E3 | FE | 100 OFF | |
| 511 | 00:43:27:203 | E1 | FE | 100 OFF | |
| 627 | 00:45:18:143 | E6 | 06 | 100 OFF, 10 ON | Before line-761 annotation |
| 630 | 00:45:18:332 | E3 | FF | 100 OFF, 10 ON | Before line-761 annotation |
| 631 | 00:45:18:432 | E2 | FF | 100 OFF, 10 ON | Before line-761 annotation |
| 632 | 00:45:18:532 | E1 | FA | 100 OFF, 10 ON | Before line-761 annotation |
| 828 | 00:45:30:933 | E1 | FB | Both OFF | After line-761 annotation |
| 840 | 00:45:31:332 | E3 | FE | Both OFF | After line-761 annotation |
| 842 | 00:45:31:532 | E1 | FF | Both OFF | After line-761 annotation |
| 906 | 00:45:37:045 | E1 | FB | Both OFF | After line-761 annotation |
| 916 | 00:45:37:233 | E3 | FF | Both OFF | After line-761 annotation |
| 957 | 00:45:39:933 | E3 | FE | Both OFF | After line-761 annotation |
| 959 | 00:45:40:132 | E1 | FF | Both OFF | After line-761 annotation |

