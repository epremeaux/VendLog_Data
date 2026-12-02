# JVMA Error Codes

## Scope and conclusion

Compare [Ebina Blue](../Ebina%20Blue/JVMA%20Blue%20error%20coin%20chute%20error%20light%20blink%20on%20keyboard.txt) and [Ebina Food](../Ebina%20Food/food%20errors%20%28coin%20chute%29%20keyboard%20error%20light%20blinks%20but%20no%20other%20indicator.txt). The user identified the simulated fault in both captures as **C3: check that the change cassette is correctly installed**. The cassette was pulled out **after** each `error...` marker, then reinserted and the error cleared **before** the following `clear...` marker. The physical actions and keyboard light are not independently timestamped, and the captures do not confirm a displayed code.

Food's `08:00 -> 09:32`, `01` message repeatedly changes its second payload byte between `80` and `00` around the recorded C3 cycles. However, the same bit remains set in Blue across all three cycles and is also set before one Food `error...` marker. It is a **candidate Food indicator-related bit**, not a validated C3 detector or universal fault signal. This analysis prioritizes traffic destined for SandenKB and ignores command-failure text and common interrupt records.

The user explains that the SandenKB display does not change to show the error: only its error light blinks. The error code is displayed separately on the machine control module. A search for the proposed seven-segment `C3` patterns below did not identify that display in these captures.

## Keyboard comparison

The table considers complete `--- B` frames with control `0E`, length `03`, direction `08:00 -> 09:32`, and payload beginning `01`. The payload byte positions are zero-based; the candidate is bit `0x80` of byte 1.

| Capture | Observed payloads | Examples |
|---|---|---|
| Blue coin-chute | `01 90 00` (7 frames) | `00:04:12:747`, `00:04:30:120` |
| Food coin-chute | `01 80 00` (11), `01 00 00` (12) | `00:00:27:848` (`80`), `00:00:40:288` (`00`), `00:00:48:158` (`80`) |
| [Blue five-minute boot](../Ebina%20Blue/%233%205%20minute%20boot.txt) | `01 10 00` (11), `01 00 00` (1) | `00:00:28:573` (`10`) |
| [Food five-minute boot](../Ebina%20Food/%234%205%20minute%20boot%20log%20%28food%29.txt) | `01 00 00` (12) | `00:00:30:296` (`00`) |

Within each machine, the C3 capture's set-bit value differs from a boot value by `0x80`: Blue `90` vs `10`, Food `80` vs `00`. These boot recordings are useful comparisons, but are not independently verified fault-free controls.

### Food: four annotated cycles

The table gives the first complete matching `01` packet with bit `0x80` set after each `error...` and before the next `clear...`, and the first with the bit clear after `clear...` and before the next `error...` or end of capture. Times for the markers are bounds from the surrounding timestamped lines, not exact action times; the action itself is not necessarily at either bound.

| Cycle | `error...` marker bracket | First following `01 80 00` | `clear...` marker bracket | First following `01 00 00` |
|---|---|---|---|---|
| 1 | `00:00:26:455`-`00:00:26:555` | `00:00:27:848` | `00:00:37:025`-`00:00:38:465` | `00:00:40:288` |
| 2 | `00:00:49:394`-`00:00:50:495` | `00:00:57:359` | `00:01:00:095`-`00:01:00:495` | `00:01:01:917` |
| 3 | `00:01:05:699`-`00:01:05:796` | `00:01:07:408` | `00:01:12:495`-`00:01:12:996` | `00:01:14:457` |
| 4 | `00:01:39:406`-`00:01:39:606` | `00:01:41:909` | `00:01:49:076`-`00:01:49:287` | `00:01:52:578` |

This is a useful four-cycle correlation, not an exact match to the fault state. In cycle 2, `01 80 00` is already sent at `00:00:48:158` and `00:00:48:595`, **before** `error...`, after the previous cassette reinsertion and clear. After that marker, `01 00 00` occurs at `00:00:56:599` and `00:00:57:095` before `01 80 00` at `00:00:57:359`. All four selected `01 00 00` messages are after the `clear...` marker, even though the user says the error was already cleared before the marker. Command/display delays, other activity, or unrelated state could explain discrepancies; the recording does not determine why.

### Blue: three annotated cycles

The first matching packet after each marker and before the next marker is `01 90 00` throughout:

| Cycle | After `error...` | After `clear...` |
|---|---|---|
| 1 | `00:04:20:520` | `00:04:30:120` |
| 2 | `00:04:37:340` | `00:04:44:140` |
| 3 | `00:04:48:940` | `00:04:58:140` |

It was also `01 90 00` before the first error marker at `00:04:12:747`. Thus neither the full value nor bit `0x80` distinguishes the annotated Blue fault/clear intervals in the observed complete packets. Lost frames and unknown physical action times limit what can be inferred between packets.

The keyboard family also includes `05` commands, such as Blue `05 00 00` and `05 04 00`, and Food `05 20` and `05 24`. Both values for each machine also occur in its boot capture, and the error captures do not show a complete consistent pair across every cycle. Their relationship to C3 or the keyboard light is unconfirmed.

The [Food product-jam capture](../Ebina%20Food/video%20buy%207%20jam%20error.txt) also contains `01 80 00` at `00:25:08:852`, after `01 00 00` at `00:25:05:546`. The user confirms that this capture has a different error, not C3, and that the SandenKB error light would be blinking. This supports investigating `0x80` as a possible **general error-light indicator**, rather than a C3-specific code. Blue's unchanged value and Food's timing exceptions still prevent a reliable state mapping; the captures do not independently synchronize the bit with the physical light.

The reverse-direction `09:32 -> 08:00`, `0E 04`, payload `80 00 00 80` recurs approximately every five seconds in both C3 captures and both boot recordings; it is not a unique error event. Blue also has one `80 00 00 83` at `00:04:34:758`, which is not sufficient to establish a meaning.

## Vending-controller comparison

The captures also contain complete `08:30 -> 08:00`, `0E 12` messages beginning `81`, `93`, and `94`. For example:

| Capture | Timestamp | Payload |
|---|---|---|
| Blue coin-chute | `00:04:18:825` | `94 F6 FF FF 6F FF FF FF FF FF FF FF FF FF FF FF FF FF` |
| Blue boot | `00:00:39:620` | Same payload except the second byte. |
| Food coin-chute | `00:00:30:040` | `94 31 FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF` |
| Food boot | `00:00:31:360` | Same payload except the second byte. |

For these examples the second byte varies; its meaning is not established. The different Blue and Food bytes do not establish a shared error flag or indicate that either machine is fault-free. Similarly, Food's `81` and `93` payloads in the coin-chute capture recur in its boot capture apart from their second bytes. No specific error meaning can be inferred from these comparisons.

Food also contains `08:F1` food-elevator and `09:51` ten-key traffic that should not be confused with the `09:32` Sanden keyboard. Blue contains an `08:80`-`08:9D` LED sequence, but Food's capture does not establish an equivalent sequence or an error-code mapping.

## Search for a C3 display

The user's [seven-segment notes](../NOTEBOOK/NOTES.txt) identify `B0` as digit `3` and propose `C6` as `C` in an inverted segment encoding. The notes describe a price-display context, not necessarily the control module's display protocol. A display might also use a different byte order, encoding, bit polarity, multiplexing, or non-bus control.

Both entire C3 captures were searched for exact hexadecimal byte tokens `C6` and `B0`, including incomplete lines. `C6` does not appear in either capture. Consequently there is no literal `C6`/`B0` pair, in either order, even split across logged lines. Blue has no `B0` token either. This rules out only these exact bytes in the captured text, not a C3 display using another representation or unobserved traffic.

Food has 50 `B0` occurrences, all in complete `08:00 -> 09:01` HEAD frames with payload `E0 B0 FF FF FF FF FF FF`. The logger labels them `$: 0003`. The same payload appears before the first error marker at `00:00:20:945`, during the first error interval at `00:00:28:955`, and after the first clear marker at `00:00:38:965`; all 50 matching HEAD frames remain identical across the annotated cycles. The isolated `B0` is therefore not evidence of a changing C3 error display.

With the high bit masked, possible decimal-point variants would be `46` and `30`, if this display used the same segment mapping. Blue has one complete `46` byte, as the second byte of `08:00 -> 08:30` payload `16 46 04 00 00 05 00 00 05 00 00 06 00 00` at `00:04:25:456`, not an established display frame. Food has no `46` payload byte in its complete frames; its many `30` bytes include `09:51` ten-key command bytes. These are not a validated C3 display. The scan does not establish the control module's actual encoding or whether its display traffic is present on the captured bus.

## Food machine service-code chart

The [Food machine's photographed service-code chart](../Ebina%20Food/food%20machine%20error%20code%20list.jpg) describes displayed service codes, including:

| Displayed code | Chart guidance, summarized |
|---|---|
| `C0` | Check for a coin jam in the coin validation section. |
| `C1` | Check for a coin jam in the coin payout section. |
| `C2` | Check that the coin validation section connector is correctly attached. |
| `C3` | Check that the change cassette is correctly installed; the user identified this as the simulated fault in both captures. |
| `C4` | Check whether the coin selector connector is disconnected. |

These are labels on this machine's physical chart, not decoded packet values or a universal JVMA mapping. Although the simulated fault was identified as C3, the capture does not show which code, if any, was displayed.

## Follow-up

Record timestamped video or a light sensor alongside the bus and exact cassette removal/reinsertion timestamps, with a verified fault-free period. Include the control-module display in the recording and compare its observed codes with traffic at each fault and clear; determine whether that display is actually driven over the captured bus and which encoding it uses. Compare SandenKB-bound `01` byte-1 bit `0x80` with the physical light. Repeat for different fault types and both machines. Confirm protocol meanings before implementing a production error decoder.
