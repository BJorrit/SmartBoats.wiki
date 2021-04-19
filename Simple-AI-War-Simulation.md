# Simple AI War Simulation
***
## Description
With artificial intelligence becoming more and more complex with way more techniques, it's important to know how it works. This project simulates a very basic war with 2 teams attacking each other and after every battle a new battle starts with the 2 teams. With every new battle the 2 teams can change based on mutation with randomly changing different parameters. This means that a genetic algorithm is included as well. After every battle the team with most soldiers left will win.

The goal is to test which mutations are the most important for winning a basic war. The AI wanders around by getting a random position on the map and walking to there. When it spots someone of the other team it will follow this enemy and when it's in a certain range, it will attack. The best soldier is determined by the amount of kills and the best team is determined by checking how many soldiers are left. The team with most soldiers left will win. The last thing is the most important, since I want to know what team wins the most with which genes.

This project was based on a project of [Yvens Rebouças Serpa](https://github.com/YvensFaos) called [SmartBoats](https://github.com/YvensFaos/SmartBoats). 
It already included a pirate simulation in which boats need to get boxes in order to score points. The self-written code was added and the project was modified to fit my goals. The system and behaviours of the AI are determined by a FSM (Finite State Machines). 

### Finite State Machines
“A finite state machine is a computation model that can be implemented with hardware or software and can be used to stimulate sequential logic and some computer programs.” (Brilliant.org, 2021)
There are 2 types of FSM’s. deterministic finite state machines, also known as deterministic finite automata. The second type is non-deterministic finite state machines, also known as non-deterministic finite automata. The idea of the two different types is the same, but there is a little difference in how they are represented visually. A non-deterministic FSM can transition and be in different states at the same time. This is not possible with deterministic FSM.

![](https://cdn.tutsplus.com/gamedev/uploads/2013/10/fsm_enemy_brain.png)
Figure 1, this is an example of a FSM. It represents the brain of an enemy.

The name basically already tells what this machine does. When a certain condition is met, it gets a state which it follow. In figure 1 this can be attacking or wandering. The way this is done is using functions and when inside of this function a condition is met. It should change state from wandering to attacking.

**Evaluation proposal**: I want to extend the smartboats project to make a "war simulation" using 2 teams fighting each other 
with different mutation rates and evaluate the win rates based on the different mutations.

### References
* Finite State Machines, Brilliant.org, March 24th 2021, from: 
-https://brilliant.org/wiki/finite-state-machines/


# Testing
***
First the 0 has to be determined. This should be around a win rate of 50/50, since the 2 teams have the same genes. After this is set, the starting genes will be changed to see who has the best win chances. The simulation will save who won in which generation. This information will be visualized into a graph on Excel.

### Components
The system that will be used for testing:
CPU: AMD Ryzen 5 2600X @ 3,60GHz
GPU: Zotac GeForce GTX 1080Ti AMP Extreme 11GB
RAM: 16GB – 2400 MHz
MOBO: Gigabyte AB350-Gaming

The system uses a custom cooler to make the temperatures good. There is no overclocking used.
