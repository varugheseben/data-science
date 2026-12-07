# Cloud based LLM implementation
  In this lesson, we are going to discuss about how we can implement cloud based LLMs. There are so many marketplaces where we can purchase free/priced LLMs.
  
  For example: openrounter.ai
   - First step is to create a account with https://openrouter.ai/
   - Then we create a API key for accessing the LLM APIs

  Once we have API key created then we can use **LangChain** to connect to the LLM APIs. Below are the steps to connect to a LLM API
   - Install Langchain Python library

     ``` pip install -U langchain ```
   - Install LangChainOpenRouter Python library

     ``` pip install -U "langchain-openrouter" ```

  **LangChain Reference**
   - [Installation](https://docs.langchain.com/oss/python/langchain/install)
   - [OpenRouter Chat Model Integration](https://docs.langchain.com/oss/python/integrations/chat/openrouter)

  **Implementation Example**
  - [Example 1 - Using provider model class](https://github.com/varugheseben/edurek-data_science/blob/main/Artificial%20Intelligence/Agentic%20AI/Examples/LLM/llm_implmentation_1.ipynb)
  - [Example 2 - Using init_chat_model](https://github.com/varugheseben/edurek-data_science/blob/main/Artificial%20Intelligence/Agentic%20AI/Examples/LLM/llm_implementation_2.ipynb)
  - [Example 3 - Secured Way to handle API Key](https://github.com/varugheseben/edurek-data_science/blob/main/Artificial%20Intelligence/Agentic%20AI/Examples/LLM/llm_implementation_3.ipynb)
  - [Example 4 - Controlling Non deterministic behavior of LLM](https://github.com/varugheseben/edurek-data_science/blob/main/Artificial%20Intelligence/Agentic%20AI/Examples/LLM/llm_implementation_4.ipynb)

# Knowledge Cutoff Date of LLM
  This is the date till LLM has trained knowledge about.
  For example:
      Lets say a LLM's knowledge cut off date is Jan/01/2026. So if you ask any thing which happened after Jan/01/2026 LLM may not be giving accurate information as it doesnt have knowledge.
    
  
     
