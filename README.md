# cp-lab: what it looks like

Previews of **cp-lab**, my independent research project on constraint programming for hard
scheduling problems. This repository has only images and explanations. The code is in a separate,
private repository for now; I'm happy to share it on request.

*Ilyes Nekkab · working on scheduling since 2024 · this repository since December 2026 · work in progress*

![Construction-site twin replaying a CP-SAT plan](images/site-timeline.gif)

*A planned construction project replayed day by day: a five-storey building, 52 activities, ten
crews, one tower crane, rain and wind days, and a 75 m² area where deliveries wait. The bars under
the 3D view are the schedule; the chart under them is how full the storage area is, with a
triangle for each truck.*

---

## The question

Scheduling problems (timetables, production plans, construction schedules) are mostly NP-hard,
and in practice they're often solved with rules of thumb. General constraint programming solvers
have become strong enough to compete with specialist methods. I wanted to see for myself:

> **How far does a general constraint programming solver get on hard scheduling problems when
> the schedule also has to survive real conditions** (limited storage space, truck deliveries,
> weather, breakdowns, and the need to keep a plan stable when something changes)?

I've been working on scheduling problems for about two years, since 2024, starting with university
timetabling. Along the way the question kept growing: from timetables to production plans, then to
building sites, where a schedule also has to deal with deliveries, storage space and weather. In
December 2026 I started this repository from scratch as an independent, open version of that work:
new code, public benchmarks and generated data only, and every run recorded.

I use Google's open-source solver CP-SAT (OR-Tools) on four problems. Every solution is re-scored
by a checker I wrote myself, so no result relies on the solver's own numbers. Everything runs on
one laptop and is recorded so it can be repeated.

## The four problems

| Problem | Data | Compared | Status (Dec 2026) |
|---|---|---|---|
| **University course timetabling** (ITC-2007 Track 3) | 21 public competition instances | greedy start · two CP-SAT models · CP-ALNS (large neighbourhood search that uses CP-SAT on small pieces) · a deliberately naive model, to measure how much the formulation matters | Running. Best known cost reached on some instances and far off on others. Understanding why is my main open question. |
| **Flexible job-shop** (Brandimarte mk01–10) | 10 public instances | 6 dispatching rules vs. CP-SAT, and CP-SAT started from the best rule | Done. In 60 s, CP-SAT reaches the best known makespan on 8 of 10 instances; mk06 is 1 above (58 vs 57) and mk10 is 10 % above (213 vs 193). The best rule is 0–26 % worse than the best known. |
| **Project scheduling** (PSPLIB J30) | 480 public instances with known optima | priority rules vs. CP-SAT | Queued. |
| **Construction site** (project scheduling + weather + material logistics) | Generated buildings, 4–8 storeys | a planner's rule with just-in-time trucks vs. CP-SAT planning activities and deliveries together; re-planning after a storm, a supplier stop and a crane breakdown | Model done, final runs queued. Early runs: same handover day, about a third less storage area used. |

There's also a made-up **factory** (13 machines, transport robots, maintenance windows, energy
use, due dates), used to study re-planning after a machine breaks down or a rush order arrives.

What I don't claim: new best-known solutions. I'm not trying to beat methods people have tuned
for years. I'm trying to understand where a general approach stands, and why.

## How it fits together

![Pipeline](images/pipeline.png)

Public benchmark files and generated scenarios go in; my own checker scores everything that comes
out. A benchmark runner records every run (configuration, solution, how the cost improved over
time, and the machine it ran on), and the tables, plots and the two 3D twins are all generated
from those records.

## The digital twins

The plans are hard to judge from a table, so I built two 3D viewers that replay them. They run in
a normal browser and in a VR headset's browser. The 3D viewers were built with the help of a coding agent.

### Construction site

| | |
|---|---|
| ![Overview](images/site-overview.jpg) **Overview, day 62.** The blue glass is the part of the building that's planned but not built yet. The right panel compares the CP-SAT plan with the planner's rule. | ![Storm](images/site-storm.jpg) **A storm warning on day 40.** No concrete pours for four days, crane parked for three. This is the CP-SAT re-plan on day 43, which keeps all work already started, compared with simply pushing everything later. |
| ![Inside](images/site-inside.jpg) **Inside the building, day 70.** Walls going up, crews at work. I wanted a planner to see what a given day actually looks like, not just a bar in a chart. | ![Crane cab](images/site-crane.jpg) **From the crane cab.** The camera turns with the crane and looks down the hook line at the storage area. |

![VR](images/site-vr.jpg)

**In VR** the site becomes a model on a table. A menu floats next to you: switch plans, move
through time, jump to a storey and walk inside it (even storeys that don't exist yet), or point
at any wall to see which activity builds it and when. This image comes from a headset emulator,
not a real headset.

### Factory

![Factory timeline](images/factory-timeline.gif)

| | |
|---|---|
| ![Factory](images/factory-overview.jpg) **Three plans for the same orders:** first-in-first-out, earliest-due-date, and CP-SAT. Red hatching in the chart marks maintenance windows. | ![Breakdown](images/factory-breakdown.jpg) **A machine breaks down for two hours.** A quick repair is compared with a CP-SAT re-plan that also tries to change as little as possible (15 operations moved instead of 38). |
| ![Heatmap](images/factory-heatmap.jpg) **How busy each machine is** over the shift; late orders are outlined in red. | ![Factory VR](images/factory-vr.jpg) **The factory as a table-top model** in VR, with the same menu. |

## The report

<img src="images/report-cover.jpg" width="380" align="right" alt="First page of the technical report">

I'm writing up the methods, results, assumptions and mistakes in a technical report (draft 1, 9
pages; sections still waiting for results show as empty boxes). I also keep a dated research log,
a list of every assumption the results depend on, and a list of every mistake I found and what
it changed. I'll share the report here once the results are final.

<br clear="right">

## Being honest about what you're seeing

- **All scenes are synthetic.** The factory and the buildings are generated from a random seed;
  they're not real plants or real projects.
- **Some numbers in the images are early.** The first exports used 6-second solver runs; the
  final ones use 60 seconds. I'll replace the images when those runs finish.
- **One laptop, fixed time budgets.** That's fine for comparing methods, but my timetabling
  numbers are not competition entries (the competition used a different time rule).
- **Three runs per setting** show the spread but are too few for significance tests.

## Data and tools

Benchmark data: ITC-2007 (course timetabling), Brandimarte (flexible job-shop), PSPLIB (project
scheduling), all public. Solver: Google OR-Tools CP-SAT. 3D: three.js and WebXR.

## License

Images and text in this repository: [CC BY 4.0](LICENSE). You can reuse them with credit to
Ilyes Nekkab.
