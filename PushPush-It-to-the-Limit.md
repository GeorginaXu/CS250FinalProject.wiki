# **1. Introduction**
### What is PushPush Game?
PushPush is a “sliding blocks” game with the following rules:
* A robot pushes blocks to move between given start and finish (goal) positions
* The robot can only push 1 block at a time
* Each block slides the full extent of the available empty space in the direction it was pushed

![](http://3.bp.blogspot.com/-E3D_HW-yG_g/UDq1WmzAP0I/AAAAAAAABEU/DSbwf6MNOdk/s1600/yoshio.jpg)
***

# **2. Reduction Proof: PushPush in 3D is NP-Hard**
### Terminology
* **Gadget**: a small tool that has a particular function
* **One-way Gadget**: the robot can travel from x to y, but not from y to x. Once the robot has traveled from x to y, however, it can move from y to x

[[https://github.com/GeorginaXu/CS250FinalProject/blob/master/Desktop/CS250/finalProject/image1.jpg]] [[https://github.com/GeorginaXu/CS250FinalProject/blob/master/Desktop/CS250/finalProject/image2.jpg]]
***

* **Fork Gadget**: the robot can move from x to y, or from x to z. However, if the robot chooses (x → y) then it cannot move from (x → z); If the robot moves from (x → z), then it cannot move from (x → y)

[[https://github.com/GeorginaXu/CS250FinalProject/blob/master/Desktop/CS250/finalProject/3.jpg]]
[[https://github.com/GeorginaXu/CS250FinalProject/blob/master/Desktop/CS250/finalProject/4.jpg]]
***

* **Clause Component**: The robot can pass from x to y of a clause component if at least one block is pushed into it along an attached wire (a, b, or c)

[[https://github.com/GeorginaXu/CS250FinalProject/blob/master/Desktop/CS250/finalProject/5.jpg]]

_(blocks in the middle are not pushed so the robot can't pass the clause)_

[[https://github.com/GeorginaXu/CS250FinalProject/blob/master/Desktop/CS250/finalProject/6.jpg]]

_(one block is pushed into the wire so the robot can pass the clause)_
***

* **Variable-Setting Component**:
  * A variable gadget begins with a Fork Gadget, followed by two paths (F or T), each with attached wires exiting to the right
  * Then it merges the the T and F paths via One-Way gadget, which prevents the robot from traveling both paths

[[https://github.com/GeorginaXu/CS250FinalProject/blob/master/Desktop/CS250/finalProject/7.jpg]]
[[https://github.com/GeorginaXu/CS250FinalProject/blob/master/Desktop/CS250/finalProject/8.jpg]]
***

### Reduction: SAT ≤p PushPush
[[https://github.com/GeorginaXu/CS250FinalProject/blob/master/Desktop/CS250/finalProject/10.jpg]]

The graph above demonstrates the complete reduction model for PushPush, which is constructed by 3 variables and 4 clauses. The SAT formula we use here is:

**(x1 ∨ x2) ∧ (x1 ∨ ¬x2) ∧ (¬x1 ∨ x2 ∨ x3) ∧ (¬x1 ∨ ¬x3)**

To go from the Starting position s to the Destination t, the robot must follow the path below: 
* First, the robot must go through each Variable Gadget one by one
* Then it follows the wire from x3 to C1
* it must successfully go through all Clauses

Thus, the robot can only go from s to t when the SAT formula (x1 ∨ x2) ∧ (x1 ∨ ¬x2) ∧ (¬x1 ∨ x2 ∨ x3) ∧ (¬x1 ∨ ¬x3) has a satisfiable assignment. On the other direction, there exists a satisfiable assignment for SAT if the robot can successfully go from s to t, as all variable gadgets are satisfied. 

***

# 3. Reflection
* The reduction proof is simple to understand, as it echoes with what we have learned about SAT in class. 
* In addition, the proof is cohesive and succinct, and is made clear through the use of diagrams and graphs. The visual illustration successfully reminds readers of the actual interface of "PushPush" game and thus makes it easier for readers to understand how the robot behaves in the model.
* The terminology, such as gadgets and variable components, were confusing at first. However, the author of the paper, Professor Joseph O'Rourke, was very helpful. We scheduled an individual meeting with him, during which he explained the definition to us and elaborated more on the proof.

* The result of the paper satisfied our objective for this project. The reduction proof in this paper provided a strong foundation for all future works that tried to prove the complexity of arcade games.
* With the understanding of the proof technique in this paper, we further read the proofs about the NP-hardness of Super Mario Bros, Donkey Kong, and several other classical Nintendo games. More and more video games were thereafter proven to be computationally hard. This area of study has attracted much more attention in academia. 

* An area for future improvement can be expanding the reduction proof to 2D. In 3D, the crossover between two paths is not in the same dimension, and thus it is not fully discussed. If the topic is expanded to PushPush in 2D, more discussion about the crossover are needed. 
* Another area for future improvement can be eliminating some constraints on the robot. For example, in this paper, the robot is constrained to "only push 1 block at one time." If this constraint is taken away, the problem and model will become more complicated. We believe it will be interesting to see if the reduction proof still holds without the constraints.

***

# 4. Reference
* [O'Rourke, Joseph and The Smith Problem Solving Group, "PushPush is NP-Hard in 3D" (1999).          Computer Science: Faculty Publications. 73.](http://scholarworks.smith.edu/csc_facpubs/73) 

* [Demaine, Martin L.; Demaine, Erik D.; O'Rourke, Joseph,  “PushPush and Push-1 are NP-hard in  2D.” In Proceedings of the 12th Annual Canadian Conference on Computational Geometry, August 2000, pages 211–219.](https://arxiv.org/abs/cs/0007021)

* [Aloupis, Greg; Demaine, Erik D.; Guo, Alan; Viglietta, Giovanni, “Classic Nintendo Games are  (Computationally) Hard.” In Proceedings of International Conference on Fun with Algorithms, 2014, pages 40-51. ](https://arxiv.org/abs/1203.1895)

***

# 5. Our Team
### Hafsah Hanif:
Hafsah is a sophomore Computer Science and Government double major at Smith College. Her contribution to this project includes, but is not limited to: making the presentation slides, creating a clear illustration, and making the animation demo for reduction proof. Hafsah is also the quality assurance of this project. She is responsible for looking over all of our work and making sure that there are no flaws in our logic, grammatical mistakes, and inappropriate citations. In addition, as a person who hasn't played PushPush before, Hafsah helped the team make the project more accessible by creating a game description that is easy-to-understand for everyone. 

### Georgina Xu: 
Georgina is a sophomore Computer Science major at Smith College. Her contribution to this project includes creating the Wiki page that you are reading right now. She also met with professor Joseph O'Rourke, the author of "PushPush in 3D is NP-Hard," to discuss more about the paper and the reduction proof. She outlined the project, and made sure all team members understood the purpose of PushPush, and the proof methodology. Moreover, as an experienced player of arcade video games, Georgina introduced the game to the team and scoped the project domain so that it doesn't touch gaming terminology, and doesn't make any assumption about the background of the audience. 