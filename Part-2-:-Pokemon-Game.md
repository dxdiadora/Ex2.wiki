# background (server,CLpokemon....arenas,levels)
* Based on our ready Data Structure, we were given a structure of a Pokemon Game , in which we had to inspect, review and plan our Strategy to acquire greater score. 
* In this project in order for the game to run, we were given a Server that gets our data and return answers about occurrences.
* The Arena is a 'Place' which allows multiple pokmons and agents to chase them, the arena holds all the game data based on these classes :
> * directed_weighted_graph - This class which represents the base area including paths (edges) between locations.
> * CL_Agent - This class represents our agents on the graph, which we had to find a strategy for our agents using various methods
> * CL_Pokemon - This class is the game Target, every Object stands in a location between 2 nodes of the graph in both ways, and every time an agent grabs the pokemon, they appear in another place (Server decision).

#  Our Algorithm:
* Using our Dijstra algorithm, we filled our hashmaps with relevant graph data including shortest paths from every node to each other in the graph.
* At first we wanted to know the nodes for placing the agents in the best location according to the pokemon values, using the getPokemonHighestValue() method.
* Once we started the game we wanted the Agents to catch the closest pokemon to their location, using the next Method:
> 

* We wanted to ensure that each pokemon is being chased only by one agent, using the next method:
> 
* We arranged the agents in a way that the slowest agent will target the closest pokemon, using the next method:
> 
* By inspecting our algorithm, we noticed a scenario when most of the pokemons could appear close to each other, in that case, we sent our fastest agent to that location, using the next method:
>
