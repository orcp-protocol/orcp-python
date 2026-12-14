# orcp-python — Changelog

---

## 0.3.1 — 2026-12-14

### Fixed: integer fields rendered in decimal form read as absent

ORCP v1.2 §2.3 permits a controller to render **any** numeric field in either
integer or decimal form, whatever type the field is declared with, and requires
hosts to accept both. `_int_field` used a bare `int()`, which raises on
`18421.000000`, and the `None` that followed was indistinguishable from the
field being absent.

```
! STREAM … el=18421.000000 er=18447.000000
  0.3.0 -> el=None  er=None      # "this platform has no encoders"
  0.3.1 -> el=18421 er=18447
```

⚠️ **The damaging case is `hold=0.000000`.** For `hold=`, `0` means "has the
feature, not holding" and absent means "no such feature" — a distinction this
library documents and tests. Reading the decimal form as `None` turned a
controller's choice of number format into a missing capability.

This was reachable, not theoretical: MC1 formats every `GET` response as
`%d.%06d`, which is precisely the behaviour §2.3 was written to bless. A real
fraction is still rejected — accepting the decimal form must not become
accepting any float.

Found while building the `orcp-cpp` parser, whose `parse_int` had to handle the
same clause; the two implementations now agree on every form.

---

## 0.3.0 — 2026-12-14

### Added

* **`caps()`** — the command names a controller advertises, as a list.

  ```python
  if "WHEEL" in robot.caps():
      robot.wheel(2.0, 2.0)
  ```

  ⚠️ **Presence and absence are not equally trustworthy.** ORCP v1.2 requires an
  implementation to list every *standard* command it supports, so a standard
  name's absence does mean unsupported. A *vendor* command may be supported and
  left unadvertised, so absence proves nothing about those.

  ⚠️ **`CAPS` is optional at every conformance level**, so `CommandError` with
  `BAD_CMD` is a normal answer and not a fault. Fall back to `info().level`.

* **`StreamData.el` / `StreamData.er`** — cumulative encoder counts per side,
  promoted from raw strings in `.extra` to typed `Optional[int]` fields, exactly
  as `coast`/`hold` were.

  ⚠️ **They default to `None`, not `0`.** A controller with
  `kin.counts_per_rev=0` MUST NOT emit them, and `0` is a real count — so
  `if data.el:` is a bug where `if data.el is not None:` is meant.

  ⚠️ **The values are signed and the origin is arbitrary.** Use differences
  between successive readings; never the absolute value. The counter may wrap at
  an implementation-defined width (MC1 wraps at int32), and counts are
  discontinuous across an `ENCODER_STALL`.

### Fixed

* **`set()` no longer sends a decimal point into an integer-typed parameter.**
  Values were formatted with a bare `str()`, so a float argument produced
  `SET kin.counts_per_rev=1996.0`.

  ⚠️ **This was a functional bug, not a cosmetic one.** `get()` returns
  `float`, so the natural round trip — reading a value and writing it back —
  produced exactly that form, and the **reference simulator rejects it**:

  ```
  SET kin.counts_per_rev=1996.0   ->  ERR code=BAD_ARG "value must be numeric"
  ```

  It went unnoticed because MC1 parses every configuration value with
  `strtof()` and accepts it. ORCP v1.2 §2.2 now states the wire form, and an
  integral value goes out in integer form; a fractional one is unchanged.
  Non-finite values raise `ValueError` rather than putting `nan` on the wire.


* **The mc1 integration test now actually runs.** `tests/test_integration_sim.py`
  drives the real simulator over a PTY and pins the firmware version as a
  tripwire for profile drift — but it **skips when orcp-sim is not installed**,
  which was the default, because orcp-sim was not in the `dev` extras. It
  skipped silently through firmware 1.18, 1.19 and 1.20, by which point the
  simulator profile was three releases stale and its battery divider ratio was
  wrong by 27 %. orcp-sim is now a `dev` dependency (a test dependency only — it
  has no runtime dependencies of its own, so nothing is added to the install
  graph), and the pins are re-synced to 1.20.0 / bootloader 1.5.2.

---

## 0.2.0 — 2026-08-27

### Added

* **Stop modes and position hold.** How the robot decelerates and what it does
  afterwards are independent, so they are separate arguments:

  ```python
  robot.stop()                     # brake
  robot.stop("COAST")              # coast to rest
  robot.stop(hold=True)            # brake, then hold position
  robot.stop("COAST", hold=True)   # coast, then hold
  robot.hold()                     # shorthand
  ```

  ⚠️ **`stop()` never raises, but `stop(hold=True)` does.** A plain stop is what
  you call in a `finally:` and must not fail there. A hold can legitimately be
  *refused*, and swallowing that would leave you believing the robot is holding
  position when nothing is holding it.

* **`HoldRefused`**, raised when a controller declines a hold. It arrives two
  ways and both raise it, so you need one `except` clause: a controller that
  *has* the feature but cannot honour it now answers `OK STOP … hold=refused`
  (§STOP requires STOP to be accepted regardless of safety state), while one that
  does *not* have it rejects `hold=1` outright (§4 requires unknown parameters to
  be rejected). `.reason` preserves the difference — `UNSUPPORTED` never comes
  true, `NOT_ENABLED` might.

  ⚠️ It also catches **firmware predating the feature**, which ignores `hold=1`,
  brakes, and answers a perfectly ordinary `OK STOP mode=BRAKE` — no error,
  nothing detectable, and the caller told it is holding when it is merely braked.

* **Typed `coast` and `hold` on `StatusResponse`**, plus `is_holding` /
  `hold_broken`. ⚠️ Both are `Optional`: `hold is None` means the controller has
  no hold feature, `hold == 0` means it has one and is not holding. **Code that
  reads a missing field as "not holding" reads a controller that CANNOT hold as
  one that simply isn't.**

* **Gamepad support for `orcp-drive`** — optional extra (`pip install
  "orcp[gamepad]"`), `--gamepad` flag. Verified against a DualSense driving a
  real robot. Left stick throttles, right stick steers; ✕ stop, ○ coast, □ hold,
  △ re-enable, L1/R1 speed, Options preset.
  ⚠️ A wireless pad is a link that can drop — and **a DualSense sleeps on its own
  after a few minutes idle**. Losing it is handled twice: the loop stops the
  robot on disconnect, and teleop arms the controller's own stale-command
  watchdog for the session (restored on exit).

* `dropped_lines` — count of received lines that were neither a push nor an
  `OK`/`ERR` response.

### Fixed — three link-layer bugs, all found on real hardware

⚠️ None could be caught by the unit suite, because `MockTransport` returned whole
lines on demand. All three get worse with latency, so **worst over WiFi, on a
real robot, under streaming load.**

* **`SerialTransport` used `serial.readline()`**, which returns whatever bytes it
  has when its timeout expires — *including a partial line*. Under streaming a
  telemetry push got split and the tail, not starting with `!`, was taken for a
  command response: `ORCPError: Unexpected response: 'ttery=94% t=15764 …'` —
  the end of `! STREAM … battery=94% …`, split inside the word. Now buffers and
  emits only complete lines.
* **A response arriving before a command was sent was handed to that command.**
  Two sources: a WiFi bridge keeps its link open across host connections, so a
  new client is handed the tail of the last session; and **a command that times
  out and answers late left its reply in the queue** — so *one* slow round-trip
  desynchronised the link permanently, every command thereafter receiving the
  previous one's answer.
* **Lines that were neither a push nor `OK`/`ERR` were enqueued as responses.**
  ORCP §2.3: every response begins `OK` or `ERR`. Anything else is noise and is
  now dropped, resynchronising on the next newline.

### Changed

* Commands are sent in the spec's key=value form (`STOP mode=COAST hold=1`).
  ⚠️ Bare `STOP COAST` is **not** a supported form — MC1 accepted it for one
  release and now rejects it. This library only ever sent key=value.
