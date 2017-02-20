# Project overview

The project consists of a simulated environment of a pixel world with a path and a target region in which an agent can navigate (one pixel up, down, left, right) and partially observes it's immediate of vicinity. The agent receives a defined pixel view of its environment. The agent can be trained with reinforcement learning (specifically deep Q learning) to navigate through this world an reach the target region, where it receives a reward. The agent features a neural network that is trained.

Different types of agents, rewards, environments and starting position samplers can be combined to a experimental configuration. This experiment can then be run (i.e. the agent is trained) and can be evaluated / tested afterwards. Thus analyzing the performance of the trained agent within its environment. 

The goal is to construct an agent that is able to navigate different types of path environments ranging from straight paths, paths with one corner to random paths with more corners in order to find the randomly placed target.

Therefore the agent should learn to systematically follow the path and locate the target.

For a detailed explanation of the usage and software structure see corresponding wiki sites. The subsequent section will give a short overview.



## Usage

### How to configure an experiment?
Copy the folder 'exp' from the package 'config-sample' to the package 'config'. Then insert your wished configuration within the copied files. For configuration of the environment edit 'world.py', for the agent and model edit 'agenttype.py'. You can also copy 'agenttype.py' and/or rename it to train many different agents on the same environment consecutively.

### How to configure the environment?
Within the 'world.py' you can configure the environment. Several settings can be set like the number of epochs, size of the world, size of the view of the agent, how many times one agent type should be trained to get an average performance, which starting position sampler and most important which generator for the world should be used. For many of these settings it is necessary to import the corresponding class from the packages in the overall sft package.

### How to configure the agent?
Within the 'agenttype.py' you can configure the settings of an agent. You can configure the epsilon annealing strategy, the type of action history,the actual neural network model, the type of agent and the reward strategy. As in the section above, changing these to others comes with the necessity to import the corresponding classes from the packages within the sft package.

### How to start the experiment?
The experiment is started by running the 'run_trainer.py' script, which is located in the main directory of the repository. If you changed the name of the experiment, i.e. changed the package name 'exp' when copying from config-sample to config to something else, you have to edit this within the 'run_trainer.py' script. 

### What happens when the agent gets trained?
The loggers create a 'tmp/logs' folder within the local repository and a folder for the current experiment. The worlds that are created first are saved in a subfolder 'world' with some additional logs and the configuration. After the worlds were created and logged each agent will be trained the set number of times. The results, configuration and some parameters of each agent will be logged to 'agent_XXX' subfolders.

### How can the trained agents now be tested and evaluated?
In order to analyze the training results of the agents you can run the 'run_tester.py' script. There you have to specify the path to the created log folder of the experiment that should be analyzed. You can further specify what to have a look on (e.g. the performance results or the paths the agents took), just uncomment or comment the corresponding lines out. For that you also need to create and specify a test set of worlds and starting positions for your experiment. On these each agent is run at specific training intervals. Subsequently a new subfolder 'tester' is created. It includes the results of these runs for each agent, the used worlds and whatever you specify. 

The results, Q-values or paths from the training can also be visualized by using the 'evaluate-exp.py' script. Again you have to set the path to the experiment log folder and what to visualize. This can be helpful e.g. to assess if Q-values are overestimated.



## Software structure

The following section gives a short overview of the actual package and sub-package structure of the sft project.

### sft.agent
Here all different types of agent-classes are defined. The most recent are 'DeepQAgentGPUReplay' and 'DeepQAgentGPUPropReplay' which should be used with corresponding lasagne models. Further classes are parent classes like 'RobotAgent.py' and many older versions based on models implemented in keras (which are still included for completeness).

#### sft.agent.ah
Different classes of action histories (ah) are defined here. They range from no ah over the mostly used running average ah to a normed sum ah.

#### sft.agent.model
Classes for our neural network models in keras and lasagne as well as the basic definition of these models within the 'DeepQModel' class are implemented here.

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