# Rocket Launch Simulator

**Live site:** [neilbeckwith.github.io/rocket-launch-simulator](https://neilbeckwith.github.io/rocket-launch-simulator/)

An illustrative, interactive two-stage orbital rocket simulator: propulsion chemistry, stage masses and separation, gravity turn, Mach-dependent drag, max-Q throttling, coast to apogee, and circularization. The flight is shown in a 3D view by default (curved Earth, atmosphere shells, drag to orbit the camera, altitude exaggerated 2.2× and stated on-canvas) with a 2D profile view one tap away. Educational model only; not a design, guidance, or flight tool.

A companion [quiz](https://neilbeckwith.github.io/rocket-launch-simulator/quiz.html) asks 10 questions drawn from the simulator's default flight, each with an explanation and source.

## What you can change

- Chemistry and propulsion: propellant combination, vacuum specific impulse, mixture ratio, stage 1 and stage 2 thrust. Specific impulse rises from its sea-level to vacuum value as ambient pressure falls. Solid stages cannot throttle, shut down, or restart.
- Vehicle: payload, stage 1 and stage 2 propellant and dry masses, subsonic drag coefficient, and diameter.
- Flight and environment: gravity-turn aggressiveness, target orbit altitude, and wind speed.

## Model

The flight is integrated live in two dimensions around a spherical Earth with a fourth-order Runge-Kutta integrator at a 0.1 s time step:

- Two-stage Tsiolkovsky delta-v capability, with stage 1 dry mass dropped at separation
- Mass flow from vacuum thrust and specific impulse; thrust varies with ambient pressure
- Gravity varying with altitude, layered U.S. Standard Atmosphere density and temperature fit, Mach-dependent drag coefficient with transonic rise
- Smooth pitch programme with angle-of-attack limits, 4.5 g acceleration cap, and max-Q throttle bucket for liquid engines
- Stage 2 shutdown at predicted target apogee, coast to apogee, horizontal circularization burn
- Gravity, drag, and steering losses integrated separately
- True gravity turn: vertical liftoff, a small pitch kick, then thrust along the velocity vector, so pitch is about 78° at T+30 s, 27° at T+129 s, and the flight-path angle about 24° at separation
- 3D view (default) and 2D profile view of the same integrated flight, with pitch and flight-path readouts; linear altitude and downrange scales in 2D, labelled axes and event markers, rocket enlarged, not to scale

Defaults are Falcon 9 class, not a replica: 3.7 m diameter, about 475 t liftoff mass, 14 t payload, about 7.6 MN sea-level stage 1 thrust, 981 kN vacuum stage 2 thrust, 300 km target. Default flight: liftoff thrust-to-weight 1.56, max-Q 33 kPa at 11 km, separation T+148 s at 84 km, insertion T+1,263 s into about 299 × 301 km.

Not modelled: Earth rotation, launch-site latitude, lift, gusts, nozzle flow separation, propellant residuals, recovery reserves, structural flexibility.

## Sources

Fédération Aéronautique Internationale. (n.d.). *The Kármán line*. https://www.fai.org/page/karman-line

Humble, R. W., Henry, G. N., & Larson, W. J. (1995). *Space propulsion analysis and design*. McGraw-Hill.

National Oceanic and Atmospheric Administration, National Aeronautics and Space Administration, & United States Air Force. (1976). *U.S. standard atmosphere, 1976* (NOAA-S/T 76-1562). U.S. Government Printing Office.

SpaceX. (n.d.). *Falcon 9*. https://www.spacex.com/vehicles/falcon-9

Sutton, G. P., & Biblarz, O. (2017). *Rocket propulsion elements* (9th ed.). Wiley.

Wertz, J. R., Everett, D. F., & Puschell, J. J. (Eds.). (2011). *Space mission engineering: The new SMAD*. Microcosm Press.
