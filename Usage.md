# Usage

## Short summary to configure and run an experiment and evaluate the agents:

1. Copy config experiment folder from [`config-sample`](https://github.com/kevinkepp/search-for-this/blob/master/sft/config-sample) to your [`config`](https://github.com/kevinkepp/search-for-this/blob/master/sft/config) and adapt the config files to your needs
2. Run trainer with `python run_trainer.py` executed within the repository main directory
3. Configure the [`run_tester.py`](https://github.com/kevinkepp/search-for-this/blob/master/run_tester.py)
4. Run tester with `python run_tester.py` executed within the repository main directory
 
## How to configure an experiment?
Copy the folder 'exp' from the package [`config-sample`](https://github.com/kevinkepp/search-for-this/blob/master/sft/config-sample) to the package [`config`](https://github.com/kevinkepp/search-for-this/blob/master/sft/config). Then insert your wished configuration within the **copied files**. For configuration of the environment edit [`world.py`](https://github.com/kevinkepp/search-for-this/blob/master/sft/config-sample/exp/world.py), for the agent and model edit [`agenttype.py`](https://github.com/kevinkepp/search-for-this/blob/master/sft/config-sample/exp/agents/agenttype.py). You can also copy `agenttype.py` and/or rename it to train many different agents on the same environment consecutively.

## How to configure the environment?
Within the 'world.py' you can configure the environment. Several settings can be set like the number of epochs, size of the world, size of the view of the agent, how many times one agent type should be trained to get an average performance, which starting position sampler and most important which generator for the world should be used. For many of these settings it is necessary to import the corresponding class from the packages in the overall sft package.

## How to configure the agent?
Within the 'agenttype.py' you can configure the settings of an agent. You can configure the epsilon annealing strategy, the type of action history,the actual neural network model, the type of agent and the reward strategy. As in the section above, changing these to others comes with the necessity to import the corresponding classes from the packages within the sft package.

## How to start the experiment?
The experiment is started by running the [`run_trainer.py`](https://github.com/kevinkepp/search-for-this/blob/master/run_trainer.py) script, which is located in the main directory of the repository. If you changed the name of the experiment, i.e. changed the package name 'exp' when copying from config-sample to config to something else, you have to edit this within the `run_trainer.py` script. 

## What happens when the agent gets trained?
The loggers create a 'tmp/logs' folder within the local repository and a folder for the current experiment. The worlds that are created first are saved in a subfolder 'world' with some additional logs and the configuration. After the worlds were created and logged each agent will be trained the set number of times. The results, configuration and some parameters of each agent will be logged to 'agent_XXX' subfolders.

## How can the trained agents now be tested and evaluated?
In order to analyze the training results of the agents you can configure and run the [`run_tester.py`](https://github.com/kevinkepp/search-for-this/blob/master/run_tester.py) script. There you have to specify the path to the created log folder of the experiment that should be analyzed. You can further specify what to have a look on (e.g. the performance results or the paths the agents took), just uncomment or comment the corresponding lines out. For that you also need to create and specify a test set of worlds and starting positions for your experiment. On these each agent is run at specific training intervals. Subsequently a new subfolder 'tester' is created. It includes the results of these runs for each agent, the used worlds and whatever you specify. 

The results, Q-values or paths from the training can also be visualized by using the [`evaluate-exp.py`](https://github.com/kevinkepp/search-for-this/blob/master/evaluate-exp.py) script. Again you have to set the path to the experiment log folder and what to visualize. This can be helpful e.g. to assess if Q-values are overestimated.