Evaluation occurs after every 1 million training interactions. As in the paper we evaluate the agent for 500K frames. Figures show average reward during an episode, colored regions represent standard deviations. Average reward is smoothed by convolving with a kernel of size 5. Best average reward over an episode is shown in the table along with the results from the paper.

| Env | Reward (ours) | Reward (in paper) |
| --- | ------------- | ----------------- |
| Breakout | 858 | 742 | 
| Beam Rider | 22 924.17 | 34 821 |
| Pong | 20 | 21 |
| Space Invaders | 101 657.5 | 20 972 |
| Seaquest | 40 220 | 8 262 |


## Breakout
<div align="center">
<img src="https://github.com/MichaelKonobeev/rl/raw/master/assets/qr-dqn-1/breakout.png"
width="500">
</div>

## Beam Rider
<div align="center">
<img src="https://github.com/MichaelKonobeev/rl/raw/master/assets/qr-dqn-1/beam-rider.png"
width="500">
</div>

## Pong
<div align="center">
<img src="https://github.com/MichaelKonobeev/rl/raw/master/assets/qr-dqn-1/pong.png"
width="500">
</div>

## Space Invaders
<div align="center">
<img src="https://github.com/MichaelKonobeev/rl/raw/master/assets/qr-dqn-1/space-invaders.png"
width="500">
</div>