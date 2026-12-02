# Unique Addresses Across Machine Logs

## Scope and method

Compared all text captures in the six named folders recursively: `.txt`, `.log`, `.out`, and extensionless files, including UTF-16 files. Images, videos, metadata, source code, and the two Cheerio `.demo` captures were not decoded. The folder name is used as the comparison group; notably, **Shinjuku office contains logs explicitly named for different machines**, so a Shinjuku-only address is not necessarily unique to one physical machine.

Addresses are the two-byte source and destination fields of formatted `B` or `D` frame lines, not payload bytes, timestamps, standalone monitor commands, transmitted commands, or device names. Terminal-escaped control characters were decoded when examining logged frames. An address is *strictly exclusive* to a folder here only if it does not appear in those address fields in any other folder, including in `--L` or otherwise incomplete lines. A *normal-frame-only candidate* has normal-looking frames in just one folder, but also appears in questionable lines elsewhere.

For the main results, a normal-looking frame means `---`, control `0E`, nonzero declared data length, and at least that many displayed payload bytes. This is a practical filter, **not checksum verification**: even a `---` frame may contain a bad address. The appendix also lists strictly exclusive addresses seen only in other or incomplete frame lines, so these observations are not silently discarded.

| Folder | Text files scanned | Files with parsed frame lines |
|---|---:|---:|
| Cheerio Sanden | 66 | 58 |
| Ebina Blue | 6 | 6 |
| Ebina Food | 20 | 20 |
| Ebina Red Coke | 12 | 8 |
| Ebina White Coke | 5 | 4 |
| Shinjuku office | 76 | 70 |

Files without parsed frame lines include interrupt-only captures, diagnostic output, and notes. Filtered captures, duplicated lines, duplicate files, differing machine activity, and unequal capture lengths limit what absence and counts mean. No conclusion applies to machines outside these folders.

## Summary

| Folder | Strictly exclusive addresses with normal-looking frames | Interpretation |
|---|---|---|
| Cheerio Sanden | `08:37`, `09:02`, `09:22`, `0A:A2` | Only 1–2 sightings each; suspicious and not suitable as identifiers without confirmation. |
| Ebina Blue | None | No strictly exclusive normal-looking address found. |
| Ebina Food | `08:F1`, `09:55` | `08:F1` is repeatedly observed in both directions; `09:55` occurs once and may be an error. |
| Ebina Red Coke | None | No strictly exclusive normal-looking address found. |
| Ebina White Coke | `08:1A` | One sighting only; possibly an error. |
| Shinjuku office | `0B:80`–`0B:81`, `0B:84`–`0B:8F`, `0B:91`–`0B:9D`, `0E:83`–`0E:8F`, `0E:91`–`0E:A3`, `09:35`, `0B:A2`, `0E:F0` | Repeated `0B` and `0E` destination families; the final three occur once each. Shinjuku is a multi-machine folder. |

Ranges above are inclusive hexadecimal addresses. Their omitted gaps are listed separately below; do not treat the whole range as strictly exclusive.

## Address sharing across all six folders

The group table lists the exact combination of folders with normal-looking frames for each address. Other folders may still contain questionable sightings; consult the complete index before interpreting a group as exclusive.

The complete index includes every distinct source or destination address found in the scoped frame lines, including questionable-only addresses. Columns are **CS** = Cheerio Sanden, **EB** = Ebina Blue, **EF** = Ebina Food, **ER** = Ebina Red Coke, **EW** = Ebina White Coke, and **SO** = Shinjuku office. `Y` means a normal-looking frame was found, `?` means only a questionable or incomplete frame was found, and `-` means no matching frame was found. Neither `Y` nor `?` proves a functioning device; absence from a capture does not prove a machine lacks that address.

### Groups by normal-looking frame observations

| Folders with normal-looking frames | Count | Addresses |
|---|---:|---|
| All six | 2 | `08:00`, `09:01` |
| CS + EB + EF + ER + SO | 2 | `08:30`, `08:40` |
| CS + EB + ER + EW + SO | 30 | `08:80`-`08:9D` |
| CS + EB + EF | 1 | `09:32` |
| CS + EF + SO | 1 | `09:00` |
| CS + ER + SO | 2 | `08:20`, `08:70` |
| CS + EW + SO | 1 | `08:01` |
| ER + EW + SO | 6 | `08:18`, `09:31`, `0E:80`, `0E:C0`, `0E:D0`, `0E:D1` |
| CS + ER | 1 | `08:08` |
| CS + EW | 1 | `0D:01` |
| CS + SO | 8 | `00:00`, `08:9E`-`08:A3`, `0C:00` |
| CS | 17 | `00:30`, `01:01`, `02:00`, `04:00`, `04:30`, `08:04`, `08:10`, `08:32`, `08:37`, `08:38`, `08:B0`, `09:02`, `09:22`, `0A:00`, `0A:30`, `0A:A2`, `0C:30` |
| EF | 3 | `08:F1`, `09:51`, `09:55` |
| EW | 1 | `08:1A` |
| SO | 68 | `09:35`, `0B:80`-`0B:9D`, `0B:A2`, `0E:81`-`0E:A3`, `0E:F0` |
| None; questionable observations only | 392 | See complete index below |

### Complete address-by-folder index

| Address | CS | EB | EF | ER | EW | SO | Comment |
|---|---|---|---|---|---|---|---|
| `00:00` | Y | ? | ? | ? | ? | Y | - |
| `00:01` | ? | - | - | ? | - | - | - |
| `00:02` | ? | - | - | ? | - | - | - |
| `00:03` | - | - | - | ? | - | - | - |
| `00:04` | ? | - | - | - | - | - | - |
| `00:05` | ? | - | - | ? | - | - | - |
| `00:07` | ? | ? | - | - | - | - | - |
| `00:08` | ? | - | - | - | - | - | - |
| `00:0B` | ? | ? | - | ? | ? | - | - |
| `00:0C` | ? | ? | ? | ? | - | ? | - |
| `00:0E` | ? | - | - | - | - | - | - |
| `00:0F` | - | - | - | ? | - | - | - |
| `00:10` | - | - | - | ? | - | - | - |
| `00:11` | - | - | - | ? | - | - | - |
| `00:12` | - | - | - | ? | - | - | - |
| `00:15` | - | - | - | ? | - | - | - |
| `00:16` | - | - | - | ? | - | - | - |
| `00:17` | ? | - | - | ? | ? | - | - |
| `00:18` | ? | ? | - | ? | - | - | - |
| `00:1B` | - | ? | - | - | - | - | - |
| `00:1C` | ? | - | - | - | - | - | - |
| `00:1D` | ? | - | - | - | - | - | - |
| `00:20` | ? | - | - | ? | - | - | - |
| `00:21` | ? | - | - | ? | - | - | - |
| `00:30` | Y | - | - | ? | - | - | - |
| `00:31` | ? | - | - | ? | - | - | - |
| `00:36` | - | - | - | ? | - | - | - |
| `00:37` | - | - | - | - | ? | - | - |
| `00:38` | ? | - | - | ? | - | - | - |
| `00:3A` | ? | - | - | - | - | - | - |
| `00:5C` | ? | - | - | - | - | - | - |
| `00:60` | ? | - | - | - | - | - | - |
| `00:BA` | ? | - | - | - | - | - | - |
| `00:C0` | ? | - | - | - | - | - | - |
| `00:C2` | ? | - | - | - | - | - | - |
| `00:C3` | ? | - | - | ? | - | - | - |
| `00:E5` | ? | - | - | - | - | - | - |
| `00:E8` | ? | - | - | ? | - | - | - |
| `00:F0` | - | - | - | ? | - | - | - |
| `01:00` | - | - | - | ? | - | - | - |
| `01:01` | Y | - | - | ? | - | - | - |
| `01:03` | - | - | - | ? | - | - | - |
| `01:10` | - | - | - | ? | - | - | - |
| `01:20` | - | - | - | ? | - | - | - |
| `01:21` | - | - | - | ? | - | - | - |
| `01:31` | - | - | - | ? | - | - | - |
| `01:63` | - | - | - | ? | - | - | - |
| `01:64` | - | - | - | ? | - | - | - |
| `01:68` | - | - | - | ? | - | - | - |
| `01:69` | - | - | - | ? | - | - | - |
| `01:70` | ? | - | - | ? | - | - | - |
| `01:74` | - | - | - | ? | - | - | - |
| `01:80` | ? | - | - | ? | - | - | - |
| `01:83` | ? | - | - | - | - | - | - |
| `01:89` | - | - | - | ? | - | - | - |
| `01:8C` | - | - | - | ? | ? | - | - |
| `01:BA` | - | - | - | - | - | ? | - |
| `01:C0` | ? | - | - | - | - | - | - |
| `02:00` | Y | ? | - | ? | - | - | - |
| `02:04` | - | - | - | ? | - | - | - |
| `02:08` | - | - | - | ? | - | - | - |
| `02:09` | - | - | - | ? | - | - | - |
| `02:0C` | - | ? | - | - | - | - | - |
| `02:20` | - | - | - | ? | - | - | - |
| `02:30` | - | - | - | ? | - | - | - |
| `02:65` | ? | - | - | - | - | - | - |
| `02:70` | - | - | - | ? | - | - | - |
| `02:80` | - | - | - | ? | - | - | - |
| `02:81` | ? | - | - | - | - | - | - |
| `02:A0` | ? | - | - | - | - | - | - |
| `02:D0` | - | - | - | ? | - | - | - |
| `03:60` | - | - | - | ? | - | - | - |
| `03:70` | - | - | - | ? | - | - | - |
| `03:80` | ? | - | - | ? | - | - | - |
| `03:82` | ? | - | - | - | - | - | - |
| `03:90` | - | - | - | ? | - | - | - |
| `03:97` | - | - | - | - | ? | - | - |
| `03:A0` | - | - | - | ? | - | - | - |
| `03:A1` | ? | - | - | - | - | - | - |
| `04:00` | Y | ? | - | ? | - | ? | - |
| `04:01` | - | - | - | ? | - | - | - |
| `04:05` | - | - | - | ? | - | - | - |
| `04:08` | - | - | - | ? | - | - | - |
| `04:09` | - | - | - | ? | - | - | - |
| `04:11` | - | - | - | ? | - | - | - |
| `04:18` | - | - | - | ? | - | - | - |
| `04:20` | - | - | - | ? | - | - | - |
| `04:28` | - | - | - | ? | - | - | - |
| `04:30` | Y | - | - | ? | - | - | - |
| `04:40` | - | ? | - | ? | - | - | - |
| `04:41` | - | - | - | ? | - | - | - |
| `04:51` | - | - | - | - | ? | - | - |
| `04:5A` | - | - | - | ? | - | - | - |
| `04:64` | - | - | - | ? | - | - | - |
| `05:30` | - | - | - | ? | - | - | - |
| `05:41` | - | - | - | ? | - | - | - |
| `05:70` | - | - | - | ? | - | - | - |
| `05:71` | - | - | - | ? | - | - | - |
| `05:78` | - | - | - | ? | - | - | - |
| `05:7C` | - | - | - | ? | - | - | - |
| `05:7F` | - | - | - | ? | - | - | - |
| `05:C0` | ? | - | - | - | - | - | - |
| `05:C1` | ? | - | - | - | - | - | - |
| `05:D0` | - | - | - | ? | - | - | - |
| `06:00` | ? | - | - | - | - | - | - |
| `06:17` | - | ? | - | - | - | - | - |
| `06:37` | - | - | - | - | ? | - | - |
| `06:38` | - | - | - | - | ? | - | - |
| `06:56` | ? | - | - | - | - | - | - |
| `07:04` | ? | - | - | ? | - | - | - |
| `08:00` | Y | Y | Y | Y | Y | Y | VM root - Head 000 |
| `08:01` | Y | ? | - | ? | Y | Y | - |
| `08:02` | ? | - | - | ? | - | - | - |
| `08:03` | ? | ? | - | ? | - | - | - |
| `08:04` | Y | - | - | - | ? | - | - |
| `08:08` | Y | - | - | Y | - | - | - |
| `08:09` | - | - | - | - | ? | - | - |
| `08:0B` | ? | - | - | ? | - | - | - |
| `08:0C` | ? | ? | - | ? | ? | - | - |
| `08:10` | Y | - | - | ? | - | - | - |
| `08:17` | ? | - | - | - | - | - | - |
| `08:18` | ? | ? | - | Y | Y | Y | CLOCK - TICKTOCK |
| `08:30` | Y | Y | Y | Y | - | Y | VEND - DC02 |
| `08:31` | ? | - | - | - | - | - | - |
| `08:32` | Y | ? | - | - | - | - | - |
| `08:33` | ? | - | - | - | - | - | - |
| `08:36` | ? | - | - | - | - | - | - |
| `08:37` | Y | - | - | - | - | - | - |
| `08:38` | Y | ? | - | - | - | - | - |
| `08:40` | Y | Y | Y | Y | - | Y | - |
| `08:43` | ? | - | - | - | - | - | - |
| `08:80` | Y | Y | - | Y | Y | Y | LED 01 / Drnk BTN - BTN:1:P |
| `08:81` | Y | Y | - | Y | Y | Y | LED 02 / Drnk BTN - BTN:02:P |
| `08:82` | Y | Y | - | Y | Y | Y | LED 03 / Drnk BTN - BTN:3:P |
| `08:83` | Y | Y | - | Y | Y | Y | LED 04 / Drnk BTN - BTN:04:P |
| `08:84` | Y | Y | - | Y | Y | Y | LED 05 / Drnk BTN - BTN:05:P |
| `08:85` | Y | Y | - | Y | Y | Y | LED 06 / Drnk BTN - BTN:06:P |
| `08:86` | Y | Y | - | Y | Y | Y | LED 07 / Drnk BTN - BTN:07:P |
| `08:87` | Y | Y | - | Y | Y | Y | LED 08 / Drnk BTN - BTN:08:P |
| `08:88` | Y | Y | - | Y | Y | Y | LED 09 / Drnk BTN - BTN:9:P |
| `08:89` | Y | Y | - | Y | Y | Y | LED 10 / Drnk BTN - BTN:10:R |
| `08:8A` | Y | Y | - | Y | Y | Y | - |
| `08:8B` | Y | Y | - | Y | Y | Y | - |
| `08:8C` | Y | Y | - | Y | Y | Y | - |
| `08:8D` | Y | Y | - | Y | Y | Y | - |
| `08:8E` | Y | Y | - | Y | Y | Y | - |
| `08:8F` | Y | Y | - | Y | Y | Y | - |
| `08:90` | Y | Y | - | Y | Y | Y | LED 17 |
| `08:91` | Y | Y | - | Y | Y | Y | LED 18 |
| `08:92` | Y | Y | - | Y | Y | Y | LED 19 |
| `08:93` | Y | Y | - | Y | Y | Y | LED 20 |
| `08:94` | Y | Y | - | Y | Y | Y | LED 21 |
| `08:95` | Y | Y | - | Y | Y | Y | LED 22 |
| `08:96` | Y | Y | - | Y | Y | Y | LED 23 |
| `08:97` | Y | Y | - | Y | Y | Y | LED 24 |
| `08:98` | Y | Y | - | Y | Y | Y | LED 25 / Drnk BTN - BTN:25:P |
| `08:99` | Y | Y | - | Y | Y | Y | LED 26 |
| `08:9A` | Y | Y | - | Y | Y | Y | - |
| `08:9B` | Y | Y | - | Y | Y | Y | - |
| `08:9C` | Y | Y | - | Y | Y | Y | - |
| `08:9D` | Y | Y | - | Y | Y | Y | - |
| `08:9E` | Y | - | - | - | - | Y | - |
| `08:9F` | Y | - | - | - | - | Y | - |
| `08:A0` | Y | - | - | ? | - | Y | - |
| `08:A1` | Y | - | - | - | - | Y | - |
| `08:A2` | Y | - | - | - | - | Y | - |
| `08:A3` | Y | - | - | - | ? | Y | - |
| `08:B0` | Y | - | - | ? | - | - | - |
| `08:C3` | ? | - | - | - | - | - | - |
| `08:C6` | ? | - | - | - | - | - | - |
| `08:C8` | ? | - | - | - | - | ? | - |
| `08:CA` | ? | - | - | - | - | - | - |
| `08:CC` | ? | - | - | - | - | - | - |
| `08:D2` | ? | ? | - | - | - | ? | - |
| `08:D8` | ? | - | - | - | - | - | - |
| `08:DB` | - | - | - | - | ? | - | - |
| `08:F0` | - | - | - | ? | - | - | - |
| `08:F1` | - | - | Y | - | - | - | - |
| `09:00` | Y | ? | Y | ? | ? | Y | - |
| `09:01` | Y | Y | Y | Y | Y | Y | HEAD |
| `09:02` | Y | - | - | - | - | - | - |
| `09:03` | ? | - | - | - | - | - | - |
| `09:07` | ? | - | - | - | - | - | - |
| `09:0B` | - | ? | - | - | - | - | - |
| `09:31` | - | - | - | Y | Y | Y | FujiDnKB - Flap |
| `09:32` | Y | Y | Y | - | - | - | SandenKB |
| `09:51` | - | - | Y | - | - | - | UI 10KEY - idle |
| `09:8C` | ? | - | - | - | - | - | - |
| `09:90` | ? | - | - | - | - | - | - |
| `09:95` | ? | - | - | - | - | - | - |
| `09:98` | ? | - | - | - | - | - | - |
| `09:99` | - | ? | - | - | - | - | - |
| `09:A8` | ? | - | - | - | - | - | - |
| `09:AB` | ? | - | - | - | - | - | - |
| `09:B0` | ? | - | - | - | - | - | - |
| `0A:00` | Y | - | - | ? | - | - | - |
| `0A:03` | ? | - | - | - | - | - | - |
| `0A:04` | - | - | - | ? | - | - | - |
| `0A:20` | - | - | - | ? | - | - | - |
| `0A:30` | Y | - | - | ? | - | - | - |
| `0A:44` | ? | - | - | - | - | - | - |
| `0A:4A` | ? | - | - | - | - | - | - |
| `0A:4B` | ? | - | - | - | - | - | - |
| `0A:6A` | ? | - | - | - | - | - | - |
| `0A:70` | - | - | - | ? | - | - | - |
| `0A:81` | - | - | - | ? | - | - | - |
| `0A:90` | ? | - | - | - | - | - | - |
| `0A:A2` | Y | - | - | - | - | - | - |
| `0A:A8` | ? | - | - | - | - | - | - |
| `0A:C6` | ? | - | - | - | - | - | - |
| `0A:C8` | ? | - | - | - | - | - | - |
| `0A:CB` | ? | - | - | - | - | - | - |
| `0A:D4` | ? | - | - | - | - | - | - |
| `0A:E8` | ? | - | - | - | - | - | - |
| `0A:F3` | - | - | - | ? | - | - | - |
| `0B:0B` | - | - | - | ? | - | - | - |
| `0B:1C` | - | - | - | ? | - | - | - |
| `0B:20` | - | - | - | ? | - | - | - |
| `0B:2C` | ? | ? | ? | - | - | - | - |
| `0B:30` | ? | - | - | - | - | - | - |
| `0B:3A` | - | - | - | ? | - | - | - |
| `0B:40` | ? | - | - | - | - | - | - |
| `0B:6B` | - | - | - | ? | - | - | - |
| `0B:80` | - | - | - | - | - | Y | - |
| `0B:81` | - | - | - | - | - | Y | - |
| `0B:82` | ? | - | - | - | - | Y | - |
| `0B:83` | - | - | - | ? | - | Y | - |
| `0B:84` | - | - | - | - | - | Y | - |
| `0B:85` | - | - | - | - | - | Y | - |
| `0B:86` | - | - | - | - | - | Y | - |
| `0B:87` | - | - | - | - | - | Y | - |
| `0B:88` | - | - | - | - | - | Y | - |
| `0B:89` | - | - | - | - | - | Y | - |
| `0B:8A` | - | - | - | - | - | Y | - |
| `0B:8B` | - | - | - | - | - | Y | - |
| `0B:8C` | - | - | - | - | - | Y | - |
| `0B:8D` | - | - | - | - | - | Y | - |
| `0B:8E` | - | - | - | - | - | Y | - |
| `0B:8F` | - | - | - | - | - | Y | - |
| `0B:90` | - | - | - | ? | - | Y | - |
| `0B:91` | - | - | - | - | - | Y | - |
| `0B:92` | - | - | - | - | - | Y | - |
| `0B:93` | - | - | - | - | - | Y | - |
| `0B:94` | - | - | - | - | - | Y | - |
| `0B:95` | - | - | - | - | - | Y | - |
| `0B:96` | - | - | - | - | - | Y | - |
| `0B:97` | - | - | - | - | - | Y | - |
| `0B:98` | - | - | - | - | - | Y | - |
| `0B:99` | - | - | - | - | - | Y | - |
| `0B:9A` | - | - | - | - | - | Y | - |
| `0B:9B` | - | - | - | - | - | Y | - |
| `0B:9C` | - | - | - | - | - | Y | - |
| `0B:9D` | - | - | - | - | - | Y | - |
| `0B:A0` | - | - | - | ? | - | - | - |
| `0B:A2` | - | - | - | - | - | Y | - |
| `0B:AA` | - | - | - | ? | - | - | - |
| `0B:B0` | - | - | - | ? | - | - | - |
| `0B:D3` | - | - | - | ? | - | - | - |
| `0B:FA` | - | - | - | ? | - | - | - |
| `0C:00` | Y | ? | - | ? | ? | Y | - |
| `0C:01` | - | - | - | ? | - | - | - |
| `0C:02` | ? | - | - | - | - | - | - |
| `0C:09` | - | - | - | ? | - | - | - |
| `0C:0B` | - | - | - | ? | - | - | - |
| `0C:0C` | - | - | - | ? | - | - | - |
| `0C:18` | - | ? | - | ? | - | - | - |
| `0C:28` | ? | - | - | ? | - | - | - |
| `0C:2D` | - | - | - | ? | - | - | - |
| `0C:30` | Y | - | - | ? | - | - | - |
| `0C:40` | - | ? | - | ? | ? | - | - |
| `0C:41` | - | - | - | ? | - | - | - |
| `0C:42` | - | - | - | - | ? | - | - |
| `0C:45` | - | ? | - | - | - | - | - |
| `0C:46` | - | - | - | ? | - | - | - |
| `0C:47` | - | - | - | - | ? | - | - |
| `0C:48` | ? | ? | - | ? | - | - | - |
| `0C:4B` | - | - | - | ? | - | - | - |
| `0C:4D` | - | - | - | - | ? | - | - |
| `0C:5A` | - | - | - | ? | - | - | - |
| `0C:65` | - | - | - | ? | - | - | - |
| `0C:69` | - | ? | - | - | - | - | - |
| `0C:70` | - | - | - | ? | - | - | - |
| `0C:71` | - | - | - | ? | - | - | - |
| `0C:72` | - | - | - | ? | - | - | - |
| `0C:80` | - | ? | - | - | - | ? | - |
| `0C:90` | - | ? | - | - | - | - | - |
| `0C:98` | - | - | - | - | ? | - | - |
| `0C:99` | - | ? | - | - | - | - | - |
| `0C:A3` | - | - | - | ? | - | - | - |
| `0C:C3` | - | - | - | ? | - | - | - |
| `0D:00` | - | - | - | ? | - | - | - |
| `0D:01` | Y | - | - | - | Y | - | - |
| `0D:03` | - | - | - | ? | - | - | - |
| `0D:10` | - | - | - | ? | - | - | - |
| `0D:18` | - | - | - | ? | - | - | - |
| `0D:1C` | - | - | - | - | - | ? | - |
| `0D:2C` | - | ? | - | - | - | - | - |
| `0D:2E` | - | - | - | ? | - | - | - |
| `0D:41` | - | - | - | ? | - | - | - |
| `0D:61` | - | - | - | ? | - | - | - |
| `0D:67` | - | - | - | ? | - | - | - |
| `0D:73` | - | - | - | ? | - | - | - |
| `0D:76` | - | - | - | ? | - | - | - |
| `0D:80` | - | - | - | ? | - | - | - |
| `0D:A2` | - | - | - | ? | - | - | - |
| `0D:AB` | - | - | - | ? | - | - | - |
| `0D:BA` | - | - | - | ? | - | - | - |
| `0D:BC` | - | - | - | ? | - | - | - |
| `0D:D0` | - | - | - | ? | - | - | - |
| `0D:D1` | - | - | - | ? | - | - | - |
| `0D:D3` | - | - | - | ? | - | - | - |
| `0D:E1` | - | - | - | ? | - | - | - |
| `0E:00` | ? | - | - | - | - | - | - |
| `0E:04` | ? | - | - | - | - | - | - |
| `0E:18` | - | - | - | ? | - | - | - |
| `0E:22` | ? | - | - | - | - | - | - |
| `0E:80` | - | - | - | Y | Y | Y | - |
| `0E:81` | - | - | - | ? | - | Y | - |
| `0E:82` | - | - | - | ? | - | Y | - |
| `0E:83` | - | - | - | - | - | Y | - |
| `0E:84` | - | - | - | - | - | Y | - |
| `0E:85` | - | - | - | - | - | Y | - |
| `0E:86` | - | - | - | - | - | Y | - |
| `0E:87` | - | - | - | - | - | Y | - |
| `0E:88` | - | - | - | - | - | Y | - |
| `0E:89` | - | - | - | - | - | Y | - |
| `0E:8A` | - | - | - | - | - | Y | - |
| `0E:8B` | - | - | - | - | - | Y | - |
| `0E:8C` | - | - | - | - | - | Y | - |
| `0E:8D` | - | - | - | - | - | Y | - |
| `0E:8E` | - | - | - | - | - | Y | - |
| `0E:8F` | - | - | - | - | - | Y | - |
| `0E:90` | - | - | - | ? | - | Y | - |
| `0E:91` | - | - | - | - | - | Y | - |
| `0E:92` | - | - | - | - | - | Y | - |
| `0E:93` | - | - | - | - | - | Y | - |
| `0E:94` | - | - | - | - | - | Y | - |
| `0E:95` | - | - | - | - | - | Y | - |
| `0E:96` | - | - | - | - | - | Y | - |
| `0E:97` | - | - | - | - | - | Y | - |
| `0E:98` | - | - | - | - | - | Y | - |
| `0E:99` | - | - | - | - | - | Y | - |
| `0E:9A` | - | - | - | - | - | Y | - |
| `0E:9B` | - | - | - | - | - | Y | - |
| `0E:9C` | - | - | - | - | - | Y | - |
| `0E:9D` | - | - | - | - | - | Y | - |
| `0E:9E` | - | - | - | - | - | Y | - |
| `0E:9F` | - | - | - | - | - | Y | - |
| `0E:A0` | - | - | - | - | - | Y | - |
| `0E:A1` | - | - | - | - | - | Y | - |
| `0E:A2` | - | - | - | - | - | Y | - |
| `0E:A3` | - | - | - | - | - | Y | - |
| `0E:C0` | - | - | - | Y | Y | Y | - |
| `0E:C2` | - | - | - | ? | - | - | - |
| `0E:D0` | - | - | - | Y | Y | Y | - |
| `0E:D1` | - | - | - | Y | Y | Y | - |
| `0E:F0` | - | - | - | - | - | Y | - |
| `0F:40` | - | - | - | ? | - | - | - |
| `0F:60` | - | - | - | ? | - | - | - |
| `0F:F3` | - | - | - | ? | - | - | - |

## Ebina Food

### `08:F1`: strongest strict candidate

`08:F1` appears in all 20 Food text captures as both source and destination, with 4,013 normal-looking address occurrences. It appears in **no formatted frame line of any status** in the other five folders. The [Food door-switch capture](../Ebina%20Food/%234%20door%20switch%20raw%20logs.txt) contains repeated examples:

```text
08:00 - 08:F1  0E 06  03 2D 01 00 00 00
08:F1 - 08:00  0E 04  83 2D 01 03
```

This is a strong discriminator **within this dataset**, not proof that the address is globally unique or immutable.

### `09:51`: strong normal-frame-only candidate, but not strictly exclusive

Food has 12,581 normal-looking occurrences across all 20 captures, in both directions; see the [Food boot capture](../Ebina%20Food/%234%205%20minute%20boot%20log%20%28food%29.txt). No normal-looking `09:51` frame was found in the other five folders. However, the literal address also appears in a `--L` line in [Cheerio](../Cheerio%20Sanden/00%20power%20up.txt) and a `--L` line in [Red](../Ebina%20Red%20Coke/VCCS%20remaining%20buttons.txt). Those lines are not reliable evidence of an actual working device, but they prevent the stronger claim that the address never appears elsewhere.

`09:55` appears once in the same [Food boot capture](../Ebina%20Food/%234%205%20minute%20boot%20log%20%28food%29.txt), between repeated `09:51` messages; it may be a decoding or capture error, not a confirmed separate device.

## Shinjuku office

The strictly exclusive `0B` destination addresses are `0B:80`–`0B:81`, `0B:84`–`0B:8F`, and `0B:91`–`0B:9D`. Each occurs hundreds of times across many files; examples are in [120 yen buy](../Shinjuku%20office/120%20yen%20buy.txt) and [100 yen in then reject](../Shinjuku%20office/100%20yen%20in%20then%20reject.txt).

The strictly exclusive `0E` destination addresses are `0E:83`–`0E:8F` and `0E:91`–`0E:A3`. They occur in multiple white-machine captures and price-related records; for example, see [white machine on keyboard cable](../Shinjuku%20office/white%20machine%202%20minutes%20on%20keyboard%20cable.txt) and [price change requests](../Shinjuku%20office/price%20change%20requests.txt). Their function and physical-device identity are not established by address alone.

The missing addresses `0B:82`, `0B:83`, `0B:90`, `0E:81`, `0E:82`, and `0E:90` also have normal-looking frames in Shinjuku and **only questionable `--L` occurrences** in another folder. They are therefore normal-frame-only candidates, not strictly exclusive under the stated rule. The three other strict addresses `09:35`, `0B:A2`, and `0E:F0` each appear once and may be errors.

## Cheerio and Ebina White: rare strict sightings

- Cheerio `08:37` and `0A:A2`: one normal-looking frame each in [PRICE UP CANCEL](../Cheerio%20Sanden/bnt%20PRICE%20UP%20CANCEL.txt).
- Cheerio `09:02`: two normal-looking frames in two files, including [ALTERNATING SALES](../Cheerio%20Sanden/btn%20ALTERNATING%20SALES.txt); `09:22`: one in [WRITE](../Cheerio%20Sanden/btn%20WRITE.txt). These resemble `09:32` keyboard traffic but are not proven to be valid addresses.
- White `08:1A`: one normal-looking frame in the [White boot capture](../Ebina%20White%20Coke/%232%205%20minute%20boot%20log.txt), with a payload resembling the recurring `08:18` clock traffic.

These are literal strict matches, not established machine identifiers. Repeated, independently captured traffic is needed to distinguish real devices from corruption.

Cheerio also has normal-frame-only candidates `00:30`, `01:01`, `02:00`, `04:00`, `04:30`, `08:04`, `08:10`, `08:32`, `08:38`, `08:B0`, `0A:00`, `0A:30`, and `0C:30`; each also appears in at least one questionable frame in another folder. Some Cheerio normal-looking messages closely resemble traffic to or from the common `08:30` address, so even repeated sightings should not be assumed to represent distinct hardware.

## Useful non-unique addresses

- `09:32` has normal-looking frames in Cheerio, Blue, and Food.
- `08:30` has normal-looking frames in Cheerio, Blue, Food, Red, and Shinjuku; none were found in White.
- `0E:C0` has normal-looking frames in Red, White, and Shinjuku.
- `08:80` has normal-looking frames in Cheerio, Blue, Red, White, and Shinjuku; none were found in Food.

## Appendix: strictly exclusive addresses seen only in questionable lines

These are **not recommended identifiers**. They appear in one folder only, but that folder has no matching normal-looking frame under the filter above. Most are associated with `--L`, incomplete data, zero-length frames, or other controls. Values are listed to make the literal search results complete rather than treating damaged data as confirmed devices.

**Note on Ebina Red Coke cleanup:** 45 addresses were removed from the Ebina Red Coke list as they appeared only once, exclusively marked with `--L` error indicators, and are therefore unreliable: `00:0A 00:1A 00:2C 00:8A 00:8C 00:8F 00:98 00:9B 00:9C 00:B2 01:BC 01:C1 01:D0 01:F1 02:0A 02:0B 02:89 02:B2 03:6B 03:AB 04:66 04:67 04:7C 04:82 04:C1 04:D0 05:5A 05:66 05:6D 05:89 05:AE 05:BA 05:E0 06:E8 08:2D 08:6A 08:BB 08:EB 09:33 09:7F 09:86 09:89 09:BF 09:E0 09:FE`.

### Cheerio Sanden

```text
00:04 00:08 00:0E 00:1C 00:1D 00:23 00:2E 00:3A 00:57 00:5C 00:60 00:64 00:70 00:74 00:84 00:B8 00:BA 00:C0 00:C2 00:E5
01:83 01:C0 01:D1 02:65 02:81 02:A0 02:E0 02:E1 02:E7 03:26 03:82 03:A1 04:A6 05:C0 05:C1 06:00 06:56 07:05
08:06 08:17 08:23 08:31 08:33 08:36 08:43 08:46 08:48 08:4C 08:54 08:61 08:64 08:66 08:68 08:C3 08:C6 08:CA 08:CC 08:D8
09:03 09:07 09:27 09:28 09:2C 09:4B 09:50 09:58 09:59 09:88 09:8C 09:90 09:95 09:98 09:A8 09:AB 09:B0
0A:03 0A:44 0A:4A 0A:4B 0A:6A 0A:90 0A:A8 0A:C6 0A:C8 0A:CB 0A:D4 0A:E8 0B:30 0B:40 0C:02 0E:00 0E:04 0E:22
```

### Ebina Blue

```text
00:1B 02:0C 03:0C 06:17 09:0B 09:18 09:21 09:39 09:99 0C:45 0C:69 0C:90 0C:99 0D:2C
```

### Ebina Food

None.

### Ebina Red Coke

```text
00:03 00:0F 00:10 00:11 00:12 00:15 00:16 00:22 00:24 00:28 00:36 00:41 00:48 00:50 00:61 00:62 00:69 00:76 00:80 00:82 00:83 00:85 00:86 00:87 00:88 00:89 00:8D 00:90 00:92 00:93 00:94 00:95 00:96 00:97 00:9A 00:F0
01:00 01:03 01:10 01:20 01:21 01:31 01:63 01:64 01:68 01:69 01:74 01:89
02:04 02:08 02:09 02:20 02:30 02:70 02:80 02:D0 02:E8
03:02 03:10 03:18 03:30 03:48 03:50 03:60 03:70 03:90 03:A0
04:01 04:05 04:08 04:09 04:11 04:18 04:20 04:28 04:41 04:5A 04:64 04:70 04:81 04:94 04:98
05:00 05:30 05:41 05:60 05:70 05:71 05:78 05:7C 05:7F 05:86 05:A7 05:BC
06:18 06:20 06:30 06:C0 07:00 07:10 07:40
08:05 08:41 08:44 08:50 08:60 08:73 08:F0
09:08 09:09 09:41 09:64 09:65 09:70 09:73 09:75 09:A2
0A:04 0A:20 0A:70 0A:81 0A:F3 0B:0B 0B:1C 0B:20 0B:3A 0B:6B 0B:A0 0B:AA 0B:B0 0B:D3 0B:FA
0C:01 0C:09 0C:0B 0C:0C 0C:2D 0C:41 0C:46 0C:4B 0C:5A 0C:65 0C:70 0C:71 0C:72 0C:A3 0C:C3
0D:00 0D:03 0D:10 0D:18 0D:2E 0D:41 0D:61 0D:67 0D:73 0D:76 0D:80 0D:A2 0D:AB 0D:BA 0D:BC 0D:D0 0D:D1 0D:D3 0D:E1 0E:18 0E:C2 0F:40 0F:60 0F:F3
```

### Ebina White Coke

```text
00:37 00:44 03:1B 03:97 04:51 06:37 06:38 08:09 08:53 08:DB 09:0D 09:5B 0C:42 0C:47 0C:4D 0C:98
```

### Shinjuku office

```text
01:BA 0D:1C
```









