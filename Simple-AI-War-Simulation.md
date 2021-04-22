# Simple AI War Simulation
***
## Description
With artificial intelligence becoming more and more complex with way more techniques, it's important to know how it works. This project simulates a very basic and simple war with 2 teams attacking each other and after every battle a new battle starts with the 2 teams. With every new battle the 2 teams can change based on mutation with randomly changing different parameters. This means that a genetic algorithm is included as well. After every battle the team with most soldiers left will win.

The goal is to test which starting genes are the most important for winning a basic war. The AI wanders around by getting a random position on the map and walking to there. When it spots someone of the other team it will follow this enemy and when it's in a certain range, it will attack. There are 2 different attacks, the first one is shooting. It will shoot from a certain range which is determined in the genes. The other attack is melee. When a soldier gets in the melee range it will attack. The best soldier is determined by the amount of kills and the best team is determined by checking how many soldiers are left. The team with most soldiers left will win. The last thing is the most important, since I want to know what team wins the most with which genes. <br/>

![An example of the simulation](https://github.com/BJorrit/SmartBoats/blob/master/Wiki/PictureOfSimulation.png) <br/>
_This is what the simulation looks like._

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
_Figure 2, this is an example of a FSM. It represents the brain of an enemy._

In figure 2 you can basically see how a FSM works. At first it wanders, then when it sees an enemy it will attack until it has low health. Then it will try to evade and get more health, unless the player gets idle, then it will see an opportunity and change back to attack. 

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

## Base Test
For testing I am using Notepad to save generations and who won. I will also save the amount of the army left for both teams to make it possible to see how dominating the winning team is. The genes we want to keep track of will also be saved in a .txt file. These results will be put in Excel and graphs will be made there. For every test I will run 1000 generations.

For the first test, which is used to set a 0-point. The genes were all set to the same at the start. The chance to get a mutation is 35% and the mutation factor is 3.5. These genes will be the base, and will not be changed unless a certain gene needs to be tested. When this is the case, it will be mentioned. The starting genes looked like this: <br/>
![The starting genes for the first test.](https://github.com/BJorrit/SmartBoats/blob/master/Wiki/NeutralTest2StartingGenes.png) <br/>
_The base genes for the tests_

There are 4 genes which we will test:
* Follow Speed: When the soldier sees an enemy it will follow it, the follow speed determines how fast the soldier will follow.
* Wander Speed: When the soldier is looking for an enemy, the wander speed is how fast it's walking.
* Checking Radius: This gene is basically how far the soldier can look.
* Attack Range: This gene determines from how far a soldier can attack.

When we look at the graph of who won the most it was indeed close to 50/50, which means that this test works. Now that we tested this, it's time to change the genes to see which gene is indeed the most important to win a war. <br/>

![The winning rates for the first test.](https://github.com/BJorrit/SmartBoats/blob/master/Wiki/NeutralTestWinGraph.png) <br/>
_The winning rates for the first test_

This is the graph which shows how many soldiers were left after every round. To make it more readable, the average of every 10 rounds was picked, otherwise there would be a lot of lines and it would be very challenging to find any conclusions. Based on this it is safe to conclude that it happens in waves. The constantly mutating genes sometimes get good, but can decrease later bit by bit, overall the result is 50/50, which is what we wanted.
![The counting of remaining soldiers for the first test](https://github.com/BJorrit/SmartBoats/blob/master/Wiki/NeutralTestSoldiersLeft.png) <br/>
_The winning rates for the first test decided by the amount of soldiers left for both teams._

## Movement Test
Now we have to test which way of movement is the best. For the red team, the genes of the speed of the wandering speed were set to 25. For the blue AI the following speed was set to 25. This is also being kept in a graph to see what the mutation does and how it changes over time. Wandering speeds make it easier to find enemies, because you can cover more surface. Following speeds make it easier to follow the enemy once they spot one. The rest of the genes stay the same. To see if it really does something there are 3 things we have to track. The wander gene of the red AI, the following gene of the blue AI and how the wins are divided. <br/>

![How the winning goes for the movement test](https://github.com/BJorrit/SmartBoats/blob/master/Wiki/MovementTestSoldiersLeft.png) <br/>
_The winning rates for the movement test._

What we see here that it the wins are equally divided overall, except for generation 200-550. Here, red is dominating. The only weird thing that we see here is that when the following speed increases, the win rate for the other team increases. Around generation 600, the following speed decreases for the blue AI, but the wandering speed for the Red AI increases at the same rate, this is why the win rate stays 50/50. This will then continue until generation 1000.
![How the genes go for the movement test](https://github.com/BJorrit/SmartBoats/blob/master/Wiki/MovementTestGenes.png) <br/>
_The chart of how the tested movement genes go._

## Range Test
The next thing that was tested was the importance of the range. There are 2 different ranges, one of them is how far the AI can see. The other one is the range that an AI can shoot. The radius genes of the blue army was changed to 25 instead of 2. For the red AI the range gene was changed to 25 instead of 2. 

### Attack Range
We see a slight relation between the attack range and the amount of winning, however this is not always the case. From generation 200-750 we see that the lines of the soldiers left vs the attack range follow each other. This means that after some generations this becomes relevant. <br/>

![How the winning rate goes for the radius test vs the attack range for the radius test](https://github.com/BJorrit/SmartBoats/blob/master/Wiki/RadiusTestRange.png) <br/>
_The winning rates vs the attack range for the radius test._

### Checking Radius
For the relation between the winning rate and the checking radius it's a little different. We can see that at the beginning it makes a lot of difference. But from generation 100-300 it seems to not really make a difference whether it's high or low. This might be due to the other mutations happening. After generation 300 red is dominating blue until generation 700. After generation 700 it seems to find it's balance and even though red still wins, it's way closer than the earlier generations. <br/>

![How the winning rate goes for the radius test vs the checking radius for the radius test](https://github.com/BJorrit/SmartBoats/blob/master/Wiki/RadiusTestRadius.png) <br/>
_The winning rates vs the checking radius for the radius test._

## Final Test
For the final test, we need to test which kind of genes make the biggest difference. There are 2 main types of genes. One of them being the movement, and the other one being the range. The blue army got the genes of the speed. The wandering and following speed were set to 25. The rest stayed normal. For the red army, the attack and checking range were set to 25 and the rest stayed normal. I created something that would average both speed genes and range genes. <br/>

### Range Comparison
![How the winning rate goes vs the average range for the final test](https://github.com/BJorrit/SmartBoats/blob/master/Wiki/FinalTestRange.png) <br/>
_The winning rates vs the average range genes for the final._

This gives us a very interesting insight. We can see that the lines almost exactly follow the win rate. The red army starts with a better range, which means that they are dominating. From generation 200-650, the gap between the 2 averages of the different armies is very big and the winning rate of red also is higher there, except for some exceptions. This means that range is very important for the winning range. For the last 250 generations the 2 averages stay pretty balanced, this means that the winning rates also balance pretty well.

### Speed Comparison
![How the winning rate goes vs the average speed for the final test](https://github.com/BJorrit/SmartBoats/blob/master/Wiki/FinalTestSpeed.png) <br/>
_The winning rates vs the average speed genes for the final._

At first glance it looks like speed doesn't influence anything, however this is not entirely true. at the start of the simulation, the winning rates are relatively close. This is also the case for the last 200 generations. For the start and the end of the simulation you can see that the average speed is higher for blue. This might be a sign that it doesn't determine the war, but it helps a little.

## Conclusion
First, we can conclude that the range genes make the most difference, so those are the most important. This is also normal, because in a real war, you have the lead, because you have more time to focus on the enemy. Speed also makes a little difference, but it's not the most important in this case.

For the 2 range genes, we can conclude that the attack range makes the biggest difference, if your checking radius is high, you can spot an enemy, but if that enemy would be better at shooting, so it can shoot from further away, you are still very likely to lose. That is why the attack range is important.
For the 2 speed genes, the wandering speed is the most important, because finding an enemy is extremely important in order to attack the enemy.

Based on all these test, it's easy to say that the attack range is the most important gene. If this is low, the chance of surviving decreased extremely fast.