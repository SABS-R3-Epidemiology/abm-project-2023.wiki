## Definitions

### SIR Model
The SIR model stands for Susceptible - Infected - Recovered - these are the statuses that any person in the model may have. The SIR model is a type of Compartment model, meaning that each person may only have one status - they cannot be both `Infected` and `Recovered` (see [SIR Models][1]). People who are `Susceptible` may get the disease from an `Infected` person according to the model's rules. Furthermore, an `Infected` person will become `Recovered` after a given time period, again determined by the model's rules. 

### Agent-based Model
According to [ABS][2], an agent-based model is a model consisting of several 'agents'. These agents each follow a set of models defined by the model independently of one-another. In this way we try and establish the overall progression of a disease when we only know the specific number of tasks an agent has. In this way, we can see the 'global' behaviour of a disease progression, when we know only the local behaviour of the agents.

## Model Description

Our model is an agent-based model, where each agent represents a person. The model represents a closed room of *N* people, so no-one can escape or enter the room. An SIR model is assigned to each person, with this determining the changing status of the people in the room. We assume that `Recovered` people cannot become `Infected` again (as if they had some kind of permanent immunity to the disease). The simulation begins with a non-zero number of individuals with `Infected` status. The statuses of every person are updated every time-step.

At every time-step, the infection status of the agent is considered. If the agent status is `Susceptible` or `Recovered`, then the `update()` method will pass. Otherwise, if the status is `Infected`, then the number of infections to `Susceptible` members of the population are calculated. This is given by a Poisson distribution with a rate proportional to the number of `Susceptible` people. The people infected are chosen using the `numpy` `random.choice()` method to choose agents out of the list of `Susceptible` people. Then, the statuses of these people are updated, so that they are now `Infected`. The time-step at which they became `Infected` is recorded, so that we can instill a time-limit on the period they are `Infected` before changing to `Recovered`.

An example capturing snapshots of the model through time is given below:

[[https://github.com/SABS-R3-Epidemiology/abm-project-2023/blob/dev/sir%20diagram.png|alt=sir_model_diagram]]


The diagram shows initially at *t = 0*, only one `Infected` person and everyone else being `Susceptible`. This leads to others becoming `Infected`. Then at a later time, many more are `Infected`, but some people are beginning to become `Recovered`. This is the expected general behaviour of the SIR model. Changing the model parameters should only really change the duration of the outbreak and the time that people have the infection for.


## Model Development
At the start of the week, we were briefed on the project and the demonstraters released to us the project requirements (shown below):

>* Simulate N people in a population (take N=100 as a reasonable case)
>* Each individual may either be Susceptible/Infected/Recovered at a given point in time (only transitioning forwards between these states, so Recovered people need not become again susceptible).
>* At each timestep, each infected person will infect p others (This parameter would be related to the reproduction number, which you may be familiar with from the COVID-19 pandemic)
>* Infected individuals stay infected for D days (Ideally this is an average value, and you could sample the exact value from a Poisson distribution centered on that mean. Similarly, to make the model more sophisticated, the p parameter from the step above could be interpreted as an average).
>* Store the infection history of each individual (So that you can determine which individuals were infected at each point in time. Every individual will need a unique identifier for this)
>* Plot the total number of infected people over time (This plotting should be separate to your simulation script, so you don’t have to rerun potentially expensive simulations to make the plots, so think about how to store output files to make this easy).
It is up to you how you want to implement these features, however the demonstrators will be present to offer advice on this.

We made the assumption that the model is not spatially-dependent. At any time-step, any `Susceptible` person can become `Infected`. The process is random - we do not account for the closeness/exposure of a particular agent to an `Infected` agent. A possible extension to the model would be to track the spatial movements of the agents and track how they may interact together or be in the same space.

With the requirements in hand, we agreed as a team on an Object-Oriented approach with good software practices. We had the target of 100% code coverage and to implement as many of the software practices that we had learnt as possible within the time-frame. In order to achieve this, our group of 5 broke into 2 groups of 2 (one responsible for testing and the other for code implementation) and the other person working on the repository and code implementation afterwards.

We followed good practice by protecting the `dev` and `main` branches, so any pull-requests would require approval from at least 3 developers. We worked on branches off the `dev` branch. We also tried hard to add code coverage, unit testing and flake8 early on, so we could correct our approaches before the project got too large. 

## Model Output

The simulation can produce several types of outputs depending on the commands entered by the user. A full list of possible outputs is given below:

* a `.csv` file saved, containing data for the status of each person through time
* a `.png` file saved, containing the plot. The plot shows the number of `Infected`, `Susceptible` and `Recovered` agents against time
* a `.gif` file saved, containing an animation. The animation runs through the simulation showing each agent as a point. The points are colour-coded according to their status: `Infected`, `Susceptible` or`Recovered`



[1]: https://jamanetwork.com/journals/jama/fullarticle/2766672
[2]: https://www.pnas.org/doi/10.1073/pnas.082080899


