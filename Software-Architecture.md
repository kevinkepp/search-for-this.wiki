## Project Structure

The following table gives a short overview of the actual package and sub-package structure of the sft project.

| Package | Description |
| --- | --- |
| sft.agent | Agent classes |
| sft.agent.ah | Classes for action history implementations |
| sft.agent.model | Neural network model classes used by the agents |
| sft.config | Configuration files for current experiments |
| sft.config-samples | Sample experiment configurations |
| sft.config_test | Temporary directory for configurations of experiments currently being tested |
| sft.eps | Classes for epsilon-greedy strategy implementations |
| sft.eval | Classes for evaluation and visualization of experimental results |
| sft.log | Classes for logging intermediate results during experimentation | 
| sft.reward | Classes for reward function implementations |
| sft.runner | Classes for training and testing agents during experiments | 
| sft.sampler | Classes for starting position sampling strategies in simulated environments |
| sft.sim | Classes for managing simulated environments |

## Major Components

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