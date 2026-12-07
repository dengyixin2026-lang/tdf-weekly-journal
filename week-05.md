# Design Computation — Week 5 Weekly Journal

[All Weeks](README.md) · [Week 1](week-01.md) · [Week 2](week-02.md) · [Week 3](week-03.md) · [Week 4](week-04.md) · **Week 5** · [Week 6](week-06.md) · [Week 7](week-07.md) · [Week 8](week-08.md)

- **Class dates:** Tuesday, November 17 and Thursday, November 19, 2026
- **Focus:** AI coding workspace setup, computer vision, Teachable Machine, and virtual environments

## Tuesday, November 17 — Object Detection and Pose Estimation

### Class notes

The class compared two ways of describing what is in an image. An object detector predicts a class, a bounding box, and a confidence score for each candidate object. Confidence filtering removes weak candidates, and non-maximum suppression reduces duplicate boxes for the same object. Pose estimation predicts named landmarks such as shoulders, hips, and wrists, then connects them into a skeleton. Those outputs also change what a dataset needs to record: object-detection examples can use class labels and boxes, while pose-estimation examples can include joint coordinates and visibility.

### AI Coding Workspace Setup

The November 17 journal prompt asks which agents were set up, where they apply, what permissions they have, and why each role was chosen.

The [course workspace tutorial](https://github.com/kommanderpi/OYE) sets up one `Projects` folder in the home directory with three project folders: `TM_PE` for pose classification, `TM_OD` for the object-vision project, and `Digital Twin` for the Unity work. Open `Projects` in VS Code and save it as a `.code-workspace` file so the same workspace can be reopened.

The Codex option uses `Projects/AGENTS.md` to describe how Explorer, Builder, Reviewer, and Documenter work together. The Codex `config.toml` and role-specific `.toml` files define the agents and their settings. The roles cover exploration, implementation, checking, and documentation.

![VS Code Projects workspace showing TM_PE, TM_OD, Digital Twin, AGENTS.md, and four Codex role files](images/ai-coding-workspace-vscode.jpg)

*Follow-up evidence, December 6, 2026. The VS Code screenshot shows the saved workspace, the three project folders, and the Explorer, Builder, Reviewer, and Documenter configurations. The roles are scoped to this workspace. The configuration files passed format checks, and running the four-role workflow remains a separate test.*

*Course source: DesComp 6, PDF pp. 36–37 and the linked OYE tutorial. DesComp 7, PDF pp. 3–4, gives the journal prompt.*

### Assignment brief — Teachable Machine

The workshop introduced one object classifier and one pose classifier in [Google Teachable Machine](https://teachablemachine.withgoogle.com/). For each model, the slide asks for a share link and a Drive folder with the trained model, training data, and a data key such as JSON, YAML, or TOML. The journal should explain how the data was selected and stored, what problems appeared, and what changed after review. An app using the trained models is optional extra credit.

*Course source: DesComp 7, PDF pp. 2–4, 7–19, 21–33, and 48–50.*

## Thursday, November 19 — Teachable Machine Review and Unity Setup

### Class notes

The review focused on which sampling and labeling choices helped the models, what was recorded in the data key, and what had to change after reviewing the dataset. The class then compared a software environment, such as a Python environment with isolated dependencies, with a simulated environment in which cameras, objects, lighting, and physics can interact. An interface between the two can pass predictions to the simulation and return its state.

The workshop covered installing Unity through Unity Hub, choosing a project name and location before creation, and introducing the [course starter repository](https://github.com/kommanderpi/studentstarter).

*Course source: DesComp 8, PDF pp. 2–6, 10, and 16–21.*

## My project notes

### November 17 — Object Classifier Record

[Open the object model](https://teachablemachine.withgoogle.com/models/HhRLUas6z/) · [Download Object.zip](projects/teachable-machine/object/Object.zip?raw=true) · [Object data key](projects/teachable-machine/object/data_key.json)

I used objects I already had around me to collect examples for three classes in Teachable Machine. My classes were a pen, a phone, and sticky notes. The live preview shows the last two under their original labels, `Class 2` and `Class 3`.

I tried each object in front of the webcam. In the frames below, the preview showed **Pen 99%**, **Class 2 (phone) 100%**, and **Class 3 (sticky notes) 100%**. I kept screenshots of the live tests. I do not have screenshots from the training stage.

<p>
  <img src="images/teachable-machine-object-pen.png" width="30%" alt="Pen webcam test showing Pen at 99 percent confidence">
  <img src="images/teachable-machine-object-phone.png" width="30%" alt="Phone webcam test showing Class 2 at 100 percent confidence">
  <img src="images/teachable-machine-object-sticky-notes.png" width="30%" alt="Sticky note webcam test showing Class 3 at 100 percent confidence">
</p>

*Left to right: pen, phone, and sticky notes in the live preview.*

### November 19 — Pose Classifier Record and Dataset Review

[Open the pose model](https://teachablemachine.withgoogle.com/models/NWsbMCbRh/) · [Download Pose.zip](projects/teachable-machine/pose/Pose.zip?raw=true) · [Pose data key](projects/teachable-machine/pose/data_key.json)

For the pose model, I made an A shape with both hands above my head for `Class 2` and raised one hand for `Class 3`. For `Neutral`, I wanted to see whether the model would still recognize the class when I was turned away from the camera and my body was swaying.

The preview showed **100%** for the A shape and the raised hand in the frames below. While I moved, the Neutral prediction was sometimes less reliable. When I turned to a particular angle, I saw the Neutral score reach **100%**, as shown in the third screenshot. That made me want to test more viewing angles and short sequences of movement before relying on the prediction. The percentages are the model's confidence for the captured frames. Overall accuracy would require a separate evaluation.

<p>
  <img src="images/teachable-machine-pose-a-shape.png" width="30%" alt="Both hands forming an A shape above the head, with Class 2 at 100 percent confidence">
  <img src="images/teachable-machine-pose-raised-hand.png" width="30%" alt="One hand raised, with Class 3 at 100 percent confidence">
  <img src="images/teachable-machine-pose-neutral.png" width="30%" alt="Turned partly away from the camera, with Neutral at 100 percent confidence at this angle">
</p>

*Left to right: A shape, raised hand, and Neutral at the observed angle.*

### Submission files

Both classifiers include a Teachable Machine share link, an exported model ZIP, a data key, and live-test screenshots. Each ZIP contains the model structure, weights, and metadata.

**Original training data:** The original samples for both classifiers have not been located and are missing from this submission. The data keys record the class labels and collection details I can confirm. The original sample counts and storage locations remain unknown.
