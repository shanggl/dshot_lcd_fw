# dshot-lcd test skill (embedded in firmware; `@skill` returns this file)

4-in-1 DShot/PWM ESC tester with LCD dashboard. Driverless USB serial; works with
Betaflight 4.5 Configurator (Motors tab drives real ESCs).
This manual is ASCII-only on purpose: `@skill` prints it raw on a serial line and host
terminals are often GBK/CP1252, which mangles UTF-8 Chinese.

## Connect
- Open the CDC port (baud rate is ignored), send `@info\r`; one JSON line back = this firmware.
- One command per line, `\r` or `\n` terminated; every command answers exactly one JSON line.
  `@skill` is the exception: raw text first, then a final `@END <sha16> <len>` sentinel.
- The same port also carries CLI (`#`) and MSP (`$M<`): `@` only counts at line start, never mix prefixes on one line.
- One round trip is ~20 ms; drive regressions serially, one reply per command.

## Commands
| command | effect | rejects |
|---|---|---|
| `@info` | command table + JSON field docs + reject-code meaning | `BUSY_ARMED` |
| `@skill` | this file verbatim + `@END` sentinel | `BUSY_ARMED` |
| `@status` | full state JSON (same information as the screen) | - |
| `@arm on` | unlock (same as one button click, pot must be <=3%) | `LOCKED` `BUSY_4WAY` `BAD_ARG` |
| `@arm off` / `@estop` | estop: zero + cut output + hand control back | - |
| `@thr <0-100>` | host throttle, replaces the pot value | `NO_ARM` `RANGE` `BUSY_BF` `BUSY_4WAY` |
| `@mask all\|1..4` | output channels | `BUSY_ARMED` `BUSY_4WAY` |
| `@spd d600\|d300\|pwm` | protocol (re-runs the 360 ms sync) | `BAD_ARG` `BUSY_4WAY` |
| `@poles 12\|14\|16\|20` | pole count (telemetry RPM math) | `BAD_ARG` |
| `@key click\|dbl\|hold\|rev` | inject a gesture (same as the real button) | `BAD_ARG` |
| `@stream on\|off` | 10 Hz telemetry stream `{"t":"tel",...}` | `BAD_ARG` |
| `@evt <name>` | inject a feedback event (names in `@info`) | `BAD_ARG` |
| `@beep on\|off` | buzzer master switch (kept in flash) | `BAD_ARG` |
| `@led <layer>` | force a LED-strip layer, `auto` hands it back (names in `@info`) | `BAD_ARG` |
| `@bright <0-100>` | LED brightness cap (kept in flash) | `BAD_ARG` `RANGE` |
| `@passthru blheli <1-4>\|off` | enter/leave BLHeli pass-through (19200 single-wire); **no `@` line is read while passed through**, auto-exits after 5 s idle | `BAD_ARG` `BUSY_4WAY` |
| `@boot` | reset into Boot ROM (USB bootloader) so a web flasher can take over; the device is gone ~40 ms after the reply, power-cycle to come back | `BUSY_ARMED` `BUSY_BF` `BUSY_4WAY` |

`@status` key fields: `mode` LOCAL/4WAY/BF/TEST, `arb` LOCAL/BF/HOST/PASS (throttle owner),
`armed`, `badge` RDY/ZERO/ARM/4WAY, `pot_pct`, `thr_pct`, `mask`, `spd`, `poles`, `rev_mask`,
`rpm[4]` (**stays -1 while no ESC answers**), `err[4]` (packet loss %), `temp_c`, `volt_cv`,
`cnt_*` counters, `evt_last`/`evt_cnt`, `beep_en`, `led_*`, `relock_s` (seconds left before
re-arm is allowed after an estop), `flash_fault` (1 = config write-verify failed, persistence dead).

## Safety (read first)
- The only path to a turning motor: `@arm on` succeeded + `@thr > 0`. `@arm off` zeroes at once and hands control back.
- Heartbeat watchdog: while the host owns throttle, no `@` command for **2 s** (10 s with `@stream` on) -> zero + cut + hand back. Poll `@status` to keep long tests alive.
- While 4-Way/pass-through owns the device (`mode=4WAY`) every control command answers `BUSY_4WAY`; the host owns the ESCs.
- While Betaflight sliders own throttle (`arb=BF`) `@thr` is rejected (`BUSY_BF`): have BF return the sliders to 1000 first.
- Re-arm is blocked for **3 s** after an estop: `@arm on` answers `RELOCK`, poll `@status.relock_s == 0`.
- Always finish with `@thr 0` -> `@arm off` -> `@stream off`. On any anomaly send `@estop` first.

## Standard regression
1. `@status` -> assert `ok=1`, `mode=LOCAL`, `armed=0`, `badge` in RDY/ZERO.
2. `@mask 1`, `@spd d600`, `@poles 14` (as needed).
3. `@arm on` -> `@stream on` -> `@thr 20`, wait 300 ms, read `@status` or a tel line.
4. Assert: with an ESC `rpm[0] > 0`; without one `rpm[0] == -1` and `err[0]` grows over time (no answer).
5. `@thr 0` -> RPM falls within 300 ms; `@arm off` -> `armed=0`, `arb=LOCAL`.
6. Gestures: `@key click` = arm/estop, `@key dbl` = adjust focused item, `@key hold` = focus right, `@key rev` = single-channel reverse charge-up.
7. Feedback: `@evt estop` -> `evt_last=estop`, `evt_cnt` increments; `@beep off` -> `beep_en=0`; `@led rdy` -> `led_layer=rdy`, `@led auto` hands back. Seeing/hearing them needs real hardware.

## Troubleshooting
| symptom | action |
|---|---|
| no `@info` reply | not this firmware, or it is in pass-through (press the device button to leave) |
| `LOCKED` | pot above 3%; turn it down by hand (no software bypass) |
| `RELOCK` | 3 s estop lockout, wait for `relock_s == 0` |
| `BUSY_BF` | BF sliders not at 1000, or within 500 ms of unplugging USB |
| `cnt_crc_err` grows | host sent a bad MSP v1 CRC or 4-Way CRC16 (device dropped the frame) |
| `cnt_usb_ovf` grows | host writes too fast, 512B RX ring overflowed; slow down |
| `@skill` without `@END` | transfer truncated, retry and compare sha16 |
