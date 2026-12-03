# Cable Size Calculator

**Live: https://ppanag.github.io/cable-size-calculator**

A free web calculator that picks the minimum conductor cross-section for low-voltage installations to IEC 60364. It is a single HTML page, so it runs in any browser, with no installation, login or tracking. English and Greek.

**Works offline.** The page has no external dependencies: no scripts, fonts or server calls. Once it has loaded, every calculation runs in your browser. To use it without internet, for example on site, save the page (Ctrl+S, or "Download" on a phone) or download [`index.html`](index.html) and open it in any browser.

## What it does

The size is the larger of two criteria:

- **Voltage drop.** DC, single-phase AC or three-phase AC, with power factor and conductor reactance.
- **Current-carrying capacity.** IEC 60364-5-52 tables for installation methods A2, B2, C, E and D1, with correction factors for ambient or ground temperature and for grouping.

Options:

- **Conductors:** copper or aluminium, PVC (70 °C) or XLPE/EPR (90 °C) insulation, sizes 1.5–300 mm². Busbars are also supported.
- **Load:** current or power.
- **Short-time current** (optional). For a current lasting up to 5 s, the capacity follows the adiabatic method of IEC 60949. This covers an occasional load, or a rare short circuit up to 160 °C (PVC) or 250 °C (XLPE). The page shows a warning whenever the result is valid only for that duration.
- **Results:** resistance, reactance, actual voltage drop, voltage at the load, utilisation and energy loss. A shareable link stores all the inputs.

The notes pane explains each method and its assumptions. The results are an aid to design and do not replace checks by a qualified engineer: protective devices, fault-loop impedance, local regulations.

## Tests

See [tests/README.md](tests/README.md): a regression against the previous version, checks of the short-time results against independent implementations, and checks against the standard's tables.
