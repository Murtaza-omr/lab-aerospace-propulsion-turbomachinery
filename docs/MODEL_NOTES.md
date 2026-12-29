# LAB 52 — Model Notes / حدود النموذج

**MURTAZA ENGINEERING & TECHNOLOGY LABS** · Developer: MURTAZA · المطور مرتضى / Developer Mortada

Educational only. Not engine design, manufacturing, or safety certification. Not manufacturer data.
تعليمي فقط. ليس تصميم محرك ولا تصنيعاً ولا اعتماد سلامة. ليس بيانات مصنّع.

## Constants / الثوابت
- R = 287.05 J/(kg·K). Cold gas γ=1.4 → cp≈1004.7 J/(kg·K). Hot gas γ=1.333 → cp≈1149.1 J/(kg·K). Constant cp everywhere (labelled simplification; real cp varies with temperature and composition).

## 1. Turbojet/turbofan cycle
- Ram total temperature/pressure from flight Mach and ambient state; inlet recovery multiplies total pressure only.
- Compressor/fan exit temperature from isentropic relation divided by isentropic efficiency. No intercooling, bleed, cooling air, duct losses, or component maps.
- Fuel-air ratio from a burner energy balance with constant cp and burner efficiency on LHV. No dissociation, no burner pressure loss (Pt at turbine inlet = compressor exit Pt — labelled simplification).
- Turbine work balance: turbine specific work (per kg core inlet, exhaust mass 1+f) equals compressor work plus fan work (BPR × fan specific work). No shaft mechanical loss, no accessory load, single spool equivalent.
- Separate core/fan nozzles, each checked for choking against ambient pressure. When choked, exit Mach is 1, exit pressure exceeds ambient, and pressure thrust uses exit area from continuity at the computed jet velocity. Nozzle efficiency multiplies jet kinetic energy (velocity scaled by √η). No convergent-divergent expansion beyond the choked plane, no installation drag.
- Specific thrust is per kg/s of total inlet flow (core + bypass). TSFC in mg/(N·s). Thermal efficiency is defined consistently as (useful thrust power + wake kinetic-energy rate)/(fuel chemical power); propulsive efficiency as useful/(useful + wake KE rate); overall = thermal × propulsive = thrust power / fuel power. Pressure-thrust work is included through total thrust in "useful".
- Guards: TIT must exceed T₃ by >30 K; 0<f≤0.12; turbine exit T₅ must exceed ambient; Pt₅ must exceed ambient; net specific thrust must be positive. Violations show bilingual messages and clear the section.

## 2. Axial stage triangles
- Angles measured from axial; constant axial velocity Ca and blade speed U across the stage (mean-line, labelled simplification). No radial variation, incidence/deviation models, or loss correlations beyond the entered polytropic efficiency.
- Euler work w=U(Cθ₂−Cθ₁) for a compressor; turbine mode extracts U(Cθ₁−Cθ₂) with hot-gas cp.
- Reaction R=1−(Cθ₁+Cθ₂)/(2U) (constant-Ca form). De Haller W₂/W₁. Lieblein diffusion factor DF=1−W₂/W₁+|ΔCθ|/(2σW₁) with user solidity σ.
- Stage pressure ratio from polytropic efficiency: PR=(T₀₂/T₀₁)^(γ·η_p/(γ−1)) for a compressor; turbine expansion ratio=(T₀₁/T₀₂)^(γ/((γ−1)·η_p)) — note the reciprocal η_p placement. Educational mean-line estimate only.

## 3. Centrifugal compressor
- Tip speed U₂=πDN/60. Stodola slip factor μ=1−(π/Z)·cos(β_backsweep) with backsweep measured from radial (this convention is stated in the UI; other texts measure from tangential).
- Cθ₂=μU₂−Cr₂·tan(backsweep), Cr₂=φU₂ from the user flow coefficient. No inlet pre-whirl, no inducer, no recirculation or leakage.
- Pressure ratio from work input and isentropic efficiency. Diffuser recovery is a labelled simplification: P₃=P₂+Cp(Pt₂−P₂) with user Cp and P₂ from the isentropic total-to-static relation at impeller exit. No diffuser geometry or Mach-dependent loss.

## 4. Actuator disk
- Ideal momentum theory: uniform induced velocity, no blade profile loss, no wake rotation, incompressible, no tip loss, no ground effect. Real propellers/fans perform worse.
- Thrust mode: vi from T=2ρA(V₀+vi)vi; shaft power is user-entered and checked against ideal power (warning if below ideal — impossible). Power mode treats entered power as ideal available power, so computed thrust is an upper bound; solved by bisection (hover V₀=0 uses the closed form).
- Figure of merit here is P_ideal/P_shaft at the entered condition; a separate hover-equivalent FM=T^1.5/(√(2ρA)·P_shaft) is shown labelled. Advance ratio J=V₀/(nD); helical tip Mach uses √(V₀²+(πDn)²)/a with user speed of sound. Tip Mach ≥1 warns the incompressible model is invalid.

## 5. Combustion
- Generic fuel C_xH_yO_z, complete combustion to CO₂ + H₂O, dry air with N₂/O₂=3.76 mol/mol, atomic weights C=12.011, H=1.008, O=15.999, N=14.0065 (via N₂=28.013), O₂=31.998.
- Stoichiometric O₂=x+y/4−z/2 per mol fuel; AFR_st from air/fuel mass; φ=AFR_st/AFR_actual.
- Adiabatic flame temperature approximation: T_ad=T_reactants+η·LHV/((AFR+1)·cp_products) with user constant product cp. No dissociation, no temperature-dependent cp, no heat loss beyond η, no NOx/CO chemistry. Real flame temperatures are lower, especially near stoichiometric. φ>1 (fuel-rich) is rejected because complete combustion does not apply.
- CO₂ factor assumes all fuel carbon becomes CO₂.

## 6. Isentropic nozzle
- Generic educational gas dynamics only — not a nozzle design tool. Ideal gas, constant user γ and R, isentropic relations.
- Exit Mach to back pressure from the isentropic pressure relation; choking when Pb ≤ subsonic-branch exit pressure (first critical back pressure; reduces to Pt/Pb ≥ ((γ+1)/2)^(γ/(γ−1)) at Ae/At=1).
- A/A* branches (subsonic and supersonic) for the entered Ae/At are solved by bisection on the isentropic area-Mach relation; the selected branch sets Pe, Te, Ve.
- Mass flow: choked formula at throat area when choked; otherwise the compressible mass-flux relation at exit area with exit Mach to back pressure, and Pe/Ve/Cf use that actual unchoked exit state. In the choked regime Pe/Ve/Cf use the selected isentropic branch, with warnings when that branch is unattainable (subsonic branch below its Pe, or back pressure above shock-at-exit for the supersonic branch).
- Thrust coefficient Cf=[ṁVe+(Pe−Pb)Ae]/(Pt·At). No boundary-layer, divergence, or two-phase losses.

## 7. Steam Rankine
- All h/s values are user-entered from real steam tables. The lab contains no steam tables and computes no water/steam properties. Defaults are illustrative textbook-style numbers, not a specific plant.
- Turbine exit h₂=h₁−η_t(h₁−h₂s); pump work w_p=v₃(P_boiler−P_condenser)/η_p (incompressible liquid, v₃ user-entered); h₄=h₃+w_p.
- Optional reheat: HP exit is h₂ as above (enter h₂s at reheat pressure), reheat to user h_b, LP exit from user isentropic h with the same turbine efficiency; heat input adds (h_b−h₂).
- Checks: s₂≥s₁ (adiabatic turbine second law), enthalpy ordering, positive net work and heat input, efficiency <100%. Specific steam consumption =3600/w_net kg/kWh. Condenser duty from target power. No generator/mechanical losses, no feedwater heaters, no pressure drops.

## 8. Compressor-map CSV
- Strict parser: exact header `corrected_flow_kg_s,pressure_ratio` (optional BOM, CRLF/LF, blank lines ignored with physical line numbers reported). Finite decimal numbers only (hex/binary/formula/text rejected), flow and pressure ratio strictly positive, duplicate corrected flow rejected, max 5000 data rows, 2MB, flow ≤1e6 kg/s, pressure ratio ≤1000, at least 3 rows, cells ≤32 chars. No silent normalisation, sorting, or unit conversion. Uploaded filename is shown via textContent only (XSS-safe).
- Quadratic least-squares fit PR=a·x²+b·x+c by centred/scaled normal equations with partial pivoting and a finiteness check; R² reported. A quadratic is a smoothing approximation, not a physical map model; extrapolation outside the data range is unreliable.
- Surge margin is a labelled approximation: (PR_fit at operating corrected flow / PR_operating − 1)×100%, treating the fitted curve as an estimated surge boundary at the same corrected flow. It is not a measured surge line and must not be used for operability decisions.
- Built-in sample: synthetic, generated in-browser with a fixed seed (LCG, seed 52) from PR=32−0.010(x−34)² plus seeded noise, labelled synthetic in UI and in export source fields. Editing the text after analysis invalidates results until re-analysis; analysing the unedited sample keeps the synthetic label.

## Export
- CSV/JSON include entered inputs and displayed results with units and source labels (user input / computed / synthetic sample / user CSV). Invalid sections export with an explicit invalid marker and no stale results. CSV cells are formula-injection-safe (leading =, +, −, @, tab, CR in text cells are prefixed); numeric values, including negatives, stay numeric.

## Sabouna AI
- Recognised lab questions (keyword-matched: thrust, stage, map, etc.) are answered locally in the browser from live computed values and are not sent to the server; unmatched questions are treated as general and sent; local Q&A is not included in the history sent with general questions. General questions POST {message, project, lang, history≤10 entries (≤5 general exchanges)} to the Sabouna site assistant endpoint; failures show an honest bilingual message. There is never an API-key field.
