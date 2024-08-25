# Using ROSA's invoke and astream Methods

The ROSA (Robot Operating System Agent) class provides two primary methods for interacting with the agent: `invoke` and `astream`. These methods allow you to send queries to the agent and receive responses, with different behaviors for synchronous and asynchronous operations.

## invoke Method

The `invoke` method is used for synchronous interactions with the agent.

### Usage:

```python
rosa = ROSA(...)  # Initialize ROSA with appropriate parameters
query = "What is the current status of the robot?"
response = rosa.invoke(query)
print(response)
```

### Behavior:
- Sends a query to the agent and waits for the complete response.
- Returns the final output as a string.
- Updates the chat history if `accumulate_chat_history` is enabled.
- Prints token usage information if `show_token_usage` is True.


## astream Method

The `astream` method is used for asynchronous, streaming interactions with the agent.

### Usage:

```python
import asyncio

rosa = ROSA(...)  # Initialize ROSA with appropriate parameters
query = "Explain the process of path planning for the robot."

async def stream_response():
    async for event in rosa.astream(query):
        if event["type"] == "token":
            print(event["content"], end="", flush=True)
        elif event["type"] == "final":
            print("\nFinal response:", event["content"])

asyncio.run(stream_response())
```

### Behavior:
- Streams the agent's response in real-time.
- Yields different types of events:
  - `"token"`: Individual tokens of the response.
  - `"tool_start"`: When a tool execution begins.
  - `"tool_end"`: When a tool execution completes.
  - `"final"`: The complete final response.
  - `"error"`: Any errors that occur during processing.
- Updates the chat history if `accumulate_chat_history` is enabled.
- Prints token usage information if `show_token_usage` is True.


## Advanced Usage: Rich Console Output

ROSA also provides a method `_stream_response` that uses the `rich` library to display formatted output in the console, including tool executions and errors. This method is particularly useful for debugging and interactive sessions.

To use this feature:

```python
import asyncio

rosa = ROSA(...)  # Initialize ROSA with appropriate parameters
query = "Plan a path to navigate around obstacles."

asyncio.run(rosa._stream_response(query))
```

This will display a live, formatted output in the console, showing tokens, tool executions, and the final response.

By using these methods, you can interact with the ROSA agent in ways that best suit your application's needs, whether you require synchronous responses or real-time streaming of the agent's thought process and actions.
