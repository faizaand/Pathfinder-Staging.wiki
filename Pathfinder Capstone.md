Up to this point, you have learned the fundamentals of ROS development, as well 
as interacted with Python and C++ concepts and syntax. It's time to synthesize
what you've learned in this Capstone project. In this project, you will code up 
two nodes -- one in Python and one in C++ -- that, together, will read a list of
movement instructions and command the turtle to follow them. You will design the
format for specifying these instructions, write the parser node that converts 
them from text to some internal data structure you cook up, and finally, 
write the node that sends the parsed instructions to the turtle! But before we 
dive into the project, you need to learn a few new concepts.

# How do nodes talk to each other?

As we discussed before, our ROS-based system is comprised of dozens of independent 
programs called *nodes*. Since they're all running in their own processes, they 
all execute independently of one another. That is, one node can't affect the 
execution of instructions or state of another node by directly accessing and 
changing the variables inside of it. But obviously, the nodes have to work together 
or else there's no way the system would result in a coherent robot! 

It turns out that this problem is a really common one; in fact, you interact 
with it every day, using a little something called the Internet. We can observe 
that the structure of our node-based system is not too different from the 
structure of the Internet: a series of isolated programs communicating over a 
network. In the case of the Internet, those isolated programs are the web servers
that we fetch data from, and they, too, fetch data from each other. How does this 
flow of data between computers work? When you navigate to a website, you send a
*request* to that website's server asking for the contents of the page. In return,
the website sends you a *response* containing exactly what you asked for: text, 
stylesheets, scripts, images, etc. This is true for every interaction the Internet; 
when Google shows you the weather in its results page, it had to make a *request* 
to a weather website and got a *response* containing all that weather data. 

We actually solve the problem of inter-node communication in exactly the same 
way. There is an interface in ROS that accomplishes what I just described, called a
**service**. A service is basically two messages: a *request* and a *response*.
They are defined in a `.srv` file, which follows the same format as the `.msg` 
file that we saw earlier, except now it contains the format of two messages, 
both the request and the response. For example, you might have a service called
`GetBatteryPercentage.srv` that you can send a request to, and it responds with
the current battery level of the rover. You might have other services like 
`GetMotorVelocity.srv` (with a request parameter telling the service 
which motor you're asking about), `SetMotorVelocity.srv` (with yet another 
parameter telling the service what velocity to set the motor to), and more. 
In fact, the CMR codebase used to make extensive use of services to run the
entire rover.

Wait, *used to?!* Yes, used to. One of the big drawbacks of services is that 
they are very opaque; you can't get any feedback on the status of a service 
until after it has finished its execution and responded. There's also no way to
set a *timeout*, a time limit on its execution before giving up, on a request to 
a service. That means you could potentially wait forever for the result of sending 
a request to a service, and you wouldn't even know what's going on inside. Annoying.
Instead, we turn to a quite similar solution that solves these problems: **actions**.

# What are Actions?

> This section is mostly a summary of the official [actionlib](http://wiki.ros.org/actionlib).
> Check there if you're hungry for more information after reading this section.

Actions are *very* similar to services in that they work as follows: you send 
a request to a node, that node does some work, and then that node responds to you 
with the results. The person who sends the request is called the **client**. 
The person who receives the request, does the work, and sends the response is 
called the **server**. This is how they talk to each other:

![Client-Server Interaction Diagram](assets/capstone-client-server.png)

There may be an unfamiliar word in this diagram: **callbacks**. A callback is a 
function, passed as an *argument* to another function, that is called after some 
work is done. That may seem a little abstract, so here's a concrete example. When 
you send a request to an action server, you also send along a *callback* that 
takes in the response as an argument. When the action server responds, your 
callback function will be called which will have access to the response data. 
The reason it's called a callback function is because it doesn't execute right 
away; it's called back later.

Where services had two parts, the request and the response, the action server 
actually has *three* parts:
* **Goal**: a request. Clients send goals to servers, which tell the server 
to accomplish a certain task. Goals are messages that contain certain parameters
about the task. For example, to move the base of the rover, the goal would be a 
[Pose](https://docs.ros.org/en/noetic/api/geometry_msgs/html/msg/Pose.html) 
message with information about where the rover shold go.

* **Feedback**: for goals that take a long time, a server can periodically send 
incremental feedback to the client about the progress of the goal. For example, 
while the rover is moving to a point, it might tell the client where the rover 
is along its path. 

* **Result**: a response. Servers send results to clients exactly once, when the 
action is completed. For example, once the rover is done moving to the point, 
the result will tell the client that the move was completed successfully. 

Actions are specified using `.action` files. Here's an example action, called
`DoDishes.action`:

```
# Define the goal
uint32 dishwasher_id  # Specify which dishwasher we want to use
---
# Define the result
uint32 total_dishes_cleaned
---
# Define a feedback message
float32 percent_complete
```

Under the hood, the action library will generate six messages for your node:
* DoDishesAction.msg
* DoDishesActionGoal.msg
* DoDishesActionResult.msg
* DoDishesActionFeedback.msg
* DoDishesGoal.msg
* DoDishesResult.msg
* DoDishesFeedback.msg

You don't have to worry about what all these messages end up containing, but 
what you do need to notice is that you've seen messages before. *Surprise!* 
Actions are just an abstraction on top of the familiar topics and messages 
we saw before! It's just a lot easier to manage a single action instead of 
six individual messages, don't you think? 

This is all you need to know conceptually about actions to complete 
the capstone project. We'll walk through how to actually create actions 
once we get to that step in the project.

# The Capstone Project

I've broken the project down into a bunch of steps, so that it's easier to
spread out the work. Please feel free to reach out to your buddy if you have 
any questions. This project is open ended, and you are encouraged to be creative 
with how you implement your turtle script parser and runner.

## 0. Designing the turtle scripting format

TODO: Finish

## 1. Creating the package

TODO: Finish

## 2. Creating the parser

TODO: Finish

## 3. Creating the runner

> **Fun fact:** Despite the name of this node, turtles cannot run. They're actually
> well-known for being really slow.

TODO: Finish

## 4. Tying it all together

TODO: Finish
