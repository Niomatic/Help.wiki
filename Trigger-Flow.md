# Investigating Trigger Flow Concept in Graphical Programming
A method for designing and constructing software based on graphical programming, in which all sorts of loops and conditions, and the execution sequence of the program, Thread, handler, and other programming structures are created by Trigger and interrupt signals. In this method by adding trigger inputs and outputs to the application blocks, the user can design a variety of simple and complex structures to execute the program or generate new structures to execute the program directly with loops, threads, and tasks with executive and complex connection sequences. the term "Thread" is given to each number of connected blocks which are connected through the trigger. Threads which have a return, or an automatic re-run mechanism, or are conditional, will form a loop.


If you are interested in developing an Applet-based product or software, you can send a message via my Twitter or LinkedIn account, I can give you the latest information about this platform, you can also send me your feedback and leave your suggestions.


A loop or a summation of loops which are connected by a trigger is called a "task". In this method, each block is executed by a trigger command which has received from another block. Blocks can also be executed by trigger systems internal commands, such as the conditions for receiving a command via the Internet or the cloud or the hardware which is attached to the system. Interrupts are triggers which are applied to the block by the system.

To execute any desired block at the beginning of the program, the bootstrap property is defined for the block which specifies the starting points of the program. The program can contain several starting points. This structure makes it possible to run programs simultaneously and in the multi-threads mode so that each loop or set of programs is introduced as a task, and each task contains several desired threads that can be associated with the connection of the Trigger signals or interrupt definition in parallel or series. This allows you to take advantage of the maximum CPU capability and respond simultaneously to multiple requests or define the terms of execution and cancellation in the program at any point of the program, with preferred priorities. By designing a Data Map Supervisor (DMS) we are able to implement this structure in all programming languages with minimal CPU and memory consumption. With the help of designed DMS, there is the possibility of using the maximum capacity created by this structure in order to build and execute the optimal multi-tasking and multi-threading software.
## Data Flow vs Trigger Flow in software development
The methods provided by graphical programming software are based on the implementation of the program due to the order of data flow, data lines or the arrangement of apparent blocks or control flow and execution flow in the program. In order to create basic programming structures such as loops, conditions, or to specify the execution order of independent blocks, it is necessary to design blocks or graphical structures which include the desired blocks.

For instance, a control loop investigates a system's process which includes a large number of sensor inputs, each of which sends information in different time intervals and orders are also sent by the user in order to control or monitor the information inside this loop. By the help of this invention, it is easy to control the number of parameters with the minimum required blocks and enter data in the processing procedure according to the user's requirements. You can also run or stop a part of a program by user's commands regardless of the current status of the program.
## Trigger in visual programming
Typical programming includes text-based programming languages like C, C++, Java, and FORTRAN, and so on. These programming languages are running and interpreted into the machine language by the compiler. Programming in this way requires Technical information and high programming training. Graphical programming has been developed to simplify programming. In this method, the program is created by placing blocks and drawing lines between data and blocks.

Graphical programming blocks include a number of input/output connectors (signal connectors) and a "trigger in" or "trigger out" connector. Each block identifies a process by receiving a command via a trigger pin (as an external interrupt) or an internal interrupt (created inside the block) indicates the very beginning of a process.

Each block is in the form of a circle or rectangle, or any two-dimensional or three-dimensional geometric shape, and the connection between the blocks is done in the schematic section in a two-dimensional environment (page) or a three-dimensional environment.

The program structure is based on the implementation of the blocks due to the interrupt signal or the input trigger of each block.

The program consists of two sections: Back Panel and Front Panel. Designation of all parts of the software is created by putting blocks and connecting connectors together and the user interface is designed and built in the Front Panel.

![Block presentation structure]( https://raw.githubusercontent.com/Niomatic/Help/master/help/images/one-block-nio.png )
Each occurrence invoked by environmental factors, system processes, or the user flows into the program, activates a chain of occurrences that follows an independent process of data flow. The complexity of data management and the implementation process is one of the strengths in Nio's architecture.

## The structure of a simple program consists of three blocks
![The structure of a simple program consists of three blocks](https://raw.githubusercontent.com/Niomatic/Help/master/help/images/process-3-blocks.png)

## Trigger Resources
![Trigger Resources](https://raw.githubusercontent.com/Niomatic/Help/master/help/images/trigger-resources.png)

