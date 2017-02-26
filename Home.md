# Project overview

The project consists of a simulated environment of a pixel world with a path and a target region in which an agent can navigate (one pixel up, down, left, right) and partially observes it's immediate of vicinity. The agent receives a defined pixel view of its environment. The agent can be trained with reinforcement learning (specifically deep Q learning) to navigate through this world an reach the target region, where it receives a reward. The agent features a neural network that is trained.

Different types of agents, rewards, environments and starting position samplers can be combined to a experimental configuration. This experiment can then be run (i.e. the agent is trained) and can be evaluated / tested afterwards. Thus analyzing the performance of the trained agent within its environment. 

The goal is to construct an agent that is able to navigate different types of path environments ranging from straight paths, paths with one corner to random paths with more corners in order to find the randomly placed target.

Therefore the agent should learn to systematically follow the path and locate the target.

Take a look at the wiki subpages for [how to use our program](https://github.com/kevinkepp/search-for-this/wiki/Usage) and a description of our [software architecture](https://github.com/kevinkepp/search-for-this/wiki/Software-Architecture).
