# Design Patterns in Agentic AI
 Design patterns in Agentic AI are reusable strategies for organizing intelligent agents to solve and execute challenging tasks in changing surroundings
 Different design patterns used are
 - Reflection
 - Tool Use Pattern
 - Planning
 - ReAct(Reasoning and Acting)
 - ReWOO(Reasoning without Observation)
 - Multi Agent

# Reflection
 The Reflection pattern in agentic AI is an iterative self-improvement loop where an AI agent generates an initial output (such as code, a plan, or an answer), critiques or evaluates its own work—often using external feedback—and then revises it before returning a final response.

# Tool Use Pattern
 The Tool Use pattern (also called Function Calling) in agentic AI enables an LLM to interact with the outside world—retrieving live data, executing code, querying databases, or triggering APIs—rather than relying solely on its static training weights.

# Planning
 The Planning pattern in agentic AI enables an LLM to autonomously decompose a complex, high-level goal into a sequence of smaller, actionable subtasks, decide the order and dependencies between them, and dynamically adapt the plan as steps succeed or fail.

# ReAct(Reasoning and Acting)
 The ReAct pattern (Reason + Act) in agentic AI is an iterative loop where an LLM interleaves explicit reasoning steps (Thought) with external actions (Action, such as calling a tool or API) and environment feedback (Observation), adjusting its next move based on what each action returns.

# ReWOO
 The ReWOO pattern (Reasoning WithOut Observation) is an agentic AI architecture that decouples an LLM's reasoning and planning from external tool observations, generating a complete step-by-step plan with symbolic placeholders upfront before executing tools and synthesizing the final answer

# Multi Agent
 The Multi-Agent pattern in agentic AI is an architecture where multiple specialized AI agents—each with its own system prompt, role, tools, and sometimes distinct underlying models or memory—collaborate, delegate tasks, or debate to solve complex problems that are too broad, ambiguous, or multi-step for a single monolithic agent.
