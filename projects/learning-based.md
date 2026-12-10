AI-driven autonomous robots increasingly rely on learning-based methods to acquire complex behaviours and make decisions in dynamic environments. However, reinforcement learning directly in high-dimensional action spaces often requires extensive interaction data and provides limited structural guidance for behaviour generation. In safety-relevant tasks, explicitly incorporating hard safety constraints into policy learning can further complicate the optimization process, while unconstrained exploration does not inherently prevent undesirable motions. These challenges motivate the development of learning approaches that introduce safety-relevant prior knowledge into the representation of the decision-making problem itself.

This research investigates a central challenge:

> How can learning-based robotic motion generation become more data-efficient and safety-aware by incorporating prior knowledge into the representation of robot actions and behaviours?

The research explores two complementary forms of **safety-informed representation**, introducing prior knowledge from two independent sources: engineered motion structures and human demonstrations.

**Engineered Motion Representations:** Dynamic Movement Primitives (DMPs) map the original action space into a lower-dimensional, parameterized motion space. This representation embeds structured motion patterns and, through the incorporation of artificial potential fields, introduces an inherent soft tendency towards obstacle avoidance. Rather than learning arbitrary motion trajectories directly, reinforcement learning operates on a more structured decision space with built-in behavioural preferences.

**Demonstration-Derived Behavioural Representations:** Implicit Behavioural Cloning (IBC) learns behavioural distributions from human demonstrations, capturing multimodal patterns that may be difficult to represent through conventional explicit behavioural cloning. These demonstrations provide an additional source of prior knowledge, allowing learned policies to exploit human behavioural tendencies, including implicit obstacle-avoidance strategies.

Further investigations extend this representation-oriented approach by exploiting environmental symmetries as additional structural priors and developing optimization-based methods for automatically determining DMP parameters.

By combining different types of safety-informed representations, these studies illustrate complementary ways of guiding learning towards more efficient and desirable behaviours. Such safety-informed representations provide a useful design direction for learning-based autonomous systems, while remaining distinct from formal safety constraints and guarantees.

### Primary Work

- [*Using Implicit Behavior Cloning and Dynamic Movement Primitive to Facilitate Reinforcement Learning for Robot Motion Planning*](https://arxiv.org/abs/2307.16062) · [*Repository*](https://zenodo.org/records/11237604) · [*Dataset*](https://zenodo.org/records/11237258) · [*Media*](https://youtu.be/o9tD9N-rEOc)


### Supportive Work

- [*Sample-Efficient Reinforcement Learning with Symmetry-Guided Demonstrations for Robotic Manipulation*](https://arxiv.org/abs/2304.06055)

- [*Human-Robot Skill Transfer with Enhanced Compliance via Dynamic Movement Primitives*](https://arxiv.org/abs/2304.05703)
