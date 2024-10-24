# Introduction
[Embodied agents](https://github.com/nasa-jpl/rosa/wiki/FAQ#what-are-embodied-agents) like **ROSA** are revolutionizing the way we interact with complex robotic systems. By leveraging the power of Large Language Models (LLMs) and custom tools, ROSA can execute complex workflows, chain together sequences of tool calls, and automate routine tasks for debugging and troubleshooting robotic systems built on ROS. Unlike traditional methods, ROSA can perform multiple operations in parallel, significantly reducing the time spent waiting for responses and aggregating results. This guide will demonstrate how to use ROSA to inspect, debug, and troubleshoot live ROS systems using natural language, and how to maximize the efficiency of your development and operations.

> [!Important]
> This guide is a work-in-progress. Please check back regularly for updates.

# Basics

ROSA simplifies interaction with your ROS system by allowing you to use natural language queries to perform common tasks. Instead of manually typing commands into the terminal, you can ask simply as ROSA, and it will use its suite of tools to provide you with the information you need.

## Listing Primitives

One of the most fundamental tools in the ROS developers toolbox is the ability to get lists of running `nodes`, `topics`, `services`, and so on. This is usually done in the CLI using the `list` subcommand (e.g. `rosnode list` and `ros2 topic list`). ROSA is well-equipped to make this easier than ever by applying filters and formatting the output in Markdown. For example, to get a list of all active nodes in your ROS system, you can simply ask ROSA:

> **User:** "Give me a list of nodes."

ROSA will process your request and utilize its built-in tools to retrieve the information:

> **ROSA:**
> 
> ```
> Here are the active nodes:
> 
> - /turtlebot3_core
> - /turtlebot3_teleop
> - /rviz
> - /rosout
> - /my_custom_node
> 
> Is there anything else you'd like to know?
> ```

> [!Tip]
> ROSA can easily provide information from multiple sources, all from a single query. 
> 
> **Try compound queries like: "Give me a list of nodes, topics, services, parameters, and log files."**


## Using Filters and Namespaces
Have you ever tried to get a list of ROS topics using the CLI, only to find the list is far too long? If so, you most likely use a tool like [`grep`](https://man7.org/linux/man-pages/man1/grep.1.html) to limit the output based on a pattern. ROSA can perform these same filtering options using regular expressions. Simply specify the filters you want to apply using natural language, and ROSA will automatically apply the filters for you. For example:


> **User:** "Show me all of the camera topics."

ROSA will understand that you only want to see topics with the word "camera" in it.

> **ROSA:**
> 
> ```
> Sure, here are the camera topics:
> 
> - /camera_front/rgb
> - /camera_front/info
> - /camera_back/rgb
> - /camera_back/info
> 
> Would you like to know more about these topics?
> ```

> [!Tip]
> You can also specify a specific namespace.
> 
> **Try constrained queries like "Show me all of the services in the `/localization` namespace."**


# Getting Detailed Information

A good starting point for debugging is to get a list of the relevant primitives (`nodes`, `topics`, etc.). But once we know which primitives we're interested in, we typically want to dig deeper to figure out why things are not working as expected. That's where the various `info` subcommands come in (e.g. `rosnode info` or `ros2 node info`), and **T=this is where ROSA really shines!** Unlike the standard CLI tools that only take single parameters at a time (e.g. `ros2 node info /my_node`), ROSA is able to take _entire lists_ of parameters and return information all in one go. For instance:


> **User:** "Give me a list of subscribers for the `/camera_front/rgb` and `/camera_back/rgb` topics."

ROSA will use a _single_ tool call, passing in the list of topics, and receiving a dictionary that contains the requested information for each.


