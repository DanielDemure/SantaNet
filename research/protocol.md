# SantaNet research protocol

**Public draft 0.1 · December 2026 · Daniel Demure**  
[Project overview](../README.md) · [Discuss the design](https://github.com/DanielDemure/SantaNet/issues)

This is a proposal for a six-month pilot. Hardware, collaboration and resources are still to be arranged. No trials have been run. Hypotheses, sample sizes and thresholds are provisional. A dated preregistration would precede scored data collection.

## What would count as learning?

**The decisive trial happens after the teacher has gone and the other robots can no longer supply an answer.**

### Prior evidence and the open question

Research on embodied imitation with e-puck robots examined how movements can pass between physical agents [2]. In simulated environments, researchers have shown that trained agents can observe an expert and later recall useful navigation information [3]. These studies motivate a narrower question for an accessible bipedal platform.

Can an observer remember a relationship between two visible symbols, apply it after the scene changes and transmit it to another observer? SantaNet would compare that process with the simpler alternative of reading another robot’s written record.

### Predictions to register before evaluation

| Test | Prediction | What would weaken it |
| --- | --- | --- |
| H1 · Primary | Observation alone improves solo accuracy over individual experience alone. | The advantage disappears when the teacher leaves or the target changes position. |
| H2 · Secondary | A shared record improves recall when visibility is poor. | Learners perform equally well with the record disabled in the same scenes. |
| H3 · Exploratory | A learner can pass the convention to a newcomer without the founding teacher. | The advantage vanishes after one handover or depends on a surviving shared log. |

### What changes inside a robot

To test whether matching the right peer action matters, a simulation control will shuffle cue labels across demonstrations while keeping the observed paths identical. If the gain persists, the proposed explanation needs revision.

The first implementation updates an individual record of observed cue–bay pairs. The walking controller and perception model remain fixed. This is a test of acquiring and reusing task information through a designed mechanism. It cannot establish that the robots invented imitation, gained consciousness or learned a new gait.

> A robot that simply walks behind another may look convincing on video. It earns no credit until it makes its own choice in a rearranged scene.

## Why five Microducks?

**Five bodies let a teacher, two independent observers, a control and a newcomer occupy the same scene within one run.**

| Role in the first run | What the robot does |
| --- | --- |
| A   /   Emmet | Knows the current rule. Demonstrates the destination of each parcel cue once and then leaves the test area. |
| B   /   Bob | Observes A from one angle. Takes a private test and later demonstrates the same cues to E without seeing the answers. |
| C   /   Mario | Observes A independently from a second angle. Provides a second measure of visibility and first-generation transfer. |
| D   /   Felix | Receives the same cue timing with social inputs blocked. Takes a solo test to expose unintended information leaks. |
| E   /   Manny | Starts with clean memory and no access to A. Enters after A leaves, observes B and takes a private transfer test. |

The names help readers follow a replay. Hardware assignments rotate across runs. All five use the same decision code and initial settings, apart from the information required by their assigned roles. There are no character prompts in scored trials.

### What the extra bodies buy

A pair is enough to test copying. The full team adds two simultaneous viewpoints, an uninformed control and a second transmission step without reusing a teacher’s physical device as the newcomer. This exposes real camera occlusion, device variation and network contention within the same session.

In later rounds, each robot can become a demonstrator. We can then change who is present while keeping the team size fixed. Five robots still constitute one fleet. Repeated trials estimate variation within this setup, with limited evidence about other fleets.

### If only some units are available at first

One robot would support calibration and recorded demonstrations. Two would support live transfer. With three we could test a short chain. The full five-role comparison would wait for all units. We would label reduced trials separately.

## Separate seeing from being told

**Four conditions vary two information channels. Every learner keeps its own private memory throughout an episode.**

| Condition | See peer actions | Read team log | During acquisition |
| --- | --- | --- | --- |
| I   Individual | No | No | Cue and arena only |
| O   Observation | Yes | No | Peer movement and arrival |
| M   Memory | No | Yes | Structured demonstration records |
| OM   Combined | Yes | Yes | Both sources, same time budget |

The conditions apply to B and C. D is always isolated. A follows the same script. E receives only B’s physical demonstration in every condition. Each matched set repeats one scenario under all four conditions, in random order, with fresh storage and no feedback between runs.

### A worked example

The three parcel cues are a star, a moon and a tree. The bays bear a circle, a square and a triangle. A random permutation pairs them. Suppose the star goes to the triangle. A approaches the triangle on the left. When Bob is tested, the triangle is on the right. Walking left would fail even if Bob perfectly copied the original path.

The test position is random. Some targets will stay in place by chance. We will report moved-target trials separately and compare against a baseline that always revisits the demonstrated location.

### Keep the comparison fair

During acquisition, all learners receive a cue and a view of the bay markers. Only O and OM receive tracks of the demonstrator extracted from their own camera frames. I and M receive no raw images containing the peer. The log supplies the cue, the bay actually reached and a timestamp, without the hidden rule or a correctness label.

The same lookup routine binds a cue to the most recent valid arrival available in the permitted channels. Duplicate events count once. Unresolved conflicts trigger a seeded uniform choice, as does a missing association. We log every fallback.

> At test time the peer feed and team log are closed for everyone. Only the learner’s private record and the current scene remain available.

## From demonstration to handover

**Each run produces two first-generation scores, an isolation check and one second-generation score.**

| Step | Operator and software procedure |
| --- | --- |
| 01   Reset | Clear all task state. Randomise the cue mapping, bay locations, demonstration order and probe cue. Assign devices using a balanced rotation. Verify empty stores. |
| 02   Expose | Show one parcel cue at a time. A visits its designated bay. B and C receive only their allowed inputs. D stays isolated and E stays offline. Record missed detections. |
| 03   Delay | Remove A, close the log and wait 60 seconds. Move the bay markers using a random permutation independent of the cue mapping. Keep the floor and lighting fixed. |
| 04   Probe | Test B, C and D separately in random order from the same start. Each sees one preselected cue, identical across the three tests. Hide prior choices and give no feedback. |
| 05   Relay | B demonstrates all three cues to E from its retained state, even if B failed its probe. Remove B and reshuffle the bays. Test E alone after the same delay on the same probe cue. |
| 06   Audit | Seal the run log. Compare declared choices with physical arrivals using an independent overhead recording. Flag interventions before revealing the correct answer. |

### Scoring rule

A success requires the robot to enter the correct marked zone first and stay for two seconds within a provisional 45-second window. A wrong first entry, timeout, fall or operator rescue scores zero. Pilot trials will determine workable zone sizes and timing before the protocol is frozen.

We also record the intended bay before motion. If decisions improve but arrivals do not, the discrepancy points to perception or movement limits. Uniform random choice has a one-in-three chance of selecting the right bay, while execution failures can reduce arrival success further.

*Boundary cases, such as a foot touching two zones, will use a single tracked torso centre and fixed floor coordinates. The scorer sees coded device IDs and no condition labels.*

## What survives when the team changes?

**The controlled trial isolates a single transfer. A second, exploratory study asks whether a convention can outlive every founding agent.**

### A rolling team of five

Start with a fixed mapping learned by the group. Every three rounds, replace the longest-serving agent with a fresh process on the same body. Wipe its private records, identifiers and partner history. After five replacements, all founders are gone. Keep physical calibration separate from task memory.

Run matched simulated chains with the team log disabled, enabled or cleared at each replacement. Compare them with a stable team and an entirely reset group. Keep cue frequencies, demonstrations and time budgets equal. Probe each newcomer privately before and after exposure.

### Three disturbances to test separately

| Change | Measurement and interpretation |
| --- | --- |
| New information | Reverse two cue assignments halfway through a separate chain. Count demonstrations until the group makes four correct choices in five consecutive probes. Record chains that never recover. |
| Unreliable peer | In simulation, introduce errors into one peer’s demonstrations, then switch the error source. Measure whether observers adjust reliance on recent evidence or merely favour one identifier. |
| Temporary absence | Remove a frequent demonstrator for one round. Compare completion and role redistribution with a random removal. Restore the original team and check whether the pattern persists. |

### A stricter test of spontaneous roles

In a separate free-choice simulation, give all five the same tools and reward for covering three stations quickly without duplicating visits. Log who scouts, signals or waits. Compare role consistency across shuffled starting positions and device identities with random assignment and a fixed rotation.

Persisting information would support transmission. A claim of cumulative improvement would additionally require gains over successive generations beyond equally practised solo and stable-team controls. This pilot treats that as a future question.

## Keep the observer honest

**A local supervisor manages timing and safety. Each agent makes its own choice from a restricted view of the world.**

### The existing platform

Pollen Robotics documents a camera-equipped biped, a runtime for executing learned policies and a separate training environment using MuJoCo, PPO and ONNX export [1, 4, 5]. Its documentation also describes local network control [6]. The first milestone is to verify those interfaces on the supplied revision.

The published simulator examples include smaller groups [4]. A five-agent experiment, observation filters and the scoring system require project engineering. A discrete simulator can test the protocol before running a shared physics scene.

### Proposed software boundaries

| Component | Information it can access |
| --- | --- |
| Trial generator | Creates sealed answers and schedules. Sends the mapping only to A. The scorer receives the key after actions are committed. |
| Robot adapter | Reads its assigned camera, detects visible markers and peer motion, and issues bounded commands. It has no access to the overhead scoring feed. |
| Agent process | Stores private observations, selected actions and their source. Optional partner history stays off during the primary study. A fresh process starts each run. |
| Shared record | Accepts only observed arrivals during exposure. Per-agent permissions, read receipts and timed closure make access auditable. |
| GAIA supervisor | Schedules trials, logs health and permits stops. No hints, route selection or answer correction. A human operator retains final control. |

A separate bay detector on A records its actual arrival for the team log. It cannot read the scoring key. Fixed cue windows, independent random streams and a common start signal prevent route duration or random seeds from revealing the rule.

### A reproducible baseline

The reference release would use transparent task logic available to outside researchers. My existing agent infrastructure can be connected through adapters later. Proprietary memory services, paid model APIs and personality prompts would not be required to reproduce the baseline.

## How we would judge the result

**The primary estimate is the change in solo arrival success when learners can watch a peer, with shared memory disabled.**

### Unit of analysis and scale

Average B and C’s binary scores within each run. Within each matched set subtract the individual condition score from the observation condition score. Report the mean paired difference in percentage points, the underlying counts and a 95% interval by resampling whole matched sets. Never count camera frames as trials.

Target 200 independent simulated scenario sets, or 800 runs. Plan 12 physical sets, or 48 runs, spread across at least six test days. At 15 minutes per run this is about 12 hours of scored operation, before resets, calibration and charging. Time the first pilot runs and revise the plan publicly before collecting scored data.

### Precision and limitations

For planning, a paired standard deviation of 0.40 would give an approximate 95% half-width of 6 percentage points in simulation and 25 points on hardware using a small-sample t multiplier. These are assumptions. Physical results are feasibility estimates and may be too imprecise to resolve even meaningful effects.

Show every physical pair, a paired t interval alongside the bootstrap, and results leaving out one test day at a time. Shared hardware and sessions limit independence. Report physical and simulated results separately. An interval spanning zero leaves the direction uncertain.

### Secondary comparisons and failure handling

Estimate the log effect (M minus I), the added value of observation with a log (OM minus M) and their interaction, (OM minus M) minus (O minus I). Report E’s accuracy by source condition, including B’s failed demonstrations. Treat these comparisons as exploratory.

Keep failures after launch in the denominator. Repeat only pre-launch setup faults, logging the reason. If the scoring record is lost, flag the outcome as missing and report both failure and success bounds. Publish deviations and a complete run ledger.

> Audit trigger   /   If D exceeds the simulated 99th percentile of matched random performance, pause interpretation and inspect the input channels for leakage.

## Proposed releases and safeguards

| Release | Contents |
| --- | --- |
| Code and protocol | Scenario generator, channel filters, scoring scripts, pinned versions, test fixtures and a one-command example. Include an installation guide and known limitations. |
| Hugging Face dataset | Separate simulated and physical splits. One row per decision with run, device alias, condition, cue, visible events, log reads, chosen bay, arrival, time and failure code. Include a dataset card [7]. |
| Replay Space | A lightweight, read-only viewer for selected runs [8]. Toggle the learner view and evaluator view to see why a choice succeeded or failed. Supply a local version if hosting is unavailable. |
| Partner report | A results brief, reproducible defect reports, an annotated demonstration and a short public explanation of what the evidence supports and what remains uncertain. |

### Human in Command

Use a supervised, level, enclosed floor with soft boundaries and separated movement lanes. Only one robot moves at a time in the primary trial. Test stop controls and loss-of-link behaviour before each session. Stop on instability, unsafe separation, unusual heat or low charge. Simulate battery warnings instead of exhausting cells.

### Privacy, ownership and independence

Disable audio capture. Frame cameras inside the test area, exclude bystanders and store raw recordings locally with restricted access. Delete raw footage within 30 days of scoring unless a separately reviewed, sanitised clip is retained for release. Publish derived events by default.

Proposed licences are Apache-2.0 for original code and CC BY 4.0 for publishable data, subject to rights review. Each party retains prior work. Disclose sponsorship, seek approval for brand use and offer ten business days for factual and privacy review. Sponsors would have no veto over findings.

## References

[1   Pollen Robotics  /  Microduck product and European pricing](https://store.pollen-robotics.com/products/microduck) — Hardware, included controller and reference price. Regional pricing may change.

[2   On embodied memetic evolution and the emergence of behavioural traditions in Robots](https://uwe-repository.worktribe.com/output/961030) — University of the West of England repository. Earlier work on physical imitation in robot groups.

[3   Learning few-shot imitation as cultural transmission](https://www.nature.com/articles/s41467-023-42875-2) — Nature Communications (2023). DOI 10.1038/s41467-023-42875-2. Imitation and recall in simulation.

[4   Pollen Robotics  /  Microduck runtime and simulation](https://github.com/pollen-robotics/microduck) — Robot software, control interfaces and simulation entry points.

[5   Pollen Robotics  /  Microduck reinforcement learning](https://github.com/pollen-robotics/microduck_rl) — Training environment and deployment workflow for locomotion policies.

[6   Pollen Robotics  /  Local network control](https://github.com/pollen-robotics/microduck/blob/main/docs/robot/udp-pad.md) — Local gamepad interface. Verify against the version shipped with the robots.

[7   Hugging Face  /  Dataset cards](https://huggingface.co/docs/hub/en/datasets-cards) — Documentation for dataset scope, metadata, licensing and limitations.

[8   Hugging Face  /  Spaces](https://huggingface.co/docs/hub/spaces) — Hosting options for a public replay application.
