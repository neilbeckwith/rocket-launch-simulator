# Rocket Launch Simulator

**Live site:** [neilbeckwith.github.io/rocket-launch-simulator](https://neilbeckwith.github.io/rocket-launch-simulator/)

An illustrative, interactive simulator of an orbital rocket launch: propulsion chemistry, vehicle masses, gravity turn, atmospheric drag, max-Q, coast to apogee, and a circularization burn. Educational model only; not a design, guidance, or flight tool.

A companion [quiz](https://neilbeckwith.github.io/rocket-launch-simulator/quiz.html) asks 10 questions drawn from the simulator's default flight, each with an explanation and source.

## What you can change

- Chemistry and propulsion: propellant combination (LOX/RP-1, LOX/LH2, LOX/CH4, solid APCP) with sourced specific impulse ranges, specific impulse, mixture ratio, and engine thrust. A solid motor cannot throttle, shut down, or restart, so it burns to depletion with no circularization burn.
- Vehicle: payload mass, propellant mass, dry (structure) mass, drag coefficient, and frontal area.
- Flight and environment: gravity-turn aggressiveness, target orbit altitude, and wind speed.

## Model

The flight is integrated live in two dimensions around a spherical Earth with a fourth-order Runge–Kutta integrator at a 0.25 s time step. It states its equations in the app:

- Tsiolkovsky rocket equation for delta-v capability
- Mass flow from thrust and specific impulse, exhaust velocity, and a 5 g throttle cap for liquid engines (illustrative)
- Gravity varying with altitude, exponential atmosphere with an 8.5 km scale height, and quadratic drag
- Gravity-turn steering, main engine cutoff when predicted apogee reaches the target, coast to apogee, then a horizontal circularization burn
- Gravity and drag losses integrated from the flight, compared against delta-v capability

The vehicle is a single equivalent stage; the benefit of staging is folded into the dry mass slider, which is the model's largest simplification. Other stated simplifications: flight-average specific impulse, an illustrative mixture-ratio falloff, no Earth rotation or launch-site latitude, and an illustrative 60 kPa structural warning threshold for max-Q.

Defaults resemble a medium orbital launcher (LOX/RP-1, 335 s, 2,300 kN, 140 t propellant, 2 t payload, 300 km target) and reach orbit with a small propellant margin.

## Sources

Fédération Aéronautique Internationale. (n.d.). *The Kármán line*. https://www.fai.org/page/karman-line

Humble, R. W., Henry, G. N., & Larson, W. J. (1995). *Space propulsion analysis and design*. McGraw-Hill.

National Oceanic and Atmospheric Administration, National Aeronautics and Space Administration, & United States Air Force. (1976). *U.S. standard atmosphere, 1976* (NOAA-S/T 76-1562). U.S. Government Printing Office.

Sutton, G. P., & Biblarz, O. (2017). *Rocket propulsion elements* (9th ed.). Wiley.

Wertz, J. R., Everett, D. F., & Puschell, J. J. (Eds.). (2011). *Space mission engineering: The new SMAD*. Microcosm Press.
