# Insomnia Dialogue System - Classes

# Node

***

The Node class is the foundation of the Dialogue System, our template for creating this system where things like Unity's bolt, or Unreal's Kismit and Blue Print editors.

The Node class most basic function is a stores a dialogue passage. This could be a singular response in a conversation, a character thought, a message on a sign, etc. But has much more to it than that. We are designing this system for people that aren't programmers so a Node must have more than that to work.

Nodes are broken up into 3 types
1. "n" node is a normal node which means it only has one destination. Ex: A single dialouge response in a conversation.
2. "b" node is a branching node so this node could lead to multiple nodes in the dialogue system. Ex: A player who has multiple options to say in a conversation. Each leading to a different response.
3. "e" node is a ending node which means it has no destinations after this node. EX: The final response in a conversation or a single message on a sign.
