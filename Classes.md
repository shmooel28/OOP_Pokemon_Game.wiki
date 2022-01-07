DiGraph, GraphAlgo , Node
--
for learn about the graph srtuct, visit on my github project https://github.com/shmooel28/OOP_Ex3.git 

Client
--
The client class is the connection for the server game.
from this class you can do the next action:
1)start connection - start the connection for the server

2) start - start the game

3) stop - stop the game

4)get agent - return json file for all the agents, every agent have id, value, src ,dest ,speed and pos

5)get pokemon - return json file for all the Pokemons, every Pokemon  value ,type and pos

6)get info - return json file for the details of the game: num of: pokemon, moves, agent, also the grad, the graph and the stage

7)move - activate all valid choose_next_edge calls.

8)add agent(node id) - put an agent on the game on the node id

9)time to end - returns time to end in mili-seconds str.

10)get graph - return json file of the graph

11)is running - return boolean string if the game is running

12)choose next edge - choosing the next destination for a specific agent.

Game_Algo
--
This class is the main algorithm of the game.
class func:
1) start game loc - place every agent next to pokemon
2) start game agent - add path in start of the game to the next pokemon
3) update pokemon - update the pokemon list
4) update agent - update the agent list
5) update agent speed - for every agent update the speed, pos, dest  and src
6) choose next edge - for every agent choose the next dest
7) next node - This is the main algorithm of the game.
        check if the Agent path is not empty, and retrun the next dest
        if the path is empty, check the next Pokemon that the agent going to catch
        for every pokemon check the value less the distance*10 between the Agent, take 
        the max resulte between all
        the Pokemons, and build a path to that Pokemon, return the first location of 
        the path
8) add path - update the path of Agent to the src of Pokemon, and than to the Pokemon dest, using by Dijkstra algorithm

9) dist - calculation the value of the distance between Agent and Pokemon, use in Dijkstra algorithm

10 check close - for not missing a Pokemon, if thier is agent next to the pokemon call the client


Agent
--
This class represent Agent

Pokemon
--
This class represent Pokémon
function:
1) start end pos -update the src and the dest of a Pokémon
2) is on edge - check if the Pokémon sit on edge.
3) distance -Formula to calculation distance between node and Pokémon

GUI
--
plot the game

Pokemon_Game
--
the main class that running all the classes