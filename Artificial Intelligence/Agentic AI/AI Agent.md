# AI Agent
  An AI agent is a software system powered by artificial intelligence—typically one or more Large Language Models (LLMs)—that can perceive its environment, reason and plan 
toward a goal, execute actions using external tools, and observe the results in a loop until the task is complete.

  Unlike a standard chatbot that simply answers a single prompt and waits for your next message, an AI agent can break a high-level objective into smaller steps, 
check its own progress, recover from errors, and interact with APIs, databases, code interpreters, or web browsers on your behalf.

  We can consider an agent as LLM + Harness. A harness includes the prompt, the tools, and any middleware that shapes the model’s behavior. The job of a harness is to get the model the right context at the right time for the given task. And prompt is the structured instructions to LLM about what action an agent needs to be done. Basically with the help of prompt, LLM understands the roles/responsibilities of agent, what and how to execute the work flow, what needs to be the response tone and with help of examples it can validate the output of its operations and verify whether its matching the expected result or not.

  So we can say prompt will be having different sections
   - Roles/Responsibilities
   - Flow of work
   - Tone of the response
   - Examples for result verification

  A real case agent will have following components
   - LLM
   - Prompt
   - Tools
   - Memory
   - MCP
   - Logging
   - Traceability

  Internally an agent is a graph, a graph contains nodes and edges. So we can say an agent has nodes and edges. Where each boxes are nodes and connecting arrows are edges.

  ![Agent](https://github.com/varugheseben/data-science/blob/main/Artificial%20Intelligence/Agentic%20AI/Images/Agent-1.png)

## How an Agent Loop Works in Practice
Suppose you ask a coding or operations agent: ```"Check why the nightly report failed, fix the bug in a branch, and run the test suite."```
    
It performs below steps
- Observe & Plan: Reads the error log and maps out a plan: inspect the failing script, check recent commits, apply a fix, and run tests.       
- Act (Tool Call): Executes a file-read or search tool to examine the failing line and related configuration.
- Evaluate & Adapt: Sees a schema mismatch or edge case, updates the code in a working branch, and triggers the test runner.
- Verify & Finish: Confirms tests pass (or loops back if a test fails) and reports back with a clear summary and diff.

## Communicating with Agent
A user can communicate with agent via chat. So there different types of message will be in such communication, they are
- System Message/Prompt: This will be the first message in the communication.
- Human/User Message: This will be message send by human user.
- AI Message: This will be the message responded by AI agent. This type of message will have details of 'reasoning_content' and 'reasoning_details'.
- Tool Message: This type of message is used for communication with tools used in agent work flow.

## Creating agent with LangChain
With LangChain eco system, we can create agents using 2 methods
  
- Using create_agent(): This is provided by the LangChain framework. This method is used for creating agents which has simple to moderate complexity. 90% of the time this method is used.
    - [Simple Agent -1 ](https://github.com/varugheseben/data-science/blob/main/Artificial%20Intelligence/Agentic%20AI/Examples/LLM/agent_1.ipynb)
    - [Agent with Tools](https://github.com/varugheseben/data-science/blob/main/Artificial%20Intelligence/Agentic%20AI/Examples/LLM/agent_2.ipynb)
    - [Agent with Memory](https://github.com/varugheseben/data-science/blob/main/Artificial%20Intelligence/Agentic%20AI/Examples/LLM/agent_3.ipynb)
- Using stategraph: This is provided by the LangGraph framework. This method is used for creating agents which has high complexity. 10% of the time this method is used.
  
    
     
      
    
    
      
