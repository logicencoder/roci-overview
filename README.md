# Rocinante Explorer

![Rocinante Explorer, Nav and Tactical: radar with satellite contacts, contact analysis, velocity history and the solar-system view (lab copy, invented data)](assets/rocinante-explorer-nav-and-tactical.png)

*Prototype preview; ship systems are simulated.*

I built this to show a visual style that I can use in my other applications too: dense, instrument-like panels, 3D scenes and data that keep moving. That was the reason for it, and a fictional spaceship was a good place to do it.

Rocinante Explorer is a command deck of a made-up ship that mixes in the real sky. When its feeds are connected, the radar contacts are real satellites, the position is that of the International Space Station, the crew list is the people who are in space right now, and the log and gauges carry space weather from NOAA and rocket launches. Everything about the ship itself is invented, and the deck keeps the two apart.

> **About the screenshots:** they come from a lab copy with invented data. Connected to its feeds, the deck shows real satellites, launches and space weather.

## Tech stack

| Layer | Technologies |
|---|---|
| Interface | React 18, JavaScript, HTML and CSS with Tailwind utility classes |
| Charts and icons | Recharts, SVG drawing and Lucide icons |
| Orbit maths | satellite.js |
| Data | Orbital elements, people in space, space weather, launches, near-Earth objects |
| Build | Vite |

## Nav and Tactical

The first of the three sections answers where you are and what is around you. The radar reaches 1,000 km, and with the satellite feed connected the dots on it are real satellites that fly lower than that, up to 120 of them sorted by altitude. Pick one and Contact Analysis tells you more about it. Velocity History draws the speed of the ship, and in the view of the solar system up to eight near-Earth objects are marked on their way in.

The position of the ship is not made up either. It follows the real International Space Station and is calculated again every two seconds from its orbital elements.

## Space data in the deck

Here real space comes into a fictional cockpit. Launch Watch counts down to the next rocket launch and shows its name, the vehicle and the pad, and the times of the next three launches are written to the log. The space-weather gauges show the X-ray class, an aurora score and the Kp index, marked NOAA live. In the crew list are the people who are really in space, their craft and how many days they have been there. NOAA advisories come into the system log too.

The feeds are read when you open the page. It works without them as well: the radar falls back to simulated contacts on a scale of 100,000 km and the crew panel lists the invented crew.

## Ship and Crew

The second section is the ship itself, and here everything is fiction. There are Propulsion Systems with the Epstein Drive Core, Weapons Status, Life Support with pressure, cabin temperature and water recycling, Shield Grid Status with a Shield Integrity Map, Power Distribution, a Hull Schematic and a Deck Plan. The crew has its Crew Vitals and G-Load with a history, and a Duty Schedule in three watches. The values are generated and they move, so you can wander around and enjoy it.

![Rocinante Explorer, Ship and Crew: propulsion, drive core, weapons, life support, shields, power, hull schematic, deck plan and crew vitals (lab copy, invented data)](assets/rocinante-explorer-ship-and-crew.png)

## Comms and Sensors

The third section is for listening. It has Radio Channels with five named channels, from fleet comms to a distress beacon, a Satellite Uplink, an Antenna Array, EM Spectrum Analysis, Advanced Sensors and a Sensor Sweep Log. The main panels can be opened over the full screen. It is all part of the simulation, no real signal is received here.

![Rocinante Explorer, Comms and Sensors: radio channels, satellite uplink, antenna array, spectrum analysis and sensor sweep log (lab copy, invented data)](assets/rocinante-explorer-comms-and-sensors.png)

## Real and simulated data

You should always know what is real, so live data are marked: the range line on the radar says live, the Kp index says NOAA live and the crew list is titled Live Roster. The contacts, the position of the ISS, the crew, space weather, launches and near-Earth objects come from the feeds. The reactor, drive, shields, weapons and life support belong to the invented ship. You can watch what is really going on in orbit, and nothing pretends that the ship exists.

---

Private implementation: [roci](https://github.com/logicencoder/roci)

See [REPOS.md](REPOS.md) for related project links.

**[Logic Encoder](https://logicencoder.com)** · [GitHub](https://github.com/logicencoder) · [Contact](https://logicencoder.com/contact/)
