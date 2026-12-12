Safety assessment evaluates whether a system operates within acceptable safety limits. **Quantitative safety assessment** expresses risk through measurable metrics, such as the *probability of violating safety requirements*, providing a basis for safety-informed design and control decisions.

Building on this principle, this research investigates **risk-aware design** through two inter- connected challenges:

> **Uncertainty Characterization for Risk Quantification:** How can stochastic uncertainty in system behaviour be characterized and translated into quantitative risk measures?
>
> **Risk-Aware Control Design:** How can these measures guide controller design to keep safety risks within acceptable limits?

For safety-critical autonomous systems, risk is defined as the probability of violating a formal safety specification $\varphi$ , subject to an acceptable limit $\varepsilon$ :

$$P(\neg\varphi)\leq\varepsilon$$

The research combines stochastic expansions, probabilistic modelling, and model predictive control (MPC) to characterize uncertainty propagation and incorporate quantitative risk measures into control decisions for autonomous driving and multi-agent robotic systems. This uncertainty-characterization paradigm is also extended in complementary studies to broader performance measures, including the Average Communication Rate (ACR) in event-triggered control systems.

These studies provide a quantitative basis for the design of safety-critical systems under uncertainty by connecting stochastic uncertainty characterization, quantitative safety assessment, and risk-aware control.

**Technical Focus:** *Model Predictive Control* · *Stochastic Expansion* · *Signal Temporal Logic* · *Multi-Agent System* · *Probabilistic Inference*

### Selected Work

- [*Intention-Aware Control Based on Belief-Space Specifications and Stochastic Expansion*](https://arxiv.org/abs/2404.09037) · [*Repository*](https://github.com/zhang-zengjie/pce-intent-aware-control) · [*Media*](https://youtu.be/Pvaj_e2hlY0?si=6VZd67yJaP3ChGmM)

- [*Risk-Aware MPC for Stochastic Systems with Runtime Temporal Logics*](https://arxiv.org/abs/2402.03165) · [*Repository*](https://github.com/zhang-zengjie/ram-ruts)

- [*Risk-Aware Real-Time Task Allocation for Stochastic Multi-Agent Systems under STL Specifications*](https://arxiv.org/abs/2404.02111) · [*Repository*](https://github.com/zhang-zengjie/tasmas)

- [*SymAware: A Software Development Framework for Trustworthy Multi-Agent Systems with Situational Awareness*](https://arxiv.org/abs/2409.14833) · [*Repository*](https://gitlab.mpi-sws.org/sadegh/eicsymaware)

### Explorative Work

- [*Average Communication Rate for Event-Triggered Stochastic Control Systems*](https://arxiv.org/abs/2301.05445)
- [*Modularized Control Synthesis for Complex Signal Temporal Logic Specifications*](https://arxiv.org/abs/2303.17086) · [*Repository*](https://github.com/zhang-zengjie/modustl)

