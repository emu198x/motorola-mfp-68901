# motorola-mfp-68901

The Motorola MC68901 multi-function peripheral, as a Rust crate you can use on
its own.

| Crate | Registry |
|---|---|
| [`emu198x-motorola-mfp-68901`](https://github.com/emu198x/motorola-mfp-68901/tree/main/crates/emu198x-motorola-mfp-68901) | [crates.io](https://crates.io/crates/emu198x-motorola-mfp-68901) |

Part of [Emu198x](https://emu198x.github.io/), a family of cycle-accurate
retro-computing emulators. The Atari ST uses it.

## What it models

The MFP gathers four jobs on one chip, and the crate models all four:

- **General-purpose I/O:** eight lines, each an input or an output, each able
  to raise an interrupt on the edge the active-edge register chooses.
- **Timers:** four 8-bit timers. A and B run in delay, event-count or
  pulse-width mode. C and D run in delay mode only. Each counts down through a
  prescaler of 4, 10, 16, 50, 64, 100 or 200 clocks.
- **Interrupt controller:** 16 channels, a vector register, pending, enable,
  mask and in-service registers, and software or automatic end-of-interrupt.
- **USART:** clocked from outside, which on the Atari ST is timer D's output.
  Asynchronous framing, the buffer-full, overrun and buffer-empty flags and
  their interrupts are modelled at byte level.

The chip owns no bus and makes no callbacks. The host clocks it: one `tick()`
is one cycle of the MFP's own clock. Register access is `read()` and
`write()` with the register number, the interrupt request line is `irq()`, and
`acknowledge()` is the interrupt acknowledge cycle.

The source describes one MC68901 and does not distinguish silicon revisions. I
have not checked whether any revision behaves differently.

## Using it

```rust
use emu198x_motorola_mfp_68901::{Mfp68901, reg};

let mut mfp = Mfp68901::new();
mfp.write(reg::IERB, 0xFF); // enable channels 7-0
mfp.write(reg::IMRB, 0xFF); // and unmask them
mfp.write(reg::TCDR, 192); // timer C data
mfp.write(reg::TCDCR, 0x50); // timer C: prescaler 64
for _ in 0..64 * 192 {
    mfp.tick();
}
assert!(mfp.irq());
```

The [API documentation](https://docs.rs/emu198x-motorola-mfp-68901) is on
docs.rs.

## How it is checked

The tests are unit tests in
[`src/tests.rs`](https://github.com/emu198x/motorola-mfp-68901/blob/main/crates/emu198x-motorola-mfp-68901/src/tests.rs).
They cover timer C as the ST's 200 Hz system tick, the timer data and counter
registers, event-count and pulse-width modes, interrupt priority and
in-service handling, the active-edge register, GPIP reads, the USART at byte
level, reset, and serde round trips. The test file carries no header naming a
source.

| Area | Checked against |
|---|---|
| Whole crate | The source says its facts come from the MC68901 data sheet's register descriptions, cross-checked against Hatari's `mfp.c`. Individual tests name no source. |

Hatari is an emulator, not a measurement of hardware. No test here compares
the crate with a recording from a real chip.

## Known accuracy bugs

Every Emu198x chip shares one issue tracker, in the
[emulator's repository](https://github.com/emu198x/emu198x/issues?q=is%3Aissue%20is%3Aopen%20label%3Achip%3Amotorola-mfp-68901),
where this chip's issues carry the `chip:motorola-mfp-68901` label. This list was
last checked against it on 10 December 2026.

No accuracy bugs are open against this chip.

## Uncertainties

Nothing is recorded as uncertain.

## Not modelled

- **Synchronisation delays.** The delay between a control-register write and
  the timer's first count, and between a time-out and the interrupt reaching
  the IRQ pin. The source says both are a few MFP clocks on hardware.
- **USART synchronous mode and break detection.**

## Reporting a difference from real hardware

Open an issue on
[emu198x/emu198x](https://github.com/emu198x/emu198x/issues/new/choose),
whether you use this crate on its own or inside the emulator. This
repository takes pull requests but not issues, so that every report is in
one place and nobody has to know which chip is at fault before filing.

The most useful reports name the machine and the program or register sequence, include the program or register
sequence, and say what real hardware does and how you know: a data sheet page, a recording, or a test from a suite.

## Contributing

See the [contributing guide](https://github.com/emu198x/.github/blob/main/CONTRIBUTING.md).
A fix should cite the hardware source it follows and come with a test that
fails without it.

## Releases and licence

The crate is versioned on its own and bumps only when it changes; see the
[changelog](https://github.com/emu198x/motorola-mfp-68901/blob/main/crates/emu198x-motorola-mfp-68901/CHANGELOG.md).
Releases go through release-plz: merging its release pull request tags the
crate and publishes it.

Licensed GPL-2.0-or-later.
