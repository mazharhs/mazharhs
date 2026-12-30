<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/hero-dark.svg">
  <img src="assets/hero-light.svg" width="100%" alt="Mazhar Hussain, Battery Modeling Engineer, Ph.D., IIT Patna. In between sea and sky.">
</picture>

<p align="center">
  <a href="https://mazharhs.github.io"><b>Website</b></a> &nbsp;·&nbsp;
  <a href="https://in.linkedin.com/in/mazhar-h">LinkedIn</a> &nbsp;·&nbsp;
  <a href="https://scholar.google.com/citations?user=23cbE5QAAAAJ&hl=en">Scholar</a> &nbsp;·&nbsp;
  <a href="https://orcid.org/0000-0003-4173-4599">ORCID</a> &nbsp;·&nbsp;
  <a href="mailto:munnavar016@gmail.com">Email</a>
</p>

A lithium-ion cell is happiest in a narrow band of temperature. Too hot and it ages; too uneven and the whole pack fails early. **I work to hold that band**: modeling how heat is born inside a cell, designing the cooling that carries it away, and building the algorithms that estimate its charge and health.

Most recently I was a Battery Modeling Engineer at SmartHelio, working on Kalman-filter SOC estimation and SOH and fault models for grid storage. Before that came a Ph.D. at IIT Patna, where I built the test rig for an ANRF-funded project on battery cooling for EVs.

## Ways to cool a battery

| Carry the heat out through | Published in |
| :-- | :-- |
| **A bath**: LTO cells immersed in channelled dielectric fluid | [Energy Conversion and Management, 2024](https://www.sciencedirect.com/science/article/pii/S0196890424005855) |
| **A cold plate**: nanofluid running between pouch cells | [Int. Comm. in Heat and Mass Transfer, 2024](https://www.sciencedirect.com/science/article/pii/S0735193324008418) |
| **A material that melts**: cells encased in phase-change material | [Journal of Energy Storage, 2023](https://www.sciencedirect.com/science/article/pii/S2352152X23006874) |
| **A melting jacket**: a 4S2P pack under drive-cycle load | [Springer book chapter, 2024](https://link.springer.com/chapter/10.1007/978-981-99-7827-4_30) |

An experimental study from the test rig is under review.

## After hours, I build apps

Nine free web apps on subjects I care about. They open in any browser, and you can add them to your home screen.

<table>
<tr>
<td align="center" valign="top" width="33%"><a href="https://mazharhs.github.io/redox/"><img src="assets/apps/redox.png" width="84" alt="Redox icon"></a><br><a href="https://mazharhs.github.io/redox/"><b>Redox</b></a><br><sub>Batteries, A to Z</sub><br><sub><a href="https://github.com/mazharhs/redox">code</a></sub></td>
<td align="center" valign="top" width="33%"><a href="https://mazharhs.github.io/meridian/"><img src="assets/apps/meridian.png" width="84" alt="Meridian icon"></a><br><a href="https://mazharhs.github.io/meridian/"><b>Meridian</b></a><br><sub>212 places, one turning globe</sub><br><sub><a href="https://github.com/mazharhs/meridian">code</a></sub></td>
<td align="center" valign="top" width="33%"><a href="https://mazharhs.github.io/parsec/"><img src="assets/apps/parsec.png" width="84" alt="Parsec icon"></a><br><a href="https://mazharhs.github.io/parsec/"><b>Parsec</b></a><br><sub>13.8 billion years of science</sub><br><sub><a href="https://github.com/mazharhs/parsec">code</a></sub></td>
</tr>
<tr>
<td align="center" valign="top" width="33%"><a href="https://mazharhs.github.io/itihas/"><img src="assets/apps/itihas.png" width="84" alt="Itihas icon"></a><br><a href="https://mazharhs.github.io/itihas/"><b>Itihas</b></a><br><sub>India’s history in seventeen ages</sub><br><sub><a href="https://github.com/mazharhs/itihas">code</a></sub></td>
<td align="center" valign="top" width="33%"><a href="https://mazharhs.github.io/torque/"><img src="assets/apps/torque.png" width="84" alt="Torque icon"></a><br><a href="https://mazharhs.github.io/torque/"><b>Torque</b></a><br><sub>761 vehicles in a 3D studio</sub><br><sub><a href="https://github.com/mazharhs/torque">code</a></sub></td>
<td align="center" valign="top" width="33%"><a href="https://mazharhs.github.io/writ/"><img src="assets/apps/writ.png" width="84" alt="Writ icon"></a><br><a href="https://mazharhs.github.io/writ/"><b>Writ</b></a><br><sub>Indian law for every citizen</sub><br><sub><a href="https://github.com/mazharhs/writ">code</a></sub></td>
</tr>
<tr>
<td align="center" valign="top" width="33%"><a href="https://mazharhs.github.io/telos/"><img src="assets/apps/telos.png" width="84" alt="Telos icon"></a><br><a href="https://mazharhs.github.io/telos/"><b>Telos</b></a><br><sub>Fifty ways to answer life</sub><br><sub><a href="https://github.com/mazharhs/telos">code</a></sub></td>
<td align="center" valign="top" width="33%"><a href="https://mazharhs.github.io/noor/"><img src="assets/apps/noor.png" width="84" alt="Noor icon"></a><br><a href="https://mazharhs.github.io/noor/"><b>Noor</b></a><br><sub>Duas, the Quran, prayer times</sub><br><sub><a href="https://github.com/mazharhs/noor">code</a></sub></td>
<td align="center" valign="top" width="33%"><a href="https://mazharhs.github.io/eyewise/"><img src="assets/apps/eyewise.png" width="84" alt="EyeWise icon"></a><br><a href="https://mazharhs.github.io/eyewise/"><b>EyeWise</b></a><br><sub>How sight works, and its care</sub><br><sub><a href="https://github.com/mazharhs/eyewise">code</a></sub></td>
</tr>
</table>

<sub>I decide what each app covers, how it is organised and how it looks. Claude is my pair programmer and writes most of the code.</sub>

## Tools I reach for

**Cells and packs** &nbsp; PyBaMM, MATLAB-Simulink, equivalent circuit models, Kalman filters<br>
**Heat and flow** &nbsp; ANSYS, COMSOL, STAR-CCM+, GT-Suite<br>
**Data and code** &nbsp; Python, TensorFlow, scikit-learn, SQL

Open to research collaborations and roles in battery engineering. [Write to me](mailto:munnavar016@gmail.com) or find me on [LinkedIn](https://in.linkedin.com/in/mazhar-h).
