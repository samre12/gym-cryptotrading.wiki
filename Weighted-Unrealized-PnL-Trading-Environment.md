# Weighted Unrealized PnL Trading Environment

Let,

- *l(t<sub>i</sub>)* be the amount of long currency,

- *s(t<sub>i</sub>)* be the amount of short currency and

- *p(t<sub>i</sub>)* be the price of the currency

at time instant *t<sub>i</sub>*.</br>
Following assumptions are made,

- agent starts with `0` initial amount

- due to short duration of episodes (*maximum time range allowed is 10 minutes*)

    - agent can borrow any amount of money at any timestep at `0%` interest rate with a promise to settle at the end of the episode

    - future rewards are not discounted

When trading at time instant t<sub>i</sub> , the agent is reward for its portfolio status between t<sub>i</sub> and t<sub>i + 1</sub> , since it is kept same in this entire duration.

## Reward Function

![equation](http://mathurl.com/y7ja2u5e.png)</br>
where *r<sub>i</sub>* is the *unrealized PnL reward* at *t<sub>i</sub>* time instant, *&#969;* is suitable decay rate and *k* is the number of lag terms in the exponential weighted average

- lag reward terms with negative indices are assumed to be `0`

- balances out the two extremes between *realized PnL* and *unrealized PnL* reward functions

- serves dual objectives in guiding policy learning,
    1. it provides the agent intermediate rewards to facilitate fast learning of the trading strategy
    2. weighted average over past rewards tends to reduce the noise in the rather frequent rewards

### Note

Given that future rewards rewards are not discounted, normalization of weights gives the same property **(in the limites of large horizon)** as the *unrealized PnL* of having the same sum as that of *realized PnL* reward at the end of the episode.</br>
**This guarantees convergence to optimal policy.**

## Usage

This environment is characterized by two extra parameters,

- *&#969;*, the **decay rate** of the exponentially weighted rewards
    - defaults to `1e-2`

- *k*, the **number of lag terms** to be considered in the weighted average
    - defaults to **horizon**

These can be set using `env.env.set_params(history_length, horizon, unit, **kwargs)` by passing the keyworded arguements `decay_rate` and `lag`.

```python
import gym
import gym_cryptotrading
env = gym.make('WeightedPnLEnv-v0')
env.env.set_params(history_length, horizon, unit, decay_rate=, lag=)
```
