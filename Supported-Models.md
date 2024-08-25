## Model Compatibility

ROSA currently works with the following models via LangChain:

| Model Name    | Model Type(s)                 | Context Length |
|---------------|-------------------------------|----------------|
| `gpt-3.5-turbo` | `ChatOpenAI, AzureChatOpenAI` | 16K tokens     |
| `gpt-4`       | `ChatOpenAI, AzureChatOpenAI` | 32K tokens     |
| `gpt-4o`      | `ChatOpenAI, AzureChatOpenAI` | 128K tokens    |
| `gpt-4o-mini` | `ChatOpenAI, AzureChatOpenAI` | 128k tokens    |

### Table Explanation:
- **Model Name**: The identifier for the specific model variant.
- **Model Type(s)**: The LangChain classes used to interact with these models.
- **Context Length**: The maximum number of tokens the model can process in a single interaction.

Note: GPT-3.5 Turbo is designed for general-purpose tasks, while GPT-4 models offer more advanced capabilities and longer context lengths.

## Support for Other Models

ROSA will be adapted to support additional models in the future. If you would like to see a specific model supported, please search for an existing issue or create a new issue in the [Issue Tracker](https://github.com/nasa-jpl/rosa/issues).
