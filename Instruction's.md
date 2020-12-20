### The goal of the game is to have the agents (red dots) collect as many Pokémon (blue dots) as they can.
The agents move around by using an algorithm written by us.
 
### How the Algorithm works: 
Every time an agent reaches a vertex, it runs the algorithm again. The algorithm starts by checking which Pokémon is closest to it(also checks if no one else is already going to that Pokémon). 
After it decides which Pokémon is its next target, we check if there are any Pokémon close to the destination Pokémon then it will mark on the close one that the agent will come and get it as well(so that way we don't have another agent going to the same place that were already visiting).

## do you want to play???
* Download the Ex2.jar file and the data folder, then click twice on the jar file and enter you ID and the wanted game level and press start!
* Another option is to open the command line in the package where you saved the jar and the data folder and type:
```
java -jar Ex2.jar <enter_your_id_here> <enter_the_wanted_level_here>
```
and the game will start in the requested game level with requested ID.

## Clone repository:
```
$ git clone https://github.com/Orya-s/OOP-ex2.git       
```

[[https://github.com/Orya-s/OOP-ex2/blob/master/data/level0.png]]
