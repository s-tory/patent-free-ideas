# 0002: Cerebellum-Like Learning Device of Spiking Neurons and MRAM, Trained by Error Diffusion (ED)

- **ID**: 0002
- **Published**: 2026-12-04 (1st edition)
- **Revised**: 2026-12-08 (2nd edition; the changes are listed under "Revision history" at the end)
- **Conceived**: 2026-12-04
- **Fields**: Neuromorphic hardware (G06N 3/063, G06N 3/049) / magnetoresistive memory (MRAM, magnetic tunnel junctions) / adaptive motor control of robots
- **License**: [CC0 1.0 Universal](https://creativecommons.org/publicdomain/zero/1.0/) (public domain)
- **日本語**: [README.md](./README.md) / **简体中文**: [README_CN.md](./README_CN.md)

> This document is a defensive publication. Its purpose is to place the technical concepts below into the public domain as prior art. Anyone may make, sell, modify, and use them freely without permission or attribution. Examiners and applicants may cite every configuration, method, and variant described here as prior art.

## Representative drawing

![Representative drawing](./figure.svg)

FIG. 1: the whole cerebellum-like learning device 1. Expansion layer 20, in which every input is duplicated into an excitatory/inhibitory pair, spreads the signals from input unit 10 and passes them to output units 30, one per microzone. All synapses sit in MTJ cells 110 of synapse array 100. Error generator 140 splits the difference between output and target into a positive error d+ and a negative error d−, and broadcasts them over positive error line 120a and negative error line 120b to every cell in every layer at once. There is no backward wiring (no transposed weights). FIG. 2: synapse cell 110. Only when three signals coincide, the presynaptic spike, the pulse from the postsynaptic toggle detector 131, and a pulse on the error line, is MTJ 111 stochastically written. The drawing shows the potentiation type (writes toward the set side). In the depression type (writes toward the reset side), the rows that error lines 120a and 120b are wired to are swapped, and the write direction is reversed.

## Summary

Isamu Kaneko's Error Diffusion learning method (ED method, published 1999) splits neurons into excitatory and inhibitory ones, and broadcasts the output error to every layer at once as two "amine concentrations": an amount to raise the output, d+, and an amount to lower it, d−. The type of a synapse's presynaptic neuron decides whether the synapse listens to d+ or to d−, and the synapse changes its weight from that value and quantities local to its two neurons.

This publication puts the ED method on a crossbar of magnetic tunnel junctions (MTJs) and stochastic spiking neurons, as an adaptive controller that works like a robot's cerebellum. Five points:

1. **Two error lines are enough.** The error line a synapse listens to is fixed by the type of its presynaptic neuron, that is, by its row. Wire the d+ line and the d− line each to rows of a fixed type, and no selection circuit and no backward wiring are needed.
2. **No signed weights are needed.** In the ED method, the sign of a weight is fixed by the pair of neuron types, so a cell stores only the magnitude. The sign comes from the summing column the cell feeds (add for same type, subtract for different type). This fits MTJs, whose conductance can only be positive.
3. **Writes can be one-directional, in either of two directions.** In the original ED method the magnitude of a weight only grows. We call this the **potentiation type** (write only toward the set side, return by thermal relaxation). Under the sign constraint, *reducing* a weight can also move the output in the same direction. Swap the rows that d+ and d− are wired to, and you get the **depression type**, which writes only toward the reset side (derived). The depression type goes in the same direction as long-term depression (LTD), which actually occurs at cerebellar parallel-fiber–Purkinje-cell synapses.
4. **The derivative comes from the toggles of a stochastic neuron.** For a stochastic neuron whose probability p of outputting 1 is a sigmoid of its input, the probability that two independent observations differ is 2p(1−p), which is proportional to the sigmoid derivative p(1−p) (derived). So the event "the output changed" can stand in for f′ in the learning rule. The outputs of the previous layer are held between the two observations.
5. **The wiring fixes the direction of an update; probability sets only its size.** The three events (error, presynaptic spike, postsynaptic toggle) are not independent of each other. So the expected update does not exactly equal the ED update, and the deviation grows with the weight. But the direction of each write is fixed by wiring, so only the size of the update deviates, never its direction (derived).

## Background

- **ED method**: a supervised learning method for layered neural networks that Isamu Kaneko published on his own web page on 1999-07-12. He considered error backpropagation (BP), in which the error flows backward along axons, unnatural for real nervous systems, and proposed instead that the error spreads everywhere at once by the diffusion of extracellular amines (dopamine and others). His explanation is that once neurons are split into excitatory and inhibitory ones at the cell level, the direction in which each weight must change to raise or lower the output is fixed locally and uniquely ([Isamu Kaneko, "Sample programs of the error diffusion learning method" (in Japanese), Wayback Machine capture of 2000-03-06](https://web.archive.org/web/20000306212433/http://village.infoweb.ne.jp/~fwhz9346/ed.htm)).
- **Properties of the ED method (measurements in the original, Kaneko 1999)**: on XOR with 2 hidden units, ED took 339.75 steps on average (37 of 100 runs cut off) and BP with momentum 172.66 steps (7 cut off). With 512 hidden units, ED took 4.47 steps and BP converged in none of the 100 runs. On handwritten digits (16×16 binary images, trained on 1000 characters, tested on another 1000), ED reached 93.14% with 512 hidden units and BP 95.40% with 64, so ED generalizes worse than BP. All conditions are as in the original (averages over different initial weights, update after every pattern). The property that **more hidden units means faster convergence** is what we take to suit the cerebellum, which has very many neurons (the proposer's interpretation).
- **Limit of the ED method**: it handles only networks with a single output. With several outputs, one independent network is placed per output ([Fujita 2025, arXiv:2504.14814](https://arxiv.org/abs/2504.14814), Sections 3.4–3.5).
- **Direction of cerebellar learning**: Marr (1969) predicted that Purkinje-cell synapses where parallel fibers and climbing fibers act together are **strengthened**. Albus (1971) predicted the opposite, that they are **weakened**. In 1982, Masao Ito and colleagues showed that stimulating climbing fibers together with parallel fibers weakens parallel-fiber–Purkinje-cell transmission for a long time, that is, long-term depression (LTD) (Ito, Sakurai, Tongroach 1982, [PubMed 7097592](https://pubmed.ncbi.nlm.nih.gov/7097592/)). For all three, only the bibliographic records were checked; the papers themselves were not read.
- **Hardware side**: there is work that uses MTJs as stochastic binary synapses rewritten stochastically by the timing correlation of pre- and postsynaptic spikes ([Srinivasan, Sengupta, Roy 2016](https://www.nature.com/articles/srep29545), simulation). There is also an experiment that built p-bits (probabilistic bits fluctuating between 0 and 1) from stochastic MTJs made by modifying commercial MRAM technology, and ran them at room temperature ([Borders et al. 2019](https://www.nature.com/articles/s41586-019-1557-9)).
- **Learning rules without backward wiring**: Direct Feedback Alignment (DFA, [Nøkland 2016](https://arxiv.org/abs/1609.01596)) sends the output error directly to each hidden layer through fixed random matrices, and it has been used for online adaptation on RRAM crossbars ([Bhattacharjee et al. 2025](https://arxiv.org/abs/2502.06736), simulation).

## Problems addressed

1. Doing BP on a crossbar needs reads through the transposed weights and backward wiring, which cost area and power.
2. MTJ conductance can only be positive, so signed weights need tricks such as a differential pair of cells.
3. Using MTJs stably as multi-level cells is hard, so a way to train with binary cells is needed.
4. In spiking neurons, the activation derivative f′ needed by the learning rule is hard to obtain locally.
5. A small motor controller that keeps adapting online and can sit near a robot joint is wanted.

## Differences from prior art

| Prior art | Content | Difference from this publication |
| :--- | :--- | :--- |
| [Isamu Kaneko, ED method (1999)](https://web.archive.org/web/20000306212433/http://village.infoweb.ne.jp/~fwhz9346/ed.htm) | Excitatory/inhibitory pairs, diffusion of d+ and d− to all layers, sign-constrained weights. Software sample programs | No hardware implementation, no MTJ, no spiking version, no mapping to the cerebellum, no learning in the direction that reduces weights (depression type). The place the original suggests ED is used is the prefrontal cortex, closely tied to the reward system |
| [Fujita 2025](https://arxiv.org/abs/2504.14814) | Formulation and evaluation of the ED method; the single-output limit and the extension with one network per output | Software only. No hardware |
| [Nøkland 2016 (DFA)](https://arxiv.org/abs/1609.01596) | Sends the output error directly to each hidden layer through fixed random matrices | The error is a vector and each layer needs a product with a random matrix. Here the error is broadcast on two scalar lines, with no matrix product |
| [Bhattacharjee et al. 2025](https://arxiv.org/abs/2502.06736) | Online adaptation with DFA on RRAM crossbars | Same aim of removing transposed reads. The error is a vector and the device is RRAM |
| [Payvand et al. 2020](https://arxiv.org/abs/2011.10852) | A learning rule and circuit design for memristive crossbars that updates multilayer SNNs ternarily only when a local error appears | The error is a per-layer local error, not a broadcast to all layers |
| [Srinivasan et al. 2016](https://www.nature.com/articles/srep29545) | Stochastic binary MTJ synapses rewritten stochastically by spike timing correlation (STDP) | Unsupervised STDP. No error signal |
| [Borders et al. 2019](https://www.nature.com/articles/s41586-019-1557-9) | Room-temperature experiment with p-bits made of stochastic MTJs | Used for optimization and sampling, not tied to a learning rule |
| [Clark, Abbott, Chung 2021 (GEVB)](https://arxiv.org/abs/2106.04089) | A three-factor rule on networks with nonnegative weights past the first layer, updating each weight by the inner product of the presynaptic activation and a globally broadcast error vector; shows the update sign matches the gradient | The closest as an algorithm. The error is a vector, not ED's two lines d+/d− with excitatory/inhibitory pairs. No hardware |
| [US8892487B2 (IBM, priority 2010-12-30)](https://patents.google.com/patent/US8892487B2/en) | Electronic synapse for reinforcement learning that holds update information made from pre- and postsynaptic spikes and rewrites its state when a delayed update signal arrives | The three-factor form "local trace × late signal → write" is known. ED's two error lines, signs fixed by wiring and derivative from toggles are not in the abstract |
| [US12182690B2 (Technion)](https://patents.google.com/patent/US12182690B2/en) | Stochastic synapse of two MTJs computing a gated XNOR of weight and activation | Stochastic MTJ synapses are known. ED error broadcast is not in the abstract |

Within the proposer's search, no hardware implementation of the ED method, no combination of ED with MTJs, no estimation of the derivative from the toggles of a stochastic neuron, and no use of MTJ thermal relaxation to balance one-directional updates were found. The search path was English web search and Google Patents (one query); J-PlatPat was not searched. This reports that nothing was found along that path; it is not evidence that nothing exists. No additional prior-art search was done for what the 2nd edition adds: the depression type, the latch during toggle observation, and the separation of the error window.

## Configuration

### The ED learning rule (notation of this document)

Let w_ji be the weight from unit i in layer k−1 to unit j in layer k, o the output of a unit, a its summed input, and f the sigmoid output function.

- Each unit is excitatory (+) or inhibitory (−). Inputs are also duplicated into excitatory/inhibitory pairs carrying the same value. The output unit is excitatory.
- Weights between units of the same type satisfy w ≥ 0; weights between units of different types satisfy w ≤ 0 (sign constraint).
- From target y and output o_m, form d+ = max(y − o_m, 0) and d− = max(o_m − y, 0), and **use the same d+ and d− in every layer**.
- If presynaptic unit i is excitatory use d+, if inhibitory use d−, and increase |w_ji| by ε · d · f′(a_j) · o_i.

The last line is this document's restatement from the original text ("two kinds, one for connections from excitatory cells and one for connections from inhibitory cells"; "learning always proceeds in the direction that increases the absolute value of the weight") and from Equations (20)–(23) of Fujita 2025. It is not the original's equations themselves (which are images).

### Monotonicity given by the sign constraint

Under the sign constraint, activity of an excitatory unit can only move the output up, and activity of an inhibitory unit can only move it down (the output unit is excitatory, same-type connections are positive and different-type ones negative, so the signs agree along every path). Therefore, which way the output moves when the magnitude of w_ji changes is **decided by the type of presynaptic unit i alone, independent of the type of postsynaptic unit j and of the layer** (derived).

| Presynaptic unit i | Increase \|w_ji\| | Decrease \|w_ji\| |
| :--- | :--- | :--- |
| Excitatory | Output rises | Output falls |
| Inhibitory | Output falls | Output rises |

The original ED method uses only the left column of this table. The depression type uses the right column.

### Write direction: potentiation type and depression type

|  | Potentiation type (as in the original) | Depression type |
| :--- | :--- | :--- |
| Rows wired to positive error line 120a (d+) | Rows of excitatory presynaptic neurons | Rows of inhibitory presynaptic neurons |
| Rows wired to negative error line 120b (d−) | Rows of inhibitory presynaptic neurons | Rows of excitatory presynaptic neurons |
| Write direction during learning | Set side (high conductance, increases \|w\|) | Reset side (low conductance, decreases \|w\|) |
| Equilibrium of decay 150 | Shifted toward reset | Shifted toward set |
| Correspondence to the cerebellum | — | Same direction as parallel-fiber–Purkinje-cell LTD |

In both types there are two error lines per output, the write circuit is one-directional, and cells hold no sign. The only differences are which rows the lines are wired to, the write direction, and the side of the decay equilibrium. A mixed type using both is described in variant V11.

### Synapse array 100

- All connections between expansion layer 20 and output units 30 are placed in synapse array 100. Each synapse cell 110 has an MTJ 111 and holds only the **magnitude** of the weight as a conductance.
- Rows are presynaptic neurons; columns are postsynaptic neurons. Each postsynaptic neuron has two columns: a **same-type summing line 101** and a **different-type summing line 102**. Cells whose pre- and postsynaptic neurons are of the same type drive current into 101, the others into 102, and the postsynaptic neuron takes 101 − 102 as its input. The sign constraint is thus satisfied by wiring, and cells only need positive conductances.
- The off-state conductance of an MTJ is not zero, so the offset is cancelled, for example by placing the same number of reference cells on 101 and 102.

### Error lines 120a and 120b

- Error generator 140 forms d+ and d− from the outputs of output units 30 and the target, turns each into a pulse train whose rate is proportional to its size, and drives them onto **positive error line 120a** and **negative error line 120b**.
- 120a and 120b are wired to every row of the presynaptic type fixed by the table above, in every layer. Which line a cell listens to is fixed by wiring; there is no selection at run time.
- With several outputs, each output (microzone M1, M2, …) has its own pair 120a/120b.

### Stochastic neuron 130, toggle detector 131, latch 132

- The units of expansion layer 20 and output units 30 are stochastic neurons 130 whose probability p of outputting 1 rises as a sigmoid of the input (for example, p-bits using thermally fluctuating low-barrier MTJs).
- Toggle detector 131 observes the output twice, at an interval T, and emits a pulse when the two values differ. If the two observations are independent, they differ with probability 2p(1−p), which is proportional to f′ = p(1−p) (for the standard logistic). To treat them as independent, T must be long enough compared with the correlation time of the neuron's fluctuation (derived; the required T must be measured for each device).
- **Latch 132**: the outputs of the previous layer are held in a latch between the two observations of a toggle. Without it, fluctuations of the previous layer's spikes change the input a_j itself between the two observations, that change leaks into the toggles, and f′ is overestimated. The device runs frame by frame: the state of the previous layer is fixed once per frame, and the postsynaptic neuron is observed twice within the frame.

### Write control 112

- Cell 110 writes MTJ 111 in the direction fixed by its type (set side for the potentiation type, reset side for the depression type) with probability q only when three events fall in the same time window: **a pulse on the error line**, **a presynaptic spike**, and **a pulse from the postsynaptic toggle detector 131**. Learning never writes in the opposite direction.
- The three events are not independent. In a frame where presynaptic neuron i fires, the whole contribution of w_ji enters the input a_j of postsynaptic neuron j, so the toggle probability is the value 2p_j(1−p_j) *conditioned on i having fired* (p_j is the firing probability with the input including i's spike). The error d, if formed from the output of the same frame, is also correlated with the same state.
- So the expected update is **proportional to, but not equal to,** ε · d · f′(a_j) · o_i. The main deviations from the deterministic ED method (the mean field computed from firing rates) are these three (derived). (a) a_j deviates from its mean by about w_ji(1 − p_i); the deviation is larger for larger weights and for lower presynaptic firing rates. (b) Because of fluctuations in the other inputs, the mean of f′ differs from f′ of the mean. (c) d is correlated with the toggle and with the presynaptic spike.
- But the write direction is fixed by wiring and the three probabilities are all nonnegative, so only the size of each weight update deviates; the direction in which the output is moved does not change (derived). (a) gets smaller as each connection's weight gets smaller relative to the whole input. The cerebellum-like configuration, with a large expansion layer, is favorable here (the proposer's interpretation). (c) can be weakened by forming the error from the output of a different frame (variants V8, V12).
- Example implementations of the coincidence: apply sub-threshold voltages or currents from the three lines at once so that the MTJ switching probability becomes practically large only when all three are present (a three-input version of half-select); or open the cell's write transistor with a CMOS AND gate.

### Decay 150 (forgetting and recovery by thermal relaxation)

- Writes go in one direction only, so binary cells left alone would all drift to the written side and learning would stop. In the potentiation type, lowering the output grows the inhibitory-side connections, so both the excitatory and the inhibitory sides keep growing. In the depression type, conversely, both keep shrinking.
- So MTJs with a lowered energy barrier and a finite retention time are used, and natural thermal switching serves as the change in the opposite direction. With a symmetric barrier each cell returns to an equilibrium of probability 1/2. With a shifted barrier (bias field, exchange bias, etc.) the equilibrium can be moved to either side: toward reset as "forgetting" in the potentiation type, toward set as "spontaneous recovery" in the depression type. Either way the weight magnitudes stay bounded.
- The retention time is chosen to match the adaptation speed the control loop needs. This document does not fix its value; it must be measured for each application.

### Mapping to the cerebellum

| Cerebellum | This device | Learning |
| :--- | :--- | :--- |
| Mossy fibers | Input unit 10 (sensor 220, commands from upper controller 200) | — |
| Granule cells (parallel fibers) | Excitatory units of expansion layer 20 (many units) | Fixed, or learned by ED (variant) |
| Inhibitory interneurons of the molecular layer | Inhibitory units of expansion layer 20 | Fixed, or learned by ED |
| Purkinje cells / microzones | Output units 30 (one per microzone) | ED |
| Climbing fibers | Error lines 120a/120b (one pair per microzone) | — |

- In the depression type, negative error line 120b (the error that wants to lower the output) goes into the excitatory rows, that is, the rows corresponding to parallel fibers. The synapses of parallel fibers that were active when the climbing-fiber signal arrived are weakened, in the same direction as the LTD shown by Ito and colleagues. The mapping to inhibitory interneurons is the proposer's interpretation and has not been checked physiologically.
- In the cerebellum, a climbing fiber is commonly described as entering each Purkinje cell and carrying the error (this document has not checked the original sources). ED's limit of one network per output maps directly onto this structure if each microzone has its own error lines.

### Use in robot control

Upper controller 200 (for example a Transformer-based policy model) outputs target trajectories or intents at a low rate, and cerebellum-like learning device 1, placed near actuator 210, outputs correction commands from the signals of sensor 220. Error generator 140 forms d+ and d− from the difference between the target trajectory and the actual state, or between predicted and actual sensation. It follows changes in load, friction, or motor characteristics with temperature, without offline retraining. Learning stays inside device 1; the weights of upper controller 200 are not changed.

## Variants

All of the following are within the scope of this publication and may be combined freely. V1–V10 keep their numbers from the 1st edition.

**V1. Handling of the expansion layer**
(a) Fix the weights of expansion layer 20 at random values and train only output units 30 (close to the Marr–Albus perceptron model of the cerebellum). (b) Train the expansion layer too, by ED, per microzone. (c) Share the expansion layer, keep the shared part fixed, and train only the per-microzone parts. Avoid training a shared part with several errors at once, since the errors then conflict (as pointed out by Fujita 2025). (d) Generate the fixed random weights on the fly from a random seed instead of storing them (in the digital implementation V10).

**V2. Expansion layer as a physical reservoir**
Make expansion layer 20 a random expansion (reservoir) built from the fluctuations and couplings of a physical system such as low-barrier MTJs or spin-torque oscillators.

**V3. Cell configuration**
(a) One binary MTJ per cell. (b) Several MTJs per synapse, with the number of set ones representing a multi-level value. (c) Multi-level MTJs such as domain-wall devices. (d) Non-volatile devices other than MTJs that can be written stochastically in one direction (RRAM, PCM, ferroelectric FETs).

**V4. Write mechanism**
Any of STT (spin-transfer torque), SOT (spin-orbit torque, which allows separate write and read paths), or VCMA (voltage-controlled magnetic anisotropy). With SOT, the error line can drive the write channel while the presynaptic line uses the read path.

**V5. How to obtain the derivative**
(a) Toggle detector 131. (b) For deterministic leaky integrate-and-fire (LIF) neurons, emit a pulse standing in for f′ when the membrane potential is within a band near the firing threshold. (c) Treat f′ as always 1 (a simplified version that learns from signs only). (d) Estimate p from the firing rate and compute p(1−p).

**V6. How to distribute the error**
(a) Represent d+ and d− by pulse rate. (b) By pulse width or amplitude. (c) Distinguish d+ and d− by the polarity of a single line, and route them to the rows they are wired to by per-row rectifying elements. (d) Distribute the error by spatial broadcast such as light, radio, or substrate potential.

**V7. How to make the decay**
(a) Thermal relaxation 150. (b) A global pulse generator that sends opposite-direction pulses to all cells with a small probability. (c) A homeostatic circuit that counts the written cells per column and returns them stochastically above a limit. (d) Return both sides while keeping the difference between the numbers of written cells on the excitatory and inhibitory sides.

**V8. Time window for the error**
Emit the error in a time window delayed by a fixed amount from the output (matched to the delay before the result of a movement comes back as sensation). Keep the presynaptic spikes for that delay in an eligibility trace (relaxation of a low-barrier MTJ, discharge of a capacitor).

**V9. Applications**
Besides adaptive control of robot joints: attitude control of drones, prosthetic hands and legs, image stabilization, adaptive motor control, preprocessing for event cameras and spike-output tactile sensors, and other control loops with low latency whose characteristics keep changing in the field.

**V10. Digital implementation**
Run the same learning rule (two broadcast errors, positive weights with signs fixed by wiring, one-directional stochastic updates with decay, derivative from toggles) without MTJs, on FPGAs, CMOS digital circuits, or general-purpose processors.

**V11. Combinations of write directions (added in the 2nd edition)**
(a) Potentiation type. (b) Depression type. (c) Mixed type: deliver both d+ and d− to both excitatory and inhibitory rows, and choose the write direction per row according to the table "Monotonicity given by the sign constraint" (needs a bidirectional write circuit). (d) Use a different type per microzone or per layer (for example, the depression type for output units 30 and the potentiation type for expansion layer 20). (e) Switch types during operation (for example, follow quickly with the potentiation type while far off, then fine-tune with the depression type once settled).

**V12. Weakening the correlation between error and toggle (added in the 2nd edition)**
(a) Form the error pulses from the output of a frame other than the one used to observe the toggles. (b) Form the error from the mean output of several frames. (c) Keep a trace of the presynaptic spikes and coincide it with an error emitted in a later frame (the same form as the eligibility trace of V8).

## Method (learning method)

1. Duplicate the inputs into excitatory/inhibitory pairs, feed them to expansion layer 20, and compute forward through stochastic neurons 130, fixing the previous layer's outputs with latch 132, to output units 30.
2. Error generator 140 forms d+ and d− per microzone from the target and the output, and emits them as pulses on error lines 120a and 120b.
3. Each synapse cell 110 is written stochastically in the direction fixed by its type (set side for the potentiation type, reset side for the depression type) only when the pulse on its row's error line, the presynaptic spike, and the postsynaptic toggle coincide.
4. By thermal relaxation or global pulses, written cells stochastically return to the opposite state.
5. Repeat 1–4 continuously alongside inference. Learning and inference are not separate phases.

## Effects

The following are expectations derived from the configuration; nothing has been built or measured.

- **No backward wiring and no transposed reads**: the error wiring is two lines per output, independent of the number of layers or neurons.
- **No signs in the cells**: the sign is fixed by the summing lines, so no differential pair of cells per synapse is needed.
- **One-directional write circuits**: writes during learning go in one direction only, and the opposite direction is left to thermal relaxation or global pulses. The direction can be chosen to suit the device (whichever write is faster or cheaper in power).
- **Learning in the same direction as the cerebellum**: the depression type weakens the synapses of parallel fibers that were active when the climbing fiber fired, the same form as cerebellar LTD.
- **Stochasticity only skews sizes**: the write direction is fixed by wiring, so the deviation caused by the stochastic implementation is limited to the size of each update.
- **Learning expected to speed up with more neurons**: in the original measurements, more hidden units meant faster convergence. This matches MTJ arrays, where adding units is easy. A larger expansion layer also lowers each connection's share of the whole input, which makes deviation (a) of the stochastic implementation smaller. Generalization, however, was worse than BP (the original's handwritten-digit measurement).

## Disclosed technical features (scope of the defensive publication)

Each of the following is intended to be made public both alone and in any combination. Features 1–21 keep their numbers and content from the 1st edition. Features from 22 on were added in the 2nd edition.

**Device**

1. A learning device that is neural-network hardware with excitatory and inhibitory neurons, in which inputs are duplicated into excitatory/inhibitory pairs, comprising an error generator that splits the output error into a first error signal for raising the output and a second error signal for lowering it, and error distribution lines that deliver the first error signal to all synapses connected to excitatory presynaptic neurons and the second error signal to all synapses connected to inhibitory presynaptic neurons, regardless of layer, and having no path that backpropagates the error through transposed weights.
2. The device of 1, wherein the synapses are cells containing magnetic tunnel junctions (MTJs).
3. The device of 1 or 2, wherein each cell holds only the magnitude of its weight as a positive conductance, and each postsynaptic neuron has a first summing line collecting current from same-type presynaptic neurons and a second summing line collecting current from different-type presynaptic neurons, the difference being the input of the postsynaptic neuron, so that the sign of the weight is fixed by wiring.
4. The device of any of 1–3, wherein each synapse is written only when a pulse on the error distribution line, a presynaptic spike, and a local factor of the postsynaptic neuron coincide within a time window.
5. The device of 4, wherein the three signals each apply a sub-threshold voltage or current and the MTJ switches stochastically only when they coincide.
6. The device of any of 1–5, wherein writes during learning only increase the weight magnitude and a separate decay means reduces weights.
7. The device of 6, wherein the decay means is the thermal relaxation of low-barrier MTJs with finite retention time.
8. The device of 7, wherein the MTJ energy barrier is made asymmetric so that the equilibrium of thermal relaxation is shifted toward the low-conductance side.
9. The device of 6, wherein the decay means is a stochastic global reset pulse, or a homeostatic reset circuit depending on the number of set cells per column.
10. A learning device comprising stochastic neurons whose probability of outputting 1 rises as a sigmoid of the input, and toggle detectors that observe the output twice at an interval and emit a pulse when the values differ, the pulses of the toggle detectors being used in synaptic updates in place of the derivative of the activation function.
11. The device of 10, wherein the stochastic neurons are p-bits using low-barrier MTJs.
12. The device of any of 1–11, having a pair of error distribution lines per output (per microzone) and learning as an independent network per output.
13. The device of 12, wherein an expansion layer of many neurons is shared by several outputs, the weights of the expansion layer are fixed or random, and only the per-output weights are learned.
14. The device of any of 1–13, wherein the expansion layer is a reservoir using fluctuations of a physical system such as MTJs.
15. The device of any of 1–14, comprising an eligibility trace that holds presynaptic spikes for the delay of the error.
16. A robot control device in which the learning device of any of 1–15 is placed near a robot actuator, takes commands from an upper controller and sensor signals as inputs, uses as error the difference between the target and the actual state or between predicted and actual sensation, and outputs motion correction commands while learning online.

**Method**

17. A learning method in a network with excitatory and inhibitory neurons, in which the output error is split into first and second error signals that are broadcast to all layers at once, and each synapse stochastically increases the magnitude of its weight from the one error signal selected by the type of its presynaptic neuron, the presynaptic output, and a local factor of the postsynaptic neuron.
18. The method of 17, wherein weight increases are made by stochastic one-directional writes into non-volatile devices and weights are reduced by thermal relaxation of the devices or by global reset.
19. A method that observes the output of a stochastic neuron twice and uses whether the observations differ as an estimate of the activation derivative in learning.
20. The method of any of 17–19, performed continuously without separating inference and learning phases, to follow changes in the characteristics of robot motor control.
21. The method of any of 17–20, performed without MTJs in digital circuits or general-purpose processors.

**Device and method (added in the 2nd edition)**

22. A learning device that is neural-network hardware with excitatory and inhibitory neurons, in which inputs are duplicated into excitatory/inhibitory pairs, comprising an error generator that splits the output error into a first error signal for raising the output and a second error signal for lowering it, and error distribution lines that deliver the first error signal to all synapses connected to inhibitory presynaptic neurons and the second error signal to all synapses connected to excitatory presynaptic neurons, regardless of layer, wherein writes during learning only reduce the weight magnitude and a separate restoring means increases weights, and having no path that backpropagates the error through transposed weights.
23. The device of 22, wherein the synapses are cells containing MTJs, writes during learning are stochastic writes toward the low-conductance side, and the restoring means is the thermal relaxation of low-barrier MTJs whose energy barrier is made asymmetric so that the equilibrium is shifted toward the high-conductance side.
24. The device of 22 or 23, comprising any of the configurations of 2–5 and 10–16.
25. A bidirectional learning device according to 1 or 22, wherein the first and second error signals are each delivered to the synapses of both excitatory and inhibitory presynaptic neurons, and the write direction (increase or decrease of the magnitude) is decided by the combination of the presynaptic neuron type and the error signal type.
26. The configurations of 1 and 22 used with switching per microzone, per layer, or over time during operation.
27. The device of 10, comprising a latch that holds the outputs of the previous layer's neurons while the toggle detector observes the postsynaptic neuron twice, so that the previous layer's state is fixed per frame before the postsynaptic neuron is observed.
28. The device of 4 or 22, wherein the pulses on the error distribution lines are generated from the output of a time window other than the one used to observe the toggles, or from the mean output of several time windows.
29. A robot control device in which the learning device of any of 22–28 is mapped onto the cerebellum, with the excitatory units of the expansion layer as parallel fibers, the output units as Purkinje cells and the second error signal as climbing fibers, and which weakens the synapses from excitatory presynaptic neurons that were active when the second error signal arrived.
30. A learning method in a network with excitatory and inhibitory neurons, in which the output error is split into first and second error signals that are broadcast to all layers at once, and each synapse receives the first error signal from inhibitory presynaptic neurons and the second error signal from excitatory presynaptic neurons, stochastically reduces the magnitude of its weight from that error signal, the presynaptic output, and a local factor of the postsynaptic neuron, and a separate restoring means increases the weight magnitudes.

## Open questions

- [ ] Whether learning still converges when ED is replaced by spikes (stochastic binary units) and stochastic updates of binary cells. Not checked in simulation
- [ ] Whether the depression type converges as fast as the potentiation type. The original measurements cover the potentiation type only
- [ ] How much the deviation of the update caused by the correlation of the three events ((a)–(c) under "Write control 112") affects convergence speed and final accuracy
- [ ] The observation interval at which toggles can be treated as independent, and the limit this sets on learning speed. The balance between the latch's frame period and the delay of the control loop
- [ ] How to choose the thermal relaxation time constant to balance learning speed against retention
- [ ] In the depression type most cells sit on the high-conductance side, which increases read current and power. By how much
- [ ] How far parallel cells can make up for the weight resolution lost to the small on/off ratio of MTJs
- [ ] Accuracy on cerebellar motor-control tasks compared with training by BP or DFA
- [ ] Whether the original paper (described as under review in 1999) was ever published

## Revision history

- **2026-12-04, 1st edition**: published.
- **2026-12-08, 2nd edition**:
  - Added the depression type, which writes in the direction that reduces weights (configuration "Monotonicity given by the sign constraint" and "Write direction", V11, features 22–26, 29, 30). Added the sources for cerebellar LTD to the background.
  - Rewrote the 1st edition's statement "if the three events occur independently, the expected change is proportional to their product" in a conditional form, and described the sources of deviation and that the deviation is limited to the size of the update (configuration "Write control 112").
  - Added latch 132, which holds the previous layer's outputs during toggle observation (feature 27). Added ways to weaken the correlation between error and toggle (V12, feature 28).
  - Features 1–21 of the 1st edition keep their numbers and content.
  - The English and Chinese versions were brought up to the 2nd edition.

## Reference numerals

| Numeral | Name |
| :--- | :--- |
| 1 | Cerebellum-like learning device |
| 10 | Input unit |
| 20 | Expansion layer |
| 30 | Output unit |
| 100 | Synapse array |
| 101 | Same-type summing line |
| 102 | Different-type summing line |
| 110 | Synapse cell |
| 111 | MTJ (magnetic tunnel junction) |
| 112 | Write control |
| 120a | Positive error line (d+) |
| 120b | Negative error line (d−) |
| 130 | Stochastic neuron |
| 131 | Toggle detector |
| 132 | Latch |
| 140 | Error generator |
| 150 | Decay (forgetting and recovery by thermal relaxation) |
| 200 | Upper controller |
| 210 | Actuator |
| 220 | Sensor |
| M1, M2, … | Microzones |

## Sources

- [Isamu Kaneko, "Sample programs of the error diffusion learning method" (in Japanese), published 1999-07-12 (Wayback Machine capture of 2000-03-06)](https://web.archive.org/web/20000306212433/http://village.infoweb.ne.jp/~fwhz9346/ed.htm)
- [K. Fujita, "A Basic Evaluation of Neural Networks Trained with the Error Diffusion Learning Algorithm," arXiv:2504.14814, 2025](https://arxiv.org/abs/2504.14814)
- D. Marr, "A theory of cerebellar cortex," J. Physiol. 202, 437–470, 1969 (bibliographic record only)
- J. S. Albus, "A theory of cerebellar function," Math. Biosci. 10, 25–61, 1971 (bibliographic record only)
- [M. Ito, M. Sakurai, P. Tongroach, "Climbing fibre induced depression of both mossy fibre responsiveness and glutamate sensitivity of cerebellar Purkinje cells," J. Physiol. 324, 113–134, 1982 (PubMed 7097592, bibliographic record only)](https://pubmed.ncbi.nlm.nih.gov/7097592/)
- [A. Nøkland, "Direct Feedback Alignment Provides Learning in Deep Neural Networks," NIPS 2016, arXiv:1609.01596](https://arxiv.org/abs/1609.01596)
- [A. Bhattacharjee et al., "Low-power Spike-based Wearable Analytics on RRAM Crossbars," ISCAS 2025, arXiv:2502.06736](https://arxiv.org/abs/2502.06736)
- [M. Payvand et al., "On-Chip Error-triggered Learning of Multi-layer Memristive Spiking Neural Networks," arXiv:2011.10852, 2020](https://arxiv.org/abs/2011.10852)
- [G. Srinivasan, A. Sengupta, K. Roy, "Magnetic Tunnel Junction Based Long-Term Short-Term Stochastic Synapse for a Spiking Neural Network with On-Chip STDP Learning," Sci. Rep. 6, 29545, 2016](https://www.nature.com/articles/srep29545)
- [W. A. Borders et al., "Integer factorization using stochastic magnetic tunnel junctions," Nature 573, 390–393, 2019](https://www.nature.com/articles/s41586-019-1557-9)
- [D. G. Clark, L. F. Abbott, S. Chung, "Credit Assignment Through Broadcasting a Global Error Vector," arXiv:2106.04089, 2021](https://arxiv.org/abs/2106.04089)
- [US8892487B2 Electronic synapses for reinforcement learning](https://patents.google.com/patent/US8892487B2/en)
- [US12182690B2 MTJ-based hardware synapse implementation for binary and ternary deep neural networks](https://patents.google.com/patent/US12182690B2/en)

## License

This document is dedicated to the public domain under [CC0 1.0 Universal](https://creativecommons.org/publicdomain/zero/1.0/).
