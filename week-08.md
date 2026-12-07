# Design Computation — Week 8 Final Project Notes

[All Weeks](README.md) · [Week 1](week-01.md) · [Week 2](week-02.md) · [Week 3](week-03.md) · [Week 4](week-04.md) · [Week 5](week-05.md) · [Week 6](week-06.md) · [Week 7](week-07.md) · **Week 8**

- **Project wrap-up recorded here:** December 5–6, 2026
- **Last class:** Thursday, December 3, 2026, in [Week 7](week-07.md)

These two entries cover the release and the final visual review after the presentation, ahead of [Reading, Review, and Recitation week, December 7–11](https://www.registrar.berkeley.edu/wp-content/uploads/UCB_AcademicCalendar_2026-27_a11y.pdf#page=1).

## Saturday, December 5 — Release and setup handoff

The presentation used **Meadow Summer**. Afterward, the team published the full Unity project and then made a smaller source release centered on the performance scene. The `v1.0.0` tag preserves the broader project, including the earlier scene experiments. `v1.1.0` keeps Meadow Summer as the single performance scene and uses the setup script to restore the elephant assets it needs from the class starter. The release notes record a fresh-clone Play Mode test with simulated three-person signals and a successful launch of the macOS app. The live tracking limitation from the presentation remains part of the team reflection. [Full project v1.0.0](https://github.com/unsure-team/Digiphant/releases/tag/v1.0.0) · [Meadow Summer v1.1.0](https://github.com/unsure-team/Digiphant/releases/tag/v1.1.0) · [Cleanup PR #50](https://github.com/unsure-team/Digiphant/pull/50)

I wanted a reader to be able to find the version we actually presented and still see the earlier visual experiments. The Meadow Summer release is the place to start playing. The archive below keeps the overhead and orbit studies available for comparing the camera and menu decisions. [Setup and controls](https://github.com/unsure-team/Digiphant/blob/main/DIGIPHANT_SETUP.md)

## Sunday, December 6 — Reviewing the final demo

The team added the demo folder to the README. The footage gave me a way to compare the timing and legibility of my Figma design with what players saw in Unity. At 0:47 the three confirmation segments fill. At 0:49 the camera moves through the canopy. By 0:52 the elephant is upright and the first objective is visible. [Demo at 0:47](https://drive.google.com/file/d/1urYa1zRX-lWOzc4KUDqx_fW31MWtQRTV/view?t=47) · [Demo folder update #51](https://github.com/unsure-team/Digiphant/pull/51)

### Visual design archive

My part of the final project was the opening's visual design. I changed the composition from an overhead view with labels attached to world objects to a side view with the elephant visible behind a fixed row. I kept **New Game** at the center and used a darker frame edge so the title and control hint could stay readable as the background changed. The row also gave each lean direction a clear destination. [Original overhead layout and storyboard](week-07.md#from-an-overhead-menu-to-a-side-view-title-screen)

#### From Figma to Unity

| **Figma · M2 design** | **Unity · Meadow Summer at 0:47** |
| --- | --- |
| <a href="images/digiphant/v2-m2-side-menu.jpg"><img src="images/digiphant/v2-m2-side-menu.jpg" width="300" alt="Figma M2 side-view title screen with New Game selected"></a> | <a href="images/digiphant/meadow-summer-unity-confirm.jpg"><img src="images/digiphant/meadow-summer-unity-confirm.jpg" width="300" alt="Unity Game view from the team demo with segmented confirmation beneath New Game"></a> |

The Unity version kept the large title, side view, and fixed menu row from M2. The team split my single hold bar into three segments for the performance, so each person could see their part of the confirmation filling. A tree crosses the elephant in the runtime shot, but the title and selection stay in the same place. The frame on the right is cropped to the Unity Game view from the team video. [Figma M2 frame](https://www.figma.com/design/eu1kmckyD5aVHB7OHXiCVv/Elephant?node-id=8-116) · [Hui's Unity connector screenshot](https://github.com/HuiLiu1209/desinv202-tdf-2026/blob/main/Computational_Design/Week_15/Dec_3/Src/dec3-figma-menu-connector.png) · [Team demo at 0:47](https://drive.google.com/file/d/1urYa1zRX-lWOzc4KUDqx_fW31MWtQRTV/view?t=47)

#### Orbit and typography studies

| **Alternate M2 frame** | **O2 · Side angle** | **O3 · Front angle** |
| --- | --- | --- |
| <a href="images/digiphant/v2-m2-alternate.jpg"><img src="images/digiphant/v2-m2-alternate.jpg" width="190" alt="Alternate M2 title frame from the Figma canvas"></a> | <a href="images/digiphant/v2-o2-orbit.jpg"><img src="images/digiphant/v2-o2-orbit.jpg" width="190" alt="The sleeping elephant from a second angle with the menu fixed in place"></a> | <a href="images/digiphant/v2-o3-orbit.jpg"><img src="images/digiphant/v2-o3-orbit.jpg" width="190" alt="The front orbit angle with a rock and vegetation partly obscuring the elephant"></a> |
| **C · Confirming** | **K1 · Camera in motion** | **K2 · Handoff to gameplay** |
| <a href="images/digiphant/v2-c-confirm.jpg"><img src="images/digiphant/v2-c-confirm.jpg" width="190" alt="Side-view menu showing the New Game hold state"></a> | <a href="images/digiphant/v2-k1-crane.jpg"><img src="images/digiphant/v2-k1-crane.jpg" width="190" alt="Storyboard camera behind the elephant at 4.5 seconds"></a> | <a href="images/digiphant/v2-k2-handoff.jpg"><img src="images/digiphant/v2-k2-handoff.jpg" width="190" alt="Storyboard gameplay camera behind the standing elephant at 6 seconds"></a> |

*M2, O2, and O3 preview the orbit using three angle samples. K1 and K2 reuse frames captured from the original overhead Unity sequence to show the intended timing and handoff.* [Full orbit storyboard](https://www.figma.com/design/eu1kmckyD5aVHB7OHXiCVv/Elephant?node-id=7-101)

<a href="images/digiphant/v2-menu-states.png"><img src="images/digiphant/v2-menu-states.png" width="540" alt="V2 menu component showing normal, selected, and confirming states"></a>

*The second component pass uses a thin outline for selection, then adds a lime outline and progress bar for confirmation. The team's Unity menu splits that bar when multiple players are present.*

<a href="images/digiphant/v2-title-studies.png"><img src="images/digiphant/v2-title-studies.png" width="600" alt="Digiphant wordmark study comparing five cartoon-style typefaces"></a>

*Title experiments with Luckiest Guy, Titan One, Lilita One, Chewy, and Bubblegum Sans. The Unity integration uses Society for the title and Lilita One for supporting text.* [Unity import PR #32](https://github.com/unsure-team/Digiphant/pull/32)

### How three hands start the game

The [Week 7 system map](week-07.md#system-map) shows how the tracking signals reach the game. This second diagram follows one menu action in camera mode after the three performers have calibrated their neutral poses. P2's lean changes the selected option and clears its progress. Each performer can raise either hand. Unity fills and drains the three bars separately and uses the lowest progress to decide whether to start. One missing or lowered hand can keep New Game from confirming even if the other two bars are full.

```mermaid
flowchart TD
    menu(["Menu · elephant asleep"]) --> sample["Read calibrated gestures"]
    sample -->|"P2 changes selection"| choose["Move highlight and clear progress"]
    choose --> tracked
    sample -->|"Same selection"| tracked{"Is this performer tracked?"}
    tracked -->|"No"| missing["Show red segment and drain"]
    tracked -->|"Yes"| hand{"Either hand raised?"}
    hand -->|"No"| drain["Drain that segment"]
    hand -->|"Yes"| fill["Fill segment in 1.2 seconds"]
    missing --> full
    drain --> full
    fill --> full{"Are all three segments full?"}
    full -->|"No · keep waiting"| sample
    full -->|"Yes · New Game"| wake["Fade menu, wake elephant, swing camera"]
    wake --> ready{"Elephant standing and transition finished?"}
    ready -->|"No"| wait["Keep gameplay input locked"]
    wait --> ready
    ready -->|"Yes"| game(["Unlock gameplay input"])
    classDef feedback fill:#f7dedc,stroke:#a74d49,color:#301e1c
    classDef success fill:#dcebd6,stroke:#547756,color:#202c20
    class missing feedback
    class fill,wake,game success
```

In the build, a segment takes about 1.2 seconds to fill from empty. The start of the camera swing and the wake animation overlap, and gameplay stays locked until the elephant is standing, the camera swing has finished, and the menu has faded. I could use the 0:47 and 0:49 video frames to explain the two moments separately: first the UI shows that the team is ready, then the game changes state. [Unity confirmation and handoff code](https://github.com/unsure-team/Digiphant/blob/9ad442bd1a3982b7dcff6e648c188d7e88326711/Assets/UI/MainMenu/ElephantWakeMenu.cs#L242-L425) · [Camera handoff at 0:49](https://drive.google.com/file/d/1urYa1zRX-lWOzc4KUDqx_fW31MWtQRTV/view?t=49)

### Reflection

The most useful visual change was keeping the selection in the same place while the scene moved behind it. Once I rendered the side angles in the actual meadow, I could see that the orbit and menu had different constraints. The camera had to avoid real objects in the scene, while the title, the selected option, and the hold progress needed to stay readable at a distance. I would test a raised camera path and the existing occlusion fade around the spawn point before committing to a full orbit.

The presentation also changed what I would test first. I would start with three real people at the intended camera distance and check whether each person can tell when they are visible, calibrated, and ready. Then I would ask one person to step out and back in during confirmation to see whether the visual feedback makes recovery clear. That would test whether an audience can get to the opening moment I designed, as well as how the opening looks once they get there.
