<picture>
  <source media="(max-width: 720px)" srcset="./assets/observatory-mobile.svg">
  <img src="https://raw.githubusercontent.com/MudassirAbbass/MudassirAbbass/main/assets/observatory.svg?v=2" width="100%" alt="Mudassir Abbas · Machine Learning and Data Science · Islamabad, Pakistan">
</picture>

I’m **Mudassir Abbas**, a computer science student in Islamabad. I build tools for inspecting machine learning models and debugging software. My [Field Notes](#field-notes) cover everything from Roman Urdu prompts to a 99% accurate detector that missed every defect.

**[Projects](#full-stack-projects)** &nbsp; · &nbsp; **[Articles](#field-notes)** &nbsp; · &nbsp; **[Experiments](#machine-learning-experiments)** &nbsp; · &nbsp; **[MotionPad X](https://github.com/MudassirAbbass/motionpad-x)** &nbsp; · &nbsp; **[LinkedIn](https://www.linkedin.com/in/mudassirabbass)**

## Full-stack projects

### What happens when the data shifts?

I generated 1,000 synthetic examples and changed the distribution halfway through. The same classifier made **32 mistakes in the first 500 rows and 116 in the next 500**.

<picture>
  <source media="(max-width: 760px)" srcset="https://raw.githubusercontent.com/MudassirAbbass/MudassirAbbass/main/assets/model-lab-mobile.svg">
  <img src="./assets/model-lab.svg" width="100%" alt="GhostDataset generated 1,000 rows. DataAutopsy measured an error increase from 6.4% to 23.2%. A separate DecisionLens model classified 179 of 199 held-out examples correctly.">
</picture>

1. **[GhostDataset](https://github.com/MudassirAbbass/GhostDataset)** generates repeatable datasets. I used seed 42, set the current shift to 60% and left the other sliders at zero.
2. **[DataAutopsy](https://github.com/MudassirAbbass/DataAutopsy)** compares predictions across the two periods. Every mistake in the second half was a false positive.
3. **[DecisionLens](https://github.com/MudassirAbbass/DecisionLens)** trains a separate logistic regression model. I used `signal` and `context` to predict `actual`, then checked its predictions on 199 held-out rows.

### Tools for everyday work

| Project | What you can do |
| --- | --- |
| **[ProofFrame](https://github.com/MudassirAbbass/ProofFrame)** | Check a README’s claims against a GitHub repository, local folder or ZIP. |
| **[ContextRewind](https://github.com/MudassirAbbass/ContextRewind)** | Save Git context, decisions and open tasks before switching projects. |
| **[BugCinema](https://github.com/MudassirAbbass/BugCinema)** | Replay a browser interaction trace and jump to recorded errors. |
| **[RepoTimeMachine](https://github.com/MudassirAbbass/RepoTimeMachine)** | Watch folders grow or shrink across commits without checking out old versions. |
| **[ModelSwitch](https://github.com/MudassirAbbass/ModelSwitch)** | Rank local models by task and available resources, then run one with Ollama. |
| **[PrivacyMirror](https://github.com/MudassirAbbass/PrivacyMirror)** | Review text or DOCX files locally and export a redacted plain-text copy. |
| **[FlowBridge](https://github.com/MudassirAbbass/FlowBridge)** | Control slides or media on a Windows PC from an Android phone over USB. |

Each app runs locally with Node.js 24 or newer. Open its folder and run `node server.mjs`, or double-click `Start.cmd` on Windows.

## Field Notes

<a href="https://github.com/MudassirAbbass/FieldNotes/blob/main/08-github-growth.md">
<picture>
  <source media="(max-width: 760px)" srcset="https://raw.githubusercontent.com/MudassirAbbass/MudassirAbbass/main/assets/week-in-stars-mobile.svg">
  <img src="./assets/week-in-stars.svg" width="100%" alt="A week in GitHub stars. The five largest net gains among 1,801 repositories from December 14 to 21, 2026. Open the article.">
</picture>
</a>

**[What does going viral on GitHub look like across 1,801 repositories?](https://github.com/MudassirAbbass/FieldNotes/blob/main/08-github-growth.md)**  
The median project in my sample gained 15 stars in a week. One gained 19,215. I looked at how the rankings change when you measure percentage growth.

### When a score hides a failure

- [The 99% accurate detector that never finds a defect](https://github.com/MudassirAbbass/FieldNotes/blob/main/06-accuracy.md)
- [Can an AI tell when it doesn’t know?](https://github.com/MudassirAbbass/FieldNotes/blob/main/09-confidence.md)
- [What disappears when AI learns from its own output?](https://github.com/MudassirAbbass/FieldNotes/blob/main/02-model-collapse.md)

### Language and code

- [Does AI understand Roman Urdu as well as English?](https://github.com/MudassirAbbass/FieldNotes/blob/main/03-roman-urdu.md)
- [Does saying “please” make an AI answer better?](https://github.com/MudassirAbbass/FieldNotes/blob/main/07-politeness.md)
- [Can you recognize AI-generated code after removing the comments?](https://github.com/MudassirAbbass/FieldNotes/blob/main/04-code-authorship.md)

### Experiments with the input

- [The same résumé in 20 PDFs. Where did the job title go?](https://github.com/MudassirAbbass/FieldNotes/blob/main/01-resume-layout.md)
- [I removed 90% of the training data. Accuracy fell by 3.76 points.](https://github.com/MudassirAbbass/FieldNotes/blob/main/05-learning-curve.md)
- [When does JPEG compression change a computer vision prediction?](https://github.com/MudassirAbbass/FieldNotes/blob/main/10-jpeg.md)

[Browse Field Notes](https://github.com/MudassirAbbass/FieldNotes) &nbsp; · &nbsp; [Explore the data and scripts](https://github.com/MudassirAbbass/FieldNotes/tree/main/evidence)

## Machine learning experiments

<picture>
  <source media="(max-width: 960px)" srcset="./assets/experiments-mobile.svg">
  <img src="./assets/experiments.svg" width="100%" alt="Document Radar recorded 6 lower scores in 24 searches. VisionQueue flagged 14 of 40 digits. EdgeVision measured median CPU times of 9.23 and 11.66 ms.">
</picture>

**[Document Radar](https://github.com/MudassirAbbass/Document-Radar)** · How much context can a search model lose? Shortening passages kept the right source in first place for [all 24 questions](https://github.com/MudassirAbbass/Document-Radar/blob/main/reference.json), but six similarity scores fell.

**[VisionQueue](https://github.com/MudassirAbbass/VisionQueue-Inspection-Lab)** · When the two leading predictions are close, a reviewer can inspect the digit and correct the label. The [sample queue](https://github.com/MudassirAbbass/VisionQueue-Inspection-Lab/blob/main/reference.json) flagged 14 of 40 images.

**[EdgeVision](https://github.com/MudassirAbbass/EdgeVision-Benchmark)** · In a [CPU benchmark](https://github.com/MudassirAbbass/EdgeVision-Benchmark/blob/main/reference.json), stopping SqueezeNet at Fire 5 instead of Fire 9 cut median latency by 2.43 ms. Accuracy on the digit sample dropped from 87.5% to 67.5%.

## Apps and web design

<a href="https://github.com/MudassirAbbass/motionpad-x">
  <img src="./assets/motionpad.svg" width="100%" alt="MotionPad X illustration showing an Android phone steering a car on a sunset highway">
</a>

**[MotionPad X](https://github.com/MudassirAbbass/motionpad-x)** · I turned an Android phone into a racing controller for Windows. Tilt the phone or turn the touch wheel to steer over local Wi-Fi. [Setup guide](https://github.com/MudassirAbbass/motionpad-x#connect-and-drive)

**[Dastarkhwan](https://github.com/MudassirAbbass/Dastarkhwan)** · I designed a fictional Pakistani restaurant site with an interactive menu, scroll-driven food photography and a demo reservation flow. [Visit the live site ↗](https://dastarkhwan-production.up.railway.app/)

## Calendar art

I used Git timestamps to draw three patterns across 2024–2026. Each colored day is a pixel in the [generated artwork](https://github.com/MudassirAbbass/calendar-art).

<a href="https://github.com/MudassirAbbass/calendar-art">
  <picture>
    <source media="(prefers-reduced-motion: reduce)" srcset="./assets/calendar-still.svg">
    <img src="./assets/calendar-flight.svg" width="100%" alt="A rocket crosses three generated calendars, with 155 lit days in 2024, 265 in 2025 and 242 in 2026">
  </picture>
</a>

[All repositories](https://github.com/MudassirAbbass?tab=repositories) &nbsp; · &nbsp; [Back to projects ↑](#full-stack-projects)
