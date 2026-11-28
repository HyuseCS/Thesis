# Thesis TODOs — Google Doc snapshot, 2026-11-28 (two tabs)

Verbatim export of two tabs from the team Google Doc "Thesis TODOs" (https://docs.google.com/document/d/1CGnMtbTdSsbwPcrbIO2r6esDijB4x9-Oth6HXV78cJ0/edit), read 2026-11-28 (Doc last modified 2026-11-19): "Potential Thesis paper" and the new tab "Driver Form". These are the only tabs that changed since the earlier snapshots. "refined methodology", "literature review", "for consultation #2" are in Thesis_TODOs_Doc_2026-10-24.md, "Consultation Reviewer" is in Thesis_TODOs_Doc_2026-10-26_paper_reviewer.md. The Doc is the source of truth; this copy goes stale as soon as the Doc changes.

---

# Potential Thesis paper  

# Extending an ML-EA Framework with a Microsector-Chained Surrogate Model for Sim Racing Performance Optimization

# I. Introduction

## A. Background of the Study

Sim racing is competitive driving in high-fidelity racing simulators, and it has grown into an esport with professional and amateur teams [(Hojaji et al., 2024)](https://www.zotero.org/google-docs/?dbSgqP). Equipment for it is now within reach of the general public [(Murphy et al., 2026)](https://www.zotero.org/google-docs/?SJoFBF), and racing simulators are realistic enough that they are used to test artificial intelligence against top esports drivers [(Wurman et al., 2022)](https://www.zotero.org/google-docs/?eVJCpN). For research, a simulator records dense telemetry on every lap, such as speed, throttle, brake and steering, at low cost and under repeatable conditions with the same car, track and weather [(Nunes et al., 2026; Remonda et al., 2021)](https://www.zotero.org/google-docs/?SV4Bgp). How well a simulator reflects real driving varies between simulators and between measures [(Wynne et al., 2019)](https://www.zotero.org/google-docs/?QjdOGT). This study therefore does not claim that simulator telemetry is equivalent to real-car telemetry. It treats performance in the simulator as the outcome of interest, and its results are stated for sim racing.

Research on racing performance has taken three broad routes. The first optimizes the vehicle: minimum-lap-time and minimum curvature methods compute the fastest path and speed profile for a vehicle model [(Heilmeier et al., 2020; Massaro & Limebeer, 2021)](https://www.zotero.org/google-docs/?fnBpCg), and evolutionary algorithms have been used to search for racing lines in racing games [(Botta et al., 2012)](https://www.zotero.org/google-docs/?Fv2Rio). These methods optimize where the car goes, not what a human driver does. The second analyzes the driver: machine learning applied to telemetry identifies which metrics separate fast laps from slow ones [(Hojaji et al., 2024)](https://www.zotero.org/google-docs/?VT5JPC), and coaching systems turn corner-level telemetry into feedback that drivers can act on [(Bae et al., 2025; Nunes et al., 2026)](https://www.zotero.org/google-docs/?kVzGYu). The third combines the two by learning from human telemetry which driver inputs matter and then searching for the values of those inputs that should produce a faster lap.

Hojaji et al. [(Hojaji et al., 2026)](https://www.zotero.org/google-docs/?ItGKjV) followed this third route. Using telemetry from 135 participants and 1,180 laps at Laguna Seca in Assetto Corsa Competizione, they selected key performance indicators (KPIs) that predict lap time, such as speed, trail-braking duration, steering angle, oversteer and lane deviation. A genetic algorithm then searched for target values of these KPIs in each of 20 microsectors, where a microsector is one corner or one straight. The algorithm converged within about 50 generations and produced idealized laps with shorter predicted lap times than the best human lap. Their work shows that machine learning and evolutionary algorithms together can produce driver-level targets for coaching in sim racing.

An optimized lap of this kind is never driven. It exists only as a set of KPI values, so its lap time comes from the fitness function, and the fitness function is the only judge of whether the lap is fast. This is the situation of offline data-driven evolutionary optimization, where the search can rely only on models built from existing data [(Jin et al., 2019)](https://www.zotero.org/google-docs/?r5Fd0b). In Hojaji et al. [(Hojaji et al., 2026)](https://www.zotero.org/google-docs/?YSX1Jq), the fitness estimates the time of each microsector from that microsector's KPIs alone and sums the estimates, with penalties that discourage sudden KPI changes between neighboring microsectors. A lap, however, is continuous: the speed at which the car leaves one microsector is the speed at which it enters the next, so a change in one corner also changes the time on the straight that follows [(Massaro & Limebeer, 2021)](https://www.zotero.org/google-docs/?Tx9hpA). This carry-over of speed is visible in human sim-racing data, where a speed deficit carried over from the previous corner is one of the diagnosed causes of lost time [(Nunes et al., 2026)](https://www.zotero.org/google-docs/?GK9Y5f). Coaching systems do not need to model this, because a driver who applies the advice in the simulator lets the simulator's physics enforce it. An optimized lap has no driver, so if the fitness does not carry speed from one microsector into the next, the algorithm may reward combinations of KPI values whose time savings could not occur together in one continuous lap.

This raises the question of whether a fitness function that carries speed from one microsector into the next changes the KPI targets that the evolutionary algorithm recommends, which is the problem this study addresses.

  

## B. Problem Statement

When an evolutionary algorithm optimizes the control KPIs of sim racing drivers offline, it can judge each candidate lap only through its fitness function, because no driver ever drives that lap. In the framework of Hojaji et al [(2026)](https://www.zotero.org/google-docs/?KaM1pQ), the fitness computes each microsector's time independently: a fast-lap baseline time for the microsector is scaled by how far its KPIs deviate from the midpoint of their range, clamped to between 90% and 105% of that baseline, and summed over the lap. Penalties on the KPI values then discourage abrupt changes between consecutive microsectors, large gradients within a microsector, and values beyond physical thresholds. 

  

These measures discourage unrealistic candidates, but they do not carry speed from one microsector to the next. A lap is continuous, so the speed at which the car leaves one microsector sets the speed at which it enters the next, and a gain in one microsector can cost time in the one that follows [(Kapania et al., 2016; Massaro & Limebeer, 2021)](https://www.zotero.org/google-docs/?ADTI1F). In racing, optimizers that do carry this coupling rely on a vehicle model or a simulator, and they optimize a racing line or the controls of an autonomous driver, not the inputs of human drivers over a full lap [(Cardamone et al., 2010; Evans et al., 2023; Klapálek et al., 2024; Taddei et al., 2025)](https://www.zotero.org/google-docs/?DXAswx). 

  

In the literature reviewed, we did not find a study that uses a surrogate learned from human telemetry to carry boundary speed between microsectors inside an evolutionary optimization of driver control KPIs, or that measures how this coupling changes the optimized result compared with an otherwise identical fitness in which each microsector is scored independently, with its entry speed fixed at the fast-lap mean. 

## C. Objectives

The main objective of the study is to extend the machine learning and evolutionary algorithm framework of Hojaji et al. [(2026)](https://www.zotero.org/google-docs/?BceEEJ) by replacing its microsector-independent time estimate with a microsector-chained surrogate model inside the fitness function, and to determine how carrying speed from one microsector to the next changes the driver control KPI targets that the genetic algorithm produces.

Specifically, the study aims to:

1.  Identify, from the Brands Hatch dataset of Hojaji et al. [(Hojaji et al., 2024)](https://www.zotero.org/google-docs/?biSzGT), the ten driver control KPIs that, across all 19 microsectors, best predict a microsector’s time and exit speed given its entry speed, using a Pearson correlation filter and TreeSHAP importance from an XGBoost model, and report how important each selected KPI is in each of the 19 microsectors.
2.  Develop a single XGBoost surrogate model that predicts the time and exit speed of each microsector from the selected KPIs, the entry speed and the microsector index, and evaluate its accuracy using mean absolute error (MAE) and the coefficient of determination (R²) on laps from drivers not used in training and on an external set of laps recorded on the drivers’ own hardware, both for individual microsectors and for whole laps predicted by chaining the model from one microsector to the next. 
3.  Compare a coupled fitness function, which passes each microsector’s predicted exit speed to the next microsector as its entry speed, with a microsector-independent fitness function within the unmodified genetic algorithm of Hojaji et al. [(2026)](https://www.zotero.org/google-docs/?eOOGrI), using 30 paired random seeds, the Wilcoxon signed-rank test on the re-scored lap times and the chained lap-time error as the smallest difference that counts, express the optimized KPIs as per-microsector targets relative to the fast-lap median, and test which of these targets differ between the two fitness functions.

## D. Significance of the Study

This study is expected to benefit the following groups.

**Sim racers.** The study produces per-microsector targets for a driver's own inputs, such as braking, throttle and steering, each expressed relative to the median of the fast laps in that microsector (for example, “microsector 7: hold trail braking 0.2 s longer than the fast-lap median”). Because the fitness function passes the predicted exit speed of each microsector to the next microsector as its entry speed, the targets account for how a change in one corner or straight affects the rest of the lap, and they do not assume an entry speed that the preceding microsector cannot deliver. The method relies only on telemetry that drivers can already export from Assetto Corsa Competizione (ACC). It is also tested on laps recorded by drivers on their own home equipment, which shows whether the surrogate model’s accuracy holds outside the dataset it was built on.

**Coaches and esports teams.** The study reports which driver inputs the model relies on most in each microsector, rather than only across the whole lap. Hojaji et al. [(2026)](https://www.zotero.org/google-docs/?VTZuMX) computed feature importance globally and noted that reliable segment-specific estimation would require larger datasets. This study does not fit separate models for each microsector. It derives per-microsector importance from a single model pooled across all microsectors, which gives coaches and teams a data-driven indication of where on the track a driver may focus practice and which inputs to work on there.

**Researchers.** This study extends the framework of Hojaji et al. [(2026)](https://www.zotero.org/google-docs/?xsWlJD) by replacing its fixed linear formula for estimating microsector times with a trained surrogate model, chained so that the predicted exit speed of each microsector becomes the entry speed of the next. Because both fitness functions share the same surrogate model, KPIs, penalty, genetic algorithm and random seeds, the comparison between the coupled and the microsector-independent fitness isolates the effect of microsector coupling on the optimized lap. The study is built on a publicly available dataset [(Hojaji et al., 2024)](https://www.zotero.org/google-docs/?uCKHzE) released under a CC BY 4.0 license, so other researchers can reproduce and extend it.

# II. Review of Related Literature

## **A. Introduction and Scope**

This chapter reviews the literature needed to answer one question: how should an evolutionary optimizer of sim-racing driver inputs evaluate a lap whose parts depend on one another? Section B establishes why simulator telemetry is a sound source of data for this question. Section C reviews how machine learning has been used to analyse driver performance from such telemetry, and what studies of driving technique show about the inputs that change lap time. Section D describes the framework this thesis extends, the genetic algorithm of Hojaji et al. (2026). Section E reviews the physical reasons why the parts of a lap cannot be scored independently. Sections F and G review optimizers and learned models that do or do not carry this dependence, together with the known risks of chaining learned models, and Section H brings the strands together into the research gap.

Related literature was located through IEEE Xplore, the ACM Digital Library and journals such as *Computers in Human Behavior Reports*, through publisher pages such as SciTePress, and through arXiv and Google Scholar. Peer-reviewed full texts were preferred, so that no central claim rests on an abstract alone. 

Three terms are used throughout. A microsector is a single corner or a single straight. Hojaji et al. call the same unit a "sector" [(2026)](https://www.zotero.org/google-docs/?fFL3ji) or a "segment" [(2024)](https://www.zotero.org/google-docs/?6X3JYt). In this thesis "sector" keeps its usual meaning of an official timing sector, which spans several microsectors. Control KPIs are measures of the driver's inputs, such as brake duration or peak steering angle. Entry, apex and exit speed and microsector time are state or outcome variables, because they result from those inputs. A surrogate is a model that stands in for the true evaluator of a candidate lap, which here would be driving the lap in the simulator.

## **B. Simulator Validity and Reliability**

### **1. What "valid" means for this thesis**

A simulator should not be labelled "valid" or "invalid" as a whole, because its validity depends on the research question and the variables measured (Himmels et al., 2023). Himmels et al. (2023) distinguish two kinds of validity. A simulator has absolute validity when its measurements match those from real driving, and relative validity when effects in the simulator point in the same direction as in real driving. Both kinds compare a simulator with the real world.

This thesis makes no such comparison and does not claim that telemetry from Assetto Corsa Competizione (ACC) is equivalent to real-car telemetry. Its context is sim racing as an esport. The drivers, the laps, the fast reference and the optimized targets all exist inside ACC, and every comparison is made between laps recorded in the same simulator with the same car and track. The external test laps, recorded on a newer version of ACC and on the drivers' own hardware, are used only to check the surrogate model (Chapter III, Section B.2). The question is how to drive faster in the simulator, so the data need to be sound for that purpose only. The results are therefore stated for competitive sim racing in ACC, specifically the McLaren 720S GT3 at Brands Hatch, and not for real-world racing. This follows the research the thesis builds on, which treats sim racing performance as an outcome of interest in its own right (Hojaji et al., 2024b, 2026; Joyce et al., 2024).

### **2. Mixed evidence on simulator–real equivalence**

The wider validation literature gives a further reason to keep the claims inside the simulator, because its findings are mixed. A systematic review of driving simulator validation studies reported that roughly half of the simulators examined achieved absolute or relative validity, while about a third produced non-valid results, and that the relationship between simulator fidelity and validity was not straightforward (Wynne et al., 2019). A comparison of six driving simulators reported good absolute validity for headway distance and lateral position but inconsistent results for driving speed (Himmels et al., 2024), and speed is a central outcome in this thesis. In an earlier road-safety study, speed showed relative but not absolute validity, because participants drove faster in the real car than in the simulator (Godley et al., 2002). Real racing also places physical load and stress on the driver that a simulator does not reproduce (Holland et al., 2025). Apart from Holland et al. (2025), these studies concern road driving, so they are background rather than direct evidence about ACC.

### **3. Evidence that simulator measures reflect driving skill**

Although the thesis does not depend on it, some studies suggest that measures taken in racing simulators partly reflect real driving skill. In a fixed-base simulator, racing drivers achieved faster lap times, showed higher steering activity and followed a better racing line than non-racing drivers (van Leeuwen et al., 2017), although the sample was small and the simulator was not ACC. In a professional driver-in-the-loop simulator, the slower lap times of amateur drivers came mainly from weaker vehicle handling rather than from their choice of line (von Schleinitz et al., 2022). With consumer racing-simulator hardware running the original Assetto Corsa, lap time correlated with driving-speed measures taken on a research simulator (Tiu et al., 2020), although that study's participants and purpose differ greatly from this one. Together, these findings suggest that what separates fast and slow laps in a simulator is at least partly driving skill and not only familiarity with the game. They are supporting context, and the conclusions of this thesis do not rely on them.

### **4. Precedent for the data and pipeline**

ACC telemetry captured with MoTeC has been used in several peer-reviewed studies of sim racing performance by one research group (Hojaji et al., 2024b, 2026; Joyce et al., 2024), and the main dataset of this thesis is the one published with Hojaji et al. (2024b). Remonda et al. (2021) compared drivers in a professional racing simulator using per-segment telemetry features such as brake point and segment entry and exit speeds, which is a precedent for measuring driver behaviour at the level of individual track sections. The developer states that ACC's tracks are laser-scanned and that its physics simulate modern GT cars (KUNOS Simulazioni, n.d.). These are the developer's own claims, not independent validation, and the thesis does not rely on them.

Separately from validity, the thesis checks the reliability of its measurements, meaning how consistent each KPI is across a driver's recorded laps. The procedure is described in Chapter III.

## **C. Telemetry-Based Analysis of Driver Performance**

### **1. Predicting and stratifying performance**

A line of work by Hojaji and colleagues has shown that telemetry from ACC can predict how well a sim racer drives. Hojaji et al. (2023) extracted KPIs from ACC telemetry and used support vector machine, XGBoost and random forest feature selection to reduce 84 candidate features to 10 that predict a driver's performance level. Speed, steering and lane-deviation KPIs were among the most informative (Hojaji et al., 2023, 2024a).

Hojaji et al. (2024b) went further and divided each lap at Brands Hatch into 19 segments (their term: 10 straights and 9 turns). They grouped laps into skill levels by applying K-Means clustering to lap time, choosing the number of clusters with the Elbow method and the Silhouette coefficient. The stratification step of this thesis (Chapter III, Section D) follows that procedure, and the segment-level dataset published with that study is the main dataset used here.

In these studies, importance is measured against lap-level performance, either a performance class or lap time. They therefore show which KPIs matter for a lap, but not where on the lap they matter.

### **2. Per-corner explanation and coaching**

Bae et al. (2025) moved the unit of analysis to the individual corner. They trained a per-corner skill classifier, explained it with SHAP (Lundberg & Lee, 2017) and used it to generate counterfactual advice that moves a driver toward the expert class. Their "Strategic Features" include a corner's entry maximum velocity, exit maximum velocity and entry minimum velocity. Other systems also give per-corner advice against a reference: Kaufman et al. (2024) derive the reference from a reinforcement-learning agent, and Nunes et al. (2026) generate feedback with a large language model from rule-based diagnoses. Nunes et al. (2026) name "a speed deficit carried over from the previous corner" among their diagnoses, which shows that the carry-over of speed between corners is visible in human sim-racing data.

These coaching systems do not need to model how one corner affects the next. A driver carries out the advice in the simulator, and the simulator's physics enforces the coupling. In Bae et al. (2025), for example, entry and exit speed are features of the same corner, which suits advice that a real driver will act on. A lap produced by an optimizer has no driver to enforce the coupling, so the model that evaluates the lap must carry it instead. In this thesis, entry speed is therefore treated as a state inherited from the previous microsector: it enters the model as a covariate and is never a decision variable.

### **3. Driver inputs that change lap time**

Studies of race driving technique show that lap time responds to the driver's own inputs, which supports control KPIs as the variables to optimize. Trail braking, in which braking continues into corner entry, emerges as the solution of the minimum-time cornering problem under set boundary conditions at the corner exit, and a few parameters of the driver's steering, throttle and brake commands reproduce it across corner geometries (Velenis et al., 2008). Cornering techniques described by professional drivers can be written as simple families of curves, and the choice between them changed lap time on an autonomous race car (Theodosis & Gerdes, 2011). On a real Formula Student car, cueing the driver with a braking point computed from a simulation of the section ahead reduced lap time (Peitzmeier et al., 2023). Drivers also improve lap by lap by correcting earlier errors, an adaptation that race-engineering experts identified and that a learned driver model reproduced (Löckel et al., 2023). Hojaji et al. (2026) likewise report trail-braking duration among the KPIs that changed most in their optimized lap. These studies concern technique within a corner; how the result of one corner carries into the next is taken up in Section E.

## **D. The Baseline: Hojaji et al. (2026)**

Hojaji et al. (2026) extended this line of work from analysis to optimization, and their framework is the closest prior optimization of human driver inputs in sim racing. A genetic algorithm (GA) evolves a lap encoded as 20 sectors (their term for microsectors: 10 corner-dominant and 10 straight-dominant), each described by a vector of 10 scaled KPIs, to produce an idealized lap for coaching. The data were recorded in ACC with the McLaren 720S GT3 at Laguna Seca. Their KPI vector mixes driver inputs with car-response measures such as speed, oversteer and lane deviation. This thesis keeps ten KPIs per microsector but restricts them to control KPIs (Section A; Chapter III, Section C.4).

Each candidate lap is scored as Fitness = T + λ·P, with λ = 0.1. T is "the predicted lap time obtained from the sector-based surrogate model" (Hojaji et al., 2026). For each microsector, this model takes a baseline time from fast laps and adjusts it linearly by how far that microsector's KPIs deviate from the midpoint of their scaled range, and the adjusted time is clamped to between 90% and 105% of the baseline. The penalty P discourages three kinds of unrealistic candidates: sudden changes in a KPI between consecutive microsectors, unusually large gradients within a microsector, and KPI values beyond predefined physical thresholds. The optimized lap, at about 81–82 s, was reported as "around 4–5 seconds" faster than the fastest human lap (Hojaji et al., 2026). That lap is judged only by its predicted time, and the paper reports no replay of it in the simulator, so its quality rests on the fitness function alone. It is physically unverified, which is not the same as physically impossible.

The framework has two limitations that this thesis responds to. The first is stated by the authors: feature importance was computed globally rather than per microsector, because reliable segment-specific estimation would require larger datasets (Hojaji et al., 2026). The second follows from the fitness equation. Each microsector's time depends only on that microsector's own KPIs, so no speed is passed from one microsector to the next. The penalties limit implausible KPI values and abrupt changes, but they carry no state. A similar limit has been reported for another surrogate used to evaluate racing drivers, whose models "compute each data point isolated from its temporal surrounding" (von Schleinitz et al., 2022).

The two limitations are linked. To rank KPIs for each microsector, the model must predict each microsector's own time and exit speed, and both depend on the speed with which the car enters that microsector (Section E). For this reason, entry speed is included as a covariate in the per-microsector feature selection of this thesis, so addressing the first limitation leads directly to the second. The GA operators and settings and λ are kept unchanged, and the penalty P is rebuilt from the authors' description as a transition term only. Apart from the gene set, which is restricted to control KPIs, and initialization within the training ranges, the fitness is the only change (Chapter III, Section G).

## **E. Physical Interdependence of Microsectors**

Lap-time simulation has long treated speed as continuous along the lap (see Massaro & Limebeer, 2021, for a review). Quasi-steady-state methods integrate the speed profile forward out of one corner and backward from the next, and join the two profiles where they meet (Brayshaw & Harrison, 2005; Kapania et al., 2016; Lenzo & Rossi, 2020; Veneri & Massaro, 2020). The speed at which the car leaves one section of track therefore bounds what is achievable in the next.

It follows that a gain in one microsector can carry a cost into the next. A later, faster entry into a corner may shorten that corner's time but cost exit speed, which then lengthens the following straight. Conversely, a slower entry can buy exit speed that pays off on the straight. This trade-off is this thesis's own reasoning from the mechanism described in the lap-time simulation literature, and it is what the coupled fitness function compared in Objective 3 is meant to capture.

Optimization studies that score only part of a lap treat exit speed as worth something in its own right, which is consistent with this reasoning. Maniowski (2016) used a GA to optimize a driver's steering, brake and throttle actions through one corner of a multibody vehicle model, with section time and corner-exit velocity as separate criteria. In online time-optimal planning, adding an exit-speed term at the end of the planning horizon brought lap times closer to the offline minimum-lap-time solution than minimizing time alone, and moved the planner between early-apex and late-apex lines (Taddei et al., 2025). In both cases, exit speed matters because it is carried into the track that follows, which is the dependence that the chained surrogate of this thesis represents between microsectors.

Learned models show the same dependence. A data-driven racing-line model performed better when it was given both the preceding and the upcoming track geometry (Garlick & Bradley, 2021).

A fitness function that scores microsectors independently can therefore credit a candidate lap with gains that could not occur together. Evolutionary search is known to exploit such gaps in its evaluator (Lehman et al., 2020), and optimizing against a learned model in particular tends to find inputs that the model scores well but that lie outside the data it was trained on (Trabucco et al., 2021; Kim et al., 2026). Whether this changes the optimized result in practice is an empirical question, and the ablation in Chapter III is designed to answer it.

## **F. Racing Optimizers that Carry the Coupling**

Most optimization research in racing targets autonomous agents rather than human drivers. Learning-based control and reinforcement learning produce fast driving policies, up to champion level in Gran Turismo 7 (Kabzan et al., 2019; Samak et al., 2021; Ghignone et al., 2022; Evans et al., 2023; Lee et al., 2025), and trajectory optimization and racing-line generation solve the lap as a whole (Garlick & Bradley, 2021; Massaro & Limebeer, 2021).

Evolutionary racing-line optimization carries the coupling by evaluating each candidate in a full simulator (Cardamone et al., 2010) or through a forward–backward physics speed profile over track segments (their term), using a GA and CMA-ES (Klapálek et al., 2024). Maniowski (2016) applied a GA to a driver's own actions rather than to the line, but over a single corner and through a multibody vehicle model verified against road tests.

These methods need a vehicle model or a simulator in the loop. They output a racing line, a trajectory, a policy or, for one corner, a set of driver actions, rather than targets for a human driver's inputs over each microsector of a full lap derived from that driver population's telemetry.

Botta et al. (2012) replaced full simulation inside the EA with a cheaper physics-based lap-time estimate, which performed worse. This is the racing precedent for scoring candidates with a surrogate and for the risk that it brings. Because the optimized laps of this thesis are not driven in ACC, that risk is handled inside the model, by keeping the search within the training ranges and by judging differences against the surrogate's rollout error (Chapter III, Sections F.4 and H).

## **G. Learned and Chained Surrogates**

### **1. Surrogates in offline data-driven EAs**

A surrogate stands in for an evaluator that is unavailable or expensive (Jin, 2011). Data-driven evolutionary optimization is called offline when no new data can be generated during the search (Jin et al., 2019), which is the case here: the telemetry is fixed and no simulator is run inside the optimizer. In offline optimization the surrogate is fitted once to historical data, so the search can be trusted only where those data lie (Wang et al., 2019), which is why the GA initializes genes within the training-lap ranges and clips mutated genes to them. Surrogate errors can also accumulate and mislead the ranking of candidates (Liu et al., 2022), so a difference between optimized laps should be trusted only if it is larger than the surrogate's own error.

By this definition the baseline's linear scaler is already a surrogate, and Hojaji et al. (2026) call it a "sector-based surrogate model". The thesis replaces it with a learned surrogate and so inherits the risks noted in Sections E and F.

### **2. Learned lap-time models in racing**

Learned lap-time models already exist in racing. A Gaussian-process surrogate of whole-lap time guides Bayesian trajectory optimization (Nam et al., 2026), and LightGBM predicts per-segment time (their term) from car setup in Assetto Corsa, reconstructing held-out lap time with 0.223 s mean absolute error (Satujoda & Huggins, 2026). Neither carries state from one part of the lap to the next: Nam et al. score the whole lap, and Satujoda and Huggins describe no carry-over between segments and report that "Telemetry-derived quantities were not used to generate the winning setup".

Gradient-boosted trees (Chen & Guestrin, 2016) suit tabular KPI data. In large benchmarks they matched or outperformed deep learning on medium-sized tabular data, with less tuning (Grinsztajn et al., 2022; Shwartz-Ziv & Armon, 2022), and light tuning of a boosted-tree model often mattered more than the choice of model family (McElfresh et al., 2023). XGBoost, LightGBM and CatBoost differ little in accuracy (Bentéjac et al., 2021), and gradient-boosted trees have served as EA surrogates (Mao et al., 2024). Their weakness for optimization is that they interpolate only: predictions degrade when a feature lies outside the training range (Malistov & Trushin, 2019), which is a further reason to keep the search within the observed KPI ranges.

### **3. Chained surrogates outside racing**

Outside racing, linking per-stage models so that one stage's output is the next stage's input is established. It is formalized as function networks (Astudillo & Frazier, 2021; Kiroirwal et al., 2026) and has been applied with a GA to fed-batch fermentation (Chen et al., 2004) and with stacked Gaussian processes to multistage manufacturing (Hoffer et al., 2023). In linked Gaussian-process emulators of computer models, linking per-stage emulators predicted a chain better than one emulator of the whole (Kyzyurova et al., 2018; Sanson et al., 2019). Hoffer et al.'s comparison of joint and cascaded optimization parallels the coupled-versus-independent ablation used here.

Chaining carries two documented risks. When a learned one-step model is applied repeatedly, with its output fed back as its next input, its errors compound and move its inputs away from the training distribution (Venkatraman et al., 2015; Lambert et al., 2022). In regressor chains, a model trained on the true values of an upstream target but run on predicted values faces a mismatch between the inputs it was trained on and those it receives (Spyromitros-Xioufis et al., 2016). The surrogate in this thesis is trained on measured entry speeds but, inside the fitness, receives chained predictions, so Chapter III rolls each test lap through the full chain rather than judging the surrogate on per-microsector error alone.

### **4. Interpreting and validating the surrogate**

The methods used to select, validate and compare in Chapter III also rest on established work. TreeSHAP computes exact SHAP values for tree ensembles, avoids the inconsistency of gain-based importance, and builds global importance by aggregating local explanations (Lundberg et al., 2020). SHAP values explain the model rather than causation, and standard approximations can mislead when features are correlated (Aas et al., 2021), a limitation that applies to correlated control KPIs. Because laps are nested within drivers, random cross-validation would underestimate error; blocked or grouped validation is recommended whenever such dependence exists (Roberts et al., 2017), and non-independence between training and test data is a recognized form of leakage (Kapoor & Narayanan, 2023). Results of evolutionary runs rarely meet the assumptions of parametric tests, so paired comparisons of algorithm variants over seeds are usually made with nonparametric tests such as the Wilcoxon signed-rank test (Derrac et al., 2011; Carrasco et al., 2020).

## **H. Synthesis and Research Gap**

### **1. Synthesis**

Table 2.1 compares the closest studies on the three properties this thesis combines: a time model learned from human telemetry, state carried across microsector boundaries inside the evaluator, and driver control KPIs as decision variables. Three groups emerge. Coaching systems give advice to a driver, whose simulator enforces the coupling. Physics- and simulator-based optimizers carry the coupling through a vehicle model, but they optimize a racing line, a control policy or, over a single corner, a driver's actions on a vehicle model. Learned surrogates do not chain in racing, and where chained surrogates are used in other fields, they do not involve drivers.

*Table 2.1. Closest studies compared on the properties combined in this thesis. Units are given in each study's own term; "not described" means the paper does not describe it, not that it is absent.*

### **2. Research gap**

Most optimization research in racing targets autonomous agents (Kabzan et al., 2019; Evans et al., 2023; Lee et al., 2025). The closest optimization of human driver KPIs in sim racing (Hojaji et al., 2026) ranked KPIs globally, noting that estimating importance for each microsector would require larger datasets, and scored each microsector independently before summing, relying on penalties for abrupt transitions, within-microsector gradients and out-of-range values. Coaching systems advise a real driver (Bae et al., 2025; Kaufman et al., 2024; Nunes et al., 2026), so the driver and the simulator's physics enforce the coupling between microsectors. An optimizer's candidate laps, by contrast, exist only inside its fitness model, so that model must carry the coupling. Physics- and simulator-based optimizers do carry it through a vehicle model, but they optimize a racing line (Cardamone et al., 2010; Klapálek et al., 2024) or, over a single corner, a driver's actions on a calibrated vehicle model (Maniowski, 2016), and they value exit speed for the same reason (Taddei et al., 2025). Learned per-segment time models exist in sim racing but describe no carry-over of state and are not used as an optimizer's fitness (Satujoda & Huggins, 2026). Chained surrogates are established in multistage manufacturing and process optimization (Chen et al., 2004; Hoffer et al., 2023) and have been formalized as function networks (Astudillo & Frazier, 2021), and their known risks, compounding error and a mismatch between training and prediction inputs (Venkatraman et al., 2015; Spyromitros-Xioufis et al., 2016), mean that a chained fitness has to be checked by rolling whole laps through the chain.

In the literature reviewed here, we did not find a study that uses a surrogate learned from human telemetry to carry boundary speed between microsectors inside an evolutionary optimization of driver control KPIs, or that measures how that coupling changes the optimized result against an otherwise identical variant in which each microsector's entry speed is fixed at its mean fast-lap value. This thesis therefore adapts an established idea, the chained surrogate, to the optimization of sim-racing driver inputs and tests its effect by ablation. It claims no novelty for the physical coupling itself, for valuing exit speed in lap optimization, for chaining surrogates, for per-segment machine-learning time models or for diagnosing carried-over speed. Per-microsector feature selection follows from the chained surrogate, whose inputs must be ranked against its own targets, and it gives a descriptive, per-microsector view of importance from one pooled model, which responds to, but does not remove, the limitation stated by Hojaji et al. (2026).

  
  

  

# III. Methodology

## A. Research Design

This study follows a quantitative, computational experimental design. It builds a five-stage pipeline on human sim-racing telemetry: preprocessing of microsector data, performance stratification, feature selection, surrogate modelling and evolutionary optimization (Figure 3.1). The core experiment compares two fitness functions inside the same genetic algorithm (GA): a coupled fitness function, which passes the predicted exit speed of each microsector to the next microsector as its entry speed, and a microsector-independent fitness function, which does not. The surrogate model, the selected KPIs, the GA and its settings, the penalty term and the random seeds are shared by both, so differences between the optimized laps can be attributed to the coupling. Table 3.1 shows which sections address each specific objective. 

Figure 3.1. Framework of the study: baseline (Hojaji et al., 2026) and proposed pipeline. 

Table 3.1. Specific objectives and the sections that address them

|  |  |  |
| :-: | :-: | :-: |
| \*\*Specific objective\*\* | \*\*What is produced\*\* | \*\*Sections\*\* |
| 1\\. Identify the ten control KPIs and their importance per microsector | Selected KPI set; per-microsector importance table | III.C, III.E |
| 2\\. Develop and evaluate the chained XGBoost surrogate model | Surrogate model; MAE and R² on the test set, Fast-cluster laps, lap rollout and external set | III.B, III.F |
| 3\\. Compare the coupled and microsector-independent fitness functions | Re-scored lap times, overstatement gap, changed KPI targets, coaching targets | III.G, III.H |

The terms of Chapter II are used throughout. A microsector is one corner or one straight. Control KPIs are measures of the driver's inputs. Entry speed, exit speed and microsector time are state or outcome variables, because they result from those inputs, and they are never optimized directly. The following notation is used: n = 1, ..., 19 is the microsector index in driving order; sn is the vector of the K selected control KPIs in microsector n; ventry,n and vexit,n are the speeds at the start and end of microsector n; and Δtn is the time spent in microsector n.

## B. Data Sources

The study uses two datasets: a main dataset from Hojaji et al. (2024b), used to build and test the method, and an external test set recorded for this study, used only to check whether the trained surrogate model holds for new drivers, a newer version of the simulator and different hardware.

### 1\. Main Dataset

The main dataset is the segment-level behavioural dataset published as supplementary material with Hojaji et al. (2024b) under a Creative Commons CC BY 4.0 licence. It holds 826 laps from 166 drivers in Assetto Corsa Competizione (ACC), all driving the McLaren 720S GT3 at Brands Hatch, recorded between October 2022 and January 2023. All drivers used the same track, vehicle setup and game setup (Hojaji et al., 2024b). Each lap is divided into 19 microsectors: 9 corners and 10 straights, with the start/finish straight split into its start and end parts. For each microsector, the dataset gives its time, seven summary statistics (minimum, maximum, mean, start, end, change and standard deviation) for each telemetry channel, and eight driver-input KPIs: brake length, brake duration, trail-braking duration, throttle duration, throttle application speed, throttle release, peak steering value and time to peak steering. Because the speed at the start of each microsector equals the speed at the end of the previous one, entry and exit speeds are read directly from the speed channel. Drivers contributed between 1 and 8 laps each (median 5).

### 2\. External Test Set

Participants. Ten drivers are recruited, each recording 30 laps. To take part, a driver needs a steering wheel with pedals and a copy of ACC that runs version 1.10.4. Participation is voluntary, and drivers are identified in the data only by a code (D01 to D10).

Instruments. Each driver receives an instruction sheet, the car setup file and a driver form (Appendix A). The form records the driver's experience, hardware (wheel base, pedals, display and force-feedback settings) and a session check, and it includes a consent section. Hardware is recorded because force-feedback settings can change lap time and some steering measures (Murphy et al., 2026), and a limited field of view can affect perceived speed (Kemeny & Panerai, 2003).

Settings. Software and in-game settings are fixed for all drivers (Table 3.2). Hardware is not fixed, because drivers use their own rigs at home.

Table 3.2. Settings for the external test set

|  |  |
| :-: | :-: |
| \*\*Item\*\* | \*\*Setting\*\* |
| Simulator | Assetto Corsa Competizione v1.10.4 |
| Telemetry software | ACC built-in MoTeC logging; MoTeC i2 Pro 1.1 for analysis |
| Car | McLaren 720S GT3, default setup, sent to drivers as the setup file |
| Track | Brands Hatch |
| Assists | ABS 5, traction control 5, stability control off, auto clutch on |
| Track conditions | Clear weather, fixed grip state, track temperature 26 °C, time of day 12:00 PM, dynamic weather off |
| Session | Practice session, soft tyres, 20 L of fuel, fuel consumption rate 0x |
| Minimum hardware | Steering wheel with pedals |

Procedure. Each driver loads the setup file, applies the settings in Table 3.2 and drives 30 laps in a practice session. Telemetry is logged with ACC's built-in MoTeC logging (Vasilakos, 2019). Drivers upload the raw MoTeC files (.ld and .ldx) and the completed form to a shared Google Drive folder. The researchers then process all files with the same MoTeC i2 Pro workspace, maths channels and export settings as the main dataset, so that the same 19 microsectors and the same KPIs are produced.

These laps are never used for training, feature selection or tuning. Because they differ from the main dataset in simulator version, hardware and drivers, they show how far the surrogate model's accuracy carries over to new conditions.

### 3\. Scope of the Simulator Data

As discussed in Chapter II (Section B), the study does not claim that ACC telemetry is equivalent to real-car telemetry. The drivers, laps, fast reference and optimized targets all exist inside ACC, and every comparison is made between laps recorded in the same simulator with the same car and track. The results are therefore stated for competitive sim racing in ACC.

## C. Data Preprocessing

### 1\. Microsector Segmentation

Each lap is divided into M = 19 ordered microsectors following the segmentation of Hojaji et al. (2024b), with boundaries fixed by track distance so that every lap is divided at the same points. The external test laps are segmented with the same boundaries by the shared MoTeC workspace.

### 2\. Lap Filtering

In-laps, out-laps, standing starts and invalid laps are removed, including laps whose recorded lap time does not match the sum of their microsector times. Outlier laps are then removed when their lap time lies more than three standard deviations from the mean of all laps (|z| \> 3). The filter is applied to the main dataset and, separately, to the external test laps. The final numbers of drivers and laps are reported after filtering.

### 3\. Training and Test Split

The valid laps of the main dataset are split 70/30 into training and test sets by driver, so that no driver appears in both and laps are kept whole. Because laps are nested within drivers, a split by lap would let the model see the same driver in training and testing and would underestimate its error (Roberts et al., 2017; Kapoor & Narayanan, 2023). The test set is used only for the final evaluation of the surrogate model in Section F.

### 4\. Candidate Control KPIs

Only driver inputs are candidates. The pool consists of the eight KPIs computed in the dataset and eleven summary statistics of the driver-input channels for each microsector (Table 3.3). Channels that describe the car's response rather than the driver's input are excluded: speed, accelerations, lane deviation, understeer and oversteer, and ABS and traction-control activity. Entry speed and the microsector index are model inputs in Sections E and F, but they are not candidates and are never optimized.

Table 3.3. Candidate control KPIs per microsector

|  |  |
| :-: | :-: |
| \*\*Source\*\* | \*\*Candidates\*\* |
| KPIs in the dataset (8) | Brake length, brake duration, trail-braking duration, throttle duration, throttle application speed, throttle release, peak steering value, time to peak steering |
| Driver-input channel statistics (11) | Maximum and mean brake; maximum and mean throttle; share of the microsector at full throttle; maximum, mean and standard deviation of the absolute steering angle; steering reversal rate; lowest gear |

For the GA, every candidate is min–max scaled to \[0, 1\] using its minimum and maximum in each microsector over the training laps. The scaling parameters are kept so that optimized values can be decoded back to their original units.

### 5\. Consistency of the Measurements

Separately from validity, the study checks how consistent each control KPI is across a driver's laps. For each driver with at least two valid laps, the coefficient of variation (CV) of a KPI in microsector n is its standard deviation divided by its mean over that driver's laps. The CV is then averaged over drivers, giving one value per KPI and microsector. These values are reported in a table, and KPIs with low consistency are discussed as a limitation of the targets built on them.

## D. Performance Stratification

Following Hojaji et al. (2024b), K-Means clustering is applied to the lap times of all valid laps of the main dataset. The number of clusters k is chosen from k = 2 to 8 by the Elbow method and the Silhouette coefficient, and the laps are labelled by skill tier (for example Fast, Medium and Slow when k = 3). The fastest cluster serves as the Fast reference whatever the value of k. Only lap time is clustered, so labelling the test laps passes no KPI information into training.

The Fast reference is used in four places, and all Fast values used by the GA come from training laps only: (1) the Fast-cluster test laps on which the surrogate model is also evaluated (Section F); (2) the entry speed of microsector 1 and, for the independent fitness function, the entry speed of every microsector (Section G); (3) the median KPI changes between microsectors used by the penalty term (Section G); and (4) the KPI medians and interquartile ranges against which the optimized targets are reported (Sections G and H).

## E. Microsector-Level Feature Selection

This section addresses Specific Objective 1. All steps use the training laps only.

### 1\. Correlation Filter

Each candidate KPI's Pearson correlation with microsector time Δtn and with exit speed vexit,n is computed over all training rows. A candidate is removed when |r| \< 0.1 for both targets, the conventional threshold below which a correlation is negligible (Cohen, 1988).

### 2\. Screening Model and TreeSHAP Importance

A single screening XGBoost model (Chen & Guestrin, 2016) with default hyperparameters is fitted on all training rows. Its inputs are the remaining candidate KPIs, the entry speed ventry,n and the microsector index n, and its outputs are Δtn and vexit,n. Each training row is one microsector of one lap. This model is used only for ranking, so it is not tuned.

Importance is measured with TreeSHAP, which computes exact SHAP values for tree ensembles (Lundberg et al., 2020). For target y and KPI k, the importance in microsector n is the mean absolute SHAP value over the training rows of that microsector:

I(y)k,n = mean over rows in n of |φ(y)k|   (3.1)

Within each microsector, the importances of the candidate KPIs are normalized to sum to 1 for each target, and the two targets are averaged:

Ĩk,n = ½ \[ I(Δt)k,n / Σj I(Δt)j,n + I(v)k,n / Σj I(v)j,n \]   (3.2)

Entry speed and the microsector index are excluded from the sums, because they are not candidates. The overall importance of KPI k is the mean of Ĩk,n over the 19 microsectors, and the top K = 10 KPIs by overall importance form the set used by the surrogate model and the GA. K = 10 keeps parity with the ten KPIs per microsector of Hojaji et al. (2026). If fewer than ten candidates pass the correlation filter, all that pass are kept and K is set to their number.

### 3\. Reported Results

The study reports the selected KPIs with their overall importance, and a table of Ĩk,n for the selected KPIs in each of the 19 microsectors. Hojaji et al. (2026) computed feature importance globally and noted that reliable segment-specific estimation would require larger datasets. This study does not fit a separate model for each microsector. It pools all microsectors in one model, trained on about 15,700 rows before filtering and splitting, and reads per-microsector importance from it. The per-microsector table is therefore descriptive: it shows where the model relies on each KPI, not separate microsector models. SHAP values explain the model rather than causation, and correlated KPIs can share credit (Aas et al., 2021).

## F. Surrogate Model

This section addresses Specific Objective 2.

### 1\. Model

A single multi-output XGBoost regressor, shared by all microsectors, is trained on all training rows. Its inputs are the K selected control KPIs, the entry speed and the microsector index, and its outputs are the microsector time and exit speed:

(Δt̂n, v̂exit,n) = fML(sn, ventry,n, n)   (3.3)

During training, ventry,n is the recorded entry speed of each row. Gradient-boosted trees suit tabular data of this size (Chen & Guestrin, 2016), but they do not extrapolate beyond the range of their training data, which is why the GA keeps every gene within the training range (Section G).

### 2\. Hyperparameter Tuning

Hyperparameters are tuned by grid search inside 10-fold cross-validation on the training laps, grouped by driver so that each driver's laps fall in one fold. The grid covers the maximum tree depth (3, 5, 7), learning rate (0.03, 0.1), number of trees (200, 500, 1,000), row subsampling (0.8, 1.0) and minimum child weight (1, 5). Each setting is scored by the mean absolute error (MAE) of the two targets, each divided by that target's standard deviation in the training folds so that seconds and kilometres per hour are weighted equally. The model is then refit on all training laps with the best setting.

### 3\. Evaluation on the Test Set

The refitted model is evaluated once on the test set. MAE and the coefficient of determination (R²) are reported for Δtn and vexit,n, over all test laps and over the Fast-cluster test laps, and per microsector.

### 4\. Lap Rollout

Inside the coupled fitness function, the surrogate model receives its own predicted exit speeds rather than recorded ones. Errors can then compound along the lap (Venkatraman et al., 2015), and the model faces inputs that differ from those it was trained on (Spyromitros-Xioufis et al., 2016). Each test lap is therefore also rolled out through the chain. Starting from the lap's recorded entry speed at microsector 1, the predicted exit speed of each microsector is used as the entry speed of the next:

v̂entry,1 = ventry,1,   v̂entry,n+1 = v̂exit,n,   T̂ = Σn=119 Δt̂n   (3.4)

The predicted lap time T̂ is compared with the recorded lap time, and the predicted boundary speeds with the recorded ones. The study reports the MAE and R² of lap time and the MAE of speed at each boundary. The MAE of rolled-out lap time on the test set, written ε, is the smallest difference in lap time that the comparison in Section H treats as meaningful.

### 5\. External Evaluation

After the model is fixed, it is evaluated once on the external test set with the same metrics as above (MAE and R² per microsector, and the lap rollout). Results are reported for each driver and pooled. The share of external rows in which any input lies outside its training range is also reported, because the model is least reliable there.

## G. Genetic Algorithm and Fitness Functions

This section and the next address Specific Objective 3.

### 1\. Genetic Algorithm

The evolutionary search reuses the GA of Hojaji et al. (2026) without modification, so that, apart from the gene set and the initialization range (Section G.2), the fitness function is the only component that differs from the baseline (Table 3.4).

Table 3.4. GA settings, taken from Hojaji et al. (2026)

|  |  |
| :-: | :-: |
| \*\*Setting\*\* | \*\*Value\*\* |
| Population size | 120 |
| Generations | 200 |
| Selection | Tournament, size 3 |
| Elitism | Two best individuals kept each generation |
| Crossover | Two-point, probability 0.8 |
| Mutation | Gaussian, standard deviation 0.05, applied to each gene with probability 0.15 |
| Penalty weight λ | 0.1 |

Hojaji et al. (2026) give the mutation rate without saying whether it applies per individual or per gene; this study reads it as per gene.

### 2\. Encoding and Initialization

Each chromosome holds the K selected control KPIs for each of the 19 microsectors, giving 19 × K genes (190 for K = 10). Genes are min–max scaled to \[0, 1\] using the training ranges (Section C.4), so a mutation standard deviation of 0.05 is 5% of each KPI's training range. Each gene is initialized uniformly at random within \[0, 1\], and mutated genes are clipped to \[0, 1\]. The search therefore stays within the KPI values observed in the training laps, where the surrogate model can be trusted (Wang et al., 2019). Because initialization uses the training ranges, the optimizer and its settings are identical to the baseline, but the initialization range is not.

### 3\. Coupled Fitness Function

Each individual is decoded to original units and passed through the surrogate model one microsector at a time. The entry speed of microsector 1 is fixed at the mean entry speed of the Fast-cluster training laps, v̄Fastentry,1, so that improvements come from driver inputs rather than a faster start. The predicted exit speed of each microsector becomes the entry speed of the next:

ventry,1 = v̄Fastentry,1,   (Δt̂n, v̂exit,n) = fML(sn, ventry,n, n),   ventry,n+1 = v̂exit,n   (3.5)

Tcoup = Σn=119 Δt̂n,   Fitnesscoup = Tcoup + λP,   λ = 0.1   (3.6)

The GA minimizes the fitness. λ is taken from Hojaji et al. (2026) without tuning; the baseline gives no rationale for its value and tests no other. The 90–105% clamp of the baseline is not applied, because the surrogate model replaces the time formula it bounded, and both fitness functions are treated the same way.

### 4\. Penalty Term

Hojaji et al. (2026) describe three penalties, against sudden changes in a KPI between consecutive microsectors, large gradients within a microsector and KPI values beyond physical thresholds, but do not report their formulas or thresholds. P is therefore rebuilt from that description. In this encoding, each microsector holds a single value per KPI, so there is no profile within a microsector on which a gradient could be measured, and genes are already clipped to the training range, so a threshold term at that range would always be zero. Only the transition penalty is kept.

A raw difference between neighbouring microsectors would penalize normal patterns, such as braking that is near zero on a straight and large in the corner that follows. The penalty therefore measures how far a candidate's change in each KPI departs from the change seen in fast laps:

P = Σn=118 Σk=1K \[ (gn+1,k − gn,k) − mn,k \]2   (3.7)

where gn,k is the scaled value of KPI k in microsector n and mn,k is the median of the same change over the Fast-cluster training laps. P is zero when a candidate moves from one microsector to the next as fast laps do. Both fitness functions use the same P.

### 5\. Microsector-Independent Fitness Function

The comparison variant uses the same surrogate model, KPIs, P and λ, but does not chain the microsectors. Each microsector's entry speed is fixed at the mean entry speed of the Fast-cluster training laps in that microsector, and the predicted exit speeds are not used:

Δt̂n = fML,Δt(sn, v̄Fastentry,n, n),   Tind = Σn=119 Δt̂n,   Fitnessind = Tind + λP   (3.8)

This keeps the structure of the baseline, in which each microsector is scored on its own, while sharing every other component with the coupled variant.

### 6\. Lap Closure

Lap closure is not enforced: the last microsector's predicted exit speed is not required to match the fixed entry speed of the first. This is treated as a simplification, and the gap v̂exit,19 − v̄Fastentry,1 is reported for each optimized lap.

### 7\. Output: Coaching Targets

The best individual of each run is decoded to original units. Each optimized value is reported as a difference from the median of that KPI in that microsector over the Fast-cluster training laps, and the difference is phrased as a coaching instruction, for example "microsector 7: hold trail braking 0.2 s longer than the fast-lap median". The targets are judged only by the surrogate model; they are not driven in ACC.

## H. Experimental Comparison and Statistical Analysis

### 1\. Runs

Each fitness function is run with the same 30 random seeds, giving 60 runs. A seed fixes the initial population and the random operators, so each pair of runs starts from the same population and differs only in the fitness function. The best fitness in each generation is recorded, and its median and interquartile range across seeds are plotted to show that the search levels off before generation 200.

### 2\. Re-scoring

The two variants report lap times on different scales, because only the coupled variant chains entry speeds. The best lap of every run is therefore re-scored by the chained surrogate model (Equations 3.5 and 3.6, without the penalty), which serves as a common judge whose error is known from the lap rollout (Section F.4). For each independent run, the overstatement gap is the variant's own predicted lap time minus its chained lap time; it shows how much microsector-independent scoring over- or understates a lap.

### 3\. Lap-Time Comparison

For each seed, the paired difference in re-scored lap time between the independent and coupled variants is computed. The 30 differences are tested with a two-sided Wilcoxon signed-rank test at α = 0.05, the usual test for paired comparisons of evolutionary algorithm variants over seeds (Derrac et al., 2011), and the matched-pairs rank-biserial correlation is reported as the effect size (Kerby, 2014). A difference is treated as meaningful only when it is statistically significant and its median is larger than ε, the rollout lap-time error. Because the coupled variant optimizes the same chained score that judges both variants, a lower re-scored lap time for it is expected. The comparison therefore centres on the size of the difference relative to ε, on the overstatement gap, and on how the targets change.

### 4\. Target Comparison

To determine how coupling changes the recommended targets, the best lap of each run is decoded to KPI units. For each of the 19 × K genes (190 for K = 10), the paired difference between the coupled and independent best laps is computed across the 30 seeds and tested with a two-sided Wilcoxon signed-rank test. The p-values are adjusted with the Holm method across these tests (Holm, 1979). A target is reported as changed when its adjusted p-value is below 0.05, together with its median difference and matched-pairs rank-biserial correlation (Kerby, 2014). Median differences, divided by the interquartile range of that KPI over Fast-cluster training laps in that microsector, are shown as a heat map of microsectors by KPIs, and the number of changed targets in each microsector is reported.

## I. Tools and Implementation

The pipeline is implemented in Python 3. Data handling uses pandas and NumPy; clustering, grouped cross-validation and error metrics use scikit-learn (Pedregosa et al., 2011); the surrogate and screening models use the xgboost library (Chen & Guestrin, 2016); importance is computed with the shap library's TreeSHAP explainer (Lundberg et al., 2020); the GA is built with DEAP (Fortin et al., 2012); and statistical tests use SciPy and statsmodels. External laps are exported with MoTeC i2 Pro 1.1. Library versions are recorded in a requirements file, all random seeds are fixed, and the code is kept in the team's version-controlled repository. 

## J. Ethical Considerations

The main dataset is publicly available under a CC BY 4.0 licence and is cited as required. For the external test set, participation is voluntary, and each driver gives consent through the consent section of the driver form before recording. Drivers may withdraw before their laps are analysed. The form collects only what the study needs, and drivers are identified in all files and results by a code. Raw files and forms are stored in a Google Drive folder that only the researchers can access, and they are used only for this study. Recording takes place on the driver's own equipment at home and involves no activity beyond normal sim racing.

# IV. Presentation, Analysis, and Interpretation of Data

# V. Summary, Conclusions, and Recommendations  


# Driver Form  

# Appendix 1: Driver Form (sim racing telemetry study)

Fill this in after your session and upload it with your MoTeC files.

## 1\. About you

1\. Participant ID (given to you by the researcher): \_\_\_\_\_\_

2\. Age: \_\_\_\_\_\_

3\. Country: \_\_\_\_\_\_

4\. How long have you been sim racing? ( ) Less than 6 months ( ) 6 to 12 months ( ) 1 to 3 years ( ) More than 3 years

5\. Roughly how many hours a week do you sim race? \_\_\_\_\_\_

6\. Hours driven in Assetto Corsa Competizione (from Steam): \_\_\_\_\_\_

7\. Have you driven the McLaren 720S GT3 at Brands Hatch before? ( ) Never ( ) A few times ( ) Often

8\. Do you race competitively (online leagues or esports)? ( ) No ( ) Yes, at what level: \_\_\_\_\_\_

9\. Real-world driving: ( ) No licence ( ) Road licence ( ) Track days or karting ( ) Racing licence

## 2\. Your setup

10\. Wheel base (brand and model): \_\_\_\_\_\_

11\. Pedals (brand and model): \_\_\_\_\_\_

12\. Brake pedal type: ( ) Potentiometer ( ) Load cell ( ) Hydraulic ( ) Not sure

13\. Wheel rotation set in your wheel software (degrees): \_\_\_\_\_\_

14\. Force feedback strength (in-game and in your wheel software): \_\_\_\_\_\_

15\. Shifting: ( ) Paddles ( ) H-shifter or sequential shifter

16\. Display: ( ) Monitor ( ) Triple monitors ( ) TV ( ) VR headset. Size (inches): \_\_\_\_\_\_

17\. Seating: ( ) Cockpit or rig ( ) Desk chair ( ) Other: \_\_\_\_\_\_

18\. Motion platform or bass shakers? ( ) No ( ) Yes: \_\_\_\_\_\_

  

## 3\. Session check

19\. Did you use the setup file and settings from the instruction sheet? ( ) Yes ( ) No, what changed: \_\_\_\_\_\_

20\. Please attach screenshots of the in-game Assists and Session settings screens.

21\. Number of warm-up laps driven: \_\_\_\_\_\_ Number of recorded laps driven: \_\_\_\_\_\_

22\. Did you drive the whole session yourself? ( ) Yes ( ) No

23\. Did you feel any dizziness, nausea or discomfort during the session? ( ) No ( ) Yes, a little ( ) Yes, a lot

24\. Did anything go wrong (crash, disconnect, game freeze, interruption)? ( ) No ( ) Yes: \_\_\_\_\_\_

  

## 4\. Consent

25\. I confirm that I gave informed consent before the session and agree to my anonymised telemetry being used for research. ( ) Yes

  
  

