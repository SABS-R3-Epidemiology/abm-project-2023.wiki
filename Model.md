## Model Description

This project consists of an agent-based model for *N* individuals in a closed room. `Infected` people can infect any `Susceptible` people in the room. After a period of time, `Infected` people will become `Recovered`. `Recovered` people cannot become `Infected` again (as if they had some kind of permanent immunity to the disease). The status of each person is determined by an **SIR** model every time-step. The simulation begins with *I_0* individuals with `Infected` status. The statuses are updated every time-step.

At every time-step, the infection status of the agent is considered. If the agent status is `Susceptible` or `Recovered`, then the `update()` method will pass. Otherwise, if the status is `Infected`, then the number of infections to `Susceptible` members of the population are calculated. This is given by a Poisson distribution with a rate proportional to the number of `Susceptible` people. The people infected are chosen using the `numpy` `random.choice()` method to choose agents out of the list of `Susceptible` people. Then, the statuses of these people are updated, so that they are now `Infected`. The time-step at which they became `Infected` is recorded, so that we can instill a time-limit on the period they are `Infected` before changing to `Recovered`.

An example capturing snapshots of the model through time is given below:

[[https://github.com/SABS-R3-Epidemiology/abm-project-2023/blob/dev/sir%20diagram.png|alt=sir_model_diagram]]

The diagram shows initially at *t = 0*, only one `Infected` person and everyone else being `Susceptible`. This leads to others becoming `Infected`. Then at a later time, many more are `Infected`, but some people are beginning to become `Recovered`. This is the expected general behaviour of the SIR model. Changing the model parameters should only really change the duration of the outbreak and the time that people have the infection for.


## Model Development
We made the assumption that the model is not spatially-dependent. At any time-step, any `Susceptible` person can become `Infected`. The process is random - we do not account for the closeness/exposure of a particular agent to an `Infected` agent. A possible extension to the model would be to track the spatial movements of the agents and track how they may interact together or be in the same space.
