Welcome to the ROSA wiki! This wiki contains documentation and guides for the ROSA project. 

[//]: # (Table of contents)
## Table of Contents
- [FAQ](#frequently-asked-questions-faq)
- [Developer Documentation](https://github.com/nasa-jpl/rosa/wiki/Developer-Documentation)
- [Custom Agents](https://github.com/nasa-jpl/rosa/wiki/Custom-Agents)
- [Supported Models](https://github.com/nasa-jpl/rosa/wiki/Supported-Models)


## Frequently Asked Questions (FAQ)
The FAQ section is split into various subsections based on the topic of the question.

- [General ROSA FAQs](#general-rosa-faqs)
- [Model FAQs](#model-faqs)
- [Safety and Guardrails](#safety-and-guardrails)


### General ROSA FAQs

**Q: What are the primary advantages of utilizing AI agents like ROSA?**
A: AI agents such as ROSA enhance human-robot interaction by providing advanced natural language processing capabilities. This improvement facilitates more intuitive communication between users and robots, particularly benefiting those without extensive technical expertise.

---

**Q: How can I initiate my work with ROSA?**
A: To begin working with ROSA, please consult our [Developer Documentation](Developer-Documentation) for detailed instructions on ROSA installation and `@tool` function creation. For information on customizing ROSA for your specific robotic system, refer to our [Custom Agents](Custom-Agents) guide.

---

**Q: Are there plans to develop robot-specific ROSA agents in the future?**
A: Indeed, we are actively developing ROSA agents tailored to the unique capabilities and constraints of specific robotic platforms. Our current focus is on creating agents for the following robots:
- [Open Source Rover (OSR)](https://github.com/nasa-jpl/open-source-rover)
- [Spot](https://www.bostondynamics.com/spot)
- [TurtleBot](https://www.turtlebot.com/)
We will provide updates on the development and public availability of these specialized agents as they progress.

---

**Q: What are the current limitations of ROSA?**
A: ROSA's limitations can be categorized as follows:
- **Model Constraints**: 
  - ROSA may not be compatible with all LLM models. For a comprehensive list of supported models, please refer to our [Supported Models](Supported-Models) page.
  - The selected model may have limitations in understanding certain ROS commands or may occasionally provide inaccurate responses.
  - Each model has a finite context window, limited to a specific number of tokens. Exceeding this limit may result in inaccurate or failed responses. For more details, consult our [Supported Models](Supported-Models) page.
- **Physical Interaction Limitations**: 
  - The core ROSA agent is designed for text-based interactions and does not have inherent capabilities for physical world interaction. To enable such interactions, custom tools and prompts must be implemented.
- **Tool Limitations**: 
  - The current tool set may not encompass all possible ROS commands.
  - Existing tools may not accommodate all variations of ROS commands.
  - Some tools may require additional parameters or contextual information for proper functionality.

---

**Q: How can I adapt ROSA for use with my ROS-based robotic system?**
A: For comprehensive information on adapting ROSA to your specific robotic platform, please consult our [Custom Agents](Custom-Agents) and [Developer Documentation](Developer-Documentation) guides. These resources provide detailed instructions and best practices for customization.


### Model FAQs

**Question:** Which LLM models are supported for use with ROSA? <br> 
**Answer:** ROSA currently works with OpenAI and AzureOpenAI chat models.

---

**Question:** Which model do you recommend using? <br>
**Answer:** We recommend using GPT-4o due to its balance of low-cost and strong reasoning abilities.


### Safety and Guardrails

**Question:** How can I ensure that ROSA does not perform unsafe actions? <br>
**Answer:** You can add safety checks to your tools to ensure that ROSA does not perform unsafe actions. For example, you can check the validity of the parameters passed to the tool or add constraints to limit the actions that ROSA can take. See the [Custom Agents](Custom-Agents) guide for more information on adding safety checks to your tools.

---

**Question:** How can I prevent ROSA from using certain topics, nodes, services, logs, etc. that match a certain pattern? <br>
**Answer:** ROSA implements a global retrieval filter in the form of a blacklist. This blacklist is automatically passed into all tools registered for use with ROSA and is used by those tools to omit anything that matches the blacklist. Simply pass in a list of strings to the `blacklist` parameter when creating a new instance of the `ROSA` class.

---

**Question:** How can I ensure that ROSA does not perform actions that are outside the robot's capabilities? <br>
**Answer:** You can add constraints to your tools to ensure that ROSA does not perform actions that are outside the robot's capabilities. For example, you can check the robot's battery level or the availability of certain hardware components before executing a tool. See the [Custom Agents](Custom-Agents) and [Developer Documentation](Developer-Documentation) guides for more information on adding constraints to your tools.

