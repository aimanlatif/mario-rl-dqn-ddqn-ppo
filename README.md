# Reinforcement Learning on Super Mario Bros: DQN vs Double DQN vs PPO

Training agents to play **Super Mario Bros (World 1-1)** from raw pixels and comparing three reinforcement-learning algorithms: **DQN**, **Double DQN (DDQN)** and **PPO**.

![Reward comparison](results/reward_comparison.png)

*Agent reward logged during training. PPO reached about 5,000 by roughly 950,000 steps. DQN and DDQN were trained for fewer steps (roughly 200,000 to 270,000 in this plot), so the curves cover different step budgets and are not a like-for-like comparison.*

![Agent playing](results/agent_playing.gif)

## What is in this repository

```
.
├── README.md
├── LICENSE
├── notebooks/
│   └── dqn_ddqn_mario.ipynb     # DQN / Double DQN agent in Google Colab
└── results/                     # reward, loss and epsilon plots, training logs, agent GIF
```

## Approach

- **Environment:** `gym-super-mario-bros`, simple movement action set.
- **Preprocessing:** frame skipping (4), grayscale, resize to 84 × 84, 4-frame stacking, pixel normalisation.
- **Network:** convolutional network with 3 convolutional layers and 2 linear layers.
- **DQN and DDQN:** experience replay, epsilon-greedy exploration, target network. The notebook has a `double_dqn` switch.
- **PPO:** trained as a third comparison against the two value-based agents. The PPO plot and training log are in `results/`; the PPO training code is not included in this repository (the notebook covers DQN and DDQN only).
- **Design:** the preprocessing and network layout follow the standard DQN setup from Mnih et al. (2015), *Human-level control through deep reinforcement learning*.

## My contribution

- Ran and compared DQN, Double DQN and PPO agents on the same game.
- Tuned the DQN settings below so training fit a short assignment and Colab time budget.
- Logged and plotted rewards, loss and epsilon, and built the comparison figure.

### Settings changed for the DQN experiments

| Setting | Starting value | This work |
|---|---|---|
| Replay memory size | 1,000,000 | 10,000 |
| Minimum replay size before training | 50,000 | 500 |
| Target network update frequency | 10,000 steps | 1,000 steps |
| Epsilon decay window | 1,000,000 steps | 10,000 steps |
| Extra penalty (-1 reward) on losing the last life | on | off |

## Results

- PPO kept improving over about 950,000 steps and reached rewards of about 5,000.
- DQN and DDQN improved quickly in the first 100,000 steps and levelled off at about 3,500 to 4,500 within the steps shown.
- Training logs are in `results/`. The DDQN log is a text log, and the PPO log lists `global_step` and `score`.

- **Caveat:** PPO ran for many more steps than DQN and DDQN, so this comparison shows how each agent behaved under its own budget, not which algorithm is better at equal steps. A fair comparison would train all three for the same number of steps. That is the natural next experiment.

## Run the notebook

1. Open `notebooks/dqn_ddqn_mario.ipynb` in Google Colab.
2. The notebook mounts Google Drive to save weights, so set `dir_weights` to a folder in your own Drive.
3. Run the cells in order.

## Notes

- Super Mario Bros is a Nintendo game. This repository contains only my code, plots and a short GIF of the trained agent; no game files or ROMs are included.
- Colab notebook run on a free-tier GPU runtime; exact numbers will vary between runs.

## License

MIT, see [LICENSE](LICENSE).
