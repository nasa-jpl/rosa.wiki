> **Note: The following instructions are not complete and only work on the `feature/streaming` branch as of right now.**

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

### Basic Usage:

```python
import asyncio

rosa = ROSA(...)  # Initialize ROSA with appropriate parameters
query = "Explain the process of path planning for the robot."

async def stream_response(rosa, query):
    async for event in rosa.astream(query):
        if event["type"] == "token":
            print(event["content"], end="", flush=True)
        elif event["type"] == "tool_start":
            print(f"\nStarting tool: {event['name']}")
        elif event["type"] == "tool_end":
            print(f"\nTool {event['name']} finished")
        elif event["type"] == "final":
            print(f"\nFinal response: {event['content']}")
        elif event["type"] == "error":
            print(f"\nError: {event['content']}")

async def main():
    rosa = ROSA(streaming=True)  # Initialize ROSA with streaming enabled
    query = "Explain the process of path planning for the robot."
    await stream_response(rosa, query)

if __name__ == "__main__":
    asyncio.run(main())
```

#### Behavior:
- Streams the agent's response in real-time.
- Yields different types of events:
  - `"token"`: Individual tokens of the response.
  - `"tool_start"`: When a tool execution begins.
  - `"tool_end"`: When a tool execution completes.
  - `"final"`: The complete final response.
  - `"error"`: Any errors that occur during processing.
- Updates the chat history if `accumulate_chat_history` is enabled.
- Prints token usage information if `show_token_usage` is True.


### Advanced Usage: Streaming Responses with Rich Console Formatting

ROSA's `astream` method offers powerful capabilities for creating dynamic, real-time console output. The `turtle_agent.py` file provides an excellent example of how to leverage this feature to create a rich, interactive user experience.

#### Key Features Demonstrated in `turtle_agent.py`:

1. **Live Console Updates**: Using the `rich` library's `Live` context manager for real-time console updates.
2. **Formatted Output**: Utilizing `Panel`, `Markdown`, and `Group` components to structure and style the output.
3. **Event-Driven Updates**: Handling different event types (`token`, `tool_start`, `tool_end`, `final`, `error`) to provide a comprehensive view of the agent's process.
