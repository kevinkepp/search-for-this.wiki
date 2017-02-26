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
It describes the interaction with the environment using `chooseAction` and `incorporate_reward` functions.

For our final experiments we used the classes [`DeepQAgentGpu`](https://github.com/kevinkepp/search-for-this/blob/master/sft/agent/DeepQAgentGpu.py) and [`DeepQAgentGpuPropReplay`](https://github.com/kevinkepp/search-for-this/blob/master/sft/agent/DeepQAgentGpuPropReplay.py). 
Both use a neural network model to approximate a value function in order to find the best behaviour policy.
Also, both agents can leverage an 'action history' memory in order to improve their predictions.
The model and action history are provided to the agent through the consutrctor, together with oder parameters such as the size of the experience replay buffer and the observation view size.

### Models
All models used by agents to predict Q-values, i.e. approximate a value function, have to inherit from the [`DeepQModel`](https://github.com/kevinkepp/search-for-this/blob/master/sft/agent/model/DeepQModel.py) class. 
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
Agent receive rewards based on their actions in certain states.
All implementations of reward strategies have to inherit from the [`Reward`](https://github.com/kevinkepp/search-for-this/blob/master/sft/reward/Reward.py) class.
It defines a `get_reward` function which returns a scalar reward based on the current state of the environment.
For our experiements we mainly used the [`TargetMiddle`](https://github.com/kevinkepp/search-for-this/blob/master/sft/reward/TargetMiddle.py) class which distinguishes between whether the target is centered within the agent's observation or not.

### Trainer and Tester
The [`Trainer`](https://github.com/kevinkepp/search-for-this/blob/master/sft/runner/Trainer.py) and [`Tester`](https://github.com/kevinkepp/search-for-this/blob/master/sft/runner/Tester.py) classes both inherit from the [`Runner`](https://github.com/kevinkepp/search-for-this/blob/master/sft/runner/Runner.py) class.
They manage the conduction of trials in which the agent navigates the environment based on the action it chooses to execute.

The Trainer provides the agent with rewards during the trial whereas the Tester doesn't.
Also, the trainer uses the [samling mechanism](https://github.com/kevinkepp/search-for-this/tree/master/sft/sampler) to determine starting positions of the agent whereas the Tester can leverage a predefined test set of environments.

Both classes use the [`Simulator`](https://github.com/kevinkepp/search-for-this/blob/master/sft/sim/Simulator.py) class to maintain the state of the environment and simulate the displacement of the agent. 
Furthermore, the [logging framework](https://github.com/kevinkepp/search-for-this/tree/master/sft/log) is used store the starting state of the environment as well as the course of actions the agent took.
Also, Q-values, reward values and weights of the neural network are stored.

...

### sft.sim
This package features different types of world generators. These range from world generators that just load predefined worlds like the 'PathWorldLoader' to ones that randomly generate paths and target positions ('PathWorldGenerator').

### sft.sampler
The sampler package includes classes for different sampling strategies of the starting position of the agent within a path world. These are e.g. just a normal random sampler ('Simple'), one that just returns a single position ('SinglePoint') and a sampler with expanding radius of the sampled region around the target ('Expansive').

### sft.reward
Different reward classes are part of this package, featuring the normal reward at just at the target ('TargetMiddle'), a class that can be configured to give rewards/punishments at certain occasions ('StateReward') and others.

### sft.eps
The continuous udpate of the epsilon, that decides whether an agent performs a random action, is defined within the classes among this package.

### sft.runner
The parent class 'Runner' is inherited by the classes 'Tester' and 'Trainer' which are used for training and testing the agents within there path world environment.

### sft.log
The logger classes defined here are used to log the agents behavior, parameters, results and created worlds to defined locations in the 'tmp/logs' folder.

### sft.config
As explained in the usage section experiments that shall be run, are copied here with there configuration files.

### sft.config-sample
This package is composed of a recent example for an experiment configuration folder ('exp') and older versions of different rewards and agents using keras models.

### sft.config_test
The package is just used by the tester, to copy some configuration files of agent and world here and should not be edited. This is done automatically by the tester class instance.

### sft.eval
It includes the 'Evaluator' class for evaluation (Q-plotting, path-plotting, ...) of different parameters and results. Furthermore the subpackage 'visual' holds older code (now unused) for plotting and is just included for completeness. 

### sft basic classes
The basic classes of 'Actions', 'Scenario' and 'State' are included in the 'sft' package itself. These define possible actions, the composition of a scenario and a state of the agent for usage within other packages of simulators, runners and more.

### main repository scripts
The main repository holds scripts to run an experiment ('run_trainer.py'), to run the tester on a conducted experiment ('run_tester.py'), to evaluate intermediate results while training agents within a conducted experiment ('evaluate-exp.py') and a script that can be configured to plot the maximum and minimum weights (when logged) of the agent neural network ('plot_weights.py').