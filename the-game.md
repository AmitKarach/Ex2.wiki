# how the game works

we enter a level number and we get from the server a graph and a list of Pokémon and a number of agents for this level.

## init the game:
we start the game by creating agents and puting them next to the pokemon with the biggest value, then we start the game 

## move agents
while an agent is on the move on an edge he has an destination node but when he gets to this node his destination becomes -1 , then we need to choose a new destination node for him with nextNode.

## choosing the next node
when we need to choose the next node first we need an update on our list of pokemons 
after that we need to find the closest pokemon to the src node of our agent that is note signed to anther agent if he is we need to check if the other agent is closer to this then we are if so we need dont go to him and we find anther close pokemon thats how we make sure that we dont send two agents to the same pokemon
since we cant with our algorithm force the closest route to be through a specific node then we cant just do the shourtesPath between the dest of the edge on which the Pokémon is sitting and the src of the agent becouse maby there is a closere rout that doesn't go on this edge thats why we need to send the agent to the src of the edge of the Pokémon and our agent src and after he gets there we send him to the distention of the edge. 

# our levels scours
   ![](https://github.com/AmitKarach/Ex2/raw/master/picture/scoreTabale.png)