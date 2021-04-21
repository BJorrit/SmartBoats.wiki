# Simple AI War Simulation
***
## Description
With artificial intelligence becoming more and more complex with way more techniques, it's important to know how it works. This project simulates a very basic and simple war with 2 teams attacking each other and after every battle a new battle starts with the 2 teams. With every new battle the 2 teams can change based on mutation with randomly changing different parameters. This means that a genetic algorithm is included as well. After every battle the team with most soldiers left will win.

The goal is to test which starting genes are the most important for winning a basic war. The AI wanders around by getting a random position on the map and walking to there. When it spots someone of the other team it will follow this enemy and when it's in a certain range, it will attack. The best soldier is determined by the amount of kills and the best team is determined by checking how many soldiers are left. The team with most soldiers left will win. The last thing is the most important, since I want to know what team wins the most with which genes.

**Evaluation proposal**: I want to extend the SmartBoats project to make a "war simulation" using 2 teams fighting each other 
with different mutation rates and evaluate the win rates based on the different mutations.

This project was based on a project of [Yvens Rebouças Serpa](https://github.com/YvensFaos) called [SmartBoats](https://github.com/YvensFaos/SmartBoats). 
It already included a pirate simulation in which boats need to get boxes in order to score points. This was already a working simulation. After analyzing how this simulation worked, the self-written code was implemented to match my own goals. The self-written code included the AI and the way of saving data. The AI uses a Finite State Machine (FSM) using different genes like speed, which can change, so it will solve the problem faster or slower depending on the mutation. This will eventually show which army is better.

### Finite State Machines
Finite state machines are one of the most recommended ways of implementing AI according to the internet.
“A finite state machine is a computation model that can be implemented with hardware or software and can be used to stimulate sequential logic and some computer programs.” (Brilliant.org, 2021)
There are 2 types of Finite State Machines(FSM). deterministic finite state machines, also known as deterministic finite automata. The second type is non-deterministic finite state machines, also known as non-deterministic finite automata. The idea of the two different types is the same, but there is a little difference in how they are represented visually. A non-deterministic FSM can transition and be in different states at the same time. This is not possible with deterministic FSM.

Finite State Machines are fairly simple to program, easy to understand, debug and you can solve most behaviors with it. They are used to simply divide every behavior in states and when a certain condition is met, these states can change easily. The main goal of AI is to show intelligence. Most of the time the player is the one who determines if the AI is behaving reasonably. It's possible to make it very hard for yourself, but FSM is a good solution to this. If there's a correct behavior which happens when a reasonable condition is met, the player will often find it a logical behavior.
Finite State machines aren't always a good thing. They can be poorly structured and scaled. When continuing on the project, it can get very chaotic. When it's not well-structured it will get very challenging to maintain as new states are programmed.

![](https://github.com/BJorrit/SmartBoats/blob/master/Wiki/FSMExample.png) <br/>
Figure 1, this is an example of a FSM. It represents the brain of an enemy.

In this figure you can basically see how a FSM works. At first it wanders, then when it sees an enemy it will attack until it has low health. Then it will try to evade and get more health, unless the player gets idle, then it will see an opportunity and change back to attack. 

### References
* Karleigh Moore and Dishant Gupta, Finite State Machines, March 24th 2021, from: <br/>
-https://brilliant.org/wiki/finite-state-machines/
*  Fernando Bevilacqua, Finite-State Machines: Theory and Implementation, October 24th 2013 from: <br/>
-https://gamedevelopment.tutsplus.com/tutorials/finite-state-machines-theory-and-implementation--gamedev-11867
* Sweetser, Penelope & Wiles, Janet (2002) Current AI in games : a review., Australian Journal of Intelligent Information Processing Systems, 8(1), pp.
24-42. <br/>
-https://eprints.qut.edu.au/45741/

# Testing
***
For testing I am using Notepad to save generations and who won. I will also save the amount of the army left for both teams to make it possible to see how dominating the winning team is. These results will be put in Excel and graphs will be made there.
![](https://github.com/BJorrit/SmartBoats/blob/master/Wiki/NeutralTest1.png)

### Components
* Lenovo Legion Y540
* CPU: intel i5 9300H
* GPU: GeForce RTX 2060
* RAM: 16GB @ 2666MHz
