# Vector Database

## What is Vector database?

A vector database is a specialized database designed to store, index, and query vector embeddings—high-dimensional numerical arrays that represent the semantic meaning of unstructured data like text, images, audio, and video.

Unlike traditional relational databases (such as MySQL or PostgreSQL) that search for exact keyword or value matches, a vector database finds data based on conceptual similarity using mathematical distance metrics.

![Embedding](https://github.com/varugheseben/edurek-data_science/blob/main/Artificial%20Intelligence/Agentic%20AI/Images/Embeddings.jpg)

**Examples**
 - Pinecone (fully managed)
 - Qdrant (Rust-based, strong filtering)
 - Weaviate (built-in vectorization modules)
 - Milvus (distributed, large-scale)
 - Chroma (lightweight, popular for local prototyping).

## Why we need vector database ?

Traditional databases(like SQL or NoSQL) store structured data and search for exact keyword match or rigid filters. AI models, however, operate on unstructured data(like text, image, audio, code)  which are represented as numerical arrays called vector embeddings.

So if a user searches for "how to fix a frozen screen," a traditional SQL query ```WHERE text LIKE '%frozen screen%'```, this will miss a document titled "Troubleshooting an unresponsive display."

**How embeddings solve this:** An embedding model maps both phrases to coordinates close to each other in multi-dimensional vector space (often 768 to 3,072+ dimensions) because their meanings align.

**How Vector DBs help:** They measure mathematical distance—typically Cosine Similarity, Euclidean Distance ($L_2$), or Dot Product—to return conceptually related results even when zero keywords match. Basically database performs an **Approximate Nearest Neighbor(ANN)** search to find the closest stored vector using distance metrics mathematical functions like 
 - **Cosine Similarity:** Measures the angle between two vectors (ideal for text semantic similarity)
 - **Euclidean Distance($L_2$):**: Measures the straight-line distance between two points.
 - **Dot Product:** Measures both angle and magnitude.

**Details of how vector databases helps in determining semantic similarity**
To understand how a vector database matches "how to fix a frozen screen" to a document without matching keywords, we can trace the entire lifecycle from raw text to mathematical similarity using a simplified 4-dimensional vector space (in reality, models use 768 to 3,072+ dimensions).
  - Step 1: **Indexing the Knowledge Base**
  - Step 2: **Embedding the User Query**
  - Step 3: **Calculating Semantic Similarity**
  - Step 4: **Returning Results**

     **Indexing the Knowledge Base**
     Suppose your knowledge base has three support articles. Before any user asks a question, you pass each document through an embedding model (e.g., text-embedding-3-small, bge-large, or nomic-embed-text).

     Each dimension in the output vector implicitly captures a latent semantic concept learned during training—for example:
     ```[Hardware/Display, System Hang/Crash, Troubleshooting Action, Billing/Account]```

     - Doc A: ```"Troubleshooting an unresponsive display"```
         $$\vec{A} = [0.85,\ 0.88,\ 0.90,\ 0.02]$$

     - Doc B: ```"How to reboot your laptop safely"```
         $$\vec{B} = [0.40,\ 0.75,\ 0.85,\ 0.05]$$

     - Doc C: ```"How to update your billing credit card"```
         $$\vec{C} = [0.01,\ 0.02,\ 0.30,\ 0.95]$$

     The vector database stores these arrays alongside the original text and organizes them into an HNSW graph (linking nearby vectors together so it doesn't have to scan every document later)

     **Embedding the User Query**
     When the user types ```"how to fix a frozen screen"```, the application sends that exact string to the same embedding model. Embedding model does below actions on user input
      - **Tokenization:** The model breaks the text into subword tokens.```["how", "to", "fix", "a", "frozen", "screen"]```
      - **Contextual Encoding:** Through self-attention layers, the model recognizes that ```"frozen"``` and ```"screen"``` refers to a display crash (not ice), and ```"how to fix"``` signals to troubleshooting
      - **Creates Vector Output:** The model outputs a query vector $\vec{Q}$ in the exact same 4D space:
       $$\vec{Q} = [0.88,\ 0.91,\ 0.89,\ 0.01]$$

      **Note:**
      ```"frozen"``` and ```"screen"``` do not appear in Doc A but their coordinates align almost identically across the first three dimensions.

     **Calculating Semantic Similarity**
       The vector database now traverses its index to find vectors with the smallest angle (or shortest distance) to $\vec{Q}$. The most common metric is Cosine Similarity, which measures the cosine of the angle $\theta$ between two vectors (ranging from -1 opposite to 1 identical):
$$\text{Cosine Similarity}(\vec{Q}, \vec{D}) = \frac{\vec{Q} \cdot \vec{D}}{\Vert{}\vec{Q}\Vert{} \Vert{}\vec{D}\Vert{}}$$
       - **Comparing $\vec{Q}$ against Doc A (```"Troubleshooting an unresponsive display"```)**
          - **Dot Product ($\vec{Q} \cdot \vec{A}$):** $$(0.88 \times 0.85) + (0.91 \times 0.88) + (0.89 \times 0.90) + (0.01 \times 0.02) = 0.748 + 0.801 + 0.801 + 0.0002 = 2.350$$
          - **Magnitudes ($\Vert{}\vec{Q}\Vert{}$ and $\Vert{}\vec{A}\Vert{}$):**

           $$\Vert{}\vec{Q}\Vert{} = \sqrt{0.88^2 + 0.91^2 + 0.89^2 + 0.01^2} \approx 1.547$$
        
           $$\Vert{}\vec{A}\Vert{} = \sqrt{0.85^2 + 0.88^2 + 0.90^2 + 0.02^2} \approx 1.519$$
          - **Final Score:**

           $$\frac{2.350}{1.547 \times 1.519} \approx \mathbf{0.999}$$
            
       - **Ranking all documents**

     |Document|Text|Cosine Similarity|Match Verdict|
     |--------|----|-----------------|-------------|
     |Doc A|```"Troubleshooting an unresponsive display"```|0.999|Top Match (Near-identical direction)|
     |Doc B|```"How to reboot your laptop safely"```|0.931|Secondary Match (Related fix, less display-specific)|
     |Doc C|```"How to update your billing credit card"```|0.201|Ignored (Nearly orthogonal vector angle)|

     **Returning Results**
       The vector database returns Doc A (and optionally Doc B if top_k = 2) in a few milliseconds.

## Case Study for usage of Embedding and Vector databases
  - **Similarity Search**
    Similarity search (also called as semantic search or nearest neighbor search) is an AI information retrieval technique that finds items based on conceptual meaning rather than exact keyword or value matches.

    Instead of looking for identical words or database IDs, it converts data(such as text, images, audio) into high dimensional numerical arrays(called as vector embeddings) and uses geometry to find which stored vectors sit close to a user's query vector in multiple dimensional space.

    So to build a utility which does this type of search we need to educate the system about the knowledge base. Basically a knowledge base would be unstructured data like pdf, word, text, image or audio. So we need to first create the embeddings of the document and store to vector database. Then a user can supply a query for retrieving relevant information. Below picture explains the process

       **Vector Embedding Ingestion and Retrieval Flow**
![Vector Embedding Ingestion and Retrieval Flow](https://github.com/varugheseben/edurek-data_science/blob/main/Artificial%20Intelligence/Agentic%20AI/Images/Vector_embedding_ingestion_and_retrieval_flow.jpg)

    So we can list these steps as
     - Load the file
     - Break the file into pieces
     - Create the embeddings for the pieces
     - Save the embeddings to vector database
     - Accept prompt from user
     - Create the embeddings of prompt
     - Query the vector DB for prompt embeddings
     - Pass the results from vector DB to LLM
     - LLM will retrieve/generate relevant information related to user's prompt

    [Example](https://github.com/varugheseben/edurek-data_science/blob/main/Artificial%20Intelligence/Agentic%20AI/Examples/LLM/similarity_search.ipynb)
