# Q-Learning for MountainCar

Part of the third computer assignment of the Artificial Intelligence course at the University of Tehran (Spring 2026).

A tabular Q-learning agent for the `MountainCar-v0` environment. The car starts at the bottom of a valley and its
engine is too weak to drive straight up, so it has to learn to swing back and forth to reach the flag.

## What is implemented

- **Q-learning agent:** the continuous state (position, velocity) is split into a 40x40 grid of buckets, actions are
  chosen with epsilon-greedy, and the Q table is updated with the Bellman equation. During training the agent gets a
  small extra reward for speed (`reward + 10 * |velocity|`); all reported scores are the environment's own reward.
- **Epsilon strategies:** constant, linear, logarithmic and exponential decay, 100,000 episodes each.
- **Discretization:** 5x5 and 100x100 grids compared with the 40x40 grid.
- **Value function:** 3D surface of `max_a Q(s, a)` over position and velocity, for visited states only.
- **Reward shaping (bonus):** a potential function on position, a reward for pushing in the direction of motion,
  and a reward hacking example, compared with the default reward by success rate.

The analysis of each plot and the answers to the assignment questions are written in the notebook.

## Results

The environment counts as solved when the average reward of the last 100 episodes is at least -110.
The agent reached this after 175,310 episodes. Without exploration it scores -113.6 on average over 100 episodes
(best -85, worst -160).

![Training rewards and epsilon](images/training.png)

| Epsilon strategy | Evaluation score |
|---|---|
| Constant (0.1) | -128.7 |
| Linear | -112.7 |
| Logarithmic | -153.9 |
| Exponential | -124.4 |

| Grid | Evaluation score |
|---|---|
| 5x5 | -186.9 |
| 40x40 | -124.4 |
| 100x100 | -143.5 |

Rewarding the car for pushing in the direction it already moves (`shaping2`) reaches a success rate close to 1
much earlier than the default reward:

![Success rate with reward shaping](images/reward_shaping_success.png)

## How to run

```bash
pip install -r requirements.txt
jupyter notebook q_learning_mountain_car.ipynb
```

The whole notebook takes about 35 minutes on a laptop CPU. The `watch_agent` cells open a window to show the
agent playing.

## Files

- `q_learning_mountain_car.ipynb`: agent, experiments, plots and answers
- `images/`: plots used in this README

## License

MIT, see `LICENSE`.
