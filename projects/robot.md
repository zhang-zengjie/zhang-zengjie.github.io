Robotic systems operating in physical environments are inevitably exposed to external disturbances and unexpected contacts. However, interaction forces and disturbance torques are often not directly measurable, making it difficult to detect collisions and distinguish unintended impacts from expected physical interactions. Reliable disturbance estimation and timely collision detection and classification are therefore essential for robotic safety monitoring and protective control.

This research investigates methods for reconstructing external disturbances and identifying unexpected contact events in robotic systems, addressing two related challenges: 

> How to accurately estimate external interaction forces from limited sensor measurements?
>
> How to detect and classify collisions before the associated signal patterns are fully developed?

- **Model-Based Disturbance Estimation** employs observer technology to reconstruct external disturbance torques from robot dynamics and available measurements. A novel integral sliding mode observer is developed, addressing state-observation challenges while avoiding the direct use of conventional differentiators and their associated robustness limitations. The resulting disturbance estimates provide information about external interactions that cannot be directly measured.

- **Learning-Based Collision Detection and Classification** combines supervised learning with Bayesian decision theory to identify contact events and distinguish accidental collisions from intentional interactions. A key challenge is making reliable decisions from incomplete transient signals before the collision response has fully developed. By combining learned classification with probabilistic inference, the approach supports rapid collision detection and contact classification under incomplete observations.

These studies establish a foundation in **robotic safety monitoring**, connecting model-based disturbance estimation and learning-based collision detection. They demonstrate how hidden external interactions can be reconstructed and interpreted to support timely identification of potentially hazardous contact events in robotic systems.

**Technical Focus:** *Sliding Mode Control* · *Observer Theory* · *Disturbance Estimation* · *Machine Learning* · *Baysian Inference*

### Selected Work

- [*Integral Sliding-Mode Observer-Based Disturbance Estimation for Euler–Lagrangian Systems*](https://www.researchgate.net/publication/336862455_Integral_Sliding-Mode_Observer-Based_Disturbance_Estimation_for_Euler-Lagrangian_Systems) · [*Repository*](https://github.com/zhang-zengjie/smc-for-robot)

- [*Disturbance estimation for robotic systems using continuous integral sliding mode observers*](https://www.researchgate.net/publication/361640460_Disturbance_estimation_for_robotic_systems_using_continuous_integral_sliding_mode_observers) · [*Repository*](https://github.com/zhang-zengjie/smc-for-robot)

- [*An Online Robot Collision Detection and Identification Scheme by Supervised Learning and Bayesian Decision Theory*](https://www.researchgate.net/publication/341956503_An_Online_Robot_Collision_Detection_and_Identification_Scheme_by_Supervised_Learning_and_Bayesian_Decision_Theory) · [*Repository*](https://github.com/zhang-zengjie/robocol-detect) · [*Dataset*](https://zenodo.org/records/6461868) · [*Media*](https://youtu.be/w_9OXqCaE20)
