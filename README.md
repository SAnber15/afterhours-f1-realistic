[![F1 Realistic · Play now](media/banner.jpg)](https://afterhours.sameer.build/f1/)

**[Play F1 Realistic](https://afterhours.sameer.build/f1/)** · [Afterhours Arcade](https://github.com/SAnber15/afterhours-arcade) · [Engineering](#engineering)

# Hold the clutch. Watch the lights. Find a gap.

An empty track teaches you where to brake. A full grid makes you decide what to do when someone else is already there. Learn a circuit in practice, race AI rivals or invite friends to an online room.

**Best on PC with a force feedback wheel, controller or keyboard.**

## Trailer

https://github.com/user-attachments/assets/ba6aecea-b2dd-4527-8cd4-8c7de1cbfd0d

[Download the trailer · 23s · 1080p60 MP4](https://github.com/SAnber15/afterhours-f1-realistic/releases/download/showcase/f1-realistic-trailer.mp4)

<details>
<summary>Watch the social cut · 12.65s · landscape</summary>

https://github.com/user-attachments/assets/60f90fbd-88cc-4c46-97ca-fe283d0757c6

[Download the social cut · 1080p60 MP4](https://github.com/SAnber15/afterhours-f1-realistic/releases/download/showcase/f1-realistic-social.mp4)

</details>

## One lap to make it stick

<p align="center"><img src="media/loop-1.gif" width="560" alt="The grid brakes into turn one in the Austrian sunset."></p>

**Learn the corner.** Pick from 11 circuits. Press **V** to switch between cockpit, raised cockpit, TV onboard and chase views. Learn where the kerb ends before you arrive at race speed.

**Read the rival.** Some drivers cover the inside early. Others dive late into the braking zone. Stay tucked in on the straight for a tow, then pick your side.

<p align="center"><img src="media/loop-2.gif" width="560" alt="A cockpit overtake on the inside in Bahrain."></p>

**Win a stop.** A rival can pit for fresh rubber while you’re still stretching a stint on worn tyres. In longer solo races you can ask your teammate for the first stop over the radio.

**Settle it on the clock.** In **Compete**, share one machine and take turns. Each driver gets two flying laps. Only the fastest valid time counts. Compare the gap through a single corner to see who got back on the power first.

<p align="center"><img src="media/loop-3.gif" width="560" alt="A chase camera follows the field through rain at Monza."></p>

## Your first start

Hold Shift and W, then release only Shift when the five red lights go out. On a controller, hold A or Cross with the right trigger and release the button at lights out.

| Action | Keys | Pad |
|---|---|---|
| Steer | A / D | Left stick |
| Gas / brake | W / S | RT / LT or R2 / L2 |
| Shift down / up | Q / E | LB / RB or L1 / R1 |
| Look behind | Hold B | Hold L3 or R3 |
| Recover | R | X or Square |

Use a compatible wheel and a browser with WebHID support for force feedback. Direct touch controls are limited. You can also pair a phone as a controller.

## Photo finish

<p align="center">
  <a href="media/01.jpg"><img src="media/01.jpg" width="49%" alt="A low camera tracks the red number 16 as it accelerates uphill at Spielberg."></a>
  <a href="media/02.jpg"><img src="media/02.jpg" width="49%" alt="Squeezing between two rivals as the sun drops behind the Austrian grandstands."></a>
</p>

<p align="center">
  <a href="media/03.jpg"><img src="media/03.jpg" width="49%" alt="Sixth gear, 275 km/h and a blue car on the left under Bahrain’s floodlights."></a>
  <a href="media/04.jpg"><img src="media/04.jpg" width="49%" alt="The field crosses the line at Spielberg, just below the Afterhours gantry."></a>
</p>

<p align="center">
  <a href="media/05.jpg"><img src="media/05.jpg" width="49%" alt="TV onboard through Monaco’s narrow streets, close to the inside wall."></a>
  <a href="media/06.jpg"><img src="media/06.jpg" width="49%" alt="The Monza gantry comes into view through a rain-spattered chase camera."></a>
</p>

## Engineering

![From the rim to the road and back](media/diagram.png)

**Steering that tells you when to lift.** A wheel can report steering and pedal input through the Gamepad API. Sending force back to the motor needs a separate connection. Afterhours maps lateral load, tyre slip and surface contact to steering forces, then sends those to supported hardware over WebHID. The rim loads up in a fast bend, lightens when the front tyres slide and rattles over a kerb.

**Where did the lap go?** Two drivers rarely reach a corner at the same time. Compete samples speed and elapsed time by distance along the circuit. Now you can line up two laps at a braking point, read the gap through the apex and see which driver got back on the power first.

**The same call in two places.** Solo sessions and online races share rules for tyre choices, qualifying runs and virtual safety cars. Solo play runs locally. In an online room a race worker runs the simulation while the browser predicts movement and reconciles it with updates over WebSockets.

**Built with** TypeScript, JavaScript, Three.js, WebGL, Web Audio, Gamepad API, WebHID, Node.js and WebSockets.

## More from Afterhours

[Afterhours Arcade](https://github.com/SAnber15/afterhours-arcade) &nbsp; · &nbsp; [Splitshift](https://github.com/SAnber15/afterhours-splitshift) &nbsp; · &nbsp; [REDSHIFT](https://github.com/SAnber15/afterhours-redshift) &nbsp; · &nbsp; [Switchyard](https://github.com/SAnber15/afterhours-switchyard)

---

**[Sameer Anber](https://github.com/SAnber15) · Afterhours Racing** &nbsp; / &nbsp; [Play F1 Realistic](https://afterhours.sameer.build/f1/)

<details>
<summary>Production credits and rights</summary>

Afterhours Racing built F1 Realistic on Redline GP with its creator’s permission. This independent project has no affiliation with any racing series or team. Team, series and circuit names belong to their respective owners.

Map data © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright) under ODbL 1.0. Selected circuit layouts draw on the [TUM racetrack database](https://github.com/TUMFTM/racetrack-database) under LGPL 3.0. Monaco elevation data comes from Copernicus EU-DEM v1.1 via Open Topo Data.

The footage follows AI drivers in local races. Some shots use cinematic camera mounts. The capture hides sponsor decals and the timing overlay.

Original trailer music generated with OpenAI Sound and edited with the games’ sound effects. Display typography includes Unbounded, Barlow Condensed, Archivo Black, Space Grotesk, Space Mono and Sora.

© Sameer Anber · Afterhours Racing. All rights reserved for original showcase material. Third-party marks and works belong to their respective owners.

</details>
