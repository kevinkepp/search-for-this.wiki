# Project overview

The project consists of a simulated environment of a pixel world with a path and a target region in which an agent can navigate and partially observes it's immediate of vicinity. The agent receives a defined pixel view of its environment. The agent can be trained with reinforcement learning (specifically deep Q learning) to navigate through this world an reach the target region, where it receives a reward. The agent features a neural network that is trained.

Different types of agents, rewards, environments and starting position samplers can be combined to a experimental configuration. This experiment can then be run (i.e. the agent is trained) and can be evaluated / tested afterwards. Thus analyzing the performance of the trained agent within its environment. 

The goal is to construct an agent that is able to navigate different types of path environments ranging from straight paths, paths with one corner to random paths with more corners in order to find the randomly placed target.

Therefore the agent should learn to systematically follow the path and locate the target.

For a detailed explanation of the usage and software structure see corresponding wiki sites. The subsequent section will give a short overview.

## Usage

### How to configure an experiment?
Copy the folder 'exp' from the package 'config-sample' to the package 'config'. Then insert your wished configuration within the copied files. For configuration of the environment edit 'world.py', for the agent and model edit 'agenttype.py'. You can also copy 'agenttype.py' and/or rename it to train many different agents on the same environment consecutively.

### How to configure the environment?
Within the 'world.py' you can configure the environment. Several settings can be set like the number of epochs, size of the world, size of the view of the agent, which starting position sampler and most important which generator for the world should be used. For many of these settings it is necessary to import the corresponding class from the packages in the overall sft package.

### How to configure the agent?
Within the 'agenttype.py' 

### How to start the experiment?

### What happens when the agent gets trained?

### How can the trained agents now be tested and evaluated?


## Software structure

- shortly explain each package and its content
- for details perhaps a detailed package / class page in wiki