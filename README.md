<picture><source media="(max-width: 600px)" srcset="assets/nothing.svg"><source media="(prefers-reduced-motion: reduce)" srcset="assets/chip-still.svg"><source media="(prefers-color-scheme: dark)" srcset="assets/chip-dark.svg"><img src="assets/chip-light.svg" alt="7O-CODE, a chip with eight legs that turn into octopus arms. Each arm holds one of the things listed in the table below."></picture><picture><source media="(min-width: 600.02px)" srcset="assets/nothing.svg"><source media="(prefers-reduced-motion: reduce)" srcset="assets/chip-phone-still.svg"><source media="(prefers-color-scheme: dark)" srcset="assets/chip-phone-dark.svg"><img src="assets/chip-phone-light.svg" alt=""></picture>

I'm Mohamed, a communications engineer in Cairo. I'm not a software developer. I'm a maker with some skills in some things: when I want something to exist, I learn what it needs and then I build it. This is my datasheet.

## Pin functions

| Pin | Name | Function | Status |
|:-:|---|---|---|
| 1 | **EYE** | [A wheelchair you steer with your eyes](https://github.com/7o-code/smart-wheelchair-system) | Built 2026 |
| 2 | **SPIN** | [A pocket toy with eight arms](https://github.com/7o-code/octocore) | Not printed yet |
| 3 | **PING** | [A homemade radar](https://github.com/7o-code/RADAR_System) | Built 2024 |
| 4 | **GND** | Cairo, Egypt | Always connected |
| 5 | **SEE** | [A camera that knows its fruit and vegetables](https://github.com/7o-code/Fruit_Recognition_Project) | Built 2025 |
| 6 | **CLK** | [My first code, a stopwatch](https://github.com/7o-code/JS-Stop-Watch) | Since 2022 |
| 7 | **TX** | [Digital logic, taught in Arabic](https://github.com/7o-code/digital-logic-in-arabic) | 16 lessons |
| 8 | **VCC** | Passion | Powers the rest |

## Typical application: a wheelchair you steer with your eyes

<a href="https://github.com/7o-code/smart-wheelchair-system"><img src="assets/wheelchair.jpg" width="100%" alt="The wheelchair from behind on a street, with handwritten notes: this camera reads your eyes; battery and electronics; two 250 W motors; or a friend drives, pointing at a phone with arrow buttons."></a>

My graduation project, built by a team of seven that I led. A small camera watches your eyes, a Raspberry Pi works out where you're looking, and the chair goes there. Your hands stay free, and a friend can take over from a phone.

<picture><source media="(max-width: 600px)" srcset="assets/nothing.svg"><source media="(prefers-reduced-motion: reduce)" srcset="assets/eyes-still.svg"><source media="(prefers-color-scheme: dark)" srcset="assets/eyes-dark.svg"><img src="assets/eyes-light.svg" alt="Eyes ahead: the chair drives. Eyes left: it turns left. Eyes right: it turns right. Eyes shut: it stops. From camera to motors takes 110 milliseconds."></picture><picture><source media="(min-width: 600.02px)" srcset="assets/nothing.svg"><source media="(prefers-reduced-motion: reduce)" srcset="assets/eyes-phone-still.svg"><source media="(prefers-color-scheme: dark)" srcset="assets/eyes-phone-dark.svg"><img src="assets/eyes-phone-light.svg" alt=""></picture>

[How it's built](https://github.com/7o-code/smart-wheelchair-system) · [Watch it drive](https://www.youtube.com/watch?v=EtvsE1iiOj0) (2½ minutes)

## Mechanical data: a toy with eight arms

<a href="https://github.com/7o-code/octocore"><picture><source media="(prefers-reduced-motion: reduce)" srcset="assets/octocore.jpg"><img src="assets/octocore.webp" width="100%" alt="OCTOCORE clicks together arm by arm, spins on its bearing and comes apart again. Handwritten labels name the eight arms: FLIP snaps two ways, STRUM has 12 springy tines, SLIDE has 5 stops, SUCKERS has 11 octopus suction cups, ROLL has 12 stops a turn, CAVE hides 3 memory cards, KEY is a switch to press, RUB is for your thumb."></picture></a>

OCTOCORE is 91 mm across and fits in a pocket. Every arm clicks into the hub, gives a restless hand something to do, and carries one letter of the name. I drew the first version in SolidWorks. The one with click-in arms was worked out in FreeCAD together with Claude, an AI. It hasn't been printed yet, so the clicks still have to prove themselves.

<details>
<summary><b>Pick it up and turn it around</b> (3D model)</summary>

```stl
solid octocore
facet normal -0.91 -0.41 0
outer loop
vertex -4.1 -22.1 20
vertex -3.8 -22.8 19.6
vertex -3.8 -22.8 20
endloop
endfacet
facet normal -0.91 -0.41 0
outer loop
vertex -3.8 -22.8 19.6
vertex -3.6 -23.2 20
vertex -3.8 -22.8 20
endloop
endfacet
facet normal -0.91 -0.41 0
outer loop
vertex -4.6 -21 0
vertex -3.8 -22.8 0
vertex -3.8 -22.8 0.4
endloop
endfacet
facet normal -0.91 -0.41 0
outer loop
vertex -3.8 -22.8 0
vertex -3.6 -23.2 0
vertex -3.8 -22.8 0.4
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 4.6 -21 0
vertex 3.8 -22.8 0
vertex -4.6 -21 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -4.6 -21 0
vertex 3.8 -22.8 0
vertex -3.8 -22.8 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -3.8 -22.8 0
vertex 3.6 -23.2 0
vertex -3.6 -23.2 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 3.8 -22.8 0
vertex 3.6 -23.2 0
vertex -3.8 -22.8 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -3.6 -23.2 0
vertex 12.8 -32.4 0
vertex -12.8 -32.4 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 3.6 -23.2 0
vertex 12.8 -32.4 0
vertex -3.6 -23.2 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -12.8 -32.4 0
vertex 17.8 -44.5 0
vertex -17.8 -44.5 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 12.8 -32.4 0
vertex 17.8 -44.5 0
vertex -12.8 -32.4 0
endloop
endfacet
facet normal -0.5 0.5 -0.71
outer loop
vertex -13.1 -32.2 0.4
vertex -3.8 -22.8 0.4
vertex -3.6 -23.2 0
endloop
endfacet
facet normal -0.5 0.5 -0.71
outer loop
vertex -13.1 -32.2 0.4
vertex -3.6 -23.2 0
vertex -12.8 -32.4 0
endloop
endfacet
facet normal -0.71 0.71 0
outer loop
vertex -3.8 -22.8 0.4
vertex -13.1 -32.2 0.4
vertex -3.8 -22.8 19.6
endloop
endfacet
facet normal -0.71 0.71 0
outer loop
vertex -3.8 -22.8 19.6
vertex -13.1 -32.2 0.4
vertex -13.1 -32.2 19.6
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 4.1 -22.1 20
vertex -4.1 -22.1 20
vertex -3.8 -22.8 20
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 3.8 -22.8 20
vertex 4.1 -22.1 20
vertex -3.8 -22.8 20
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 3.6 -23.2 20
vertex -3.8 -22.8 20
vertex -3.6 -23.2 20
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 3.6 -23.2 20
vertex 3.8 -22.8 20
vertex -3.8 -22.8 20
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 12.8 -32.4 20
vertex -3.6 -23.2 20
vertex -12.8 -32.4 20
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 12.8 -32.4 20
vertex 3.6 -23.2 20
vertex -3.6 -23.2 20
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 17.4 -43.5 20
vertex -12.8 -32.4 20
vertex -17.4 -43.5 20
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 17.4 -43.5 20
vertex 12.8 -32.4 20
vertex -12.8 -32.4 20
endloop
endfacet
facet normal -0.5 0.5 0.71
outer loop
vertex -13.1 -32.2 19.6
vertex -3.6 -23.2 20
vertex -3.8 -22.8 19.6
endloop
endfacet
facet normal -0.5 0.5 0.71
outer loop
vertex -12.8 -32.4 20
vertex -3.6 -23.2 20
vertex -13.1 -32.2 19.6
endloop
endfacet
facet normal 0.91 -0.41 0
outer loop
vertex 3.6 -23.2 20
vertex 3.8 -22.8 19.6
vertex 3.8 -22.8 20
endloop
endfacet
facet normal 0.91 -0.41 0
outer loop
vertex 3.8 -22.8 19.6
vertex 4.1 -22.1 20
vertex 3.8 -22.8 20
endloop
endfacet
facet normal 0.91 -0.41 0
outer loop
vertex 3.6 -23.2 0
vertex 3.8 -22.8 0
vertex 3.8 -22.8 0.4
endloop
endfacet
facet normal 0.91 -0.41 0
outer loop
vertex 3.8 -22.8 0
vertex 4.6 -21 0
vertex 3.8 -22.8 0.4
endloop
endfacet
facet normal -0.65 0.27 -0.71
outer loop
vertex -17.8 -44.5 0
vertex -13.1 -32.2 0.4
vertex -12.8 -32.4 0
endloop
endfacet
facet normal -0.65 0.27 -0.71
outer loop
vertex -18.4 -44.9 0.4
vertex -13.1 -32.2 0.4
vertex -17.8 -44.5 0
endloop
endfacet
facet normal 0 -0.71 -0.71
outer loop
vertex -18.6 -45.5 1
vertex -18.4 -44.9 0.4
vertex -17.8 -44.5 0
endloop
endfacet
facet normal 0 -0.71 -0.71
outer loop
vertex 17.8 -44.5 0
vertex -18.6 -45.5 1
vertex -17.8 -44.5 0
endloop
endfacet
facet normal 0 -0.71 -0.71
outer loop
vertex 18.6 -45.5 1
vertex 17.8 -44.5 0
vertex 18.4 -44.9 0.4
endloop
endfacet
facet normal 0 -0.71 -0.71
outer loop
vertex 18.6 -45.5 1
vertex -18.6 -45.5 1
vertex 17.8 -44.5 0
endloop
endfacet
facet normal 0.65 0.27 -0.71
outer loop
vertex 13.1 -32.2 0.4
vertex 17.8 -44.5 0
vertex 12.8 -32.4 0
endloop
endfacet
facet normal 0.65 0.27 -0.71
outer loop
vertex 13.1 -32.2 0.4
vertex 18.4 -44.9 0.4
vertex 17.8 -44.5 0
endloop
endfacet
facet normal 0.5 0.5 -0.71
outer loop
vertex 3.6 -23.2 0
vertex 13.1 -32.2 0.4
vertex 12.8 -32.4 0
endloop
endfacet
facet normal 0.5 0.5 -0.71
outer loop
vertex 3.8 -22.8 0.4
vertex 13.1 -32.2 0.4
vertex 3.6 -23.2 0
endloop
endfacet
facet normal -0.92 0.38 0
outer loop
vertex -13.1 -32.2 19.6
vertex -18.6 -45.5 13
vertex -17.9 -43.6 19.6
endloop
endfacet
facet normal -0.92 0.38 0
outer loop
vertex -13.1 -32.2 0.4
vertex -18.4 -44.9 0.4
vertex -18.6 -45.5 13
endloop
endfacet
facet normal -0.92 0.38 0
outer loop
vertex -18.4 -44.9 0.4
vertex -18.6 -45.5 1
vertex -18.6 -45.5 13
endloop
endfacet
facet normal 0 -0.96 0.28
outer loop
vertex 17.4 -43.5 20
vertex 18.6 -45.5 13
vertex 17.9 -43.6 19.6
endloop
endfacet
facet normal 0 -0.96 0.28
outer loop
vertex -17.9 -43.6 19.6
vertex -18.6 -45.5 13
vertex -17.4 -43.5 20
endloop
endfacet
facet normal 0 -0.96 0.28
outer loop
vertex -17.4 -43.5 20
vertex -18.6 -45.5 13
vertex 17.4 -43.5 20
endloop
endfacet
facet normal 0 -0.96 0.28
outer loop
vertex 17.4 -43.5 20
vertex -18.6 -45.5 13
vertex 18.6 -45.5 13
endloop
endfacet
facet normal 0.65 0.27 0.71
outer loop
vertex 17.9 -43.6 19.6
vertex 13.1 -32.2 19.6
vertex 17.4 -43.5 20
endloop
endfacet
facet normal 0.65 0.27 0.71
outer loop
vertex 17.4 -43.5 20
vertex 13.1 -32.2 19.6
vertex 12.8 -32.4 20
endloop
endfacet
facet normal -0.65 0.27 0.71
outer loop
vertex -13.1 -32.2 19.6
vertex -17.4 -43.5 20
vertex -12.8 -32.4 20
endloop
endfacet
facet normal -0.65 0.27 0.71
outer loop
vertex -13.1 -32.2 19.6
vertex -17.9 -43.6 19.6
vertex -17.4 -43.5 20
endloop
endfacet
facet normal 0.5 0.5 0.71
outer loop
vertex 13.1 -32.2 19.6
vertex 3.6 -23.2 20
vertex 12.8 -32.4 20
endloop
endfacet
facet normal 0.5 0.5 0.71
outer loop
vertex 13.1 -32.2 19.6
vertex 3.8 -22.8 19.6
vertex 3.6 -23.2 20
endloop
endfacet
facet normal 0.71 0.71 0
outer loop
vertex 13.1 -32.2 0.4
vertex 3.8 -22.8 0.4
vertex 13.1 -32.2 19.6
endloop
endfacet
facet normal 0.71 0.71 0
outer loop
vertex 13.1 -32.2 19.6
vertex 3.8 -22.8 0.4
vertex 3.8 -22.8 19.6
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -18.6 -45.5 1
vertex 18.6 -45.5 13
vertex -18.6 -45.5 13
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -18.6 -45.5 1
vertex 18.6 -45.5 1
vertex 18.6 -45.5 13
endloop
endfacet
facet normal 0.92 0.38 0
outer loop
vertex 18.6 -45.5 13
vertex 13.1 -32.2 19.6
vertex 17.9 -43.6 19.6
endloop
endfacet
facet normal 0.92 0.38 0
outer loop
vertex 18.6 -45.5 1
vertex 18.4 -44.9 0.4
vertex 18.6 -45.5 13
endloop
endfacet
facet normal 0.92 0.38 0
outer loop
vertex 18.4 -44.9 0.4
vertex 13.1 -32.2 0.4
vertex 18.6 -45.5 13
endloop
endfacet
facet normal 0.36 0.93 0
outer loop
vertex -12.8 18.5 20
vertex -13.5 18.8 19.6
vertex -13.5 18.8 20
endloop
endfacet
facet normal 0.36 0.93 0
outer loop
vertex -13.5 18.8 19.6
vertex -13.9 18.9 20
vertex -13.5 18.8 20
endloop
endfacet
facet normal 0.36 0.93 0
outer loop
vertex -11.6 18.1 0
vertex -13.5 18.8 0
vertex -13.5 18.8 0.4
endloop
endfacet
facet normal 0.36 0.93 0
outer loop
vertex -13.5 18.8 0
vertex -13.9 18.9 0
vertex -13.5 18.8 0.4
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -18.1 11.6 0
vertex -18.8 13.5 0
vertex -11.6 18.1 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -11.6 18.1 0
vertex -18.8 13.5 0
vertex -13.5 18.8 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -13.5 18.8 0
vertex -18.9 13.9 0
vertex -13.9 18.9 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -18.8 13.5 0
vertex -18.9 13.9 0
vertex -13.5 18.8 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -13.9 18.9 0
vertex -31.9 13.9 0
vertex -13.9 31.9 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -18.9 13.9 0
vertex -31.9 13.9 0
vertex -13.9 18.9 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -13.9 31.9 0
vertex -44.1 18.9 0
vertex -18.9 44.1 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -31.9 13.9 0
vertex -44.1 18.9 0
vertex -13.9 31.9 0
endloop
endfacet
facet normal 0.71 0 -0.71
outer loop
vertex -13.5 32 0.4
vertex -13.5 18.8 0.4
vertex -13.9 18.9 0
endloop
endfacet
facet normal 0.71 0 -0.71
outer loop
vertex -13.5 32 0.4
vertex -13.9 18.9 0
vertex -13.9 31.9 0
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -13.5 18.8 0.4
vertex -13.5 32 0.4
vertex -13.5 18.8 19.6
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -13.5 18.8 19.6
vertex -13.5 32 0.4
vertex -13.5 32 19.6
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -18.5 12.8 20
vertex -12.8 18.5 20
vertex -13.5 18.8 20
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -18.8 13.5 20
vertex -18.5 12.8 20
vertex -13.5 18.8 20
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -18.9 13.9 20
vertex -13.5 18.8 20
vertex -13.9 18.9 20
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -18.9 13.9 20
vertex -18.8 13.5 20
vertex -13.5 18.8 20
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -31.9 13.9 20
vertex -13.9 18.9 20
vertex -13.9 31.9 20
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -31.9 13.9 20
vertex -18.9 13.9 20
vertex -13.9 18.9 20
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -43.1 18.5 20
vertex -13.9 31.9 20
vertex -18.5 43.1 20
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -43.1 18.5 20
vertex -31.9 13.9 20
vertex -13.9 31.9 20
endloop
endfacet
facet normal 0.71 0 0.71
outer loop
vertex -13.5 32 19.6
vertex -13.9 18.9 20
vertex -13.5 18.8 19.6
endloop
endfacet
facet normal 0.71 0 0.71
outer loop
vertex -13.9 31.9 20
vertex -13.9 18.9 20
vertex -13.5 32 19.6
endloop
endfacet
facet normal -0.93 -0.36 0
outer loop
vertex -18.9 13.9 20
vertex -18.8 13.5 19.6
vertex -18.8 13.5 20
endloop
endfacet
facet normal -0.93 -0.36 0
outer loop
vertex -18.8 13.5 19.6
vertex -18.5 12.8 20
vertex -18.8 13.5 20
endloop
endfacet
facet normal -0.93 -0.36 0
outer loop
vertex -18.9 13.9 0
vertex -18.8 13.5 0
vertex -18.8 13.5 0.4
endloop
endfacet
facet normal -0.93 -0.36 0
outer loop
vertex -18.8 13.5 0
vertex -18.1 11.6 0
vertex -18.8 13.5 0.4
endloop
endfacet
facet normal 0.65 0.27 -0.71
outer loop
vertex -18.9 44.1 0
vertex -13.5 32 0.4
vertex -13.9 31.9 0
endloop
endfacet
facet normal 0.65 0.27 -0.71
outer loop
vertex -18.8 44.8 0.4
vertex -13.5 32 0.4
vertex -18.9 44.1 0
endloop
endfacet
facet normal -0.5 0.5 -0.71
outer loop
vertex -19 45.4 1
vertex -18.8 44.8 0.4
vertex -18.9 44.1 0
endloop
endfacet
facet normal -0.5 0.5 -0.71
outer loop
vertex -44.1 18.9 0
vertex -19 45.4 1
vertex -18.9 44.1 0
endloop
endfacet
facet normal -0.5 0.5 -0.71
outer loop
vertex -45.4 19 1
vertex -44.1 18.9 0
vertex -44.8 18.8 0.4
endloop
endfacet
facet normal -0.5 0.5 -0.71
outer loop
vertex -45.4 19 1
vertex -19 45.4 1
vertex -44.1 18.9 0
endloop
endfacet
facet normal -0.27 -0.65 -0.71
outer loop
vertex -32 13.5 0.4
vertex -44.1 18.9 0
vertex -31.9 13.9 0
endloop
endfacet
facet normal -0.27 -0.65 -0.71
outer loop
vertex -32 13.5 0.4
vertex -44.8 18.8 0.4
vertex -44.1 18.9 0
endloop
endfacet
facet normal 0 -0.71 -0.71
outer loop
vertex -18.9 13.9 0
vertex -32 13.5 0.4
vertex -31.9 13.9 0
endloop
endfacet
facet normal 0 -0.71 -0.71
outer loop
vertex -18.8 13.5 0.4
vertex -32 13.5 0.4
vertex -18.9 13.9 0
endloop
endfacet
facet normal 0.92 0.38 0
outer loop
vertex -13.5 32 19.6
vertex -19 45.4 13
vertex -18.2 43.5 19.6
endloop
endfacet
facet normal 0.92 0.38 0
outer loop
vertex -13.5 32 0.4
vertex -18.8 44.8 0.4
vertex -19 45.4 13
endloop
endfacet
facet normal 0.92 0.38 0
outer loop
vertex -18.8 44.8 0.4
vertex -19 45.4 1
vertex -19 45.4 13
endloop
endfacet
facet normal -0.68 0.68 0.28
outer loop
vertex -43.1 18.5 20
vertex -45.4 19 13
vertex -43.5 18.2 19.6
endloop
endfacet
facet normal -0.68 0.68 0.28
outer loop
vertex -18.2 43.5 19.6
vertex -19 45.4 13
vertex -18.5 43.1 20
endloop
endfacet
facet normal -0.68 0.68 0.28
outer loop
vertex -18.5 43.1 20
vertex -19 45.4 13
vertex -43.1 18.5 20
endloop
endfacet
facet normal -0.68 0.68 0.28
outer loop
vertex -43.1 18.5 20
vertex -19 45.4 13
vertex -45.4 19 13
endloop
endfacet
facet normal -0.27 -0.65 0.71
outer loop
vertex -43.5 18.2 19.6
vertex -32 13.5 19.6
vertex -43.1 18.5 20
endloop
endfacet
facet normal -0.27 -0.65 0.71
outer loop
vertex -43.1 18.5 20
vertex -32 13.5 19.6
vertex -31.9 13.9 20
endloop
endfacet
facet normal 0.65 0.27 0.71
outer loop
vertex -13.5 32 19.6
vertex -18.5 43.1 20
vertex -13.9 31.9 20
endloop
endfacet
facet normal 0.65 0.27 0.71
outer loop
vertex -13.5 32 19.6
vertex -18.2 43.5 19.6
vertex -18.5 43.1 20
endloop
endfacet
facet normal 0 -0.71 0.71
outer loop
vertex -32 13.5 19.6
vertex -18.9 13.9 20
vertex -31.9 13.9 20
endloop
endfacet
facet normal 0 -0.71 0.71
outer loop
vertex -32 13.5 19.6
vertex -18.8 13.5 19.6
vertex -18.9 13.9 20
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -32 13.5 0.4
vertex -18.8 13.5 0.4
vertex -32 13.5 19.6
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -32 13.5 19.6
vertex -18.8 13.5 0.4
vertex -18.8 13.5 19.6
endloop
endfacet
facet normal -0.71 0.71 0
outer loop
vertex -19 45.4 1
vertex -45.4 19 13
vertex -19 45.4 13
endloop
endfacet
facet normal -0.71 0.71 0
outer loop
vertex -19 45.4 1
vertex -45.4 19 1
vertex -45.4 19 13
endloop
endfacet
facet normal -0.38 -0.92 0
outer loop
vertex -45.4 19 13
vertex -32 13.5 19.6
vertex -43.5 18.2 19.6
endloop
endfacet
facet normal -0.38 -0.92 0
outer loop
vertex -45.4 19 1
vertex -44.8 18.8 0.4
vertex -45.4 19 13
endloop
endfacet
facet normal -0.38 -0.92 0
outer loop
vertex -44.8 18.8 0.4
vertex -32 13.5 0.4
vertex -45.4 19 13
endloop
endfacet
facet normal -0.93 0.36 0
outer loop
vertex -18.5 -12.8 20
vertex -18.8 -13.5 19.6
vertex -18.8 -13.5 20
endloop
endfacet
facet normal -0.93 0.36 0
outer loop
vertex -18.8 -13.5 19.6
vertex -18.9 -13.9 20
vertex -18.8 -13.5 20
endloop
endfacet
facet normal -0.93 0.36 0
outer loop
vertex -18.1 -11.6 0
vertex -18.8 -13.5 0
vertex -18.8 -13.5 0.4
endloop
endfacet
facet normal -0.93 0.36 0
outer loop
vertex -18.8 -13.5 0
vertex -18.9 -13.9 0
vertex -18.8 -13.5 0.4
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -18.9 -13.9 0
vertex -32.3 -18.6 0
vertex -31.9 -13.9 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -11.6 -18.1 0
vertex -13.5 -18.8 0
vertex -18.1 -11.6 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -18.1 -11.6 0
vertex -13.5 -18.8 0
vertex -18.8 -13.5 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -32.3 -18.6 0
vertex -44.1 -18.9 0
vertex -31.9 -13.9 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -18.8 -13.5 0
vertex -13.9 -18.9 0
vertex -18.9 -13.9 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -13.5 -18.8 0
vertex -13.9 -18.9 0
vertex -18.8 -13.5 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -18.9 -13.9 0
vertex -13.9 -18.9 0
vertex -32.3 -18.6 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -32.3 -18.6 0
vertex -38.3 -24.6 0
vertex -44.1 -18.9 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -13.9 -31.9 0
vertex -18.6 -32.3 0
vertex -13.9 -18.9 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -13.9 -18.9 0
vertex -18.6 -32.3 0
vertex -32.3 -18.6 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -18.6 -32.3 0
vertex -18.9 -44.1 0
vertex -24.6 -38.3 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -13.9 -31.9 0
vertex -18.9 -44.1 0
vertex -18.6 -32.3 0
endloop
endfacet
facet normal 0 0.71 -0.71
outer loop
vertex -32 -13.5 0.4
vertex -18.8 -13.5 0.4
vertex -18.9 -13.9 0
endloop
endfacet
facet normal 0 0.71 -0.71
outer loop
vertex -32 -13.5 0.4
vertex -18.9 -13.9 0
vertex -31.9 -13.9 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -18.8 -13.5 0.4
vertex -32 -13.5 0.4
vertex -18.8 -13.5 19.6
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -18.8 -13.5 19.6
vertex -32 -13.5 0.4
vertex -32 -13.5 19.6
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -32.3 -18.6 20
vertex -18.9 -13.9 20
vertex -31.9 -13.9 20
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -32.3 -18.6 20
vertex -31.9 -13.9 20
vertex -43.1 -18.5 20
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -13.5 -18.8 20
vertex -12.8 -18.5 20
vertex -18.5 -12.8 20
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -13.5 -18.8 20
vertex -18.5 -12.8 20
vertex -18.8 -13.5 20
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -13.9 -18.9 20
vertex -18.8 -13.5 20
vertex -18.9 -13.9 20
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -13.9 -18.9 20
vertex -13.5 -18.8 20
vertex -18.8 -13.5 20
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -13.9 -18.9 20
vertex -18.9 -13.9 20
vertex -32.3 -18.6 20
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -37.6 -23.9 20
vertex -32.3 -18.6 20
vertex -43.1 -18.5 20
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -18.6 -32.3 20
vertex -13.9 -31.9 20
vertex -13.9 -18.9 20
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -18.6 -32.3 20
vertex -13.9 -18.9 20
vertex -32.3 -18.6 20
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -18.5 -43.1 20
vertex -18.6 -32.3 20
vertex -23.9 -37.6 20
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -18.5 -43.1 20
vertex -13.9 -31.9 20
vertex -18.6 -32.3 20
endloop
endfacet
facet normal 0 0.71 0.71
outer loop
vertex -32 -13.5 19.6
vertex -18.9 -13.9 20
vertex -18.8 -13.5 19.6
endloop
endfacet
facet normal 0 0.71 0.71
outer loop
vertex -31.9 -13.9 20
vertex -18.9 -13.9 20
vertex -32 -13.5 19.6
endloop
endfacet
facet normal 0.36 -0.93 0
outer loop
vertex -13.9 -18.9 20
vertex -13.5 -18.8 19.6
vertex -13.5 -18.8 20
endloop
endfacet
facet normal 0.36 -0.93 0
outer loop
vertex -13.5 -18.8 19.6
vertex -12.8 -18.5 20
vertex -13.5 -18.8 20
endloop
endfacet
facet normal 0.36 -0.93 0
outer loop
vertex -13.9 -18.9 0
vertex -13.5 -18.8 0
vertex -13.5 -18.8 0.4
endloop
endfacet
facet normal 0.36 -0.93 0
outer loop
vertex -13.5 -18.8 0
vertex -11.6 -18.1 0
vertex -13.5 -18.8 0.4
endloop
endfacet
facet normal -0.27 0.65 -0.71
outer loop
vertex -44.1 -18.9 0
vertex -32 -13.5 0.4
vertex -31.9 -13.9 0
endloop
endfacet
facet normal -0.27 0.65 -0.71
outer loop
vertex -44.8 -18.8 0.4
vertex -32 -13.5 0.4
vertex -44.1 -18.9 0
endloop
endfacet
facet normal 0.71 0 -0.71
outer loop
vertex -13.9 -18.9 0
vertex -13.5 -32 0.4
vertex -13.9 -31.9 0
endloop
endfacet
facet normal 0.71 0 -0.71
outer loop
vertex -13.5 -18.8 0.4
vertex -13.5 -32 0.4
vertex -13.9 -18.9 0
endloop
endfacet
facet normal 0.65 -0.27 -0.71
outer loop
vertex -13.5 -32 0.4
vertex -18.9 -44.1 0
vertex -13.9 -31.9 0
endloop
endfacet
facet normal 0.65 -0.27 -0.71
outer loop
vertex -13.5 -32 0.4
vertex -18.8 -44.8 0.4
vertex -18.9 -44.1 0
endloop
endfacet
facet normal -0.5 -0.5 -0.71
outer loop
vertex -18.9 -44.1 0
vertex -25.3 -39 1
vertex -24.6 -38.3 0
endloop
endfacet
facet normal -0.5 -0.5 -0.71
outer loop
vertex -19 -45.4 1
vertex -18.9 -44.1 0
vertex -18.8 -44.8 0.4
endloop
endfacet
facet normal -0.5 -0.5 -0.71
outer loop
vertex -19 -45.4 1
vertex -25.3 -39 1
vertex -18.9 -44.1 0
endloop
endfacet
facet normal -0.71 0.71 0
outer loop
vertex -24.6 -38.3 0
vertex -25.3 -39 1
vertex -18.6 -32.3 0
endloop
endfacet
facet normal -0.71 0.71 0
outer loop
vertex -18.6 -32.3 0
vertex -25.3 -39 13
vertex -18.6 -32.3 20
endloop
endfacet
facet normal -0.71 0.71 0
outer loop
vertex -25.3 -39 1
vertex -25.3 -39 13
vertex -18.6 -32.3 0
endloop
endfacet
facet normal -0.71 0.71 0
outer loop
vertex -25.3 -39 13
vertex -23.9 -37.6 20
vertex -18.6 -32.3 20
endloop
endfacet
facet normal -0.71 -0.71 0
outer loop
vertex -32.3 -18.6 20
vertex -32.3 -18.6 0
vertex -18.6 -32.3 0
endloop
endfacet
facet normal -0.71 -0.71 0
outer loop
vertex -32.3 -18.6 20
vertex -18.6 -32.3 0
vertex -18.6 -32.3 20
endloop
endfacet
facet normal 0.71 -0.71 0
outer loop
vertex -39 -25.3 1
vertex -38.3 -24.6 0
vertex -32.3 -18.6 0
endloop
endfacet
facet normal 0.71 -0.71 0
outer loop
vertex -39 -25.3 13
vertex -32.3 -18.6 0
vertex -32.3 -18.6 20
endloop
endfacet
facet normal 0.71 -0.71 0
outer loop
vertex -39 -25.3 13
vertex -39 -25.3 1
vertex -32.3 -18.6 0
endloop
endfacet
facet normal 0.71 -0.71 0
outer loop
vertex -37.6 -23.9 20
vertex -39 -25.3 13
vertex -32.3 -18.6 20
endloop
endfacet
facet normal -0.5 -0.5 -0.71
outer loop
vertex -45.4 -19 1
vertex -44.8 -18.8 0.4
vertex -44.1 -18.9 0
endloop
endfacet
facet normal -0.5 -0.5 -0.71
outer loop
vertex -39 -25.3 1
vertex -44.1 -18.9 0
vertex -38.3 -24.6 0
endloop
endfacet
facet normal -0.5 -0.5 -0.71
outer loop
vertex -39 -25.3 1
vertex -45.4 -19 1
vertex -44.1 -18.9 0
endloop
endfacet
facet normal -0.38 0.92 0
outer loop
vertex -32 -13.5 0.4
vertex -45.4 -19 13
vertex -32 -13.5 19.6
endloop
endfacet
facet normal -0.38 0.92 0
outer loop
vertex -32 -13.5 19.6
vertex -45.4 -19 13
vertex -43.5 -18.2 19.6
endloop
endfacet
facet normal -0.38 0.92 0
outer loop
vertex -32 -13.5 0.4
vertex -44.8 -18.8 0.4
vertex -45.4 -19 13
endloop
endfacet
facet normal -0.38 0.92 0
outer loop
vertex -44.8 -18.8 0.4
vertex -45.4 -19 1
vertex -45.4 -19 13
endloop
endfacet
facet normal -0.68 -0.68 0.28
outer loop
vertex -18.5 -43.1 20
vertex -25.3 -39 13
vertex -18.2 -43.5 19.6
endloop
endfacet
facet normal -0.68 -0.68 0.28
outer loop
vertex -18.2 -43.5 19.6
vertex -25.3 -39 13
vertex -19 -45.4 13
endloop
endfacet
facet normal -0.68 -0.68 0.28
outer loop
vertex -23.9 -37.6 20
vertex -25.3 -39 13
vertex -18.5 -43.1 20
endloop
endfacet
facet normal -0.68 -0.68 0.28
outer loop
vertex -37.6 -23.9 20
vertex -43.1 -18.5 20
vertex -39 -25.3 13
endloop
endfacet
facet normal -0.68 -0.68 0.28
outer loop
vertex -43.1 -18.5 20
vertex -43.5 -18.2 19.6
vertex -39 -25.3 13
endloop
endfacet
facet normal -0.68 -0.68 0.28
outer loop
vertex -43.5 -18.2 19.6
vertex -45.4 -19 13
vertex -39 -25.3 13
endloop
endfacet
facet normal -0.27 0.65 0.71
outer loop
vertex -32 -13.5 19.6
vertex -43.1 -18.5 20
vertex -31.9 -13.9 20
endloop
endfacet
facet normal -0.27 0.65 0.71
outer loop
vertex -32 -13.5 19.6
vertex -43.5 -18.2 19.6
vertex -43.1 -18.5 20
endloop
endfacet
facet normal 0.71 0 0.71
outer loop
vertex -13.5 -32 19.6
vertex -13.9 -18.9 20
vertex -13.9 -31.9 20
endloop
endfacet
facet normal 0.71 0 0.71
outer loop
vertex -13.5 -32 19.6
vertex -13.5 -18.8 19.6
vertex -13.9 -18.9 20
endloop
endfacet
facet normal 0.65 -0.27 0.71
outer loop
vertex -18.2 -43.5 19.6
vertex -13.5 -32 19.6
vertex -18.5 -43.1 20
endloop
endfacet
facet normal 0.65 -0.27 0.71
outer loop
vertex -18.5 -43.1 20
vertex -13.5 -32 19.6
vertex -13.9 -31.9 20
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -13.5 -32 0.4
vertex -13.5 -18.8 0.4
vertex -13.5 -32 19.6
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -13.5 -32 19.6
vertex -13.5 -18.8 0.4
vertex -13.5 -18.8 19.6
endloop
endfacet
facet normal 0.92 -0.38 0
outer loop
vertex -19 -45.4 13
vertex -13.5 -32 19.6
vertex -18.2 -43.5 19.6
endloop
endfacet
facet normal 0.92 -0.38 0
outer loop
vertex -19 -45.4 1
vertex -18.8 -44.8 0.4
vertex -19 -45.4 13
endloop
endfacet
facet normal 0.92 -0.38 0
outer loop
vertex -18.8 -44.8 0.4
vertex -13.5 -32 0.4
vertex -19 -45.4 13
endloop
endfacet
facet normal -0.71 -0.71 0
outer loop
vertex -25.3 -39 13
vertex -25.3 -39 1
vertex -19 -45.4 13
endloop
endfacet
facet normal -0.71 -0.71 0
outer loop
vertex -25.3 -39 1
vertex -19 -45.4 1
vertex -19 -45.4 13
endloop
endfacet
facet normal -0.71 -0.71 0
outer loop
vertex -45.4 -19 1
vertex -39 -25.3 1
vertex -45.4 -19 13
endloop
endfacet
facet normal -0.71 -0.71 0
outer loop
vertex -45.4 -19 13
vertex -39 -25.3 1
vertex -39 -25.3 13
endloop
endfacet
facet normal -0.36 -0.93 0
outer loop
vertex 12.8 -18.5 20
vertex 13.5 -18.8 19.6
vertex 13.5 -18.8 20
endloop
endfacet
facet normal -0.36 -0.93 0
outer loop
vertex 13.5 -18.8 19.6
vertex 13.9 -18.9 20
vertex 13.5 -18.8 20
endloop
endfacet
facet normal -0.36 -0.93 0
outer loop
vertex 11.6 -18.1 0
vertex 13.5 -18.8 0
vertex 13.5 -18.8 0.4
endloop
endfacet
facet normal -0.36 -0.93 0
outer loop
vertex 13.5 -18.8 0
vertex 13.9 -18.9 0
vertex 13.5 -18.8 0.4
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 18.1 -11.6 0
vertex 18.8 -13.5 0
vertex 11.6 -18.1 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 11.6 -18.1 0
vertex 18.8 -13.5 0
vertex 13.5 -18.8 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 13.5 -18.8 0
vertex 18.9 -13.9 0
vertex 13.9 -18.9 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 18.8 -13.5 0
vertex 18.9 -13.9 0
vertex 13.5 -18.8 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 13.9 -18.9 0
vertex 31.9 -13.9 0
vertex 13.9 -31.9 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 18.9 -13.9 0
vertex 31.9 -13.9 0
vertex 13.9 -18.9 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 13.9 -31.9 0
vertex 44.1 -18.9 0
vertex 18.9 -44.1 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 31.9 -13.9 0
vertex 44.1 -18.9 0
vertex 13.9 -31.9 0
endloop
endfacet
facet normal -0.71 0 -0.71
outer loop
vertex 13.5 -32 0.4
vertex 13.5 -18.8 0.4
vertex 13.9 -18.9 0
endloop
endfacet
facet normal -0.71 0 -0.71
outer loop
vertex 13.5 -32 0.4
vertex 13.9 -18.9 0
vertex 13.9 -31.9 0
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 13.5 -18.8 0.4
vertex 13.5 -32 0.4
vertex 13.5 -18.8 19.6
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 13.5 -18.8 19.6
vertex 13.5 -32 0.4
vertex 13.5 -32 19.6
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 18.8 -13.5 20
vertex 18.5 -12.8 20
vertex 12.8 -18.5 20
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 18.8 -13.5 20
vertex 12.8 -18.5 20
vertex 13.5 -18.8 20
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 18.9 -13.9 20
vertex 13.5 -18.8 20
vertex 13.9 -18.9 20
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 18.9 -13.9 20
vertex 18.8 -13.5 20
vertex 13.5 -18.8 20
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 31.9 -13.9 20
vertex 13.9 -18.9 20
vertex 13.9 -31.9 20
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 31.9 -13.9 20
vertex 18.9 -13.9 20
vertex 13.9 -18.9 20
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 43.1 -18.5 20
vertex 13.9 -31.9 20
vertex 18.5 -43.1 20
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 43.1 -18.5 20
vertex 31.9 -13.9 20
vertex 13.9 -31.9 20
endloop
endfacet
facet normal -0.71 0 0.71
outer loop
vertex 13.5 -32 19.6
vertex 13.9 -18.9 20
vertex 13.5 -18.8 19.6
endloop
endfacet
facet normal -0.71 0 0.71
outer loop
vertex 13.9 -31.9 20
vertex 13.9 -18.9 20
vertex 13.5 -32 19.6
endloop
endfacet
facet normal 0.93 0.36 0
outer loop
vertex 18.9 -13.9 20
vertex 18.8 -13.5 19.6
vertex 18.8 -13.5 20
endloop
endfacet
facet normal 0.93 0.36 0
outer loop
vertex 18.8 -13.5 19.6
vertex 18.5 -12.8 20
vertex 18.8 -13.5 20
endloop
endfacet
facet normal 0.93 0.36 0
outer loop
vertex 18.9 -13.9 0
vertex 18.8 -13.5 0
vertex 18.8 -13.5 0.4
endloop
endfacet
facet normal 0.93 0.36 0
outer loop
vertex 18.8 -13.5 0
vertex 18.1 -11.6 0
vertex 18.8 -13.5 0.4
endloop
endfacet
facet normal -0.65 -0.27 -0.71
outer loop
vertex 18.9 -44.1 0
vertex 13.5 -32 0.4
vertex 13.9 -31.9 0
endloop
endfacet
facet normal -0.65 -0.27 -0.71
outer loop
vertex 18.8 -44.8 0.4
vertex 13.5 -32 0.4
vertex 18.9 -44.1 0
endloop
endfacet
facet normal 0.5 -0.5 -0.71
outer loop
vertex 19 -45.4 1
vertex 18.8 -44.8 0.4
vertex 18.9 -44.1 0
endloop
endfacet
facet normal 0.5 -0.5 -0.71
outer loop
vertex 44.1 -18.9 0
vertex 19 -45.4 1
vertex 18.9 -44.1 0
endloop
endfacet
facet normal 0.5 -0.5 -0.71
outer loop
vertex 45.4 -19 1
vertex 44.1 -18.9 0
vertex 44.8 -18.8 0.4
endloop
endfacet
facet normal 0.5 -0.5 -0.71
outer loop
vertex 45.4 -19 1
vertex 19 -45.4 1
vertex 44.1 -18.9 0
endloop
endfacet
facet normal 0.27 0.65 -0.71
outer loop
vertex 32 -13.5 0.4
vertex 44.1 -18.9 0
vertex 31.9 -13.9 0
endloop
endfacet
facet normal 0.27 0.65 -0.71
outer loop
vertex 32 -13.5 0.4
vertex 44.8 -18.8 0.4
vertex 44.1 -18.9 0
endloop
endfacet
facet normal 0 0.71 -0.71
outer loop
vertex 18.9 -13.9 0
vertex 32 -13.5 0.4
vertex 31.9 -13.9 0
endloop
endfacet
facet normal 0 0.71 -0.71
outer loop
vertex 18.8 -13.5 0.4
vertex 32 -13.5 0.4
vertex 18.9 -13.9 0
endloop
endfacet
facet normal -0.92 -0.38 0
outer loop
vertex 13.5 -32 0.4
vertex 19 -45.4 13
vertex 13.5 -32 19.6
endloop
endfacet
facet normal -0.92 -0.38 0
outer loop
vertex 13.5 -32 19.6
vertex 19 -45.4 13
vertex 18.2 -43.5 19.6
endloop
endfacet
facet normal -0.92 -0.38 0
outer loop
vertex 13.5 -32 0.4
vertex 18.8 -44.8 0.4
vertex 19 -45.4 13
endloop
endfacet
facet normal -0.92 -0.38 0
outer loop
vertex 18.8 -44.8 0.4
vertex 19 -45.4 1
vertex 19 -45.4 13
endloop
endfacet
facet normal 0.68 -0.68 0.28
outer loop
vertex 43.1 -18.5 20
vertex 39.3 -23.7 16.5
vertex 43.5 -18.2 19.6
endloop
endfacet
facet normal 0.68 -0.68 0.28
outer loop
vertex 43.5 -18.2 19.6
vertex 39.3 -23.7 16.5
vertex 45.4 -19 13
endloop
endfacet
facet normal 0.68 -0.68 0.28
outer loop
vertex 39.3 -23.7 16.5
vertex 40 -24.4 13
vertex 45.4 -19 13
endloop
endfacet
facet normal 0.68 -0.68 0.28
outer loop
vertex 39.3 -23.7 16.5
vertex 18.5 -43.1 20
vertex 23.7 -39.3 16.5
endloop
endfacet
facet normal 0.68 -0.68 0.28
outer loop
vertex 43.1 -18.5 20
vertex 18.5 -43.1 20
vertex 39.3 -23.7 16.5
endloop
endfacet
facet normal 0.68 -0.68 0.28
outer loop
vertex 18.5 -43.1 20
vertex 18.2 -43.5 19.6
vertex 23.7 -39.3 16.5
endloop
endfacet
facet normal 0.68 -0.68 0.28
outer loop
vertex 23.7 -39.3 16.5
vertex 19 -45.4 13
vertex 24.4 -40 13
endloop
endfacet
facet normal 0.68 -0.68 0.28
outer loop
vertex 18.2 -43.5 19.6
vertex 19 -45.4 13
vertex 23.7 -39.3 16.5
endloop
endfacet
facet normal 0.27 0.65 0.71
outer loop
vertex 43.5 -18.2 19.6
vertex 32 -13.5 19.6
vertex 43.1 -18.5 20
endloop
endfacet
facet normal 0.27 0.65 0.71
outer loop
vertex 43.1 -18.5 20
vertex 32 -13.5 19.6
vertex 31.9 -13.9 20
endloop
endfacet
facet normal -0.65 -0.27 0.71
outer loop
vertex 13.5 -32 19.6
vertex 18.5 -43.1 20
vertex 13.9 -31.9 20
endloop
endfacet
facet normal -0.65 -0.27 0.71
outer loop
vertex 13.5 -32 19.6
vertex 18.2 -43.5 19.6
vertex 18.5 -43.1 20
endloop
endfacet
facet normal 0 0.71 0.71
outer loop
vertex 32 -13.5 19.6
vertex 18.9 -13.9 20
vertex 31.9 -13.9 20
endloop
endfacet
facet normal 0 0.71 0.71
outer loop
vertex 32 -13.5 19.6
vertex 18.8 -13.5 19.6
vertex 18.9 -13.9 20
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 32 -13.5 0.4
vertex 18.8 -13.5 0.4
vertex 32 -13.5 19.6
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 32 -13.5 19.6
vertex 18.8 -13.5 0.4
vertex 18.8 -13.5 19.6
endloop
endfacet
facet normal 0.71 -0.71 0
outer loop
vertex 19 -45.4 1
vertex 24.4 -40 3.5
vertex 19 -45.4 13
endloop
endfacet
facet normal 0.71 -0.71 0
outer loop
vertex 19 -45.4 13
vertex 24.4 -40 3.5
vertex 24.4 -40 13
endloop
endfacet
facet normal 0.71 -0.71 0
outer loop
vertex 40 -24.4 13
vertex 40 -24.4 3.5
vertex 45.4 -19 13
endloop
endfacet
facet normal 0.71 -0.71 0
outer loop
vertex 40 -24.4 3.5
vertex 45.4 -19 1
vertex 45.4 -19 13
endloop
endfacet
facet normal 0.71 -0.71 0
outer loop
vertex 19 -45.4 1
vertex 45.4 -19 1
vertex 24.4 -40 3.5
endloop
endfacet
facet normal 0.71 -0.71 0
outer loop
vertex 24.4 -40 3.5
vertex 45.4 -19 1
vertex 40 -24.4 3.5
endloop
endfacet
facet normal 0.38 0.92 0
outer loop
vertex 45.4 -19 13
vertex 32 -13.5 19.6
vertex 43.5 -18.2 19.6
endloop
endfacet
facet normal 0.38 0.92 0
outer loop
vertex 45.4 -19 1
vertex 44.8 -18.8 0.4
vertex 45.4 -19 13
endloop
endfacet
facet normal 0.38 0.92 0
outer loop
vertex 45.4 -19 13
vertex 32 -13.5 0.4
vertex 32 -13.5 19.6
endloop
endfacet
facet normal 0.38 0.92 0
outer loop
vertex 44.8 -18.8 0.4
vertex 32 -13.5 0.4
vertex 45.4 -19 13
endloop
endfacet
facet normal 0.71 0.71 0
outer loop
vertex 24.4 -40 13
vertex 24.4 -40 3.5
vertex 20.9 -36.4 3.5
endloop
endfacet
facet normal 0.71 0.71 0
outer loop
vertex 24.4 -40 13
vertex 20.9 -36.4 3.5
vertex 20.9 -36.4 16.5
endloop
endfacet
facet normal 0.71 0.71 0
outer loop
vertex 23.7 -39.3 16.5
vertex 24.4 -40 13
vertex 20.9 -36.4 16.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 20.9 -36.4 16.5
vertex 36.4 -20.9 16.5
vertex 23.7 -39.3 16.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 36.4 -20.9 16.5
vertex 39.3 -23.7 16.5
vertex 23.7 -39.3 16.5
endloop
endfacet
facet normal -0.71 -0.71 0
outer loop
vertex 40 -24.4 3.5
vertex 40 -24.4 13
vertex 36.4 -20.9 3.5
endloop
endfacet
facet normal -0.71 -0.71 0
outer loop
vertex 36.4 -20.9 3.5
vertex 40 -24.4 13
vertex 36.4 -20.9 16.5
endloop
endfacet
facet normal -0.71 -0.71 0
outer loop
vertex 40 -24.4 13
vertex 39.3 -23.7 16.5
vertex 36.4 -20.9 16.5
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 36.4 -20.9 3.5
vertex 20.9 -36.4 3.5
vertex 24.4 -40 3.5
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 40 -24.4 3.5
vertex 36.4 -20.9 3.5
vertex 24.4 -40 3.5
endloop
endfacet
facet normal -0.41 0.91 0
outer loop
vertex -22.1 4.1 20
vertex -22.8 3.8 19.6
vertex -22.8 3.8 20
endloop
endfacet
facet normal -0.41 0.91 0
outer loop
vertex -22.8 3.8 19.6
vertex -23.2 3.6 20
vertex -22.8 3.8 20
endloop
endfacet
facet normal -0.41 0.91 0
outer loop
vertex -21 4.6 0
vertex -22.8 3.8 0
vertex -22.8 3.8 0.4
endloop
endfacet
facet normal -0.41 0.91 0
outer loop
vertex -22.8 3.8 0
vertex -23.2 3.6 0
vertex -22.8 3.8 0.4
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -21 -4.6 0
vertex -22.8 -3.8 0
vertex -21 4.6 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -21 4.6 0
vertex -22.8 -3.8 0
vertex -22.8 3.8 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -22.8 3.8 0
vertex -23.2 -3.6 0
vertex -23.2 3.6 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -22.8 -3.8 0
vertex -23.2 -3.6 0
vertex -22.8 3.8 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -23.2 3.6 0
vertex -32.4 -12.8 0
vertex -32.4 12.8 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -23.2 -3.6 0
vertex -32.4 -12.8 0
vertex -23.2 3.6 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -32.4 12.8 0
vertex -44.5 -17.8 0
vertex -44.5 17.8 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -32.4 -12.8 0
vertex -44.5 -17.8 0
vertex -32.4 12.8 0
endloop
endfacet
facet normal 0.5 0.5 -0.71
outer loop
vertex -32.2 13.1 0.4
vertex -22.8 3.8 0.4
vertex -23.2 3.6 0
endloop
endfacet
facet normal 0.5 0.5 -0.71
outer loop
vertex -32.2 13.1 0.4
vertex -23.2 3.6 0
vertex -32.4 12.8 0
endloop
endfacet
facet normal 0.71 0.71 0
outer loop
vertex -22.8 3.8 0.4
vertex -32.2 13.1 0.4
vertex -22.8 3.8 19.6
endloop
endfacet
facet normal 0.71 0.71 0
outer loop
vertex -22.8 3.8 19.6
vertex -32.2 13.1 0.4
vertex -32.2 13.1 19.6
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -22.1 -4.1 20
vertex -22.1 4.1 20
vertex -22.8 3.8 20
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -22.8 -3.8 20
vertex -22.1 -4.1 20
vertex -22.8 3.8 20
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -23.2 -3.6 20
vertex -22.8 3.8 20
vertex -23.2 3.6 20
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -23.2 -3.6 20
vertex -22.8 -3.8 20
vertex -22.8 3.8 20
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -32.4 -12.8 20
vertex -23.2 3.6 20
vertex -32.4 12.8 20
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -32.4 -12.8 20
vertex -23.2 -3.6 20
vertex -23.2 3.6 20
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -43.5 -17.4 20
vertex -32.4 12.8 20
vertex -43.5 17.4 20
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -43.5 -17.4 20
vertex -32.4 -12.8 20
vertex -32.4 12.8 20
endloop
endfacet
facet normal 0.5 0.5 0.71
outer loop
vertex -32.2 13.1 19.6
vertex -23.2 3.6 20
vertex -22.8 3.8 19.6
endloop
endfacet
facet normal 0.5 0.5 0.71
outer loop
vertex -32.4 12.8 20
vertex -23.2 3.6 20
vertex -32.2 13.1 19.6
endloop
endfacet
facet normal -0.41 -0.91 0
outer loop
vertex -23.2 -3.6 20
vertex -22.8 -3.8 19.6
vertex -22.8 -3.8 20
endloop
endfacet
facet normal -0.41 -0.91 0
outer loop
vertex -22.8 -3.8 19.6
vertex -22.1 -4.1 20
vertex -22.8 -3.8 20
endloop
endfacet
facet normal -0.41 -0.91 0
outer loop
vertex -23.2 -3.6 0
vertex -22.8 -3.8 0
vertex -22.8 -3.8 0.4
endloop
endfacet
facet normal -0.41 -0.91 0
outer loop
vertex -22.8 -3.8 0
vertex -21 -4.6 0
vertex -22.8 -3.8 0.4
endloop
endfacet
facet normal 0.27 0.65 -0.71
outer loop
vertex -44.5 17.8 0
vertex -32.2 13.1 0.4
vertex -32.4 12.8 0
endloop
endfacet
facet normal 0.27 0.65 -0.71
outer loop
vertex -44.9 18.4 0.4
vertex -32.2 13.1 0.4
vertex -44.5 17.8 0
endloop
endfacet
facet normal -0.71 0 -0.71
outer loop
vertex -45.5 18.6 1
vertex -44.9 18.4 0.4
vertex -44.5 17.8 0
endloop
endfacet
facet normal -0.71 0 -0.71
outer loop
vertex -44.5 -17.8 0
vertex -45.5 18.6 1
vertex -44.5 17.8 0
endloop
endfacet
facet normal -0.71 0 -0.71
outer loop
vertex -45.5 -18.6 1
vertex -44.5 -17.8 0
vertex -44.9 -18.4 0.4
endloop
endfacet
facet normal -0.71 0 -0.71
outer loop
vertex -45.5 -18.6 1
vertex -45.5 18.6 1
vertex -44.5 -17.8 0
endloop
endfacet
facet normal 0.27 -0.65 -0.71
outer loop
vertex -32.2 -13.1 0.4
vertex -44.5 -17.8 0
vertex -32.4 -12.8 0
endloop
endfacet
facet normal 0.27 -0.65 -0.71
outer loop
vertex -32.2 -13.1 0.4
vertex -44.9 -18.4 0.4
vertex -44.5 -17.8 0
endloop
endfacet
facet normal 0.5 -0.5 -0.71
outer loop
vertex -23.2 -3.6 0
vertex -32.2 -13.1 0.4
vertex -32.4 -12.8 0
endloop
endfacet
facet normal 0.5 -0.5 -0.71
outer loop
vertex -22.8 -3.8 0.4
vertex -32.2 -13.1 0.4
vertex -23.2 -3.6 0
endloop
endfacet
facet normal 0.38 0.92 0
outer loop
vertex -32.2 13.1 19.6
vertex -45.5 18.6 13
vertex -43.6 17.9 19.6
endloop
endfacet
facet normal 0.38 0.92 0
outer loop
vertex -32.2 13.1 0.4
vertex -44.9 18.4 0.4
vertex -45.5 18.6 13
endloop
endfacet
facet normal 0.38 0.92 0
outer loop
vertex -44.9 18.4 0.4
vertex -45.5 18.6 1
vertex -45.5 18.6 13
endloop
endfacet
facet normal -0.96 0 0.28
outer loop
vertex -43.5 -17.4 20
vertex -45.5 -12 13
vertex -43.6 -17.9 19.6
endloop
endfacet
facet normal -0.96 0 0.28
outer loop
vertex -43.6 -17.9 19.6
vertex -45.5 -12 13
vertex -45.5 -18.6 13
endloop
endfacet
facet normal -0.96 0 0.28
outer loop
vertex -43.5 -17.4 20
vertex -44.9 -6.2 15
vertex -45.5 -12 13
endloop
endfacet
facet normal -0.96 0 0.28
outer loop
vertex -43.5 -17.4 20
vertex -44.8 0 15.6
vertex -44.9 -6.2 15
endloop
endfacet
facet normal -0.96 0 0.28
outer loop
vertex -44.8 0 15.6
vertex -43.5 17.4 20
vertex -44.9 6.2 15
endloop
endfacet
facet normal -0.96 0 0.28
outer loop
vertex -43.6 17.9 19.6
vertex -45.5 12 13
vertex -43.5 17.4 20
endloop
endfacet
facet normal -0.96 0 0.28
outer loop
vertex -43.5 17.4 20
vertex -45.5 12 13
vertex -44.9 6.2 15
endloop
endfacet
facet normal -0.96 0 0.28
outer loop
vertex -43.6 17.9 19.6
vertex -45.5 18.6 13
vertex -45.5 12 13
endloop
endfacet
facet normal -0.96 0 0.28
outer loop
vertex -43.5 -17.4 20
vertex -43.5 17.4 20
vertex -44.8 0 15.6
endloop
endfacet
facet normal 0.27 -0.65 0.71
outer loop
vertex -43.6 -17.9 19.6
vertex -32.2 -13.1 19.6
vertex -43.5 -17.4 20
endloop
endfacet
facet normal 0.27 -0.65 0.71
outer loop
vertex -43.5 -17.4 20
vertex -32.2 -13.1 19.6
vertex -32.4 -12.8 20
endloop
endfacet
facet normal 0.27 0.65 0.71
outer loop
vertex -32.2 13.1 19.6
vertex -43.5 17.4 20
vertex -32.4 12.8 20
endloop
endfacet
facet normal 0.27 0.65 0.71
outer loop
vertex -32.2 13.1 19.6
vertex -43.6 17.9 19.6
vertex -43.5 17.4 20
endloop
endfacet
facet normal 0.5 -0.5 0.71
outer loop
vertex -32.2 -13.1 19.6
vertex -23.2 -3.6 20
vertex -32.4 -12.8 20
endloop
endfacet
facet normal 0.5 -0.5 0.71
outer loop
vertex -32.2 -13.1 19.6
vertex -22.8 -3.8 19.6
vertex -23.2 -3.6 20
endloop
endfacet
facet normal 0.71 -0.71 0
outer loop
vertex -32.2 -13.1 0.4
vertex -22.8 -3.8 0.4
vertex -32.2 -13.1 19.6
endloop
endfacet
facet normal 0.71 -0.71 0
outer loop
vertex -32.2 -13.1 19.6
vertex -22.8 -3.8 0.4
vertex -22.8 -3.8 19.6
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -45.5 18.6 13
vertex -45.5 12.9 12.1
vertex -45.5 12 13
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -45.5 18.6 13
vertex -45.5 13.6 11
vertex -45.5 12.9 12.1
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -45.5 18.6 13
vertex -45.5 14 9
vertex -45.5 13.6 11
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -45.5 14 9
vertex -45.5 18.6 1
vertex -45.5 13.6 7
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -45.5 18.6 13
vertex -45.5 18.6 1
vertex -45.5 14 9
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -45.5 18.6 1
vertex -45.5 12.5 5.5
vertex -45.5 13.6 7
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -45.5 18.6 1
vertex -45.5 10.6 3.9
vertex -45.5 12.5 5.5
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -45.5 18.6 1
vertex -45.5 6.5 2.3
vertex -45.5 10.6 3.9
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -45.5 -13.3 11.5
vertex -45.5 -18.6 13
vertex -45.5 -12 13
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -45.5 -14 9.6
vertex -45.5 -18.6 13
vertex -45.5 -13.3 11.5
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -45.5 -14 9.6
vertex -45.5 -13.8 7.6
vertex -45.5 -18.6 13
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -45.5 -12.8 5.8
vertex -45.5 -18.6 1
vertex -45.5 -13.8 7.6
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -45.5 -10.4 3.8
vertex -45.5 -18.6 1
vertex -45.5 -12.8 5.8
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -45.5 -6.9 2.4
vertex -45.5 -18.6 1
vertex -45.5 -10.4 3.8
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -45.5 -13.8 7.6
vertex -45.5 -18.6 1
vertex -45.5 -18.6 13
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -45.5 18.6 1
vertex -45.5 -18.6 1
vertex -45.5 0 1.5
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -45.5 18.6 1
vertex -45.5 0 1.5
vertex -45.5 6.5 2.3
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -45.5 0 1.5
vertex -45.5 -18.6 1
vertex -45.5 -6.9 2.4
endloop
endfacet
facet normal 0.38 -0.92 0
outer loop
vertex -45.5 -18.6 13
vertex -32.2 -13.1 19.6
vertex -43.6 -17.9 19.6
endloop
endfacet
facet normal 0.38 -0.92 0
outer loop
vertex -45.5 -18.6 1
vertex -44.9 -18.4 0.4
vertex -45.5 -18.6 13
endloop
endfacet
facet normal 0.38 -0.92 0
outer loop
vertex -44.9 -18.4 0.4
vertex -32.2 -13.1 0.4
vertex -45.5 -18.6 13
endloop
endfacet
facet normal -0.89 -0.07 -0.46
outer loop
vertex -43.9 6.4 13
vertex -43 0 12.2
vertex -44.8 0 15.6
endloop
endfacet
facet normal -0.89 -0.07 -0.46
outer loop
vertex -43.9 6.4 13
vertex -44.8 0 15.6
vertex -44.9 6.2 15
endloop
endfacet
facet normal -0.99 -0.08 -0.12
outer loop
vertex -43.2 6.5 9
vertex -42.5 0 8.4
vertex -43 0 12.2
endloop
endfacet
facet normal -0.98 -0.11 -0.18
outer loop
vertex -43.2 6.5 9
vertex -43 0 12.2
vertex -43.9 6.4 13
endloop
endfacet
facet normal -0.77 -0.28 -0.58
outer loop
vertex -45.1 10.8 13
vertex -44.9 6.2 15
vertex -45.5 12 13
endloop
endfacet
facet normal -0.9 -0.33 -0.3
outer loop
vertex -45.1 10.8 13
vertex -45.5 12 13
vertex -45.5 12.9 12.1
endloop
endfacet
facet normal -0.86 -0.23 -0.46
outer loop
vertex -45.1 10.8 13
vertex -43.9 6.4 13
vertex -44.9 6.2 15
endloop
endfacet
facet normal -0.97 -0.08 0.23
outer loop
vertex -43.7 6.4 5.5
vertex -43.4 0 4.7
vertex -42.5 0 8.4
endloop
endfacet
facet normal -0.86 -0.19 0.47
outer loop
vertex -43.7 6.4 5.5
vertex -45.5 10.6 3.9
vertex -45.5 6.5 2.3
endloop
endfacet
facet normal -0.98 -0.11 0.16
outer loop
vertex -43.7 6.4 5.5
vertex -42.5 0 8.4
vertex -43.2 6.5 9
endloop
endfacet
facet normal -0.94 -0.29 -0.18
outer loop
vertex -44.3 11 9
vertex -45.5 12.9 12.1
vertex -45.5 13.6 11
endloop
endfacet
facet normal -0.95 -0.25 -0.18
outer loop
vertex -44.3 11 9
vertex -43.9 6.4 13
vertex -45.1 10.8 13
endloop
endfacet
facet normal -0.94 -0.28 -0.19
outer loop
vertex -44.3 11 9
vertex -45.1 10.8 13
vertex -45.5 12.9 12.1
endloop
endfacet
facet normal -0.95 -0.25 -0.18
outer loop
vertex -44.3 11 9
vertex -43.2 6.5 9
vertex -43.9 6.4 13
endloop
endfacet
facet normal -0.92 -0.39 0.09
outer loop
vertex -45 12.7 9
vertex -45.5 14 9
vertex -45.5 13.6 7
endloop
endfacet
facet normal -0.92 -0.39 -0.09
outer loop
vertex -45 12.7 9
vertex -45.5 13.6 11
vertex -45.5 14 9
endloop
endfacet
facet normal -0.93 -0.35 -0.11
outer loop
vertex -45 12.7 9
vertex -44.3 11 9
vertex -45.5 13.6 11
endloop
endfacet
facet normal -0.93 -0.34 0.11
outer loop
vertex -45 12.7 9
vertex -45.5 13.6 7
vertex -44.3 11 9
endloop
endfacet
facet normal -0.83 -0.06 0.55
outer loop
vertex -45.4 6.1 2.3
vertex -45.5 0 1.5
vertex -43.4 0 4.7
endloop
endfacet
facet normal -0.51 -0.1 0.86
outer loop
vertex -45.4 6.1 2.3
vertex -45.5 6.5 2.3
vertex -45.5 0 1.5
endloop
endfacet
facet normal -0.86 -0.17 0.48
outer loop
vertex -45.4 6.1 2.3
vertex -43.7 6.4 5.5
vertex -45.5 6.5 2.3
endloop
endfacet
facet normal -0.87 -0.1 0.48
outer loop
vertex -45.4 6.1 2.3
vertex -43.4 0 4.7
vertex -43.7 6.4 5.5
endloop
endfacet
facet normal -0.86 -0.32 0.39
outer loop
vertex -44.9 10.8 5.5
vertex -45.5 12.5 5.5
vertex -45.5 10.6 3.9
endloop
endfacet
facet normal -0.91 -0.34 0.23
outer loop
vertex -44.9 10.8 5.5
vertex -45.5 13.6 7
vertex -45.5 12.5 5.5
endloop
endfacet
facet normal -0.95 -0.25 0.16
outer loop
vertex -44.9 10.8 5.5
vertex -43.7 6.4 5.5
vertex -43.2 6.5 9
endloop
endfacet
facet normal -0.95 -0.25 0.16
outer loop
vertex -44.9 10.8 5.5
vertex -43.2 6.5 9
vertex -44.3 11 9
endloop
endfacet
facet normal -0.89 -0.24 0.39
outer loop
vertex -44.9 10.8 5.5
vertex -45.5 10.6 3.9
vertex -43.7 6.4 5.5
endloop
endfacet
facet normal -0.94 -0.31 0.17
outer loop
vertex -44.9 10.8 5.5
vertex -44.3 11 9
vertex -45.5 13.6 7
endloop
endfacet
facet normal -0.89 0.07 -0.46
outer loop
vertex -43 0 12.2
vertex -44.9 -6.2 15
vertex -44.8 0 15.6
endloop
endfacet
facet normal -0.83 0.07 0.55
outer loop
vertex -45.5 0 1.5
vertex -45.5 -6.9 2.4
vertex -43.4 0 4.7
endloop
endfacet
facet normal -0.94 0.26 -0.21
outer loop
vertex -44.8 -12.3 9.6
vertex -45.5 -13.3 11.5
vertex -45.5 -12 13
endloop
endfacet
facet normal -0.91 0.38 -0.13
outer loop
vertex -44.8 -12.3 9.6
vertex -45.5 -14 9.6
vertex -45.5 -13.3 11.5
endloop
endfacet
facet normal -0.92 0.38 0.04
outer loop
vertex -44.8 -12.3 9.6
vertex -45.5 -13.8 7.6
vertex -45.5 -14 9.6
endloop
endfacet
facet normal -0.84 0.25 -0.49
outer loop
vertex -44.1 -7.2 13
vertex -45.5 -12 13
vertex -44.9 -6.2 15
endloop
endfacet
facet normal -0.9 0.09 -0.43
outer loop
vertex -44.1 -7.2 13
vertex -44.9 -6.2 15
vertex -43 0 12.2
endloop
endfacet
facet normal -0.91 0.36 0.2
outer loop
vertex -45.3 -12.1 5.8
vertex -45.5 -12.8 5.8
vertex -45.5 -13.8 7.6
endloop
endfacet
facet normal -0.85 0.34 0.4
outer loop
vertex -45.3 -12.1 5.8
vertex -45.5 -10.4 3.8
vertex -45.5 -12.8 5.8
endloop
endfacet
facet normal -0.95 0.29 0.12
outer loop
vertex -45.3 -12.1 5.8
vertex -45.5 -13.8 7.6
vertex -44.8 -12.3 9.6
endloop
endfacet
facet normal -0.99 0.09 -0.12
outer loop
vertex -43.3 -7.4 9.6
vertex -43 0 12.2
vertex -42.5 0 8.4
endloop
endfacet
facet normal -0.97 0.12 -0.21
outer loop
vertex -43.3 -7.4 9.6
vertex -44.1 -7.2 13
vertex -43 0 12.2
endloop
endfacet
facet normal -0.94 0.28 -0.21
outer loop
vertex -43.3 -7.4 9.6
vertex -44.8 -12.3 9.6
vertex -45.5 -12 13
endloop
endfacet
facet normal -0.94 0.28 -0.21
outer loop
vertex -43.3 -7.4 9.6
vertex -45.5 -12 13
vertex -44.1 -7.2 13
endloop
endfacet
facet normal -0.97 0.09 0.23
outer loop
vertex -43.8 -7.3 5.8
vertex -42.5 0 8.4
vertex -43.4 0 4.7
endloop
endfacet
facet normal -0.87 0.19 0.46
outer loop
vertex -43.8 -7.3 5.8
vertex -45.5 -6.9 2.4
vertex -45.5 -10.4 3.8
endloop
endfacet
facet normal -0.95 0.29 0.12
outer loop
vertex -43.8 -7.3 5.8
vertex -44.8 -12.3 9.6
vertex -43.3 -7.4 9.6
endloop
endfacet
facet normal -0.98 0.13 0.12
outer loop
vertex -43.8 -7.3 5.8
vertex -43.3 -7.4 9.6
vertex -42.5 0 8.4
endloop
endfacet
facet normal -0.95 0.29 0.12
outer loop
vertex -43.8 -7.3 5.8
vertex -45.3 -12.1 5.8
vertex -44.8 -12.3 9.6
endloop
endfacet
facet normal -0.88 0.12 0.46
outer loop
vertex -43.8 -7.3 5.8
vertex -43.4 0 4.7
vertex -45.5 -6.9 2.4
endloop
endfacet
facet normal -0.9 0.27 0.35
outer loop
vertex -43.8 -7.3 5.8
vertex -45.5 -10.4 3.8
vertex -45.3 -12.1 5.8
endloop
endfacet
facet normal 0.93 -0.36 0
outer loop
vertex 18.5 12.8 20
vertex 18.8 13.5 19.6
vertex 18.8 13.5 20
endloop
endfacet
facet normal 0.93 -0.36 0
outer loop
vertex 18.8 13.5 19.6
vertex 18.9 13.9 20
vertex 18.8 13.5 20
endloop
endfacet
facet normal 0.93 -0.36 0
outer loop
vertex 18.1 11.6 0
vertex 18.8 13.5 0
vertex 18.8 13.5 0.4
endloop
endfacet
facet normal 0.93 -0.36 0
outer loop
vertex 18.8 13.5 0
vertex 18.9 13.9 0
vertex 18.8 13.5 0.4
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 11.6 18.1 0
vertex 13.5 18.8 0
vertex 18.1 11.6 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 18.1 11.6 0
vertex 13.5 18.8 0
vertex 18.8 13.5 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 18.8 13.5 0
vertex 13.9 18.9 0
vertex 18.9 13.9 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 13.5 18.8 0
vertex 13.9 18.9 0
vertex 18.8 13.5 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 18.9 13.9 0
vertex 13.9 31.9 0
vertex 31.9 13.9 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 13.9 18.9 0
vertex 13.9 31.9 0
vertex 18.9 13.9 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 31.9 13.9 0
vertex 18.9 44.1 0
vertex 44.1 18.9 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 13.9 31.9 0
vertex 18.9 44.1 0
vertex 31.9 13.9 0
endloop
endfacet
facet normal 0 -0.71 -0.71
outer loop
vertex 32 13.5 0.4
vertex 18.8 13.5 0.4
vertex 18.9 13.9 0
endloop
endfacet
facet normal 0 -0.71 -0.71
outer loop
vertex 32 13.5 0.4
vertex 18.9 13.9 0
vertex 31.9 13.9 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 18.8 13.5 0.4
vertex 32 13.5 0.4
vertex 18.8 13.5 19.6
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 18.8 13.5 19.6
vertex 32 13.5 0.4
vertex 32 13.5 19.6
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 13.5 18.8 20
vertex 12.8 18.5 20
vertex 18.5 12.8 20
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 13.5 18.8 20
vertex 18.5 12.8 20
vertex 18.8 13.5 20
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 13.9 18.9 20
vertex 18.8 13.5 20
vertex 18.9 13.9 20
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 13.9 18.9 20
vertex 13.5 18.8 20
vertex 18.8 13.5 20
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 13.9 31.9 20
vertex 18.9 13.9 20
vertex 31.9 13.9 20
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 13.9 31.9 20
vertex 13.9 18.9 20
vertex 18.9 13.9 20
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 18.5 43.1 20
vertex 31.9 13.9 20
vertex 43.1 18.5 20
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 18.5 43.1 20
vertex 13.9 31.9 20
vertex 31.9 13.9 20
endloop
endfacet
facet normal 0 -0.71 0.71
outer loop
vertex 32 13.5 19.6
vertex 18.9 13.9 20
vertex 18.8 13.5 19.6
endloop
endfacet
facet normal 0 -0.71 0.71
outer loop
vertex 31.9 13.9 20
vertex 18.9 13.9 20
vertex 32 13.5 19.6
endloop
endfacet
facet normal -0.36 0.93 0
outer loop
vertex 13.9 18.9 20
vertex 13.5 18.8 19.6
vertex 13.5 18.8 20
endloop
endfacet
facet normal -0.36 0.93 0
outer loop
vertex 13.5 18.8 19.6
vertex 12.8 18.5 20
vertex 13.5 18.8 20
endloop
endfacet
facet normal -0.36 0.93 0
outer loop
vertex 13.9 18.9 0
vertex 13.5 18.8 0
vertex 13.5 18.8 0.4
endloop
endfacet
facet normal -0.36 0.93 0
outer loop
vertex 13.5 18.8 0
vertex 11.6 18.1 0
vertex 13.5 18.8 0.4
endloop
endfacet
facet normal 0.27 -0.65 -0.71
outer loop
vertex 44.1 18.9 0
vertex 32 13.5 0.4
vertex 31.9 13.9 0
endloop
endfacet
facet normal 0.27 -0.65 -0.71
outer loop
vertex 44.8 18.8 0.4
vertex 32 13.5 0.4
vertex 44.1 18.9 0
endloop
endfacet
facet normal 0.5 0.5 -0.71
outer loop
vertex 45.4 19 1
vertex 44.8 18.8 0.4
vertex 44.1 18.9 0
endloop
endfacet
facet normal 0.5 0.5 -0.71
outer loop
vertex 19 45.4 1
vertex 44.1 18.9 0
vertex 18.9 44.1 0
endloop
endfacet
facet normal 0.5 0.5 -0.71
outer loop
vertex 19 45.4 1
vertex 18.9 44.1 0
vertex 18.8 44.8 0.4
endloop
endfacet
facet normal 0.5 0.5 -0.71
outer loop
vertex 19 45.4 1
vertex 45.4 19 1
vertex 44.1 18.9 0
endloop
endfacet
facet normal -0.65 0.27 -0.71
outer loop
vertex 13.5 32 0.4
vertex 18.9 44.1 0
vertex 13.9 31.9 0
endloop
endfacet
facet normal -0.65 0.27 -0.71
outer loop
vertex 13.5 32 0.4
vertex 18.8 44.8 0.4
vertex 18.9 44.1 0
endloop
endfacet
facet normal -0.71 0 -0.71
outer loop
vertex 13.9 18.9 0
vertex 13.5 32 0.4
vertex 13.9 31.9 0
endloop
endfacet
facet normal -0.71 0 -0.71
outer loop
vertex 13.5 18.8 0.4
vertex 13.5 32 0.4
vertex 13.9 18.9 0
endloop
endfacet
facet normal 0.38 -0.92 0
outer loop
vertex 32 13.5 19.6
vertex 45.4 19 13
vertex 43.5 18.2 19.6
endloop
endfacet
facet normal 0.38 -0.92 0
outer loop
vertex 32 13.5 0.4
vertex 44.8 18.8 0.4
vertex 45.4 19 13
endloop
endfacet
facet normal 0.38 -0.92 0
outer loop
vertex 44.8 18.8 0.4
vertex 45.4 19 1
vertex 45.4 19 13
endloop
endfacet
facet normal 0.68 0.68 0.28
outer loop
vertex 18.5 43.1 20
vertex 19 45.4 13
vertex 18.2 43.5 19.6
endloop
endfacet
facet normal 0.68 0.68 0.28
outer loop
vertex 43.5 18.2 19.6
vertex 45.4 19 13
vertex 43.1 18.5 20
endloop
endfacet
facet normal 0.68 0.68 0.28
outer loop
vertex 43.1 18.5 20
vertex 45.4 19 13
vertex 18.5 43.1 20
endloop
endfacet
facet normal 0.68 0.68 0.28
outer loop
vertex 18.5 43.1 20
vertex 45.4 19 13
vertex 19 45.4 13
endloop
endfacet
facet normal -0.65 0.27 0.71
outer loop
vertex 18.2 43.5 19.6
vertex 13.5 32 19.6
vertex 18.5 43.1 20
endloop
endfacet
facet normal -0.65 0.27 0.71
outer loop
vertex 18.5 43.1 20
vertex 13.5 32 19.6
vertex 13.9 31.9 20
endloop
endfacet
facet normal 0.27 -0.65 0.71
outer loop
vertex 32 13.5 19.6
vertex 43.1 18.5 20
vertex 31.9 13.9 20
endloop
endfacet
facet normal 0.27 -0.65 0.71
outer loop
vertex 32 13.5 19.6
vertex 43.5 18.2 19.6
vertex 43.1 18.5 20
endloop
endfacet
facet normal -0.71 0 0.71
outer loop
vertex 13.5 32 19.6
vertex 13.9 18.9 20
vertex 13.9 31.9 20
endloop
endfacet
facet normal -0.71 0 0.71
outer loop
vertex 13.5 32 19.6
vertex 13.5 18.8 19.6
vertex 13.9 18.9 20
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 13.5 32 0.4
vertex 13.5 18.8 0.4
vertex 13.5 32 19.6
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 13.5 32 19.6
vertex 13.5 18.8 0.4
vertex 13.5 18.8 19.6
endloop
endfacet
facet normal 0.71 0.71 0
outer loop
vertex 45.4 19 1
vertex 19 45.4 13
vertex 45.4 19 13
endloop
endfacet
facet normal 0.71 0.71 0
outer loop
vertex 45.4 19 1
vertex 19 45.4 1
vertex 19 45.4 13
endloop
endfacet
facet normal -0.92 0.38 0
outer loop
vertex 19 45.4 13
vertex 13.5 32 19.6
vertex 18.2 43.5 19.6
endloop
endfacet
facet normal -0.92 0.38 0
outer loop
vertex 19 45.4 1
vertex 18.8 44.8 0.4
vertex 19 45.4 13
endloop
endfacet
facet normal -0.92 0.38 0
outer loop
vertex 18.8 44.8 0.4
vertex 13.5 32 0.4
vertex 19 45.4 13
endloop
endfacet
facet normal 0.91 0.41 0
outer loop
vertex 4.1 22.1 20
vertex 3.8 22.8 19.6
vertex 3.8 22.8 20
endloop
endfacet
facet normal 0.91 0.41 0
outer loop
vertex 3.8 22.8 19.6
vertex 3.6 23.2 20
vertex 3.8 22.8 20
endloop
endfacet
facet normal 0.91 0.41 0
outer loop
vertex 4.6 21 0
vertex 3.8 22.8 0
vertex 3.8 22.8 0.4
endloop
endfacet
facet normal 0.91 0.41 0
outer loop
vertex 3.8 22.8 0
vertex 3.6 23.2 0
vertex 3.8 22.8 0.4
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 3.6 23.2 0
vertex 8.8 32 0
vertex 9.4 31.8 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 3.6 23.2 0
vertex 7.9 32.2 0
vertex 8.8 32 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 3.6 23.2 0
vertex 7.3 32.4 0
vertex 7.9 32.2 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 3.6 23.2 0
vertex 6.4 32.6 0
vertex 7.3 32.4 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -4.6 21 0
vertex -3.8 22.8 0
vertex 4.6 21 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 4.6 21 0
vertex -3.8 22.8 0
vertex 3.8 22.8 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 3.8 22.8 0
vertex -3.6 23.2 0
vertex 3.6 23.2 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -3.8 22.8 0
vertex -3.6 23.2 0
vertex 3.8 22.8 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 3.6 23.2 0
vertex 5.8 32.7 0
vertex 6.4 32.6 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 3.6 23.2 0
vertex 4.9 32.8 0
vertex 5.8 32.7 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 3.6 23.2 0
vertex 4.3 32.9 0
vertex 4.9 32.8 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 3.6 23.2 0
vertex 3.4 33 0
vertex 4.3 32.9 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 3.6 23.2 0
vertex 2.7 33.1 0
vertex 3.4 33 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 12.8 32.4 0
vertex 13.4 44.5 0
vertex 17.8 44.5 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 3.6 23.2 0
vertex 1.9 33.1 0
vertex 2.7 33.1 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 3.6 23.2 0
vertex 1.2 33.2 0
vertex 1.9 33.1 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 3.6 23.2 0
vertex 0.3 33.2 0
vertex 1.2 33.2 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 3.6 23.2 0
vertex -0.3 33.2 0
vertex 0.3 33.2 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -3.6 23.2 0
vertex -0.3 33.2 0
vertex 3.6 23.2 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -3.6 23.2 0
vertex -1.2 33.2 0
vertex -0.3 33.2 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -3.6 23.2 0
vertex -1.9 33.1 0
vertex -1.2 33.2 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -3.6 23.2 0
vertex -2.7 33.1 0
vertex -1.9 33.1 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -3.6 23.2 0
vertex -3.4 33 0
vertex -2.7 33.1 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -3.6 23.2 0
vertex -4.3 32.9 0
vertex -3.4 33 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 4.9 32.8 0
vertex 6.8 44.5 0
vertex 5.8 32.7 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -3.6 23.2 0
vertex -4.9 32.8 0
vertex -4.3 32.9 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -3.6 23.2 0
vertex -5.8 32.7 0
vertex -4.9 32.8 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -3.6 23.2 0
vertex -6.4 32.6 0
vertex -5.8 32.7 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -3.6 23.2 0
vertex -7.3 32.4 0
vertex -6.4 32.6 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 3.4 33 0
vertex 4.7 44.5 0
vertex 4.3 32.9 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 4.3 32.9 0
vertex 4.7 44.5 0
vertex 5.6 44.5 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -3.6 23.2 0
vertex -7.9 32.2 0
vertex -7.3 32.4 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -3.6 23.2 0
vertex -8.8 32 0
vertex -7.9 32.2 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -3.6 23.2 0
vertex -9.4 31.8 0
vertex -8.8 32 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 1.9 33.1 0
vertex 2.7 44.5 0
vertex 2.7 33.1 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 2.7 33.1 0
vertex 2.7 44.5 0
vertex 3.5 44.5 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 0.3 33.2 0
vertex 0.6 44.5 0
vertex 1.2 33.2 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 1.2 33.2 0
vertex 0.6 44.5 0
vertex 1.5 44.5 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -1.2 33.2 0
vertex -0.6 44.5 0
vertex -0.3 33.2 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -1.2 33.2 0
vertex -1.5 44.5 0
vertex -0.6 44.5 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -2.7 33.1 0
vertex -2.7 44.5 0
vertex -1.9 33.1 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -2.7 33.1 0
vertex -3.5 44.5 0
vertex -2.7 44.5 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -4.3 32.9 0
vertex -4.7 44.5 0
vertex -3.4 33 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -4.3 32.9 0
vertex -5.6 44.5 0
vertex -4.7 44.5 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -5.8 32.7 0
vertex -6.8 44.5 0
vertex -4.9 32.8 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -12.8 32.4 0
vertex -17.8 44.5 0
vertex -13.4 44.5 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 9.4 31.8 0
vertex 13.4 44.5 0
vertex 12.8 32.4 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 12 44.5 0
vertex 8.8 32 0
vertex 7.9 32.2 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 12 44.5 0
vertex 7.9 32.2 0
vertex 11.1 44.5 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 9.8 44.5 0
vertex 7.3 32.4 0
vertex 9 44.5 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 6.4 32.6 0
vertex 9 44.5 0
vertex 7.3 32.4 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 7.7 44.5 0
vertex 5.8 32.7 0
vertex 6.8 44.5 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -5.8 32.7 0
vertex -7.7 44.5 0
vertex -6.8 44.5 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -9 44.5 0
vertex -6.4 32.6 0
vertex -7.3 32.4 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -7.3 32.4 0
vertex -9.8 44.5 0
vertex -9 44.5 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -11.1 44.5 0
vertex -7.9 32.2 0
vertex -8.8 32 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -8.8 32 0
vertex -12 44.5 0
vertex -11.1 44.5 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -13.4 44.5 0
vertex -9.4 31.8 0
vertex -12.8 32.4 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -3.6 23.2 0
vertex -12.8 32.4 0
vertex -9.4 31.8 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 12.8 32.4 0
vertex 3.6 23.2 0
vertex 9.4 31.8 0
endloop
endfacet
facet normal 0.5 -0.5 -0.71
outer loop
vertex 13.1 32.2 0.4
vertex 3.8 22.8 0.4
vertex 3.6 23.2 0
endloop
endfacet
facet normal 0.5 -0.5 -0.71
outer loop
vertex 13.1 32.2 0.4
vertex 3.6 23.2 0
vertex 12.8 32.4 0
endloop
endfacet
facet normal 0.71 -0.71 0
outer loop
vertex 3.8 22.8 0.4
vertex 13.1 32.2 0.4
vertex 3.8 22.8 19.6
endloop
endfacet
facet normal 0.71 -0.71 0
outer loop
vertex 3.8 22.8 19.6
vertex 13.1 32.2 0.4
vertex 13.1 32.2 19.6
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 8.8 32 20
vertex 3.6 23.2 20
vertex 9.4 31.8 20
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 7.9 32.2 20
vertex 3.6 23.2 20
vertex 8.8 32 20
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 7.3 32.4 20
vertex 3.6 23.2 20
vertex 7.9 32.2 20
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 6.4 32.6 20
vertex 3.6 23.2 20
vertex 7.3 32.4 20
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -4.1 22.1 20
vertex 4.1 22.1 20
vertex 3.8 22.8 20
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -3.8 22.8 20
vertex -4.1 22.1 20
vertex 3.8 22.8 20
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -3.6 23.2 20
vertex 3.8 22.8 20
vertex 3.6 23.2 20
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -3.6 23.2 20
vertex -3.8 22.8 20
vertex 3.8 22.8 20
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 5.8 32.7 20
vertex 3.6 23.2 20
vertex 6.4 32.6 20
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 4.9 32.8 20
vertex 3.6 23.2 20
vertex 5.8 32.7 20
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 4.3 32.9 20
vertex 3.6 23.2 20
vertex 4.9 32.8 20
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 3.4 33 20
vertex 3.6 23.2 20
vertex 4.3 32.9 20
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 2.7 33.1 20
vertex 3.6 23.2 20
vertex 3.4 33 20
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 13 43.5 20
vertex 12.8 32.4 20
vertex 17.4 43.5 20
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 1.9 33.1 20
vertex 3.6 23.2 20
vertex 2.7 33.1 20
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 1.2 33.2 20
vertex 3.6 23.2 20
vertex 1.9 33.1 20
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 0.3 33.2 20
vertex 3.6 23.2 20
vertex 1.2 33.2 20
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -0.3 33.2 20
vertex 3.6 23.2 20
vertex 0.3 33.2 20
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -0.3 33.2 20
vertex -3.6 23.2 20
vertex 3.6 23.2 20
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -1.2 33.2 20
vertex -3.6 23.2 20
vertex -0.3 33.2 20
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -1.9 33.1 20
vertex -3.6 23.2 20
vertex -1.2 33.2 20
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -2.7 33.1 20
vertex -3.6 23.2 20
vertex -1.9 33.1 20
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -3.4 33 20
vertex -3.6 23.2 20
vertex -2.7 33.1 20
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 6.7 43.5 20
vertex 4.9 32.8 20
vertex 5.8 32.7 20
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 6.7 43.5 20
vertex 5.8 32.7 20
vertex 7.5 43.5 20
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -4.3 32.9 20
vertex -3.6 23.2 20
vertex -3.4 33 20
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -4.9 32.8 20
vertex -3.6 23.2 20
vertex -4.3 32.9 20
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -5.8 32.7 20
vertex -3.6 23.2 20
vertex -4.9 32.8 20
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 4.6 43.5 20
vertex 3.4 33 20
vertex 4.3 32.9 20
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 4.6 43.5 20
vertex 4.3 32.9 20
vertex 5.5 43.5 20
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -6.4 32.6 20
vertex -3.6 23.2 20
vertex -5.8 32.7 20
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -7.3 32.4 20
vertex -3.6 23.2 20
vertex -6.4 32.6 20
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -7.9 32.2 20
vertex -3.6 23.2 20
vertex -7.3 32.4 20
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -8.8 32 20
vertex -3.6 23.2 20
vertex -7.9 32.2 20
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 2.6 43.5 20
vertex 1.9 33.1 20
vertex 2.7 33.1 20
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 2.6 43.5 20
vertex 2.7 33.1 20
vertex 3.4 43.5 20
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -9.4 31.8 20
vertex -3.6 23.2 20
vertex -8.8 32 20
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 0.6 43.5 20
vertex 0.3 33.2 20
vertex 1.2 33.2 20
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 0.6 43.5 20
vertex 1.2 33.2 20
vertex 1.4 43.5 20
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -0.6 43.5 20
vertex -1.2 33.2 20
vertex -0.3 33.2 20
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -1.4 43.5 20
vertex -1.2 33.2 20
vertex -0.6 43.5 20
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -2.6 43.5 20
vertex -2.7 33.1 20
vertex -1.9 33.1 20
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -3.4 43.5 20
vertex -2.7 33.1 20
vertex -2.6 43.5 20
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -4.6 43.5 20
vertex -4.3 32.9 20
vertex -3.4 33 20
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -5.5 43.5 20
vertex -4.3 32.9 20
vertex -4.6 43.5 20
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -6.7 43.5 20
vertex -5.8 32.7 20
vertex -4.9 32.8 20
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -7.5 43.5 20
vertex -5.8 32.7 20
vertex -6.7 43.5 20
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -17.4 43.5 20
vertex -12.8 32.4 20
vertex -13 43.5 20
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -12.8 32.4 20
vertex -3.6 23.2 20
vertex -9.4 31.8 20
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 3.6 23.2 20
vertex 12.8 32.4 20
vertex 9.4 31.8 20
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 13 43.5 20
vertex 9.4 31.8 20
vertex 12.8 32.4 20
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 8.8 32 20
vertex 11.8 43.5 20
vertex 7.9 32.2 20
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 7.9 32.2 20
vertex 11.8 43.5 20
vertex 10.9 43.5 20
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 7.3 32.4 20
vertex 9.6 43.5 20
vertex 8.8 43.5 20
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 8.8 43.5 20
vertex 6.4 32.6 20
vertex 7.3 32.4 20
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -6.4 32.6 20
vertex -8.8 43.5 20
vertex -7.3 32.4 20
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -9.6 43.5 20
vertex -7.3 32.4 20
vertex -8.8 43.5 20
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -7.9 32.2 20
vertex -10.9 43.5 20
vertex -8.8 32 20
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -11.8 43.5 20
vertex -8.8 32 20
vertex -10.9 43.5 20
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -9.4 31.8 20
vertex -13 43.5 20
vertex -12.8 32.4 20
endloop
endfacet
facet normal 0.5 -0.5 0.71
outer loop
vertex 13.1 32.2 19.6
vertex 3.6 23.2 20
vertex 3.8 22.8 19.6
endloop
endfacet
facet normal 0.5 -0.5 0.71
outer loop
vertex 12.8 32.4 20
vertex 3.6 23.2 20
vertex 13.1 32.2 19.6
endloop
endfacet
facet normal -0.91 0.41 0
outer loop
vertex -3.6 23.2 20
vertex -3.8 22.8 19.6
vertex -3.8 22.8 20
endloop
endfacet
facet normal -0.91 0.41 0
outer loop
vertex -3.8 22.8 19.6
vertex -4.1 22.1 20
vertex -3.8 22.8 20
endloop
endfacet
facet normal -0.91 0.41 0
outer loop
vertex -3.6 23.2 0
vertex -3.8 22.8 0
vertex -3.8 22.8 0.4
endloop
endfacet
facet normal -0.91 0.41 0
outer loop
vertex -3.8 22.8 0
vertex -4.6 21 0
vertex -3.8 22.8 0.4
endloop
endfacet
facet normal 0.65 -0.27 -0.71
outer loop
vertex 17.8 44.5 0
vertex 13.1 32.2 0.4
vertex 12.8 32.4 0
endloop
endfacet
facet normal 0.65 -0.27 -0.71
outer loop
vertex 18.4 44.9 0.4
vertex 13.1 32.2 0.4
vertex 17.8 44.5 0
endloop
endfacet
facet normal -0.5 -0.5 -0.71
outer loop
vertex -3.6 23.2 0
vertex -13.1 32.2 0.4
vertex -12.8 32.4 0
endloop
endfacet
facet normal -0.5 -0.5 -0.71
outer loop
vertex -3.8 22.8 0.4
vertex -13.1 32.2 0.4
vertex -3.6 23.2 0
endloop
endfacet
facet normal -0.65 -0.27 -0.71
outer loop
vertex -13.1 32.2 0.4
vertex -17.8 44.5 0
vertex -12.8 32.4 0
endloop
endfacet
facet normal -0.65 -0.27 -0.71
outer loop
vertex -13.1 32.2 0.4
vertex -18.4 44.9 0.4
vertex -17.8 44.5 0
endloop
endfacet
facet normal 0 0.71 -0.71
outer loop
vertex -17.8 44.5 0
vertex -13.7 45.5 1
vertex -13.4 44.5 0
endloop
endfacet
facet normal 0 0.71 -0.71
outer loop
vertex -18.6 45.5 1
vertex -17.8 44.5 0
vertex -18.4 44.9 0.4
endloop
endfacet
facet normal 0 0.71 -0.71
outer loop
vertex -18.6 45.5 1
vertex -13.7 45.5 1
vertex -17.8 44.5 0
endloop
endfacet
facet normal 0.96 0.3 0
outer loop
vertex -9.4 31.8 0
vertex -13.7 45.5 13
vertex -9.4 31.8 20
endloop
endfacet
facet normal 0.96 0.3 0
outer loop
vertex -9.4 31.8 20
vertex -13.7 45.5 13
vertex -13 43.5 20
endloop
endfacet
facet normal 0.96 0.3 0
outer loop
vertex -9.4 31.8 0
vertex -13.4 44.5 0
vertex -13.7 45.5 13
endloop
endfacet
facet normal 0.96 0.3 0
outer loop
vertex -13.4 44.5 0
vertex -13.7 45.5 1
vertex -13.7 45.5 13
endloop
endfacet
facet normal -0.27 0.96 0
outer loop
vertex -9.4 31.8 20
vertex -8.8 32 20
vertex -9.4 31.8 0
endloop
endfacet
facet normal -0.27 0.96 0
outer loop
vertex -9.4 31.8 0
vertex -8.8 32 20
vertex -8.8 32 0
endloop
endfacet
facet normal -0.97 -0.25 0
outer loop
vertex -12.3 45.5 13
vertex -8.8 32 20
vertex -11.8 43.5 20
endloop
endfacet
facet normal -0.97 -0.25 0
outer loop
vertex -12.3 45.5 1
vertex -12 44.5 0
vertex -12.3 45.5 13
endloop
endfacet
facet normal -0.97 -0.25 0
outer loop
vertex -12.3 45.5 13
vertex -8.8 32 0
vertex -8.8 32 20
endloop
endfacet
facet normal -0.97 -0.25 0
outer loop
vertex -12 44.5 0
vertex -8.8 32 0
vertex -12.3 45.5 13
endloop
endfacet
facet normal 0 0.71 -0.71
outer loop
vertex -11.4 45.5 1
vertex -11.1 44.5 0
vertex -12 44.5 0
endloop
endfacet
facet normal 0 0.71 -0.71
outer loop
vertex -12.3 45.5 1
vertex -11.4 45.5 1
vertex -12 44.5 0
endloop
endfacet
facet normal 0.97 0.25 0
outer loop
vertex -7.9 32.2 0
vertex -11.4 45.5 13
vertex -7.9 32.2 20
endloop
endfacet
facet normal 0.97 0.25 0
outer loop
vertex -7.9 32.2 20
vertex -11.4 45.5 13
vertex -10.9 43.5 20
endloop
endfacet
facet normal 0.97 0.25 0
outer loop
vertex -7.9 32.2 0
vertex -11.1 44.5 0
vertex -11.4 45.5 13
endloop
endfacet
facet normal 0.97 0.25 0
outer loop
vertex -11.1 44.5 0
vertex -11.4 45.5 1
vertex -11.4 45.5 13
endloop
endfacet
facet normal -0.23 0.97 0
outer loop
vertex -7.9 32.2 20
vertex -7.3 32.4 20
vertex -7.9 32.2 0
endloop
endfacet
facet normal -0.23 0.97 0
outer loop
vertex -7.9 32.2 0
vertex -7.3 32.4 20
vertex -7.3 32.4 0
endloop
endfacet
facet normal -0.98 -0.21 0
outer loop
vertex -10 45.5 13
vertex -7.3 32.4 20
vertex -9.6 43.5 20
endloop
endfacet
facet normal -0.98 -0.21 0
outer loop
vertex -10 45.5 1
vertex -9.8 44.5 0
vertex -10 45.5 13
endloop
endfacet
facet normal -0.98 -0.21 0
outer loop
vertex -10 45.5 13
vertex -7.3 32.4 0
vertex -7.3 32.4 20
endloop
endfacet
facet normal -0.98 -0.21 0
outer loop
vertex -9.8 44.5 0
vertex -7.3 32.4 0
vertex -10 45.5 13
endloop
endfacet
facet normal 0 0.71 -0.71
outer loop
vertex -9.2 45.5 1
vertex -9 44.5 0
vertex -9.8 44.5 0
endloop
endfacet
facet normal 0 0.71 -0.71
outer loop
vertex -10 45.5 1
vertex -9.2 45.5 1
vertex -9.8 44.5 0
endloop
endfacet
facet normal 0.98 0.21 0
outer loop
vertex -6.4 32.6 0
vertex -9.2 45.5 13
vertex -6.4 32.6 20
endloop
endfacet
facet normal 0.98 0.21 0
outer loop
vertex -6.4 32.6 20
vertex -9.2 45.5 13
vertex -8.8 43.5 20
endloop
endfacet
facet normal 0.98 0.21 0
outer loop
vertex -6.4 32.6 0
vertex -9 44.5 0
vertex -9.2 45.5 13
endloop
endfacet
facet normal 0.98 0.21 0
outer loop
vertex -9 44.5 0
vertex -9.2 45.5 1
vertex -9.2 45.5 13
endloop
endfacet
facet normal -0.18 0.98 0
outer loop
vertex -6.4 32.6 20
vertex -5.8 32.7 20
vertex -6.4 32.6 0
endloop
endfacet
facet normal -0.18 0.98 0
outer loop
vertex -6.4 32.6 0
vertex -5.8 32.7 20
vertex -5.8 32.7 0
endloop
endfacet
facet normal -0.99 -0.16 0
outer loop
vertex -7.9 45.5 13
vertex -5.8 32.7 20
vertex -7.5 43.5 20
endloop
endfacet
facet normal -0.99 -0.16 0
outer loop
vertex -7.9 45.5 1
vertex -7.7 44.5 0
vertex -7.9 45.5 13
endloop
endfacet
facet normal -0.99 -0.16 0
outer loop
vertex -7.9 45.5 13
vertex -5.8 32.7 0
vertex -5.8 32.7 20
endloop
endfacet
facet normal -0.99 -0.16 0
outer loop
vertex -7.7 44.5 0
vertex -5.8 32.7 0
vertex -7.9 45.5 13
endloop
endfacet
facet normal 0 0.71 -0.71
outer loop
vertex -7 45.5 1
vertex -6.8 44.5 0
vertex -7.7 44.5 0
endloop
endfacet
facet normal 0 0.71 -0.71
outer loop
vertex -7.9 45.5 1
vertex -7 45.5 1
vertex -7.7 44.5 0
endloop
endfacet
facet normal 0.99 0.16 0
outer loop
vertex -4.9 32.8 20
vertex -7 45.5 13
vertex -6.7 43.5 20
endloop
endfacet
facet normal 0.99 0.16 0
outer loop
vertex -4.9 32.8 20
vertex -4.9 32.8 0
vertex -7 45.5 13
endloop
endfacet
facet normal 0.99 0.16 0
outer loop
vertex -4.9 32.8 0
vertex -6.8 44.5 0
vertex -7 45.5 13
endloop
endfacet
facet normal 0.99 0.16 0
outer loop
vertex -6.8 44.5 0
vertex -7 45.5 1
vertex -7 45.5 13
endloop
endfacet
facet normal -0.14 0.99 0
outer loop
vertex -4.9 32.8 0
vertex -4.9 32.8 20
vertex -4.3 32.9 0
endloop
endfacet
facet normal -0.14 0.99 0
outer loop
vertex -4.9 32.8 20
vertex -4.3 32.9 20
vertex -4.3 32.9 0
endloop
endfacet
facet normal -0.99 -0.12 0
outer loop
vertex -5.7 45.5 13
vertex -4.3 32.9 20
vertex -5.5 43.5 20
endloop
endfacet
facet normal -0.99 -0.12 0
outer loop
vertex -5.6 44.5 0
vertex -4.3 32.9 0
vertex -5.7 45.5 1
endloop
endfacet
facet normal -0.99 -0.12 0
outer loop
vertex -5.7 45.5 1
vertex -4.3 32.9 0
vertex -5.7 45.5 13
endloop
endfacet
facet normal -0.99 -0.12 0
outer loop
vertex -5.7 45.5 13
vertex -4.3 32.9 0
vertex -4.3 32.9 20
endloop
endfacet
facet normal 0 0.71 -0.71
outer loop
vertex -4.9 45.5 1
vertex -4.7 44.5 0
vertex -5.6 44.5 0
endloop
endfacet
facet normal 0 0.71 -0.71
outer loop
vertex -5.7 45.5 1
vertex -4.9 45.5 1
vertex -5.6 44.5 0
endloop
endfacet
facet normal 0.99 0.12 0
outer loop
vertex -3.4 33 20
vertex -4.9 45.5 13
vertex -4.6 43.5 20
endloop
endfacet
facet normal 0.99 0.12 0
outer loop
vertex -3.4 33 20
vertex -3.4 33 0
vertex -4.9 45.5 13
endloop
endfacet
facet normal 0.99 0.12 0
outer loop
vertex -4.7 44.5 0
vertex -4.9 45.5 1
vertex -3.4 33 0
endloop
endfacet
facet normal 0.99 0.12 0
outer loop
vertex -3.4 33 0
vertex -4.9 45.5 1
vertex -4.9 45.5 13
endloop
endfacet
facet normal -0.09 1 0
outer loop
vertex -3.4 33 20
vertex -2.7 33.1 20
vertex -3.4 33 0
endloop
endfacet
facet normal -0.09 1 0
outer loop
vertex -3.4 33 0
vertex -2.7 33.1 20
vertex -2.7 33.1 0
endloop
endfacet
facet normal -1 -0.07 0
outer loop
vertex -3.6 45.5 13
vertex -2.7 33.1 20
vertex -3.4 43.5 20
endloop
endfacet
facet normal -1 -0.07 0
outer loop
vertex -3.5 44.5 0
vertex -2.7 33.1 0
vertex -3.6 45.5 1
endloop
endfacet
facet normal -1 -0.07 0
outer loop
vertex -3.6 45.5 1
vertex -2.7 33.1 0
vertex -3.6 45.5 13
endloop
endfacet
facet normal -1 -0.07 0
outer loop
vertex -3.6 45.5 13
vertex -2.7 33.1 0
vertex -2.7 33.1 20
endloop
endfacet
facet normal 0 0.71 -0.71
outer loop
vertex -2.7 45.5 1
vertex -2.7 44.5 0
vertex -3.5 44.5 0
endloop
endfacet
facet normal 0 0.71 -0.71
outer loop
vertex -3.6 45.5 1
vertex -2.7 45.5 1
vertex -3.5 44.5 0
endloop
endfacet
facet normal 1 0.07 0
outer loop
vertex -1.9 33.1 20
vertex -2.7 45.5 13
vertex -2.6 43.5 20
endloop
endfacet
facet normal 1 0.07 0
outer loop
vertex -1.9 33.1 20
vertex -1.9 33.1 0
vertex -2.7 45.5 13
endloop
endfacet
facet normal 1 0.07 0
outer loop
vertex -2.7 44.5 0
vertex -2.7 45.5 1
vertex -1.9 33.1 0
endloop
endfacet
facet normal 1 0.07 0
outer loop
vertex -1.9 33.1 0
vertex -2.7 45.5 1
vertex -2.7 45.5 13
endloop
endfacet
facet normal -0.05 1 0
outer loop
vertex -1.9 33.1 20
vertex -1.2 33.2 20
vertex -1.9 33.1 0
endloop
endfacet
facet normal -0.05 1 0
outer loop
vertex -1.9 33.1 0
vertex -1.2 33.2 20
vertex -1.2 33.2 0
endloop
endfacet
facet normal -1 -0.02 0
outer loop
vertex -1.5 45.5 13
vertex -1.2 33.2 20
vertex -1.4 43.5 20
endloop
endfacet
facet normal -1 -0.02 0
outer loop
vertex -1.5 44.5 0
vertex -1.2 33.2 0
vertex -1.5 45.5 1
endloop
endfacet
facet normal -1 -0.02 0
outer loop
vertex -1.5 45.5 1
vertex -1.2 33.2 0
vertex -1.5 45.5 13
endloop
endfacet
facet normal -1 -0.02 0
outer loop
vertex -1.5 45.5 13
vertex -1.2 33.2 0
vertex -1.2 33.2 20
endloop
endfacet
facet normal 0 0.71 -0.71
outer loop
vertex -0.6 45.5 1
vertex -0.6 44.5 0
vertex -1.5 44.5 0
endloop
endfacet
facet normal 0 0.71 -0.71
outer loop
vertex -1.5 45.5 1
vertex -0.6 45.5 1
vertex -1.5 44.5 0
endloop
endfacet
facet normal 1 0.02 0
outer loop
vertex -0.3 33.2 20
vertex -0.6 45.5 13
vertex -0.6 43.5 20
endloop
endfacet
facet normal 1 0.02 0
outer loop
vertex -0.3 33.2 20
vertex -0.3 33.2 0
vertex -0.6 45.5 13
endloop
endfacet
facet normal 1 0.02 0
outer loop
vertex -0.6 44.5 0
vertex -0.6 45.5 1
vertex -0.3 33.2 0
endloop
endfacet
facet normal 1 0.02 0
outer loop
vertex -0.3 33.2 0
vertex -0.6 45.5 1
vertex -0.6 45.5 13
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -0.3 33.2 20
vertex 0.3 33.2 20
vertex -0.3 33.2 0
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -0.3 33.2 0
vertex 0.3 33.2 20
vertex 0.3 33.2 0
endloop
endfacet
facet normal -1 0.02 0
outer loop
vertex 0.6 45.5 13
vertex 0.3 33.2 20
vertex 0.6 43.5 20
endloop
endfacet
facet normal -1 0.02 0
outer loop
vertex 0.6 44.5 0
vertex 0.3 33.2 0
vertex 0.6 45.5 1
endloop
endfacet
facet normal -1 0.02 0
outer loop
vertex 0.6 45.5 1
vertex 0.3 33.2 0
vertex 0.6 45.5 13
endloop
endfacet
facet normal -1 0.02 0
outer loop
vertex 0.6 45.5 13
vertex 0.3 33.2 0
vertex 0.3 33.2 20
endloop
endfacet
facet normal 0 0.71 -0.71
outer loop
vertex 0.6 45.5 1
vertex 1.5 45.5 1
vertex 1.5 44.5 0
endloop
endfacet
facet normal 0 0.71 -0.71
outer loop
vertex 0.6 45.5 1
vertex 1.5 44.5 0
vertex 0.6 44.5 0
endloop
endfacet
facet normal 1 -0.02 0
outer loop
vertex 1.2 33.2 20
vertex 1.5 45.5 13
vertex 1.4 43.5 20
endloop
endfacet
facet normal 1 -0.02 0
outer loop
vertex 1.2 33.2 20
vertex 1.2 33.2 0
vertex 1.5 45.5 13
endloop
endfacet
facet normal 1 -0.02 0
outer loop
vertex 1.5 44.5 0
vertex 1.5 45.5 1
vertex 1.2 33.2 0
endloop
endfacet
facet normal 1 -0.02 0
outer loop
vertex 1.2 33.2 0
vertex 1.5 45.5 1
vertex 1.5 45.5 13
endloop
endfacet
facet normal 0.05 1 0
outer loop
vertex 1.2 33.2 20
vertex 1.9 33.1 20
vertex 1.2 33.2 0
endloop
endfacet
facet normal 0.05 1 0
outer loop
vertex 1.2 33.2 0
vertex 1.9 33.1 20
vertex 1.9 33.1 0
endloop
endfacet
facet normal -1 0.07 0
outer loop
vertex 2.7 45.5 13
vertex 1.9 33.1 20
vertex 2.6 43.5 20
endloop
endfacet
facet normal -1 0.07 0
outer loop
vertex 2.7 44.5 0
vertex 1.9 33.1 0
vertex 2.7 45.5 1
endloop
endfacet
facet normal -1 0.07 0
outer loop
vertex 2.7 45.5 1
vertex 1.9 33.1 0
vertex 2.7 45.5 13
endloop
endfacet
facet normal -1 0.07 0
outer loop
vertex 2.7 45.5 13
vertex 1.9 33.1 0
vertex 1.9 33.1 20
endloop
endfacet
facet normal 0 0.71 -0.71
outer loop
vertex 2.7 45.5 1
vertex 3.6 45.5 1
vertex 3.5 44.5 0
endloop
endfacet
facet normal 0 0.71 -0.71
outer loop
vertex 2.7 45.5 1
vertex 3.5 44.5 0
vertex 2.7 44.5 0
endloop
endfacet
facet normal 1 -0.07 0
outer loop
vertex 2.7 33.1 20
vertex 3.6 45.5 13
vertex 3.4 43.5 20
endloop
endfacet
facet normal 1 -0.07 0
outer loop
vertex 2.7 33.1 20
vertex 2.7 33.1 0
vertex 3.6 45.5 13
endloop
endfacet
facet normal 1 -0.07 0
outer loop
vertex 3.5 44.5 0
vertex 3.6 45.5 1
vertex 2.7 33.1 0
endloop
endfacet
facet normal 1 -0.07 0
outer loop
vertex 2.7 33.1 0
vertex 3.6 45.5 1
vertex 3.6 45.5 13
endloop
endfacet
facet normal 0.09 1 0
outer loop
vertex 2.7 33.1 20
vertex 3.4 33 20
vertex 2.7 33.1 0
endloop
endfacet
facet normal 0.09 1 0
outer loop
vertex 2.7 33.1 0
vertex 3.4 33 20
vertex 3.4 33 0
endloop
endfacet
facet normal -0.99 0.12 0
outer loop
vertex 4.9 45.5 13
vertex 3.4 33 20
vertex 4.6 43.5 20
endloop
endfacet
facet normal -0.99 0.12 0
outer loop
vertex 4.7 44.5 0
vertex 3.4 33 0
vertex 4.9 45.5 1
endloop
endfacet
facet normal -0.99 0.12 0
outer loop
vertex 4.9 45.5 1
vertex 3.4 33 0
vertex 4.9 45.5 13
endloop
endfacet
facet normal -0.99 0.12 0
outer loop
vertex 4.9 45.5 13
vertex 3.4 33 0
vertex 3.4 33 20
endloop
endfacet
facet normal 0 0.71 -0.71
outer loop
vertex 4.9 45.5 1
vertex 5.7 45.5 1
vertex 5.6 44.5 0
endloop
endfacet
facet normal 0 0.71 -0.71
outer loop
vertex 4.9 45.5 1
vertex 5.6 44.5 0
vertex 4.7 44.5 0
endloop
endfacet
facet normal 0.99 -0.12 0
outer loop
vertex 4.3 32.9 20
vertex 5.7 45.5 13
vertex 5.5 43.5 20
endloop
endfacet
facet normal 0.99 -0.12 0
outer loop
vertex 4.3 32.9 20
vertex 4.3 32.9 0
vertex 5.7 45.5 13
endloop
endfacet
facet normal 0.99 -0.12 0
outer loop
vertex 5.6 44.5 0
vertex 5.7 45.5 1
vertex 4.3 32.9 0
endloop
endfacet
facet normal 0.99 -0.12 0
outer loop
vertex 4.3 32.9 0
vertex 5.7 45.5 1
vertex 5.7 45.5 13
endloop
endfacet
facet normal 0.14 0.99 0
outer loop
vertex 4.3 32.9 20
vertex 4.9 32.8 20
vertex 4.3 32.9 0
endloop
endfacet
facet normal 0.14 0.99 0
outer loop
vertex 4.3 32.9 0
vertex 4.9 32.8 20
vertex 4.9 32.8 0
endloop
endfacet
facet normal -0.99 0.16 0
outer loop
vertex 7 45.5 13
vertex 4.9 32.8 20
vertex 6.7 43.5 20
endloop
endfacet
facet normal -0.99 0.16 0
outer loop
vertex 7 45.5 1
vertex 6.8 44.5 0
vertex 7 45.5 13
endloop
endfacet
facet normal -0.99 0.16 0
outer loop
vertex 7 45.5 13
vertex 4.9 32.8 0
vertex 4.9 32.8 20
endloop
endfacet
facet normal -0.99 0.16 0
outer loop
vertex 6.8 44.5 0
vertex 4.9 32.8 0
vertex 7 45.5 13
endloop
endfacet
facet normal 0 0.71 -0.71
outer loop
vertex 7 45.5 1
vertex 7.9 45.5 1
vertex 7.7 44.5 0
endloop
endfacet
facet normal 0 0.71 -0.71
outer loop
vertex 7 45.5 1
vertex 7.7 44.5 0
vertex 6.8 44.5 0
endloop
endfacet
facet normal 0.99 -0.16 0
outer loop
vertex 5.8 32.7 20
vertex 7.9 45.5 13
vertex 7.5 43.5 20
endloop
endfacet
facet normal 0.99 -0.16 0
outer loop
vertex 5.8 32.7 20
vertex 5.8 32.7 0
vertex 7.9 45.5 13
endloop
endfacet
facet normal 0.99 -0.16 0
outer loop
vertex 5.8 32.7 0
vertex 7.7 44.5 0
vertex 7.9 45.5 13
endloop
endfacet
facet normal 0.99 -0.16 0
outer loop
vertex 7.7 44.5 0
vertex 7.9 45.5 1
vertex 7.9 45.5 13
endloop
endfacet
facet normal 0.18 0.98 0
outer loop
vertex 5.8 32.7 20
vertex 6.4 32.6 20
vertex 5.8 32.7 0
endloop
endfacet
facet normal 0.18 0.98 0
outer loop
vertex 5.8 32.7 0
vertex 6.4 32.6 20
vertex 6.4 32.6 0
endloop
endfacet
facet normal -0.98 0.21 0
outer loop
vertex 9.2 45.5 13
vertex 6.4 32.6 20
vertex 8.8 43.5 20
endloop
endfacet
facet normal -0.98 0.21 0
outer loop
vertex 9.2 45.5 1
vertex 9 44.5 0
vertex 9.2 45.5 13
endloop
endfacet
facet normal -0.98 0.21 0
outer loop
vertex 9.2 45.5 13
vertex 6.4 32.6 0
vertex 6.4 32.6 20
endloop
endfacet
facet normal -0.98 0.21 0
outer loop
vertex 9 44.5 0
vertex 6.4 32.6 0
vertex 9.2 45.5 13
endloop
endfacet
facet normal 0 0.71 -0.71
outer loop
vertex 9.2 45.5 1
vertex 10 45.5 1
vertex 9.8 44.5 0
endloop
endfacet
facet normal 0 0.71 -0.71
outer loop
vertex 9.2 45.5 1
vertex 9.8 44.5 0
vertex 9 44.5 0
endloop
endfacet
facet normal 0.98 -0.21 0
outer loop
vertex 7.3 32.4 0
vertex 10 45.5 13
vertex 7.3 32.4 20
endloop
endfacet
facet normal 0.98 -0.21 0
outer loop
vertex 7.3 32.4 20
vertex 10 45.5 13
vertex 9.6 43.5 20
endloop
endfacet
facet normal 0.98 -0.21 0
outer loop
vertex 7.3 32.4 0
vertex 9.8 44.5 0
vertex 10 45.5 13
endloop
endfacet
facet normal 0.98 -0.21 0
outer loop
vertex 9.8 44.5 0
vertex 10 45.5 1
vertex 10 45.5 13
endloop
endfacet
facet normal 0.23 0.97 0
outer loop
vertex 7.3 32.4 0
vertex 7.3 32.4 20
vertex 7.9 32.2 0
endloop
endfacet
facet normal 0.23 0.97 0
outer loop
vertex 7.3 32.4 20
vertex 7.9 32.2 20
vertex 7.9 32.2 0
endloop
endfacet
facet normal -0.97 0.25 0
outer loop
vertex 11.4 45.5 13
vertex 7.9 32.2 20
vertex 10.9 43.5 20
endloop
endfacet
facet normal -0.97 0.25 0
outer loop
vertex 11.4 45.5 1
vertex 11.1 44.5 0
vertex 11.4 45.5 13
endloop
endfacet
facet normal -0.97 0.25 0
outer loop
vertex 11.4 45.5 13
vertex 7.9 32.2 0
vertex 7.9 32.2 20
endloop
endfacet
facet normal -0.97 0.25 0
outer loop
vertex 11.1 44.5 0
vertex 7.9 32.2 0
vertex 11.4 45.5 13
endloop
endfacet
facet normal 0 0.71 -0.71
outer loop
vertex 11.4 45.5 1
vertex 12.3 45.5 1
vertex 12 44.5 0
endloop
endfacet
facet normal 0 0.71 -0.71
outer loop
vertex 11.4 45.5 1
vertex 12 44.5 0
vertex 11.1 44.5 0
endloop
endfacet
facet normal 0.97 -0.25 0
outer loop
vertex 8.8 32 0
vertex 12.3 45.5 13
vertex 8.8 32 20
endloop
endfacet
facet normal 0.97 -0.25 0
outer loop
vertex 8.8 32 20
vertex 12.3 45.5 13
vertex 11.8 43.5 20
endloop
endfacet
facet normal 0.97 -0.25 0
outer loop
vertex 8.8 32 0
vertex 12 44.5 0
vertex 12.3 45.5 13
endloop
endfacet
facet normal 0.97 -0.25 0
outer loop
vertex 12 44.5 0
vertex 12.3 45.5 1
vertex 12.3 45.5 13
endloop
endfacet
facet normal 0.27 0.96 0
outer loop
vertex 8.8 32 20
vertex 9.4 31.8 20
vertex 8.8 32 0
endloop
endfacet
facet normal 0.27 0.96 0
outer loop
vertex 8.8 32 0
vertex 9.4 31.8 20
vertex 9.4 31.8 0
endloop
endfacet
facet normal -0.96 0.3 0
outer loop
vertex 13.7 45.5 13
vertex 9.4 31.8 20
vertex 13 43.5 20
endloop
endfacet
facet normal -0.96 0.3 0
outer loop
vertex 13.7 45.5 1
vertex 13.4 44.5 0
vertex 13.7 45.5 13
endloop
endfacet
facet normal -0.96 0.3 0
outer loop
vertex 13.7 45.5 13
vertex 9.4 31.8 0
vertex 9.4 31.8 20
endloop
endfacet
facet normal -0.96 0.3 0
outer loop
vertex 13.4 44.5 0
vertex 9.4 31.8 0
vertex 13.7 45.5 13
endloop
endfacet
facet normal 0 0.71 -0.71
outer loop
vertex 18.6 45.5 1
vertex 18.4 44.9 0.4
vertex 17.8 44.5 0
endloop
endfacet
facet normal 0 0.71 -0.71
outer loop
vertex 13.7 45.5 1
vertex 17.8 44.5 0
vertex 13.4 44.5 0
endloop
endfacet
facet normal 0 0.71 -0.71
outer loop
vertex 13.7 45.5 1
vertex 18.6 45.5 1
vertex 17.8 44.5 0
endloop
endfacet
facet normal 0.92 -0.38 0
outer loop
vertex 13.1 32.2 19.6
vertex 18.6 45.5 13
vertex 17.9 43.6 19.6
endloop
endfacet
facet normal 0.92 -0.38 0
outer loop
vertex 13.1 32.2 0.4
vertex 18.4 44.9 0.4
vertex 18.6 45.5 13
endloop
endfacet
facet normal 0.92 -0.38 0
outer loop
vertex 18.4 44.9 0.4
vertex 18.6 45.5 1
vertex 18.6 45.5 13
endloop
endfacet
facet normal 0 0.96 0.28
outer loop
vertex -17.4 43.5 20
vertex -13 43.5 20
vertex -17.9 43.6 19.6
endloop
endfacet
facet normal 0 0.96 0.28
outer loop
vertex -17.9 43.6 19.6
vertex -13.7 45.5 13
vertex -18.6 45.5 13
endloop
endfacet
facet normal 0 0.96 0.28
outer loop
vertex -13 43.5 20
vertex -13.7 45.5 13
vertex -17.9 43.6 19.6
endloop
endfacet
facet normal 0 0.96 0.28
outer loop
vertex -10.9 43.5 20
vertex -11.4 45.5 13
vertex -11.8 43.5 20
endloop
endfacet
facet normal 0 0.96 0.28
outer loop
vertex -11.8 43.5 20
vertex -11.4 45.5 13
vertex -12.3 45.5 13
endloop
endfacet
facet normal 0 0.96 0.28
outer loop
vertex -8.8 43.5 20
vertex -9.2 45.5 13
vertex -9.6 43.5 20
endloop
endfacet
facet normal 0 0.96 0.28
outer loop
vertex -9.6 43.5 20
vertex -9.2 45.5 13
vertex -10 45.5 13
endloop
endfacet
facet normal 0 0.96 0.28
outer loop
vertex -6.7 43.5 20
vertex -7 45.5 13
vertex -7.5 43.5 20
endloop
endfacet
facet normal 0 0.96 0.28
outer loop
vertex -7.5 43.5 20
vertex -7 45.5 13
vertex -7.9 45.5 13
endloop
endfacet
facet normal 0 0.96 0.28
outer loop
vertex -4.6 43.5 20
vertex -4.9 45.5 13
vertex -5.5 43.5 20
endloop
endfacet
facet normal 0 0.96 0.28
outer loop
vertex -5.5 43.5 20
vertex -4.9 45.5 13
vertex -5.7 45.5 13
endloop
endfacet
facet normal 0 0.96 0.28
outer loop
vertex -2.6 43.5 20
vertex -2.7 45.5 13
vertex -3.4 43.5 20
endloop
endfacet
facet normal 0 0.96 0.28
outer loop
vertex -3.4 43.5 20
vertex -2.7 45.5 13
vertex -3.6 45.5 13
endloop
endfacet
facet normal 0 0.96 0.28
outer loop
vertex -0.6 43.5 20
vertex -0.6 45.5 13
vertex -1.4 43.5 20
endloop
endfacet
facet normal 0 0.96 0.28
outer loop
vertex -1.4 43.5 20
vertex -0.6 45.5 13
vertex -1.5 45.5 13
endloop
endfacet
facet normal 0 0.96 0.28
outer loop
vertex 1.4 43.5 20
vertex 0.6 45.5 13
vertex 0.6 43.5 20
endloop
endfacet
facet normal 0 0.96 0.28
outer loop
vertex 1.4 43.5 20
vertex 1.5 45.5 13
vertex 0.6 45.5 13
endloop
endfacet
facet normal 0 0.96 0.28
outer loop
vertex 3.4 43.5 20
vertex 2.7 45.5 13
vertex 2.6 43.5 20
endloop
endfacet
facet normal 0 0.96 0.28
outer loop
vertex 3.4 43.5 20
vertex 3.6 45.5 13
vertex 2.7 45.5 13
endloop
endfacet
facet normal 0 0.96 0.28
outer loop
vertex 5.5 43.5 20
vertex 4.9 45.5 13
vertex 4.6 43.5 20
endloop
endfacet
facet normal 0 0.96 0.28
outer loop
vertex 5.5 43.5 20
vertex 5.7 45.5 13
vertex 4.9 45.5 13
endloop
endfacet
facet normal 0 0.96 0.28
outer loop
vertex 7.5 43.5 20
vertex 7 45.5 13
vertex 6.7 43.5 20
endloop
endfacet
facet normal 0 0.96 0.28
outer loop
vertex 7.5 43.5 20
vertex 7.9 45.5 13
vertex 7 45.5 13
endloop
endfacet
facet normal 0 0.96 0.28
outer loop
vertex 9.6 43.5 20
vertex 9.2 45.5 13
vertex 8.8 43.5 20
endloop
endfacet
facet normal 0 0.96 0.28
outer loop
vertex 9.6 43.5 20
vertex 10 45.5 13
vertex 9.2 45.5 13
endloop
endfacet
facet normal 0 0.96 0.28
outer loop
vertex 11.8 43.5 20
vertex 11.4 45.5 13
vertex 10.9 43.5 20
endloop
endfacet
facet normal 0 0.96 0.28
outer loop
vertex 11.8 43.5 20
vertex 12.3 45.5 13
vertex 11.4 45.5 13
endloop
endfacet
facet normal 0 0.96 0.28
outer loop
vertex 17.4 43.5 20
vertex 17.9 43.6 19.6
vertex 13 43.5 20
endloop
endfacet
facet normal 0 0.96 0.28
outer loop
vertex 17.9 43.6 19.6
vertex 13.7 45.5 13
vertex 13 43.5 20
endloop
endfacet
facet normal 0 0.96 0.28
outer loop
vertex 17.9 43.6 19.6
vertex 18.6 45.5 13
vertex 13.7 45.5 13
endloop
endfacet
facet normal 0.65 -0.27 0.71
outer loop
vertex 13.1 32.2 19.6
vertex 17.4 43.5 20
vertex 12.8 32.4 20
endloop
endfacet
facet normal 0.65 -0.27 0.71
outer loop
vertex 13.1 32.2 19.6
vertex 17.9 43.6 19.6
vertex 17.4 43.5 20
endloop
endfacet
facet normal -0.5 -0.5 0.71
outer loop
vertex -13.1 32.2 19.6
vertex -3.6 23.2 20
vertex -12.8 32.4 20
endloop
endfacet
facet normal -0.5 -0.5 0.71
outer loop
vertex -13.1 32.2 19.6
vertex -3.8 22.8 19.6
vertex -3.6 23.2 20
endloop
endfacet
facet normal -0.65 -0.27 0.71
outer loop
vertex -17.9 43.6 19.6
vertex -13.1 32.2 19.6
vertex -17.4 43.5 20
endloop
endfacet
facet normal -0.65 -0.27 0.71
outer loop
vertex -17.4 43.5 20
vertex -13.1 32.2 19.6
vertex -12.8 32.4 20
endloop
endfacet
facet normal -0.71 -0.71 0
outer loop
vertex -13.1 32.2 0.4
vertex -3.8 22.8 0.4
vertex -13.1 32.2 19.6
endloop
endfacet
facet normal -0.71 -0.71 0
outer loop
vertex -13.1 32.2 19.6
vertex -3.8 22.8 0.4
vertex -3.8 22.8 19.6
endloop
endfacet
facet normal -0.92 -0.38 0
outer loop
vertex -18.6 45.5 13
vertex -13.1 32.2 19.6
vertex -17.9 43.6 19.6
endloop
endfacet
facet normal -0.92 -0.38 0
outer loop
vertex -18.6 45.5 1
vertex -18.4 44.9 0.4
vertex -18.6 45.5 13
endloop
endfacet
facet normal -0.92 -0.38 0
outer loop
vertex -18.6 45.5 13
vertex -13.1 32.2 0.4
vertex -13.1 32.2 19.6
endloop
endfacet
facet normal -0.92 -0.38 0
outer loop
vertex -18.4 44.9 0.4
vertex -13.1 32.2 0.4
vertex -18.6 45.5 13
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -13.7 45.5 13
vertex -13.7 45.5 1
vertex -18.6 45.5 13
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -13.7 45.5 1
vertex -18.6 45.5 1
vertex -18.6 45.5 13
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -11.4 45.5 1
vertex -12.3 45.5 1
vertex -11.4 45.5 13
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -11.4 45.5 13
vertex -12.3 45.5 1
vertex -12.3 45.5 13
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -9.2 45.5 1
vertex -10 45.5 1
vertex -9.2 45.5 13
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -9.2 45.5 13
vertex -10 45.5 1
vertex -10 45.5 13
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -7 45.5 1
vertex -7.9 45.5 1
vertex -7 45.5 13
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -7 45.5 13
vertex -7.9 45.5 1
vertex -7.9 45.5 13
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -4.9 45.5 1
vertex -5.7 45.5 1
vertex -4.9 45.5 13
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -4.9 45.5 13
vertex -5.7 45.5 1
vertex -5.7 45.5 13
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -2.7 45.5 1
vertex -3.6 45.5 1
vertex -2.7 45.5 13
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -2.7 45.5 13
vertex -3.6 45.5 1
vertex -3.6 45.5 13
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -0.6 45.5 1
vertex -1.5 45.5 1
vertex -0.6 45.5 13
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -0.6 45.5 13
vertex -1.5 45.5 1
vertex -1.5 45.5 13
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 1.5 45.5 1
vertex 0.6 45.5 1
vertex 1.5 45.5 13
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 1.5 45.5 13
vertex 0.6 45.5 1
vertex 0.6 45.5 13
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 3.6 45.5 1
vertex 2.7 45.5 1
vertex 3.6 45.5 13
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 3.6 45.5 13
vertex 2.7 45.5 1
vertex 2.7 45.5 13
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 5.7 45.5 1
vertex 4.9 45.5 1
vertex 5.7 45.5 13
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 5.7 45.5 13
vertex 4.9 45.5 1
vertex 4.9 45.5 13
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 7.9 45.5 1
vertex 7 45.5 1
vertex 7.9 45.5 13
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 7.9 45.5 13
vertex 7 45.5 1
vertex 7 45.5 13
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 10 45.5 1
vertex 9.2 45.5 1
vertex 10 45.5 13
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 10 45.5 13
vertex 9.2 45.5 1
vertex 9.2 45.5 13
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 12.3 45.5 1
vertex 11.4 45.5 1
vertex 12.3 45.5 13
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 12.3 45.5 13
vertex 11.4 45.5 1
vertex 11.4 45.5 13
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 18.6 45.5 1
vertex 13.7 45.5 1
vertex 18.6 45.5 13
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 18.6 45.5 13
vertex 13.7 45.5 1
vertex 13.7 45.5 13
endloop
endfacet
facet normal 0.41 -0.91 0
outer loop
vertex 22.1 -4.1 20
vertex 22.8 -3.8 19.6
vertex 22.8 -3.8 20
endloop
endfacet
facet normal 0.41 -0.91 0
outer loop
vertex 22.8 -3.8 19.6
vertex 23.2 -3.6 20
vertex 22.8 -3.8 20
endloop
endfacet
facet normal 0.41 -0.91 0
outer loop
vertex 21 -4.6 0
vertex 22.8 -3.8 0
vertex 22.8 -3.8 0.4
endloop
endfacet
facet normal 0.41 -0.91 0
outer loop
vertex 22.8 -3.8 0
vertex 23.2 -3.6 0
vertex 22.8 -3.8 0.4
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 21 4.6 0
vertex 22.8 3.8 0
vertex 21 -4.6 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 21 -4.6 0
vertex 22.8 3.8 0
vertex 22.8 -3.8 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 22.8 -3.8 0
vertex 23.2 3.6 0
vertex 23.2 -3.6 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 22.8 3.8 0
vertex 23.2 3.6 0
vertex 22.8 -3.8 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 23.2 -3.6 0
vertex 32.4 12.8 0
vertex 32.4 -12.8 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 23.2 3.6 0
vertex 32.4 12.8 0
vertex 23.2 -3.6 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 32.4 -12.8 0
vertex 44.5 17.8 0
vertex 44.5 -17.8 0
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 32.4 12.8 0
vertex 44.5 17.8 0
vertex 32.4 -12.8 0
endloop
endfacet
facet normal -0.5 -0.5 -0.71
outer loop
vertex 32.2 -13.1 0.4
vertex 22.8 -3.8 0.4
vertex 23.2 -3.6 0
endloop
endfacet
facet normal -0.5 -0.5 -0.71
outer loop
vertex 32.2 -13.1 0.4
vertex 23.2 -3.6 0
vertex 32.4 -12.8 0
endloop
endfacet
facet normal -0.71 -0.71 0
outer loop
vertex 22.8 -3.8 0.4
vertex 32.2 -13.1 0.4
vertex 22.8 -3.8 19.6
endloop
endfacet
facet normal -0.71 -0.71 0
outer loop
vertex 22.8 -3.8 19.6
vertex 32.2 -13.1 0.4
vertex 32.2 -13.1 19.6
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 22.1 4.1 20
vertex 22.1 -4.1 20
vertex 22.8 -3.8 20
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 22.8 3.8 20
vertex 22.1 4.1 20
vertex 22.8 -3.8 20
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 23.2 3.6 20
vertex 22.8 -3.8 20
vertex 23.2 -3.6 20
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 23.2 3.6 20
vertex 22.8 3.8 20
vertex 22.8 -3.8 20
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 32.4 12.8 20
vertex 23.2 -3.6 20
vertex 32.4 -12.8 20
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 32.4 12.8 20
vertex 23.2 3.6 20
vertex 23.2 -3.6 20
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 43.5 17.4 20
vertex 32.4 -12.8 20
vertex 43.5 -17.4 20
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 43.5 17.4 20
vertex 32.4 12.8 20
vertex 32.4 -12.8 20
endloop
endfacet
facet normal -0.5 -0.5 0.71
outer loop
vertex 32.2 -13.1 19.6
vertex 23.2 -3.6 20
vertex 22.8 -3.8 19.6
endloop
endfacet
facet normal -0.5 -0.5 0.71
outer loop
vertex 32.4 -12.8 20
vertex 23.2 -3.6 20
vertex 32.2 -13.1 19.6
endloop
endfacet
facet normal 0.41 0.91 0
outer loop
vertex 23.2 3.6 20
vertex 22.8 3.8 19.6
vertex 22.8 3.8 20
endloop
endfacet
facet normal 0.41 0.91 0
outer loop
vertex 22.8 3.8 19.6
vertex 22.1 4.1 20
vertex 22.8 3.8 20
endloop
endfacet
facet normal 0.41 0.91 0
outer loop
vertex 23.2 3.6 0
vertex 22.8 3.8 0
vertex 22.8 3.8 0.4
endloop
endfacet
facet normal 0.41 0.91 0
outer loop
vertex 22.8 3.8 0
vertex 21 4.6 0
vertex 22.8 3.8 0.4
endloop
endfacet
facet normal -0.27 -0.65 -0.71
outer loop
vertex 44.5 -17.8 0
vertex 32.2 -13.1 0.4
vertex 32.4 -12.8 0
endloop
endfacet
facet normal -0.27 -0.65 -0.71
outer loop
vertex 44.9 -18.4 0.4
vertex 32.2 -13.1 0.4
vertex 44.5 -17.8 0
endloop
endfacet
facet normal 0.71 0 -0.71
outer loop
vertex 45.5 -18.6 1
vertex 44.9 -18.4 0.4
vertex 44.5 -17.8 0
endloop
endfacet
facet normal 0.71 0 -0.71
outer loop
vertex 44.5 17.8 0
vertex 45.5 -18.6 1
vertex 44.5 -17.8 0
endloop
endfacet
facet normal 0.71 0 -0.71
outer loop
vertex 45.5 18.6 1
vertex 44.5 17.8 0
vertex 44.9 18.4 0.4
endloop
endfacet
facet normal 0.71 0 -0.71
outer loop
vertex 45.5 18.6 1
vertex 45.5 -18.6 1
vertex 44.5 17.8 0
endloop
endfacet
facet normal -0.27 0.65 -0.71
outer loop
vertex 32.2 13.1 0.4
vertex 44.5 17.8 0
vertex 32.4 12.8 0
endloop
endfacet
facet normal -0.27 0.65 -0.71
outer loop
vertex 32.2 13.1 0.4
vertex 44.9 18.4 0.4
vertex 44.5 17.8 0
endloop
endfacet
facet normal -0.5 0.5 -0.71
outer loop
vertex 23.2 3.6 0
vertex 32.2 13.1 0.4
vertex 32.4 12.8 0
endloop
endfacet
facet normal -0.5 0.5 -0.71
outer loop
vertex 22.8 3.8 0.4
vertex 32.2 13.1 0.4
vertex 23.2 3.6 0
endloop
endfacet
facet normal -0.38 -0.92 0
outer loop
vertex 32.2 -13.1 19.6
vertex 45.5 -18.6 13
vertex 43.6 -17.9 19.6
endloop
endfacet
facet normal -0.38 -0.92 0
outer loop
vertex 32.2 -13.1 0.4
vertex 44.9 -18.4 0.4
vertex 45.5 -18.6 13
endloop
endfacet
facet normal -0.38 -0.92 0
outer loop
vertex 44.9 -18.4 0.4
vertex 45.5 -18.6 1
vertex 45.5 -18.6 13
endloop
endfacet
facet normal 0.96 0 0.28
outer loop
vertex 43.5 17.4 20
vertex 45.5 18.6 13
vertex 43.6 17.9 19.6
endloop
endfacet
facet normal 0.96 0 0.28
outer loop
vertex 43.6 -17.9 19.6
vertex 45.5 -18.6 13
vertex 43.5 -17.4 20
endloop
endfacet
facet normal 0.96 0 0.28
outer loop
vertex 43.5 -17.4 20
vertex 45.5 -18.6 13
vertex 43.5 17.4 20
endloop
endfacet
facet normal 0.96 0 0.28
outer loop
vertex 43.5 17.4 20
vertex 45.5 -18.6 13
vertex 45.5 18.6 13
endloop
endfacet
facet normal -0.27 0.65 0.71
outer loop
vertex 43.6 17.9 19.6
vertex 32.2 13.1 19.6
vertex 43.5 17.4 20
endloop
endfacet
facet normal -0.27 0.65 0.71
outer loop
vertex 43.5 17.4 20
vertex 32.2 13.1 19.6
vertex 32.4 12.8 20
endloop
endfacet
facet normal -0.27 -0.65 0.71
outer loop
vertex 32.2 -13.1 19.6
vertex 43.5 -17.4 20
vertex 32.4 -12.8 20
endloop
endfacet
facet normal -0.27 -0.65 0.71
outer loop
vertex 32.2 -13.1 19.6
vertex 43.6 -17.9 19.6
vertex 43.5 -17.4 20
endloop
endfacet
facet normal -0.5 0.5 0.71
outer loop
vertex 32.2 13.1 19.6
vertex 23.2 3.6 20
vertex 32.4 12.8 20
endloop
endfacet
facet normal -0.5 0.5 0.71
outer loop
vertex 32.2 13.1 19.6
vertex 22.8 3.8 19.6
vertex 23.2 3.6 20
endloop
endfacet
facet normal -0.71 0.71 0
outer loop
vertex 32.2 13.1 0.4
vertex 22.8 3.8 0.4
vertex 32.2 13.1 19.6
endloop
endfacet
facet normal -0.71 0.71 0
outer loop
vertex 32.2 13.1 19.6
vertex 22.8 3.8 0.4
vertex 22.8 3.8 19.6
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 45.5 -18.6 1
vertex 45.5 18.6 13
vertex 45.5 -18.6 13
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 45.5 -18.6 1
vertex 45.5 18.6 1
vertex 45.5 18.6 13
endloop
endfacet
facet normal -0.38 0.92 0
outer loop
vertex 45.5 18.6 13
vertex 32.2 13.1 19.6
vertex 43.6 17.9 19.6
endloop
endfacet
facet normal -0.38 0.92 0
outer loop
vertex 45.5 18.6 1
vertex 44.9 18.4 0.4
vertex 45.5 18.6 13
endloop
endfacet
facet normal -0.38 0.92 0
outer loop
vertex 44.9 18.4 0.4
vertex 32.2 13.1 0.4
vertex 45.5 18.6 13
endloop
endfacet
facet normal -0.13 -0.13 -0.98
outer loop
vertex -25.9 -37.7 1.7
vertex -39.9 -29.2 2.4
vertex -37.7 -25.9 1.7
endloop
endfacet
facet normal -0.13 -0.13 -0.98
outer loop
vertex -29.2 -39.9 2.4
vertex -39.9 -29.2 2.4
vertex -25.9 -37.7 1.7
endloop
endfacet
facet normal -0.83 0.56 0
outer loop
vertex -39.9 -29.2 16.3
vertex -39.9 -29.2 17.6
vertex -37.7 -25.9 18.3
endloop
endfacet
facet normal -0.83 0.56 0
outer loop
vertex -39.5 -28.6 12.8
vertex -39.9 -29.2 16.3
vertex -37.7 -25.9 18.3
endloop
endfacet
facet normal -0.83 0.56 0
outer loop
vertex -39.4 -28.5 9.3
vertex -39.5 -28.6 12.8
vertex -37.7 -25.9 18.3
endloop
endfacet
facet normal -0.83 0.56 0
outer loop
vertex -37.7 -25.9 1.7
vertex -39.4 -28.5 9.3
vertex -37.7 -25.9 18.3
endloop
endfacet
facet normal -0.83 0.56 0
outer loop
vertex -39.9 -29.2 3.7
vertex -39.4 -28.5 9.3
vertex -37.7 -25.9 1.7
endloop
endfacet
facet normal -0.83 0.56 0
outer loop
vertex -39.9 -29.2 2.4
vertex -39.9 -29.2 3.7
vertex -37.7 -25.9 1.7
endloop
endfacet
facet normal -0.71 -0.71 0
outer loop
vertex -29.2 -39.9 2.4
vertex -29.2 -39.9 3.7
vertex -39.9 -29.2 2.4
endloop
endfacet
facet normal -0.71 -0.71 0
outer loop
vertex -39.9 -29.2 2.4
vertex -29.2 -39.9 3.7
vertex -39.9 -29.2 3.7
endloop
endfacet
facet normal 0.56 -0.83 0
outer loop
vertex -29.2 -39.9 3.7
vertex -29.2 -39.9 2.4
vertex -25.9 -37.7 1.7
endloop
endfacet
facet normal 0.56 -0.83 0
outer loop
vertex -28.6 -39.5 7.2
vertex -29.2 -39.9 3.7
vertex -25.9 -37.7 1.7
endloop
endfacet
facet normal 0.56 -0.83 0
outer loop
vertex -28.5 -39.4 10.7
vertex -28.6 -39.5 7.2
vertex -25.9 -37.7 1.7
endloop
endfacet
facet normal 0.56 -0.83 0
outer loop
vertex -25.9 -37.7 18.3
vertex -28.5 -39.4 10.7
vertex -25.9 -37.7 1.7
endloop
endfacet
facet normal 0.56 -0.83 0
outer loop
vertex -29.2 -39.9 16.3
vertex -28.5 -39.4 10.7
vertex -25.9 -37.7 18.3
endloop
endfacet
facet normal 0.56 -0.83 0
outer loop
vertex -29.2 -39.9 17.6
vertex -29.2 -39.9 16.3
vertex -25.9 -37.7 18.3
endloop
endfacet
facet normal 0.71 0.71 0
outer loop
vertex -37.7 -25.9 1.7
vertex -37.4 -26.2 17.9
vertex -37.4 -26.2 2.1
endloop
endfacet
facet normal 0.71 0.71 0
outer loop
vertex -37.7 -25.9 1.7
vertex -37.7 -25.9 18.3
vertex -37.4 -26.2 17.9
endloop
endfacet
facet normal 0.71 0.71 0
outer loop
vertex -37.7 -25.9 1.7
vertex -26.2 -37.4 2.1
vertex -25.9 -37.7 1.7
endloop
endfacet
facet normal 0.71 0.71 0
outer loop
vertex -37.4 -26.2 2.1
vertex -26.2 -37.4 2.1
vertex -37.7 -25.9 1.7
endloop
endfacet
facet normal 0.71 0.71 0
outer loop
vertex -26.2 -37.4 17.9
vertex -25.9 -37.7 18.3
vertex -26.2 -37.4 2.1
endloop
endfacet
facet normal 0.71 0.71 0
outer loop
vertex -26.2 -37.4 2.1
vertex -25.9 -37.7 18.3
vertex -25.9 -37.7 1.7
endloop
endfacet
facet normal 0.71 0.71 0
outer loop
vertex -37.7 -25.9 18.3
vertex -25.9 -37.7 18.3
vertex -26.2 -37.4 17.9
endloop
endfacet
facet normal 0.71 0.71 0
outer loop
vertex -37.7 -25.9 18.3
vertex -26.2 -37.4 17.9
vertex -37.4 -26.2 17.9
endloop
endfacet
facet normal -0.13 -0.13 0.98
outer loop
vertex -39.9 -29.2 17.6
vertex -29.2 -39.9 17.6
vertex -25.9 -37.7 18.3
endloop
endfacet
facet normal -0.13 -0.13 0.98
outer loop
vertex -39.9 -29.2 17.6
vertex -25.9 -37.7 18.3
vertex -37.7 -25.9 18.3
endloop
endfacet
facet normal -0.71 -0.71 0
outer loop
vertex -39.9 -29.2 16.3
vertex -29.2 -39.9 16.3
vertex -39.9 -29.2 17.6
endloop
endfacet
facet normal -0.71 -0.71 0
outer loop
vertex -29.2 -39.9 16.3
vertex -29.2 -39.9 17.6
vertex -39.9 -29.2 17.6
endloop
endfacet
facet normal -0.7 -0.7 -0.18
outer loop
vertex -39.9 -29.2 16.3
vertex -39.5 -28.6 12.8
vertex -29.2 -39.9 16.3
endloop
endfacet
facet normal -0.71 -0.69 -0.14
outer loop
vertex -29.2 -39.9 16.3
vertex -39.5 -28.6 12.8
vertex -28.5 -39.4 10.7
endloop
endfacet
facet normal -0.71 -0.7 0.04
outer loop
vertex -28.5 -39.4 10.7
vertex -39.4 -28.5 9.3
vertex -28.6 -39.5 7.2
endloop
endfacet
facet normal -0.7 -0.71 -0.04
outer loop
vertex -39.5 -28.6 12.8
vertex -39.4 -28.5 9.3
vertex -28.5 -39.4 10.7
endloop
endfacet
facet normal -0.7 -0.7 0.18
outer loop
vertex -28.6 -39.5 7.2
vertex -39.9 -29.2 3.7
vertex -29.2 -39.9 3.7
endloop
endfacet
facet normal -0.69 -0.71 0.14
outer loop
vertex -39.4 -28.5 9.3
vertex -39.9 -29.2 3.7
vertex -28.6 -39.5 7.2
endloop
endfacet
facet normal 0.71 -0.71 0
outer loop
vertex -37.4 -26.2 2.1
vertex -37.4 -26.2 17.9
vertex -37.9 -26.7 17.9
endloop
endfacet
facet normal 0.71 -0.71 0
outer loop
vertex -37.4 -26.2 2.1
vertex -37.9 -26.7 17.9
vertex -37.9 -26.7 2.1
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -26.2 -37.4 2.1
vertex -37.4 -26.2 2.1
vertex -37.9 -26.7 2.1
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -26.2 -37.4 2.1
vertex -37.9 -26.7 2.1
vertex -26.7 -37.9 2.1
endloop
endfacet
facet normal -0.71 0.71 0
outer loop
vertex -26.7 -37.9 17.9
vertex -26.2 -37.4 2.1
vertex -26.7 -37.9 2.1
endloop
endfacet
facet normal -0.71 0.71 0
outer loop
vertex -26.2 -37.4 17.9
vertex -26.2 -37.4 2.1
vertex -26.7 -37.9 17.9
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -37.4 -26.2 17.9
vertex -26.2 -37.4 17.9
vertex -26.7 -37.9 17.9
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -37.4 -26.2 17.9
vertex -26.7 -37.9 17.9
vertex -37.9 -26.7 17.9
endloop
endfacet
facet normal 0.71 0.71 0
outer loop
vertex -26.7 -37.9 2.1
vertex -37.9 -26.7 2.1
vertex -26.7 -37.9 17.9
endloop
endfacet
facet normal 0.71 0.71 0
outer loop
vertex -37.9 -26.7 2.1
vertex -37.9 -26.7 17.9
vertex -26.7 -37.9 17.9
endloop
endfacet
facet normal -0.71 0.71 0
outer loop
vertex -33.1 44.6 16.1
vertex -33.1 44.6 4.3
vertex -44.6 33.1 4.3
endloop
endfacet
facet normal -0.71 0.71 0
outer loop
vertex -33.1 44.6 16.1
vertex -44.6 33.1 4.3
vertex -44.6 33.1 16.1
endloop
endfacet
facet normal 0.71 0.71 0
outer loop
vertex -33.1 44.6 4.3
vertex -33.1 44.6 16.1
vertex -24.3 35.8 4.3
endloop
endfacet
facet normal 0.71 0.71 0
outer loop
vertex -24.3 35.8 4.3
vertex -33.1 44.6 16.1
vertex -24.3 35.8 16.1
endloop
endfacet
facet normal -0.71 -0.71 0
outer loop
vertex -44.6 33.1 16.1
vertex -44.6 33.1 4.3
vertex -35.8 24.3 4.3
endloop
endfacet
facet normal -0.71 -0.71 0
outer loop
vertex -44.6 33.1 16.1
vertex -35.8 24.3 4.3
vertex -35.8 24.3 16.1
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -35.8 24.3 4.3
vertex -44.6 33.1 4.3
vertex -24.3 35.8 4.3
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -24.3 35.8 4.3
vertex -44.6 33.1 4.3
vertex -33.1 44.6 4.3
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -44.6 33.1 16.1
vertex -35.8 24.3 16.1
vertex -24.3 35.8 16.1
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -44.6 33.1 16.1
vertex -24.3 35.8 16.1
vertex -33.1 44.6 16.1
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 40.6 27.8 2
vertex 37 32.7 2
vertex 41.2 28.5 2
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 33.9 35.4 2
vertex 27.8 40.6 2
vertex 32.7 37 2
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 27.8 40.6 2
vertex 28.5 41.2 2
vertex 32.7 37 2
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 40.6 27.8 2
vertex 27.8 40.6 2
vertex 33.9 35.4 2
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 40.6 27.8 2
vertex 33.9 35.4 2
vertex 35.4 33.9 2
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 40.6 27.8 2
vertex 35.4 33.9 2
vertex 37 32.7 2
endloop
endfacet
facet normal 0.5 0.5 -0.71
outer loop
vertex 29.6 41.2 2.8
vertex 31.7 39.1 2.8
vertex 28.5 41.2 2
endloop
endfacet
facet normal 0.5 0.5 -0.71
outer loop
vertex 31.7 39.1 2.8
vertex 31.9 38.6 2.6
vertex 28.5 41.2 2
endloop
endfacet
facet normal 0.5 0.5 -0.71
outer loop
vertex 31.9 38.6 2.6
vertex 32.2 38.1 2.3
vertex 28.5 41.2 2
endloop
endfacet
facet normal 0.5 0.5 -0.71
outer loop
vertex 32.2 38.1 2.3
vertex 32.4 37.6 2.2
vertex 28.5 41.2 2
endloop
endfacet
facet normal 0.5 0.5 -0.71
outer loop
vertex 32.4 37.6 2.2
vertex 32.7 37 2
vertex 28.5 41.2 2
endloop
endfacet
facet normal 0.94 0.35 0
outer loop
vertex 31.7 39.1 2.8
vertex 31.7 39.1 13.2
vertex 31.9 38.6 13.4
endloop
endfacet
facet normal 0.92 0.4 0
outer loop
vertex 31.9 38.6 2.6
vertex 31.9 38.6 13.4
vertex 32.2 38.1 13.7
endloop
endfacet
facet normal 0.94 0.35 0
outer loop
vertex 31.9 38.6 2.6
vertex 31.7 39.1 2.8
vertex 31.9 38.6 13.4
endloop
endfacet
facet normal 0.92 0.4 0
outer loop
vertex 32.2 38.1 2.3
vertex 31.9 38.6 2.6
vertex 32.2 38.1 13.7
endloop
endfacet
facet normal 0.9 0.44 0
outer loop
vertex 32.4 37.6 2.2
vertex 32.2 38.1 13.7
vertex 32.4 37.6 13.8
endloop
endfacet
facet normal 0.88 0.48 0
outer loop
vertex 32.4 37.6 2.2
vertex 32.4 37.6 13.8
vertex 32.7 37 14
endloop
endfacet
facet normal 0.9 0.44 0
outer loop
vertex 32.4 37.6 2.2
vertex 32.2 38.1 2.3
vertex 32.2 38.1 13.7
endloop
endfacet
facet normal 0.88 0.48 0
outer loop
vertex 32.7 37 2
vertex 32.4 37.6 2.2
vertex 32.7 37 14
endloop
endfacet
facet normal 0.71 0.71 0
outer loop
vertex 33.9 35.4 2
vertex 33.9 35.4 14
vertex 35.4 33.9 14
endloop
endfacet
facet normal 0.82 0.58 0
outer loop
vertex 33.9 35.4 2
vertex 32.7 37 14
vertex 33.9 35.4 14
endloop
endfacet
facet normal 0.82 0.58 0
outer loop
vertex 33.9 35.4 2
vertex 32.7 37 2
vertex 32.7 37 14
endloop
endfacet
facet normal 0.71 0.71 0
outer loop
vertex 35.4 33.9 2
vertex 33.9 35.4 2
vertex 35.4 33.9 14
endloop
endfacet
facet normal 0.58 0.82 0
outer loop
vertex 37 32.7 2
vertex 35.4 33.9 14
vertex 37 32.7 14
endloop
endfacet
facet normal 0.48 0.88 0
outer loop
vertex 37 32.7 2
vertex 37 32.7 14
vertex 37.6 32.4 13.8
endloop
endfacet
facet normal 0.58 0.82 0
outer loop
vertex 37 32.7 2
vertex 35.4 33.9 2
vertex 35.4 33.9 14
endloop
endfacet
facet normal 0.48 0.88 0
outer loop
vertex 37.6 32.4 2.2
vertex 37 32.7 2
vertex 37.6 32.4 13.8
endloop
endfacet
facet normal 0.44 0.9 0
outer loop
vertex 38.1 32.2 2.3
vertex 37.6 32.4 13.8
vertex 38.1 32.2 13.7
endloop
endfacet
facet normal 0.44 0.9 0
outer loop
vertex 38.1 32.2 2.3
vertex 37.6 32.4 2.2
vertex 37.6 32.4 13.8
endloop
endfacet
facet normal 0.4 0.92 0
outer loop
vertex 38.6 31.9 2.6
vertex 38.1 32.2 13.7
vertex 38.6 31.9 13.4
endloop
endfacet
facet normal 0.35 0.94 0
outer loop
vertex 38.6 31.9 2.6
vertex 38.6 31.9 13.4
vertex 39.1 31.7 13.2
endloop
endfacet
facet normal 0.4 0.92 0
outer loop
vertex 38.6 31.9 2.6
vertex 38.1 32.2 2.3
vertex 38.1 32.2 13.7
endloop
endfacet
facet normal 0.35 0.94 0
outer loop
vertex 39.1 31.7 2.8
vertex 38.6 31.9 2.6
vertex 39.1 31.7 13.2
endloop
endfacet
facet normal 0.5 0.5 -0.71
outer loop
vertex 39.1 31.7 2.8
vertex 41.2 28.5 2
vertex 38.6 31.9 2.6
endloop
endfacet
facet normal 0.5 0.5 -0.71
outer loop
vertex 38.6 31.9 2.6
vertex 41.2 28.5 2
vertex 38.1 32.2 2.3
endloop
endfacet
facet normal 0.5 0.5 -0.71
outer loop
vertex 38.1 32.2 2.3
vertex 41.2 28.5 2
vertex 37.6 32.4 2.2
endloop
endfacet
facet normal 0.5 0.5 -0.71
outer loop
vertex 37.6 32.4 2.2
vertex 41.2 28.5 2
vertex 37 32.7 2
endloop
endfacet
facet normal 0.5 0.5 -0.71
outer loop
vertex 39.1 31.7 2.8
vertex 41.2 29.6 2.8
vertex 41.2 28.5 2
endloop
endfacet
facet normal 0.71 -0.71 0
outer loop
vertex 40.6 27.8 2
vertex 41.2 28.5 2
vertex 39 26.2 4.2
endloop
endfacet
facet normal 0.71 -0.71 0
outer loop
vertex 39 26.2 4.2
vertex 39 26.2 11.8
vertex 38.1 25.4 4.2
endloop
endfacet
facet normal 0.71 -0.71 0
outer loop
vertex 38.1 25.4 4.2
vertex 39 26.2 11.8
vertex 38.1 25.4 11.8
endloop
endfacet
facet normal 0.71 -0.71 0
outer loop
vertex 39 26.2 11.8
vertex 41.2 28.5 14
vertex 40.6 27.8 14
endloop
endfacet
facet normal 0.71 -0.71 0
outer loop
vertex 41.2 28.5 2
vertex 41.2 28.5 14
vertex 39 26.2 4.2
endloop
endfacet
facet normal 0.71 -0.71 0
outer loop
vertex 39 26.2 4.2
vertex 41.2 28.5 14
vertex 39 26.2 11.8
endloop
endfacet
facet normal -0.5 -0.5 -0.71
outer loop
vertex 26.2 39 4.2
vertex 27.8 40.6 2
vertex 39 26.2 4.2
endloop
endfacet
facet normal -0.5 -0.5 -0.71
outer loop
vertex 39 26.2 4.2
vertex 27.8 40.6 2
vertex 40.6 27.8 2
endloop
endfacet
facet normal -0.71 0.71 0
outer loop
vertex 28.5 41.2 2
vertex 27.8 40.6 2
vertex 26.2 39 4.2
endloop
endfacet
facet normal -0.71 0.71 0
outer loop
vertex 26.2 39 11.8
vertex 26.2 39 4.2
vertex 25.4 38.1 4.2
endloop
endfacet
facet normal -0.71 0.71 0
outer loop
vertex 26.2 39 11.8
vertex 25.4 38.1 4.2
vertex 25.4 38.1 11.8
endloop
endfacet
facet normal -0.71 0.71 0
outer loop
vertex 28.5 41.2 14
vertex 26.2 39 11.8
vertex 27.8 40.6 14
endloop
endfacet
facet normal -0.71 0.71 0
outer loop
vertex 28.5 41.2 14
vertex 28.5 41.2 2
vertex 26.2 39 4.2
endloop
endfacet
facet normal -0.71 0.71 0
outer loop
vertex 28.5 41.2 14
vertex 26.2 39 4.2
vertex 26.2 39 11.8
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 28.5 41.2 2
vertex 28.5 41.2 14
vertex 29.6 41.2 2.8
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 29.6 41.2 2.8
vertex 28.5 41.2 14
vertex 29.6 41.2 13.2
endloop
endfacet
facet normal 0.71 0.71 0
outer loop
vertex 29.6 41.2 2.8
vertex 31.7 39.1 13.2
vertex 31.7 39.1 2.8
endloop
endfacet
facet normal 0.71 0.71 0
outer loop
vertex 29.6 41.2 2.8
vertex 29.6 41.2 13.2
vertex 31.7 39.1 13.2
endloop
endfacet
facet normal 0.71 0.71 0
outer loop
vertex 39.1 31.7 2.8
vertex 39.1 31.7 13.2
vertex 41.2 29.6 2.8
endloop
endfacet
facet normal 0.71 0.71 0
outer loop
vertex 41.2 29.6 2.8
vertex 39.1 31.7 13.2
vertex 41.2 29.6 13.2
endloop
endfacet
facet normal 0.5 0.5 0.71
outer loop
vertex 38.6 31.9 13.4
vertex 41.2 28.5 14
vertex 39.1 31.7 13.2
endloop
endfacet
facet normal 0.5 0.5 0.71
outer loop
vertex 39.1 31.7 13.2
vertex 41.2 28.5 14
vertex 41.2 29.6 13.2
endloop
endfacet
facet normal 0.5 0.5 0.71
outer loop
vertex 37 32.7 14
vertex 41.2 28.5 14
vertex 37.6 32.4 13.8
endloop
endfacet
facet normal 0.5 0.5 0.71
outer loop
vertex 37.6 32.4 13.8
vertex 41.2 28.5 14
vertex 38.1 32.2 13.7
endloop
endfacet
facet normal 0.5 0.5 0.71
outer loop
vertex 38.1 32.2 13.7
vertex 41.2 28.5 14
vertex 38.6 31.9 13.4
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 41.2 28.5 14
vertex 37 32.7 14
vertex 40.6 27.8 14
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 28.5 41.2 14
vertex 27.8 40.6 14
vertex 32.7 37 14
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 32.7 37 14
vertex 27.8 40.6 14
vertex 33.9 35.4 14
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 27.8 40.6 14
vertex 40.6 27.8 14
vertex 33.9 35.4 14
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 33.9 35.4 14
vertex 40.6 27.8 14
vertex 35.4 33.9 14
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 35.4 33.9 14
vertex 40.6 27.8 14
vertex 37 32.7 14
endloop
endfacet
facet normal 0.5 0.5 0.71
outer loop
vertex 28.5 41.2 14
vertex 31.7 39.1 13.2
vertex 29.6 41.2 13.2
endloop
endfacet
facet normal 0.5 0.5 0.71
outer loop
vertex 28.5 41.2 14
vertex 31.9 38.6 13.4
vertex 31.7 39.1 13.2
endloop
endfacet
facet normal 0.5 0.5 0.71
outer loop
vertex 28.5 41.2 14
vertex 32.7 37 14
vertex 32.4 37.6 13.8
endloop
endfacet
facet normal 0.5 0.5 0.71
outer loop
vertex 28.5 41.2 14
vertex 32.4 37.6 13.8
vertex 32.2 38.1 13.7
endloop
endfacet
facet normal 0.5 0.5 0.71
outer loop
vertex 28.5 41.2 14
vertex 32.2 38.1 13.7
vertex 31.9 38.6 13.4
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 41.2 29.6 13.2
vertex 41.2 28.5 2
vertex 41.2 29.6 2.8
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 41.2 28.5 14
vertex 41.2 28.5 2
vertex 41.2 29.6 13.2
endloop
endfacet
facet normal -0.5 -0.5 0.71
outer loop
vertex 40.6 27.8 14
vertex 27.8 40.6 14
vertex 39 26.2 11.8
endloop
endfacet
facet normal -0.5 -0.5 0.71
outer loop
vertex 27.8 40.6 14
vertex 26.2 39 11.8
vertex 39 26.2 11.8
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 26.2 39 11.8
vertex 25.4 38.1 11.8
vertex 38.1 25.4 11.8
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 26.2 39 11.8
vertex 38.1 25.4 11.8
vertex 39 26.2 11.8
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 25.4 38.1 4.2
vertex 39 26.2 4.2
vertex 38.1 25.4 4.2
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 26.2 39 4.2
vertex 39 26.2 4.2
vertex 25.4 38.1 4.2
endloop
endfacet
facet normal 0.95 -0.31 0
outer loop
vertex 36.2 -26.5 4.3
vertex 37.2 -23.7 4.3
vertex 36.2 -26.5 16.1
endloop
endfacet
facet normal 0.95 -0.31 0
outer loop
vertex 36.2 -26.5 16.1
vertex 37.2 -23.7 4.3
vertex 37.2 -23.7 16.1
endloop
endfacet
facet normal 0.95 0.31 0
outer loop
vertex 37.2 -29.4 4.3
vertex 36.2 -26.5 4.3
vertex 37.2 -29.4 16.1
endloop
endfacet
facet normal 0.95 0.31 0
outer loop
vertex 37.2 -29.4 16.1
vertex 36.2 -26.5 4.3
vertex 36.2 -26.5 16.1
endloop
endfacet
facet normal 0.67 0.74 0
outer loop
vertex 37.2 -23.7 4.3
vertex 36 -22.7 4.3
vertex 37.2 -23.7 16.1
endloop
endfacet
facet normal 0.67 0.74 0
outer loop
vertex 37.2 -23.7 16.1
vertex 36 -22.7 4.3
vertex 36 -22.7 16.1
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 22.7 -36 4.3
vertex 26.5 -36.2 4.3
vertex 23.7 -37.2 4.3
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 26.5 -36.2 4.3
vertex 31.4 -34.9 4.3
vertex 29.4 -37.2 4.3
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 31.4 -34.9 4.3
vertex 34.9 -31.4 4.3
vertex 34.3 -34.3 4.3
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 26.5 -36.2 4.3
vertex 34.9 -31.4 4.3
vertex 31.4 -34.9 4.3
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 34.9 -31.4 4.3
vertex 36.2 -26.5 4.3
vertex 37.2 -29.4 4.3
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 22.7 -36 4.3
vertex 36.2 -26.5 4.3
vertex 26.5 -36.2 4.3
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 26.5 -36.2 4.3
vertex 36.2 -26.5 4.3
vertex 34.9 -31.4 4.3
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 22.7 -36 4.3
vertex 36 -22.7 4.3
vertex 36.2 -26.5 4.3
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 36 -22.7 4.3
vertex 37.2 -23.7 4.3
vertex 36.2 -26.5 4.3
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 26.5 -36.2 16.1
vertex 22.7 -36 16.1
vertex 23.7 -37.2 16.1
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 31.4 -34.9 16.1
vertex 26.5 -36.2 16.1
vertex 29.4 -37.2 16.1
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 34.9 -31.4 16.1
vertex 31.4 -34.9 16.1
vertex 34.3 -34.3 16.1
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 34.9 -31.4 16.1
vertex 26.5 -36.2 16.1
vertex 31.4 -34.9 16.1
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 36.2 -26.5 16.1
vertex 34.9 -31.4 16.1
vertex 37.2 -29.4 16.1
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 36.2 -26.5 16.1
vertex 22.7 -36 16.1
vertex 26.5 -36.2 16.1
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 36.2 -26.5 16.1
vertex 26.5 -36.2 16.1
vertex 34.9 -31.4 16.1
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 36 -22.7 16.1
vertex 22.7 -36 16.1
vertex 36.2 -26.5 16.1
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 37.2 -23.7 16.1
vertex 36 -22.7 16.1
vertex 36.2 -26.5 16.1
endloop
endfacet
facet normal 0.67 -0.74 0
outer loop
vertex 34.9 -31.4 4.3
vertex 37.2 -29.4 4.3
vertex 34.9 -31.4 16.1
endloop
endfacet
facet normal 0.67 -0.74 0
outer loop
vertex 34.9 -31.4 16.1
vertex 37.2 -29.4 4.3
vertex 37.2 -29.4 16.1
endloop
endfacet
facet normal 0.98 -0.21 0
outer loop
vertex 34.3 -34.3 4.3
vertex 34.9 -31.4 4.3
vertex 34.3 -34.3 16.1
endloop
endfacet
facet normal 0.98 -0.21 0
outer loop
vertex 34.3 -34.3 16.1
vertex 34.9 -31.4 4.3
vertex 34.9 -31.4 16.1
endloop
endfacet
facet normal 0.21 -0.98 0
outer loop
vertex 31.4 -34.9 4.3
vertex 34.3 -34.3 4.3
vertex 31.4 -34.9 16.1
endloop
endfacet
facet normal 0.21 -0.98 0
outer loop
vertex 31.4 -34.9 16.1
vertex 34.3 -34.3 4.3
vertex 34.3 -34.3 16.1
endloop
endfacet
facet normal 0.74 -0.67 0
outer loop
vertex 29.4 -37.2 4.3
vertex 31.4 -34.9 4.3
vertex 29.4 -37.2 16.1
endloop
endfacet
facet normal 0.74 -0.67 0
outer loop
vertex 29.4 -37.2 16.1
vertex 31.4 -34.9 4.3
vertex 31.4 -34.9 16.1
endloop
endfacet
facet normal -0.31 -0.95 0
outer loop
vertex 26.5 -36.2 4.3
vertex 29.4 -37.2 4.3
vertex 26.5 -36.2 16.1
endloop
endfacet
facet normal -0.31 -0.95 0
outer loop
vertex 26.5 -36.2 16.1
vertex 29.4 -37.2 4.3
vertex 29.4 -37.2 16.1
endloop
endfacet
facet normal 0.31 -0.95 0
outer loop
vertex 23.7 -37.2 4.3
vertex 26.5 -36.2 4.3
vertex 23.7 -37.2 16.1
endloop
endfacet
facet normal 0.31 -0.95 0
outer loop
vertex 23.7 -37.2 16.1
vertex 26.5 -36.2 4.3
vertex 26.5 -36.2 16.1
endloop
endfacet
facet normal -0.74 -0.67 0
outer loop
vertex 22.7 -36 4.3
vertex 23.7 -37.2 4.3
vertex 22.7 -36 16.1
endloop
endfacet
facet normal -0.74 -0.67 0
outer loop
vertex 22.7 -36 16.1
vertex 23.7 -37.2 4.3
vertex 23.7 -37.2 16.1
endloop
endfacet
facet normal 0.68 0.22 -0.7
outer loop
vertex 12 6.1 22
vertex 8.4 1.3 17
vertex 7.6 3.9 17
endloop
endfacet
facet normal 0.68 0.22 -0.7
outer loop
vertex 12 6.1 22
vertex 13.3 2.1 22
vertex 8.4 1.3 17
endloop
endfacet
facet normal 0.58 0.42 -0.7
outer loop
vertex 9.5 9.5 22
vertex 7.6 3.9 17
vertex 6 6 17
endloop
endfacet
facet normal 0.58 0.42 -0.7
outer loop
vertex 9.5 9.5 22
vertex 12 6.1 22
vertex 7.6 3.9 17
endloop
endfacet
facet normal 0.95 0.31 0
outer loop
vertex 12 6.1 24
vertex 13.3 2.1 22
vertex 12 6.1 22
endloop
endfacet
facet normal 0.95 0.31 0
outer loop
vertex 12 6.1 24
vertex 13.3 2.1 24
vertex 13.3 2.1 22
endloop
endfacet
facet normal 0.71 0 -0.7
outer loop
vertex 13.3 2.1 22
vertex 8.4 -1.3 17
vertex 8.4 1.3 17
endloop
endfacet
facet normal 0.71 0 -0.7
outer loop
vertex 13.3 2.1 22
vertex 13.3 -2.1 22
vertex 8.4 -1.3 17
endloop
endfacet
facet normal 0.42 0.58 -0.7
outer loop
vertex 6.1 12 22
vertex 6 6 17
vertex 3.9 7.6 17
endloop
endfacet
facet normal 0.42 0.58 -0.7
outer loop
vertex 6.1 12 22
vertex 9.5 9.5 22
vertex 6 6 17
endloop
endfacet
facet normal 0.22 0.68 -0.7
outer loop
vertex 2.1 13.3 22
vertex 3.9 7.6 17
vertex 1.3 8.4 17
endloop
endfacet
facet normal 0.22 0.68 -0.7
outer loop
vertex 2.1 13.3 22
vertex 6.1 12 22
vertex 3.9 7.6 17
endloop
endfacet
facet normal 0 0.71 -0.7
outer loop
vertex -2.1 13.3 22
vertex 1.3 8.4 17
vertex -1.3 8.4 17
endloop
endfacet
facet normal 0 0.71 -0.7
outer loop
vertex -2.1 13.3 22
vertex 2.1 13.3 22
vertex 1.3 8.4 17
endloop
endfacet
facet normal -0.22 0.68 -0.7
outer loop
vertex -6.1 12 22
vertex -1.3 8.4 17
vertex -3.9 7.6 17
endloop
endfacet
facet normal -0.22 0.68 -0.7
outer loop
vertex -6.1 12 22
vertex -2.1 13.3 22
vertex -1.3 8.4 17
endloop
endfacet
facet normal -0.42 0.58 -0.7
outer loop
vertex -9.5 9.5 22
vertex -3.9 7.6 17
vertex -6 6 17
endloop
endfacet
facet normal -0.42 0.58 -0.7
outer loop
vertex -9.5 9.5 22
vertex -6.1 12 22
vertex -3.9 7.6 17
endloop
endfacet
facet normal -0.58 0.42 -0.7
outer loop
vertex -12 6.1 22
vertex -6 6 17
vertex -7.6 3.9 17
endloop
endfacet
facet normal -0.58 0.42 -0.7
outer loop
vertex -12 6.1 22
vertex -9.5 9.5 22
vertex -6 6 17
endloop
endfacet
facet normal -0.68 0.22 -0.7
outer loop
vertex -13.3 2.1 22
vertex -7.6 3.9 17
vertex -8.4 1.3 17
endloop
endfacet
facet normal -0.68 0.22 -0.7
outer loop
vertex -13.3 2.1 22
vertex -12 6.1 22
vertex -7.6 3.9 17
endloop
endfacet
facet normal -0.71 0 -0.7
outer loop
vertex -13.3 -2.1 22
vertex -8.4 1.3 17
vertex -8.4 -1.3 17
endloop
endfacet
facet normal -0.71 0 -0.7
outer loop
vertex -13.3 -2.1 22
vertex -13.3 2.1 22
vertex -8.4 1.3 17
endloop
endfacet
facet normal -0.68 -0.22 -0.7
outer loop
vertex -12 -6.1 22
vertex -8.4 -1.3 17
vertex -7.6 -3.9 17
endloop
endfacet
facet normal -0.68 -0.22 -0.7
outer loop
vertex -12 -6.1 22
vertex -13.3 -2.1 22
vertex -8.4 -1.3 17
endloop
endfacet
facet normal -0.58 -0.42 -0.7
outer loop
vertex -9.5 -9.5 22
vertex -7.6 -3.9 17
vertex -6 -6 17
endloop
endfacet
facet normal -0.58 -0.42 -0.7
outer loop
vertex -9.5 -9.5 22
vertex -12 -6.1 22
vertex -7.6 -3.9 17
endloop
endfacet
facet normal -0.42 -0.58 -0.7
outer loop
vertex -6.1 -12 22
vertex -6 -6 17
vertex -3.9 -7.6 17
endloop
endfacet
facet normal -0.42 -0.58 -0.7
outer loop
vertex -6.1 -12 22
vertex -9.5 -9.5 22
vertex -6 -6 17
endloop
endfacet
facet normal -0.22 -0.68 -0.7
outer loop
vertex -2.1 -13.3 22
vertex -3.9 -7.6 17
vertex -1.3 -8.4 17
endloop
endfacet
facet normal -0.22 -0.68 -0.7
outer loop
vertex -2.1 -13.3 22
vertex -6.1 -12 22
vertex -3.9 -7.6 17
endloop
endfacet
facet normal 0 -0.71 -0.7
outer loop
vertex 2.1 -13.3 22
vertex -1.3 -8.4 17
vertex 1.3 -8.4 17
endloop
endfacet
facet normal 0 -0.71 -0.7
outer loop
vertex 2.1 -13.3 22
vertex -2.1 -13.3 22
vertex -1.3 -8.4 17
endloop
endfacet
facet normal 0.22 -0.68 -0.7
outer loop
vertex 6.1 -12 22
vertex 1.3 -8.4 17
vertex 3.9 -7.6 17
endloop
endfacet
facet normal 0.22 -0.68 -0.7
outer loop
vertex 6.1 -12 22
vertex 2.1 -13.3 22
vertex 1.3 -8.4 17
endloop
endfacet
facet normal 0.42 -0.58 -0.7
outer loop
vertex 9.5 -9.5 22
vertex 3.9 -7.6 17
vertex 6 -6 17
endloop
endfacet
facet normal 0.42 -0.58 -0.7
outer loop
vertex 9.5 -9.5 22
vertex 6.1 -12 22
vertex 3.9 -7.6 17
endloop
endfacet
facet normal 0.58 -0.42 -0.7
outer loop
vertex 12 -6.1 22
vertex 6 -6 17
vertex 7.6 -3.9 17
endloop
endfacet
facet normal 0.58 -0.42 -0.7
outer loop
vertex 12 -6.1 22
vertex 9.5 -9.5 22
vertex 6 -6 17
endloop
endfacet
facet normal 0.68 -0.22 -0.7
outer loop
vertex 13.3 -2.1 22
vertex 7.6 -3.9 17
vertex 8.4 -1.3 17
endloop
endfacet
facet normal 0.68 -0.22 -0.7
outer loop
vertex 13.3 -2.1 22
vertex 12 -6.1 22
vertex 7.6 -3.9 17
endloop
endfacet
facet normal 0.81 0.59 0
outer loop
vertex 9.5 9.5 24
vertex 12 6.1 22
vertex 9.5 9.5 22
endloop
endfacet
facet normal 0.81 0.59 0
outer loop
vertex 9.5 9.5 24
vertex 12 6.1 24
vertex 12 6.1 22
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -2.1 13.3 24
vertex 6.1 12 24
vertex 2.1 13.3 24
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -6.1 12 24
vertex 6.1 12 24
vertex -2.1 13.3 24
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 12 -6.1 24
vertex 13.3 2.1 24
vertex 12 6.1 24
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 12 -6.1 24
vertex 12 6.1 24
vertex 9.5 9.5 24
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 12 -6.1 24
vertex 9.5 9.5 24
vertex 6.1 12 24
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 12 -6.1 24
vertex 13.3 -2.1 24
vertex 13.3 2.1 24
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -12 6.1 24
vertex -6.1 12 24
vertex -9.5 9.5 24
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 6.1 -12 24
vertex 9.5 -9.5 24
vertex 12 -6.1 24
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 6.1 -12 24
vertex 12 -6.1 24
vertex 6.1 12 24
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -13.3 -2.1 24
vertex -12 6.1 24
vertex -13.3 2.1 24
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -12 -6.1 24
vertex -12 6.1 24
vertex -13.3 -2.1 24
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -2.1 -13.3 24
vertex 2.1 -13.3 24
vertex 6.1 -12 24
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -2.1 -13.3 24
vertex 6.1 12 24
vertex -6.1 12 24
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -2.1 -13.3 24
vertex 6.1 -12 24
vertex 6.1 12 24
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -6.1 -12 24
vertex -12 -6.1 24
vertex -9.5 -9.5 24
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -6.1 -12 24
vertex -6.1 12 24
vertex -12 6.1 24
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -6.1 -12 24
vertex -2.1 -13.3 24
vertex -6.1 12 24
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -6.1 -12 24
vertex -12 6.1 24
vertex -12 -6.1 24
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 13.3 2.1 24
vertex 13.3 -2.1 22
vertex 13.3 2.1 22
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 13.3 2.1 24
vertex 13.3 -2.1 24
vertex 13.3 -2.1 22
endloop
endfacet
facet normal 0.59 0.81 0
outer loop
vertex 6.1 12 24
vertex 9.5 9.5 22
vertex 6.1 12 22
endloop
endfacet
facet normal 0.59 0.81 0
outer loop
vertex 6.1 12 24
vertex 9.5 9.5 24
vertex 9.5 9.5 22
endloop
endfacet
facet normal 0.31 0.95 0
outer loop
vertex 2.1 13.3 22
vertex 6.1 12 24
vertex 6.1 12 22
endloop
endfacet
facet normal 0.31 0.95 0
outer loop
vertex 2.1 13.3 24
vertex 6.1 12 24
vertex 2.1 13.3 22
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -2.1 13.3 24
vertex 2.1 13.3 22
vertex -2.1 13.3 22
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -2.1 13.3 24
vertex 2.1 13.3 24
vertex 2.1 13.3 22
endloop
endfacet
facet normal -0.31 0.95 0
outer loop
vertex -6.1 12 24
vertex -2.1 13.3 22
vertex -6.1 12 22
endloop
endfacet
facet normal -0.31 0.95 0
outer loop
vertex -6.1 12 24
vertex -2.1 13.3 24
vertex -2.1 13.3 22
endloop
endfacet
facet normal -0.59 0.81 0
outer loop
vertex -9.5 9.5 24
vertex -6.1 12 22
vertex -9.5 9.5 22
endloop
endfacet
facet normal -0.59 0.81 0
outer loop
vertex -9.5 9.5 24
vertex -6.1 12 24
vertex -6.1 12 22
endloop
endfacet
facet normal -0.81 0.59 0
outer loop
vertex -12 6.1 24
vertex -9.5 9.5 22
vertex -12 6.1 22
endloop
endfacet
facet normal -0.81 0.59 0
outer loop
vertex -12 6.1 24
vertex -9.5 9.5 24
vertex -9.5 9.5 22
endloop
endfacet
facet normal -0.95 0.31 0
outer loop
vertex -13.3 2.1 24
vertex -12 6.1 22
vertex -13.3 2.1 22
endloop
endfacet
facet normal -0.95 0.31 0
outer loop
vertex -13.3 2.1 24
vertex -12 6.1 24
vertex -12 6.1 22
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -13.3 -2.1 24
vertex -13.3 2.1 22
vertex -13.3 -2.1 22
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -13.3 -2.1 24
vertex -13.3 2.1 24
vertex -13.3 2.1 22
endloop
endfacet
facet normal -0.95 -0.31 0
outer loop
vertex -12 -6.1 24
vertex -13.3 -2.1 22
vertex -12 -6.1 22
endloop
endfacet
facet normal -0.95 -0.31 0
outer loop
vertex -12 -6.1 24
vertex -13.3 -2.1 24
vertex -13.3 -2.1 22
endloop
endfacet
facet normal -0.81 -0.59 0
outer loop
vertex -9.5 -9.5 24
vertex -12 -6.1 22
vertex -9.5 -9.5 22
endloop
endfacet
facet normal -0.81 -0.59 0
outer loop
vertex -9.5 -9.5 24
vertex -12 -6.1 24
vertex -12 -6.1 22
endloop
endfacet
facet normal -0.59 -0.81 0
outer loop
vertex -6.1 -12 24
vertex -9.5 -9.5 22
vertex -6.1 -12 22
endloop
endfacet
facet normal -0.59 -0.81 0
outer loop
vertex -6.1 -12 24
vertex -9.5 -9.5 24
vertex -9.5 -9.5 22
endloop
endfacet
facet normal -0.31 -0.95 0
outer loop
vertex -2.1 -13.3 24
vertex -6.1 -12 22
vertex -2.1 -13.3 22
endloop
endfacet
facet normal -0.31 -0.95 0
outer loop
vertex -2.1 -13.3 24
vertex -6.1 -12 24
vertex -6.1 -12 22
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 2.1 -13.3 24
vertex -2.1 -13.3 22
vertex 2.1 -13.3 22
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 2.1 -13.3 24
vertex -2.1 -13.3 24
vertex -2.1 -13.3 22
endloop
endfacet
facet normal 0.31 -0.95 0
outer loop
vertex 6.1 -12 24
vertex 2.1 -13.3 22
vertex 6.1 -12 22
endloop
endfacet
facet normal 0.31 -0.95 0
outer loop
vertex 6.1 -12 24
vertex 2.1 -13.3 24
vertex 2.1 -13.3 22
endloop
endfacet
facet normal 0.59 -0.81 0
outer loop
vertex 9.5 -9.5 24
vertex 6.1 -12 22
vertex 9.5 -9.5 22
endloop
endfacet
facet normal 0.59 -0.81 0
outer loop
vertex 9.5 -9.5 24
vertex 6.1 -12 24
vertex 6.1 -12 22
endloop
endfacet
facet normal 0.81 -0.59 0
outer loop
vertex 12 -6.1 24
vertex 9.5 -9.5 22
vertex 12 -6.1 22
endloop
endfacet
facet normal 0.81 -0.59 0
outer loop
vertex 12 -6.1 24
vertex 9.5 -9.5 24
vertex 9.5 -9.5 22
endloop
endfacet
facet normal 0.95 -0.31 0
outer loop
vertex 13.3 -2.1 24
vertex 12 -6.1 22
vertex 13.3 -2.1 22
endloop
endfacet
facet normal 0.95 -0.31 0
outer loop
vertex 13.3 -2.1 24
vertex 12 -6.1 24
vertex 12 -6.1 22
endloop
endfacet
facet normal 0.71 0.41 0.57
outer loop
vertex 9.2 5.3 -0.5
vertex 13 3.5 -4
vertex 9.5 9.5 -4
endloop
endfacet
facet normal 0.71 0.41 0.57
outer loop
vertex 9.2 5.3 -0.5
vertex 9.5 9.5 -4
vertex 6 6 3
endloop
endfacet
facet normal 0.71 0.41 0.57
outer loop
vertex 9.2 5.3 -0.5
vertex 8.2 2.2 3
vertex 13 3.5 -4
endloop
endfacet
facet normal 0.41 0.71 0.57
outer loop
vertex 5.3 9.2 -0.5
vertex 9.5 9.5 -4
vertex 3.5 13 -4
endloop
endfacet
facet normal 0.41 0.71 0.57
outer loop
vertex 5.3 9.2 -0.5
vertex 3.5 13 -4
vertex 2.2 8.2 3
endloop
endfacet
facet normal 0.41 0.71 0.57
outer loop
vertex 5.3 9.2 -0.5
vertex 6 6 3
vertex 9.5 9.5 -4
endloop
endfacet
facet normal 0 0.82 0.57
outer loop
vertex 0 10.6 -0.5
vertex 3.5 13 -4
vertex -3.5 13 -4
endloop
endfacet
facet normal 0 0.82 0.57
outer loop
vertex 0 10.6 -0.5
vertex -3.5 13 -4
vertex -2.2 8.2 3
endloop
endfacet
facet normal 0 0.82 0.57
outer loop
vertex 0 10.6 -0.5
vertex 2.2 8.2 3
vertex 3.5 13 -4
endloop
endfacet
facet normal -0.41 0.71 0.57
outer loop
vertex -5.3 9.2 -0.5
vertex -3.5 13 -4
vertex -9.5 9.5 -4
endloop
endfacet
facet normal -0.41 0.71 0.57
outer loop
vertex -5.3 9.2 -0.5
vertex -9.5 9.5 -4
vertex -6 6 3
endloop
endfacet
facet normal -0.41 0.71 0.57
outer loop
vertex -5.3 9.2 -0.5
vertex -2.2 8.2 3
vertex -3.5 13 -4
endloop
endfacet
facet normal -0.71 0.41 0.57
outer loop
vertex -9.2 5.3 -0.5
vertex -9.5 9.5 -4
vertex -13 3.5 -4
endloop
endfacet
facet normal -0.71 0.41 0.57
outer loop
vertex -9.2 5.3 -0.5
vertex -13 3.5 -4
vertex -8.2 2.2 3
endloop
endfacet
facet normal -0.71 0.41 0.57
outer loop
vertex -9.2 5.3 -0.5
vertex -6 6 3
vertex -9.5 9.5 -4
endloop
endfacet
facet normal -0.82 0 0.57
outer loop
vertex -10.6 0 -0.5
vertex -13 3.5 -4
vertex -13 -3.5 -4
endloop
endfacet
facet normal -0.82 0 0.57
outer loop
vertex -10.6 0 -0.5
vertex -13 -3.5 -4
vertex -8.2 -2.2 3
endloop
endfacet
facet normal -0.82 0 0.57
outer loop
vertex -10.6 0 -0.5
vertex -8.2 2.2 3
vertex -13 3.5 -4
endloop
endfacet
facet normal -0.71 -0.41 0.57
outer loop
vertex -9.2 -5.3 -0.5
vertex -13 -3.5 -4
vertex -9.5 -9.5 -4
endloop
endfacet
facet normal -0.71 -0.41 0.57
outer loop
vertex -9.2 -5.3 -0.5
vertex -9.5 -9.5 -4
vertex -6 -6 3
endloop
endfacet
facet normal -0.71 -0.41 0.57
outer loop
vertex -9.2 -5.3 -0.5
vertex -8.2 -2.2 3
vertex -13 -3.5 -4
endloop
endfacet
facet normal -0.41 -0.71 0.57
outer loop
vertex -5.3 -9.2 -0.5
vertex -9.5 -9.5 -4
vertex -3.5 -13 -4
endloop
endfacet
facet normal -0.41 -0.71 0.57
outer loop
vertex -5.3 -9.2 -0.5
vertex -3.5 -13 -4
vertex -2.2 -8.2 3
endloop
endfacet
facet normal -0.41 -0.71 0.57
outer loop
vertex -5.3 -9.2 -0.5
vertex -6 -6 3
vertex -9.5 -9.5 -4
endloop
endfacet
facet normal 0 -0.82 0.57
outer loop
vertex 0 -10.6 -0.5
vertex -3.5 -13 -4
vertex 3.5 -13 -4
endloop
endfacet
facet normal 0 -0.82 0.57
outer loop
vertex 0 -10.6 -0.5
vertex 3.5 -13 -4
vertex 2.2 -8.2 3
endloop
endfacet
facet normal 0 -0.82 0.57
outer loop
vertex 0 -10.6 -0.5
vertex -2.2 -8.2 3
vertex -3.5 -13 -4
endloop
endfacet
facet normal 0.41 -0.71 0.57
outer loop
vertex 5.3 -9.2 -0.5
vertex 3.5 -13 -4
vertex 9.5 -9.5 -4
endloop
endfacet
facet normal 0.41 -0.71 0.57
outer loop
vertex 5.3 -9.2 -0.5
vertex 9.5 -9.5 -4
vertex 6 -6 3
endloop
endfacet
facet normal 0.41 -0.71 0.57
outer loop
vertex 5.3 -9.2 -0.5
vertex 2.2 -8.2 3
vertex 3.5 -13 -4
endloop
endfacet
facet normal 0.71 -0.41 0.57
outer loop
vertex 9.2 -5.3 -0.5
vertex 9.5 -9.5 -4
vertex 13 -3.5 -4
endloop
endfacet
facet normal 0.71 -0.41 0.57
outer loop
vertex 9.2 -5.3 -0.5
vertex 13 -3.5 -4
vertex 8.2 -2.2 3
endloop
endfacet
facet normal 0.71 -0.41 0.57
outer loop
vertex 9.2 -5.3 -0.5
vertex 6 -6 3
vertex 9.5 -9.5 -4
endloop
endfacet
facet normal 0.82 0 0.57
outer loop
vertex 10.6 0 -0.5
vertex 13 -3.5 -4
vertex 13 3.5 -4
endloop
endfacet
facet normal 0.82 0 0.57
outer loop
vertex 10.6 0 -0.5
vertex 13 3.5 -4
vertex 8.2 2.2 3
endloop
endfacet
facet normal 0.82 0 0.57
outer loop
vertex 10.6 0 -0.5
vertex 8.2 -2.2 3
vertex 13 -3.5 -4
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 13 3.5 -4
vertex 13 -3.5 -4
vertex 9.5 -9.5 -4
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 3.5 13 -4
vertex 9.5 9.5 -4
vertex 13 3.5 -4
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 3.5 13 -4
vertex 13 3.5 -4
vertex 9.5 -9.5 -4
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -3.5 13 -4
vertex 3.5 13 -4
vertex 9.5 -9.5 -4
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -9.5 9.5 -4
vertex 9.5 -9.5 -4
vertex 3.5 -13 -4
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -9.5 9.5 -4
vertex 3.5 -13 -4
vertex -3.5 -13 -4
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -9.5 9.5 -4
vertex -3.5 -13 -4
vertex -9.5 -9.5 -4
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -9.5 9.5 -4
vertex -3.5 13 -4
vertex 9.5 -9.5 -4
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -13 3.5 -4
vertex -9.5 -9.5 -4
vertex -13 -3.5 -4
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -13 3.5 -4
vertex -9.5 9.5 -4
vertex -9.5 -9.5 -4
endloop
endfacet
facet normal 0.5 0.87 0
outer loop
vertex 0 3.1 24.4
vertex 2.7 1.5 24
vertex 0 3.1 24
endloop
endfacet
facet normal 0.5 0.87 0
outer loop
vertex 0 3.1 24.4
vertex 2.7 1.5 24.4
vertex 2.7 1.5 24
endloop
endfacet
facet normal -0.5 0.87 0
outer loop
vertex -2.7 1.5 24.4
vertex 0 3.1 24
vertex -2.7 1.5 24
endloop
endfacet
facet normal -0.5 0.87 0
outer loop
vertex -2.7 1.5 24.4
vertex 0 3.1 24.4
vertex 0 3.1 24
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -2.7 -1.5 24.4
vertex -2.7 1.5 24
vertex -2.7 -1.5 24
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -2.7 -1.5 24.4
vertex -2.7 1.5 24.4
vertex -2.7 1.5 24
endloop
endfacet
facet normal -0.5 -0.87 0
outer loop
vertex 0 -3.1 24.4
vertex -2.7 -1.5 24
vertex 0 -3.1 24
endloop
endfacet
facet normal -0.5 -0.87 0
outer loop
vertex 0 -3.1 24.4
vertex -2.7 -1.5 24.4
vertex -2.7 -1.5 24
endloop
endfacet
facet normal 0.5 -0.87 0
outer loop
vertex 2.7 -1.5 24.4
vertex 0 -3.1 24
vertex 2.7 -1.5 24
endloop
endfacet
facet normal 0.5 -0.87 0
outer loop
vertex 2.7 -1.5 24.4
vertex 0 -3.1 24.4
vertex 0 -3.1 24
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 2.7 1.5 24.4
vertex 2.7 -1.5 24
vertex 2.7 1.5 24
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 2.7 1.5 24.4
vertex 2.7 -1.5 24.4
vertex 2.7 -1.5 24
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 2.7 -1.5 24.4
vertex 2.7 1.5 24.4
vertex 0 3.1 24.4
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 0 -3.1 24.4
vertex 0 3.1 24.4
vertex -2.7 1.5 24.4
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 0 -3.1 24.4
vertex -2.7 1.5 24.4
vertex -2.7 -1.5 24.4
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 0 -3.1 24.4
vertex 2.7 -1.5 24.4
vertex 0 3.1 24.4
endloop
endfacet
facet normal 0.46 -0.89 0
outer loop
vertex -12.7 -30.6 19.9
vertex -12.7 -30.6 0.1
vertex 0 -24 0.1
endloop
endfacet
facet normal -0.46 -0.89 0
outer loop
vertex 12.7 -30.6 19.9
vertex 0 -24 19.9
vertex 12.7 -30.6 0.1
endloop
endfacet
facet normal 0.95 -0.3 0
outer loop
vertex 17 -17 19.9
vertex 12.7 -30.6 19.9
vertex 12.7 -30.6 0.1
endloop
endfacet
facet normal 0.3 -0.95 0
outer loop
vertex 30.6 -12.7 19.9
vertex 17 -17 0.1
vertex 30.6 -12.7 0.1
endloop
endfacet
facet normal 0.89 0.46 0
outer loop
vertex 30.6 -12.7 19.9
vertex 30.6 -12.7 0.1
vertex 24 0 0.1
endloop
endfacet
facet normal 0.89 -0.46 0
outer loop
vertex 30.6 12.7 19.9
vertex 24 0 19.9
vertex 30.6 12.7 0.1
endloop
endfacet
facet normal 0.3 0.95 0
outer loop
vertex 17 17 19.9
vertex 30.6 12.7 19.9
vertex 30.6 12.7 0.1
endloop
endfacet
facet normal 0.95 0.3 0
outer loop
vertex 12.7 30.6 19.9
vertex 17 17 19.9
vertex 12.7 30.6 0.1
endloop
endfacet
facet normal -0.46 0.89 0
outer loop
vertex 12.7 30.6 19.9
vertex 12.7 30.6 0.1
vertex 0 24 0.1
endloop
endfacet
facet normal 0.46 0.89 0
outer loop
vertex -12.7 30.6 19.9
vertex 0 24 0.1
vertex -12.7 30.6 0.1
endloop
endfacet
facet normal -0.95 0.3 0
outer loop
vertex -17 17 19.9
vertex -12.7 30.6 19.9
vertex -12.7 30.6 0.1
endloop
endfacet
facet normal -0.3 0.95 0
outer loop
vertex -30.6 12.7 19.9
vertex -17 17 0.1
vertex -30.6 12.7 0.1
endloop
endfacet
facet normal -0.89 -0.46 0
outer loop
vertex -24 0 19.9
vertex -30.6 12.7 19.9
vertex -30.6 12.7 0.1
endloop
endfacet
facet normal -0.89 0.46 0
outer loop
vertex -30.6 -12.7 19.9
vertex -24 0 19.9
vertex -30.6 -12.7 0.1
endloop
endfacet
facet normal -0.3 -0.95 0
outer loop
vertex -17 -17 19.9
vertex -30.6 -12.7 19.9
vertex -30.6 -12.7 0.1
endloop
endfacet
facet normal -0.95 -0.3 0
outer loop
vertex -12.7 -30.6 19.9
vertex -17 -17 0.1
vertex -12.7 -30.6 0.1
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 0 -24 0.1
vertex 17 -17 0.1
vertex 12.7 -30.6 0.1
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 17 -17 0.1
vertex 24 0 0.1
vertex 30.6 -12.7 0.1
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -12.7 -30.6 0.1
vertex -17 -17 0.1
vertex 0 -24 0.1
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -30.6 -12.7 0.1
vertex -24 0 0.1
vertex -17 -17 0.1
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -17 -17 0.1
vertex -24 0 0.1
vertex 0 -24 0.1
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 24 0 0.1
vertex 17 17 0.1
vertex 30.6 12.7 0.1
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 17 -17 0.1
vertex -17 17 0.1
vertex 24 0 0.1
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 0 -24 0.1
vertex -17 17 0.1
vertex 17 -17 0.1
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 24 0 0.1
vertex -17 17 0.1
vertex 17 17 0.1
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -24 0 0.1
vertex -17 17 0.1
vertex 0 -24 0.1
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 17 17 0.1
vertex -17 17 0.1
vertex 0 24 0.1
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 0 24 0.1
vertex 12.7 30.6 0.1
vertex 17 17 0.1
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -24 0 0.1
vertex -30.6 12.7 0.1
vertex -17 17 0.1
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -17 17 0.1
vertex -12.7 30.6 0.1
vertex 0 24 0.1
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 17 -17 19.9
vertex 0 -24 19.9
vertex 12.7 -30.6 19.9
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 24 0 19.9
vertex 17 -17 19.9
vertex 30.6 -12.7 19.9
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -17 -17 19.9
vertex -12.7 -30.6 19.9
vertex 0 -24 19.9
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -24 0 19.9
vertex -30.6 -12.7 19.9
vertex -17 -17 19.9
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -24 0 19.9
vertex -17 -17 19.9
vertex 0 -24 19.9
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 17 17 19.9
vertex 24 0 19.9
vertex 30.6 12.7 19.9
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -17 17 19.9
vertex 17 -17 19.9
vertex 24 0 19.9
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -17 17 19.9
vertex 0 -24 19.9
vertex 17 -17 19.9
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -17 17 19.9
vertex 24 0 19.9
vertex 17 17 19.9
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -17 17 19.9
vertex -24 0 19.9
vertex 0 -24 19.9
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -17 17 19.9
vertex 17 17 19.9
vertex 0 24 19.9
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 12.7 30.6 19.9
vertex 0 24 19.9
vertex 17 17 19.9
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -30.6 12.7 19.9
vertex -24 0 19.9
vertex -17 17 19.9
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -12.7 30.6 19.9
vertex -17 17 19.9
vertex 0 24 19.9
endloop
endfacet
facet normal 0.3 -0.96 0
outer loop
vertex -1.7 -32.5 20
vertex -0.1 -32 20
vertex -1.7 -32.5 20.7
endloop
endfacet
facet normal 0.3 -0.96 0
outer loop
vertex -1.7 -32.5 20.7
vertex -0.1 -32 20
vertex -0.1 -32 20.7
endloop
endfacet
facet normal 0.69 -0.73 0
outer loop
vertex -0.1 -32 20
vertex 1 -31 20
vertex -0.1 -32 20.7
endloop
endfacet
facet normal 0.69 -0.73 0
outer loop
vertex -0.1 -32 20.7
vertex 1 -31 20
vertex 1 -31 20.7
endloop
endfacet
facet normal 0.83 -0.56 0
outer loop
vertex 1 -31 20
vertex 2.4 -28.8 20
vertex 1 -31 20.7
endloop
endfacet
facet normal 0.83 -0.56 0
outer loop
vertex 1 -31 20.7
vertex 2.4 -28.8 20
vertex 2.4 -28.8 20.7
endloop
endfacet
facet normal 0.96 -0.29 0
outer loop
vertex 2.4 -28.8 20
vertex 2.9 -27.2 20
vertex 2.4 -28.8 20.7
endloop
endfacet
facet normal 0.96 -0.29 0
outer loop
vertex 2.4 -28.8 20.7
vertex 2.9 -27.2 20
vertex 2.9 -27.2 20.7
endloop
endfacet
facet normal 0.97 0.23 0
outer loop
vertex 2.9 -27.2 20
vertex 2.5 -25.5 20
vertex 2.9 -27.2 20.7
endloop
endfacet
facet normal 0.97 0.23 0
outer loop
vertex 2.9 -27.2 20.7
vertex 2.5 -25.5 20
vertex 2.5 -25.5 20.7
endloop
endfacet
facet normal 0.66 0.75 0
outer loop
vertex 2.5 -25.5 20
vertex 1.7 -24.8 20
vertex 2.5 -25.5 20.7
endloop
endfacet
facet normal 0.66 0.75 0
outer loop
vertex 2.5 -25.5 20.7
vertex 1.7 -24.8 20
vertex 1.7 -24.8 20.7
endloop
endfacet
facet normal -0.18 0.98 0
outer loop
vertex 1.7 -24.8 20
vertex -2 -25.4 20
vertex 1.7 -24.8 20.7
endloop
endfacet
facet normal -0.18 0.98 0
outer loop
vertex 1.7 -24.8 20.7
vertex -2 -25.4 20
vertex -2 -25.4 20.7
endloop
endfacet
facet normal -0.43 0.9 0
outer loop
vertex -2 -25.4 20
vertex -2.8 -25.8 20
vertex -2 -25.4 20.7
endloop
endfacet
facet normal -0.43 0.9 0
outer loop
vertex -2 -25.4 20.7
vertex -2.8 -25.8 20
vertex -2.8 -25.8 20.7
endloop
endfacet
facet normal -1 -0.03 0
outer loop
vertex -2.8 -25.8 20
vertex -2.8 -26.2 20
vertex -2.8 -25.8 20.7
endloop
endfacet
facet normal -1 -0.03 0
outer loop
vertex -2.8 -25.8 20.7
vertex -2.8 -26.2 20
vertex -2.8 -26.2 20.7
endloop
endfacet
facet normal 0.23 -0.97 0
outer loop
vertex -2.8 -26.2 20
vertex -1.4 -25.9 20
vertex -2.8 -26.2 20.7
endloop
endfacet
facet normal 0.23 -0.97 0
outer loop
vertex -2.8 -26.2 20.7
vertex -1.4 -25.9 20
vertex -1.4 -25.9 20.7
endloop
endfacet
facet normal 0.2 -0.98 0
outer loop
vertex -1.4 -25.9 20
vertex 1.3 -25.3 20
vertex -1.4 -25.9 20.7
endloop
endfacet
facet normal 0.2 -0.98 0
outer loop
vertex -1.4 -25.9 20.7
vertex 1.3 -25.3 20
vertex 1.3 -25.3 20.7
endloop
endfacet
facet normal -0.73 -0.68 0
outer loop
vertex 1.3 -25.3 20
vertex 2.1 -26.2 20
vertex 1.3 -25.3 20.7
endloop
endfacet
facet normal -0.73 -0.68 0
outer loop
vertex 1.3 -25.3 20.7
vertex 2.1 -26.2 20
vertex 2.1 -26.2 20.7
endloop
endfacet
facet normal -1 0.1 0
outer loop
vertex 2.1 -26.2 20
vertex 1.9 -28.1 20
vertex 2.1 -26.2 20.7
endloop
endfacet
facet normal -1 0.1 0
outer loop
vertex 2.1 -26.2 20.7
vertex 1.9 -28.1 20
vertex 1.9 -28.1 20.7
endloop
endfacet
facet normal -0.84 0.55 0
outer loop
vertex 1.9 -28.1 20
vertex 0.2 -30.8 20
vertex 1.9 -28.1 20.7
endloop
endfacet
facet normal -0.84 0.55 0
outer loop
vertex 1.9 -28.1 20.7
vertex 0.2 -30.8 20
vertex 0.2 -30.8 20.7
endloop
endfacet
facet normal -0.47 0.88 0
outer loop
vertex 0.2 -30.8 20
vertex -1.6 -31.7 20
vertex 0.2 -30.8 20.7
endloop
endfacet
facet normal -0.47 0.88 0
outer loop
vertex 0.2 -30.8 20.7
vertex -1.6 -31.7 20
vertex -1.6 -31.7 20.7
endloop
endfacet
facet normal 0.8 0.6 0
outer loop
vertex -1.6 -31.7 20
vertex -1.8 -31.3 20
vertex -1.6 -31.7 20.7
endloop
endfacet
facet normal 0.8 0.6 0
outer loop
vertex -1.6 -31.7 20.7
vertex -1.8 -31.3 20
vertex -1.8 -31.3 20.7
endloop
endfacet
facet normal 0.96 -0.3 0
outer loop
vertex -1.8 -31.3 20
vertex -1.4 -30 20
vertex -1.8 -31.3 20.7
endloop
endfacet
facet normal 0.96 -0.3 0
outer loop
vertex -1.8 -31.3 20.7
vertex -1.4 -30 20
vertex -1.4 -30 20.7
endloop
endfacet
facet normal -0.63 0.78 0
outer loop
vertex -1.4 -30 20
vertex -2.5 -30.9 20
vertex -1.4 -30 20.7
endloop
endfacet
facet normal -0.63 0.78 0
outer loop
vertex -1.4 -30 20.7
vertex -2.5 -30.9 20
vertex -2.5 -30.9 20.7
endloop
endfacet
facet normal -1 0.08 0
outer loop
vertex -2.5 -30.9 20
vertex -2.6 -32.1 20
vertex -2.5 -30.9 20.7
endloop
endfacet
facet normal -1 0.08 0
outer loop
vertex -2.5 -30.9 20.7
vertex -2.6 -32.1 20
vertex -2.6 -32.1 20.7
endloop
endfacet
facet normal -0.43 -0.91 0
outer loop
vertex -2.6 -32.1 20
vertex -1.7 -32.5 20
vertex -2.6 -32.1 20.7
endloop
endfacet
facet normal -0.43 -0.91 0
outer loop
vertex -2.6 -32.1 20.7
vertex -1.7 -32.5 20
vertex -1.7 -32.5 20.7
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -2 -25.4 20.7
vertex -2.8 -25.8 20.7
vertex -2.8 -26.2 20.7
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -1.4 -25.9 20.7
vertex -2 -25.4 20.7
vertex -2.8 -26.2 20.7
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 1.3 -25.3 20.7
vertex 1.7 -24.8 20.7
vertex -2 -25.4 20.7
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 1.3 -25.3 20.7
vertex -2 -25.4 20.7
vertex -1.4 -25.9 20.7
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 2.5 -25.5 20.7
vertex 1.7 -24.8 20.7
vertex 1.3 -25.3 20.7
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 2.1 -26.2 20.7
vertex 2.5 -25.5 20.7
vertex 1.3 -25.3 20.7
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -1.8 -31.3 20.7
vertex -1.4 -30 20.7
vertex -2.5 -30.9 20.7
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -1.8 -31.3 20.7
vertex -2.5 -30.9 20.7
vertex -2.6 -32.1 20.7
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 2.9 -27.2 20.7
vertex 2.1 -26.2 20.7
vertex 1.9 -28.1 20.7
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 2.9 -27.2 20.7
vertex 2.5 -25.5 20.7
vertex 2.1 -26.2 20.7
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -1.6 -31.7 20.7
vertex -1.8 -31.3 20.7
vertex -2.6 -32.1 20.7
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -1.7 -32.5 20.7
vertex -1.6 -31.7 20.7
vertex -2.6 -32.1 20.7
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 2.4 -28.8 20.7
vertex 1.9 -28.1 20.7
vertex 0.2 -30.8 20.7
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 2.4 -28.8 20.7
vertex 2.9 -27.2 20.7
vertex 1.9 -28.1 20.7
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -0.1 -32 20.7
vertex 0.2 -30.8 20.7
vertex -1.6 -31.7 20.7
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -0.1 -32 20.7
vertex -1.6 -31.7 20.7
vertex -1.7 -32.5 20.7
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 1 -31 20.7
vertex 0.2 -30.8 20.7
vertex -0.1 -32 20.7
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 1 -31 20.7
vertex 2.4 -28.8 20.7
vertex 0.2 -30.8 20.7
endloop
endfacet
facet normal -0.19 0 0.98
outer loop
vertex -2 -45.5 12
vertex -8.4 -45.5 10.8
vertex -2 -46.5 12
endloop
endfacet
facet normal -0.19 0 0.98
outer loop
vertex -2 -46.5 12
vertex -8.4 -45.5 10.8
vertex -8.4 -46.5 10.8
endloop
endfacet
facet normal -0.02 0 1
outer loop
vertex -8.4 -45.5 10.8
vertex -11 -45.5 10.7
vertex -8.4 -46.5 10.8
endloop
endfacet
facet normal -0.02 0 1
outer loop
vertex -8.4 -46.5 10.8
vertex -11 -45.5 10.7
vertex -11 -46.5 10.7
endloop
endfacet
facet normal -0.89 0 -0.45
outer loop
vertex -11 -45.5 10.7
vertex -10.6 -45.5 10.1
vertex -11 -46.5 10.7
endloop
endfacet
facet normal -0.89 0 -0.45
outer loop
vertex -11 -46.5 10.7
vertex -10.6 -45.5 10.1
vertex -10.6 -46.5 10.1
endloop
endfacet
facet normal -0.19 0 -0.98
outer loop
vertex -10.6 -45.5 10.1
vertex -9.2 -45.5 9.8
vertex -10.6 -46.5 10.1
endloop
endfacet
facet normal -0.19 0 -0.98
outer loop
vertex -10.6 -46.5 10.1
vertex -9.2 -45.5 9.8
vertex -9.2 -46.5 9.8
endloop
endfacet
facet normal 0.14 0 -0.99
outer loop
vertex -9.2 -45.5 9.8
vertex -3.5 -45.5 10.6
vertex -9.2 -46.5 9.8
endloop
endfacet
facet normal 0.14 0 -0.99
outer loop
vertex -9.2 -46.5 9.8
vertex -3.5 -45.5 10.6
vertex -3.5 -46.5 10.6
endloop
endfacet
facet normal -0.81 0 0.58
outer loop
vertex -3.5 -45.5 10.6
vertex -6.3 -45.5 6.7
vertex -3.5 -46.5 10.6
endloop
endfacet
facet normal -0.81 0 0.58
outer loop
vertex -3.5 -46.5 10.6
vertex -6.3 -45.5 6.7
vertex -6.3 -46.5 6.7
endloop
endfacet
facet normal -0.78 0 0.63
outer loop
vertex -6.3 -45.5 6.7
vertex -10.4 -45.5 1.7
vertex -6.3 -46.5 6.7
endloop
endfacet
facet normal -0.78 0 0.63
outer loop
vertex -6.3 -46.5 6.7
vertex -10.4 -45.5 1.7
vertex -10.4 -46.5 1.7
endloop
endfacet
facet normal -0.99 0 0.13
outer loop
vertex -10.4 -45.5 1.7
vertex -10.4 -45.5 1.3
vertex -10.4 -46.5 1.7
endloop
endfacet
facet normal -0.99 0 0.13
outer loop
vertex -10.4 -46.5 1.7
vertex -10.4 -45.5 1.3
vertex -10.4 -46.5 1.3
endloop
endfacet
facet normal -0.45 0 -0.89
outer loop
vertex -10.4 -45.5 1.3
vertex -9.9 -45.5 1
vertex -10.4 -46.5 1.3
endloop
endfacet
facet normal -0.45 0 -0.89
outer loop
vertex -10.4 -46.5 1.3
vertex -9.9 -45.5 1
vertex -9.9 -46.5 1
endloop
endfacet
facet normal 0.48 0 -0.88
outer loop
vertex -9.9 -45.5 1
vertex -8.8 -45.5 1.6
vertex -9.9 -46.5 1
endloop
endfacet
facet normal 0.48 0 -0.88
outer loop
vertex -9.9 -46.5 1
vertex -8.8 -45.5 1.6
vertex -8.8 -46.5 1.6
endloop
endfacet
facet normal 0.79 0 -0.61
outer loop
vertex -8.8 -45.5 1.6
vertex -2.5 -46.5 9.8
vertex -8.8 -46.5 1.6
endloop
endfacet
facet normal 0.79 0 -0.61
outer loop
vertex -8.8 -45.5 1.6
vertex -2.5 -45.5 9.8
vertex -2.5 -46.5 9.8
endloop
endfacet
facet normal 0.85 0 -0.53
outer loop
vertex -2.5 -45.5 9.8
vertex -1.5 -45.5 11.4
vertex -2.5 -46.5 9.8
endloop
endfacet
facet normal 0.85 0 -0.53
outer loop
vertex -2.5 -46.5 9.8
vertex -1.5 -45.5 11.4
vertex -1.5 -46.5 11.4
endloop
endfacet
facet normal 0.78 0 0.62
outer loop
vertex -1.5 -45.5 11.4
vertex -2 -45.5 12
vertex -1.5 -46.5 11.4
endloop
endfacet
facet normal 0.78 0 0.62
outer loop
vertex -1.5 -46.5 11.4
vertex -2 -45.5 12
vertex -2 -46.5 12
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -10.4 -46.5 1.7
vertex -10.4 -46.5 1.3
vertex -9.9 -46.5 1
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -10.4 -46.5 1.7
vertex -9.9 -46.5 1
vertex -8.8 -46.5 1.6
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -6.3 -46.5 6.7
vertex -8.8 -46.5 1.6
vertex -2.5 -46.5 9.8
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -6.3 -46.5 6.7
vertex -10.4 -46.5 1.7
vertex -8.8 -46.5 1.6
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -3.5 -46.5 10.6
vertex -2.5 -46.5 9.8
vertex -1.5 -46.5 11.4
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -3.5 -46.5 10.6
vertex -1.5 -46.5 11.4
vertex -2 -46.5 12
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -3.5 -46.5 10.6
vertex -6.3 -46.5 6.7
vertex -2.5 -46.5 9.8
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -8.4 -46.5 10.8
vertex -3.5 -46.5 10.6
vertex -2 -46.5 12
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -11 -46.5 10.7
vertex -10.6 -46.5 10.1
vertex -9.2 -46.5 9.8
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -11 -46.5 10.7
vertex -9.2 -46.5 9.8
vertex -8.4 -46.5 10.8
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -9.2 -46.5 9.8
vertex -3.5 -46.5 10.6
vertex -8.4 -46.5 10.8
endloop
endfacet
facet normal -0.5 0 0.87
outer loop
vertex 5.4 -45.5 10.5
vertex 2.5 -45.5 8.8
vertex 5.4 -46.5 10.5
endloop
endfacet
facet normal -0.5 0 0.87
outer loop
vertex 5.4 -46.5 10.5
vertex 2.5 -45.5 8.8
vertex 2.5 -46.5 8.8
endloop
endfacet
facet normal -0.81 0 0.58
outer loop
vertex 2.5 -45.5 8.8
vertex 0.6 -45.5 6.2
vertex 2.5 -46.5 8.8
endloop
endfacet
facet normal -0.81 0 0.58
outer loop
vertex 2.5 -46.5 8.8
vertex 0.6 -45.5 6.2
vertex 0.6 -46.5 6.2
endloop
endfacet
facet normal -0.99 0 0.13
outer loop
vertex 0.6 -45.5 6.2
vertex 0.3 -45.5 3.5
vertex 0.6 -46.5 6.2
endloop
endfacet
facet normal -0.99 0 0.13
outer loop
vertex 0.6 -46.5 6.2
vertex 0.3 -45.5 3.5
vertex 0.3 -46.5 3.5
endloop
endfacet
facet normal -0.86 0 -0.51
outer loop
vertex 0.3 -45.5 3.5
vertex 1.1 -45.5 2.1
vertex 0.3 -46.5 3.5
endloop
endfacet
facet normal -0.86 0 -0.51
outer loop
vertex 0.3 -46.5 3.5
vertex 1.1 -45.5 2.1
vertex 1.1 -46.5 2.1
endloop
endfacet
facet normal -0.49 0 -0.87
outer loop
vertex 1.1 -45.5 2.1
vertex 2 -45.5 1.6
vertex 1.1 -46.5 2.1
endloop
endfacet
facet normal -0.49 0 -0.87
outer loop
vertex 1.1 -46.5 2.1
vertex 2 -45.5 1.6
vertex 2 -46.5 1.6
endloop
endfacet
facet normal -0.11 0 -0.99
outer loop
vertex 2 -45.5 1.6
vertex 3.8 -45.5 1.4
vertex 2 -46.5 1.6
endloop
endfacet
facet normal -0.11 0 -0.99
outer loop
vertex 2 -46.5 1.6
vertex 3.8 -45.5 1.4
vertex 3.8 -46.5 1.4
endloop
endfacet
facet normal 0.23 0 -0.97
outer loop
vertex 3.8 -45.5 1.4
vertex 6.1 -45.5 1.9
vertex 3.8 -46.5 1.4
endloop
endfacet
facet normal 0.23 0 -0.97
outer loop
vertex 3.8 -46.5 1.4
vertex 6.1 -45.5 1.9
vertex 6.1 -46.5 1.9
endloop
endfacet
facet normal 0.41 0 -0.91
outer loop
vertex 6.1 -45.5 1.9
vertex 8.6 -45.5 3
vertex 6.1 -46.5 1.9
endloop
endfacet
facet normal 0.41 0 -0.91
outer loop
vertex 6.1 -46.5 1.9
vertex 8.6 -45.5 3
vertex 8.6 -46.5 3
endloop
endfacet
facet normal 0.59 0 -0.81
outer loop
vertex 8.6 -45.5 3
vertex 10.5 -45.5 4.4
vertex 8.6 -46.5 3
endloop
endfacet
facet normal 0.59 0 -0.81
outer loop
vertex 8.6 -46.5 3
vertex 10.5 -45.5 4.4
vertex 10.5 -46.5 4.4
endloop
endfacet
facet normal 0.91 0 -0.41
outer loop
vertex 10.5 -45.5 4.4
vertex 11 -45.5 5.6
vertex 10.5 -46.5 4.4
endloop
endfacet
facet normal 0.91 0 -0.41
outer loop
vertex 10.5 -46.5 4.4
vertex 11 -45.5 5.6
vertex 11 -46.5 5.6
endloop
endfacet
facet normal 1 0 0.04
outer loop
vertex 11 -45.5 5.6
vertex 10.9 -45.5 7.6
vertex 11 -46.5 5.6
endloop
endfacet
facet normal 1 0 0.04
outer loop
vertex 11 -46.5 5.6
vertex 10.9 -45.5 7.6
vertex 10.9 -46.5 7.6
endloop
endfacet
facet normal 0.77 0 0.63
outer loop
vertex 10.9 -45.5 7.6
vertex 9.4 -45.5 9.5
vertex 10.9 -46.5 7.6
endloop
endfacet
facet normal 0.77 0 0.63
outer loop
vertex 10.9 -46.5 7.6
vertex 9.4 -45.5 9.5
vertex 9.4 -46.5 9.5
endloop
endfacet
facet normal -0.06 0 1
outer loop
vertex 9.4 -45.5 9.5
vertex 8.7 -45.5 9.4
vertex 9.4 -46.5 9.5
endloop
endfacet
facet normal -0.06 0 1
outer loop
vertex 9.4 -46.5 9.5
vertex 8.7 -45.5 9.4
vertex 8.7 -46.5 9.4
endloop
endfacet
facet normal -0.89 0 0.46
outer loop
vertex 8.7 -45.5 9.4
vertex 8.3 -45.5 8.8
vertex 8.7 -46.5 9.4
endloop
endfacet
facet normal -0.89 0 0.46
outer loop
vertex 8.7 -46.5 9.4
vertex 8.3 -45.5 8.8
vertex 8.3 -46.5 8.8
endloop
endfacet
facet normal -0.72 0 -0.69
outer loop
vertex 8.3 -45.5 8.8
vertex 9.6 -45.5 7.5
vertex 8.3 -46.5 8.8
endloop
endfacet
facet normal -0.72 0 -0.69
outer loop
vertex 8.3 -46.5 8.8
vertex 9.6 -45.5 7.5
vertex 9.6 -46.5 7.5
endloop
endfacet
facet normal -0.98 0 -0.18
outer loop
vertex 9.6 -45.5 7.5
vertex 9.9 -45.5 6.1
vertex 9.6 -46.5 7.5
endloop
endfacet
facet normal -0.98 0 -0.18
outer loop
vertex 9.6 -46.5 7.5
vertex 9.9 -45.5 6.1
vertex 9.9 -46.5 6.1
endloop
endfacet
facet normal -0.88 0 0.47
outer loop
vertex 9.9 -45.5 6.1
vertex 9.6 -45.5 5.4
vertex 9.9 -46.5 6.1
endloop
endfacet
facet normal -0.88 0 0.47
outer loop
vertex 9.9 -46.5 6.1
vertex 9.6 -45.5 5.4
vertex 9.6 -46.5 5.4
endloop
endfacet
facet normal -0.6 0 0.8
outer loop
vertex 9.6 -45.5 5.4
vertex 6.4 -45.5 3.1
vertex 9.6 -46.5 5.4
endloop
endfacet
facet normal -0.6 0 0.8
outer loop
vertex 9.6 -46.5 5.4
vertex 6.4 -45.5 3.1
vertex 6.4 -46.5 3.1
endloop
endfacet
facet normal -0.3 0 0.95
outer loop
vertex 6.4 -45.5 3.1
vertex 4.5 -45.5 2.5
vertex 6.4 -46.5 3.1
endloop
endfacet
facet normal -0.3 0 0.95
outer loop
vertex 6.4 -46.5 3.1
vertex 4.5 -45.5 2.5
vertex 4.5 -46.5 2.5
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 4.5 -45.5 2.5
vertex 2.9 -45.5 2.4
vertex 4.5 -46.5 2.5
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 4.5 -46.5 2.5
vertex 2.9 -45.5 2.4
vertex 2.9 -46.5 2.4
endloop
endfacet
facet normal 0.58 0 0.82
outer loop
vertex 2.9 -45.5 2.4
vertex 1.6 -45.5 3.4
vertex 2.9 -46.5 2.4
endloop
endfacet
facet normal 0.58 0 0.82
outer loop
vertex 2.9 -46.5 2.4
vertex 1.6 -45.5 3.4
vertex 1.6 -46.5 3.4
endloop
endfacet
facet normal 1 0 -0.04
outer loop
vertex 1.6 -45.5 3.4
vertex 1.6 -45.5 5
vertex 1.6 -46.5 3.4
endloop
endfacet
facet normal 1 0 -0.04
outer loop
vertex 1.6 -46.5 3.4
vertex 1.6 -45.5 5
vertex 1.6 -46.5 5
endloop
endfacet
facet normal 0.92 0 -0.39
outer loop
vertex 1.6 -45.5 5
vertex 2.5 -45.5 7
vertex 1.6 -46.5 5
endloop
endfacet
facet normal 0.92 0 -0.39
outer loop
vertex 1.6 -46.5 5
vertex 2.5 -45.5 7
vertex 2.5 -46.5 7
endloop
endfacet
facet normal 0.74 0 -0.68
outer loop
vertex 2.5 -45.5 7
vertex 4.2 -45.5 8.8
vertex 2.5 -46.5 7
endloop
endfacet
facet normal 0.74 0 -0.68
outer loop
vertex 2.5 -46.5 7
vertex 4.2 -45.5 8.8
vertex 4.2 -46.5 8.8
endloop
endfacet
facet normal 0.32 0 -0.95
outer loop
vertex 4.2 -45.5 8.8
vertex 5.5 -45.5 9.3
vertex 4.2 -46.5 8.8
endloop
endfacet
facet normal 0.32 0 -0.95
outer loop
vertex 4.2 -46.5 8.8
vertex 5.5 -45.5 9.3
vertex 5.5 -46.5 9.3
endloop
endfacet
facet normal -0.67 0 -0.74
outer loop
vertex 5.5 -45.5 9.3
vertex 6.4 -45.5 8.4
vertex 5.5 -46.5 9.3
endloop
endfacet
facet normal -0.67 0 -0.74
outer loop
vertex 5.5 -46.5 9.3
vertex 6.4 -45.5 8.4
vertex 6.4 -46.5 8.4
endloop
endfacet
facet normal 0.97 0 -0.24
outer loop
vertex 6.4 -45.5 8.4
vertex 6.8 -45.5 9.7
vertex 6.4 -46.5 8.4
endloop
endfacet
facet normal 0.97 0 -0.24
outer loop
vertex 6.4 -46.5 8.4
vertex 6.8 -45.5 9.7
vertex 6.8 -46.5 9.7
endloop
endfacet
facet normal 0.54 0 0.84
outer loop
vertex 6.8 -45.5 9.7
vertex 5.4 -45.5 10.5
vertex 6.8 -46.5 9.7
endloop
endfacet
facet normal 0.54 0 0.84
outer loop
vertex 6.8 -46.5 9.7
vertex 5.4 -45.5 10.5
vertex 5.4 -46.5 10.5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 9.6 -46.5 5.4
vertex 8.6 -46.5 3
vertex 10.5 -46.5 4.4
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 9.6 -46.5 5.4
vertex 10.5 -46.5 4.4
vertex 11 -46.5 5.6
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 9.9 -46.5 6.1
vertex 9.6 -46.5 5.4
vertex 11 -46.5 5.6
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 10.9 -46.5 7.6
vertex 9.9 -46.5 6.1
vertex 11 -46.5 5.6
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 6.4 -46.5 3.1
vertex 6.1 -46.5 1.9
vertex 8.6 -46.5 3
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 6.4 -46.5 3.1
vertex 8.6 -46.5 3
vertex 9.6 -46.5 5.4
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 9.6 -46.5 7.5
vertex 9.9 -46.5 6.1
vertex 10.9 -46.5 7.6
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 4.5 -46.5 2.5
vertex 3.8 -46.5 1.4
vertex 6.1 -46.5 1.9
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 4.5 -46.5 2.5
vertex 6.1 -46.5 1.9
vertex 6.4 -46.5 3.1
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 2.9 -46.5 2.4
vertex 2 -46.5 1.6
vertex 3.8 -46.5 1.4
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 2.9 -46.5 2.4
vertex 3.8 -46.5 1.4
vertex 4.5 -46.5 2.5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 9.4 -46.5 9.5
vertex 9.6 -46.5 7.5
vertex 10.9 -46.5 7.6
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 8.3 -46.5 8.8
vertex 9.6 -46.5 7.5
vertex 9.4 -46.5 9.5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 8.7 -46.5 9.4
vertex 8.3 -46.5 8.8
vertex 9.4 -46.5 9.5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 1.6 -46.5 3.4
vertex 1.1 -46.5 2.1
vertex 2 -46.5 1.6
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 1.6 -46.5 3.4
vertex 2 -46.5 1.6
vertex 2.9 -46.5 2.4
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 0.3 -46.5 3.5
vertex 1.1 -46.5 2.1
vertex 1.6 -46.5 3.4
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 1.6 -46.5 5
vertex 0.3 -46.5 3.5
vertex 1.6 -46.5 3.4
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 5.5 -46.5 9.3
vertex 6.4 -46.5 8.4
vertex 6.8 -46.5 9.7
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 5.4 -46.5 10.5
vertex 4.2 -46.5 8.8
vertex 5.5 -46.5 9.3
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 5.4 -46.5 10.5
vertex 5.5 -46.5 9.3
vertex 6.8 -46.5 9.7
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 0.6 -46.5 6.2
vertex 1.6 -46.5 5
vertex 2.5 -46.5 7
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 0.6 -46.5 6.2
vertex 0.3 -46.5 3.5
vertex 1.6 -46.5 5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 2.5 -46.5 8.8
vertex 2.5 -46.5 7
vertex 4.2 -46.5 8.8
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 2.5 -46.5 8.8
vertex 4.2 -46.5 8.8
vertex 5.4 -46.5 10.5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 2.5 -46.5 8.8
vertex 0.6 -46.5 6.2
vertex 2.5 -46.5 7
endloop
endfacet
facet normal -0.81 0.59 0
outer loop
vertex -23.6 22.4 20
vertex -25.1 20.4 20
vertex -23.6 22.4 20.7
endloop
endfacet
facet normal -0.81 0.59 0
outer loop
vertex -23.6 22.4 20.7
vertex -25.1 20.4 20
vertex -25.1 20.4 20.7
endloop
endfacet
facet normal -0.59 -0.81 0
outer loop
vertex -25.1 20.4 20
vertex -19.1 16 20
vertex -25.1 20.4 20.7
endloop
endfacet
facet normal -0.59 -0.81 0
outer loop
vertex -25.1 20.4 20.7
vertex -19.1 16 20
vertex -19.1 16 20.7
endloop
endfacet
facet normal 0.44 -0.9 0
outer loop
vertex -19.1 16 20
vertex -18.7 16.2 20
vertex -19.1 16 20.7
endloop
endfacet
facet normal 0.44 -0.9 0
outer loop
vertex -19.1 16 20.7
vertex -18.7 16.2 20
vertex -18.7 16.2 20.7
endloop
endfacet
facet normal 0.98 0.17 0
outer loop
vertex -18.7 16.2 20
vertex -18.9 17.2 20
vertex -18.7 16.2 20.7
endloop
endfacet
facet normal 0.98 0.17 0
outer loop
vertex -18.7 16.2 20.7
vertex -18.9 17.2 20
vertex -18.9 17.2 20.7
endloop
endfacet
facet normal 0.89 -0.45 0
outer loop
vertex -18.9 17.2 20
vertex -17.8 19.4 20
vertex -18.9 17.2 20.7
endloop
endfacet
facet normal 0.89 -0.45 0
outer loop
vertex -18.9 17.2 20.7
vertex -17.8 19.4 20
vertex -17.8 19.4 20.7
endloop
endfacet
facet normal 0.7 -0.71 0
outer loop
vertex -17.8 19.4 20
vertex -16.5 20.7 20
vertex -17.8 19.4 20.7
endloop
endfacet
facet normal 0.7 -0.71 0
outer loop
vertex -17.8 19.4 20.7
vertex -16.5 20.7 20
vertex -16.5 20.7 20.7
endloop
endfacet
facet normal 0.99 0.16 0
outer loop
vertex -16.5 20.7 20
vertex -16.6 21.2 20
vertex -16.5 20.7 20.7
endloop
endfacet
facet normal 0.99 0.16 0
outer loop
vertex -16.5 20.7 20.7
vertex -16.6 21.2 20
vertex -16.6 21.2 20.7
endloop
endfacet
facet normal 0.35 0.94 0
outer loop
vertex -16.6 21.2 20
vertex -17.1 21.4 20
vertex -16.6 21.2 20.7
endloop
endfacet
facet normal 0.35 0.94 0
outer loop
vertex -16.6 21.2 20.7
vertex -17.1 21.4 20
vertex -17.1 21.4 20.7
endloop
endfacet
facet normal -0.62 0.78 0
outer loop
vertex -17.1 21.4 20
vertex -17.9 20.8 20
vertex -17.1 21.4 20.7
endloop
endfacet
facet normal -0.62 0.78 0
outer loop
vertex -17.1 21.4 20.7
vertex -17.9 20.8 20
vertex -17.9 20.8 20.7
endloop
endfacet
facet normal -0.86 0.51 0
outer loop
vertex -17.9 20.8 20
vertex -19.2 18.4 20
vertex -17.9 20.8 20.7
endloop
endfacet
facet normal -0.86 0.51 0
outer loop
vertex -17.9 20.8 20.7
vertex -19.2 18.4 20
vertex -19.2 18.4 20.7
endloop
endfacet
facet normal -0.62 0.79 0
outer loop
vertex -19.2 18.4 20
vertex -20 17.8 20
vertex -19.2 18.4 20.7
endloop
endfacet
facet normal -0.62 0.79 0
outer loop
vertex -19.2 18.4 20.7
vertex -20 17.8 20
vertex -20 17.8 20.7
endloop
endfacet
facet normal 0.7 0.71 0
outer loop
vertex -20 17.8 20
vertex -21.3 19.1 20
vertex -20 17.8 20.7
endloop
endfacet
facet normal 0.7 0.71 0
outer loop
vertex -20 17.8 20.7
vertex -21.3 19.1 20
vertex -21.3 19.1 20.7
endloop
endfacet
facet normal 0.92 -0.4 0
outer loop
vertex -21.3 19.1 20
vertex -19.5 23.1 20
vertex -21.3 19.1 20.7
endloop
endfacet
facet normal 0.92 -0.4 0
outer loop
vertex -21.3 19.1 20.7
vertex -19.5 23.1 20
vertex -19.5 23.1 20.7
endloop
endfacet
facet normal -0.7 0.71 0
outer loop
vertex -19.5 23.1 20
vertex -21 21.6 20
vertex -19.5 23.1 20.7
endloop
endfacet
facet normal -0.7 0.71 0
outer loop
vertex -19.5 23.1 20.7
vertex -21 21.6 20
vertex -21 21.6 20.7
endloop
endfacet
facet normal -0.96 0.28 0
outer loop
vertex -21 21.6 20
vertex -21.7 19.2 20
vertex -21 21.6 20.7
endloop
endfacet
facet normal -0.96 0.28 0
outer loop
vertex -21 21.6 20.7
vertex -21.7 19.2 20
vertex -21.7 19.2 20.7
endloop
endfacet
facet normal 0.61 0.8 0
outer loop
vertex -21.7 19.2 20
vertex -23.7 20.7 20
vertex -21.7 19.2 20.7
endloop
endfacet
facet normal 0.61 0.8 0
outer loop
vertex -21.7 19.2 20.7
vertex -23.7 20.7 20
vertex -23.7 20.7 20.7
endloop
endfacet
facet normal 0.76 -0.65 0
outer loop
vertex -23.7 20.7 20
vertex -20.8 24 20
vertex -23.7 20.7 20.7
endloop
endfacet
facet normal 0.76 -0.65 0
outer loop
vertex -23.7 20.7 20.7
vertex -20.8 24 20
vertex -20.8 24 20.7
endloop
endfacet
facet normal -0.09 1 0
outer loop
vertex -20.8 24 20
vertex -21.9 23.9 20
vertex -20.8 24 20.7
endloop
endfacet
facet normal -0.09 1 0
outer loop
vertex -20.8 24 20.7
vertex -21.9 23.9 20
vertex -21.9 23.9 20.7
endloop
endfacet
facet normal -0.69 0.73 0
outer loop
vertex -21.9 23.9 20
vertex -23.6 22.4 20
vertex -21.9 23.9 20.7
endloop
endfacet
facet normal -0.69 0.73 0
outer loop
vertex -21.9 23.9 20.7
vertex -23.6 22.4 20
vertex -23.6 22.4 20.7
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -17.1 21.4 20.7
vertex -16.5 20.7 20.7
vertex -16.6 21.2 20.7
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -17.9 20.8 20.7
vertex -17.8 19.4 20.7
vertex -16.5 20.7 20.7
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -17.9 20.8 20.7
vertex -16.5 20.7 20.7
vertex -17.1 21.4 20.7
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -19.1 16 20.7
vertex -18.7 16.2 20.7
vertex -18.9 17.2 20.7
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -19.2 18.4 20.7
vertex -18.9 17.2 20.7
vertex -17.8 19.4 20.7
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -19.2 18.4 20.7
vertex -17.8 19.4 20.7
vertex -17.9 20.8 20.7
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -20 17.8 20.7
vertex -19.1 16 20.7
vertex -18.9 17.2 20.7
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -20 17.8 20.7
vertex -18.9 17.2 20.7
vertex -19.2 18.4 20.7
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -21.7 19.2 20.7
vertex -20 17.8 20.7
vertex -21.3 19.1 20.7
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -21.7 19.2 20.7
vertex -19.1 16 20.7
vertex -20 17.8 20.7
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -21.7 19.2 20.7
vertex -21.3 19.1 20.7
vertex -21 21.6 20.7
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -25.1 20.4 20.7
vertex -21.7 19.2 20.7
vertex -23.7 20.7 20.7
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -25.1 20.4 20.7
vertex -23.7 20.7 20.7
vertex -23.6 22.4 20.7
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -25.1 20.4 20.7
vertex -19.1 16 20.7
vertex -21.7 19.2 20.7
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -21.3 19.1 20.7
vertex -19.5 23.1 20.7
vertex -21 21.6 20.7
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -23.7 20.7 20.7
vertex -20.8 24 20.7
vertex -21.9 23.9 20.7
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -23.7 20.7 20.7
vertex -21.9 23.9 20.7
vertex -23.6 22.4 20.7
endloop
endfacet
facet normal -0.26 -0.97 0
outer loop
vertex -22.9 -23.1 20
vertex -20.1 -23.8 20
vertex -22.9 -23.1 20.7
endloop
endfacet
facet normal -0.26 -0.97 0
outer loop
vertex -22.9 -23.1 20.7
vertex -20.1 -23.8 20
vertex -20.1 -23.8 20.7
endloop
endfacet
facet normal 0.16 -0.99 0
outer loop
vertex -20.1 -23.8 20
vertex -17.3 -23.4 20
vertex -20.1 -23.8 20.7
endloop
endfacet
facet normal 0.16 -0.99 0
outer loop
vertex -20.1 -23.8 20.7
vertex -17.3 -23.4 20
vertex -17.3 -23.4 20.7
endloop
endfacet
facet normal 0.61 -0.79 0
outer loop
vertex -17.3 -23.4 20
vertex -15.5 -22 20
vertex -17.3 -23.4 20.7
endloop
endfacet
facet normal 0.61 -0.79 0
outer loop
vertex -17.3 -23.4 20.7
vertex -15.5 -22 20
vertex -15.5 -22 20.7
endloop
endfacet
facet normal 0.97 -0.25 0
outer loop
vertex -15.5 -22 20
vertex -15.2 -20.6 20
vertex -15.5 -22 20.7
endloop
endfacet
facet normal 0.97 -0.25 0
outer loop
vertex -15.5 -22 20.7
vertex -15.2 -20.6 20
vertex -15.2 -20.6 20.7
endloop
endfacet
facet normal 0.96 0.27 0
outer loop
vertex -15.2 -20.6 20
vertex -15.4 -19.8 20
vertex -15.2 -20.6 20.7
endloop
endfacet
facet normal 0.96 0.27 0
outer loop
vertex -15.2 -20.6 20.7
vertex -15.4 -19.8 20
vertex -15.4 -19.8 20.7
endloop
endfacet
facet normal 0.78 0.63 0
outer loop
vertex -15.4 -19.8 20
vertex -16.4 -18.6 20
vertex -15.4 -19.8 20.7
endloop
endfacet
facet normal 0.78 0.63 0
outer loop
vertex -15.4 -19.8 20.7
vertex -16.4 -18.6 20
vertex -16.4 -18.6 20.7
endloop
endfacet
facet normal 0.53 0.85 0
outer loop
vertex -16.4 -18.6 20
vertex -18.1 -17.5 20
vertex -16.4 -18.6 20.7
endloop
endfacet
facet normal 0.53 0.85 0
outer loop
vertex -16.4 -18.6 20.7
vertex -18.1 -17.5 20
vertex -18.1 -17.5 20.7
endloop
endfacet
facet normal 0.26 0.96 0
outer loop
vertex -18.1 -17.5 20
vertex -22.3 -16.4 20
vertex -18.1 -17.5 20.7
endloop
endfacet
facet normal 0.26 0.96 0
outer loop
vertex -18.1 -17.5 20.7
vertex -22.3 -16.4 20
vertex -22.3 -16.4 20.7
endloop
endfacet
facet normal -0.36 0.93 0
outer loop
vertex -22.3 -16.4 20
vertex -23.3 -16.7 20
vertex -22.3 -16.4 20.7
endloop
endfacet
facet normal -0.36 0.93 0
outer loop
vertex -22.3 -16.4 20.7
vertex -23.3 -16.7 20
vertex -23.3 -16.7 20.7
endloop
endfacet
facet normal -0.74 0.68 0
outer loop
vertex -23.3 -16.7 20
vertex -24.4 -18 20
vertex -23.3 -16.7 20.7
endloop
endfacet
facet normal -0.74 0.68 0
outer loop
vertex -23.3 -16.7 20.7
vertex -24.4 -18 20
vertex -24.4 -18 20.7
endloop
endfacet
facet normal -1 0.1 0
outer loop
vertex -24.4 -18 20
vertex -24.6 -20.1 20
vertex -24.4 -18 20.7
endloop
endfacet
facet normal -1 0.1 0
outer loop
vertex -24.4 -18 20.7
vertex -24.6 -20.1 20
vertex -24.6 -20.1 20.7
endloop
endfacet
facet normal -0.67 -0.75 0
outer loop
vertex -24.6 -20.1 20
vertex -24.2 -20.5 20
vertex -24.6 -20.1 20.7
endloop
endfacet
facet normal -0.67 -0.75 0
outer loop
vertex -24.6 -20.1 20.7
vertex -24.2 -20.5 20
vertex -24.2 -20.5 20.7
endloop
endfacet
facet normal 0.3 -0.95 0
outer loop
vertex -24.2 -20.5 20
vertex -23.6 -20.3 20
vertex -24.2 -20.5 20.7
endloop
endfacet
facet normal 0.3 -0.95 0
outer loop
vertex -24.2 -20.5 20.7
vertex -23.6 -20.3 20
vertex -23.6 -20.3 20.7
endloop
endfacet
facet normal 1 -0.02 0
outer loop
vertex -23.6 -20.3 20
vertex -23.6 -18.7 20
vertex -23.6 -20.3 20.7
endloop
endfacet
facet normal 1 -0.02 0
outer loop
vertex -23.6 -20.3 20.7
vertex -23.6 -18.7 20
vertex -23.6 -18.7 20.7
endloop
endfacet
facet normal 0.82 -0.57 0
outer loop
vertex -23.6 -18.7 20
vertex -22.9 -17.7 20
vertex -23.6 -18.7 20.7
endloop
endfacet
facet normal 0.82 -0.57 0
outer loop
vertex -23.6 -18.7 20.7
vertex -22.9 -17.7 20
vertex -22.9 -17.7 20.7
endloop
endfacet
facet normal 0.29 -0.96 0
outer loop
vertex -22.9 -17.7 20
vertex -22.3 -17.5 20
vertex -22.9 -17.7 20.7
endloop
endfacet
facet normal 0.29 -0.96 0
outer loop
vertex -22.9 -17.7 20.7
vertex -22.3 -17.5 20
vertex -22.3 -17.5 20.7
endloop
endfacet
facet normal -0.15 -0.99 0
outer loop
vertex -22.3 -17.5 20
vertex -18.9 -18 20
vertex -22.3 -17.5 20.7
endloop
endfacet
facet normal -0.15 -0.99 0
outer loop
vertex -22.3 -17.5 20.7
vertex -18.9 -18 20
vertex -18.9 -18 20.7
endloop
endfacet
facet normal -0.58 -0.82 0
outer loop
vertex -18.9 -18 20
vertex -16.4 -19.8 20
vertex -18.9 -18 20.7
endloop
endfacet
facet normal -0.58 -0.82 0
outer loop
vertex -18.9 -18 20.7
vertex -16.4 -19.8 20
vertex -16.4 -19.8 20.7
endloop
endfacet
facet normal -0.99 -0.17 0
outer loop
vertex -16.4 -19.8 20
vertex -16.2 -21.1 20
vertex -16.4 -19.8 20.7
endloop
endfacet
facet normal -0.99 -0.17 0
outer loop
vertex -16.4 -19.8 20.7
vertex -16.2 -21.1 20
vertex -16.2 -21.1 20.7
endloop
endfacet
facet normal -0.68 0.74 0
outer loop
vertex -16.2 -21.1 20
vertex -17.2 -22 20
vertex -16.2 -21.1 20.7
endloop
endfacet
facet normal -0.68 0.74 0
outer loop
vertex -16.2 -21.1 20.7
vertex -17.2 -22 20
vertex -17.2 -22 20.7
endloop
endfacet
facet normal -0.38 0.92 0
outer loop
vertex -17.2 -22 20
vertex -18.9 -22.7 20
vertex -17.2 -22 20.7
endloop
endfacet
facet normal -0.38 0.92 0
outer loop
vertex -17.2 -22 20.7
vertex -18.9 -22.7 20
vertex -18.9 -22.7 20.7
endloop
endfacet
facet normal -0.04 1 0
outer loop
vertex -18.9 -22.7 20
vertex -21.1 -22.8 20
vertex -18.9 -22.7 20.7
endloop
endfacet
facet normal -0.04 1 0
outer loop
vertex -18.9 -22.7 20.7
vertex -21.1 -22.8 20
vertex -21.1 -22.8 20.7
endloop
endfacet
facet normal 0.45 0.89 0
outer loop
vertex -21.1 -22.8 20
vertex -22.2 -22.3 20
vertex -21.1 -22.8 20.7
endloop
endfacet
facet normal 0.45 0.89 0
outer loop
vertex -21.1 -22.8 20.7
vertex -22.2 -22.3 20
vertex -22.2 -22.3 20.7
endloop
endfacet
facet normal 1 0.05 0
outer loop
vertex -22.2 -22.3 20
vertex -22.2 -21.2 20
vertex -22.2 -22.3 20.7
endloop
endfacet
facet normal 1 0.05 0
outer loop
vertex -22.2 -22.3 20.7
vertex -22.2 -21.2 20
vertex -22.2 -21.2 20.7
endloop
endfacet
facet normal -0.51 0.86 0
outer loop
vertex -22.2 -21.2 20
vertex -23.2 -21.8 20
vertex -22.2 -21.2 20.7
endloop
endfacet
facet normal -0.51 0.86 0
outer loop
vertex -22.2 -21.2 20.7
vertex -23.2 -21.8 20
vertex -23.2 -21.8 20.7
endloop
endfacet
facet normal -0.98 -0.21 0
outer loop
vertex -23.2 -21.8 20
vertex -22.9 -23.1 20
vertex -23.2 -21.8 20.7
endloop
endfacet
facet normal -0.98 -0.21 0
outer loop
vertex -23.2 -21.8 20.7
vertex -22.9 -23.1 20
vertex -22.9 -23.1 20.7
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -22.3 -17.5 20.7
vertex -22.3 -16.4 20.7
vertex -23.3 -16.7 20.7
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -22.9 -17.7 20.7
vertex -22.3 -17.5 20.7
vertex -23.3 -16.7 20.7
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -24.4 -18 20.7
vertex -22.9 -17.7 20.7
vertex -23.3 -16.7 20.7
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -18.9 -18 20.7
vertex -18.1 -17.5 20.7
vertex -22.3 -16.4 20.7
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -18.9 -18 20.7
vertex -22.3 -16.4 20.7
vertex -22.3 -17.5 20.7
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -16.4 -18.6 20.7
vertex -18.1 -17.5 20.7
vertex -18.9 -18 20.7
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -23.6 -18.7 20.7
vertex -22.9 -17.7 20.7
vertex -24.4 -18 20.7
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -16.4 -19.8 20.7
vertex -15.4 -19.8 20.7
vertex -16.4 -18.6 20.7
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -16.4 -19.8 20.7
vertex -16.4 -18.6 20.7
vertex -18.9 -18 20.7
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -24.6 -20.1 20.7
vertex -23.6 -18.7 20.7
vertex -24.4 -18 20.7
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -23.6 -20.3 20.7
vertex -23.6 -18.7 20.7
vertex -24.6 -20.1 20.7
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -24.2 -20.5 20.7
vertex -23.6 -20.3 20.7
vertex -24.6 -20.1 20.7
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -16.2 -21.1 20.7
vertex -15.2 -20.6 20.7
vertex -15.4 -19.8 20.7
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -16.2 -21.1 20.7
vertex -15.4 -19.8 20.7
vertex -16.4 -19.8 20.7
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -15.5 -22 20.7
vertex -15.2 -20.6 20.7
vertex -16.2 -21.1 20.7
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -17.2 -22 20.7
vertex -15.5 -22 20.7
vertex -16.2 -21.1 20.7
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -22.2 -22.3 20.7
vertex -22.2 -21.2 20.7
vertex -23.2 -21.8 20.7
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -22.9 -23.1 20.7
vertex -21.1 -22.8 20.7
vertex -22.2 -22.3 20.7
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -22.9 -23.1 20.7
vertex -22.2 -22.3 20.7
vertex -23.2 -21.8 20.7
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -17.3 -23.4 20.7
vertex -17.2 -22 20.7
vertex -18.9 -22.7 20.7
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -17.3 -23.4 20.7
vertex -15.5 -22 20.7
vertex -17.2 -22 20.7
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -20.1 -23.8 20.7
vertex -18.9 -22.7 20.7
vertex -21.1 -22.8 20.7
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -20.1 -23.8 20.7
vertex -21.1 -22.8 20.7
vertex -22.9 -23.1 20.7
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -20.1 -23.8 20.7
vertex -17.3 -23.4 20.7
vertex -18.9 -22.7 20.7
endloop
endfacet
facet normal 0.97 -0.26 0
outer loop
vertex 23.1 -22.9 20
vertex 23.8 -20.1 20
vertex 23.1 -22.9 20.7
endloop
endfacet
facet normal 0.97 -0.26 0
outer loop
vertex 23.1 -22.9 20.7
vertex 23.8 -20.1 20
vertex 23.8 -20.1 20.7
endloop
endfacet
facet normal 0.99 0.16 0
outer loop
vertex 23.8 -20.1 20
vertex 23.4 -17.3 20
vertex 23.8 -20.1 20.7
endloop
endfacet
facet normal 0.99 0.16 0
outer loop
vertex 23.8 -20.1 20.7
vertex 23.4 -17.3 20
vertex 23.4 -17.3 20.7
endloop
endfacet
facet normal 0.79 0.61 0
outer loop
vertex 23.4 -17.3 20
vertex 22 -15.5 20
vertex 23.4 -17.3 20.7
endloop
endfacet
facet normal 0.79 0.61 0
outer loop
vertex 23.4 -17.3 20.7
vertex 22 -15.5 20
vertex 22 -15.5 20.7
endloop
endfacet
facet normal 0.25 0.97 0
outer loop
vertex 22 -15.5 20
vertex 20.6 -15.2 20
vertex 22 -15.5 20.7
endloop
endfacet
facet normal 0.25 0.97 0
outer loop
vertex 22 -15.5 20.7
vertex 20.6 -15.2 20
vertex 20.6 -15.2 20.7
endloop
endfacet
facet normal -0.27 0.96 0
outer loop
vertex 20.6 -15.2 20
vertex 19.8 -15.4 20
vertex 20.6 -15.2 20.7
endloop
endfacet
facet normal -0.27 0.96 0
outer loop
vertex 20.6 -15.2 20.7
vertex 19.8 -15.4 20
vertex 19.8 -15.4 20.7
endloop
endfacet
facet normal -0.63 0.78 0
outer loop
vertex 19.8 -15.4 20
vertex 18.6 -16.4 20
vertex 19.8 -15.4 20.7
endloop
endfacet
facet normal -0.63 0.78 0
outer loop
vertex 19.8 -15.4 20.7
vertex 18.6 -16.4 20
vertex 18.6 -16.4 20.7
endloop
endfacet
facet normal -0.85 0.53 0
outer loop
vertex 18.6 -16.4 20
vertex 17.5 -18.1 20
vertex 18.6 -16.4 20.7
endloop
endfacet
facet normal -0.85 0.53 0
outer loop
vertex 18.6 -16.4 20.7
vertex 17.5 -18.1 20
vertex 17.5 -18.1 20.7
endloop
endfacet
facet normal -0.96 0.26 0
outer loop
vertex 17.5 -18.1 20
vertex 16.4 -22.3 20
vertex 17.5 -18.1 20.7
endloop
endfacet
facet normal -0.96 0.26 0
outer loop
vertex 17.5 -18.1 20.7
vertex 16.4 -22.3 20
vertex 16.4 -22.3 20.7
endloop
endfacet
facet normal -0.93 -0.36 0
outer loop
vertex 16.4 -22.3 20
vertex 16.7 -23.3 20
vertex 16.4 -22.3 20.7
endloop
endfacet
facet normal -0.93 -0.36 0
outer loop
vertex 16.4 -22.3 20.7
vertex 16.7 -23.3 20
vertex 16.7 -23.3 20.7
endloop
endfacet
facet normal -0.68 -0.74 0
outer loop
vertex 16.7 -23.3 20
vertex 18 -24.4 20
vertex 16.7 -23.3 20.7
endloop
endfacet
facet normal -0.68 -0.74 0
outer loop
vertex 16.7 -23.3 20.7
vertex 18 -24.4 20
vertex 18 -24.4 20.7
endloop
endfacet
facet normal -0.1 -1 0
outer loop
vertex 18 -24.4 20
vertex 20.1 -24.6 20
vertex 18 -24.4 20.7
endloop
endfacet
facet normal -0.1 -1 0
outer loop
vertex 18 -24.4 20.7
vertex 20.1 -24.6 20
vertex 20.1 -24.6 20.7
endloop
endfacet
facet normal 0.75 -0.67 0
outer loop
vertex 20.1 -24.6 20
vertex 20.5 -24.2 20
vertex 20.1 -24.6 20.7
endloop
endfacet
facet normal 0.75 -0.67 0
outer loop
vertex 20.1 -24.6 20.7
vertex 20.5 -24.2 20
vertex 20.5 -24.2 20.7
endloop
endfacet
facet normal 0.95 0.3 0
outer loop
vertex 20.5 -24.2 20
vertex 20.3 -23.6 20
vertex 20.5 -24.2 20.7
endloop
endfacet
facet normal 0.95 0.3 0
outer loop
vertex 20.5 -24.2 20.7
vertex 20.3 -23.6 20
vertex 20.3 -23.6 20.7
endloop
endfacet
facet normal 0.02 1 0
outer loop
vertex 20.3 -23.6 20
vertex 18.7 -23.6 20
vertex 20.3 -23.6 20.7
endloop
endfacet
facet normal 0.02 1 0
outer loop
vertex 20.3 -23.6 20.7
vertex 18.7 -23.6 20
vertex 18.7 -23.6 20.7
endloop
endfacet
facet normal 0.57 0.82 0
outer loop
vertex 18.7 -23.6 20
vertex 17.7 -22.9 20
vertex 18.7 -23.6 20.7
endloop
endfacet
facet normal 0.57 0.82 0
outer loop
vertex 18.7 -23.6 20.7
vertex 17.7 -22.9 20
vertex 17.7 -22.9 20.7
endloop
endfacet
facet normal 0.96 0.29 0
outer loop
vertex 17.7 -22.9 20
vertex 17.5 -22.3 20
vertex 17.7 -22.9 20.7
endloop
endfacet
facet normal 0.96 0.29 0
outer loop
vertex 17.7 -22.9 20.7
vertex 17.5 -22.3 20
vertex 17.5 -22.3 20.7
endloop
endfacet
facet normal 0.99 -0.15 0
outer loop
vertex 17.5 -22.3 20
vertex 18 -18.9 20
vertex 17.5 -22.3 20.7
endloop
endfacet
facet normal 0.99 -0.15 0
outer loop
vertex 17.5 -22.3 20.7
vertex 18 -18.9 20
vertex 18 -18.9 20.7
endloop
endfacet
facet normal 0.82 -0.58 0
outer loop
vertex 18 -18.9 20
vertex 19.8 -16.4 20
vertex 18 -18.9 20.7
endloop
endfacet
facet normal 0.82 -0.58 0
outer loop
vertex 18 -18.9 20.7
vertex 19.8 -16.4 20
vertex 19.8 -16.4 20.7
endloop
endfacet
facet normal 0.17 -0.99 0
outer loop
vertex 19.8 -16.4 20
vertex 21.1 -16.2 20
vertex 19.8 -16.4 20.7
endloop
endfacet
facet normal 0.17 -0.99 0
outer loop
vertex 19.8 -16.4 20.7
vertex 21.1 -16.2 20
vertex 21.1 -16.2 20.7
endloop
endfacet
facet normal -0.74 -0.68 0
outer loop
vertex 21.1 -16.2 20
vertex 22 -17.2 20
vertex 21.1 -16.2 20.7
endloop
endfacet
facet normal -0.74 -0.68 0
outer loop
vertex 21.1 -16.2 20.7
vertex 22 -17.2 20
vertex 22 -17.2 20.7
endloop
endfacet
facet normal -0.92 -0.38 0
outer loop
vertex 22 -17.2 20
vertex 22.7 -18.9 20
vertex 22 -17.2 20.7
endloop
endfacet
facet normal -0.92 -0.38 0
outer loop
vertex 22 -17.2 20.7
vertex 22.7 -18.9 20
vertex 22.7 -18.9 20.7
endloop
endfacet
facet normal -1 -0.04 0
outer loop
vertex 22.7 -18.9 20
vertex 22.8 -21.1 20
vertex 22.7 -18.9 20.7
endloop
endfacet
facet normal -1 -0.04 0
outer loop
vertex 22.7 -18.9 20.7
vertex 22.8 -21.1 20
vertex 22.8 -21.1 20.7
endloop
endfacet
facet normal -0.89 0.45 0
outer loop
vertex 22.8 -21.1 20
vertex 22.3 -22.2 20
vertex 22.8 -21.1 20.7
endloop
endfacet
facet normal -0.89 0.45 0
outer loop
vertex 22.8 -21.1 20.7
vertex 22.3 -22.2 20
vertex 22.3 -22.2 20.7
endloop
endfacet
facet normal -0.05 1 0
outer loop
vertex 22.3 -22.2 20
vertex 21.2 -22.2 20
vertex 22.3 -22.2 20.7
endloop
endfacet
facet normal -0.05 1 0
outer loop
vertex 22.3 -22.2 20.7
vertex 21.2 -22.2 20
vertex 21.2 -22.2 20.7
endloop
endfacet
facet normal -0.86 -0.51 0
outer loop
vertex 21.2 -22.2 20
vertex 21.8 -23.2 20
vertex 21.2 -22.2 20.7
endloop
endfacet
facet normal -0.86 -0.51 0
outer loop
vertex 21.2 -22.2 20.7
vertex 21.8 -23.2 20
vertex 21.8 -23.2 20.7
endloop
endfacet
facet normal 0.21 -0.98 0
outer loop
vertex 21.8 -23.2 20
vertex 23.1 -22.9 20
vertex 21.8 -23.2 20.7
endloop
endfacet
facet normal 0.21 -0.98 0
outer loop
vertex 21.8 -23.2 20.7
vertex 23.1 -22.9 20
vertex 23.1 -22.9 20.7
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 17.5 -22.3 20.7
vertex 16.4 -22.3 20.7
vertex 16.7 -23.3 20.7
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 17.7 -22.9 20.7
vertex 17.5 -22.3 20.7
vertex 16.7 -23.3 20.7
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 18 -24.4 20.7
vertex 17.7 -22.9 20.7
vertex 16.7 -23.3 20.7
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 18 -18.9 20.7
vertex 17.5 -18.1 20.7
vertex 16.4 -22.3 20.7
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 18 -18.9 20.7
vertex 16.4 -22.3 20.7
vertex 17.5 -22.3 20.7
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 18.6 -16.4 20.7
vertex 17.5 -18.1 20.7
vertex 18 -18.9 20.7
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 18.7 -23.6 20.7
vertex 17.7 -22.9 20.7
vertex 18 -24.4 20.7
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 19.8 -16.4 20.7
vertex 19.8 -15.4 20.7
vertex 18.6 -16.4 20.7
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 19.8 -16.4 20.7
vertex 18.6 -16.4 20.7
vertex 18 -18.9 20.7
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 20.1 -24.6 20.7
vertex 18.7 -23.6 20.7
vertex 18 -24.4 20.7
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 20.3 -23.6 20.7
vertex 18.7 -23.6 20.7
vertex 20.1 -24.6 20.7
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 20.5 -24.2 20.7
vertex 20.3 -23.6 20.7
vertex 20.1 -24.6 20.7
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 21.1 -16.2 20.7
vertex 20.6 -15.2 20.7
vertex 19.8 -15.4 20.7
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 21.1 -16.2 20.7
vertex 19.8 -15.4 20.7
vertex 19.8 -16.4 20.7
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 22 -15.5 20.7
vertex 20.6 -15.2 20.7
vertex 21.1 -16.2 20.7
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 22 -17.2 20.7
vertex 22 -15.5 20.7
vertex 21.1 -16.2 20.7
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 22.3 -22.2 20.7
vertex 21.2 -22.2 20.7
vertex 21.8 -23.2 20.7
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 23.1 -22.9 20.7
vertex 22.8 -21.1 20.7
vertex 22.3 -22.2 20.7
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 23.1 -22.9 20.7
vertex 22.3 -22.2 20.7
vertex 21.8 -23.2 20.7
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 23.4 -17.3 20.7
vertex 22 -17.2 20.7
vertex 22.7 -18.9 20.7
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 23.4 -17.3 20.7
vertex 22 -15.5 20.7
vertex 22 -17.2 20.7
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 23.8 -20.1 20.7
vertex 22.7 -18.9 20.7
vertex 22.8 -21.1 20.7
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 23.8 -20.1 20.7
vertex 22.8 -21.1 20.7
vertex 23.1 -22.9 20.7
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 23.8 -20.1 20.7
vertex 23.4 -17.3 20.7
vertex 22.7 -18.9 20.7
endloop
endfacet
facet normal -0.92 -0.4 0
outer loop
vertex -32.5 -0.2 20
vertex -31.7 -2.2 20
vertex -32.5 -0.2 20.7
endloop
endfacet
facet normal -0.92 -0.4 0
outer loop
vertex -32.5 -0.2 20.7
vertex -31.7 -2.2 20
vertex -31.7 -2.2 20.7
endloop
endfacet
facet normal -0.28 -0.96 0
outer loop
vertex -31.7 -2.2 20
vertex -30.8 -2.4 20
vertex -31.7 -2.2 20.7
endloop
endfacet
facet normal -0.28 -0.96 0
outer loop
vertex -31.7 -2.2 20.7
vertex -30.8 -2.4 20
vertex -30.8 -2.4 20.7
endloop
endfacet
facet normal 0.11 -0.99 0
outer loop
vertex -30.8 -2.4 20
vertex -27 -2 20
vertex -30.8 -2.4 20.7
endloop
endfacet
facet normal 0.11 -0.99 0
outer loop
vertex -30.8 -2.4 20.7
vertex -27 -2 20
vertex -27 -2 20.7
endloop
endfacet
facet normal -0.22 -0.98 0
outer loop
vertex -27 -2 20
vertex -24.7 -2.5 20
vertex -27 -2 20.7
endloop
endfacet
facet normal -0.22 -0.98 0
outer loop
vertex -27 -2 20.7
vertex -24.7 -2.5 20
vertex -24.7 -2.5 20.7
endloop
endfacet
facet normal 0.75 0.66 0
outer loop
vertex -24.7 -2.5 20
vertex -25.6 -1.5 20
vertex -24.7 -2.5 20.7
endloop
endfacet
facet normal 0.75 0.66 0
outer loop
vertex -24.7 -2.5 20.7
vertex -25.6 -1.5 20
vertex -25.6 -1.5 20.7
endloop
endfacet
facet normal 0.19 0.98 0
outer loop
vertex -25.6 -1.5 20
vertex -27.9 -1 20
vertex -25.6 -1.5 20.7
endloop
endfacet
facet normal 0.19 0.98 0
outer loop
vertex -25.6 -1.5 20.7
vertex -27.9 -1 20
vertex -27.9 -1 20.7
endloop
endfacet
facet normal 0.81 -0.59 0
outer loop
vertex -27.9 -1 20
vertex -27.4 -0.3 20
vertex -27.9 -1 20.7
endloop
endfacet
facet normal 0.81 -0.59 0
outer loop
vertex -27.9 -1 20.7
vertex -27.4 -0.3 20
vertex -27.4 -0.3 20.7
endloop
endfacet
facet normal 0.71 -0.7 0
outer loop
vertex -27.4 -0.3 20
vertex -25.2 1.9 20
vertex -27.4 -0.3 20.7
endloop
endfacet
facet normal 0.71 -0.7 0
outer loop
vertex -27.4 -0.3 20.7
vertex -25.2 1.9 20
vertex -25.2 1.9 20.7
endloop
endfacet
facet normal 0.99 -0.12 0
outer loop
vertex -25.2 1.9 20
vertex -25.2 2.3 20
vertex -25.2 1.9 20.7
endloop
endfacet
facet normal 0.99 -0.12 0
outer loop
vertex -25.2 1.9 20.7
vertex -25.2 2.3 20
vertex -25.2 2.3 20.7
endloop
endfacet
facet normal 0.41 0.91 0
outer loop
vertex -25.2 2.3 20
vertex -25.7 2.5 20
vertex -25.2 2.3 20.7
endloop
endfacet
facet normal 0.41 0.91 0
outer loop
vertex -25.2 2.3 20.7
vertex -25.7 2.5 20
vertex -25.7 2.5 20.7
endloop
endfacet
facet normal -0.66 0.75 0
outer loop
vertex -25.7 2.5 20
vertex -28.5 0 20
vertex -25.7 2.5 20.7
endloop
endfacet
facet normal -0.66 0.75 0
outer loop
vertex -25.7 2.5 20.7
vertex -28.5 0 20
vertex -28.5 0 20.7
endloop
endfacet
facet normal 0.7 0.72 0
outer loop
vertex -28.5 0 20
vertex -29.9 1.4 20
vertex -28.5 0 20.7
endloop
endfacet
facet normal 0.7 0.72 0
outer loop
vertex -28.5 0 20.7
vertex -29.9 1.4 20
vertex -29.9 1.4 20.7
endloop
endfacet
facet normal 0.22 0.98 0
outer loop
vertex -29.9 1.4 20
vertex -31.5 1.8 20
vertex -29.9 1.4 20.7
endloop
endfacet
facet normal 0.22 0.98 0
outer loop
vertex -29.9 1.4 20.7
vertex -31.5 1.8 20
vertex -31.5 1.8 20.7
endloop
endfacet
facet normal -0.72 0.69 0
outer loop
vertex -31.5 1.8 20
vertex -32.2 1 20
vertex -31.5 1.8 20.7
endloop
endfacet
facet normal -0.72 0.69 0
outer loop
vertex -31.5 1.8 20.7
vertex -32.2 1 20
vertex -32.2 1 20.7
endloop
endfacet
facet normal -0.96 0.27 0
outer loop
vertex -32.2 1 20
vertex -32.5 -0.2 20
vertex -32.2 1 20.7
endloop
endfacet
facet normal -0.96 0.27 0
outer loop
vertex -32.2 1 20.7
vertex -32.5 -0.2 20
vertex -32.5 -0.2 20.7
endloop
endfacet
facet normal 0.9 -0.43 0
outer loop
vertex -31.8 -0.1 20
vertex -31.4 0.7 20
vertex -31.8 -0.1 20.7
endloop
endfacet
facet normal 0.9 -0.43 0
outer loop
vertex -31.8 -0.1 20.7
vertex -31.4 0.7 20
vertex -31.4 0.7 20.7
endloop
endfacet
facet normal 0.23 -0.97 0
outer loop
vertex -31.4 0.7 20
vertex -30.8 0.9 20
vertex -31.4 0.7 20.7
endloop
endfacet
facet normal 0.23 -0.97 0
outer loop
vertex -31.4 0.7 20.7
vertex -30.8 0.9 20
vertex -30.8 0.9 20.7
endloop
endfacet
facet normal -0.56 -0.83 0
outer loop
vertex -30.8 0.9 20
vertex -29.8 0.2 20
vertex -30.8 0.9 20.7
endloop
endfacet
facet normal -0.56 -0.83 0
outer loop
vertex -30.8 0.9 20.7
vertex -29.8 0.2 20
vertex -29.8 0.2 20.7
endloop
endfacet
facet normal -0.9 -0.44 0
outer loop
vertex -29.8 0.2 20
vertex -29.3 -0.8 20
vertex -29.8 0.2 20.7
endloop
endfacet
facet normal -0.9 -0.44 0
outer loop
vertex -29.8 0.2 20.7
vertex -29.3 -0.8 20
vertex -29.3 -0.8 20.7
endloop
endfacet
facet normal -0.9 0.43 0
outer loop
vertex -29.3 -0.8 20
vertex -29.6 -1.4 20
vertex -29.3 -0.8 20.7
endloop
endfacet
facet normal -0.9 0.43 0
outer loop
vertex -29.3 -0.8 20.7
vertex -29.6 -1.4 20
vertex -29.6 -1.4 20.7
endloop
endfacet
facet normal -0.15 0.99 0
outer loop
vertex -29.6 -1.4 20
vertex -31 -1.6 20
vertex -29.6 -1.4 20.7
endloop
endfacet
facet normal -0.15 0.99 0
outer loop
vertex -29.6 -1.4 20.7
vertex -31 -1.6 20
vertex -31 -1.6 20.7
endloop
endfacet
facet normal 0.88 0.47 0
outer loop
vertex -31 -1.6 20
vertex -31.8 -0.1 20
vertex -31 -1.6 20.7
endloop
endfacet
facet normal 0.88 0.47 0
outer loop
vertex -31 -1.6 20.7
vertex -31.8 -0.1 20
vertex -31.8 -0.1 20.7
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -25.2 1.9 20.7
vertex -25.2 2.3 20.7
vertex -25.7 2.5 20.7
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -27.4 -0.3 20.7
vertex -25.2 1.9 20.7
vertex -25.7 2.5 20.7
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -28.5 0 20.7
vertex -27.4 -0.3 20.7
vertex -25.7 2.5 20.7
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -27.9 -1 20.7
vertex -27.4 -0.3 20.7
vertex -28.5 0 20.7
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -27 -2 20.7
vertex -24.7 -2.5 20.7
vertex -25.6 -1.5 20.7
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -29.8 0.2 20.7
vertex -28.5 0 20.7
vertex -29.9 1.4 20.7
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -30.8 0.9 20.7
vertex -29.9 1.4 20.7
vertex -31.5 1.8 20.7
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -30.8 0.9 20.7
vertex -29.8 0.2 20.7
vertex -29.9 1.4 20.7
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -29.3 -0.8 20.7
vertex -28.5 0 20.7
vertex -29.8 0.2 20.7
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -29.3 -0.8 20.7
vertex -27.9 -1 20.7
vertex -28.5 0 20.7
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -31.4 0.7 20.7
vertex -30.8 0.9 20.7
vertex -31.5 1.8 20.7
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -29.6 -1.4 20.7
vertex -27.9 -1 20.7
vertex -29.3 -0.8 20.7
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -29.6 -1.4 20.7
vertex -27 -2 20.7
vertex -27.9 -1 20.7
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -32.2 1 20.7
vertex -31.4 0.7 20.7
vertex -31.5 1.8 20.7
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -31.8 -0.1 20.7
vertex -31.4 0.7 20.7
vertex -32.2 1 20.7
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -32.5 -0.2 20.7
vertex -31.8 -0.1 20.7
vertex -32.2 1 20.7
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -30.8 -2.4 20.7
vertex -29.6 -1.4 20.7
vertex -31 -1.6 20.7
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -30.8 -2.4 20.7
vertex -27 -2 20.7
vertex -29.6 -1.4 20.7
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -31.7 -2.2 20.7
vertex -31 -1.6 20.7
vertex -31.8 -0.1 20.7
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -31.7 -2.2 20.7
vertex -31.8 -0.1 20.7
vertex -32.5 -0.2 20.7
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -31.7 -2.2 20.7
vertex -30.8 -2.4 20.7
vertex -31 -1.6 20.7
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -25.6 -1.5 20.7
vertex -27.9 -1 20.7
vertex -27 -2 20.7
endloop
endfacet
facet normal 0.47 0.88 0
outer loop
vertex 24.2 21.8 20
vertex 22.7 22.6 20
vertex 24.2 21.8 20.7
endloop
endfacet
facet normal 0.47 0.88 0
outer loop
vertex 24.2 21.8 20.7
vertex 22.7 22.6 20
vertex 22.7 22.6 20.7
endloop
endfacet
facet normal 0.03 1 0
outer loop
vertex 22.7 22.6 20
vertex 21.2 22.6 20
vertex 22.7 22.6 20.7
endloop
endfacet
facet normal 0.03 1 0
outer loop
vertex 22.7 22.6 20.7
vertex 21.2 22.6 20
vertex 21.2 22.6 20.7
endloop
endfacet
facet normal -0.19 0.98 0
outer loop
vertex 21.2 22.6 20
vertex 18.7 22.1 20
vertex 21.2 22.6 20.7
endloop
endfacet
facet normal -0.19 0.98 0
outer loop
vertex 21.2 22.6 20.7
vertex 18.7 22.1 20
vertex 18.7 22.1 20.7
endloop
endfacet
facet normal -0.47 0.88 0
outer loop
vertex 18.7 22.1 20
vertex 17.2 21.3 20
vertex 18.7 22.1 20.7
endloop
endfacet
facet normal -0.47 0.88 0
outer loop
vertex 18.7 22.1 20.7
vertex 17.2 21.3 20
vertex 17.2 21.3 20.7
endloop
endfacet
facet normal -0.85 0.52 0
outer loop
vertex 17.2 21.3 20
vertex 16.3 19.8 20
vertex 17.2 21.3 20.7
endloop
endfacet
facet normal -0.85 0.52 0
outer loop
vertex 17.2 21.3 20.7
vertex 16.3 19.8 20
vertex 16.3 19.8 20.7
endloop
endfacet
facet normal -1 -0.07 0
outer loop
vertex 16.3 19.8 20
vertex 16.3 18.7 20
vertex 16.3 19.8 20.7
endloop
endfacet
facet normal -1 -0.07 0
outer loop
vertex 16.3 19.8 20.7
vertex 16.3 18.7 20
vertex 16.3 18.7 20.7
endloop
endfacet
facet normal -0.57 -0.82 0
outer loop
vertex 16.3 18.7 20
vertex 19.4 16.6 20
vertex 16.3 18.7 20.7
endloop
endfacet
facet normal -0.57 -0.82 0
outer loop
vertex 16.3 18.7 20.7
vertex 19.4 16.6 20
vertex 19.4 16.6 20.7
endloop
endfacet
facet normal -0.33 -0.94 0
outer loop
vertex 19.4 16.6 20
vertex 20.2 16.3 20
vertex 19.4 16.6 20.7
endloop
endfacet
facet normal -0.33 -0.94 0
outer loop
vertex 19.4 16.6 20.7
vertex 20.2 16.3 20
vertex 20.2 16.3 20.7
endloop
endfacet
facet normal 0.73 -0.68 0
outer loop
vertex 20.2 16.3 20
vertex 20.5 16.6 20
vertex 20.2 16.3 20.7
endloop
endfacet
facet normal 0.73 -0.68 0
outer loop
vertex 20.2 16.3 20.7
vertex 20.5 16.6 20
vertex 20.5 16.6 20.7
endloop
endfacet
facet normal 0.53 0.85 0
outer loop
vertex 20.5 16.6 20
vertex 19.3 17.3 20
vertex 20.5 16.6 20.7
endloop
endfacet
facet normal 0.53 0.85 0
outer loop
vertex 20.5 16.6 20.7
vertex 19.3 17.3 20
vertex 19.3 17.3 20.7
endloop
endfacet
facet normal 0.55 0.84 0
outer loop
vertex 19.3 17.3 20
vertex 17 18.8 20
vertex 19.3 17.3 20.7
endloop
endfacet
facet normal 0.55 0.84 0
outer loop
vertex 19.3 17.3 20.7
vertex 17 18.8 20
vertex 17 18.8 20.7
endloop
endfacet
facet normal 1 -0.03 0
outer loop
vertex 17 18.8 20
vertex 17.1 20 20
vertex 17 18.8 20.7
endloop
endfacet
facet normal 1 -0.03 0
outer loop
vertex 17 18.8 20.7
vertex 17.1 20 20
vertex 17.1 20 20.7
endloop
endfacet
facet normal 0.63 -0.77 0
outer loop
vertex 17.1 20 20
vertex 18.5 21.2 20
vertex 17.1 20 20.7
endloop
endfacet
facet normal 0.63 -0.77 0
outer loop
vertex 17.1 20 20.7
vertex 18.5 21.2 20
vertex 18.5 21.2 20.7
endloop
endfacet
facet normal 0.21 -0.98 0
outer loop
vertex 18.5 21.2 20
vertex 21.6 21.9 20
vertex 18.5 21.2 20.7
endloop
endfacet
facet normal 0.21 -0.98 0
outer loop
vertex 18.5 21.2 20.7
vertex 21.6 21.9 20
vertex 21.6 21.9 20.7
endloop
endfacet
facet normal -0.29 -0.96 0
outer loop
vertex 21.6 21.9 20
vertex 23.5 21.3 20
vertex 21.6 21.9 20.7
endloop
endfacet
facet normal -0.29 -0.96 0
outer loop
vertex 21.6 21.9 20.7
vertex 23.5 21.3 20
vertex 23.5 21.3 20.7
endloop
endfacet
facet normal -0.99 0.15 0
outer loop
vertex 23.5 21.3 20
vertex 23.5 20.9 20
vertex 23.5 21.3 20.7
endloop
endfacet
facet normal -0.99 0.15 0
outer loop
vertex 23.5 21.3 20.7
vertex 23.5 20.9 20
vertex 23.5 20.9 20.7
endloop
endfacet
facet normal -0.47 0.88 0
outer loop
vertex 23.5 20.9 20
vertex 22.2 20.2 20
vertex 23.5 20.9 20.7
endloop
endfacet
facet normal -0.47 0.88 0
outer loop
vertex 23.5 20.9 20.7
vertex 22.2 20.2 20
vertex 22.2 20.2 20.7
endloop
endfacet
facet normal -0.11 -0.99 0
outer loop
vertex 22.2 20.2 20
vertex 23.6 20.1 20
vertex 22.2 20.2 20.7
endloop
endfacet
facet normal -0.11 -0.99 0
outer loop
vertex 22.2 20.2 20.7
vertex 23.6 20.1 20
vertex 23.6 20.1 20.7
endloop
endfacet
facet normal 0.65 -0.76 0
outer loop
vertex 23.6 20.1 20
vertex 24.5 20.8 20
vertex 23.6 20.1 20.7
endloop
endfacet
facet normal 0.65 -0.76 0
outer loop
vertex 23.6 20.1 20.7
vertex 24.5 20.8 20
vertex 24.5 20.8 20.7
endloop
endfacet
facet normal 0.94 0.34 0
outer loop
vertex 24.5 20.8 20
vertex 24.2 21.8 20
vertex 24.5 20.8 20.7
endloop
endfacet
facet normal 0.94 0.34 0
outer loop
vertex 24.5 20.8 20.7
vertex 24.2 21.8 20
vertex 24.2 21.8 20.7
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 19.4 16.6 20.7
vertex 20.2 16.3 20.7
vertex 20.5 16.6 20.7
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 19.3 17.3 20.7
vertex 19.4 16.6 20.7
vertex 20.5 16.6 20.7
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 17 18.8 20.7
vertex 16.3 18.7 20.7
vertex 19.4 16.6 20.7
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 17 18.8 20.7
vertex 19.4 16.6 20.7
vertex 19.3 17.3 20.7
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 16.3 19.8 20.7
vertex 16.3 18.7 20.7
vertex 17 18.8 20.7
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 17.1 20 20.7
vertex 16.3 19.8 20.7
vertex 17 18.8 20.7
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 23.5 20.9 20.7
vertex 22.2 20.2 20.7
vertex 23.6 20.1 20.7
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 23.5 20.9 20.7
vertex 23.6 20.1 20.7
vertex 24.5 20.8 20.7
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 17.2 21.3 20.7
vertex 17.1 20 20.7
vertex 18.5 21.2 20.7
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 17.2 21.3 20.7
vertex 16.3 19.8 20.7
vertex 17.1 20 20.7
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 23.5 21.3 20.7
vertex 23.5 20.9 20.7
vertex 24.5 20.8 20.7
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 24.2 21.8 20.7
vertex 23.5 21.3 20.7
vertex 24.5 20.8 20.7
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 18.7 22.1 20.7
vertex 18.5 21.2 20.7
vertex 21.6 21.9 20.7
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 18.7 22.1 20.7
vertex 17.2 21.3 20.7
vertex 18.5 21.2 20.7
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 22.7 22.6 20.7
vertex 21.6 21.9 20.7
vertex 23.5 21.3 20.7
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 22.7 22.6 20.7
vertex 23.5 21.3 20.7
vertex 24.2 21.8 20.7
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 21.2 22.6 20.7
vertex 21.6 21.9 20.7
vertex 22.7 22.6 20.7
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 21.2 22.6 20.7
vertex 18.7 22.1 20.7
vertex 21.6 21.9 20.7
endloop
endfacet
facet normal -0.5 0.87 0
outer loop
vertex -0.1 32.5 20
vertex -2.7 31 20
vertex -0.1 32.5 20.7
endloop
endfacet
facet normal -0.5 0.87 0
outer loop
vertex -0.1 32.5 20.7
vertex -2.7 31 20
vertex -2.7 31 20.7
endloop
endfacet
facet normal -0.81 0.58 0
outer loop
vertex -2.7 31 20
vertex -4.3 28.8 20
vertex -2.7 31 20.7
endloop
endfacet
facet normal -0.81 0.58 0
outer loop
vertex -2.7 31 20.7
vertex -4.3 28.8 20
vertex -4.3 28.8 20.7
endloop
endfacet
facet normal -0.99 0.13 0
outer loop
vertex -4.3 28.8 20
vertex -4.6 26.5 20
vertex -4.3 28.8 20.7
endloop
endfacet
facet normal -0.99 0.13 0
outer loop
vertex -4.3 28.8 20.7
vertex -4.6 26.5 20
vertex -4.6 26.5 20.7
endloop
endfacet
facet normal -0.86 -0.51 0
outer loop
vertex -4.6 26.5 20
vertex -3.9 25.3 20
vertex -4.6 26.5 20.7
endloop
endfacet
facet normal -0.86 -0.51 0
outer loop
vertex -4.6 26.5 20.7
vertex -3.9 25.3 20
vertex -3.9 25.3 20.7
endloop
endfacet
facet normal -0.49 -0.87 0
outer loop
vertex -3.9 25.3 20
vertex -3.1 24.9 20
vertex -3.9 25.3 20.7
endloop
endfacet
facet normal -0.49 -0.87 0
outer loop
vertex -3.9 25.3 20.7
vertex -3.1 24.9 20
vertex -3.1 24.9 20.7
endloop
endfacet
facet normal -0.11 -0.99 0
outer loop
vertex -3.1 24.9 20
vertex -1.5 24.7 20
vertex -3.1 24.9 20.7
endloop
endfacet
facet normal -0.11 -0.99 0
outer loop
vertex -3.1 24.9 20.7
vertex -1.5 24.7 20
vertex -1.5 24.7 20.7
endloop
endfacet
facet normal 0.23 -0.97 0
outer loop
vertex -1.5 24.7 20
vertex 0.4 25.2 20
vertex -1.5 24.7 20.7
endloop
endfacet
facet normal 0.23 -0.97 0
outer loop
vertex -1.5 24.7 20.7
vertex 0.4 25.2 20
vertex 0.4 25.2 20.7
endloop
endfacet
facet normal 0.5 -0.87 0
outer loop
vertex 0.4 25.2 20
vertex 4.2 27.3 20
vertex 0.4 25.2 20.7
endloop
endfacet
facet normal 0.5 -0.87 0
outer loop
vertex 0.4 25.2 20.7
vertex 4.2 27.3 20
vertex 4.2 27.3 20.7
endloop
endfacet
facet normal 0.91 -0.41 0
outer loop
vertex 4.2 27.3 20
vertex 4.6 28.3 20
vertex 4.2 27.3 20.7
endloop
endfacet
facet normal 0.91 -0.41 0
outer loop
vertex 4.2 27.3 20.7
vertex 4.6 28.3 20
vertex 4.6 28.3 20.7
endloop
endfacet
facet normal 1 0.04 0
outer loop
vertex 4.6 28.3 20
vertex 4.5 30 20
vertex 4.6 28.3 20.7
endloop
endfacet
facet normal 1 0.04 0
outer loop
vertex 4.6 28.3 20.7
vertex 4.5 30 20
vertex 4.5 30 20.7
endloop
endfacet
facet normal 0.77 0.63 0
outer loop
vertex 4.5 30 20
vertex 3.2 31.6 20
vertex 4.5 30 20.7
endloop
endfacet
facet normal 0.77 0.63 0
outer loop
vertex 4.5 30 20.7
vertex 3.2 31.6 20
vertex 3.2 31.6 20.7
endloop
endfacet
facet normal -0.06 1 0
outer loop
vertex 3.2 31.6 20
vertex 2.6 31.6 20
vertex 3.2 31.6 20.7
endloop
endfacet
facet normal -0.06 1 0
outer loop
vertex 3.2 31.6 20.7
vertex 2.6 31.6 20
vertex 2.6 31.6 20.7
endloop
endfacet
facet normal -0.89 0.46 0
outer loop
vertex 2.6 31.6 20
vertex 2.3 31.1 20
vertex 2.6 31.6 20.7
endloop
endfacet
facet normal -0.89 0.46 0
outer loop
vertex 2.6 31.6 20.7
vertex 2.3 31.1 20
vertex 2.3 31.1 20.7
endloop
endfacet
facet normal -0.72 -0.69 0
outer loop
vertex 2.3 31.1 20
vertex 3.4 29.9 20
vertex 2.3 31.1 20.7
endloop
endfacet
facet normal -0.72 -0.69 0
outer loop
vertex 2.3 31.1 20.7
vertex 3.4 29.9 20
vertex 3.4 29.9 20.7
endloop
endfacet
facet normal -0.98 -0.18 0
outer loop
vertex 3.4 29.9 20
vertex 3.7 28.7 20
vertex 3.4 29.9 20.7
endloop
endfacet
facet normal -0.98 -0.18 0
outer loop
vertex 3.4 29.9 20.7
vertex 3.7 28.7 20
vertex 3.7 28.7 20.7
endloop
endfacet
facet normal -0.88 0.47 0
outer loop
vertex 3.7 28.7 20
vertex 3.4 28.2 20
vertex 3.7 28.7 20.7
endloop
endfacet
facet normal -0.88 0.47 0
outer loop
vertex 3.7 28.7 20.7
vertex 3.4 28.2 20
vertex 3.4 28.2 20.7
endloop
endfacet
facet normal -0.6 0.8 0
outer loop
vertex 3.4 28.2 20
vertex 0.7 26.1 20
vertex 3.4 28.2 20.7
endloop
endfacet
facet normal -0.6 0.8 0
outer loop
vertex 3.4 28.2 20.7
vertex 0.7 26.1 20
vertex 0.7 26.1 20.7
endloop
endfacet
facet normal -0.17 0.99 0
outer loop
vertex 0.7 26.1 20
vertex -2.4 25.6 20
vertex 0.7 26.1 20.7
endloop
endfacet
facet normal -0.17 0.99 0
outer loop
vertex 0.7 26.1 20.7
vertex -2.4 25.6 20
vertex -2.4 25.6 20.7
endloop
endfacet
facet normal 0.58 0.82 0
outer loop
vertex -2.4 25.6 20
vertex -3.5 26.4 20
vertex -2.4 25.6 20.7
endloop
endfacet
facet normal 0.58 0.82 0
outer loop
vertex -2.4 25.6 20.7
vertex -3.5 26.4 20
vertex -3.5 26.4 20.7
endloop
endfacet
facet normal 1 -0.04 0
outer loop
vertex -3.5 26.4 20
vertex -3.4 27.8 20
vertex -3.5 26.4 20.7
endloop
endfacet
facet normal 1 -0.04 0
outer loop
vertex -3.5 26.4 20.7
vertex -3.4 27.8 20
vertex -3.4 27.8 20.7
endloop
endfacet
facet normal 0.92 -0.39 0
outer loop
vertex -3.4 27.8 20
vertex -2.7 29.5 20
vertex -3.4 27.8 20.7
endloop
endfacet
facet normal 0.92 -0.39 0
outer loop
vertex -3.4 27.8 20.7
vertex -2.7 29.5 20
vertex -2.7 29.5 20.7
endloop
endfacet
facet normal 0.74 -0.68 0
outer loop
vertex -2.7 29.5 20
vertex -1.2 31.1 20
vertex -2.7 29.5 20.7
endloop
endfacet
facet normal 0.74 -0.68 0
outer loop
vertex -2.7 29.5 20.7
vertex -1.2 31.1 20
vertex -1.2 31.1 20.7
endloop
endfacet
facet normal 0.32 -0.95 0
outer loop
vertex -1.2 31.1 20
vertex -0.1 31.5 20
vertex -1.2 31.1 20.7
endloop
endfacet
facet normal 0.32 -0.95 0
outer loop
vertex -1.2 31.1 20.7
vertex -0.1 31.5 20
vertex -0.1 31.5 20.7
endloop
endfacet
facet normal -0.67 -0.74 0
outer loop
vertex -0.1 31.5 20
vertex 0.7 30.7 20
vertex -0.1 31.5 20.7
endloop
endfacet
facet normal -0.67 -0.74 0
outer loop
vertex -0.1 31.5 20.7
vertex 0.7 30.7 20
vertex 0.7 30.7 20.7
endloop
endfacet
facet normal 0.97 -0.24 0
outer loop
vertex 0.7 30.7 20
vertex 1 31.8 20
vertex 0.7 30.7 20.7
endloop
endfacet
facet normal 0.97 -0.24 0
outer loop
vertex 0.7 30.7 20.7
vertex 1 31.8 20
vertex 1 31.8 20.7
endloop
endfacet
facet normal 0.54 0.84 0
outer loop
vertex 1 31.8 20
vertex -0.1 32.5 20
vertex 1 31.8 20.7
endloop
endfacet
facet normal 0.54 0.84 0
outer loop
vertex 1 31.8 20.7
vertex -0.1 32.5 20
vertex -0.1 32.5 20.7
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 3.4 28.2 20.7
vertex 4.2 27.3 20.7
vertex 4.6 28.3 20.7
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 3.7 28.7 20.7
vertex 3.4 28.2 20.7
vertex 4.6 28.3 20.7
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 4.5 30 20.7
vertex 3.7 28.7 20.7
vertex 4.6 28.3 20.7
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 0.7 26.1 20.7
vertex 0.4 25.2 20.7
vertex 4.2 27.3 20.7
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 0.7 26.1 20.7
vertex 4.2 27.3 20.7
vertex 3.4 28.2 20.7
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -1.5 24.7 20.7
vertex 0.4 25.2 20.7
vertex 0.7 26.1 20.7
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 3.4 29.9 20.7
vertex 3.7 28.7 20.7
vertex 4.5 30 20.7
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -2.4 25.6 20.7
vertex -3.1 24.9 20.7
vertex -1.5 24.7 20.7
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -2.4 25.6 20.7
vertex -1.5 24.7 20.7
vertex 0.7 26.1 20.7
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 3.2 31.6 20.7
vertex 3.4 29.9 20.7
vertex 4.5 30 20.7
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 2.3 31.1 20.7
vertex 3.4 29.9 20.7
vertex 3.2 31.6 20.7
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 2.6 31.6 20.7
vertex 2.3 31.1 20.7
vertex 3.2 31.6 20.7
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -3.5 26.4 20.7
vertex -3.9 25.3 20.7
vertex -3.1 24.9 20.7
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -3.5 26.4 20.7
vertex -3.1 24.9 20.7
vertex -2.4 25.6 20.7
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -4.6 26.5 20.7
vertex -3.9 25.3 20.7
vertex -3.5 26.4 20.7
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -3.4 27.8 20.7
vertex -4.6 26.5 20.7
vertex -3.5 26.4 20.7
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -0.1 31.5 20.7
vertex 0.7 30.7 20.7
vertex 1 31.8 20.7
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -0.1 32.5 20.7
vertex -1.2 31.1 20.7
vertex -0.1 31.5 20.7
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -0.1 32.5 20.7
vertex -0.1 31.5 20.7
vertex 1 31.8 20.7
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -4.3 28.8 20.7
vertex -3.4 27.8 20.7
vertex -2.7 29.5 20.7
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -4.3 28.8 20.7
vertex -4.6 26.5 20.7
vertex -3.4 27.8 20.7
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -2.7 31 20.7
vertex -2.7 29.5 20.7
vertex -1.2 31.1 20.7
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -2.7 31 20.7
vertex -1.2 31.1 20.7
vertex -0.1 32.5 20.7
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -2.7 31 20.7
vertex -4.3 28.8 20.7
vertex -2.7 29.5 20.7
endloop
endfacet
facet normal 0.99 0.15 0
outer loop
vertex 32.5 -1.1 20
vertex 31.9 2.4 20
vertex 32.5 -1.1 20.7
endloop
endfacet
facet normal 0.99 0.15 0
outer loop
vertex 32.5 -1.1 20.7
vertex 31.9 2.4 20
vertex 31.9 2.4 20.7
endloop
endfacet
facet normal 0.9 0.43 0
outer loop
vertex 31.9 2.4 20
vertex 31.3 3.8 20
vertex 31.9 2.4 20.7
endloop
endfacet
facet normal 0.9 0.43 0
outer loop
vertex 31.9 2.4 20.7
vertex 31.3 3.8 20
vertex 31.3 3.8 20.7
endloop
endfacet
facet normal -0.85 0.53 0
outer loop
vertex 31.3 3.8 20
vertex 30.5 2.6 20
vertex 31.3 3.8 20.7
endloop
endfacet
facet normal -0.85 0.53 0
outer loop
vertex 31.3 3.8 20.7
vertex 30.5 2.6 20
vertex 30.5 2.6 20.7
endloop
endfacet
facet normal -0.7 -0.72 0
outer loop
vertex 30.5 2.6 20
vertex 31.2 1.9 20
vertex 30.5 2.6 20.7
endloop
endfacet
facet normal -0.7 -0.72 0
outer loop
vertex 30.5 2.6 20.7
vertex 31.2 1.9 20
vertex 31.2 1.9 20.7
endloop
endfacet
facet normal -0.98 0.2 0
outer loop
vertex 31.2 1.9 20
vertex 31 1.2 20
vertex 31.2 1.9 20.7
endloop
endfacet
facet normal -0.98 0.2 0
outer loop
vertex 31.2 1.9 20.7
vertex 31 1.2 20
vertex 31 1.2 20.7
endloop
endfacet
facet normal -0.18 0.98 0
outer loop
vertex 31 1.2 20
vertex 25.2 0.1 20
vertex 31 1.2 20.7
endloop
endfacet
facet normal -0.18 0.98 0
outer loop
vertex 31 1.2 20.7
vertex 25.2 0.1 20
vertex 25.2 0.1 20.7
endloop
endfacet
facet normal -0.78 0.63 0
outer loop
vertex 25.2 0.1 20
vertex 24.7 -0.4 20
vertex 25.2 0.1 20.7
endloop
endfacet
facet normal -0.78 0.63 0
outer loop
vertex 25.2 0.1 20.7
vertex 24.7 -0.4 20
vertex 24.7 -0.4 20.7
endloop
endfacet
facet normal -0.22 -0.97 0
outer loop
vertex 24.7 -0.4 20
vertex 25.6 -0.6 20
vertex 24.7 -0.4 20.7
endloop
endfacet
facet normal -0.22 -0.97 0
outer loop
vertex 24.7 -0.4 20.7
vertex 25.6 -0.6 20
vertex 25.6 -0.6 20.7
endloop
endfacet
facet normal 0.1 -0.99 0
outer loop
vertex 25.6 -0.6 20
vertex 31.3 0 20
vertex 25.6 -0.6 20.7
endloop
endfacet
facet normal 0.1 -0.99 0
outer loop
vertex 25.6 -0.6 20.7
vertex 31.3 0 20
vertex 31.3 0 20.7
endloop
endfacet
facet normal -0.99 -0.16 0
outer loop
vertex 31.3 0 20
vertex 31.9 -3.8 20
vertex 31.3 0 20.7
endloop
endfacet
facet normal -0.99 -0.16 0
outer loop
vertex 31.3 0 20.7
vertex 31.9 -3.8 20
vertex 31.9 -3.8 20.7
endloop
endfacet
facet normal 0.77 -0.64 0
outer loop
vertex 31.9 -3.8 20
vertex 32.5 -3.2 20
vertex 31.9 -3.8 20.7
endloop
endfacet
facet normal 0.77 -0.64 0
outer loop
vertex 31.9 -3.8 20.7
vertex 32.5 -3.2 20
vertex 32.5 -3.2 20.7
endloop
endfacet
facet normal 1 -0.02 0
outer loop
vertex 32.5 -3.2 20
vertex 32.5 -1.1 20
vertex 32.5 -3.2 20.7
endloop
endfacet
facet normal 1 -0.02 0
outer loop
vertex 32.5 -3.2 20.7
vertex 32.5 -1.1 20
vertex 32.5 -1.1 20.7
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 25.2 0.1 20.7
vertex 24.7 -0.4 20.7
vertex 25.6 -0.6 20.7
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 31.3 0 20.7
vertex 31.9 -3.8 20.7
vertex 32.5 -3.2 20.7
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 32.5 -1.1 20.7
vertex 31.3 0 20.7
vertex 32.5 -3.2 20.7
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 31 1.2 20.7
vertex 25.6 -0.6 20.7
vertex 31.3 0 20.7
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 31.9 2.4 20.7
vertex 30.5 2.6 20.7
vertex 31.2 1.9 20.7
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 31.9 2.4 20.7
vertex 31.2 1.9 20.7
vertex 31 1.2 20.7
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 31.9 2.4 20.7
vertex 31 1.2 20.7
vertex 31.3 0 20.7
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 31.9 2.4 20.7
vertex 31.3 0 20.7
vertex 32.5 -1.1 20.7
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 31.3 3.8 20.7
vertex 30.5 2.6 20.7
vertex 31.9 2.4 20.7
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 31 1.2 20.7
vertex 25.2 0.1 20.7
vertex 25.6 -0.6 20.7
endloop
endfacet
facet normal 0.62 0.55 0.55
outer loop
vertex 46.6 -13.3 6.7
vertex 45.5 -11.1 5.7
vertex 45.5 -12.9 7.5
endloop
endfacet
facet normal 0.62 0.55 0.55
outer loop
vertex 46.6 -13.3 6.7
vertex 46.6 -11.9 5.3
vertex 45.5 -11.1 5.7
endloop
endfacet
facet normal 0.62 0 0.78
outer loop
vertex 46.6 -15.1 6.7
vertex 45.5 -12.9 7.5
vertex 45.5 -15.5 7.5
endloop
endfacet
facet normal 0.62 0 0.78
outer loop
vertex 46.6 -15.1 6.7
vertex 46.6 -13.3 6.7
vertex 45.5 -12.9 7.5
endloop
endfacet
facet normal 0.62 -0.55 0.55
outer loop
vertex 46.6 -16.5 5.3
vertex 45.5 -15.5 7.5
vertex 45.5 -17.3 5.7
endloop
endfacet
facet normal 0.62 -0.55 0.55
outer loop
vertex 46.6 -16.5 5.3
vertex 46.6 -15.1 6.7
vertex 45.5 -15.5 7.5
endloop
endfacet
facet normal 0.62 -0.78 0
outer loop
vertex 46.6 -16.5 3.5
vertex 45.5 -17.3 5.7
vertex 45.5 -17.3 3.1
endloop
endfacet
facet normal 0.62 -0.78 0
outer loop
vertex 46.6 -16.5 3.5
vertex 46.6 -16.5 5.3
vertex 45.5 -17.3 5.7
endloop
endfacet
facet normal 0.62 -0.55 -0.55
outer loop
vertex 46.6 -15.1 2.1
vertex 45.5 -17.3 3.1
vertex 45.5 -15.5 1.3
endloop
endfacet
facet normal 0.62 -0.55 -0.55
outer loop
vertex 46.6 -15.1 2.1
vertex 46.6 -16.5 3.5
vertex 45.5 -17.3 3.1
endloop
endfacet
facet normal 0.62 0 -0.78
outer loop
vertex 46.6 -13.3 2.1
vertex 45.5 -15.5 1.3
vertex 45.5 -12.9 1.3
endloop
endfacet
facet normal 0.62 0 -0.78
outer loop
vertex 46.6 -13.3 2.1
vertex 46.6 -15.1 2.1
vertex 45.5 -15.5 1.3
endloop
endfacet
facet normal 0.62 0.55 -0.55
outer loop
vertex 46.6 -11.9 3.5
vertex 45.5 -12.9 1.3
vertex 45.5 -11.1 3.1
endloop
endfacet
facet normal 0.62 0.55 -0.55
outer loop
vertex 46.6 -11.9 3.5
vertex 46.6 -13.3 2.1
vertex 45.5 -12.9 1.3
endloop
endfacet
facet normal 0.62 0.78 0
outer loop
vertex 46.6 -11.9 5.3
vertex 45.5 -11.1 3.1
vertex 45.5 -11.1 5.7
endloop
endfacet
facet normal 0.62 0.78 0
outer loop
vertex 46.6 -11.9 5.3
vertex 46.6 -11.9 3.5
vertex 45.5 -11.1 3.1
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 46.6 -16.5 3.5
vertex 46.6 -15.1 6.7
vertex 46.6 -16.5 5.3
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 46.6 -13.3 2.1
vertex 46.6 -11.9 5.3
vertex 46.6 -13.3 6.7
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 46.6 -13.3 2.1
vertex 46.6 -11.9 3.5
vertex 46.6 -11.9 5.3
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 46.6 -15.1 2.1
vertex 46.6 -13.3 6.7
vertex 46.6 -15.1 6.7
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 46.6 -15.1 2.1
vertex 46.6 -15.1 6.7
vertex 46.6 -16.5 3.5
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 46.6 -15.1 2.1
vertex 46.6 -13.3 2.1
vertex 46.6 -13.3 6.7
endloop
endfacet
facet normal 0.44 0.63 0.63
outer loop
vertex 46.6 8.8 11.6
vertex 45.5 10.1 11
vertex 45.5 9 12.1
endloop
endfacet
facet normal 0.44 0.63 0.63
outer loop
vertex 46.6 8.8 11.6
vertex 46.6 9.6 10.8
vertex 45.5 10.1 11
endloop
endfacet
facet normal 0.44 0 0.9
outer loop
vertex 46.6 7.6 11.6
vertex 45.5 9 12.1
vertex 45.5 7.4 12.1
endloop
endfacet
facet normal 0.44 0 0.9
outer loop
vertex 46.6 7.6 11.6
vertex 46.6 8.8 11.6
vertex 45.5 9 12.1
endloop
endfacet
facet normal 0.44 -0.63 0.63
outer loop
vertex 46.6 6.8 10.8
vertex 45.5 7.4 12.1
vertex 45.5 6.3 11
endloop
endfacet
facet normal 0.44 -0.63 0.63
outer loop
vertex 46.6 6.8 10.8
vertex 46.6 7.6 11.6
vertex 45.5 7.4 12.1
endloop
endfacet
facet normal 0.44 -0.9 0
outer loop
vertex 46.6 6.8 9.6
vertex 45.5 6.3 11
vertex 45.5 6.3 9.4
endloop
endfacet
facet normal 0.44 -0.9 0
outer loop
vertex 46.6 6.8 9.6
vertex 46.6 6.8 10.8
vertex 45.5 6.3 11
endloop
endfacet
facet normal 0.44 -0.63 -0.63
outer loop
vertex 46.6 7.6 8.8
vertex 45.5 6.3 9.4
vertex 45.5 7.4 8.3
endloop
endfacet
facet normal 0.44 -0.63 -0.63
outer loop
vertex 46.6 7.6 8.8
vertex 46.6 6.8 9.6
vertex 45.5 6.3 9.4
endloop
endfacet
facet normal 0.44 0 -0.9
outer loop
vertex 46.6 8.8 8.8
vertex 45.5 7.4 8.3
vertex 45.5 9 8.3
endloop
endfacet
facet normal 0.44 0 -0.9
outer loop
vertex 46.6 8.8 8.8
vertex 46.6 7.6 8.8
vertex 45.5 7.4 8.3
endloop
endfacet
facet normal 0.44 0.63 -0.63
outer loop
vertex 46.6 9.6 9.6
vertex 45.5 9 8.3
vertex 45.5 10.1 9.4
endloop
endfacet
facet normal 0.44 0.63 -0.63
outer loop
vertex 46.6 9.6 9.6
vertex 46.6 8.8 8.8
vertex 45.5 9 8.3
endloop
endfacet
facet normal 0.44 0.9 0
outer loop
vertex 46.6 9.6 10.8
vertex 45.5 10.1 9.4
vertex 45.5 10.1 11
endloop
endfacet
facet normal 0.44 0.9 0
outer loop
vertex 46.6 9.6 10.8
vertex 46.6 9.6 9.6
vertex 45.5 10.1 9.4
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 46.6 9.6 10.8
vertex 46.6 7.6 11.6
vertex 46.6 9.6 9.6
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 46.6 9.6 9.6
vertex 46.6 7.6 11.6
vertex 46.6 8.8 8.8
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 46.6 8.8 11.6
vertex 46.6 7.6 11.6
vertex 46.6 9.6 10.8
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 46.6 8.8 8.8
vertex 46.6 6.8 10.8
vertex 46.6 7.6 8.8
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 46.6 7.6 8.8
vertex 46.6 6.8 10.8
vertex 46.6 6.8 9.6
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 46.6 7.6 11.6
vertex 46.6 6.8 10.8
vertex 46.6 8.8 8.8
endloop
endfacet
facet normal 0.41 0.65 0.65
outer loop
vertex 46.6 13.7 11.5
vertex 45.5 15 10.9
vertex 45.5 13.9 12
endloop
endfacet
facet normal 0.41 0.65 0.65
outer loop
vertex 46.6 13.7 11.5
vertex 46.6 14.5 10.7
vertex 45.5 15 10.9
endloop
endfacet
facet normal 0.41 0 0.91
outer loop
vertex 46.6 12.7 11.5
vertex 45.5 13.9 12
vertex 45.5 12.5 12
endloop
endfacet
facet normal 0.41 0 0.91
outer loop
vertex 46.6 12.7 11.5
vertex 46.6 13.7 11.5
vertex 45.5 13.9 12
endloop
endfacet
facet normal 0.41 -0.65 0.65
outer loop
vertex 46.6 11.9 10.7
vertex 45.5 12.5 12
vertex 45.5 11.4 10.9
endloop
endfacet
facet normal 0.41 -0.65 0.65
outer loop
vertex 46.6 11.9 10.7
vertex 46.6 12.7 11.5
vertex 45.5 12.5 12
endloop
endfacet
facet normal 0.41 -0.91 0
outer loop
vertex 46.6 11.9 9.7
vertex 45.5 11.4 10.9
vertex 45.5 11.4 9.5
endloop
endfacet
facet normal 0.41 -0.91 0
outer loop
vertex 46.6 11.9 9.7
vertex 46.6 11.9 10.7
vertex 45.5 11.4 10.9
endloop
endfacet
facet normal 0.41 -0.65 -0.65
outer loop
vertex 46.6 12.7 8.9
vertex 45.5 11.4 9.5
vertex 45.5 12.5 8.4
endloop
endfacet
facet normal 0.41 -0.65 -0.65
outer loop
vertex 46.6 12.7 8.9
vertex 46.6 11.9 9.7
vertex 45.5 11.4 9.5
endloop
endfacet
facet normal 0.41 0 -0.91
outer loop
vertex 46.6 13.7 8.9
vertex 45.5 12.5 8.4
vertex 45.5 13.9 8.4
endloop
endfacet
facet normal 0.41 0 -0.91
outer loop
vertex 46.6 13.7 8.9
vertex 46.6 12.7 8.9
vertex 45.5 12.5 8.4
endloop
endfacet
facet normal 0.41 0.65 -0.65
outer loop
vertex 46.6 14.5 9.7
vertex 45.5 13.9 8.4
vertex 45.5 15 9.5
endloop
endfacet
facet normal 0.41 0.65 -0.65
outer loop
vertex 46.6 14.5 9.7
vertex 46.6 13.7 8.9
vertex 45.5 13.9 8.4
endloop
endfacet
facet normal 0.41 0.91 0
outer loop
vertex 46.6 14.5 10.7
vertex 45.5 15 9.5
vertex 45.5 15 10.9
endloop
endfacet
facet normal 0.41 0.91 0
outer loop
vertex 46.6 14.5 10.7
vertex 46.6 14.5 9.7
vertex 45.5 15 9.5
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 46.6 14.5 10.7
vertex 46.6 12.7 11.5
vertex 46.6 14.5 9.7
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 46.6 14.5 9.7
vertex 46.6 12.7 11.5
vertex 46.6 13.7 8.9
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 46.6 13.7 11.5
vertex 46.6 12.7 11.5
vertex 46.6 14.5 10.7
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 46.6 13.7 8.9
vertex 46.6 11.9 10.7
vertex 46.6 12.7 8.9
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 46.6 12.7 8.9
vertex 46.6 11.9 10.7
vertex 46.6 11.9 9.7
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 46.6 12.7 11.5
vertex 46.6 11.9 10.7
vertex 46.6 13.7 8.9
endloop
endfacet
facet normal 0.6 0.57 0.57
outer loop
vertex 46.6 -6.3 6.5
vertex 45.5 -4.3 5.6
vertex 45.5 -6 7.3
endloop
endfacet
facet normal 0.6 0.57 0.57
outer loop
vertex 46.6 -6.3 6.5
vertex 46.6 -5.1 5.3
vertex 45.5 -4.3 5.6
endloop
endfacet
facet normal 0.6 0 0.8
outer loop
vertex 46.6 -8.1 6.5
vertex 45.5 -6 7.3
vertex 45.5 -8.4 7.3
endloop
endfacet
facet normal 0.6 0 0.8
outer loop
vertex 46.6 -8.1 6.5
vertex 46.6 -6.3 6.5
vertex 45.5 -6 7.3
endloop
endfacet
facet normal 0.6 -0.57 0.57
outer loop
vertex 46.6 -9.3 5.3
vertex 45.5 -8.4 7.3
vertex 45.5 -10.1 5.6
endloop
endfacet
facet normal 0.6 -0.57 0.57
outer loop
vertex 46.6 -9.3 5.3
vertex 46.6 -8.1 6.5
vertex 45.5 -8.4 7.3
endloop
endfacet
facet normal 0.6 -0.8 0
outer loop
vertex 46.6 -9.3 3.5
vertex 45.5 -10.1 5.6
vertex 45.5 -10.1 3.2
endloop
endfacet
facet normal 0.6 -0.8 0
outer loop
vertex 46.6 -9.3 3.5
vertex 46.6 -9.3 5.3
vertex 45.5 -10.1 5.6
endloop
endfacet
facet normal 0.6 -0.57 -0.57
outer loop
vertex 46.6 -8.1 2.3
vertex 45.5 -10.1 3.2
vertex 45.5 -8.4 1.5
endloop
endfacet
facet normal 0.6 -0.57 -0.57
outer loop
vertex 46.6 -8.1 2.3
vertex 46.6 -9.3 3.5
vertex 45.5 -10.1 3.2
endloop
endfacet
facet normal 0.6 0 -0.8
outer loop
vertex 46.6 -6.3 2.3
vertex 45.5 -8.4 1.5
vertex 45.5 -6 1.5
endloop
endfacet
facet normal 0.6 0 -0.8
outer loop
vertex 46.6 -6.3 2.3
vertex 46.6 -8.1 2.3
vertex 45.5 -8.4 1.5
endloop
endfacet
facet normal 0.6 0.57 -0.57
outer loop
vertex 46.6 -5.1 3.5
vertex 45.5 -6 1.5
vertex 45.5 -4.3 3.2
endloop
endfacet
facet normal 0.6 0.57 -0.57
outer loop
vertex 46.6 -5.1 3.5
vertex 46.6 -6.3 2.3
vertex 45.5 -6 1.5
endloop
endfacet
facet normal 0.6 0.8 0
outer loop
vertex 46.6 -5.1 5.3
vertex 45.5 -4.3 3.2
vertex 45.5 -4.3 5.6
endloop
endfacet
facet normal 0.6 0.8 0
outer loop
vertex 46.6 -5.1 5.3
vertex 46.6 -5.1 3.5
vertex 45.5 -4.3 3.2
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 46.6 -9.3 3.5
vertex 46.6 -5.1 5.3
vertex 46.6 -6.3 6.5
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 46.6 -9.3 3.5
vertex 46.6 -6.3 6.5
vertex 46.6 -8.1 6.5
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 46.6 -9.3 3.5
vertex 46.6 -8.1 6.5
vertex 46.6 -9.3 5.3
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 46.6 -8.1 2.3
vertex 46.6 -6.3 2.3
vertex 46.6 -5.1 3.5
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 46.6 -8.1 2.3
vertex 46.6 -5.1 3.5
vertex 46.6 -5.1 5.3
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 46.6 -8.1 2.3
vertex 46.6 -5.1 5.3
vertex 46.6 -9.3 3.5
endloop
endfacet
facet normal 0.56 0.58 0.58
outer loop
vertex 46.6 0.2 6.3
vertex 45.5 2.1 5.5
vertex 45.5 0.5 7.1
endloop
endfacet
facet normal 0.56 0.58 0.58
outer loop
vertex 46.6 0.2 6.3
vertex 46.6 1.3 5.2
vertex 45.5 2.1 5.5
endloop
endfacet
facet normal 0.56 0 0.83
outer loop
vertex 46.6 -1.4 6.3
vertex 45.5 0.5 7.1
vertex 45.5 -1.7 7.1
endloop
endfacet
facet normal 0.56 0 0.83
outer loop
vertex 46.6 -1.4 6.3
vertex 46.6 0.2 6.3
vertex 45.5 0.5 7.1
endloop
endfacet
facet normal 0.56 -0.58 0.58
outer loop
vertex 46.6 -2.5 5.2
vertex 45.5 -1.7 7.1
vertex 45.5 -3.3 5.5
endloop
endfacet
facet normal 0.56 -0.58 0.58
outer loop
vertex 46.6 -2.5 5.2
vertex 46.6 -1.4 6.3
vertex 45.5 -1.7 7.1
endloop
endfacet
facet normal 0.56 -0.83 0
outer loop
vertex 46.6 -2.5 3.6
vertex 45.5 -3.3 5.5
vertex 45.5 -3.3 3.3
endloop
endfacet
facet normal 0.56 -0.83 0
outer loop
vertex 46.6 -2.5 3.6
vertex 46.6 -2.5 5.2
vertex 45.5 -3.3 5.5
endloop
endfacet
facet normal 0.56 -0.58 -0.58
outer loop
vertex 46.6 -1.4 2.5
vertex 45.5 -3.3 3.3
vertex 45.5 -1.7 1.7
endloop
endfacet
facet normal 0.56 -0.58 -0.58
outer loop
vertex 46.6 -1.4 2.5
vertex 46.6 -2.5 3.6
vertex 45.5 -3.3 3.3
endloop
endfacet
facet normal 0.56 0 -0.83
outer loop
vertex 46.6 0.2 2.5
vertex 45.5 -1.7 1.7
vertex 45.5 0.5 1.7
endloop
endfacet
facet normal 0.56 0 -0.83
outer loop
vertex 46.6 0.2 2.5
vertex 46.6 -1.4 2.5
vertex 45.5 -1.7 1.7
endloop
endfacet
facet normal 0.56 0.58 -0.58
outer loop
vertex 46.6 1.3 3.6
vertex 45.5 0.5 1.7
vertex 45.5 2.1 3.3
endloop
endfacet
facet normal 0.56 0.58 -0.58
outer loop
vertex 46.6 1.3 3.6
vertex 46.6 0.2 2.5
vertex 45.5 0.5 1.7
endloop
endfacet
facet normal 0.56 0.83 0
outer loop
vertex 46.6 1.3 5.2
vertex 45.5 2.1 3.3
vertex 45.5 2.1 5.5
endloop
endfacet
facet normal 0.56 0.83 0
outer loop
vertex 46.6 1.3 5.2
vertex 46.6 1.3 3.6
vertex 45.5 2.1 3.3
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 46.6 1.3 3.6
vertex 46.6 -2.5 3.6
vertex 46.6 0.2 2.5
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 46.6 0.2 2.5
vertex 46.6 -2.5 3.6
vertex 46.6 -1.4 2.5
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 46.6 1.3 5.2
vertex 46.6 -2.5 5.2
vertex 46.6 1.3 3.6
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 46.6 -1.4 6.3
vertex 46.6 -2.5 5.2
vertex 46.6 0.2 6.3
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 46.6 0.2 6.3
vertex 46.6 -2.5 5.2
vertex 46.6 1.3 5.2
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 46.6 1.3 3.6
vertex 46.6 -2.5 5.2
vertex 46.6 -2.5 3.6
endloop
endfacet
facet normal 0.53 0.6 0.6
outer loop
vertex 46.6 6.2 6.2
vertex 45.5 7.9 5.4
vertex 45.5 6.5 6.8
endloop
endfacet
facet normal 0.53 0.6 0.6
outer loop
vertex 46.6 6.2 6.2
vertex 46.6 7.3 5.1
vertex 45.5 7.9 5.4
endloop
endfacet
facet normal 0.53 0 0.85
outer loop
vertex 46.6 4.8 6.2
vertex 45.5 6.5 6.8
vertex 45.5 4.5 6.8
endloop
endfacet
facet normal 0.53 0 0.85
outer loop
vertex 46.6 4.8 6.2
vertex 46.6 6.2 6.2
vertex 45.5 6.5 6.8
endloop
endfacet
facet normal 0.53 -0.6 0.6
outer loop
vertex 46.6 3.7 5.1
vertex 45.5 4.5 6.8
vertex 45.5 3.1 5.4
endloop
endfacet
facet normal 0.53 -0.6 0.6
outer loop
vertex 46.6 3.7 5.1
vertex 46.6 4.8 6.2
vertex 45.5 4.5 6.8
endloop
endfacet
facet normal 0.53 -0.85 0
outer loop
vertex 46.6 3.7 3.7
vertex 45.5 3.1 5.4
vertex 45.5 3.1 3.4
endloop
endfacet
facet normal 0.53 -0.85 0
outer loop
vertex 46.6 3.7 3.7
vertex 46.6 3.7 5.1
vertex 45.5 3.1 5.4
endloop
endfacet
facet normal 0.53 -0.6 -0.6
outer loop
vertex 46.6 4.8 2.6
vertex 45.5 3.1 3.4
vertex 45.5 4.5 2
endloop
endfacet
facet normal 0.53 -0.6 -0.6
outer loop
vertex 46.6 4.8 2.6
vertex 46.6 3.7 3.7
vertex 45.5 3.1 3.4
endloop
endfacet
facet normal 0.53 0 -0.85
outer loop
vertex 46.6 6.2 2.6
vertex 45.5 4.5 2
vertex 45.5 6.5 2
endloop
endfacet
facet normal 0.53 0 -0.85
outer loop
vertex 46.6 6.2 2.6
vertex 46.6 4.8 2.6
vertex 45.5 4.5 2
endloop
endfacet
facet normal 0.53 0.6 -0.6
outer loop
vertex 46.6 7.3 3.7
vertex 45.5 6.5 2
vertex 45.5 7.9 3.4
endloop
endfacet
facet normal 0.53 0.6 -0.6
outer loop
vertex 46.6 7.3 3.7
vertex 46.6 6.2 2.6
vertex 45.5 6.5 2
endloop
endfacet
facet normal 0.53 0.85 0
outer loop
vertex 46.6 7.3 5.1
vertex 45.5 7.9 3.4
vertex 45.5 7.9 5.4
endloop
endfacet
facet normal 0.53 0.85 0
outer loop
vertex 46.6 7.3 5.1
vertex 46.6 7.3 3.7
vertex 45.5 7.9 3.4
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 46.6 3.7 3.7
vertex 46.6 7.3 5.1
vertex 46.6 6.2 6.2
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 46.6 3.7 3.7
vertex 46.6 6.2 6.2
vertex 46.6 4.8 6.2
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 46.6 3.7 3.7
vertex 46.6 4.8 6.2
vertex 46.6 3.7 5.1
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 46.6 4.8 2.6
vertex 46.6 6.2 2.6
vertex 46.6 7.3 3.7
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 46.6 4.8 2.6
vertex 46.6 7.3 3.7
vertex 46.6 7.3 5.1
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 46.6 4.8 2.6
vertex 46.6 7.3 5.1
vertex 46.6 3.7 3.7
endloop
endfacet
facet normal 0.48 0.62 0.62
outer loop
vertex 46.6 11.6 5.9
vertex 45.5 13.1 5.3
vertex 45.5 11.9 6.5
endloop
endfacet
facet normal 0.48 0.62 0.62
outer loop
vertex 46.6 11.6 5.9
vertex 46.6 12.5 5
vertex 45.5 13.1 5.3
endloop
endfacet
facet normal 0.48 0 0.88
outer loop
vertex 46.6 10.4 5.9
vertex 45.5 11.9 6.5
vertex 45.5 10.1 6.5
endloop
endfacet
facet normal 0.48 0 0.88
outer loop
vertex 46.6 10.4 5.9
vertex 46.6 11.6 5.9
vertex 45.5 11.9 6.5
endloop
endfacet
facet normal 0.48 -0.62 0.62
outer loop
vertex 46.6 9.5 5
vertex 45.5 10.1 6.5
vertex 45.5 8.9 5.3
endloop
endfacet
facet normal 0.48 -0.62 0.62
outer loop
vertex 46.6 9.5 5
vertex 46.6 10.4 5.9
vertex 45.5 10.1 6.5
endloop
endfacet
facet normal 0.48 -0.88 0
outer loop
vertex 46.6 9.5 3.8
vertex 45.5 8.9 5.3
vertex 45.5 8.9 3.5
endloop
endfacet
facet normal 0.48 -0.88 0
outer loop
vertex 46.6 9.5 3.8
vertex 46.6 9.5 5
vertex 45.5 8.9 5.3
endloop
endfacet
facet normal 0.48 -0.62 -0.62
outer loop
vertex 46.6 10.4 2.9
vertex 45.5 8.9 3.5
vertex 45.5 10.1 2.3
endloop
endfacet
facet normal 0.48 -0.62 -0.62
outer loop
vertex 46.6 10.4 2.9
vertex 46.6 9.5 3.8
vertex 45.5 8.9 3.5
endloop
endfacet
facet normal 0.48 0 -0.88
outer loop
vertex 46.6 11.6 2.9
vertex 45.5 10.1 2.3
vertex 45.5 11.9 2.3
endloop
endfacet
facet normal 0.48 0 -0.88
outer loop
vertex 46.6 11.6 2.9
vertex 46.6 10.4 2.9
vertex 45.5 10.1 2.3
endloop
endfacet
facet normal 0.48 0.62 -0.62
outer loop
vertex 46.6 12.5 3.8
vertex 45.5 11.9 2.3
vertex 45.5 13.1 3.5
endloop
endfacet
facet normal 0.48 0.62 -0.62
outer loop
vertex 46.6 12.5 3.8
vertex 46.6 11.6 2.9
vertex 45.5 11.9 2.3
endloop
endfacet
facet normal 0.48 0.88 0
outer loop
vertex 46.6 12.5 5
vertex 45.5 13.1 3.5
vertex 45.5 13.1 5.3
endloop
endfacet
facet normal 0.48 0.88 0
outer loop
vertex 46.6 12.5 5
vertex 46.6 12.5 3.8
vertex 45.5 13.1 3.5
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 46.6 11.6 2.9
vertex 46.6 12.5 3.8
vertex 46.6 12.5 5
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 46.6 10.4 2.9
vertex 46.6 12.5 5
vertex 46.6 11.6 5.9
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 46.6 10.4 2.9
vertex 46.6 11.6 5.9
vertex 46.6 10.4 5.9
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 46.6 10.4 2.9
vertex 46.6 10.4 5.9
vertex 46.6 9.5 5
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 46.6 10.4 2.9
vertex 46.6 9.5 5
vertex 46.6 9.5 3.8
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 46.6 10.4 2.9
vertex 46.6 11.6 2.9
vertex 46.6 12.5 5
endloop
endfacet
facet normal 0.41 0.65 0.65
outer loop
vertex 46.6 16 5.7
vertex 45.5 17.3 5.1
vertex 45.5 16.2 6.2
endloop
endfacet
facet normal 0.41 0.65 0.65
outer loop
vertex 46.6 16 5.7
vertex 46.6 16.8 4.9
vertex 45.5 17.3 5.1
endloop
endfacet
facet normal 0.41 0 0.91
outer loop
vertex 46.6 15 5.7
vertex 45.5 16.2 6.2
vertex 45.5 14.8 6.2
endloop
endfacet
facet normal 0.41 0 0.91
outer loop
vertex 46.6 15 5.7
vertex 46.6 16 5.7
vertex 45.5 16.2 6.2
endloop
endfacet
facet normal 0.41 -0.65 0.65
outer loop
vertex 46.6 14.2 4.9
vertex 45.5 14.8 6.2
vertex 45.5 13.7 5.1
endloop
endfacet
facet normal 0.41 -0.65 0.65
outer loop
vertex 46.6 14.2 4.9
vertex 46.6 15 5.7
vertex 45.5 14.8 6.2
endloop
endfacet
facet normal 0.41 -0.91 0
outer loop
vertex 46.6 14.2 3.9
vertex 45.5 13.7 5.1
vertex 45.5 13.7 3.7
endloop
endfacet
facet normal 0.41 -0.91 0
outer loop
vertex 46.6 14.2 3.9
vertex 46.6 14.2 4.9
vertex 45.5 13.7 5.1
endloop
endfacet
facet normal 0.41 -0.65 -0.65
outer loop
vertex 46.6 15 3.1
vertex 45.5 13.7 3.7
vertex 45.5 14.8 2.6
endloop
endfacet
facet normal 0.41 -0.65 -0.65
outer loop
vertex 46.6 15 3.1
vertex 46.6 14.2 3.9
vertex 45.5 13.7 3.7
endloop
endfacet
facet normal 0.41 0 -0.91
outer loop
vertex 46.6 16 3.1
vertex 45.5 14.8 2.6
vertex 45.5 16.2 2.6
endloop
endfacet
facet normal 0.41 0 -0.91
outer loop
vertex 46.6 16 3.1
vertex 46.6 15 3.1
vertex 45.5 14.8 2.6
endloop
endfacet
facet normal 0.41 0.65 -0.65
outer loop
vertex 46.6 16.8 3.9
vertex 45.5 16.2 2.6
vertex 45.5 17.3 3.7
endloop
endfacet
facet normal 0.41 0.65 -0.65
outer loop
vertex 46.6 16.8 3.9
vertex 46.6 16 3.1
vertex 45.5 16.2 2.6
endloop
endfacet
facet normal 0.41 0.91 0
outer loop
vertex 46.6 16.8 4.9
vertex 45.5 17.3 3.7
vertex 45.5 17.3 5.1
endloop
endfacet
facet normal 0.41 0.91 0
outer loop
vertex 46.6 16.8 4.9
vertex 46.6 16.8 3.9
vertex 45.5 17.3 3.7
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 46.6 16.8 3.9
vertex 46.6 15 3.1
vertex 46.6 16 3.1
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 46.6 16.8 4.9
vertex 46.6 14.2 3.9
vertex 46.6 16.8 3.9
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 46.6 16.8 3.9
vertex 46.6 14.2 3.9
vertex 46.6 15 3.1
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 46.6 15 5.7
vertex 46.6 14.2 4.9
vertex 46.6 16 5.7
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 46.6 16 5.7
vertex 46.6 14.2 4.9
vertex 46.6 16.8 4.9
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 46.6 16.8 4.9
vertex 46.6 14.2 4.9
vertex 46.6 14.2 3.9
endloop
endfacet
facet normal 0.54 0.6 0.6
outer loop
vertex 46.6 -9.9 12
vertex 45.5 -8.1 11.2
vertex 45.5 -9.6 12.7
endloop
endfacet
facet normal 0.54 0.6 0.6
outer loop
vertex 46.6 -9.9 12
vertex 46.6 -8.8 10.9
vertex 45.5 -8.1 11.2
endloop
endfacet
facet normal 0.54 0 0.84
outer loop
vertex 46.6 -11.3 12
vertex 45.5 -9.6 12.7
vertex 45.5 -11.6 12.7
endloop
endfacet
facet normal 0.54 0 0.84
outer loop
vertex 46.6 -11.3 12
vertex 46.6 -9.9 12
vertex 45.5 -9.6 12.7
endloop
endfacet
facet normal 0.54 -0.6 0.6
outer loop
vertex 46.6 -12.4 10.9
vertex 45.5 -11.6 12.7
vertex 45.5 -13.1 11.2
endloop
endfacet
facet normal 0.54 -0.6 0.6
outer loop
vertex 46.6 -12.4 10.9
vertex 46.6 -11.3 12
vertex 45.5 -11.6 12.7
endloop
endfacet
facet normal 0.54 -0.84 0
outer loop
vertex 46.6 -12.4 9.5
vertex 45.5 -13.1 11.2
vertex 45.5 -13.1 9.2
endloop
endfacet
facet normal 0.54 -0.84 0
outer loop
vertex 46.6 -12.4 9.5
vertex 46.6 -12.4 10.9
vertex 45.5 -13.1 11.2
endloop
endfacet
facet normal 0.54 -0.6 -0.6
outer loop
vertex 46.6 -11.3 8.4
vertex 45.5 -13.1 9.2
vertex 45.5 -11.6 7.7
endloop
endfacet
facet normal 0.54 -0.6 -0.6
outer loop
vertex 46.6 -11.3 8.4
vertex 46.6 -12.4 9.5
vertex 45.5 -13.1 9.2
endloop
endfacet
facet normal 0.54 0 -0.84
outer loop
vertex 46.6 -9.9 8.4
vertex 45.5 -11.6 7.7
vertex 45.5 -9.6 7.7
endloop
endfacet
facet normal 0.54 0 -0.84
outer loop
vertex 46.6 -9.9 8.4
vertex 46.6 -11.3 8.4
vertex 45.5 -11.6 7.7
endloop
endfacet
facet normal 0.54 0.6 -0.6
outer loop
vertex 46.6 -8.8 9.5
vertex 45.5 -9.6 7.7
vertex 45.5 -8.1 9.2
endloop
endfacet
facet normal 0.54 0.6 -0.6
outer loop
vertex 46.6 -8.8 9.5
vertex 46.6 -9.9 8.4
vertex 45.5 -9.6 7.7
endloop
endfacet
facet normal 0.54 0.84 0
outer loop
vertex 46.6 -8.8 10.9
vertex 45.5 -8.1 9.2
vertex 45.5 -8.1 11.2
endloop
endfacet
facet normal 0.54 0.84 0
outer loop
vertex 46.6 -8.8 10.9
vertex 46.6 -8.8 9.5
vertex 45.5 -8.1 9.2
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 46.6 -11.3 8.4
vertex 46.6 -8.8 10.9
vertex 46.6 -9.9 12
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 46.6 -11.3 8.4
vertex 46.6 -9.9 12
vertex 46.6 -11.3 12
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 46.6 -11.3 8.4
vertex 46.6 -11.3 12
vertex 46.6 -12.4 10.9
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 46.6 -11.3 8.4
vertex 46.6 -12.4 10.9
vertex 46.6 -12.4 9.5
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 46.6 -11.3 8.4
vertex 46.6 -9.9 8.4
vertex 46.6 -8.8 9.5
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 46.6 -11.3 8.4
vertex 46.6 -8.8 9.5
vertex 46.6 -8.8 10.9
endloop
endfacet
facet normal 0.51 0.61 0.61
outer loop
vertex 46.6 -3.2 11.9
vertex 45.5 -1.6 11.2
vertex 45.5 -2.9 12.5
endloop
endfacet
facet normal 0.51 0.61 0.61
outer loop
vertex 46.6 -3.2 11.9
vertex 46.6 -2.2 10.9
vertex 45.5 -1.6 11.2
endloop
endfacet
facet normal 0.51 0 0.86
outer loop
vertex 46.6 -4.6 11.9
vertex 45.5 -2.9 12.5
vertex 45.5 -4.9 12.5
endloop
endfacet
facet normal 0.51 0 0.86
outer loop
vertex 46.6 -4.6 11.9
vertex 46.6 -3.2 11.9
vertex 45.5 -2.9 12.5
endloop
endfacet
facet normal 0.51 -0.61 0.61
outer loop
vertex 46.6 -5.6 10.9
vertex 45.5 -4.9 12.5
vertex 45.5 -6.2 11.2
endloop
endfacet
facet normal 0.51 -0.61 0.61
outer loop
vertex 46.6 -5.6 10.9
vertex 46.6 -4.6 11.9
vertex 45.5 -4.9 12.5
endloop
endfacet
facet normal 0.51 -0.86 0
outer loop
vertex 46.6 -5.6 9.5
vertex 45.5 -6.2 11.2
vertex 45.5 -6.2 9.2
endloop
endfacet
facet normal 0.51 -0.86 0
outer loop
vertex 46.6 -5.6 9.5
vertex 46.6 -5.6 10.9
vertex 45.5 -6.2 11.2
endloop
endfacet
facet normal 0.51 -0.61 -0.61
outer loop
vertex 46.6 -4.6 8.5
vertex 45.5 -6.2 9.2
vertex 45.5 -4.9 7.9
endloop
endfacet
facet normal 0.51 -0.61 -0.61
outer loop
vertex 46.6 -4.6 8.5
vertex 46.6 -5.6 9.5
vertex 45.5 -6.2 9.2
endloop
endfacet
facet normal 0.51 0 -0.86
outer loop
vertex 46.6 -3.2 8.5
vertex 45.5 -4.9 7.9
vertex 45.5 -2.9 7.9
endloop
endfacet
facet normal 0.51 0 -0.86
outer loop
vertex 46.6 -3.2 8.5
vertex 46.6 -4.6 8.5
vertex 45.5 -4.9 7.9
endloop
endfacet
facet normal 0.51 0.61 -0.61
outer loop
vertex 46.6 -2.2 9.5
vertex 45.5 -2.9 7.9
vertex 45.5 -1.6 9.2
endloop
endfacet
facet normal 0.51 0.61 -0.61
outer loop
vertex 46.6 -2.2 9.5
vertex 46.6 -3.2 8.5
vertex 45.5 -2.9 7.9
endloop
endfacet
facet normal 0.51 0.86 0
outer loop
vertex 46.6 -2.2 10.9
vertex 45.5 -1.6 9.2
vertex 45.5 -1.6 11.2
endloop
endfacet
facet normal 0.51 0.86 0
outer loop
vertex 46.6 -2.2 10.9
vertex 46.6 -2.2 9.5
vertex 45.5 -1.6 9.2
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 46.6 -4.6 8.5
vertex 46.6 -2.2 10.9
vertex 46.6 -3.2 11.9
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 46.6 -4.6 8.5
vertex 46.6 -3.2 11.9
vertex 46.6 -4.6 11.9
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 46.6 -4.6 8.5
vertex 46.6 -4.6 11.9
vertex 46.6 -5.6 10.9
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 46.6 -4.6 8.5
vertex 46.6 -5.6 10.9
vertex 46.6 -5.6 9.5
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 46.6 -4.6 8.5
vertex 46.6 -3.2 8.5
vertex 46.6 -2.2 9.5
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 46.6 -4.6 8.5
vertex 46.6 -2.2 9.5
vertex 46.6 -2.2 10.9
endloop
endfacet
facet normal 0.48 0.62 0.62
outer loop
vertex 46.6 3 11.7
vertex 45.5 4.5 11.1
vertex 45.5 3.3 12.3
endloop
endfacet
facet normal 0.48 0.62 0.62
outer loop
vertex 46.6 3 11.7
vertex 46.6 3.9 10.8
vertex 45.5 4.5 11.1
endloop
endfacet
facet normal 0.48 0 0.88
outer loop
vertex 46.6 1.8 11.7
vertex 45.5 3.3 12.3
vertex 45.5 1.5 12.3
endloop
endfacet
facet normal 0.48 0 0.88
outer loop
vertex 46.6 1.8 11.7
vertex 46.6 3 11.7
vertex 45.5 3.3 12.3
endloop
endfacet
facet normal 0.48 -0.62 0.62
outer loop
vertex 46.6 0.9 10.8
vertex 45.5 1.5 12.3
vertex 45.5 0.3 11.1
endloop
endfacet
facet normal 0.48 -0.62 0.62
outer loop
vertex 46.6 0.9 10.8
vertex 46.6 1.8 11.7
vertex 45.5 1.5 12.3
endloop
endfacet
facet normal 0.48 -0.88 0
outer loop
vertex 46.6 0.9 9.6
vertex 45.5 0.3 11.1
vertex 45.5 0.3 9.3
endloop
endfacet
facet normal 0.48 -0.88 0
outer loop
vertex 46.6 0.9 9.6
vertex 46.6 0.9 10.8
vertex 45.5 0.3 11.1
endloop
endfacet
facet normal 0.48 -0.62 -0.62
outer loop
vertex 46.6 1.8 8.7
vertex 45.5 0.3 9.3
vertex 45.5 1.5 8.1
endloop
endfacet
facet normal 0.48 -0.62 -0.62
outer loop
vertex 46.6 1.8 8.7
vertex 46.6 0.9 9.6
vertex 45.5 0.3 9.3
endloop
endfacet
facet normal 0.48 0 -0.88
outer loop
vertex 46.6 3 8.7
vertex 45.5 1.5 8.1
vertex 45.5 3.3 8.1
endloop
endfacet
facet normal 0.48 0 -0.88
outer loop
vertex 46.6 3 8.7
vertex 46.6 1.8 8.7
vertex 45.5 1.5 8.1
endloop
endfacet
facet normal 0.48 0.62 -0.62
outer loop
vertex 46.6 3.9 9.6
vertex 45.5 3.3 8.1
vertex 45.5 4.5 9.3
endloop
endfacet
facet normal 0.48 0.62 -0.62
outer loop
vertex 46.6 3.9 9.6
vertex 46.6 3 8.7
vertex 45.5 3.3 8.1
endloop
endfacet
facet normal 0.48 0.88 0
outer loop
vertex 46.6 3.9 10.8
vertex 45.5 4.5 9.3
vertex 45.5 4.5 11.1
endloop
endfacet
facet normal 0.48 0.88 0
outer loop
vertex 46.6 3.9 10.8
vertex 46.6 3.9 9.6
vertex 45.5 4.5 9.3
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 46.6 1.8 8.7
vertex 46.6 3.9 10.8
vertex 46.6 3 11.7
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 46.6 1.8 8.7
vertex 46.6 3 11.7
vertex 46.6 1.8 11.7
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 46.6 1.8 8.7
vertex 46.6 1.8 11.7
vertex 46.6 0.9 10.8
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 46.6 1.8 8.7
vertex 46.6 0.9 10.8
vertex 46.6 0.9 9.6
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 46.6 1.8 8.7
vertex 46.6 3 8.7
vertex 46.6 3.9 9.6
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 46.6 1.8 8.7
vertex 46.6 3.9 9.6
vertex 46.6 3.9 10.8
endloop
endfacet
endsolid octocore
```

</details>

[Files to print](https://github.com/7o-code/octocore)

## More functions

<table>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/7o-code/RADAR_System"><picture><source media="(prefers-reduced-motion: reduce)" srcset="assets/radar-still.svg"><source media="(prefers-color-scheme: dark)" srcset="assets/radar-dark.svg"><img src="assets/radar-light.svg" alt="A radar beam sweeps half a circle. Where something stands in the way, the lines behind it light up." width="100%"></picture></a>
<b>PING.</b> An ultrasonic sensor on a small motor looks around, and MATLAB draws what it hears, up to one metre away.<br><a href="https://github.com/7o-code/RADAR_System">Code</a> · <a href="https://www.youtube.com/watch?v=E1CmnRBuSlc">Video</a>
</td>
<td width="50%" valign="top">
<a href="https://github.com/7o-code/Fruit_Recognition_Project"><picture><source media="(prefers-reduced-motion: reduce)" srcset="assets/fruit-still.svg"><source media="(prefers-color-scheme: dark)" srcset="assets/fruit-dark.svg"><img src="assets/fruit-light.svg" alt="A viewfinder jumps between drawings of fruit and vegetables and names each one." width="100%"></picture></a>
<b>SEE.</b> We called it FakahanAI, after the fakahani, the greengrocer. A camera and a Raspberry Pi that know 36 kinds of fruit and vegetables.<br><a href="https://github.com/7o-code/Fruit_Recognition_Project">Model</a> · <a href="https://www.youtube.com/watch?v=Bkx38MPQJIg">Video</a>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/7o-code/JS-Stop-Watch"><picture><source media="(prefers-reduced-motion: reduce)" srcset="assets/watch-still.svg"><source media="(prefers-color-scheme: dark)" srcset="assets/watch-dark.svg"><img src="assets/watch-light.svg" alt="A running stopwatch that shows how long this page has been open." width="100%"></picture></a>
<b>CLK.</b> In August 2022 I taught myself enough JavaScript for a stopwatch. A day later I made a clock. The one above is timing you right now.<br><a href="https://github.com/7o-code/JS-Stop-Watch">Stopwatch</a> · <a href="https://github.com/7o-code/JS-Clock">Clock</a>
</td>
<td width="50%" valign="top">
<a href="https://github.com/7o-code/digital-logic-in-arabic"><picture><source media="(prefers-reduced-motion: reduce)" srcset="assets/logic-still.svg"><source media="(prefers-color-scheme: dark)" srcset="assets/logic-dark.svg"><img src="assets/logic-light.svg" alt="Two logic gates add one and one and show the answer in binary: 10." width="100%"></picture></a>
<b>TX.</b> Digital logic explained in Arabic, from counting in binary to building a multiplier. 16 videos, about 12,000 views.<br><a href="https://github.com/7o-code/digital-logic-in-arabic">All lessons</a> · <a href="https://www.youtube.com/@eng.7o">Channel</a>
</td>
</tr>
</table>

## Character set

<picture><source media="(max-width: 600px)" srcset="assets/nothing.svg"><source media="(prefers-reduced-motion: reduce)" srcset="assets/font-still.svg"><source media="(prefers-color-scheme: dark)" srcset="assets/font-dark.svg"><img src="assets/font-light.svg" alt="A table of every letter, digit and sign in the font. A frame picks seven letters out of the table, and they spell Mohamed."></picture><picture><source media="(min-width: 600.02px)" srcset="assets/nothing.svg"><source media="(prefers-reduced-motion: reduce)" srcset="assets/font-phone-still.svg"><source media="(prefers-color-scheme: dark)" srcset="assets/font-phone-dark.svg"><img src="assets/font-phone-light.svg" alt=""></picture>

This is my handwriting. I turned it into a font in 2024, and it wrote every note on this page. The dots are the characters I still owe it.

## Characteristics

| Parameter | Value | Conditions |
|---|:-:|---|
| Eye direction read correctly | 96.4&nbsp;% | 750 samples, three kinds of light |
| From camera to motors | 110&nbsp;ms | on average |
| Stops by itself after | 200&nbsp;ms | without a new command |
| Load in the motor tests | 90&nbsp;kg | 30 minutes without a break |
| Radar range | 1&nbsp;m | half a circle, one degree at a time |
| Fruit and vegetables known | 36 | from pictures 64 pixels wide |
| Toys printed | 0 | so far |

## Revision history

| Rev. | Year | Changes |
|:-:|:-:|---|
| 1.0 | 2026 | The wheelchair. Graduated. Started with FreeCAD and KiCad |
| 0.5 | 2025 | The fruit classifier. First drawings of OCTOCORE |
| 0.4 | 2024 | The radar. My handwriting became a font |
| 0.3 | 2023 | Thirteen digital-logic lessons in Arabic |
| 0.2 | 2022 | First code. First lesson |
| 0.1 | 2021 | Opened this account |

## Ordering information

| Order code | Where | You get |
|---|---|---|
| `7O-TUBE` | [YouTube](https://www.youtube.com/@eng.7o) | The lessons and project videos |
| `7O-IN` | [LinkedIn](https://www.linkedin.com/in/mohamed-osama-es7) | The engineer |
| `7O-TOY` | [OCTOCORE](https://github.com/7o-code/octocore) | Eight arms, print it yourself |

## Important notice

This part is not a software developer. It may contain passion, solder and mistakes. On YouTube it is sold as The مش مهندس, "the not-an-engineer".

Datasheet drawn with the help of Claude, an AI. The handwriting and the mistakes are my own.
