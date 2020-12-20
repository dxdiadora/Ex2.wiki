# Background (Arena, CL_Pokemon, CL_Agent, MoveAgents )
* Based on our ready Data Structure, we were given a structure of a Pokemon Game , in which we had to inspect, review and plan our Strategy to acquire greater score. 
* In this project in order for the game to run, we were given a Server that gets our data and return answers about occurrences.
* The Arena is a 'Place' which allows multiple pokmons and agents to chase them, the arena holds all the game data based on these classes :
> * directed_weighted_graph - This class which represents the base area including paths (edges) between locations.
> * CL_Agent - This class represents our agents on the graph, which we had to find a strategy for our agents using various methods
> * CL_Pokemon - This class is the game Target, every Object stands in a location between 2 nodes of the graph in both ways, and every time an agent grabs the pokemon, they appear in another place (Server decision).
#  Our Algorithms:
## Preparations
* Using our Dijkstra algorithm, we filled our hashmaps with relevant graph data including shortest paths from every node to each other in the graph.
In order to find all the easiest directions, lowest weights we implemented 2 methods in arena:
> *  getWays() - builds a Hashmap containing all the data about choosing the right direction when you want to move from x to y.
> *  getWaysWeight() - builds a Hashmap that hold all the lengths of the shortest roads between nodes inside our graph. 
* At first we wanted to know the nodes for placing the agents in the best location according to the pokemon values, using the getPokemonHighestValue() method.
## Game Strategy Methods:
* Once game is started we arranged the agents in a way that the slowest agent will get a target pokemon first , using the next method:
> * goAgentA() - this method rearranges all agents in a list by their speed.
* and then we found the closest pokemon for every agent (Normal scenario) , using the next Method:
> * getPokemonClosestPlace() - Extract a pokemon target from a List acorrding to shorter path (weight).

* We wanted to ensure that each pokemon is being chased only by one agent, using a Hashmap with data about each agent Target and a pokemon, we could make a list of available pokemons (Ready to catch). 

* By inspecting our algorithm, we noticed a scenario when most of the pokemons could appear close to each other (Special scenario), in that case, we sent our fastest agent to that location, using the next method to discover how many pokemons around a location:
> * NearbyPoke() - this method counts how many pokemons are "Epsilon" far away from a desired location in the graph.
> * Midweight() - this method computes "Epsilon" - in order to find a good "Epsilon" for NearbyPoke.
## Moving Agents process.
The process of the game is based on 1 main function, that gives orders to every Agent, using all of our Data to compute good targets for every agent.
Our idea was to make a smart decision about each agent.
The method MoveAgent and how it works:
> *  moveAgants: every run, at first get all Data from server, keep track on currently available pokemons, decide whether to go to a special location, or normal.
if theres a place with many pokemons around, fastest agent will go there. If there is no group of pokemons, give orders by default (agent - closest pokemon)
