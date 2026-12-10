
Robotic and autonomous systems must satisfy safety constraints throughout their operation, not merely achieve their intended control objectives. For systems with well-characterized dynamics, a fundamental approach to establishing deterministic safety is to design controllers that keep system states within a prescribed safe region as the system evolves.

This research investigates **invariance-based safety control**, addressing a central challenge:

> How can control laws be designed to ensure that system trajectories remain within prescribed safety constraints while maintaining the desired system behaviour?

The research develops three complementary approaches based on nonlinear control theory and set invariance.

**Switching-Based Safety Control** employs boundary-aware switching mechanisms to augment nominal controllers for robotic manipulators. By incorporating safety-related switching laws into the control design, the approach modifies the closed-loop dynamics when necessary to maintain prescribed state constraints while achieving the intended tracking objectives.

**Barrier-Lyapunov-Based Safety Design** incorporates barrier-Lyapunov functions into the design of an multi-agent UAV system to establish safety properties alongside the desired system behaviour. By embedding barrier conditions into the design and analysis of the control law, the approach ensures that the trajectories of all agents remain within the prescribed admissible region, establishing forward invariance under the specified system assumptions.

**CBF-Based Safety Filtering** uses Control Barrier Functions (CBFs) and optimization-based control adjustment to enforce safety conditions in multi-agent systems. Rather than redesigning the nominal task controller, the safety filter modifies its control inputs when necessary to satisfy barrier-based safety conditions, while preserving the nominal control objective whenever feasible.

All three approaches are supported by rigorous mathematical analysis, including stability and forward-invariance proofs under their respective system assumptions. Together, they demonstrate complementary mechanisms for incorporating formally defined safety properties into control-system design, ranging from switching-based and barrier-based controller synthesis to optimization-based safety filtering.

### Selected Work

- [*Safe Tracking Control of Euler-Lagrangian Systems Based on A Novel Adaptive Super-twisting Algorithm*](https://www.researchgate.net/publication/350911411_Safe_Tracking_Control_of_Euler-Lagrangian_Systems_Based_on_A_Novel_Adaptive_Super-twisting_Algorithm) · [*Repository*](https://github.com/zhang-zengjie/smc-for-robot)
    
- [*Distributed Coverage Control of Constrained Constant-Speed Unicycle Multi-Agent Systems*](https://arxiv.org/abs/2304.05723) · [*Implementation*](https://github.com/zhang-zengjie/csur-coverage-control) · [*Dataset*](https://zenodo.org/records/13715399) · [*Media*](https://youtu.be/XUEx6HEZPAM)

- [*Safe Feedback Motion Planning in Unknown Environments: An Instantaneous Local Control Barrier Function Approach*](https://link.springer.com/article/10.1007/s10846-023-01962-8)
