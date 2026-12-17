# ORBIT · Strategic Narrative Observatory

![The 2022 ORBIT universe, with Russia and Ukraine as reference points and the United States and European Union plotted in 3D. The year slider and observation controls are visible.](orbit-observatory/docs/showcase/universe.png)

ORBIT turns official statements about Ukrainian sovereignty and territorial integrity into an interactive 3D map. Move through time, open an actor’s dossier, and trace its plotted score back to a highlighted passage and the issuing institution’s original document.

![Looping walkthrough of the ORBIT year slider moving from 2022 to 2025, the United States dossier opening, and the White House source coming into view.](orbit-observatory/docs/showcase/walkthrough.gif)

*The walkthrough moves from 2022 to 2025 and opens the United States dossier, then scrolls to the [original White House statement](https://www.whitehouse.gov/briefings-statements/2025/11/joint-statement-on-united-states-ukraine-meeting/).*

## Run ORBIT locally

From the repository root, run this command with Python 3.

```sh
python -m http.server 8000 --directory orbit-observatory/dist
```

Open [localhost:8000](http://localhost:8000/) in a browser with WebGL support and choose **Enter the observatory**. The app includes the 3D library and data, so setup requires no package installation.

## How it works

ORBIT averages the editorial labels of the selected documents for each actor and year. Only horizontal position encodes that score. The current prototype includes six official statements from the United States and European Union institutions across four years. A view with insufficient evidence remains unscored. The sample describes the selected statements and is too small to characterize an actor’s full annual policy.

![The in-app How to read this panel explains the scoring formula, the unscored lane, and how to interpret the evidence.](orbit-observatory/docs/showcase/how-it-works.png)

## Country details

The United States dossier shows the selected-document score, source count, editorial label, and highlighted excerpt. The original source link lets readers check the statement in context.

![The 2025 United States dossier shows a selected-document score of +1.00, one source, and the excerpt from the joint United States–Ukraine statement.](orbit-observatory/docs/showcase/country-details.png)

[Prototype data and reproducibility notes](orbit-observatory/README.md)
