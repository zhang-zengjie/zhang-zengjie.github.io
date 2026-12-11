Simulation-based testing provides a safe and cost-effective environment for developing and evaluating autonomous systems before physical deployment. However, the reliability of simulation-based validation depends on how accurately the simulated system reproduces the behavior of its physical counterpart. Discrepancies between simulated and real-world dynamics can undermine the validity of test results and limit their transferability to physical systems.

This research investigates methods for developing realistic simulation environments for autonomous systems, with a focus on hardware-informed modelling, simulation fidelity, and sim-to-real evaluation. Two experimental testbeds were developed, covering a *Kinova Gen3 robotic manipulator* and an *F1TENTH autonomous vehicle*.

The work combines physics-based characterization and data-driven modelling to improve simulation fidelity. For the Kinova Gen3 platform, stochastic simulation experiments were used to characterize the physical properties of the simulation engine and derive domain-randomization parameters for reinforcement learning-based control. For the F1TENTH platform, recurrent neural networks (RNNs) were employed to develop a data-driven vehicle dynamics model, alongside a decision-making controller generated from formal rules and low-level control modules including Pure Pursuit, Adaptive Cruise Control (ACC), and Automatic Emergency Braking (AEB).

Both platforms were experimentally evaluated by comparing simulated and physical trajectories to characterize the sim-to-real gap. These studies provide practical insights into simulation fidelity, model calibration, and the applicability of simulation environments for developing and evaluating autonomous systems.

**Technical Focus:** *Stochastic Analysis* · *Deep Learning* · *Domain Randomization* · *Quantification of Sim-to-Real Gaps*

### Selected Work

- [*A High-Fidelity Simulation Platform for Industrial Manufacturing by Incorporating Robotic Dynamics Into an Industrial Simulation Tool*](https://www.researchgate.net/publication/361946429_A_High-Fidelity_Simulation_Platform_for_Industrial_Manufacturing_by_Incorporating_Robotic_Dynamics_Into_an_Industrial_Simulation_Tool)

- [*Facilitating Sim-to-real by Intrinsic Stochasticity of Real-Time Simulation in Reinforcement Learning for Robot Manipulation*](https://arxiv.org/abs/2304.06056)

- [*A Vehicle-in-the-Loop Simulator with AI-Powered Digital Twins for Testing Automated Driving Controllers*](https://arxiv.org/abs/2507.02313)
