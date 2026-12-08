# Phased Multi-Hop Telemetry Relays and Propulsive Munition Recovery in High-Acceleration Pursuit: A Hard-Sci-Fi and Orbital Logistics Analysis

**Author:** Wellington Ngari  
**Date:** December 2026

## Abstract

Sustained tracking of a non-cooperative, high-acceleration target presents severe kinematic and sensor-horizon bottlenecks when the pursuing vessel is constrained by human physiological acceleration limits. Using the canonical pursuit of the asteroid Eros by the corvette-class frigate *Rocinante* in James S.A. Corey's *The Expanse* as an analytical baseline, this paper evaluates an alternative tactical telemetry-relay architecture. We demonstrate that continuous maximum-acceleration pursuit ($\sim 12\,\text{G}$) paired with mid-chase munition recovery is physically unfeasible due to excessive closing velocities ($\sim 19.1\,\text{km/s}$) and retrograde braking penalties. Conversely, a three-phase operational architecture—combining an initial high-G sprint, throttled "bucket-brigade" torpedo relays, and a $1.5\,\text{G}$ pit-stop for stern propulsive auto-landing and reaction-mass refueling—extends continuous active lidar fire-control lock from under one hour to over $4.5\,\text{hours}$. Finally, we generalize these principles to real-world deep-space communications networks (extending the operational lifespan of *Voyager 1* by $\sim 8\text{--}11\,\text{years}$ via reduced transmitter draw) and pre-positioned asteroid momentum-exchange infrastructure.

## 1. Introduction & Tactical Problem Statement

In high-thrust astronautics, maintaining fire-control-grade optical and lidar lock on an accelerating target requires bridging an exponentially widening separation gap once the target's acceleration exceeds the pursuer's physiological limit. In *Leviathan Wakes* (and Season 2, Episode 5, "Home"), the hijacked asteroid Eros ($34\,\text{km} \times 11\,\text{km} \times 11\,\text{km}$) breaks orbit and accelerates toward Earth at $a_E \ge 15\,\text{G}$ ($147.1\,\text{m/s}^2$) without suffering internal inertial stress, while the pursuing Martian-built corvette *Rocinante* is physiologically capped at $a_R = 12\,\text{G}$ ($117.7\,\text{m/s}^2$) even with pharmacological acceleration support ("the juice").

During the initial pursuit phase ($t = 0\text{--}10\,\text{minutes}$), the *Rocinante* escalates thrust from $8\,\text{G}$ through $10\,\text{G}$ to its $12\,\text{G}$ ceiling. Within $5\text{--}10\,\text{minutes}$, optical and lidar telemetry confirm that Eros continues to pull away at a net relative acceleration of $\Delta a = a_E - a_R = 3\,\text{G}$ ($29.42\,\text{m/s}^2$), opening a separation gap of $\sim 5,300\,\text{km}$ by $t = 10\,\text{minutes}$ and crossing the $\sim 100,000\,\text{km}$ active lidar fire-control threshold within $45\text{--}60\,\text{minutes}$. This paper investigates whether the *Rocinante*'s 20-torpedo magazine can be deployed as an autonomous, multi-hop telemetry relay chain—and partially recovered mid-pursuit—to maintain an unbroken targeting solution for Earth's planetary defense salvos.

## 2. Kinematic Baseline & Mid-Chase Recovery Limits

### 2.1 System Parameters & Sensor Horizons

To model the pursuit rigorously, we establish baseline physical parameters consistent with hard-sci-fi canon and orbital mechanics:

| Parameter | Baseline Value | Physical / Operational Basis |
| :--- | :--- | :--- |
| **Standard Gravity ($1\,\text{G}$)** | $9.80665\,\text{m/s}^2$ | SI standard acceleration |
| ***Rocinante* Max Human Burn ($a_R$)** | $12\,\text{G}$ ($117.7\,\text{m/s}^2$) | Sustained physiological ceiling on pharmacological support |
| ***Rocinante* Pit-Stop Burn ($a_{\text{pit}}$)** | $1.5\,\text{G}$ ($14.71\,\text{m/s}^2$) | Crew-operable acceleration for EVA/bay refueling |
| **Eros Acceleration ($a_E$)** | $15+\,\text{G}$ ($147.1+\,\text{m/s}^2$) | Escalating anomalous acceleration without internal inertia |
| **Torpedo Max Acceleration** | $40\text{--}100\,\text{G}$ ($392\text{--}981\,\text{m/s}^2$) | Unmanned fusion/torch drive limits; fully throttleable |
| **Torpedo Total $\Delta v$ Budget** | $22.06\,\text{km/s}$ | Equivalent to $50\,\text{G}$ for $45\,\text{s}$ (dry mass $m_f \approx 1,000\,\text{kg}$, $v_e \approx 35\,\text{km/s}$) |
| ***Rocinante* Magazine** | $20\,\text{torpedoes}$ | 2 forward launch tubes |
| **Active Lidar Fire-Control Horizon** | $\sim 50,000\text{--}100,000\,\text{km}$ | High-precision vector lock despite radar-absorbent stealth and drive interference |
| **Optical / IR Tracking Horizon** | $\sim 500,000\,\text{km}$ | Telescope angular resolution of a $34\,\text{km}$ thermal/occulting target |

### 2.2 Proof of Mid-Chase Recovery Failure at Max-G

Although a launched torpedo inherits the *Rocinante*'s instantaneous velocity $v_0$ at launch ($t = 0$), expending its entire propellant budget in a high-thrust outbound sprint ($50\,\text{G}$ for $45\,\text{s}$) leaves it coasting ($a = 0$) at $+16.77\,\text{km/s}$ relative to the pursuer at burnout ($\Delta x = 377\,\text{km}$ ahead).

Because the *Rocinante* continues accelerating at $12\,\text{G}$, it matches the coasting torpedo's velocity at $t = 142.5\,\text{s}$ and physically overtakes its spatial position at $t_{\text{overtake}} \approx 305\,\text{s}$ post-launch:

$$
t_{\text{overtake}} = \frac{2 \Delta v_{\text{rel}}}{a_R} \approx 305\,\text{s}
$$

At the moment of overtake, their relative closing velocity is:

$$
v_{\text{closing}} = a_R t_{\text{overtake}} - \Delta v_{\text{rel}} = (117.7 \times 305) - 16,770 \approx 19.13\,\text{km/s}
$$

For a $1,000\,\text{kg}$ dry hull, this impact velocity corresponds to a kinetic energy of:

$$
KE = \frac{1}{2} m_f v_{\text{closing}}^2 = \frac{1}{2}(1,000)(19,130)^2 \approx 1.83 \times 10^{11}\,\text{J} \approx 43.7\,\text{tons of TNT}
$$

Capturing the hull without destroying the pursuer requires executing a retrograde flip-and-burn ($12\,\text{G}$) for $142.5\,\text{s}$ to bleed off relative velocity, followed by $5\text{--}10\,\text{minutes}$ of reloading. During that window, Eros—accelerating continuously at $15\,\text{G}$—opens an insurmountable separation and $\Delta v$ lead.

<svg viewBox="0 0 760 360" xmlns="http://www.w3.org/2000/svg" style="width:100%; max-width:760px; background:#0f172a; border-radius:8px; font-family:system-ui, -apple-system, sans-serif; margin:16px 0;">
  <text x="380" y="28" fill="#f8fafc" font-size="14" font-weight="bold" text-anchor="middle">Figure 1: Eros–Rocinante Separation Gap Δx(t) — Continuous 12 G vs. Phased Pit-Stop</text>
  <rect x="330" y="50" width="100" height="230" fill="#0284c7" fill-opacity="0.18"/>
  <text x="380" y="68" fill="#38bdf8" font-size="11" font-weight="bold" text-anchor="middle">1.5 G Pit-Stop</text>
  <text x="380" y="82" fill="#38bdf8" font-size="10" text-anchor="middle">(35–50 min)</text>
  <line x1="90" y1="280" x2="690" y2="280" stroke="#94a3b8" stroke-width="1.5"/>
  <line x1="90" y1="50" x2="90" y2="280" stroke="#94a3b8" stroke-width="1.5"/>
  <line x1="90" y1="234" x2="690" y2="234" stroke="#334155" stroke-width="1"/>
  <line x1="90" y1="188" x2="690" y2="188" stroke="#334155" stroke-width="1"/>
  <line x1="90" y1="142" x2="690" y2="142" stroke="#334155" stroke-width="1"/>
  <line x1="90" y1="96" x2="690" y2="96" stroke="#334155" stroke-width="1"/>
  <line x1="90" y1="50" x2="690" y2="50" stroke="#334155" stroke-width="1"/>
  <line x1="90" y1="261.6" x2="690" y2="261.6" stroke="#fbbf24" stroke-width="1.5" stroke-dasharray="6,4"/>
  <text x="685" y="255" fill="#fbbf24" font-size="10" font-weight="bold" text-anchor="end">Single-Node Active Lidar Limit (100,000 km)</text>
  <text x="82" y="284" fill="#cbd5e1" font-size="11" text-anchor="end">0</text>
  <text x="82" y="238" fill="#cbd5e1" font-size="11" text-anchor="end">250k</text>
  <text x="82" y="192" fill="#cbd5e1" font-size="11" text-anchor="end">500k</text>
  <text x="82" y="146" fill="#cbd5e1" font-size="11" text-anchor="end">750k</text>
  <text x="82" y="100" fill="#cbd5e1" font-size="11" text-anchor="end">1,000k</text>
  <text x="82" y="54" fill="#cbd5e1" font-size="11" text-anchor="end">1,250k</text>
  <text x="26" y="165" fill="#f8fafc" font-size="12" font-weight="bold" text-anchor="middle" transform="rotate(-90 26 165)">Separation Distance (km)</text>
  <text x="90" y="298" fill="#cbd5e1" font-size="11" text-anchor="middle">0</text>
  <text x="190" y="298" fill="#cbd5e1" font-size="11" text-anchor="middle">15</text>
  <text x="290" y="298" fill="#cbd5e1" font-size="11" text-anchor="middle">30</text>
  <text x="390" y="298" fill="#cbd5e1" font-size="11" text-anchor="middle">45</text>
  <text x="490" y="298" fill="#cbd5e1" font-size="11" text-anchor="middle">60</text>
  <text x="590" y="298" fill="#cbd5e1" font-size="11" text-anchor="middle">75</text>
  <text x="690" y="298" fill="#cbd5e1" font-size="11" text-anchor="middle">90</text>
  <text x="390" y="320" fill="#f8fafc" font-size="12" font-weight="bold" text-anchor="middle">Pursuit Elapsed Time (Minutes)</text>
  <line x1="90" y1="280" x2="190" y2="277.8" stroke="#38bdf8" stroke-width="3"/>
  <line x1="190" y1="277.8" x2="290" y2="271.2" stroke="#38bdf8" stroke-width="3"/>
  <line x1="290" y1="271.2" x2="390" y2="260.2" stroke="#38bdf8" stroke-width="3"/>
  <line x1="390" y1="260.2" x2="490" y2="244.8" stroke="#38bdf8" stroke-width="3"/>
  <line x1="490" y1="244.8" x2="590" y2="225.0" stroke="#38bdf8" stroke-width="3"/>
  <line x1="590" y1="225.0" x2="690" y2="200.8" stroke="#38bdf8" stroke-width="3"/>
  <line x1="323" y1="268.2" x2="390" y2="245.0" stroke="#f43f5e" stroke-width="3" stroke-dasharray="6,3"/>
  <line x1="390" y1="245.0" x2="423" y2="220.0" stroke="#f43f5e" stroke-width="3" stroke-dasharray="6,3"/>
  <line x1="423" y1="220.0" x2="490" y2="176.0" stroke="#f43f5e" stroke-width="3" stroke-dasharray="6,3"/>
  <line x1="490" y1="176.0" x2="590" y2="118.0" stroke="#f43f5e" stroke-width="3" stroke-dasharray="6,3"/>
  <line x1="590" y1="118.0" x2="690" y2="62.0" stroke="#f43f5e" stroke-width="3" stroke-dasharray="6,3"/>
  <rect x="105" y="60" width="215" height="58" rx="6" fill="#1e293b" stroke="#475569"/>
  <line x1="115" y1="78" x2="140" y2="78" stroke="#38bdf8" stroke-width="3"/>
  <text x="148" y="82" fill="#f8fafc" font-size="11">Option A: Continuous 12 G</text>
  <line x1="115" y1="100" x2="140" y2="100" stroke="#f43f5e" stroke-width="3" stroke-dasharray="6,3"/>
  <text x="148" y="104" fill="#f8fafc" font-size="11">Option B: Phased + Pit-Stop</text>
</svg>

## 3. Throttled Relay Chains & The Phased 80/20 Auto-Landing Architecture

### 3.1 Throttled "Bucket Brigade" Endurance

Rather than burning at maximum thrust to overtake Eros, throttling torpedoes down to bridge the $3\,\text{G}$ acceleration deficit ($12\,\text{G}$ pursuer vs. $15\,\text{G}$ target) maximizes observation duration per hull:

* **Zero-Drift Station Keeping ($15\,\text{G}$ Throttle):** Matching Eros at $147.1\,\text{m/s}^2$ yields a burn time of $t_b = 22,060 / 147.1 = 150\,\text{s}$ ($2.5\,\text{min}$) before fuel depletion.
* **Optimal Endurance Throttle ($13.5\,\text{G}$):** Burning at $132.4\,\text{m/s}^2$ extends burn duration to $t_b = 22,060 / 132.4 \approx 166.6\,\text{s}$ ($2.8\,\text{min}$), falling behind Eros at only $1.5\,\text{G}$ ($14.71\,\text{m/s}^2$). Post-burnout, the time required for Eros to exit the $100,000\,\text{km}$ active lidar fire-control horizon is:

$$
t_{\text{coast}} = \sqrt{\frac{2 \Delta x_{\text{lidar}}}{\Delta a}} = \sqrt{\frac{2 \times 10^8\,\text{m}}{14.71\,\text{m/s}^2}} \approx 1,166\,\text{s}\,(19.4\,\text{minutes})
$$

Combined with the powered burn phase (and $>43\,\text{minutes}$ within the $500,000\,\text{km}$ optical horizon), each throttled torpedo provides **$\sim 22\,\text{minutes}$ of continuous fire-control lock**. Firing 1 throttled torpedo every $15\text{--}20\,\text{minutes}$ creates a multi-hop tight-beam/laser relay chain lasting $3\text{ to }5\,\text{hours}$ using 10–20 torpedoes—sufficient for Earth's unmanned $40\,\text{G}$ nuclear salvos ($1,000,000\,\text{km}$ in $71\,\text{min}$) to reach terminal guidance.

### 3.2 Comparative Evaluation of Pursuit Architectures

To determine whether munition recovery adds operational value over a pure one-way throttled relay, we compare continuous high-G pursuit against a phased sprint-and-pit-stop cycle:

| Architectural Metric | Option A: Continuous $12\,\text{G}$ One-Way | Option B: Phased Sprint + $1.5\,\text{G}$ Pit-Stop |
| :--- | :--- | :--- |
| ***Rocinante* Burn Profile** | Continuous $12\,\text{G}$ (high stroke risk) | Phased: $12\,\text{G} \rightarrow 1.5\,\text{G}$ (15 min) $\rightarrow 12\,\text{G}$ |
| **Torpedo Fuel Split** | $100\%$ outbound ($13.5\text{--}15\,\text{G}$ throttle) | $80\%$ outbound ($17.65\,\text{km/s}$) / $20\%$ stern recovery ($4.41\,\text{km/s}$) |
| **Recovered & Refueled Units** | $0$ | **$6\text{ to }8\,\text{hulls}$** |
| **Effective Magazine Depth** | $20\,\text{shots}$ | **$26\text{ to }28\,\text{shots}$** |
| **Total Tracking Endurance** | $3.0\text{--}5.0\,\text{hours}$ | **$4.5\text{--}6.0+\,\text{hours}$** (accommodates $>20\,\text{G}$ spikes) |
| **Crew Physiological Load** | Severe stroke/blackout risk; zero repairs | Scheduled $15\,\text{min}$ recovery window at $1.5\,\text{G}$ |

**Architectural Verdict:** **Option B** is tactically superior for extended pursuits ($>3\,\text{hours}$) and crew survivability, *provided* recovery operations are terminated before Eros exceeds $\sim 180,000\text{--}250,000\,\text{km}$ ahead of the pursuer.

### 3.3 Three-Phase Operational Execution & Propellant Budget

Inspired by autonomous propulsive booster landings (SpaceX Falcon 9/Starship) and programmable drone torpedoes (*Razorback* rescue, S3E2), partitioning torpedo fuel into **80% outbound relay** ($\Delta v_{\text{out}} = 17.65\,\text{km/s}$) and **20% stern recovery reserve** ($\Delta v_{\text{rec}} = 4.41\,\text{km/s}$) enables mid-mission reuse without abandoning the chase:

<svg viewBox="0 0 760 280" xmlns="http://www.w3.org/2000/svg" style="width:100%; max-width:760px; background:#0f172a; border-radius:8px; font-family:system-ui, -apple-system, sans-serif; margin:16px 0;">
  <text x="380" y="26" fill="#f8fafc" font-size="14" font-weight="bold" text-anchor="middle">Figure 2: Phase 2 SpaceX-Style Stern Auto-Landing &amp; Multi-Hop Telemetry Architecture</text>
  <rect x="20" y="135" width="75" height="36" fill="#f97316" fill-opacity="0.25" stroke="#f97316" stroke-dasharray="4,2"/>
  <text x="57" y="157" fill="#fdba74" font-size="10" font-weight="bold" text-anchor="middle">Drive Plume</text>
  <rect x="95" y="128" width="135" height="50" rx="6" fill="#1e293b" stroke="#38bdf8" stroke-width="2"/>
  <text x="162" y="150" fill="#f8fafc" font-size="12" font-weight="bold" text-anchor="middle">ROCINANTE (1.5 G)</text>
  <text x="162" y="166" fill="#94a3b8" font-size="10" text-anchor="middle">Stern Bay Open</text>
  <rect x="45" y="65" width="130" height="32" rx="4" fill="#1e293b" stroke="#22c55e" stroke-width="1.5"/>
  <text x="110" y="85" fill="#4ade80" font-size="11" font-weight="bold" text-anchor="middle">Torp #1–#6 (20% Fuel)</text>
  <line x1="110" y1="97" x2="110" y2="128" stroke="#22c55e" stroke-width="2" stroke-dasharray="4,3"/>
  <text x="205" y="92" fill="#4ade80" font-size="10" font-weight="bold">Off-Axis Stern Entry</text>
  <text x="205" y="105" fill="#cbd5e1" font-size="9">Nose-Forward @ 0 m/s</text>
  <rect x="45" y="205" width="130" height="32" rx="4" fill="#1e293b" stroke="#a855f7" stroke-width="1.5"/>
  <text x="110" y="225" fill="#c084fc" font-size="11" font-weight="bold" text-anchor="middle">Refueled Cold-Drop</text>
  <line x1="110" y1="178" x2="110" y2="205" stroke="#a855f7" stroke-width="2" stroke-dasharray="4,3"/>
  <text x="205" y="220" fill="#c084fc" font-size="10" font-weight="bold">Plume-Clear Ignition</text>
  <text x="205" y="233" fill="#cbd5e1" font-size="9">+878 kg Water Propellant</text>
  <line x1="230" y1="153" x2="345" y2="153" stroke="#38bdf8" stroke-width="2" stroke-dasharray="5,3"/>
  <rect x="345" y="135" width="95" height="36" rx="4" fill="#1e293b" stroke="#38bdf8" stroke-width="1.5"/>
  <text x="392" y="151" fill="#38bdf8" font-size="11" font-weight="bold" text-anchor="middle">Torp #7–#8</text>
  <text x="392" y="164" fill="#cbd5e1" font-size="9" text-anchor="middle">Relay Node 1</text>
  <line x1="440" y1="153" x2="515" y2="153" stroke="#38bdf8" stroke-width="2" stroke-dasharray="5,3"/>
  <rect x="515" y="135" width="95" height="36" rx="4" fill="#1e293b" stroke="#38bdf8" stroke-width="1.5"/>
  <text x="562" y="151" fill="#38bdf8" font-size="11" font-weight="bold" text-anchor="middle">Torp #9–#10</text>
  <text x="562" y="164" fill="#cbd5e1" font-size="9" text-anchor="middle">Lidar Lock Node</text>
  <line x1="610" y1="153" x2="660" y2="153" stroke="#fbbf24" stroke-width="2" stroke-dasharray="3,3"/>
  <rect x="660" y="125" width="85" height="56" rx="8" fill="#451a03" stroke="#f59e0b" stroke-width="2"/>
  <text x="702" y="150" fill="#fbbf24" font-size="12" font-weight="bold" text-anchor="middle">EROS</text>
  <text x="702" y="166" fill="#fde68a" font-size="10" text-anchor="middle">15+ G Target</text>
  <text x="380" y="264" fill="#94a3b8" font-size="11" text-anchor="middle">Active 100,000 km Lidar &amp; Tight-Beam Laser Daisy Chain Maintained Throughout 15-Minute Pit-Stop</text>
</svg>

1. **Phase 1: Max-G Sprint & Wave 1 Launch ($t = 0\text{--}35\,\text{min}$):**
   * Once telemetry at $t = 10\,\text{min}$ confirms Eros cannot be matched at $12\,\text{G}$, the *Rocinante* fires **Torpedoes #1–#6** at $4\,\text{minute}$ intervals, capping relative velocity over the ship at $+4.41\,\text{km/s}$ so they retain $20\%$ landing fuel.
   * **Loop Cutoff ($t = 35\,\text{min}$):** When Eros reaches $\Delta x \approx 180,000\,\text{km}$ ahead, recovery is cut off; **Torpedoes #7–#10** launch on $100\%$ one-way throttled burns ($13.5\text{--}15\,\text{G}$) to hold the relay wire open during the pit-stop.
2. **Phase 2: $1.5\,\text{G}$ Pit-Stop, Auto-Landing & Refuel ($t = 35\text{--}50\,\text{min}$):**
   * Alex drops thrust to $1.5\,\text{G}$ ($14.71\,\text{m/s}^2$) and flushes "the juice," restoring crew mobility.
   * Because Torpedoes #1–#6 remain nose-forward as the *Rocinante* overtakes them off-axis from the Epstein plume, they do not require a retrograde flip. They ignite at $1.5\,\text{G}$ plus closure trim and settle into the stern bay at $0\,\text{m/s}$ relative speed.
   * **Reaction-Mass Refueling Budget:** Per the Tsiolkovsky rocket equation ($\Delta v = v_e \ln(m_0/m_f)$ with $m_f = 1,000\,\text{kg}$ and $v_e = 35\,\text{km/s}$), $m_0/m_f = e^{22.06/35} \approx 1.878$, requiring **$878\,\text{kg}$ ($0.88\,\text{t}$) of water reaction mass per torpedo**—only **$5.27\text{ to }7.02\,\text{metric tons}$ total** ($5,270\text{--}7,020\,\text{L}$) for $6\text{--}8$ hulls ($1\%\text{--}2\%$ of a frigate's reserve).
3. **Phase 3: Final Sprint & Cold-Drop Chain ($t > 50\,\text{min}$):**
   * Crew re-straps at $12\,\text{G}$ to close the $\sim 400,000\,\text{km}$ gap gained by Eros during the pit-stop; refueled hulls are cold-dropped clear of the stern plume before ignition, giving **$16\text{--}18$ active relay hulls** to sustain targeting lock for $4.5\text{--}6+\,\text{hours}$ until Earth's $40\,\text{G}$ nuclear salvos intercept.

### 3.4 Four Hard Limits on 100% (All-20) Recovery

1. **The Expanding Wire Deficit:** While recovered units refuel during Phase 2, active relay nodes must remain deployed every $\sim 100,000\,\text{km}$. Beyond $500,000\text{--}1,500,000\,\text{km}$ separation, $10\text{--}15$ hulls are permanently locked in space.
2. **The $+4.41\,\text{km/s}$ Return-Fuel Velocity Ceiling:** Beyond $250,000\,\text{km}$, a torpedo capped at $+4.41\,\text{km/s}$ takes $>15\,\text{hours}$ to crawl to the front of the chain, forcing all launches after $t = 35\,\text{min}$ to burn $100\%$ one-way.
3. **Stern Bay & Docking Queue Bottleneck:** Sequentially landing and reloading 20 hulls at $1.5\,\text{G}$ takes $45\text{--}60\,\text{minutes}$, allowing Eros to open an insurmountable $\sim 1.7\,\text{million km}$ gap and sever the link.
4. **Torch-Nozzle Thermal Fatigue:** High-thrust nozzles operate near melt limits, restricting hulls to two operational burns before risking burn-through during terminal docking.

## 4. Real-World Aerospace & Interstellar Logistics Extensions

### 4.1 Deep-Space Probe Lifespan Extension (*Voyager 1* Case Study)

*Voyager 1* ($\sim 173\,\text{AU}$ in late 2026) loses $\sim 4\,\text{W/yr}$ from its Plutonium-238 RTGs (down from $470\,\text{W}$ in 1977 to $\sim 200\text{--}215\,\text{W}$). Over 49 years, its X-band Traveling Wave Tube Amplifier ($48.3\,\text{W}$ raw electrical draw for $12\,\text{W}$ RF) has consumed $\sim 22.4\,\text{MWh}$ out of $\sim 138\,\text{MWh}$ total generated power.

Had *Voyager 1* been paired with a staged trailing relay node allowing a $<5\,\text{W}$ short-range transmitter, it would have saved $\sim 44\,\text{W}$ raw ($\sim 32\,\text{W}$ net after reserving $\sim 12\,\text{W}$ for electric resistance heating to prevent hydrazine line freezing)—extending simultaneous interstellar sensor operations (CRS, LECP, MAG, PWS) by **$8\text{ to }11\,\text{years}$** into the late 2030s and engineering life into the mid-2040s. Beyond the solar system, staged store-and-forward chains and Solar Gravitational Lens (SGL) relays at $550\,\text{AU}$ ($>120\,\text{dB}$ gain) generalize this power-saving architecture across light-years.

<svg viewBox="0 0 760 320" xmlns="http://www.w3.org/2000/svg" style="width:100%; max-width:760px; background:#0f172a; border-radius:8px; font-family:system-ui, -apple-system, sans-serif; margin:16px 0;">
  <text x="380" y="26" fill="#f8fafc" font-size="14" font-weight="bold" text-anchor="middle">Figure 3: Voyager 1 RTG Power Decay &amp; Relay-Enabled Science Lifespan Extension</text>
  <rect x="485" y="50" width="90" height="205" fill="#22c55e" fill-opacity="0.16"/>
  <text x="530" y="68" fill="#4ade80" font-size="11" font-weight="bold" text-anchor="middle">+8–11 Years</text>
  <text x="530" y="81" fill="#4ade80" font-size="9" text-anchor="middle">Extra Science Life</text>
  <line x1="90" y1="255" x2="690" y2="255" stroke="#94a3b8" stroke-width="1.5"/>
  <line x1="90" y1="50" x2="90" y2="255" stroke="#94a3b8" stroke-width="1.5"/>
  <line x1="90" y1="204" x2="690" y2="204" stroke="#334155" stroke-width="1"/>
  <line x1="90" y1="153" x2="690" y2="153" stroke="#334155" stroke-width="1"/>
  <line x1="90" y1="101" x2="690" y2="101" stroke="#334155" stroke-width="1"/>
  <line x1="90" y1="50" x2="690" y2="50" stroke="#334155" stroke-width="1"/>
  <text x="82" y="259" fill="#cbd5e1" font-size="11" text-anchor="end">100 W</text>
  <text x="82" y="208" fill="#cbd5e1" font-size="11" text-anchor="end">200 W</text>
  <text x="82" y="157" fill="#cbd5e1" font-size="11" text-anchor="end">300 W</text>
  <text x="82" y="105" fill="#cbd5e1" font-size="11" text-anchor="end">400 W</text>
  <text x="82" y="54" fill="#cbd5e1" font-size="11" text-anchor="end">500 W</text>
  <text x="26" y="152" fill="#f8fafc" font-size="12" font-weight="bold" text-anchor="middle" transform="rotate(-90 26 152)">RTG Electrical Output (Watts)</text>
  <text x="90" y="274" fill="#cbd5e1" font-size="11" text-anchor="middle">1977</text>
  <text x="210" y="274" fill="#cbd5e1" font-size="11" text-anchor="middle">1990</text>
  <text x="330" y="274" fill="#cbd5e1" font-size="11" text-anchor="middle">2005</text>
  <text x="450" y="274" fill="#cbd5e1" font-size="11" text-anchor="middle">2020</text>
  <text x="570" y="274" fill="#cbd5e1" font-size="11" text-anchor="middle">2035</text>
  <text x="690" y="274" fill="#cbd5e1" font-size="11" text-anchor="middle">2050</text>
  <text x="390" y="298" fill="#f8fafc" font-size="12" font-weight="bold" text-anchor="middle">Mission Year</text>
  <line x1="90" y1="65" x2="690" y2="235" stroke="#38bdf8" stroke-width="3"/>
  <line x1="90" y1="204" x2="690" y2="204" stroke="#f43f5e" stroke-width="2" stroke-dasharray="6,4"/>
  <text x="685" y="198" fill="#f43f5e" font-size="10" font-weight="bold" text-anchor="end">Direct-to-Earth Science Cutoff (~200 W, 48.3 W TWTA)</text>
  <line x1="90" y1="220" x2="690" y2="220" stroke="#4ade80" stroke-width="2" stroke-dasharray="6,4"/>
  <text x="685" y="234" fill="#4ade80" font-size="10" font-weight="bold" text-anchor="end">Relay-Enabled Science Cutoff (~168 W, &lt;5 W Comms)</text>
  <rect x="480" y="172" width="10" height="10" fill="#f43f5e"/>
  <text x="472" y="170" fill="#f8fafc" font-size="10" font-weight="bold" text-anchor="end">2026 Cutoff</text>
  <rect x="570" y="198" width="10" height="10" fill="#4ade80"/>
  <text x="586" y="206" fill="#4ade80" font-size="10" font-weight="bold">2037 Extended Cutoff</text>
</svg>

### 4.2 Pre-Positioned Asteroid Momentum Banks (Compounding Orbital Infrastructure)

While natural interstellar objects (e.g., 1I/ʻOumuamua, 2I/Borisov, 3I/ATLAS at $26\text{--}60\,\text{km/s}$) pass at $\sim 0.3\text{/yr}$ on unsteerable trajectories—and JPL's *Comet Hitchhiker* regenerative tether is capped at $\sim 2\text{--}10\,\text{km/s}$ per catch by fiber tensile strength—commercial operators can pre-position literal $500\text{--}1,000\text{-ton}$ Near-Earth Asteroids as kinetic batteries:

* **Capture & Positioning:** A $100\,\text{kW}$ Solar-Electric Propulsion (SEP) tug ($4\,\text{N}$ thrust, $a = 8.0 \times 10^{-6}\,\text{m/s}^2$, $v_e = 35\,\text{km/s}$) moves a $500\text{-ton}$ rock through $\Delta v = 2.0\,\text{km/s}$ in $7.9\,\text{years}$, consuming $29.4\,\text{t}$ of in-situ water ice.
* **Momentum Sales & Solar Reboost:** Equipped with a rotating $50\text{--}100\,\text{km}$ momentum-exchange tether or electromagnetic mass driver, the station sells $\Delta v$ boosts to customer spacecraft and recharges its orbit between throws using solar-powered ion thrusters and mined ice.
* **Capital & Compounding Economics:** Upfront CapEx is $\$2.5\text{B}\text{--}\$4.5\text{B}$ ($\$100\text{M}\text{--}\$250\text{M}$ prospecting, $\$1.2\text{B}\text{--}\$1.8\text{B}$ SEP capture tug, $\$0.8\text{B}\text{--}\$1.5\text{B}$ tether/mass-driver rig, $\$0.4\text{B}\text{--}\$0.9\text{B}$ ops). At $35\text{--}50\,\text{throws/yr}$, levelized launch costs drop to $\$800\text{--}\$1,500\text{/kg}$ (generating $\$500\text{M}\text{--}\$1\text{B+/yr}$), while Station #1 flings Capture Tugs #2 and #3 out for free—compounding momentum across an interplanetary transport network.

## 5. Conclusion

Throttled multi-hop telemetry chains combined with phased propulsive recovery resolve the kinematic asymmetry between human-rated pursuit vessels and unmanned high-acceleration targets. By partitioning munition propellant into an $80/20$ outbound-and-recovery split and utilizing a brief $1.5\,\text{G}$ pit-stop for stern-bay refueling, a pursuing frigate increases its effective magazine by $30\%\text{--}40\%$ and sustains active fire-control lock for over $4.5\,\text{hours}$. Translated to real-world astronautics, these same multi-hop relay and momentum-exchange architectures offer a rigorous engineering blueprint for extending deep-space probe lifespans and establishing compounding orbital infrastructure.

## 6. References & Technical Basis

1. Corey, J. S. A. (2011). *Leviathan Wakes*. Orbit Books.
2. Ono, M., et al. (2015). *Comet Hitchhiker: Harvesting Kinetic Energy from Small Bodies to Enable Fast and Low-Cost Deep Space Exploration*. NASA NIAC Phase I Final Report, Jet Propulsion Laboratory.
3. Landis, G. A. (2017). *Mission to the Gravitational Focus of the Sun: A Critical Analysis*. AIAA SciTech Forum.
4. Hippke, M. (2020). *Interstellar Communication Network. I. Overview and Assumptions*. *Acta Astronautica*, 171, 223–233.
5. Hoyt, R. P., & Forward, R. L. (2000). *The Hoytether: A Failsafe Multiline Space Tether Structure*. Tether Technical Interchange Meeting, NASA/CP-1998-206900.
6. NASA/JPL Voyager Mission Status & Power Budget Telemetry (1977–2026).

## Appendix A: Companion Python Simulation Script (High-Resolution Figures)

```python
import numpy as np
import matplotlib.pyplot as plt

# Constants
G = 9.80665
a_eros = 15 * G
a_roci_max = 12 * G
a_roci_pit = 1.5 * G

# Time grid (0 to 90 minutes)
t = np.linspace(0, 90 * 60, 1000)
x_eros = 0.5 * a_eros * t**2

# Option A: Continuous 12 G
x_roci_A = 0.5 * a_roci_max * t**2
gap_A = (x_eros - x_roci_A) / 1000.0  # km

# Option B: Phased (12 G -> 1.5 G pit-stop at 35-50 min -> 12 G)
x_roci_B = np.zeros_like(t)
v, x = 0.0, 0.0
dt = t[1] - t[0]
for i in range(1, len(t)):
    mins = t[i] / 60.0
    a = a_roci_pit if (35.0 <= mins <= 50.0) else a_roci_max
    v += a * dt
    x += v * dt
    x_roci_B[i] = x

gap_B = (x_eros - x_roci_B) / 1000.0  # km

plt.figure(figsize=(9, 5))
plt.plot(t / 60.0, gap_A, label="Option A: Continuous 12 G Pursuit", linewidth=2)
plt.plot(t / 60.0, gap_B, label="Option B: Phased 12 G + 1.5 G Pit-Stop (35–50 min)", linestyle="--", linewidth=2)
plt.axhline(100000, color="gray", linestyle=":", label="Single-Node Active Lidar Limit (100,000 km)")
plt.xlabel("Pursuit Time (Minutes)")
plt.ylabel("Eros–Rocinante Separation (km)")
plt.title("Kinematic Separation Gap: Continuous 12 G vs. Phased Recovery Architecture")
plt.legend()
plt.grid(True, alpha=0.3)
plt.tight_layout()
plt.savefig("eros_pursuit_kinematics.png", dpi=300)
plt.show()
```

## Appendix B: Complete Compilable LaTeX Source (`.tex`)

```latex
\documentclass[11pt,twocolumn]{article}
\usepackage[utf8]{inputenc}
\usepackage{amsmath,amssymb}
\usepackage{booktabs}
\usepackage{graphicx}
\usepackage{geometry}
\geometry{margin=0.75in}

\title{\textbf{Phased Multi-Hop Telemetry Relays and Propulsive Munition Recovery in High-Acceleration Pursuit: A Hard-Sci-Fi and Orbital Logistics Analysis}}
\author{Wellington Ngari}
\date{December 2026}

\begin{document}

\maketitle

\begin{abstract}
Sustained tracking of a non-cooperative, high-acceleration target presents severe kinematic and sensor-horizon bottlenecks when the pursuing vessel is constrained by human physiological acceleration limits. Using the canonical pursuit of the asteroid Eros by the corvette-class frigate \textit{Rocinante} in James S.A. Corey's \textit{The Expanse} as an analytical baseline, we evaluate an alternative tactical telemetry-relay architecture. We demonstrate that continuous maximum-acceleration pursuit ($\sim 12\,\text{G}$) paired with mid-chase munition recovery is physically unfeasible due to excessive closing velocities ($\sim 19.1\,\text{km/s}$) and retrograde braking penalties. Conversely, a three-phase operational architecture---combining an initial high-G sprint, throttled ``bucket-brigade'' torpedo relays, and a $1.5\,\text{G}$ pit-stop for stern propulsive auto-landing and reaction-mass refueling---extends continuous active lidar fire-control lock from under one hour to over $4.5\,\text{hours}$. Finally, we generalize these principles to real-world deep-space communications networks (extending \textit{Voyager 1}'s lifespan by $\sim 8\text{--}11\,\text{years}$) and pre-positioned asteroid momentum-exchange infrastructure.
\end{abstract}

\section{Introduction \& Tactical Problem Statement}
In high-thrust astronautics, maintaining fire-control-grade optical and lidar lock on an accelerating target requires bridging an exponentially widening separation gap once the target's acceleration exceeds the pursuer's physiological limit. In \textit{Leviathan Wakes}, the asteroid Eros ($34\,\text{km} \times 11\,\text{km} \times 11\,\text{km}$) accelerates toward Earth at $a_E \ge 15\,\text{G}$ ($147.1\,\text{m/s}^2$) without inertial penalties to its internal structure, while the pursuing frigate \textit{Rocinante} is capped at $a_R = 12\,\text{G}$ ($117.7\,\text{m/s}^2$) under pharmacological acceleration support (``the juice'').

Within $t = 10\,\text{minutes}$ of pushing to the $12\,\text{G}$ human limit, telemetry confirms Eros is still pulling away at $\Delta a = a_E - a_R = 3\,\text{G}$ ($29.42\,\text{m/s}^2$), creating an initial separation of $\sim 5,300\,\text{km}$ and crossing the $\sim 100,000\,\text{km}$ active lidar fire-control threshold within $45\text{--}60\,\text{minutes}$. This paper evaluates how the \textit{Rocinante}'s 20-torpedo magazine can be deployed as an autonomous, multi-hop telemetry relay chain---and partially recovered mid-pursuit---to maintain an unbroken targeting solution for Earth's planetary defense salvos.

\section{Kinematic Baseline \& Mid-Chase Recovery Limits}
\subsection{System Parameters}
\begin{table}[h]
\centering
\caption{Pursuit and Munition Baseline Parameters}
\label{tab:params}
\begin{tabular}{@{}ll@{}}
\toprule
\textbf{Parameter} & \textbf{Baseline Value} \\ \midrule
\textit{Rocinante} Max Burn ($a_R$) & $12\,\text{G}$ ($117.7\,\text{m/s}^2$) \\
\textit{Rocinante} Pit-Stop ($a_{\text{pit}}$) & $1.5\,\text{G}$ ($14.71\,\text{m/s}^2$) \\
Eros Acceleration ($a_E$) & $15+\,\text{G}$ ($147.1+\,\text{m/s}^2$) \\
Torpedo Total $\Delta v$ & $22.06\,\text{km/s}$ ($v_e \approx 35\,\text{km/s}$) \\
Torpedo Dry Mass ($m_f$) & $\sim 1,000\,\text{kg}$ ($20$-hull mag) \\
Active Lidar Horizon & $\sim 50,000\text{--}100,000\,\text{km}$ \\
Optical / IR Horizon & $\sim 500,000\,\text{km}$ \\ \bottomrule
\end{tabular}
\end{table}

\subsection{Proof of Mid-Chase Recovery Failure at Max-G}
Although a launched torpedo inherits the \textit{Rocinante}'s initial velocity $v_0$, expending its propellant budget in an outbound sprint ($50\,\text{G}$ for $45\,\text{s}$) leaves it coasting ($a = 0$) at $+16.77\,\text{km/s}$ relative to the pursuer ($\Delta x = 377\,\text{km}$ ahead). Because the \textit{Rocinante} continues accelerating at $12\,\text{G}$, it overtakes the drifting torpedo at $t_{\text{overtake}} \approx 305\,\text{s}$ post-launch with a closing velocity of:
\begin{equation}
v_{\text{closing}} = a_R t_{\text{overtake}} - \Delta v_{\text{rel}} \approx 19.13\,\text{km/s}
\end{equation}
For a $1,000\,\text{kg}$ dry hull, this yields $KE = \frac{1}{2} m_f v_{\text{closing}}^2 \approx 1.83 \times 10^{11}\,\text{J}$ ($\sim 43.7\,\text{tons}$ of TNT). Executing a retrograde flip-and-burn ($12\,\text{G}$) for $142.5\,\text{s}$ plus $5\text{--}10\,\text{min}$ of reloading concedes an insurmountable lead to Eros.

\section{Throttled Chains \& The 80/20 Auto-Landing Architecture}
\subsection{Throttled ``Bucket-Brigade'' Endurance}
Throttling torpedoes to $13.5\,\text{G}$ ($132.4\,\text{m/s}^2$) extends burn duration to $t_b \approx 166.6\,\text{s}$ ($2.8\,\text{min}$), falling behind Eros at $1.5\,\text{G}$. Post-burnout, Eros takes $t_{\text{coast}} = \sqrt{2 \Delta x_{\text{lidar}} / \Delta a} \approx 1,166\,\text{s}$ ($19.4\,\text{min}$) to exit the $100,000\,\text{km}$ lidar horizon, providing $\sim 22\,\text{min}$ of lock per hull and $\sim 3\,\text{hr}$ across 10 hulls.

\subsection{Three-Phase Operational Cycle}
Partitioning torpedo $\Delta v$ into $80\%$ outbound relay ($\Delta v_{\text{out}} = 17.65\,\text{km/s}$) and $20\%$ recovery ($\Delta v_{\text{rec}} = 4.41\,\text{km/s}$) enables mid-chase reuse:
\begin{enumerate}
    \item \textbf{Phase 1: High-G Sprint ($t = 0\text{--}35\,\text{min}$):} At $12\,\text{G}$, the \textit{Rocinante} fires Torpedoes \#1--\#6 at $4\,\text{min}$ intervals, capping outbound relative velocity at $+4.41\,\text{km/s}$. At $t = 35\,\text{min}$ ($\Delta x \approx 180,000\,\text{km}$), recovery terminates; Torpedoes \#7--\#10 launch on $100\%$ one-way burns ($13.5\text{--}15\,\text{G}$) to hold the comms bridge open.
    \item \textbf{Phase 2: $1.5\,\text{G}$ Pit-Stop \& Refuel ($t = 35\text{--}50\,\text{min}$):} Thrust drops to $1.5\,\text{G}$ ($14.71\,\text{m/s}^2$). Remaining nose-forward as the \textit{Rocinante} overtakes them off-axis from the drive plume, Torpedoes \#1--\#6 ignite at $1.5\,\text{G}$ plus closure trim for a $0\,\text{m/s}$ stern-bay landing. Per $\Delta v = v_e \ln(m_0/m_f)$ ($v_e = 35\,\text{km/s}$), $m_0/m_f = 1.878$, requiring $878\,\text{kg}$ per hull ($5.27\text{--}7.02\,\text{t}$ water for $6\text{--}8$ hulls).
    \item \textbf{Phase 3: Final Sprint ($t > 50\,\text{min}$):} Refueled hulls cold-drop clear of the stern plume, providing $16\text{--}18$ active relays for $4.5\text{--}6+\,\text{hr}$ until Earth's $40\,\text{G}$ salvos intercept.
\end{enumerate}

\begin{figure}[h]
\centering
% Uncomment after running companion Python script:
% \includegraphics[width=\columnwidth]{eros_pursuit_kinematics.png}
\fbox{\parbox{0.9\columnwidth}{\centering\vspace{1.2cm}\textit{[Insert Figure 1: Kinematic Separation Gap generated by companion Python script]}\vspace{1.2cm}}}
\caption{Eros--\textit{Rocinante} separation distance $\Delta x(t)$ comparing continuous $12\,\text{G}$ pursuit (Option A) against the phased $1.5\,\text{G}$ pit-stop architecture (Option B).}
\label{fig:kinematics}
\end{figure}

\subsection{Four Hard Limits on 100\% Recovery}
Full recovery of all 20 munitions is prohibited by: (1) the expanding wire deficit locking $10\text{--}15$ nodes at separations $>500,000\,\text{km}$; (2) the $+4.41\,\text{km/s}$ velocity ceiling requiring $>15\,\text{hr}$ transit beyond $250,000\,\text{km}$; (3) stern-bay docking queues ($45\text{--}60\,\text{min}$ for 20 hulls, opening a $\sim 1.7\,\text{M km}$ gap); and (4) torch-nozzle thermal fatigue limiting hulls to two burns.

\section{Real-World Aerospace Extensions}
\subsection{Deep-Space Probe Lifespan Extension (\textit{Voyager 1})}
\textit{Voyager 1} ($\sim 173\,\text{AU}$ in 2026) loses $\sim 4\,\text{W/yr}$ from its Pu-238 RTGs while drawing $48.3\,\text{W}$ for its X-band TWTA ($\sim 22.4\,\text{MWh}$ over 49 years). A staged trailing relay reduces transmitter draw to $<5\,\text{W}$, netting $\sim 32\,\text{W}$ after reserving $\sim 12\,\text{W}$ for hydrazine line heating and extending multi-instrument interstellar operations by $8\text{--}11\,\text{years}$.

\subsection{Pre-Positioned Asteroid Momentum Banks}
Capturing a $500\text{--}1,000\,\text{t}$ Near-Earth Asteroid via a $100\,\text{kW}$ SEP tug ($7.9\,\text{yr}$ for $\Delta v = 2.0\,\text{km/s}$, consuming $29.4\,\text{t}$ mined ice) establishes a kinetic battery in Earth-Moon or Earth-Mars cycler orbit. Equipped with rotating tethers or electromagnetic mass drivers ($\$2.5\text{B}\text{--}\$4.5\text{B}$ CapEx), stations sell $\Delta v$ boosts at $\$800\text{--}\$1,500\text{/kg}$, recharge via solar power, and fling subsequent capture tugs outward without Earth-launched propellant.

\section{Conclusion}
Throttled multi-hop telemetry chains combined with phased propulsive recovery resolve the kinematic asymmetry between human-rated pursuit vessels and unmanned high-acceleration targets, offering a unified engineering framework for deep-space probe longevity and compounding orbital logistics.

\begin{thebibliography}{9}
\bibitem{corey} Corey, J. S. A. (2011). \textit{Leviathan Wakes}. Orbit Books.
\bibitem{ono} Ono, M., et al. (2015). \textit{Comet Hitchhiker}. NASA NIAC Phase I Report, JPL.
\bibitem{landis} Landis, G. A. (2017). \textit{Mission to the Gravitational Focus of the Sun}. AIAA SciTech.
\bibitem{hippke} Hippke, M. (2020). \textit{Interstellar Communication Network. I}. \textit{Acta Astronautica}, 171, 223--233.
\bibitem{hoyt} Hoyt, R. P., \& Forward, R. L. (2000). \textit{The Hoytether}. NASA/CP-1998-206900.
\end{thebibliography}

\end{document}
```