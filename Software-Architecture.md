## Project Structure

The following table gives a short overview of the actual package and sub-package structure of the sft project.

| Package | Description |
| --- | --- |
| `sft.agent` | Agent classes |
| `sft.agent.ah` | Classes for action history implementations |
| `sft.agent.model` | Neural network model classes used by the agents |
| `sft.config` | Configuration files for current experiments |
| `sft.config-samples` | Sample experiment configurations |
| `sft.config_test` | Temporary directory for configurations of experiments currently being tested |
| `sft.eps` | Classes for epsilon-greedy strategy implementations |
| `sft.eval` | Classes for evaluation and visualization of experimental results |
| `sft.log` | Classes for logging intermediate results during experimentation | 
| `sft.reward` | Classes for reward function implementations |
| `sft.runner` | Classes for training and testing agents during experiments | 
| `sft.sampler` | Classes for starting position sampling strategies in simulated environments |
| `sft.sim` | Classes for managing simulated environments |

## Major Components

### Agents
Agents interact with the environment by choosing actions and receiving feedback.
All agents have to inherit from the [`RobotAgent`](https://github.com/kevinkepp/search-for-this/blob/master/sft/agent/RobotAgent.py) class.
It describes the interaction with the environment using `choose_action` and `incorporate_reward` functions.

For our final experiments we used the classes [`DeepQAgentGpu`](https://github.com/kevinkepp/search-for-this/blob/master/sft/agent/DeepQAgentGpu.py) and [`DeepQAgentGpuPropReplay`](https://github.com/kevinkepp/search-for-this/blob/master/sft/agent/DeepQAgentGpuPropReplay.py). 
Both use a neural network model to approximate a value function in order to find the best behaviour policy.
Also, both agents can leverage an 'action history' memory in order to improve their predictions.
The model and action history are provided to the agent through the consutrctor, together with oder parameters such as the size of the experience replay buffer and the observation view size.

### Models
All models that are used by agents to predict Q-values, i.e. approximate a value function, have to inherit from the [`DeepQModel`](https://github.com/kevinkepp/search-for-this/blob/master/sft/agent/model/DeepQModel.py) class. 
It describes the training of the network and the predictions using `predict_qs` and `update_qs` functions.
A model can also be saved, loaded and cloned.

Both agent classes mentioned previously use the [`LasagneMlpModel`](https://github.com/kevinkepp/search-for-this/blob/master/sft/agent/model/LasagneMlpModel.py) class to represent a multi-layer neural network.
Here we use the [Lasagne](http://lasagne.readthedocs.io/en/latest/) framework for building, training, and using the network for predictions.
The network architecture (as defined in the configuration files) is given in the constructor, together with necessary hyperparameters such as which optimization method to use and the regularization factor.

### Action Histories
All action history implementation have to inherit from the [`ActionHistory`](https://github.com/kevinkepp/search-for-this/blob/master/sft/agent/ah/ActionHistory.py) class.
It defines a `get_history` function which returns a summary of all past actions executed by the agent as described in our paper.
The average action history used in our main experiments is described in the [`RunningAvg`](https://github.com/kevinkepp/search-for-this/blob/master/sft/agent/ah/RunningAvg.py) class.

### Reward
Agents receive rewards based on their actions in certain states.
All implementations of reward strategies have to inherit from the [`Reward`](https://github.com/kevinkepp/search-for-this/blob/master/sft/reward/Reward.py) class.
It defines a `get_reward` function which returns a scalar reward based on the current state of the environment.
For our experiements we mainly used the [`TargetMiddle`](https://github.com/kevinkepp/search-for-this/blob/master/sft/reward/TargetMiddle.py) class which distinguishes between whether the target is centered within the agent's observation or not.

### Trainer and Tester
The [`Trainer`](https://github.com/kevinkepp/search-for-this/blob/master/sft/runner/Trainer.py) and [`Tester`](https://github.com/kevinkepp/search-for-this/blob/master/sft/runner/Tester.py) classes both inherit from the [`Runner`](https://github.com/kevinkepp/search-for-this/blob/master/sft/runner/Runner.py) class.
They manage the conduction of trials in which the agent navigates the environment based on the actions it chooses to execute.

The Trainer provides the agent with rewards during the trial whereas the Tester doesn't.
Also, the trainer uses the [samling mechanism](https://github.com/kevinkepp/search-for-this/tree/master/sft/sampler) to determine starting positions of the agent whereas the Tester can leverage a predefined test set of environments.

Both classes use the [`Simulator`](https://github.com/kevinkepp/search-for-this/blob/master/sft/sim/Simulator.py) class to maintain the state of the environment and simulate the displacement of the agent. 
Furthermore, the [logging framework](https://github.com/kevinkepp/search-for-this/tree/master/sft/log) is used store the starting state of the environment as well as the course of actions the agent took.
Also, Q-values, reward values and weights of the neural network are stored.

### Scenario Generation
As mentioned previously, the `Trainer` class samples starting positions for the agent in the environment.
The [`Sampler`](https://github.com/kevinkepp/search-for-this/blob/master/sft/sampler/Sampler.py) class represent a sampling strategy. 
For our experiments we uniform ([`Simple`](https://github.com/kevinkepp/search-for-this/blob/master/sft/sampler/Simple.py) class) or expansive ([`Expansive`](https://github.com/kevinkepp/search-for-this/blob/master/sft/sampler/Expansive.py)  class) sampling.

To determine the environment itsself we can either load an image from local disk or generate a world.
These possibilities are summarized by the [`ScenarioGenerator`](https://github.com/kevinkepp/search-for-this/blob/master/sft/sim/ScenarioGenerator.py) class.
To load png files as environments we use the [`PathWorldLoader`](https://github.com/kevinkepp/search-for-this/blob/master/sft/sim/PathWorldLoader.py) class.
For generating environments we use the [`PathWorldGenerator`](https://github.com/kevinkepp/search-for-this/blob/master/sft/sim/PathWorldGenerator.py) class.
The parameters of the `PathWorldGenerator` determine the nature of the paths visible in the generated environment.

### Epsilon Annealing for the Epsilon-Greedy Strategies
The [`Update`](https://github.com/kevinkepp/search-for-this/blob/master/sft/eps/Update.py) class represents an update step for the annealing of the epsilon parameter used for the epsilon-greedy strategy over the number of training episodes.
For our experiments we used the [`Linear`](https://github.com/kevinkepp/search-for-this/blob/master/sft/eps/Linear.py) class in order to anneal epsilon linearly over the number of episodes.