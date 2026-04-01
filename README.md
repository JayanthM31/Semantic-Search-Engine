 Semantic Search Engine using FAISS and Sentence Transformers

Description
This project implements a semantic search engine that retrieves relevant documents based on meaning rather than keyword matching. It uses vector embeddings and similarity search to provide accurate results.

 Features
- Meaning-based search using embeddings
- Top-K result retrieval
- Relevance scoring system
- Match classification (High / Medium / Low)
- Fast similarity search using FAISS

 Tech Stack
- Python
- Sentence Transformers
- FAISS (Facebook AI Similarity Search)
- NumPy

 How It Works
1. Convert text documents into vector embeddings
2. Store embeddings in FAISS index
3. Convert user query into embedding
4. Perform similarity search
5. Return most relevant results

 Example
Query:
how to fix a car

Output:
Automobile engines require regular maintenance and repair

 Output Screenshot
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/4fe48139-f1ac-4525-bcd4-d0da4ac2e6e7" />


 Future Improvements
- Add web interface (Streamlit)
- Connect with chatbot (RAG)
- Store large datasets
