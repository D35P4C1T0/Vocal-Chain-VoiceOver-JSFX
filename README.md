# Pro Voice Chain

Professional voice-over channel strip for REAPER JSFX.

Current plugin:

```text
JS: Pro Voice Chain v2.0 - VoiceOver Unified Chain
```

Author: `D35P4C1T0`

<!-- plugin-ui:start -->
## Plugin UI

![Pro Voice Chain UI](docs/pro-voice-chain-ui.png)

<!-- plugin-ui:end -->

## Chain

```text
Input Trim
-> Smart Input Gain
-> DC Block + Plosive Control + 24 dB/oct 80 Hz HPF cleanup
-> Downward Expander
-> Smart split-band De-esser (independent of Expander)
-> Optional Tape Glue
-> Routable Core Stack (CLASSIC / SMOOTH / TONE 1ST / DENSE / BROWN 1ST):
     1175 FET compressor
     LA2 opto compressor (CLEAN | Teletronix LA-2A GRAY T4B + 12AX7A 2x residual-OS + UTC A-24)
     MajorTom program-dependent compressor (scalable Attack 0.2-50 ms)
     Brown Guard dynamic tone + 4-band XY focus EQ (independent Slope / EQ / DIN / AMU)
-> Optional MAGIC Voice Signature (VELVET / AIR SILK + S-Guard / 3D FOCUS, 2x residual-OS)
-> Voice Limiter (optional 120 Hz Voice Bus Detector + program release) + 2x residual-OS VoiceSat (10 models)
-> Output LUFS/RMS/L+R auto trim (MAN/AUTO apply + Smart Capture + SPT -8 preset)
-> Final 4x Catmull-Rom Cubic True Peak safety limiter + 5 ms play-start declick
```

## Workflow

```mermaid
flowchart TD
    input["1. Input<br/>Trim + Smart Capture"]
    clean["2. Clean<br/>DC/HPF + Plosive + Expander + Smart De-esser"]
    tape["3. Tape Glue<br/>Pre-comp Analog Rounding"]
    comp["4. Routable Core<br/>1175 -> LA2 Clean/Gray -> MajorTom -> Brown Guard"]
    magic["5. Tone & Signature<br/>Brown XY Focus + MAGIC Velvet/Air Silk/3D Focus"]
    limit["6. Density<br/>Voice Bus Limiter + 2x Residual-OS VoiceSat"]
    output["7. Master Delivery<br/>LUFS/RMS/L+R (MAN/AUTO) -> 4x Cubic TP Safety Limiter"]
    done["Ready Voice-Over Output"]

    input --> clean --> tape --> comp --> magic --> limit --> output --> done
```

## Features

- **Zero-latency (0 PDC)** voice-over studio channel strip for spoken word, podcast, narration, audiobook, dubbing, and broadcast delivery.
- **Input & Repair**: DC blocker, 24 dB/oct 80 Hz rumble HPF, dynamic Plosive Control for P/B pops, Downward Expander with live transfer curve & SC HPF, and independent Smart Split-Band De-Esser (`AUTO`, `S`, `SH`, `T/C`).
- **Tape Glue**: optional pre-compression analog rounding with HF encode/decode tilt, soft hysteresis, slew/bias, conservative flutter, and head bump.
- **Selectable Core Routing Order**: switch between `CLASSIC`, `SMOOTH`, `TONE 1ST`, `DENSE`, and `BROWN 1ST` routings across the 3-stage compressor stack and Brown Guard.
- **3-Stage Compression Stack**:
  - Fast **1175 FET** compressor with SC HPF.
  - **LA2 Opto** with switchable **`CLEAN`** and **`GRAY`** (Teletronix LA-2A Gray-calibrated dual-stage T4B phosphor cell, `12AX7A/12BH7A` residual-only 2x oversampled tube harmonics, UTC A-24 air shelf, and phase-aligned parallel mix).
  - **MajorTom** program-dependent compressor with scalable `ATTK` (`0.2-50 ms`), Hard/Soft knee, Peak/RMS detection, FFW/FFB topology, and Auto Makeup.
- **Brown Guard Dynamic Tone + 4-Band XY Focus EQ**: independent `SLOPE` and `EQ` switches, `DIN` scaling mode, `AMU` auto makeup, full `20 Hz - 20 kHz` draggable XY focus points, and attack/release-smoothed live spectral display.
- **MAGIC Voice Signature** (adapted from ZP Spoken Finish Pro): optional 1-knob voice finisher with 3 click-free morphing cartridges in residual-only 2x oversampling:
  - `VELVET`: `125-260 Hz` H2 proximity warmth + `380 Hz` anti-box scoop + smooth top end.
  - `AIR SILK`: `> 7 kHz` harmonic air with level-independent **`S-Guard`** that blooms on vowels while ducking automatically on `S/Z/F` sibilants.
  - `3D FOCUS`: 2-stage unitary all-pass dispersion + `1.6-4.5 kHz` upward formant density at matched loudness.
- **Voice Limiter + 2x Residual-OS VoiceSat**: optional `120 Hz` Voice Bus Detector floor & program-dependent release, plus 10 VoiceSat models (`Hybrid`, `Atan`, `Tape`, `Channel`, `Tube`, `Inflate`, `Molot`, `DaTube`, `Fat`, `VBL`) processed with residual-only 2x oversampling (`0.00 dB` linear HF loss, zero comb-filtering).
- **Master Delivery & 4x Cubic True Peak Safety**: BS.1770 LUFS M/S/I, RMS, LRA, and real **4x Catmull-Rom Cubic ISP** True Peak meter & safety limiter with `0.35 ms` micro-attack and 2x residual-OS soft-knee catcher, `MAN/AUTO` apply toggle, `POD/AUD/MIX/BRD/RAD/SPT (-8 LUFS)` delivery presets, `@block` sample-rate adaptation, and 5 ms play-start declick.
- **Overhauled Zero-Scroll Studio Console UI (`1120x700` proportional zoom)**:
  - Interactive signal-flow bar with 1-click LED bypass and stage focus selection.
  - `ALL` Overview workspace showing every core stage at once with zero scrolling, plus dedicated full-detail Focus editors (`INPUT`, `CLEAN`, `TAPE`, `COMP`, `TONE`, `LIMIT`) with live curves and direct 1-click selectors.
  - Always-on Master Delivery & Loudness Meter Dock on the right.
  - Drag, `Shift+Drag` (fine), double-click (reset), and mouse wheel support on every knob.

## De-esser

The de-esser is in the **Expander** panel as a `DE-ESS` mini section.

Controls:

- `ON/OFF`: enables or bypasses the de-esser.
- `MODE`: cycles Auto, S, SH, and T/C detection.
- `THR`: sibilance threshold. Lower values reduce more.
- `FRQ`: split/detector frequency for S, SH, and T sounds.
- `RNG`: maximum high-band reduction.

The de-esser is after the expander and before the compressors. If the expander is off, the de-esser still works.

## Plosive Control

The plosive control is in the **Expander** panel as a `PLOSIVE` mini section.

- `ON/OFF`: enables or bypasses low-pop reduction.
- `AMT`: maximum reduction applied to the low pop band.
- `HZ`: low-band detector frequency for P/B thumps.

It runs before the expander and compression stack, so pops do not over-trigger later dynamics.

## Expander

The expander is **downward**. It reduces signal below threshold; it does not lift quiet audio upward.

Controls:

- `THRS`: threshold where expansion starts.
- `RANGE`: maximum reduction below threshold.
- `HYST`: hysteresis to avoid chatter.
- `ATTK`: how fast reduction begins.
- `REL`: how fast level returns.
- `Curve`: soft knee/transition shape.
- `SC`: sidechain high-pass, useful so plosives/rumble do not drive detection.

## Saturation

Saturation is in the **Voice Limiter** panel.

- `SAT`: saturation amount.
- `MODE`: click to cycle saturation model.

Recommended starting points for voice-over:

- `Hybrid`: default general-purpose warmth.
- `Tape`: gentle narration warmth.
- `Channel`: subtle console-style edge.
- `Inflate`: density/presence with care.
- `Molot`: stronger color, use low `SAT`.

## UI Notes

- Zero-scroll `1120x700` studio console layout that scales proportionally when resizing the plugin window.
- Click any stage card in the top Signal-Flow Bar (or `EDIT >` on an Overview card) to open its spacious Focus editor; click its LED dot to bypass/engage without leaving your current view.
- The Master Delivery & Loudness Meter Dock stays pinned on the right across all views.
- Knobs support vertical drag, `Shift+Drag` for fine tuning, double-click to reset to default, and mouse wheel stepping.
- Switch to `JSFX` in the top bar for native REAPER host sliders / OSARA accessibility, or toggle `DBG` for the floating per-stage RMS gain-staging telemetry overlay.

## Manual Install

Copy `Pro_Voice_Chain.jsfx` into your REAPER `Effects` folder, then restart REAPER or rescan JSFX and search for `Pro Voice Chain`.

### macOS

```text
~/Library/Application Support/REAPER/Effects/D35P4C1T0/Pro_Voice_Chain.jsfx
```

### Windows

```text
%APPDATA%\REAPER\Effects\D35P4C1T0\Pro_Voice_Chain.jsfx
```

Usually expands to:

```text
C:\Users\<you>\AppData\Roaming\REAPER\Effects\D35P4C1T0\Pro_Voice_Chain.jsfx
```

### Linux

```text
~/.config/REAPER/Effects/D35P4C1T0/Pro_Voice_Chain.jsfx
```

Some portable or distro-specific installs may use a different REAPER resource path. In REAPER, open:

```text
Options -> Show REAPER resource path in explorer/finder
```

Then put the file inside:

```text
Effects/D35P4C1T0/Pro_Voice_Chain.jsfx
```

## ReaPack Install

This repository can also be installed through ReaPack by importing it as a repository.

1. Install ReaPack from [reapack.com](https://reapack.com/) if it is not already installed.
2. In REAPER, open:

```text
Extensions -> ReaPack -> Import repositories...
```

3. Add this repository URL:

```text
https://github.com/D35P4C1T0/Vocal-Chain-VoiceOver-JSFX/raw/main/index.xml
```

4. Open:

```text
Extensions -> ReaPack -> Browse packages...
```

5. Search for `Pro Voice Chain`, install it, then run:

```text
Extensions -> ReaPack -> Synchronize packages
```

If ReaPack does not show the package immediately, run `Extensions -> ReaPack -> Synchronize packages` again or use the manual install method.

## Suggested Starting Point

- Set input trim so normal speech has healthy level without slamming the limiter.
- Tune expander threshold just above room tone.
- Keep expander range moderate, often `-6` to `-12 dB`.
- Aim de-esser reduction around `2-5 dB` on sibilants.
- Use compression in stages rather than forcing one compressor to do all the work.
- Use `SAT` subtly for professional voice-over; `5-15%` is often enough.
- Keep final limiter on for delivery safety.

## Development Notes

See `DEVELOPMENT_PLAN.md` for research summary, implementation notes, and next milestones.
