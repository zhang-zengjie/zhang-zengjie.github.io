Safety-critical control aims to ensure that robotic and autonomous systems satisfy safety constraints throughout their operation while achieving their control objectives. This research investigates **invariance-based safety control**, addressing the challenge:

> How can control laws enforce safety constraints while preserving desired system behaviour?

Three complementary approaches were developed based on nonlinear control theory and set invariance.

- **Switching-Based Safety Control** augments nominal controllers for robotic manipulators with boundary-aware switching mechanisms, modifying closed-loop dynamics when necessary to maintain prescribed state constraints while achieving tracking objectives.

- **Barrier-Lyapunov-Based Safety Design** incorporates barrier-Lyapunov functions into the control design of multi-agent UAV systems, establishing forward invariance of the admissible region and ensuring that all agents remain within prescribed safety constraints under specified assumptions.

- **CBF-Based Safety Filtering** employs Control Barrier Functions (CBFs) and optimization-based input adjustment to enforce safety conditions in multi-agent systems. The filter modifies nominal control inputs only when necessary, preserving the original control objective whenever feasible.

All three approaches are supported by rigorous mathematical analysis, including stability and forward-invariance proofs under their respective assumptions. Together, they demonstrate complementary approaches to safety-critical control through switching-based design, barrier-based synthesis, and optimization-based safety filtering.

**Technical Focus:** *Invariance-Based Control* · *Control Barrier Functions* · *Barrier Lyapunov Functions*

### Selected Work

- [*Safe Tracking Control of Euler-Lagrangian Systems Based on A Novel Adaptive Super-twisting Algorithm*](https://www.researchgate.net/publication/350911411_Safe_Tracking_Control_of_Euler-Lagrangian_Systems_Based_on_A_Novel_Adaptive_Super-twisting_Algorithm) · [*Repository*](https://github.com/zhang-zengjie/smc-for-robot)
    
- [*Distributed Coverage Control of Constrained Constant-Speed Unicycle Multi-Agent Systems*](https://arxiv.org/abs/2304.05723) · [*Implementation*](https://github.com/zhang-zengjie/csur-coverage-control) · [*Dataset*](https://zenodo.org/records/13715399) · [*Media*](https://youtu.be/XUEx6HEZPAM)

- [*Safe Feedback Motion Planning in Unknown Environments: An Instantaneous Local Control Barrier Function Approach*](https://link.springer.com/article/10.1007/s10846-023-01962-8)
