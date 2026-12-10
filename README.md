# Standing Wave Ratio Simulator

An interactive, single-page simulator that shows standing waves and SWR on a transmission line: coaxial cable, twin-lead / ladder line, or rectangular waveguide. It is plain HTML and JavaScript with no dependencies or build step.

## Published

This tool is published at https://rmp.github.io/swr-sim/

## Running

Open `index.html` in any modern browser.

## What it shows

- **Animated wave plot.** The forward (incident) wave, the reflected wave, and the total instantaneous voltage along the line.
- **Standing-wave envelope.** |V| along the line, and optionally the |I|·Z₀ envelope.
- **λ/4 markers.** Measured back from the load, with voltage minima (red) and maxima (yellow) marked on the axis.
- **Line drawing.** A side view of the line, shaded by instantaneous voltage or by the |V| envelope. The source and load symbols change with the line type and termination.
- **Hover probe.** Distance from the load, |V|, |I|·Z₀, local impedance Z(d), Γ(d) and VSWR(d) at the cursor.
- **Smith chart.** Γ traced from the load back to the source, with the constant-VSWR circle and the load, input and hover points marked. With loss, the trace spirals inward.
- **Readouts:**
  - VSWR at the load and at the input
  - Γ_L (magnitude and angle), return loss, mismatch loss, reflected power
  - Free-space wavelength, wavelength on the line (λg in waveguide), phase velocity
  - Electrical length (in λ and degrees), matched-line loss
  - Z₀, Z_L and Z_in
  - Distance from the load to the first voltage maximum and minimum
  - TE₁₀ cutoff frequency (waveguide only)
- **Cutoff warning.** Below the waveguide's TE₁₀ cutoff, a banner appears and the field is shown dying away (evanescent) instead of forming a standing wave.

## Settings

### Transmission line

| Setting | Description |
|---|---|
| **Type** | Coaxial cable, twin-lead / ladder line, or rectangular waveguide. |
| **Preset** (coax / twin) | Coax: RG-58, RG-213, LMR-400, RG-6, air-dielectric. Twin: 300 Ω twin-lead, 450 Ω window line, 600 Ω open-wire. Choose *Custom* to enter your own values. |
| **Z₀ (Ω)** (coax / twin) | Characteristic impedance. Editing it switches the preset to *Custom*. |
| **Velocity factor** (coax / twin) | Wave speed on the line as a fraction of c (0.05–1). |
| **Waveguide size** (waveguide) | WR-430, WR-284, WR-187, WR-137, WR-90, WR-62, WR-42, WR-28, or *Custom*. |
| **Broad wall width a (mm)** (waveguide) | Sets the TE₁₀ cutoff, f_c = c / 2a. The cutoff and the single-mode upper limit are shown below the field. |
| **Attenuation (dB / 100 m)** | Matched-line loss at the operating frequency. 0 means lossless. |

### Frequency

You can type a value in kHz, MHz or GHz, or use the logarithmic slider, which covers 100 kHz to 100 GHz.

### Line length

You can type a value in mm, cm or m, or use the logarithmic slider, which covers 1 mm to 1 km. Quick buttons set the length to **λ/4, λ/2, 3λ/4, λ or 1½λ**, or nudge it by **±λ/8**. Here λ means the wavelength on the line (λg in waveguide).

### Termination

| Option | Model |
|---|---|
| **Short circuit** | Z_L = 0, Γ = −1 |
| **Open circuit** | Z_L = ∞, Γ = +1. On waveguide this is an ideal open; a real open-ended guide radiates and has \|Γ\| ≈ 0.2–0.4. |
| **Matched load** | Z_L = Z₀, Γ = 0 |
| **Resistive load** | Z_L = R |
| **Complex load** | Z_L = R + jX (positive X is inductive) |
| **Antenna** (coax / twin) | Half-wave dipole, modelled as a series RLC circuit with Q ≈ 8: Z = R_rad·(f/f₀)² + j·R_rad·Q·(f/f₀ − f₀/f). Settings are the resonant frequency f₀ and the radiation resistance R_rad (default 73 Ω). f₀ is set to the current frequency when you select the antenna, and the *Tune to current frequency* button resets it later. |
| **Horn antenna** (waveguide) | Near-matched radiator, Z_L = 1.1·Z₀ (VSWR ≈ 1.1). |

### Display

| Setting | Description |
|---|---|
| **Incident / Reflected / Total** | Turn each instantaneous waveform on or off. |
| **\|V\| envelope** | Standing-wave voltage envelope, with a shaded fill. |
| **\|I\|·Z₀ envelope** | Current envelope (dashed green). It is off by default. |
| **λ/4 markers from load** | Vertical guides every quarter wavelength. They are hidden when they would be too dense to read. |
| **Line shading** | Shade the line by instantaneous voltage (red/blue for ±) or by the \|V\| envelope, or turn shading off. |
| **Animation speed / Play–Pause** | Visual cycles per second (0.05–2). It does not affect the physics. |

## Physics and assumptions

- d is the distance from the load. The incident amplitude is normalised to 1 at the source.
  - V(d) = V⁺·(e^{γd} + Γ_L·e^{−γd}), with γ = α + jβ
  - I(d)·Z₀ = V⁺·(e^{γd} − Γ_L·e^{−γd})
  - The animation plots Re{V(d)·e^{jωt}}.
- Γ_L = (Z_L − Z₀)/(Z_L + Z₀), Γ(d) = Γ_L·e^{−2γd}, Z(d) = Z₀·(1 + Γ(d))/(1 − Γ(d)), and VSWR = (1 + |Γ|)/(1 − |Γ|).
- Coax and twin-lead: λ = VF·c/f.
- Waveguide (air-filled, TE₁₀ only): λg = λ₀/√(1 − (f_c/f)²), and Z₀ is the TE₁₀ wave impedance η₀/√(1 − (f_c/f)²). Below cutoff the field decays as e^{−αx}, with α = k₀·√((f_c/f)² − 1).
- The source is assumed matched to Z₀, so reflections returning to the source are not reflected again.
- The attenuation you enter is treated as constant; it does not change with frequency.
- The plot amplitude is normalised to the incident wave at the source. The vertical scale is 1 + e^{−2αL}, the largest |V| possible.
