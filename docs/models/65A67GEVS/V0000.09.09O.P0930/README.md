# 65A67GEVS / V0000.09.09O.P0930 — command-55 superwatch root confirmed (MTK9618, EU_A/DEU)

**Status:** Root confirmed on 2026-11-28 on the owner's unit through the same
superwatch **command 55 `RunIpkRestoreCommand`** unquoted-injection subclass
documented for [65E86GEVS](../../65E86GEVS/V0000.09.09O.P0930/README.md) on this
exact firmware pin. The proof was deliberately **non-persistent**: a crafted
pkg-name was evaluated by root `/bin/sh` and wrote the executing shell's own
`/proc/self/status` (`Uid: 0 0 0 0`) to `/tmp`; the probe read it back and
deleted it. No shell service, boot hook, `re_sshd` or dropbear was installed.
Fingerprint, phoenix bus, file bridge and the uid-314 / group-616 superwatch
socket were verified read-only. Pairing, launcher and native Home were **not**
exercised. A volatile ad/telemetry debloat was applied and is cleared by reboot.

> **Applies to `65A67GEVS` (`Hisense_GetModelName` `65A67GEVS_0002`; serial
> type `65A67GE`; `/APPS/ModelInfo.ini` `Name = 65A67GE`; SoC MTK9618 =
> mt5879, aarch64 kernel with 32-bit ARM userland; VIDAA `U09.09`); region
> `EU_A`, country `DEU`, firmware `V0000.09.09O.P0930`,
> `transport_protocol=3290` (`#CAP#` blob on `:18400/MediaServer/rendererdevicedesc.xml`;
> `:3366/dd.xml` is a stub).** Same pin as 65E86GEVS (command 55) and 75U7KQ
> (install ids 53/54); this unit matches the command-55 subclass. The
> 2025-09-15 build date is inferred from the sibling branch suffix
> `all-MTK9618_VIDAA_U909_EUAU_Hotfix_MP_20250915`, not read from this unit.

> **Contributed by [@FloGerber](https://github.com/FloGerber) (own device, live-verified
> 2026-11-28).** Payloads and unit identifiers are withheld (see below).

## What the chain rests on

The same four properties the [65E86GEVS guide](../../65E86GEVS/V0000.09.09O.P0930/README.md)
records on this pin, each re-verified on this unit:

1. **Page-to-bus access.** Any page the TV browser renders can POST to the
   phoenix service bus on `localhost:9009` (CORS `*`), and an **empty
   `identifier`** bypasses `checkRequestPermission`. Verified here with
   `hiutils.getOSVersion` / `getDebugPort` / `deviceCode` and
   `system/pkgmgr.getInstalledPkgs` (all `ret:true`).
2. **Group-616 socket reachable by the service user.** `/var/run/superwatch_socket`
   is `root:superwatch` mode `0660` (gid **616**), and `phoenix` runs as
   **uid 314** with group 616 in its supplementary set. Verified from the
   probe's `process.getgroups()`.
3. **Command 55 composes a shell command unquoted.** Frame =
   `uint32le length` + `"<sessionId>:<commandId>:<args>"`; command **55
   `RunIpkRestoreCommand`** inserts the caller-supplied pkg name into a
   `system()`/`popen()` line with no quoting, so a `$( ... )` is evaluated by
   root `/bin/sh`.
4. **A write primitive to get the crafted arg on the wire.** `basic/fetcher`
   `fetchFile` staged modules into `tv.vidaa.jsservice.basic/CHA/functions/fetch/`
   as uid 314 (`ret:true "download finished"`), and `HiUtils_createRequest`
   `fileRead` traversed `../` out of the mode base. (`fileWrite` was not
   separately exercised; the fetcher write is the primitive used.)

Same superwatch *family* as [55E7QTUK](../../55E7QTUK/V0000.09.09D.P1001/README.md),
[50U7DSE](../../50U7DSE/V0000.09.62N.Q0923/README.md) and
[75U7KQ](../../75U7KQ/V0000.09.09O.P0930/README.md), but the **restore command id
and an injection** root cause (not the postinst-as-root policy).

## What was measured

| Claim | Evidence | Source |
| --- | --- | --- |
| Fingerprint: model / serial type / firmware / OS / SoC / region | **verified** | `Hisense_Get*` from a LAN page; `/APPS/ModelInfo.ini`; `critical.ini` | this guide |
| `transport_protocol=3290`, SSDP `region=0`, `modelName 65A67GE` | **verified** | `:18400/MediaServer/rendererdevicedesc.xml` `#CAP#` blob; `:3366/dd.xml` stub | this guide |
| Empty-identifier bus bypass + package manager read | **verified** | `hiutils.getOSVersion/getDebugPort/deviceCode`, `system/pkgmgr.getInstalledPkgs` → `ret:true` | this guide |
| File bridge `fileRead` + `../` traversal | **verified** | read `../hidata/critical/config/critical.ini`, `../APPS/ModelInfo.ini`, `../APPS/websdk/Appinfo.json`, `../APPS/domain/domain_list.json` | this guide |
| Fetcher write as uid 314 | **verified** | `basic/fetcher fetchFile` → `ret:true "download finished"` into `jsservice.basic/CHA/functions/fetch/` | this guide |
| Superwatch UDS reachable by uid 314 / group 616 | **verified** | `socketStat` `660 uid=0 gid=616`; probe groups include 616; command 85 replied `901:604` | this guide |
| Command-55 unquoted injection runs as root | **verified** | one benign `$(cat /proc/self/status > /tmp/...)` frame → proof file `Uid: 0 0 0 0` | this guide |
| Boot persistence | **not installed** | proof-only; no dropbear / boot hook / `re_sshd` created | this guide |
| Pairing / launcher lane / native Home | **untested** | not exercised on this unit | — |

## What this guide includes and leaves out

| Included | Left out |
| --- | --- |
| fingerprint + firmware constants | working payloads (the exact injection frame, any boot hook) |
| the chain at architecture level | the exact command sequence |
| measured evidence + teardown | key material, tokens, certificates |
| the command-55 subclass confirmation on a third model of this pin | unit identifiers (MAC, UDN, serial, device id) and vendor binaries |

The line falls where alvidaa's always does: what a build *does* is public, what
executes it on one unit is not ([DISCLOSURE.md](../../../DISCLOSURE.md)).

## Teardown

Nothing persistent was created, so a **reboot is a full teardown**:

- the command-55 proof wrote only `/tmp` (tmpfs); the probe read and deleted it;
- the staged FaaS module self-deleted; the fetcher capability is stock;
- the optional debloat added `iptables OUTPUT` REJECTs and `/tmp/hosts` pins —
  both volatile, gone after reboot.

**Residual:** the *vendor* defect is unchanged — `superwatch_server` still
composes shell commands unquoted and the socket is still group 616.

## Open items

- Command ids **53/54** (install/uninstall) and **85** were not exercised for a
  persistent chain on this unit; only the read-only 85 and the command-55
  injection were used.
- Pairing (transport `3290`, modern profile), the launcher and a native Home
  were not exercised here.
- The live `tv.vidaa.app.operationui` stock bundle for this exact model was not
  hashed, so no lane-3 model profile exists for `65A67GEVS` yet.
- Build date not read from this unit (inferred from a sibling).

## Cross-reference

- Same pin, command-55 subclass: [65E86GEVS / V0000.09.09O.P0930](../../65E86GEVS/V0000.09.09O.P0930/README.md)
- Same pin, install-id subclass: [75U7KQ / V0000.09.09O.P0930](../../75U7KQ/V0000.09.09O.P0930/README.md)
- Same superwatch family: [55E7QTUK / 09.09D.P1001](../../55E7QTUK/V0000.09.09D.P1001/README.md),
  [50U7DSE / 09.62N](../../50U7DSE/V0000.09.62N.Q0923/README.md)
- Method catalogue: [EXPLOITS.md](../../../research/EXPLOITS.md)
- Publication policy: [DISCLOSURE.md](../../../DISCLOSURE.md)
