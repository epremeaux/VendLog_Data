# Temperature Probe Telemetry: Cross-Machine Analysis

## Conclusion

**Treat VEND-to-VM ROOT messages as the candidate source of probe data, not VM ROOT-to-VEND `32` messages.** In the Red Coke capture, `32` is sent to VEND *before* the related VEND-to-VM ROOT `B2`. My earlier description of `32` as a temperature report, and my interpretation of `C3` as proof that a `B2` reading is invalid, were not established by the data.

The old notebook proposes that a byte in VEND-to-VM ROOT `B2` is temperature encoded as `0x80 + Celsius`. The Red Coke logs reproduce the claimed byte patterns, but the encoding, physical origin, and sensor mapping are **unverified**. In particular, the strong relationship with the earlier `32` message means that a `B2` value could reflect command data rather than an independent probe measurement.

The other three selected five-minute logs contain no matching `B2` message. This does **not** prove they lack temperature data: Cheerio and Ebina Blue have other recurring VEND-to-VM ROOT message types, and Ebina White Coke has traffic from a different VEND address. None is established as a temperature message here.

## Direction and packet sequence

In the Red Coke capture, the sequence for slot `01` is as follows (source lines 726-730):

```text
00:01:14:354  VM ROOT  - VEND     : --------	---  B  08:00 - 08:30   0E  0B   32 8D 01 00 00 00 A5 3C 86 39 60
00:01:14:365  VEND     - VM ROOT  : --------	---  B  08:30 - 08:00   0E  06   83 8D 49 32 7F 00
00:01:14:401  VM ROOT  - VEND     : --------	---  B  08:00 - 08:30   0E  04   05 8D 00 83
00:01:14:563  VEND     - VM ROOT  : --------	---  B  08:30 - 08:00   0E  0B   B2 22 01 00 00 00 5A 86 00 00 20
00:01:14:601  VM ROOT  - VEND     : --------	---  B  08:00 - 08:30   0E  04   05 22 00 B2
```

`32` goes from `08:00` to `08:30`; `B2` goes in the opposite direction. Both contain slot `01` and byte `86`, but `32` comes first. This observation alone does not establish whether either byte is a physical sensor reading, a command parameter, or an echo. The two sequence bytes (`8D` and `22`) differ, so a parser must not assume they are equal.

Another slot, with `C3` in the earlier `32` (source lines 751 and 754):

```text
00:01:16:711  VM ROOT  - VEND     : --------	---  B  08:00 - 08:30   0E  0B   32 8F 03 00 00 00 A5 C3 00 00 98
00:01:16:919  VEND     - VM ROOT  : --------	---  B  08:30 - 08:00   0E  0B   B2 24 03 00 00 00 5A 83 00 FF 24
```

The interpretation of `3C` as “sensor present” and `C3` as “no sensor” comes from the old analysis; it is **not independently verified**. Do not discard `B2 83` as an invalid temperature solely because of the preceding `C3`, nor assume it represents 3 C.

## Candidate `B2` payload

The payload below is the complete 11-byte payload from the VEND-to-VM ROOT slot `01` sample above. `0B` is the payload length displayed in the log; addresses and other log fields precede it.

```text
B2 22 01 00 00 00 5A 86 00 00 20
```

| Payload offset, zero-based | Sample | Observed or hypothesized meaning |
|---:|---|---|
| 0 | `B2` | Message identifier |
| 1 | `22` | Sequence-like byte |
| 2 | `01` | Slot/index |
| 3-5 | `00 00 00` | Unknown; `FF`-index records can differ |
| 6 | `5A` | Observed marker |
| 7 | `86` | Candidate temperature byte; `0x86 - 0x80 = 6` C is an unverified hypothesis |
| 8-10 | `00 00 20` | Trailing bytes; meaning unverified |

For code, select the VEND `08:30` to VM ROOT `08:00` direction, length `0B`, message `B2`, and marker `5A`, then retain the raw payload and slot. Treat the derived Celsius value as experimental until checked against an independent thermometer or controlled sensor change. This signature is specific to the Red Coke observations, not a universal parser for all four machines.

## Red Coke sweep comparison

In `Ebina Red Coke/#1 5 min boot log.txt`, captured 2026-11-06, a local parse found 237 VEND-to-VM ROOT `B2` records in this format: 235 numbered slots and two index `FF` records. The numbered records form 14 complete `01`-through-`10` sweeps and one final partial sweep of 11 slots. The `FF` records are not present in every sweep; their meaning, including the old claim of ambient temperature, is unverified.

The second complete sweep reproduces the old analysis's B2 byte table. Each candidate Celsius value below is calculated only using the old, **unverified** `byte - 0x80` hypothesis. `32` values are shown solely as preceding context, not as measured temperatures or validated sensor flags. Full packets for slots `01` and `03` appear above.

| B2 slots | B2 byte | Candidate C per slot | Earlier `32` byte at offset 7 |
|---|---|---|---|
| 01 / 09 | `86` / `86` | 6 / 6 | `3C` / `3C` |
| 02 / 0A | `82` / `82` | 2 / 2 | `3C` / `3C` |
| 03 / 0B | `83` / `83` | 3 / 3 | `C3` / `C3` |
| 04 / 0C | `81` / `81` | 1 / 1 | `3C` / `3C` |
| 05 / 0D | `84` / `84` | 4 / 4 | `3C` / `3C` |
| 06 / 0E | `88` / `88` | 8 / 8 | `3C` / `3C` |
| 07 / 0F | `8A` / `8A` | 10 / 10 | `3C` / `3C` |
| 08 / 10 | `83` / `83` | 3 / 3 | `C3` / `C3` |

In 11 of the 14 complete sweeps, all eight B2 pairs (`01/09` through `08/10`) have identical candidate bytes. The other three are the initial sweep and two transition sweeps. This pattern does not establish a physical left/right or front/back mapping.

Among the preceding `32` records, 13 consecutive complete sweeps after the initial sweep each have four `C3` bytes; their slot positions change. Across the complete sweeps, `C3` occurs at 12 of 16 numbered slots. This is a repeatable traffic pattern, not evidence that four physical probes are absent, resting, or rotating.

## Four-machine comparison

| Machine | Long-duration source examined | VEND-to-VM ROOT observation | Result |
|---|---|---|---|
| Cheerio Sanden | `Cheerio Sanden/5 minute log, animation the whole time but only intermittent led scans.txt` (2026-11-27) | No Red Coke-style `0E 0B B2` record. Repeated `0E 11 80` and `0E 12 95` records exist. | Other candidate traffic exists; temperature fields are unverified. |
| Ebina Blue | `Ebina Blue/#3 5 minute boot.txt` (2026-11-06) | No Red Coke-style `0E 0B B2` record. Repeated `0E 11 80` and `0E 12 95` records exist. | Other candidate traffic exists; temperature fields are unverified. |
| Ebina Red Coke | `Ebina Red Coke/#1 5 min boot log.txt` (2026-11-06) | 237 Red Coke-style `B2` records; repeated `0E 11 80` and `0E 12 95` records also exist. | `B2` matches the old byte pattern, but its physical meaning and encoding are unverified. |
| Ebina White Coke | `Ebina White Coke/#2 5 minute boot log.txt` (2026-11-06) | No Red Coke-style `0E 0B B2` record. The selected capture has VEND NEW `0E:C0` to VM ROOT `08:00` traffic rather than VEND `08:30` to VM ROOT. | Different address and message formats; no temperature field identified. |

For example, the following complete VEND-to-VM ROOT `80` lines recur in the first three captures. They are **not decoded temperature packets**; they are examples of additional traffic that would be missed by searching only for `B2`:

```text
Cheerio: 00:26:23:041  VEND     - VM ROOT  : --------	---  B  08:30 - 08:00   0E  11   80 9F 9E 96 00 21 17 00 20 18 00 00 00 00 00 00 4C
Blue:    00:00:34:429  VEND     - VM ROOT  : --------	---  B  08:30 - 08:00   0E  11   80 01 20 1B 00 20 1D 00 21 1E 00 00 00 00 00 00 46
Red:     00:00:33:986  VEND     - VM ROOT  : --------	---  B  08:30 - 08:00   0E  11   80 01 22 1B 00 1E 1B 00 1E 1B 00 00 00 00 00 00 46
```

The prefixes `Cheerio:`, `Blue:`, and `Red:` identify the sources and are not part of the log lines. The notebook's Cheerio analysis offers a separate, unverified sales/price-counter interpretation of `95`; neither that interpretation nor a temperature interpretation is established here.

## Next validation

Capture full VEND-to-VM ROOT traffic while independently measuring temperature and changing one probe or cabinet zone at a time. Compare raw bytes before and after the change, including `80`, `95`, `B2`, and any other changing VEND-originated messages. For White Coke, also capture `0E:C0` to `08:00`. A controlled change should distinguish a real sensor reading from an echo, counter, or unrelated status field.

## Sources

- Old analysis: `NOTEBOOK/Temperature probe analysis.txt`
- Additional prior analysis: `NOTEBOOK/Cheerio VM analysis.txt`
- Cheerio Sanden: `Cheerio Sanden/5 minute log, animation the whole time but only intermittent led scans.txt`, line 123.
- Ebina Blue: `Ebina Blue/#3 5 minute boot.txt`, line 312.
- Ebina Red Coke: `Ebina Red Coke/#1 5 min boot log.txt`, lines 161, 726-730, and 751-754.
- Ebina White Coke: `Ebina White Coke/#2 5 minute boot log.txt`, lines 151 and 580.
