# Rocinante Explorer

![Rocinante Explorer, Nav and Tactical: radar with satellite contacts, contact analysis, velocity history and the solar-system view (lab copy, invented data)](assets/rocinante-explorer-nav-and-tactical.png)

*Prototype preview; ship systems are simulated.*

> **About the screenshots:** they come from a lab copy. The satellites, crew, launches and space weather in them are invented as well; connected to its feeds, the deck shows the real ones.

Rocinante Explorer is a browser command deck for a fictional corvette-class ship that mixes two kinds of data: simulated ship systems and real space observations. When the feeds are connected, the radar contacts are real satellites, the navigation position is the International Space Station propagated from its orbital elements, the crew list is the people currently in space, and the log and gauges carry NOAA space-weather and launch information. Everything about the ship itself is generated for the experience, and the interface keeps the two apart.

## Tech stack

| Layer | Technologies |
|---|---|
| Interface | React 18, JavaScript, HTML and CSS with Tailwind utility classes |
| Charts and icons | Recharts, SVG drawing and Lucide icons |
| Orbit maths | satellite.js, which propagates two-line element sets with SGP4 |
| Data | Five JSON feeds (orbital elements, people in space, space weather, launches, near-Earth objects) delivered by the host page or fetched from the site's REST endpoints |
| Build | Vite |

## Nav and Tactical

The first of three sections is the navigation picture. A sensor grid plots contacts on a radar with a 1,000 km range; with the satellite feed connected these are the real satellites that orbit lower than that, up to 120 of them sorted by altitude. Contact Analysis describes the selected object, Velocity History charts the ship's speed, and a solar-system view with inbound markers for up to eight near-Earth objects gives the wide picture. The navigation fix follows the real ISS, recomputed every two seconds from its orbital elements.

## Space data in the deck

Real observations appear in context. Launch Watch shows the next upcoming launch with its name, a T-minus countdown, the vehicle and the pad, and the next three launch times are added to the log. A radar of space-weather indicators includes the X-ray class and an aurora score, and the Kp index is marked NOAA live. The crew roster lists the real people in space with their craft and the days they have been aboard. NOAA advisories and launch times feed the system log. The feeds are read when the page opens, and without the satellite feed the radar falls back to simulated contacts on a 100,000 km scale, and without the roster the crew panel lists the fictional crew.

## Ship and Crew

The second section holds the fictional vessel: Propulsion Systems and the Epstein Drive Core, Weapons Status, Life Support with pressure, cabin temperature and water recycling, Shield Grid Status and a Shield Integrity Map, Power Distribution, a Hull Schematic, a Deck Plan, Crew Vitals and G-Load with a vitals history, and a Duty Schedule of three watches. These readings are generated and animated for exploration and entertainment.

![Rocinante Explorer, Ship and Crew: propulsion, drive core, weapons, life support, shields, power, hull schematic, deck plan and crew vitals (lab copy, invented data)](assets/rocinante-explorer-ship-and-crew.png)

## Comms and Sensors

The third section covers Radio Channels with five named channels from fleet comms to a distress beacon, a Satellite Uplink, an Antenna Array, EM Spectrum Analysis, Advanced Sensors and a Sensor Sweep Log. A fullscreen control on the main panels opens them larger. The radio and sensor displays are part of the simulation and carry no real signals.

![Rocinante Explorer, Comms and Sensors: radio channels, satellite uplink, antenna array, spectrum analysis and sensor sweep log (lab copy, invented data)](assets/rocinante-explorer-comms-and-sensors.png)

## Real and simulated, side by side

Live data carries a marker (the radar range line shows live, the Kp index shows NOAA live and the roster is titled Live Roster). Contacts, the ISS fix, the crew roster, space weather, launches and near-Earth objects come from the feeds, while reactor, drive, shields, weapons and life support belong to the fictional ship. The result is a command deck that is a plausible place to look at real orbital activity without presenting the ship as a real spacecraft.

---

Private implementation: [roci](https://github.com/logicencoder/roci)

See [REPOS.md](REPOS.md) for related project links.

**[Logic Encoder](https://logicencoder.com)** · [GitHub](https://github.com/logicencoder) · [Contact](https://logicencoder.com/contact/)
