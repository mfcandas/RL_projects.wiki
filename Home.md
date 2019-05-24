I share my **Reinforcement Learning** projects at this repository: 

# 1 - Blackjack
Markov Chain Control implementation: 
[(code)](https://github.com/mfcandas/RL_projects/tree/master/blackjack).

Using OpenAI Gym [(environment)](https://github.com/openai/gym/blob/master/gym/envs/toy_text/blackjack.py)

# 2 - Taxi 
Sarsa implementations; expected-sarsa, sarsa-max (Q-learning), with epsilon-greedy policy selection.
[(code)](https://github.com/mfcandas/RL_projects/tree/master/lab-taxi).

Using OpenAI Gym [(environment)](https://github.com/openai/gym/blob/master/gym/envs/toy_text/taxi.py)

## Problem Description from OpenAI 

(you may also see details at the _Reinforcement Learning: An Introduction, Sutton & Barto_)
    

The Taxi Problem from "Hierarchical Reinforcement Learning with the MAXQ Value Function Decomposition" by Tom Dietterich
    
### Description:

There are four designated locations in the grid world indicated by R(ed), B(lue), G(reen), and Y(ellow). When the episode starts, the taxi starts off at a random square and the passenger is at a random location. The taxi drive to the passenger's location, pick up the passenger, drive to the passenger's destination (another one of the four specified locations), and then drop off the passenger. Once the passenger is dropped off, the episode ends.
    
### Observations: 
There are 500 discrete states since there are 25 taxi positions, 5 possible locations of the passenger (including the case when the passenger is the taxi), and 4 destination locations. 
    
    **Actions:** 
    There are 6 discrete deterministic actions:
    - 0: move south
    - 1: move north
    - 2: move east 
    - 3: move west 
    - 4: pickup passenger
    - 5: dropoff passenger
    
    **Rewards:** 
    There is a reward of -1 for each action and an additional reward of +20 for delievering the passenger. There is a reward of -10 for executing actions "pickup" and "dropoff" illegally.
    
    **Rendering:**
    - blue: passenger
    - magenta: destination
    - yellow: empty taxi
    - green: full taxi
    - other letters (R, G, B and Y): locations for passengers and destinations

    state space is represented by:
        (taxi_row, taxi_col, passenger_location, destination)
        (5 x 5) * (R, G, B, Y, at Taxi) * (R, G, B, Y) = 500 states

    MAP = [
    "+---------+",
    "|R: | : :G|",
    "| : : : : |",
    "| : : : : |",
    "| | : | : |",
    "|Y| : |B: |",
    "+---------+",
    ]

### Results
I did grid-search over below parameters: 
*     epsilon = probability of selecting non-optimal policy (exploration)
*     epsilon_decay = multiplier to reduce epsilon over iterations
*     epsilon_min = minimum level of epsilon
*     alpha = weight used for updating Q table ($$Q(S_t, A_t) = Q(S_t, A_t) + \alpha*(G_t - Q(S_t, A_t)$$) 
*     gamma = discount for cumulative reward

See grid search results here (each file has output for several set of parameters): 
[(0)](https://github.com/mfcandas/RL_projects/blob/master/lab-taxi/restuls.txt)
[(2)](https://github.com/mfcandas/RL_projects/blob/master/lab-taxi/restuls_2.txt)
[(3)](https://github.com/mfcandas/RL_projects/blob/master/lab-taxi/restuls_3.txt)
[(4)](https://github.com/mfcandas/RL_projects/blob/master/lab-taxi/restuls_4.txt)
[(5)](https://github.com/mfcandas/RL_projects/blob/master/lab-taxi/restuls_5.txt)
[(6)](https://github.com/mfcandas/RL_projects/blob/master/lab-taxi/restuls_6.txt)

The best average return I could get was with the below parameters: 
```
    epsilon: 0.1
    epsilon_decay: 0.99
    epsilon_min: 0.0
    alpha: 0.3
    gamma: 1
    Best avg reward: 9.57
```

