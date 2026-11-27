# Legal Document RAG System

## Project Overview

This project implements a Retrieval-Augmented Generation (RAG) pipeline
for question answering over a collection of legal documents.

The objective is to demonstrate how semantic search and large language
models can be combined to retrieve relevant legal information and
generate context-grounded responses.

## Dataset

The project uses a legal document corpus containing 644 documents
across ContractNLI, CUAD, MAUD, and PrivacyQA categories.

The benchmark files contain questions, reference answers, and source
information used for evaluating the RAG pipeline.

Due to dataset size and licensing considerations, the corpus and
benchmark files are not included in this repository.

## RAG Pipeline

The pipeline consists of:

1. Legal document loading
2. Text preprocessing
3. Exploratory data analysis
4. TF-IDF similarity analysis
5. Recursive document chunking
6. OpenAI text embeddings
7. Chroma vector database
8. Similarity-based retrieval
9. GPT-4o-mini answer generation
10. Ragas evaluation

## Key Project Statistics

- Documents processed: 644
- Chunks created: 48,679
- Embedding model: OpenAI text-embedding-3-small
- Embedding dimension: 1,536
- Vector database: Chroma
- Retriever: Similarity search (top 5)
- LLM: GPT-4o-mini
- Evaluation sample: 10 randomly selected questions

## Evaluation Results

The RAG pipeline was evaluated using Ragas.

| Metric | Score |
|---|---:|
| Context Precision | 0.7765 |
| Context Recall | 0.6000 |
| Faithfulness | 0.5667 |
| Answer Relevancy | 0.3770 |

The results indicate that the retrieval component generally retrieved
relevant legal content, while answer generation and retrieval
completeness still have room for improvement.

## Business Value

The solution demonstrates how RAG can support legal teams in:

- Faster legal document search
- Clause discovery
- Initial contract review
- Reducing manual information-search effort
- Improving access to information across large document collections

Generated answers should be verified against the original legal
documents before being used for legal decision-making.

## Limitations

The evaluation was performed on 10 randomly selected questions rather
than the complete benchmark dataset. Therefore, the reported metrics
provide an indicative assessment rather than a comprehensive evaluation.

## Possible Improvements

- Experiment with chunk size and overlap
- Tune retrieval parameters
- Explore hybrid retrieval
- Add reranking
- Improve prompt design
- Evaluate on a larger benchmark sample

## Technologies

- Python
- LangChain
- OpenAI
- ChromaDB
- Ragas
- Scikit-learn
- NLTK
- Jupyter Notebook