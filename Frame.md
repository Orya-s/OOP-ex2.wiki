**Arena **class represents a multi Agents Arena which move on a graph and grabs Pokémon.
has a constructor, which builds a graph, which you can set Pokémon and agents on.  Has getters, checks if there is a Pokémon on edge….

**MyFrame **class represents a GUI class to present a game on a graph(Frame is resizable). In order of making the image stable we drew the graphics on a panel which is located on the frame.  The frame(panel) prints the graph, agents, Pokémon, time left to the end, and the amount of points each agent has collected.

**MyLoginFrame **class represents a GUI class to present a login window for the game. It has two windows’, one in which you place you ID and one where you place the level you would like to play (0-23).  Note: default if nothing is entered, plays level 11.

**CL_Agent **class represents an agent in the game. It has a constructor, it updates the location of agents by reading a json file, and can also sent out to json file its information. Has getters, and setters for the value of Pokémon’s he has received so far, for next node and current node, for speed…

**CL_Pokemon **class represents a Pokémon in the game. . It has a constructor, reads where the Pokémon are from json string. Has getters and setters for the Pokémon edge location, location, value, type.

**Ex2 **class represent the main function on which this project works. Ex2 uses all the other class we have created in order to catch as many Pokémon as possible. Starts by creating login frame, where we receive wanted level and player ID.
Next its starts the game with given level and ID with the main frame. 
The Algorithm: We start by marking each of the graph’s nodes with -1, so that way the agents know that no one is on there way to that edge. Next we check for each agent where his destination is(the source node of wanted Pokémon) and mark on the HashMap that someone is heading there(to make sure no one else will go there as well. 
After picking the destination we make sure the agent is not marked as going to another node, and then we check if there are any other close Pokémon so we can mark the agent on them and that way make sure no one else will “waste” their time going to it. 
And final when the agent reaches the source node of the Pokémon it makes the “final” move and collects the Pokémon.
At first the agent is asked to make a move rarely because he moves slowly, later on the game when the agent receives more points he starts moving faster So we call move more frequently (in order that the agent won’t pass a Pokémon without collecting it).
  