# Design Computation — Week 6 Weekly Journal

[All Weeks](README.md) · [Week 1](week-01.md) · [Week 2](week-02.md) · [Week 3](week-03.md) · [Week 4](week-04.md) · [Week 5](week-05.md) · **Week 6** · [Week 7](week-07.md) · [Week 8](week-08.md)

- **Class date:** Tuesday, November 24, 2026
- **Campus holiday:** Thursday, November 26, 2026
- **Focus:** MediaPipe signals and Digiphant setup

## Tuesday, November 24 — MediaPipe and Unity Interaction Signals

### Class notes

The MediaPipe tutorial examined how camera measurements become controls. A continuous value such as the angle of a person's torso can steer a variable in Unity. A threshold can turn a measurement into an on/off event, while a recognized gesture can become a named command. The examples showed how smoothing and a short period of stability can reduce flicker before a state change. In the Digiphant example, body pose, hand movement, head rotation, gestures, and object presence could drive different parts of the elephant interaction.

### Workshop and homework

The in-class exercise called for teams of three to create a named Universal 3D project in Unity Hub and have their coding agent inspect the project folder in VS Code before editing. The homework slide asks teams to read and clone the [starter repository](https://github.com/kommanderpi/studentstarter) and follow its setup instructions.

*Course source: DesComp 9, PDF pp. 2–7, 8–23, and 26.*

## Thursday, November 26 — Thanksgiving Break

November 26 was a [UC Berkeley academic holiday](https://www.registrar.berkeley.edu/wp-content/uploads/UCB_AcademicCalendar_2026-27_a11y.pdf#page=1).

## My project notes

### Monday, November 23 — Testing the opening with a gray-box scene

I worked with Zai Chen and Hui Liu on Team Unsure. My part was the opening. I wanted the first gesture to wake the elephant, with the camera moving into the player's view while it got to its feet. I used a gray-box Unity scene to check that timing and see whether the first menu could work with body input. A lean changed the highlighted option, while a held hand raise filled the confirmation bar. We tested the first prototype with keyboard input and simulated pose packets. Those tests showed the state change and camera movement, while live group tracking still needed a separate test. [Team Unity project](https://github.com/unsure-team/Digiphant)

| **Overhead menu** | **Follow view at 6 seconds** |
| --- | --- |
| <a href="images/digiphant/graybox-menu.jpg"><img src="images/digiphant/graybox-menu.jpg" width="290" alt="Gray-box Unity scene with a sleeping elephant and three overhead menu options"></a> | <a href="images/digiphant/graybox-handoff.jpg"><img src="images/digiphant/graybox-handoff.jpg" width="290" alt="Gray-box Unity follow camera behind the standing elephant at six seconds"></a> |

An editor-mode preview showed the legs in the wrong position. Checking the complete sequence in Play Mode let me judge whether the elephant was standing at the camera handoff. After the gray-box run, I moved the same idea into a separate intro scene that loaded the team's meadow. I used screenshots from Unity to draw the storyboard in Figma, so the backgrounds showed where the rocks, trees, and elephant actually were. [Overhead storyboard](https://www.figma.com/design/eu1kmckyD5aVHB7OHXiCVv/Elephant?node-id=3-34)

### Tuesday, November 24 — What the Meadow Summer merge changed

Meadow Summer gave the elephant a marked route with three goals: eat mushrooms, drink at the pond, and reach the old statue. The team added a minimap and a screen-edge pointer for targets outside the camera view. The route gave me a clearer endpoint for the opening. After the menu faded, the camera needed to show where players could go next as well as keeping the elephant in view. [Meadow Summer PR #38](https://github.com/unsure-team/Digiphant/pull/38) · [Merge to main #39](https://github.com/unsure-team/Digiphant/pull/39)

The team also checked the obstacle and camera behavior in the actual meadow. Trees could block the elephant, and collision recovery could briefly change the heading as the elephant found a way around. Looking back at my orbit study, I ran into a similar visibility problem when the camera moved around the scene. I kept the menu in a fixed row so players would still know where to look while the background view changed. [Menu design and presentation in Week 7](week-07.md#my-project-notes)
