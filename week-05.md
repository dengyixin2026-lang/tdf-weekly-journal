# Design Computation — Week 5 Weekly Journal

[All Weeks](README.md) · [Week 1](week-01.md) · [Week 2](week-02.md) · [Week 3](week-03.md) · [Week 4](week-04.md) · **Week 5** · [Week 6](week-06.md) · [Week 7](week-07.md) · [Week 8](week-08.md)

- **Class dates:** Tuesday, November 17 and Thursday, November 19, 2026
- **Focus:** Computer vision, Teachable Machine, and virtual environments

## Tuesday, November 17 — Object Detection and Pose Estimation

### Class notes

The class compared two ways of describing what is in an image. An object detector predicts a class, a bounding box, and a confidence score for each candidate object. Confidence filtering removes weak candidates, and non-maximum suppression reduces duplicate boxes for the same object. Pose estimation predicts named landmarks such as shoulders, hips, and wrists, then connects them into a skeleton. Those outputs also change what a dataset needs to record: object-detection examples can use class labels and boxes, while pose-estimation examples can include joint coordinates and visibility.

The slides also returned to the [November 12 coding workspace exercise](week-04.md#ai-coding-workspace-setup). The journal prompt asks which agents were set up, whether they apply globally or to a single project, what permissions they have, and why each role was chosen.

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

Add my Teachable Machine share link and the Drive folder containing the exported model, training data, and data key. Record the classes, how I collected and organized the samples, and a test that showed what worked or what needed adjustment.

### November 19 — Pose Classifier Record and Dataset Review

Add my pose-model share link and the Drive folder containing the exported model, training data, and data key. Record the poses I chose, how I collected and stored examples, and what I learned from testing. Add any dataset or model changes I actually made after reviewing either classifier.

Each data key can use JSON, YAML, or TOML. It should name the classes, describe the source of the samples, and point to where the data is stored. Sample counts can help explain the dataset and its limitations.
