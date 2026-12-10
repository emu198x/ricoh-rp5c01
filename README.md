# ricoh-rp5c01

The Ricoh RP5C01 real-time clock, the MSX2's clock chip, as a Rust crate you
can use on its own.

| Crate | Registry |
|---|---|
| [`emu198x-ricoh-rp5c01`](https://github.com/emu198x/ricoh-rp5c01/tree/main/crates/emu198x-ricoh-rp5c01) | [crates.io](https://crates.io/crates/emu198x-ricoh-rp5c01) |

Part of [Emu198x](https://emu198x.github.io/), a family of cycle-accurate
retro-computing emulators. The MSX2 uses it.

## What it models

The chip is a register file of four-bit nibbles. It has sixteen registers on
four address lines. Registers 0 to 12 are a window onto one of four blocks;
registers 13 to 15 are the mode, test and reset registers, the same in every
block.

- **Time:** a BCD time and calendar in block 0, from 1980 to 2079. The chip
  counts the weekday but does not decide which day is 0; the BIOS does.
- **Alarm block:** block 1 holds the alarm registers, the 12/24-hour select
  and the leap-year counter. The registers exist and have their own masks.
- **RAM:** blocks 2 and 3 hold 26 nibbles of battery-backed RAM, where the
  MSX2 BIOS keeps its screen settings and password.
- **Mode, test and reset registers:** the mode register picks the block and
  lets time run. The test register makes seconds, minutes, days or years
  advance at the chip's internal rate. The reset register clears the
  fraction of a second.

The crate owns no bus and makes no callbacks. The machine writes the
register latch and data port and steps the chip at its 16,384 Hz internal
rate. Time passes with emulated time, not the host's clock, so a run is
deterministic and a snapshot resumes on the tick it was taken. A new clock
starts at 1980-01-01 00:00:00, a Tuesday, in 12-hour mode.

It models a single RP5C01. The source does not distinguish silicon
revisions, and I have not checked whether any revision behaves differently.

## Using it

```rust
use emu198x_ricoh_rp5c01::{DateTime, Rp5c01, TICK_HZ};

let mut rtc = Rp5c01::new();
rtc.set_date_time(DateTime {
    year: 1985,
    month: 6,
    day: 1,
    weekday: 6,
    hour: 12,
    minute: 0,
    second: 0,
});
for _ in 0..TICK_HZ {
    rtc.tick(); // one second of emulated time
}
assert_eq!(rtc.date_time().second, 1);
let _seconds_units = rtc.read(0); // block 0, register 0
```

The [API documentation](https://docs.rs/emu198x-ricoh-rp5c01) is on docs.rs.

## How it is checked

The tests are in
[`src/tests.rs`](https://github.com/emu198x/ricoh-rp5c01/blob/main/crates/emu198x-ricoh-rp5c01/src/tests.rs).
They cover power-on state, the length of a second, BCD layout, 12-hour mode,
carries into a new year, leap years, the alarm block's masks, the RAM
blocks, the test and reset registers, and clamping in `set_date_time`.

| Area | Checked against |
|---|---|
| All of the above | The test file names no source |

The crate's own documentation says the register masks, the 12/24-hour
encoding and the test-mode carries are facts read from openMSX, at a named
commit, not code taken from it. openMSX is an implementation, not a
measurement of hardware.

No test here compares the crate with a recording from a real RP5C01.

## Known accuracy bugs

Every Emu198x chip shares one issue tracker, in the
[emulator's repository](https://github.com/emu198x/emu198x/issues?q=is%3Aissue%20is%3Aopen%20label%3Achip%3Aricoh-rp5c01),
where this chip's issues carry the `chip:ricoh-rp5c01` label. This list was
last checked against it on 10 December 2026.

No accuracy bugs are open against this chip.

## Uncertainties

Nothing is recorded as uncertain.

## Not modelled

- **The alarm output and the 1 Hz and 16 Hz outputs.** The alarm block's
  registers can be written and read, but the alarm does not fire and the
  outputs do not exist. The crate's documentation gives the reason: the MSX
  does not connect them.

## Reporting a difference from real hardware

Open an issue on
[emu198x/emu198x](https://github.com/emu198x/emu198x/issues/new/choose),
whether you use this crate on its own or inside the emulator. This
repository takes pull requests but not issues, so that every report is in
one place and nobody has to know which chip is at fault before filing.

The most useful reports name the machine and its model, include the program
or register sequence, and say what real hardware does and how you know: a
datasheet page, a recording, or a test from a suite.

## Contributing

See the [contributing guide](https://github.com/emu198x/.github/blob/main/CONTRIBUTING.md).
A fix should cite the hardware source it follows and come with a test that
fails without it.

## Releases and licence

The crate is versioned on its own and bumps only when it changes; see the
[changelog](https://github.com/emu198x/ricoh-rp5c01/blob/main/crates/emu198x-ricoh-rp5c01/CHANGELOG.md).
Releases go through release-plz: merging its release pull request tags the
crate and publishes it.

Licensed GPL-2.0-or-later.
