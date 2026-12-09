# Vector Database

## Why we need vector database ?

Traditional databases(like SQL or NoSQL) store structured data and search for exact keyword match or rigid filters. AI models, however, operate on unstructured data(like text, image, audio, code)  which are represented as numerical arrays called vector embeddings.

So if a user searches for "how to fix a frozen screen," a traditional SQL query ```WHERE text LIKE '%frozen screen%'```, this will miss a document titled "Troubleshooting an unresponsive display."

**How embeddings solve this:** An embedding model maps both phrases to coordinates close to each other in multi-dimensional vector space (often 768 to 3,072+ dimensions) because their meanings align.

**How Vector DBs help:** They measure mathematical distance—typically Cosine Similarity, Euclidean Distance ($L_2$), or Dot Product—to return conceptually related results even when zero keywords match.
