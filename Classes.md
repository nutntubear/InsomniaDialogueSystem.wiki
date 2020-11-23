# Insomnia Dialogue System - Classes

# Node

***

The Node class is the foundation of the Dialogue System, our template for creating this system where things like Unity's bolt, or Unreal's Kismit and Blue Print editors.

The Node class most basic function is a stores a dialogue passage. This could be a singular response in a conversation, a character thought, a message on a sign, etc. But has much more to it than that. We are designing this system for people that aren't programmers so a Node must have more than that to work.

Nodes are broken up into 3 types based on how many different destinations the node has.

1. "n" node is a normal node which means it only has one destination. Ex: A single dialogue response in a conversation.
2. "b" node is a branching node so this node could lead to multiple nodes in the dialogue system. Ex: A player who has multiple options to say in a conversation. Each leading to a different response.
3. "e" node is a ending node which means it has no destinations after this node. EX: The final response in a conversation or a single message on a sign.

Variables:
* id: Is a unique int assigned to a node that can be used to locate the node when requested.
* type: A char that stores the type of the node, the three types being "n", "b", "e".
* body: The actual text/dialogue that the node is storing.
* speaker: A string that will hold the person speaking the text that is stored in the body variable.
* player: Is a boolen to let us know is the text that is stored in this node going to be something the player themselves will say.

Than each node has 3 sets of lists. That have a int, string, and bool version of themselves. The reason why this happens is the data that is stored in these lists is taken in as type T and once we know what kind of data it exactly is we put it into its proper list.
Lists:
* DialogueEvents: Stores NOT a list of unity events but keys that hold parameters to trigger normal unity events. 
* Destinations: This is a list of the nodes that are directly connected to this one.
* Memory: The memory list stores any player data that could be used to trigger certain dialogue nodes. Memory would store things like items in player inventory, amount of gold the player is caring, choices the player made in previous dialogue options. Info that would then be used in DialogueEvents list.


