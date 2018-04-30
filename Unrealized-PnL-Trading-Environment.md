# Unrealized PnL Trading Environment
Let,
- *l(t<sub>i</sub>)* be the amount of long currency, 
- *s(t<sub>i</sub>)* be the amount of short currency and 
- *p(t<sub>i</sub>)* be the price of the currency
at time instant *t<sub>i</sub>*.

## Reward Function
At any timestamp, the reward given to the agent is the actual value its portfolio. It is defined by,<br>
![equation](http://mathurl.com/y9qbusye.png)
- non zero intermediate rewards allow the agent to converge to a trading strategy in less number of iterations
- however, frequent intermediate rewards are often noisy and tend to destabilize the trading process