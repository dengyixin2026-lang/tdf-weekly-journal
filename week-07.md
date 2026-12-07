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

- **December 1 development:** Add my role, the part of the prototype I worked on, and the project files or screenshots that show it. The [Week 6 entry](week-06.md#my-project-notes) holds the initial setup.
- **December 3 final presentation:** Add the demo or video link and walk through one interaction from the tracked movement to the elephant's response in Unity.
- **Evaluation:** Add what actually happened in testing or during the presentation and what I would change.
