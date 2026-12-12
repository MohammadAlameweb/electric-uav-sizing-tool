# Electric Fixed-Wing UAV Sizing & Range Calculator

An interactive, zero-dependency aerospace design web application for conceptual **electric fixed-wing UAV sizing**. Adjust aircraft mass, battery specific energy, wing geometry, cruise speed, and altitude in real time to evaluate aerodynamic efficiency, stall margins, electrical power draw, and mission range/endurance.

**[Launch Live Interactive UAV Sizing Calculator](https://mohammadalameweb.github.io/electric-uav-sizing-tool/)**

<img src="uav_sizing_preview.png" alt="Electric Fixed-Wing UAV Sizing & Range Calculator" width="100%">

## Key Engineering Features
- **1976 US Standard Atmosphere (ISA):** Dynamically computes air density ($\rho$) from sea level up to `4,000 m`.
- **Raymer Parabolic Drag Polar:** Calculates Aspect Ratio ($AR$), Oswald efficiency factor ($e$), induced drag factor ($K$), cruise $C_L$, $C_D$, and $L/D$.
- **Live Power & Mission Envelope Plots:** Real-time HTML5 Canvas charts comparing total electrical power vs. parasite/induced components, plus dual-axis Range (`km`) and Endurance (`min`) envelopes across airspeed.
- **Safety & Feasibility Checks:** Automatic alerts for structural airframe mass shortfalls (`< 20%` MTOW) and low stall margins (`< 1.25× V_stall`), plus analytic optimal airspeeds ($V_{mp}$ min-power and $V_{bg}$ best-range).
- **Mission Presets & Spec Export:** Includes 3 one-click reference UAV profiles (Mapping, Long-Endurance ISR, Fast Delivery) and instant `uav_sizing_spec.json` export.

## Usage
Open `index.html` directly in any modern browser—no build step, server, or external CDN required.
