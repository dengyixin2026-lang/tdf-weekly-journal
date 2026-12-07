# Design Computation — Week 7 Weekly Journal

[All Weeks](README.md) · [Week 1](week-01.md) · [Week 2](week-02.md) · [Week 3](week-03.md) · [Week 4](week-04.md) · [Week 5](week-05.md) · [Week 6](week-06.md) · **Week 7** · [Week 8](week-08.md)

- **Class dates:** Tuesday, December 1 and Thursday, December 3, 2026
- **Last class:** Thursday, December 3, 2026
- **Focus:** Digital twins and the Digiphant final project

*The digital-twin deck groups the lecture examples and final-project preparation without printing a date for each part. The two dated sections organize this week's notes.*

## Tuesday, December 1 — Digital Twin Concepts and Workflows

### Class notes

A digital twin connects a virtual representation to a physical counterpart through data updates. The slides traced five layers from collection and virtual modeling through live data integration, simulation, and decisions. Examples from conservation, planning, and transportation showed how the workflow changes with the decision the twin is meant to support.

The elephant example gave a more concrete workflow. A camera captures movement, computer vision estimates the pose, and a translation layer maps the resulting joint coordinates or states to a rig in Unity. The simulation can then change conditions such as the terrain or obstacles and show how the model behaves. The translation step is where tracked motion becomes a control that makes sense for a different body.

*Course source: DesComp 10, PDF pp. 3–18 and 25–29.*

## Thursday, December 3 — Last Class and Digiphant Final Project Notes

### Course context

The deck closes with Digiphant final-project triage and presentation preparation. The classroom example gives a structure for documenting the project from camera input through pose estimation, signal mapping, and movement in Unity. A recorded demo can show the movement the user makes, the response in the scene, and any gap between what was intended and what happened.

*Course source: DesComp 10, PDF pp. 29–31.*

## My project notes

### Tuesday, December 1 — The standalone build and the three-person menu

Once the team made a standalone macOS build of Meadow Summer, the game could start without Unity Hub. The build bundled the camera helper and tracking models. The team verified that the app launched and that the helper could run its help command. Live tracking on a clean machine was still an open check in the PR. That distinction mattered for presentation prep: a successful launch gets everyone to the title screen, and the group still has to get through calibration and confirmation. [Standalone build PR #47](https://github.com/unsure-team/Digiphant/pull/47)

The three-person menu changed how I thought about the progress bar I had drawn in Figma. The original bar told one person how long to hold. The team version showed whose gesture was registering and whose body the camera had lost. In the team's simulated test, the menu stayed open when the third player was missing and confirmed when all three hands were held. I wanted someone looking at the game screen to be able to tell whether to keep holding their hand up or move back into view. [Three-person menu and tests in PR #45](https://github.com/unsure-team/Digiphant/pull/45)

### My role in Digiphant

I worked on Digiphant with Zai Chen and Hui Liu on Team Unsure. My main contribution was the opening's visual design: how we frame the sleeping elephant, where the menu sits, how the interface shows selection and confirmation, and how the camera moves into gameplay. I built the visual sequence around one moment I wanted the audience to understand immediately. When the players raise their hands together, the elephant wakes up.

### From an overhead menu to a side-view title screen

In the prototype leading up to the presentation, I started with an overhead view of the elephant asleep in the meadow. I anchored **Resume** to a boulder, **New Game** to the elephant, and **Exit** to a log. Leaning moved the highlight and shifted the camera slightly, so the nearby canopy moved faster across the screen than the ground. I made three menu states in Figma: normal, selected, and confirming. The hold bar gave the player time to see which option would be activated. Resume was a placeholder in my first prototype.

<a href="images/digiphant/v1-menu.jpg"><img src="images/digiphant/v1-menu.jpg" width="600" alt="Overhead Digiphant menu with three labels tied to meadow objects"></a>

*The 1920 × 1080 Figma layout uses an actual Unity render of the meadow. The pink outline marks the layout safe area.* [Figma layout](https://www.figma.com/design/eu1kmckyD5aVHB7OHXiCVv/Elephant?node-id=1-3)

<a href="images/digiphant/v1-menu-states.png"><img src="images/digiphant/v1-menu-states.png" width="540" alt="Normal, selected, and confirming versions of the first menu component"></a>

I used Claude Code to build a small Unity prototype of the six-second move before integrating it with the meadow. In the prototype, the elephant starts rising around 2.7 seconds, stands around 5.6 seconds, and the gameplay camera takes over at 6 seconds. We checked selection, parallax, and hold confirmation with keyboard input and simulated pose packets. An additive intro scene let me review the opening on the actual terrain with the existing elephant and camera. I used clean Unity renders without the menu labels as Figma storyboard backgrounds, which kept our framing and animation timing visible during design review.

| **S0 · Idle framing** | **S0b · Hold to confirm** | **S1 · Camera starts descending** |
| --- | --- | --- |
| <a href="images/digiphant/v1-s0-idle.jpg"><img src="images/digiphant/v1-s0-idle.jpg" width="190" alt="Overhead meadow and sleeping elephant in the first storyboard frame"></a> | <a href="images/digiphant/v1-s0b-confirm.jpg"><img src="images/digiphant/v1-s0b-confirm.jpg" width="190" alt="New Game confirmation with the overhead menu still visible"></a> | <a href="images/digiphant/v1-s1-crane.jpg"><img src="images/digiphant/v1-s1-crane.jpg" width="190" alt="At 1.5 seconds the camera descends and the menu is gone"></a> |
| **S2 · Wake begins** | **S3 · Elephant rises** | **S4 · Gameplay camera takes over** |
| <a href="images/digiphant/v1-s2-wake.jpg"><img src="images/digiphant/v1-s2-wake.jpg" width="190" alt="At 2.7 seconds the camera is lower as the elephant starts to wake"></a> | <a href="images/digiphant/v1-s3-rise.jpg"><img src="images/digiphant/v1-s3-rise.jpg" width="190" alt="At 4.5 seconds the camera is near the ground and the elephant is getting up"></a> | <a href="images/digiphant/v1-s4-handoff.jpg"><img src="images/digiphant/v1-s4-handoff.jpg" width="190" alt="At 6 seconds the camera settles behind the standing elephant"></a> |

[Figma storyboard](https://www.figma.com/design/eu1kmckyD5aVHB7OHXiCVv/Elephant?node-id=3-34)

The next Figma pass moved the camera down to the elephant's side. In O2, a bush fills the right side of the frame. In O3, a tree trunk and rock interrupt the view of the elephant. Several test angles placed the camera inside scenery. The first layout's labels would move with their anchors, making their positions harder to predict as the anchors moved out of view. I kept the options in a fixed row and centered it on **New Game** so left, neutral, and right still made sense as ways to navigate. A dark vignette kept the title and options legible as the background changed. [O2 in Figma](https://www.figma.com/design/eu1kmckyD5aVHB7OHXiCVv/Elephant?node-id=8-138) · [O3 in Figma](https://www.figma.com/design/eu1kmckyD5aVHB7OHXiCVv/Elephant?node-id=8-160)

The side framing made it into Unity, and the full orbit remained a Figma study. Hui imported the M2 frame with Unity's Figma connector and corrected the title letter spacing and button gaps against my design. The Unity menu used Society for the title and Lilita One for the other text. It kept the elephant's wake-up and camera swing, and Resume triggered the same wake-up as New Game because the project had no save system. [Menu integration PR #32](https://github.com/unsure-team/Digiphant/pull/32) · [Figma and Unity comparison](week-08.md#from-figma-to-unity)

### What changed in the team build

| Stage | Change |
| --- | --- |
| Meadow foundation | The team brought in a stylized meadow and textured elephant, then wired body input to the elephant in `L_Digiphant`. The solo lean fix made the menu and steering use the same left/right direction. [#27](https://github.com/unsure-team/Digiphant/pull/27) · [#30](https://github.com/unsure-team/Digiphant/pull/30) · [#34](https://github.com/unsure-team/Digiphant/pull/34) |
| Meadow Summer | The team narrowed the playable area and added three goals: eat mushrooms, drink at the pond, and reach the old statue. The target marker and minimap helped players find their next objective. Camera occlusion fading kept the elephant visible, while sliding and stuck recovery helped it move past trees and rocks. [#28](https://github.com/unsure-team/Digiphant/pull/28) · [#38](https://github.com/unsure-team/Digiphant/pull/38) · [#39](https://github.com/unsure-team/Digiphant/pull/39) |
| Savannah and facial input | The team adapted the instructor's Savannah course as a second playable scene and added mouth-open trumpeting with MediaPipe Face Landmarker. [#42](https://github.com/unsure-team/Digiphant/pull/42) · [#43](https://github.com/unsure-team/Digiphant/pull/43) |
| Three-person setup | We used one camera and divided movement, steering, and contextual actions among three performers. The confirmation bar gained one segment per player and marked a missing performer in red. The team also added a lighter laptop graphics setting and packaged a standalone macOS build with the tracking helper. [#45](https://github.com/unsure-team/Digiphant/pull/45) · [#47](https://github.com/unsure-team/Digiphant/pull/47) |

### December 3 — Final presentation

We presented **Meadow Summer** as a three-person performance. At the title screen, one player steers the selection by leaning, and each player raises a hand to fill their own confirmation segment. When all three segments fill, the elephant gets up and the camera swings into the follow view. In the meadow, one player controls forward and backward movement, another steers, and the third performs actions at the targets. Any of us can open our mouth to make the elephant trumpet.

- At **0:47**, all three performers raise a hand and the confirmation segments fill beneath **New Game**. [Watch the confirmation](https://drive.google.com/file/d/1urYa1zRX-lWOzc4KUDqx_fW31MWtQRTV/view?t=47)
- At **0:49–0:52**, the title fades and the camera swings through the foliage as the elephant gets up. By 0:52, the follow view and first gameplay objective are visible. [Watch the camera handoff](https://drive.google.com/file/d/1urYa1zRX-lWOzc4KUDqx_fW31MWtQRTV/view?t=49)

We could control the elephant together in rehearsal. In the live demo, the tracker repeatedly lost one person's body landmarks and we had to reposition until it could see all three of us. Assigning left, center, and right places in the camera view helped organize the group, but we still lost tracking. Clothing and the background were possible factors. We did not isolate a cause. The red confirmation segment showed which input was missing, and it would have been useful to have the same feedback before the first gesture. [Team reflection](https://github.com/unsure-team/Digiphant#remaining-limitation) · [Hui's Week 15 notes](https://github.com/HuiLiu1209/desinv202-tdf-2026#week-15) · [Team demo videos](https://drive.google.com/drive/folders/1qAcGVPCauhHg67ZFzneLxmXj0plssQsz?usp=drive_link)

### System map

The map follows the camera signal into the Unity menu and then into gameplay. **H** marks a human action, **P** a model estimate, and **D** a rule or state in the software.

```mermaid
flowchart TD
    people["H · Three performers"] --> camera["D · Shared camera frame"]
    camera --> pose["P · MediaPipe Pose Landmarker"]
    camera --> face["P · MediaPipe Face Landmarker"]
    pose -->|"Local UDP"| neutral["D · Unity neutral calibration"]
    face -->|"Local UDP"| jaw["D · Mouth-open threshold"]
    neutral --> menu["D · Title menu"]
    menu -->|"Reads P2 lean"| select["D · Highlight the option"]
    select --> confirm["D · Each player fills one segment"]
    neutral -.->|"Presence and hand height"| confirm
    confirm -->|"All segments full"| choice{"D · Confirmed option"}
    choice -->|"New Game or Resume"| wake["D · Wake animation and camera swing"]
    choice -->|"Exit"| quit["D · Close game"]
    confirm -.->|"Missing player"| retry["D · Red segment and wait"]
    retry -.->|"Visible feedback"| people
    wake --> play["D · Meadow Summer gameplay"]
    neutral -->|"Calibrated gesture values"| play
    play --> walk["D · P1 hands drive locomotion"]
    play --> steer["D · P2 lean steers"]
    play --> action["D · P3 eats or drinks at targets"]
    play --> view["D · Follow camera and goal HUD"]
    jaw -->|"Any performer"| trumpet["D · Elephant trumpets in play"]
    classDef human fill:#f8e7bc,stroke:#a6751b,color:#262015
    classDef model fill:#e8dcf8,stroke:#76549c,color:#251c2d
    classDef visual fill:#dcebd6,stroke:#547756,color:#202c20
    class people human
    class pose,face model
    class menu,select,confirm,retry,wake,view visual
```

[Final setup and controls](https://github.com/unsure-team/Digiphant/blob/main/DIGIPHANT_SETUP.md) · [Three-person control PR #45](https://github.com/unsure-team/Digiphant/pull/45) · [Detailed confirmation flow in Week 8](week-08.md#how-three-hands-start-the-game)
