# background (server,CLpokemon....arenas,levels)
* arena 
* cl pokemon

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
