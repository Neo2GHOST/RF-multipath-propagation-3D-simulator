> 🆕 **New extended version: [RF Multipath Propagation 3D Simulator v2](https://github.com/Neo2GHOST/RF-multipath-propagation-3D-simulator-v2)** — a 4× bigger city, 8 propagation types, each with its own colour and equation (Fresnel, UTD, double diffraction, scattering), 6 levels of detail and a choice of frequency. [▶ Run v2 in your browser](https://neo2ghost.github.io/RF-multipath-propagation-3D-simulator-v2/)

# RF Multipath Propagation 3D Simulator — see how radio waves bounce through a city

An interactive **3D simulator of multipath radio propagation** in a small city: a **stationary transmitter (TX) on a
tower** and a **receiver (RX) in a car** driving through the streets. While the car moves, the simulator traces the
direct path, the reflections from building walls and the diffraction over building edges, and shows live how the
delayed copies of the signal add up at the receiving antenna, which causes the familiar **multipath fading**.

### ▶ [Run the simulator in your browser](https://neo2ghost.github.io/RF-multipath-propagation-3D-simulator/)

It was made, in simplified form, as a teaching aid for my students of **Radio Electronics** and **Radio Technology**
at VŠB – Technical University of Ostrava.

![Simulator view: the car (RX) in a street with the radio paths drawn, live graphs on the right](docs/images/screenshot-car-street.jpg)

<sub>The car with the receiving antenna in a street. Coloured lines are the radio paths from the transmitter
(direct, reflected, diffracted). The panel on the right shows the phase of every path, their sum, the RSSI history and
the path delays.</sub>

## What you can see

- **The 3D city scene** with buildings, windows, the transmitter tower and the car on its route.
- **Every radio path drawn in 3D:** the direct line TX–RX, **indirect paths via reflections** from walls
  (TX → wall → RX) and **knife-edge diffraction** over building edges. The opacity of each path follows its received
  level, so strong paths are bright and weak paths fade out.
- **Live graphs** (bilingual labels, Czech and English):
  1. **Phase shift of the delayed radio signals at the receiver.** Each path arrives with a different phase.
  2. **Sum of the phase-shifted signals at the receiving antenna.** Constructive and destructive interference.
  3. **RSSI amplitude history.** The fading pattern as the car drives: deep fades where the paths cancel out.
  4. **Time delay of the incoming signals at the receiver.** Each path is longer than the direct one.
  5. **Sum of the delayed signals in time at the receiving antenna.**
- **Table of paths and levels:** for every path its type, length (m), distance travelled through buildings (m),
  reflection loss (dB), diffraction loss (dB) and the resulting RSSI (dBm).
- **Click any object** to get information about it.

![Reflection from a wall: the paths from the tower bounce off the highlighted building towards the car](docs/images/screenshot-reflection-building.jpg)

<sub>A reflection: the highlighted wall (magenta) reflects the transmitter's signal towards the car. Note how the summed
signal (yellow graph) fluctuates as the car moves.</sub>

## Radio model (simplified)

| Parameter | Value / method |
|---|---|
| Transmitter | 30 dBm, 100 MHz |
| Free-space path loss | FSPL = 32.45 + 20·log₁₀(f [MHz]) + 20·log₁₀(d [km]) dB, over the total length of each path |
| Penetration through buildings | specific attenuation in dB per metre of building crossed |
| Reflections | Fresnel reflection coefficient, −10·log₁₀\|R⊥\|², from the grazing angle and the surface permittivity |
| Diffraction | knife-edge diffraction over building edges (ITU-R P.526), at most one edge per path |
| Received level | RSSI = P_TX − FSPL − building loss − reflection loss − diffraction loss |
| Display range | RSSI min / max set the colour scale of the paths (default −100 … −50 dBm) |

The model is deliberately simplified for teaching: it shows the principle of multipath propagation, phase
interference and fading, and it is not a planning tool.

## How to run it

**Online:** just open **https://neo2ghost.github.io/RF-multipath-propagation-3D-simulator/** (the 12 MB page takes a few seconds to load).

**Offline:** no installation is needed. **Download [`RF-multipath-propagation.html`](RF-multipath-propagation.html)** (about 12 MB;
the 3D scene and the [three.js](https://threejs.org) library are embedded) and open it in a current web browser
(Chrome, Edge or Firefox). It works offline.

The simulation starts with an **intro**: a pre-set camera flight while the car drives its route. After the intro the
scene runs in a loop and the camera is yours.

### Controls

| Key / mouse | Action |
|---|---|
| Mouse drag | look around |
| Mouse wheel | zoom |
| `W` `A` `S` `D` | move through the scene |
| `E` / `Q` | up / down |
| `Shift` | move faster |
| `Space` | pause (the camera stays free) |
| `←` / `→` | step frame by frame (`Shift` = ±10 frames) |
| Click | information about the object |
| `R` | reset the camera |
| `C` | show / hide the radio paths |
| `T` | show / hide the indirect (reflected) paths |
| `G` | grid |
| `S` | side panel |
| `H` | help |

## Ideas for students

- Find places along the route where the **RSSI drops sharply**. Which paths cancel each other there, and why?
- Compare the **path delays** with the **phase graph**: what path-length difference gives a phase shift of 180° at 100 MHz?
- Watch what happens when the **direct path is blocked** by a building and only reflections and diffraction remain.
- Pause the simulation and step frame by frame through a deep fade.

## Pro studenty (česky)

Interaktivní 3D simulátor vícecestného šíření rádiového signálu ve městě. Vysílač (TX) je na věži, přijímač (RX)
v jedoucím autě. Simulátor ukazuje přímou cestu, odrazy od stěn budov a ohyb přes hrany budov. Živé grafy ukazují
fázový posun, součet signálů na anténě, historii RSSI (únik signálu) a zpoždění jednotlivých cest. Stačí stáhnout soubor
`RF-multipath-propagation.html` a otevřít ho v prohlížeči, nic se neinstaluje, nebo ho spustit rovnou online: https://neo2ghost.github.io/RF-multipath-propagation-3D-simulator/

## Author

Created by **Martin Tomis** + AI
Katedra telekomunikační techniky (Department of Telecommunications), FEI, VŠB – Technical University of Ostrava

## License

[MIT](LICENSE). The embedded [three.js](https://threejs.org) library is under its own MIT license.
