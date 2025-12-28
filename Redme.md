AI-Powered Resume Screening & Ranking System (RAG-based)

Section 1: Context (Brief)
An AI-powered resume screening system is built to automate candidate shortlisting by matching resumes against a job description using semantic similarity instead of keyword matching. The system processes multiple resumes from PDFs, converts them into embeddings, stores them in a vector database, and uses a Retrieval-Augmented Generation (RAG) approach with an LLM to rank candidates and provide contextual justification. This significantly reduces recruiter effort and improves screening accuracy.

Primary Technical Constraints:
- Multiple resumes inside a single large PDF
- Avoiding LLM hallucination during evaluation
- Efficient semantic search with low latency
- Handling unstructured resume text
- Cost optimization for embedding and LLM calls

-Section 2: Technical Implementation (Detailed)
Resumes are extracted from PDFs, chunked, embedded using Sentence Transformers, and stored in FAISS for similarity search. A RAG pipeline retrieves the most relevant resume chunks for a given job description and passes them to an LLM to generate ranked results with explanations.

Data Flow:
1. Recruiter uploads Job Description and Resume PDF
2. PDF resumes are extracted
3. Text is cleaned and chunked
4. Chunks are embedded using all-MiniLM-L6-v2
5. Embeddings are stored in FAISS
6. Job description retrieves top-K chunks
7. LLM ranks resumes with reasoning

-Section 3: Technical Decisions (Core)
Sentence Transformers were chosen over TF-IDF to capture semantic meaning in resumes.
FAISS was selected over managed vector databases for cost efficiency and control.
Scaling Bottleneck: LLM latency during bulk resume evaluation.
Mitigation: Vector similarity pre-filtering, reduced LLM calls, and embedding caching.

-Section 4: Learning & Iteration (Concise)
Initial use of large chunk sizes reduced retrieval accuracy.
Learning: Smaller overlapping chunks improve RAG performance.
Future Improvements: Cross-encoder reranking, async LLM calls, and explainability scoring.
