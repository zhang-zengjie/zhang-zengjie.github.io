AI-driven autonomous robots increasingly rely on learning-based methods for decision-making in dynamic environments. However, reinforcement learning in high-dimensional action spaces requires extensive interaction data and offers limited structural guidance. Explicit safety constraints can further complicate policy optimization, while unconstrained exploration does not inherently prevent undesirable behaviours. These challenges motivate incorporating safety-relevant prior knowledge directly into the representation of robot actions and behaviours.

This research investigates:

> How can prior knowledge embedded in action and behavioural representations improve the data efficiency and safety awareness of learning-based robotic motion generation?

The research explores two complementary **safety-informed representations**, derived from engineered motion structures and human demonstrations.

- **Engineered Motion Representations:** Dynamic Movement Primitives (DMPs) map the original action space into a lower-dimensional, parameterized motion space. Combined with artificial potential fields, they embed structured motion patterns and soft obstacle-avoidance tendencies, guiding reinforcement learning towards more desirable behaviours.

- **Demonstration-Derived Behavioural Representations:** Implicit Behavioural Cloning (IBC) learns multimodal behavioural distributions from human demonstrations, capturing diverse strategies, including implicit obstacle-avoidance behaviours, as prior knowledge for policy learning.

Further investigations extend this approach by exploiting environmental symmetries as structural priors and developing optimization-based methods for automatic DMP parameter selection.

These studies demonstrate how engineered motion structures and demonstration-derived behavioural knowledge can guide learning towards more efficient and desirable behaviours. These representations offer a complementary approach to safety-aware learning, distinct from explicit safety constraints and formal guarantees.

**Technical Focus:** *Reinforcement Learning* · *Motion Primitives* · *Imitation Learning* · *Heuristic Representations*

### Primary Work

- [*Using Implicit Behavior Cloning and Dynamic Movement Primitive to Facilitate Reinforcement Learning for Robot Motion Planning*](https://arxiv.org/abs/2307.16062) · [*Repository*](https://zenodo.org/records/11237604) · [*Dataset*](https://zenodo.org/records/11237258) · [*Media*](https://youtu.be/o9tD9N-rEOc)


### Supportive Work

- [*Sample-Efficient Reinforcement Learning with Symmetry-Guided Demonstrations for Robotic Manipulation*](https://arxiv.org/abs/2304.06055)

- [*Human-Robot Skill Transfer with Enhanced Compliance via Dynamic Movement Primitives*](https://arxiv.org/abs/2304.05703)
