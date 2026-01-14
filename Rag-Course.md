# RAG Mastery Course: Fundamentals to Expert (GCP Edition)

**Duration:** 20 weeks (5 months)  
**Time Commitment:** 12-15 hours/week  
**Platform:** Google Cloud Platform  
**Prerequisites:** Python proficiency, basic understanding of APIs, GCP free tier account

---

## 📚 Master Learning Resources Hub

### Essential Courses (Start Here)
1. **[RAG Fundamentals - DeepLearning.AI](https://www.deeplearning.ai/short-courses/)** - Multiple free courses
2. **[Google Cloud Skills Boost](https://www.cloudskillsboost.google/)** - Free GCP labs
3. **[LangChain Academy](https://academy.langchain.com/)** - Official LangChain courses

### Key Documentation Sites (Bookmark These)
- **GCP:** [Vertex AI Docs](https://cloud.google.com/vertex-ai/docs) | [Cloud Run Docs](https://cloud.google.com/run/docs)
- **Frameworks:** [LangChain Docs](https://python.langchain.com/) | [LlamaIndex Docs](https://docs.llamaindex.ai/)
- **Databases:** [ChromaDB](https://docs.trychroma.com/) | [Elasticsearch](https://www.elastic.co/guide/)
- **Evaluation:** [RAGAS Docs](https://docs.ragas.io/)

### Community Resources
- **Discord:** [LangChain Discord](https://discord.gg/langchain) | [LlamaIndex Discord](https://discord.gg/llamaindex)
- **Reddit:** [r/LocalLLaMA](https://reddit.com/r/LocalLLaMA) | [r/GoogleCloud](https://reddit.com/r/googlecloud)
- **GitHub:** [Awesome RAG](https://github.com/NirDiamant/RAG_Techniques) - Curated list

### YouTube Channels
- [AI Engineer](https://www.youtube.com/@aiDotEngineer) - RAG-focused
- [Google Cloud Tech](https://www.youtube.com/@GoogleCloudTech) - Official GCP
- [Sam Witteveen](https://www.youtube.com/@samwitteveenai) - LangChain tutorials

---

## Course Philosophy: LEARN → PRACTICE → BUILD

Every module follows this three-phase structure:

1. **LEARN (Theory + Concepts)**: Understand WHY and WHEN
2. **PRACTICE (Guided Exercises)**: Hands-on with each component in isolation
3. **BUILD (Integration Project)**: Combine learned skills into working system

---

## Module 0: Foundations (Week 1-2)

### Week 1: RAG Fundamentals (LEARN)

**Day 1-2: What is RAG?**

**📚 Learning Resources:**
- **Video:** [RAG Explained by IBM Technology](https://www.youtube.com/watch?v=T-D1OfcDW1M) (10 min) - Excellent visual introduction
- **Article:** [What is Retrieval-Augmented Generation? - AWS](https://aws.amazon.com/what-is/retrieval-augmented-generation/) - Clear conceptual overview
- **Paper:** [Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks](https://arxiv.org/abs/2005.11401) - Original RAG paper (read abstract + introduction)
- **Blog:** [LangChain RAG Overview](https://blog.langchain.dev/deconstructing-rag/) - Practical breakdown
- **Interactive:** [RAG Playground by LlamaIndex](https://www.llamaindex.ai/blog/rag-playground) - See RAG in action

**Theory:**
  - The three components: Retrieval, Augmentation, Generation
  - Why RAG? (vs fine-tuning, vs prompt engineering alone)
  - Common use cases: Q&A, chatbots, research assistants

**Exercise:** Analyze 3 RAG vs non-RAG examples, identify the difference

**Deliverable:** Write a 1-page explanation of RAG in your own words

---

**Day 3-4: RAG Failure Modes**

**📚 Learning Resources:**
- **Blog:** [RAG Pain Points and Solutions - LlamaIndex](https://docs.llamaindex.ai/en/stable/optimizing/production_rag/) - Common failure modes
- **Article:** [Seven Failure Points When Engineering RAG Systems](https://towardsdatascience.com/12-rag-pain-points-and-proposed-solutions-43709939a28c) - Comprehensive analysis
- **Video:** [RAG Challenges and Solutions - Anthropic](https://www.anthropic.com/news/contextual-retrieval) - Contextual retrieval improvements
- **Paper:** [Lost in the Middle](https://arxiv.org/abs/2307.03172) - Context window positioning matters

**Learn about:**
  - Retrieval failures: poor recall, irrelevant results
  - Generation failures: hallucination, ignoring context
  - System failures: latency, cost, staleness

**Exercise:** Given 5 bad RAG outputs, diagnose which failure mode occurred

**Deliverable:** Failure taxonomy cheat sheet

---

**Day 5-7: RAG Architecture Patterns**

**📚 Learning Resources:**
- **Guide:** [RAG Architecture Patterns - Google Cloud](https://cloud.google.com/architecture/rag-capable-gen-ai-app-using-vertex-ai) - GCP-specific
- **Video:** [Building Production RAG Systems - Weaviate](https://www.youtube.com/watch?v=LhnCsygAvzY) (45 min)
- **Documentation:** [LangChain RAG Tutorials](https://python.langchain.com/docs/tutorials/rag/) - Multiple patterns
- **Blog:** [Advanced RAG Patterns - LlamaIndex](https://docs.llamaindex.ai/en/stable/optimizing/advanced_retrieval/) - Beyond basics
- **Visualization:** [RAG System Design - Pinecone](https://www.pinecone.io/learn/retrieval-augmented-generation/) - Interactive diagrams

**Study:** Block diagrams of RAG architectures

**Learn components:**
  - Document loaders
  - Text chunkers
  - Embedding models
  - Vector databases
  - LLMs
  - Orchestration frameworks

**Exercise:** Draw your own RAG architecture diagram

**Deliverable:** Annotated architecture diagram with data flow

---

### Week 2: GCP Fundamentals (LEARN + PRACTICE)

**Day 1-2: GCP Basics**

**📚 Learning Resources:**
- **Course:** [Google Cloud Fundamentals - Coursera](https://www.coursera.org/learn/gcp-fundamentals) (First 2 modules, ~4 hours)
- **Video:** [GCP in 10 Minutes](https://www.youtube.com/watch?v=JtUIQz_EkUw) - Quick overview
- **Documentation:** 
  - [GCP IAM Overview](https://cloud.google.com/iam/docs/overview)
  - [gcloud CLI Quickstart](https://cloud.google.com/sdk/docs/quickstart)
  - [Service Accounts Best Practices](https://cloud.google.com/iam/docs/best-practices-service-accounts)
- **Interactive Lab:** [GCP Essentials - Qwiklabs](https://www.cloudskillsboost.google/quests/23) - Free tier available
- **Guide:** [Setting Up Billing Budgets](https://cloud.google.com/billing/docs/how-to/budgets)

**Learn:**
  - GCP project structure, billing, quotas
  - IAM: service accounts, roles, permissions
  - gcloud CLI basics

**Hands-On Lab:**
  1. Create GCP project
  2. Set up billing alert ($50, $100, $150)
  3. Create service account with Vertex AI User role
  4. Download credentials JSON
  5. Install and configure gcloud CLI

**Exercise:** Run 5 gcloud commands, screenshot outputs

**Deliverable:** GCP setup checklist (completed)

---

**Day 3-4: Cloud Storage**

**📚 Learning Resources:**
- **Documentation:** [Cloud Storage Documentation](https://cloud.google.com/storage/docs)
- **Tutorial:** [Cloud Storage Python Client](https://cloud.google.com/storage/docs/reference/libraries#client-libraries-install-python)
- **Video:** [Google Cloud Storage Tutorial](https://www.youtube.com/watch?v=9iEJmVrz-k4) (20 min)
- **Codelab:** [Cloud Storage Python Codelab](https://codelabs.developers.google.com/codelabs/cloud-storage-intro)
- **Guide:** [Object Lifecycle Management](https://cloud.google.com/storage/docs/lifecycle)
- **Best Practices:** [Storage Best Practices](https://cloud.google.com/storage/docs/best-practices)

**Learn:**
  - Buckets, objects, lifecycle policies
  - Access control (IAM vs ACLs)
  - gsutil commands

**Hands-On Lab:**
  1. Create a bucket
  2. Upload files via console and CLI
  3. Set object metadata
  4. Create lifecycle rule (delete after 30 days)
  5. List and download objects via Python SDK

**Exercise:** Write Python script to sync local folder to GCS

**Deliverable:** Working GCS upload/download script

---

**Day 5: Vertex AI Workbench**

**📚 Learning Resources:**
- **Documentation:** [Vertex AI Workbench Overview](https://cloud.google.com/vertex-ai/docs/workbench/introduction)
- **Tutorial:** [Getting Started with Workbench](https://cloud.google.com/vertex-ai/docs/workbench/instances/create)
- **Video:** [Vertex AI Workbench Demo](https://www.youtube.com/watch?v=9kYAHAXOQVg) (15 min)
- **Guide:** [Managing Notebook Instances](https://cloud.google.com/vertex-ai/docs/workbench/instances/manage)
- **Cost Calculator:** [Vertex AI Pricing](https://cloud.google.com/vertex-ai/pricing#notebooks)

**Learn:**
  - What is a managed Jupyter instance?
  - Instance types, costs
  - Pre-installed libraries

**Hands-On Lab:**
  1. Create Workbench instance (n1-standard-4)
  2. Open JupyterLab
  3. Test Python environment
  4. Install custom packages
  5. Connect to GCS bucket

**Exercise:** Run a "hello world" notebook that reads from GCS

**Deliverable:** Screenshot of working notebook

---

**Day 6-7: Vertex AI APIs (LLM + Embeddings)**

**📚 Learning Resources:**
- **Documentation:** 
  - [Vertex AI Generative AI](https://cloud.google.com/vertex-ai/docs/generative-ai/learn/overview)
  - [Gemini API Reference](https://cloud.google.com/vertex-ai/docs/generative-ai/model-reference/gemini)
  - [Text Embeddings API](https://cloud.google.com/vertex-ai/docs/generative-ai/embeddings/get-text-embeddings)
- **Codelabs:** 
  - [Get Started with Gemini](https://codelabs.developers.google.com/codelabs/gemini-python-api)
  - [Text Embeddings Tutorial](https://github.com/GoogleCloudPlatform/generative-ai/blob/main/embeddings/intro-textemb-api.ipynb)
- **Video:** [Vertex AI Generative AI Overview](https://www.youtube.com/watch?v=gT4qqHMiEpA) (30 min)
- **GitHub:** [Vertex AI Samples Repository](https://github.com/GoogleCloudPlatform/generative-ai) - Official examples
- **Guide:** [Model Selection Guide](https://cloud.google.com/vertex-ai/docs/generative-ai/learn/models)
- **Pricing:** [Vertex AI Generative AI Pricing](https://cloud.google.com/vertex-ai/pricing#generative_ai_models)

**Learn:**
  - Vertex AI model garden
  - Gemini models (Flash vs Pro)
  - Text embedding models
  - API quotas and pricing

**Hands-On Lab:**
  ```python
  # Lab 1: Call Gemini
  from vertexai.generative_models import GenerativeModel
  model = GenerativeModel("gemini-1.5-flash")
  response = model.generate_content("Explain RAG in 50 words")
  
  # Lab 2: Generate embeddings
  from vertexai.language_models import TextEmbeddingModel
  model = TextEmbeddingModel.from_pretrained("text-embedding-004")
  embeddings = model.get_embeddings(["hello world", "RAG systems"])
  ```

**Exercise:** Create 5 different prompts, compare Gemini Flash vs Pro

**Deliverable:** Notebook with embeddings + LLM examples

**Weekend:** Rest + review notes

---

## Module 1: Basic RAG Pipeline (Week 3-4)

### Week 3: Core RAG Components (LEARN + PRACTICE)

**Day 1-2: Text Chunking Strategies**

**📚 Learning Resources:**
- **Blog:** [Chunking Strategies for LLM Applications - Pinecone](https://www.pinecone.io/learn/chunking-strategies/) - Comprehensive guide
- **Article:** [5 Levels of Text Splitting - Greg Kamradt](https://github.com/FullStackRetrieval-com/RetrievalTutorials/blob/main/tutorials/LevelsOfTextSplitting/5_Levels_Of_Text_Splitting.ipynb) - Jupyter notebook tutorial
- **Documentation:** [LangChain Text Splitters](https://python.langchain.com/docs/modules/data_connection/document_transformers/) - All splitter types
- **Paper:** [Recursive Character Text Splitter Explained](https://dev.to/eteimz/understanding-langchains-recursivecharactertextsplitter-2846)
- **Video:** [Text Chunking Best Practices](https://www.youtube.com/watch?v=8OJC21T2SL4) (20 min)
- **Research:** [Long-Context Transformers Paper](https://arxiv.org/abs/2004.05150) - Why chunking matters

**Learn:**
  - Why chunking matters (LLM context limits, relevance)
  - Fixed-size chunking (character, token, sentence)
  - Overlap strategies
  - Semantic chunking (paragraph, section-aware)

**Theory Exercise:** Given a 10-page doc, manually chunk it 3 different ways

**Hands-On Lab:**
  ```python
  # Practice with different splitters
  from langchain.text_splitter import (
      CharacterTextSplitter,
      RecursiveCharacterTextSplitter,
      TokenTextSplitter
  )
  
  # Compare outputs on same document
  doc = "..." # 5-page sample
  
  # Method 1: Fixed 500 chars
  # Method 2: Recursive with overlap
  # Method 3: Sentence-based
  ```

**Exercise:** Chunk 3 different document types (blog, PDF, code), analyze results

**Deliverable:** Chunking comparison table with pros/cons

---

**Day 3-4: Embedding Models Deep Dive**

**📚 Learning Resources:**
- **Course:** [Understanding Embeddings - DeepLearning.AI](https://www.deeplearning.ai/short-courses/google-cloud-vertex-ai/) (1 hour, relevant module)
- **Blog:** [What are Embeddings? - Vicki Boykis](https://vickiboykis.com/what_are_embeddings/) - Deep technical explanation
- **Article:** [Sentence Embeddings Guide - Pinecone](https://www.pinecone.io/learn/sentence-embeddings/) - Practical overview
- **Documentation:** 
  - [Vertex AI Text Embeddings](https://cloud.google.com/vertex-ai/docs/generative-ai/embeddings/get-text-embeddings)
  - [Sentence-Transformers Documentation](https://www.sbert.net/)
- **Paper:** [Sentence-BERT Paper](https://arxiv.org/abs/1908.10084) - Foundation
- **Interactive:** [Embedding Projector - TensorFlow](https://projector.tensorflow.org/) - Visualize embeddings
- **Benchmark:** [MTEB Leaderboard](https://huggingface.co/spaces/mteb/leaderboard) - Compare embedding models

**Learn:**
  - What are embeddings? (vector representations)
  - Distance metrics: cosine, euclidean, dot product
  - Embedding model dimensions (384, 768, 1536)
  - Vertex AI embedding models vs alternatives (OpenAI, Sentence-Transformers)

**Hands-On Lab:**
  1. Generate embeddings for 10 sentences
  2. Calculate cosine similarity manually
  3. Visualize embeddings with dimensionality reduction (PCA/t-SNE)
  4. Test semantic similarity: "dog" vs "puppy" vs "car"

**Exercise:** Embed 50 sentences, find most similar pairs

**Deliverable:** Similarity matrix heatmap + analysis

---

**Day 5-7: Vector Databases Intro**

**📚 Learning Resources:**
- **Guide:** [What is a Vector Database? - Pinecone](https://www.pinecone.io/learn/vector-database/) - Comprehensive intro
- **Comparison:** [Vector Database Comparison - Weaviate](https://weaviate.io/blog/vector-database-comparison) - FAISS vs Chroma vs Pinecone
- **Documentation:**
  - [ChromaDB Documentation](https://docs.trychroma.com/)
  - [FAISS Documentation](https://github.com/facebookresearch/faiss/wiki)
  - [Vertex AI Vector Search](https://cloud.google.com/vertex-ai/docs/vector-search/overview)
- **Video:** [Vector Databases Explained](https://www.youtube.com/watch?v=klTvEwg3oJ4) (30 min) - Fireship
- **Article:** [Understanding Vector Search Algorithms](https://towardsdatascience.com/understanding-vector-search-and-hnsw-8e2bcf6f6d6e) - HNSW explained
- **Tutorial:** [ChromaDB Quickstart](https://docs.trychroma.com/getting-started)
- **Benchmark:** [Vector Database Benchmarks - Zilliz](https://zilliz.com/vector-database-benchmark-tool)

**Learn:**
  - What is a vector database? (vs traditional DB)
  - Key operations: insert, search (KNN), delete
  - FAISS vs Chroma vs Pinecone vs Weaviate
  - Index types: flat, HNSW, IVF

**Hands-On Lab - ChromaDB:**
  ```python
  import chromadb
  
  # Lab 1: Create collection
  client = chromadb.Client()
  collection = client.create_collection("test")
  
  # Lab 2: Add vectors
  collection.add(
      documents=["doc1", "doc2", "doc3"],
      metadatas=[{"source": "a"}, {"source": "b"}, {"source": "a"}],
      ids=["id1", "id2", "id3"]
  )
  
  # Lab 3: Search
  results = collection.query(
      query_texts=["query"],
      n_results=2
  )
  ```

**Exercise:** Index 100 documents, test search quality

**Deliverable:** ChromaDB tutorial notebook

**Weekend:** Build mini-project combining chunking + embeddings + vector search

---

### Week 4: First RAG System (BUILD)

**Day 1-2: LangChain Fundamentals**

**📚 Learning Resources:**
- **Course:** [LangChain for LLM Application Development - DeepLearning.AI](https://www.deeplearning.ai/short-courses/langchain-for-llm-application-development/) (Free, 1 hour)
- **Documentation:** 
  - [LangChain Documentation](https://python.langchain.com/docs/get_started/introduction)
  - [LangChain Expression Language (LCEL)](https://python.langchain.com/docs/expression_language/)
- **Tutorial:** [LangChain RAG Tutorial](https://python.langchain.com/docs/tutorials/rag/)
- **Video:** [LangChain Crash Course](https://www.youtube.com/watch?v=LbT1yp6quS8) (1 hour) - freeCodeCamp
- **GitHub:** [LangChain Templates](https://github.com/langchain-ai/langchain/tree/master/templates) - Example projects
- **Blog:** [LangChain Conceptual Guide](https://blog.langchain.dev/langchain-v0-1-0/) - Core abstractions
- **Documentation:** [LangChain Google Vertex AI](https://python.langchain.com/docs/integrations/platforms/google/)

**Learn:**
  - What is LangChain? (orchestration framework)
  - Key abstractions: Chains, Prompts, Memory, Agents
  - Document loaders
  - LangChain for GCP (langchain-google-vertexai)

**Hands-On Lab:**
  ```python
  # Lab 1: Simple chain
  from langchain_google_vertexai import ChatVertexAI
  from langchain.prompts import PromptTemplate
  
  llm = ChatVertexAI(model_name="gemini-1.5-flash")
  prompt = PromptTemplate.from_template("Explain {topic}")
  chain = prompt | llm
  response = chain.invoke({"topic": "RAG"})
  
  # Lab 2: Document loaders
  from langchain.document_loaders import TextLoader, PyPDFLoader
  # Load and inspect documents
  ```

**Exercise:** Load 5 different file types, explore Document objects

**Deliverable:** LangChain basics notebook

---

**Day 3-5: Build Naive RAG (Guided)**

**📚 Learning Resources:**
- **Tutorial:** [Build a RAG App - LangChain](https://python.langchain.com/docs/tutorials/rag/) - Step-by-step
- **Video:** [RAG from Scratch - LangChain](https://www.youtube.com/watch?v=sVcwVQRHIc8) (15 min)
- **Notebook:** [End-to-End RAG Example](https://github.com/GoogleCloudPlatform/generative-ai/blob/main/gemini/rag/rag_google_documentation_lcel.ipynb) - Google Cloud official
- **Blog:** [Building Your First RAG System](https://blog.langchain.dev/tutorial-chatgpt-over-your-data/)
- **Documentation:** [RetrievalQA Chain](https://python.langchain.com/docs/modules/chains/popular/vector_db_qa)

**Step-by-step tutorial:**
  
  **Step 1: Data Ingestion (Day 3)**
  ```python
  # 1. Load documents from GCS
  from langchain.document_loaders import GCSFileLoader
  
  # 2. Chunk documents
  from langchain.text_splitter import RecursiveCharacterTextSplitter
  splitter = RecursiveCharacterTextSplitter(
      chunk_size=500,
      chunk_overlap=50
  )
  
  # 3. Generate embeddings
  from langchain_google_vertexai import VertexAIEmbeddings
  embeddings = VertexAIEmbeddings(model_name="text-embedding-004")
  
  # 4. Store in ChromaDB
  from langchain.vectorstores import Chroma
  vectorstore = Chroma.from_documents(
      documents=chunks,
      embedding=embeddings,
      persist_directory="./chroma_db"
  )
  ```
  
  **Step 2: Query Pipeline (Day 4)**
  ```python
  # 1. Embed query
  # 2. Search vector store
  retriever = vectorstore.as_retriever(search_kwargs={"k": 3})
  
  # 3. Build RAG chain
  from langchain.chains import RetrievalQA
  qa_chain = RetrievalQA.from_chain_type(
      llm=llm,
      retriever=retriever,
      return_source_documents=True
  )
  
  # 4. Ask questions
  result = qa_chain({"query": "What is RAG?"})
  ```
  
  **Step 3: Testing & Refinement (Day 5)**
  - Test with 10 questions
  - Analyze failures
  - Adjust chunk size
  - Tune retrieval (k=3 vs k=5)

**Deliverable:** Working Naive RAG Jupyter notebook

---

**Day 6-7: FastAPI Basics + Deployment**

**📚 Learning Resources:**
- **Course:** [FastAPI - The Complete Course - freeCodeCamp](https://www.youtube.com/watch?v=tLKKmouUams) (First 2 hours)
- **Documentation:** [FastAPI Official Docs](https://fastapi.tiangolo.com/)
- **Tutorial:** [FastAPI Quickstart](https://fastapi.tiangolo.com/tutorial/)
- **Video:** [FastAPI Crash Course](https://www.youtube.com/watch?v=0sOvCWFmrtA) (30 min)
- **Documentation:** [Pydantic Models](https://docs.pydantic.dev/latest/) - For validation
- **Guide:** [Deploy FastAPI on Cloud Run](https://cloud.google.com/run/docs/quickstarts/build-and-deploy/deploy-python-service)
- **Tutorial:** [Dockerize FastAPI](https://fastapi.tiangolo.com/deployment/docker/)
- **Blog:** [FastAPI Best Practices](https://github.com/zhanymkanov/fastapi-best-practices)

**Learn:**
  - What is FastAPI?
  - REST API design
  - Pydantic models for validation
  - Cloud Run deployment basics

**Hands-On Lab:**
  ```python
  # Lab 1: Simple API
  from fastapi import FastAPI
  from pydantic import BaseModel
  
  app = FastAPI()
  
  class Query(BaseModel):
      question: str
  
  @app.post("/ask")
  def ask_question(query: Query):
      # Call RAG chain
      return {"answer": "..."}
  
  # Lab 2: Deploy to Cloud Run
  # - Write Dockerfile
  # - Build container
  # - Deploy with gcloud
  ```

**Exercise:** Wrap your RAG notebook in an API

**Deliverable:** Deployed RAG API on Cloud Run

**Weekend:** Test your API, fix bugs, document usage

---

## Module 2: Production RAG Pipeline (Week 5-7)

### Week 5: Metadata & Advanced Chunking (LEARN + PRACTICE)

**Day 1-2: Metadata Strategies**
- **Learn:**
  - Why metadata matters (filtering, provenance, access control)
  - Common metadata fields: source, timestamp, author, doc_type, section
  - Metadata extraction techniques
  - Filtering at query time
- **Hands-On Lab:**
  ```python
  # Lab 1: Manual metadata
  from langchain.docstore.document import Document
  
  doc = Document(
      page_content="content",
      metadata={
          "source": "manual.pdf",
          "page": 5,
          "section": "Safety",
          "timestamp": "2024-01-15"
      }
  )
  
  # Lab 2: Automatic metadata extraction
  from langchain.document_loaders import PyPDFLoader
  loader = PyPDFLoader("file.pdf")
  docs = loader.load()  # Inspect metadata
  
  # Lab 3: Custom metadata enrichment
  def add_metadata(doc):
      doc.metadata["word_count"] = len(doc.page_content.split())
      doc.metadata["has_code"] = "```" in doc.page_content
      return doc
  ```
- **Exercise:** Load 10 PDFs, extract and enrich metadata
- **Deliverable:** Metadata extraction pipeline notebook

**Day 3-4: Advanced Chunking**
- **Learn:**
  - Semantic chunking (respecting document structure)
  - Header-aware chunking
  - Table and list preservation
  - Optimal chunk size selection
  - Overlap strategies revisited
- **Hands-On Lab:**
  ```python
  # Compare chunking strategies on structured doc
  from langchain.text_splitter import (
      RecursiveCharacterTextSplitter,
      MarkdownHeaderTextSplitter,
      HTMLHeaderTextSplitter
  )
  
  # Lab 1: Markdown with headers
  md_splitter = MarkdownHeaderTextSplitter(
      headers_to_split_on=[
          ("#", "Header 1"),
          ("##", "Header 2"),
      ]
  )
  
  # Lab 2: HTML with structure
  html_splitter = HTMLHeaderTextSplitter(
      headers_to_split_on=[("h1", "Header 1"), ("h2", "Header 2")]
  )
  
  # Lab 3: Test on 5 different documents
  ```
- **Exercise:** Build custom chunker for code documentation
- **Deliverable:** Chunking strategy decision tree diagram

**Day 5-7: Vertex AI Vector Search Deep Dive**
- **Learn:**
  - Vector Search architecture (vs ChromaDB)
  - Index types: tree-AH, brute force
  - Dimensions and performance trade-offs
  - Metadata filtering in Vector Search
  - Pricing model
- **Hands-On Lab:**
  
  **Part 1: Create Index (Day 5)**
  ```python
  from google.cloud import aiplatform
  
  # Initialize
  aiplatform.init(project="YOUR_PROJECT", location="us-central1")
  
  # Create index
  my_index = aiplatform.MatchingEngineIndex.create_tree_ah_index(
      display_name="rag-demo-index",
      dimensions=768,
      approximate_neighbors_count=10,
      distance_measure_type="DOT_PRODUCT_DISTANCE",
  )
  ```
  
  **Part 2: Deploy Endpoint (Day 6)**
  ```python
  # Create endpoint
  my_endpoint = aiplatform.MatchingEngineIndexEndpoint.create(
      display_name="rag-demo-endpoint",
      public_endpoint_enabled=True
  )
  
  # Deploy index to endpoint
  my_endpoint.deploy_index(
      index=my_index,
      deployed_index_id="deployed_index_id"
  )
  ```
  
  **Part 3: Query (Day 7)**
  ```python
  # Generate test embeddings
  from vertexai.language_models import TextEmbeddingModel
  model = TextEmbeddingModel.from_pretrained("text-embedding-004")
  
  # Search
  response = my_endpoint.find_neighbors(
      deployed_index_id="deployed_index_id",
      queries=[embedding],
      num_neighbors=5
  )
  ```

- **Exercise:** Migrate your ChromaDB data to Vector Search
- **Deliverable:** Working Vector Search endpoint

**Weekend:** Compare ChromaDB vs Vector Search performance

---

### Week 6: Caching, Observability & Cloud Functions (LEARN + PRACTICE)

**Day 1-2: Redis and Caching Strategies**
- **Learn:**
  - When to cache (queries, embeddings, results)
  - Cache invalidation strategies
  - Redis basics: keys, values, TTL
  - Memorystore for Redis on GCP
- **Hands-On Lab:**
  
  **Part 1: Redis Basics**
  ```python
  import redis
  
  # Connect to local Redis (for learning)
  r = redis.Redis(host='localhost', port=6379, db=0)
  
  # Lab exercises:
  # 1. Set/get string
  r.set('key', 'value', ex=300)  # 5 min TTL
  
  # 2. Store embeddings (as JSON)
  import json
  r.set('embedding:doc1', json.dumps([0.1, 0.2, ...]))
  
  # 3. Store query results
  r.set('query:what_is_rag', json.dumps({"answer": "..."}))
  ```
  
  **Part 2: Memorystore Setup (Day 2)**
  ```bash
  # Create Memorystore instance
  gcloud redis instances create rag-cache \
      --size=1 \
      --region=us-central1 \
      --tier=basic
  
  # Get connection info
  gcloud redis instances describe rag-cache --region=us-central1
  ```
  
  **Part 3: Integration**
  ```python
  # Cache wrapper for RAG
  def cached_rag_query(query: str):
      cache_key = f"query:{query}"
      cached = r.get(cache_key)
      
      if cached:
          return json.loads(cached)
      
      # Run RAG pipeline
      result = rag_chain.invoke(query)
      
      # Cache result (1 hour TTL)
      r.set(cache_key, json.dumps(result), ex=3600)
      return result
  ```

- **Exercise:** Measure cache hit rate improvement
- **Deliverable:** Caching layer implementation

**Day 3-4: Cloud Logging & Monitoring**
- **Learn:**
  - Structured logging principles
  - Log levels and when to use each
  - Cloud Logging: log types, filters, sinks
  - Cloud Monitoring: metrics, dashboards, alerts
- **Hands-On Lab:**
  
  **Part 1: Structured Logging**
  ```python
  import logging
  from google.cloud import logging as cloud_logging
  
  # Setup
  client = cloud_logging.Client()
  client.setup_logging()
  
  logger = logging.getLogger(__name__)
  
  # Log with structure
  logger.info(
      "RAG query processed",
      extra={
          "query": "what is RAG?",
          "num_results": 3,
          "latency_ms": 234,
          "cache_hit": False
      }
  )
  ```
  
  **Part 2: Custom Metrics**
  ```python
  from google.cloud import monitoring_v3
  
  client = monitoring_v3.MetricServiceClient()
  
  # Write custom metric (query latency)
  series = monitoring_v3.TimeSeries()
  series.metric.type = "custom.googleapis.com/rag/query_latency"
  # ... configure and write
  ```
  
  **Part 3: Dashboard Creation**
  - Create dashboard in Cloud Console
  - Add charts: query rate, latency p50/p95, error rate
  - Set up alert: p95 latency > 2s

- **Exercise:** Add logging to all your RAG code
- **Deliverable:** Custom monitoring dashboard

**Day 5-7: Cloud Functions for Event-Driven Ingestion**
- **Learn:**
  - Event-driven architecture
  - Cloud Functions vs Cloud Run
  - Triggering functions from GCS
  - Background vs HTTP functions
- **Hands-On Lab:**
  
  **Part 1: Simple Cloud Function (Day 5)**
  ```python
  # main.py
  import functions_framework
  
  @functions_framework.http
  def hello_http(request):
      return "Hello World!"
  
  # Deploy
  gcloud functions deploy hello-http \
      --runtime python311 \
      --trigger-http \
      --allow-unauthenticated
  ```
  
  **Part 2: GCS-Triggered Function (Day 6)**
  ```python
  # main.py
  @functions_framework.cloud_event
  def process_document(cloud_event):
      data = cloud_event.data
      
      bucket = data["bucket"]
      filename = data["name"]
      
      # Download file from GCS
      # Chunk it
      # Embed it
      # Store in Vector Search
      
      print(f"Processed {filename}")
  
  # Deploy with GCS trigger
  gcloud functions deploy process-doc \
      --runtime python311 \
      --trigger-resource YOUR_BUCKET \
      --trigger-event google.storage.object.finalize
  ```
  
  **Part 3: Integration (Day 7)**
  - Upload file to GCS
  - Watch Cloud Functions logs
  - Verify document in Vector Search
  - Handle failures and retries

- **Exercise:** Build complete auto-ingestion pipeline
- **Deliverable:** Event-driven document processor

**Weekend:** End-to-end test with 50 documents

---

### Week 7: Production RAG System (BUILD)

**Day 1-3: Rebuild RAG with All Components**

**Architecture:**
```
GCS Bucket → Cloud Function (trigger) → Process & Embed → Vertex AI Vector Search
                                                                    ↓
User → Cloud Run API → Query Cache (Redis) → Retrieve → LLM → Response
                ↓
        Cloud Logging & Monitoring
```

**Step-by-step rebuild:**

**Day 1: Ingestion Pipeline**
```python
# Cloud Function: process_document
1. GCS trigger receives new file
2. Download and extract metadata
3. Advanced chunking with metadata
4. Generate embeddings (Vertex AI)
5. Upsert to Vector Search
6. Log success/failure
```

**Day 2: Query API with Caching**
```python
# Cloud Run: rag_api
from fastapi import FastAPI, HTTPException
import redis
from google.cloud import aiplatform

app = FastAPI()

# Initialize
redis_client = redis.Redis(...)
vector_search_endpoint = aiplatform.MatchingEngineIndexEndpoint(...)

@app.post("/query")
async def query(q: str, filters: dict = None):
    # 1. Check cache
    cache_key = f"query:{q}:{filters}"
    cached = redis_client.get(cache_key)
    if cached:
        return {"answer": cached, "cached": True}
    
    # 2. Embed query
    query_embedding = embed(q)
    
    # 3. Vector search with metadata filters
    results = vector_search_endpoint.find_neighbors(
        queries=[query_embedding],
        num_neighbors=5,
        filter=filters  # e.g., {"source": "manual.pdf"}
    )
    
    # 4. Retrieve full chunks
    contexts = [get_chunk_content(r.id) for r in results]
    
    # 5. Generate with LLM
    from vertexai.generative_models import GenerativeModel
    model = GenerativeModel("gemini-1.5-flash")
    
    prompt = f"""Answer based only on this context:
    {contexts}
    
    Question: {q}
    
    Answer:"""
    
    answer = model.generate_content(prompt).text
    
    # 6. Cache result
    redis_client.set(cache_key, answer, ex=3600)
    
    # 7. Log
    logger.info("Query processed", extra={
        "query": q,
        "num_contexts": len(contexts),
        "cached": False
    })
    
    return {"answer": answer, "cached": False, "sources": [r.id for r in results]}
```

**Day 3: Guardrails & Error Handling**
```python
# Add:
1. Input validation (max query length, rate limiting)
2. "Answer only from context" system prompt
3. Abstain pattern detection
4. Error handling for all external calls
5. Graceful degradation (if cache fails, continue)
```

**Day 4-5: Testing & Optimization**
- Load testing (100 concurrent requests)
- Measure cache hit rate
- Optimize chunk size based on quality metrics
- Tune retrieval k (3 vs 5 vs 10)
- Cost analysis per query

**Day 6-7: Documentation & Deployment**
- API documentation (OpenAPI/Swagger)
- Architecture diagram
- Deployment guide
- Monitoring runbook
- Cost dashboard

**Deliverable:** Full production RAG system with documentation

**Weekend:** Demo to peers, collect feedback

---

## Module 3: Hybrid Retrieval & Reranking (Week 8-10)

### Week 8: Retrieval Theory & BM25 (LEARN + PRACTICE)

**Day 1-2: Dense vs Sparse Retrieval**
- **Learn:**
  - Dense retrieval: semantic similarity via embeddings
  - Sparse retrieval: keyword matching (TF-IDF, BM25)
  - When dense fails: rare terms, exact matches, acronyms
  - When sparse fails: synonyms, paraphrasing
  - Complementary strengths
- **Theory Exercise:**
  - Given 10 queries, predict which method works better
  - Analyze failure cases from your Week 7 system
- **Reading:** "Dense Passage Retrieval" paper + BM25 algorithm explanation
- **Deliverable:** Dense vs Sparse comparison matrix

**Day 3-5: BM25 Implementation**
- **Learn:**
  - BM25 algorithm: term frequency, document frequency, length normalization
  - Parameters: k1 (term saturation), b (length normalization)
  - Implementation options: Elasticsearch, Whoosh, rank-bm25
- **Hands-On Lab:**
  
  **Part 1: Pure Python BM25 (Day 3)**
  ```python
  from rank_bm25 import BM25Okapi
  import numpy as np
  
  # Sample corpus
  corpus = [
      "RAG systems combine retrieval and generation",
      "Vector databases store embeddings",
      "BM25 is a sparse retrieval algorithm"
  ]
  
  # Tokenize
  tokenized_corpus = [doc.split() for doc in corpus]
  
  # Build BM25 index
  bm25 = BM25Okapi(tokenized_corpus)
  
  # Query
  query = "retrieval algorithm"
  tokenized_query = query.split()
  scores = bm25.get_scores(tokenized_query)
  
  # Get top results
  top_n = np.argsort(scores)[::-1][:3]
  ```
  
  **Part 2: Elasticsearch Setup (Day 4-5)**
  ```bash
  # Install Elasticsearch on Compute Engine or use Elastic Cloud
  # Day 4: Setup
  curl -X PUT "localhost:9200/rag-docs?pretty" -H 'Content-Type: application/json' -d'
  {
    "mappings": {
      "properties": {
        "content": { "type": "text" },
        "metadata": { "type": "object" }
      }
    }
  }'
  
  # Day 5: Python integration
  from elasticsearch import Elasticsearch
  
  es = Elasticsearch(["http://localhost:9200"])
  
  # Index documents
  docs = [
      {"content": "...", "metadata": {"source": "a.pdf"}},
      # ...
  ]
  
  for i, doc in enumerate(docs):
      es.index(index="rag-docs", id=i, document=doc)
  
  # Search
  response = es.search(
      index="rag-docs",
      body={
          "query": {
              "match": {
                  "content": "retrieval algorithm"
              }
          }
      }
  )
  ```

- **Exercise:** Index your Week 7 documents in Elasticsearch
- **Deliverable:** Working BM25 retrieval pipeline

**Day 6-7: Retrieval Evaluation**
- **Learn:**
  - Recall@k: proportion of relevant docs in top-k
  - Precision@k: proportion of top-k that are relevant
  - Mean Reciprocal Rank (MRR)
  - Normalized Discounted Cumulative Gain (nDCG)
- **Hands-On Lab:**
  ```python
  # Build evaluation harness
  def calculate_recall_at_k(query, relevant_ids, retrieved_ids, k):
      top_k = retrieved_ids[:k]
      relevant_retrieved = set(top_k) & set(relevant_ids)
      return len(relevant_retrieved) / len(relevant_ids)
  
  def calculate_mrr(query, relevant_ids, retrieved_ids):
      for i, doc_id in enumerate(retrieved_ids):
          if doc_id in relevant_ids:
              return 1 / (i + 1)
      return 0
  
  # Test on golden dataset
  queries = [
      {
          "query": "What is RAG?",
          "relevant_ids": ["doc1", "doc5", "doc12"]
      },
      # ... 50 queries
  ]
  
  # Compare dense vs BM25
  dense_recall = []
  bm25_recall = []
  
  for q in queries:
      dense_results = vector_search(q["query"])
      bm25_results = elasticsearch_search(q["query"])
      
      dense_recall.append(calculate_recall_at_k(...))
      bm25_recall.append(calculate_recall_at_k(...))
  
  print(f"Dense Recall@5: {np.mean(dense_recall)}")
  print(f"BM25 Recall@5: {np.mean(bm25_recall)}")
  ```

- **Exercise:** Build golden dataset of 30 queries with labeled relevant docs
- **Deliverable:** Evaluation framework notebook

**Weekend:** Run full evaluation, analyze where each method excels

---

### Week 9: Hybrid Search & Reranking (LEARN + PRACTICE)

**Day 1-2: Hybrid Retrieval Strategies**
- **Learn:**
  - Fusion strategies: weighted sum, RRF (Reciprocal Rank Fusion)
  - Normalization challenges (scores from different systems)
  - Query routing: when to use dense, sparse, or both
- **Theory Exercise:**
  - Design fusion strategy for 5 different query types
- **Hands-On Lab:**
  
  **Part 1: Simple Weighted Fusion**
  ```python
  def hybrid_search(query, alpha=0.7):
      # Dense search
      dense_results = vector_search.query(query, k=20)
      dense_scores = {doc.id: doc.score for doc in dense_results}
      
      # BM25 search
      bm25_results = es.search(query, size=20)
      bm25_scores = {hit["_id"]: hit["_score"] for hit in bm25_results["hits"]["hits"]}
      
      # Normalize scores to [0, 1]
      def normalize(scores):
          min_s, max_s = min(scores.values()), max(scores.values())
          return {k: (v - min_s) / (max_s - min_s) for k, v in scores.items()}
      
      dense_norm = normalize(dense_scores)
      bm25_norm = normalize(bm25_scores)
      
      # Combine
      all_ids = set(dense_norm.keys()) | set(bm25_norm.keys())
      hybrid_scores = {}
      
      for doc_id in all_ids:
          d_score = dense_norm.get(doc_id, 0)
          b_score = bm25_norm.get(doc_id, 0)
          hybrid_scores[doc_id] = alpha * d_score + (1 - alpha) * b_score
      
      # Sort by combined score
      sorted_ids = sorted(hybrid_scores.items(), key=lambda x: x[1], reverse=True)
      return [doc_id for doc_id, score in sorted_ids[:5]]
  ```
  
  **Part 2: Reciprocal Rank Fusion**
  ```python
  def rrf_fusion(dense_results, bm25_results, k=60):
      def rrf_score(rank, k=60):
          return 1 / (k + rank)
      
      scores = {}
      
      # Score from dense results
      for rank, doc_id in enumerate(dense_results):
          scores[doc_id] = scores.get(doc_id, 0) + rrf_score(rank, k)
      
      # Score from BM25 results
      for rank, doc_id in enumerate(bm25_results):
          scores[doc_id] = scores.get(doc_id, 0) + rrf_score(rank, k)
      
      return sorted(scores.items(), key=lambda x: x[1], reverse=True)
  ```

- **Exercise:** Test 3 fusion strategies, measure recall improvement
- **Deliverable:** Fusion strategy comparison notebook

**Day 3-5: Reranking Deep Dive**
- **Learn:**
  - Why rerank? (precision over recall)
  - Cross-encoder architecture vs bi-encoder
  - Reranking models: Cohere, bge-reranker, cross-encoder/ms-marco
  - Cost-quality trade-offs
- **Hands-On Lab:**
  
  **Part 1: Cohere Rerank API (Day 3)**
  ```python
  import cohere
  
  co = cohere.Client("YOUR_API_KEY")
  
  # Get initial results (20 docs)
  candidates = hybrid_search(query, k=20)
  
  # Rerank
  reranked = co.rerank(
      model="rerank-english-v2.0",
      query=query,
      documents=[doc.content for doc in candidates],
      top_n=5
  )
  
  # Use top 5 for generation
  ```
  
  **Part 2: Local Cross-Encoder (Day 4)**
  ```python
  from sentence_transformers import CrossEncoder
  
  model = CrossEncoder('cross-encoder/ms-marco-MiniLM-L-6-v2')
  
  # Score query-doc pairs
  pairs = [[query, doc.content] for doc in candidates]
  scores = model.predict(pairs)
  
  # Sort by score
  ranked = sorted(zip(candidates, scores), key=lambda x: x[1], reverse=True)
  top_5 = [doc for doc, score in ranked[:5]]
  ```
  
  **Part 3: Comparison (Day 5)**
  - Measure latency: Cohere vs local
  - Measure quality: precision@5 improvement
  - Cost analysis
  - Deploy local model on Vertex AI

- **Exercise:** Add reranking to your hybrid search, measure improvement
- **Deliverable:** Reranking implementation notebook

**Day 6-7: Multi-Source Retrieval**
- **Learn:**
  - Combining vector store + SQL database
  - Query routing based on query type
  - Structured data (SQL) vs unstructured (vectors)
- **Hands-On Lab:**
  
  **Part 1: Cloud SQL Setup**
  ```sql
  -- Create products table
  CREATE TABLE products (
      id SERIAL PRIMARY KEY,
      name VARCHAR(255),
      category VARCHAR(100),
      price DECIMAL,
      specs JSONB
  );
  
  -- Insert sample data
  INSERT INTO products (name, category, price, specs)
  VALUES ('Product A', 'Electronics', 299.99, '{"ram": "8GB"}');
  ```
  
  **Part 2: Query Router**
  ```python
  from vertexai.generative_models import GenerativeModel
  
  def route_query(query):
      """Classify query type"""
      classifier_prompt = f"""Classify this query:
      - "factual": requires structured data (prices, specs)
      - "conceptual": requires document search
      
      Query: {query}
      Classification:"""
      
      model = GenerativeModel("gemini-1.5-flash")
      result = model.generate_content(classifier_prompt)
      return result.text.strip().lower()
  
  def multi_source_search(query):
      query_type = route_query(query)
      
      if query_type == "factual":
          # Query SQL
          sql_results = execute_sql_query(query)
          return format_sql_results(sql_results)
      else:
          # Query vectors + BM25
          return hybrid_search(query)
  ```

- **Exercise:** Add SQL database with product info, route queries
- **Deliverable:** Multi-source retrieval system

**Weekend:** Full integration test with evaluation

---

### Week 10: Production Hybrid RAG (BUILD)

**Day 1-3: Rebuild with Hybrid Retrieval**

**Updated Architecture:**
```
                    ┌─────────────────┐
                    │   User Query    │
                    └────────┬────────┘
                             │
                    ┌────────▼────────┐
                    │  Query Router   │
                    └────────┬────────┘
                             │
              ┌──────────────┼──────────────┐
              │              │              │
      ┌───────▼──────┐  ┌────▼────┐  ┌─────▼─────┐
      │ Vector Search│  │  BM25   │  │ Cloud SQL │
      │ (Dense)      │  │(Sparse) │  │(Struct.)  │
      └───────┬──────┘  └────┬────┘  └─────┬─────┘
              │              │              │
              └──────────────┼──────────────┘
                             │
                    ┌────────▼────────┐
                    │  Fusion (RRF)   │
                    └────────┬────────┘
                             │
                    ┌────────▼────────┐
                    │   Reranker      │
                    └────────┬────────┘
                             │
                    ┌────────▼────────┐
                    │   LLM Gen       │
                    └─────────────────┘
```

**Implementation:**

**Day 1: Query Router & Multi-Retriever**
```python
from typing import List, Dict
from enum import Enum

class QueryType(Enum):
    CONCEPTUAL = "conceptual"
    FACTUAL = "factual"
    HYBRID = "hybrid"

class MultiRetriever:
    def __init__(self):
        self.vector_search = VectorSearchClient()
        self.bm25_search = ElasticsearchClient()
        self.sql_db = CloudSQLClient()
        self.classifier = QueryClassifier()
    
    def retrieve(self, query: str, k: int = 20) -> List[Document]:
        query_type = self.classifier.classify(query)
        
        if query_type == QueryType.FACTUAL:
            return self.sql_db.query(query)
        elif query_type == QueryType.CONCEPTUAL:
            return self.hybrid_retrieve(query, k)
        else:  # HYBRID
            docs = self.hybrid_retrieve(query, k)
            structs = self.sql_db.query(query)
            return docs + structs
    
    def hybrid_retrieve(self, query: str, k: int) -> List[Document]:
        # Get from both sources
        dense_results = self.vector_search.search(query, k=k)
        sparse_results = self.bm25_search.search(query, size=k)
        
        # RRF fusion
        fused = self.rrf_fusion(dense_results, sparse_results)
        
        return fused[:k]
    
    def rrf_fusion(self, dense, sparse, k=60):
        # Implementation from Day 9
        ...
```

**Day 2: Reranking Pipeline**
```python
class RerankerPipeline:
    def __init__(self, method="cohere"):  # or "local"
        if method == "cohere":
            self.reranker = CohereReranker()
        else:
            self.reranker = LocalCrossEncoder()
    
    def rerank(self, query: str, documents: List[Document], top_k: int = 5):
        # Score all documents
        scores = self.reranker.score(query, documents)
        
        # Sort and return top_k
        ranked = sorted(zip(documents, scores), 
                       key=lambda x: x[1], 
                       reverse=True)
        
        return [doc for doc, score in ranked[:top_k]]

# Integration
retriever = MultiRetriever()
reranker = RerankerPipeline(method="local")

def enhanced_retrieve(query: str):
    # 1. Get candidates (20)
    candidates = retriever.retrieve(query, k=20)
    
    # 2. Rerank to top 5
    top_docs = reranker.rerank(query, candidates, top_k=5)
    
    return top_docs
```

**Day 3: End-to-End API**
```python
from fastapi import FastAPI, HTTPException
from pydantic import BaseModel

app = FastAPI()

class QueryRequest(BaseModel):
    query: str
    use_reranking: bool = True
    metadata_filters: Dict = {}

class QueryResponse(BaseModel):
    answer: str
    sources: List[Dict]
    retrieval_method: str
    num_candidates: int
    cached: bool

@app.post("/query", response_model=QueryResponse)
async def query_endpoint(req: QueryRequest):
    # 1. Check cache
    cache_key = f"query:{req.query}:{req.metadata_filters}"
    cached = redis_client.get(cache_key)
    
    if cached:
        return QueryResponse(**json.loads(cached), cached=True)
    
    # 2. Retrieve
    candidates = retriever.retrieve(req.query, k=20)
    
    # 3. Apply metadata filters
    if req.metadata_filters:
        candidates = [d for d in candidates 
                     if matches_filters(d.metadata, req.metadata_filters)]
    
    # 4. Rerank (optional)
    if req.use_reranking:
        top_docs = reranker.rerank(req.query, candidates, top_k=5)
    else:
        top_docs = candidates[:5]
    
    # 5. Generate
    context = "\n\n".join([d.content for d in top_docs])
    answer = llm.generate(query=req.query, context=context)
    
    # 6. Format response
    response = QueryResponse(
        answer=answer,
        sources=[{"id": d.id, "metadata": d.metadata} for d in top_docs],
        retrieval_method=retriever.last_method,
        num_candidates=len(candidates),
        cached=False
    )
    
    # 7. Cache
    redis_client.set(cache_key, response.json(), ex=3600)
    
    return response
```

**Day 4-5: Evaluation & Optimization**

**Build Comprehensive Eval Suite:**
```python
# evaluation.py
import pandas as pd
from ragas import evaluate
from ragas.metrics import (
    faithfulness,
    answer_relevancy,
    context_recall,
    context_precision
)

class RAGEvaluator:
    def __init__(self, golden_dataset_path):
        self.golden_data = pd.read_csv(golden_dataset_path)
        # Columns: query, ground_truth_answer, relevant_doc_ids
    
    def evaluate_retrieval(self):
        """Measure retrieval quality"""
        results = []
        
        for _, row in self.golden_data.iterrows():
            query = row["query"]
            relevant_ids = eval(row["relevant_doc_ids"])  # List
            
            # Get retrieval results
            retrieved = retriever.retrieve(query, k=20)
            retrieved_ids = [d.id for d in retrieved]
            
            # Calculate metrics
            recall_5 = self.recall_at_k(relevant_ids, retrieved_ids, k=5)
            recall_10 = self.recall_at_k(relevant_ids, retrieved_ids, k=10)
            mrr = self.calculate_mrr(relevant_ids, retrieved_ids)
            
            results.append({
                "query": query,
                "recall@5": recall_5,
                "recall@10": recall_10,
                "mrr": mrr
            })
        
        df = pd.DataFrame(results)
        return df
    
    def evaluate_end_to_end(self):
        """Measure answer quality with RAGAS"""
        from datasets import Dataset
        
        # Prepare data
        data = {
            "question": [],
            "answer": [],
            "contexts": [],
            "ground_truth": []
        }
        
        for _, row in self.golden_data.iterrows():
            query = row["query"]
            ground_truth = row["ground_truth_answer"]
            
            # Get system answer
            docs = enhanced_retrieve(query)
            answer = llm.generate(query, docs)
            
            data["question"].append(query)
            data["answer"].append(answer)
            data["contexts"].append([d.content for d in docs])
            data["ground_truth"].append(ground_truth)
        
        # Evaluate
        dataset = Dataset.from_dict(data)
        results = evaluate(
            dataset,
            metrics=[faithfulness, answer_relevancy, context_recall, context_precision]
        )
        
        return results

# Run evaluation
evaluator = RAGEvaluator("golden_dataset.csv")

# Retrieval metrics
retrieval_results = evaluator.evaluate_retrieval()
print(f"Mean Recall@5: {retrieval_results['recall@5'].mean()}")
print(f"Mean MRR: {retrieval_results['mrr'].mean()}")

# Answer quality
answer_results = evaluator.evaluate_end_to_end()
print(answer_results)
```

**Optimization:**
- Tune fusion weights (alpha in weighted fusion)
- Experiment with reranker models
- Adjust k for initial retrieval
- A/B test with/without reranking

**Day 6-7: Documentation & Polish**
- API documentation with examples
- Architecture diagram (updated)
- Performance benchmarks
- Cost analysis
- Deployment guide

**Deliverable:** Production hybrid RAG with evaluation report

**Weekend:** Reflect on improvement vs Week 7 baseline

---

## Module 4: Multi-Hop & Iterative RAG (Week 11-13)

### Week 11: Query Decomposition & Reasoning (LEARN + PRACTICE)

**Day 1-2: Multi-Hop Query Analysis**
- **Learn:**
  - What are multi-hop questions?
  - Examples: "Compare X and Y", "How did A lead to B?", "What changed between 2020 and 2024?"
  - Why single retrieval fails
  - Decomposition strategies
- **Theory Exercise:**
  - Analyze 20 complex queries
  - Manually decompose into sub-questions
  - Identify dependency chains
- **Reading:** "Self-Ask" and "ReAct" papers
- **Deliverable:** Query decomposition framework document

**Day 3-5: LangGraph Fundamentals**
- **Learn:**
  - What is LangGraph? (state machines for LLM workflows)
  - Key concepts: State, Nodes, Edges, Conditional routing
  - StateGraph vs MessageGraph
  - Checkpointing and persistence
- **Hands-On Lab:**
  
  **Part 1: Simple State Machine (Day 3)**
  ```python
  from langgraph.graph import StateGraph, END
  from typing import TypedDict
  
  # Define state
  class State(TypedDict):
      count: int
      message: str
  
  # Define nodes
  def increment(state: State):
      return {"count": state["count"] + 1}
  
  def check_count(state: State):
      if state["count"] >= 3:
          return END
      return "increment"
  
  # Build graph
  workflow = StateGraph(State)
  workflow.add_node("increment", increment)
  workflow.add_conditional_edges("increment", check_count)
  workflow.set_entry_point("increment")
  
  app = workflow.compile()
  
  # Run
  result = app.invoke({"count": 0, "message": ""})
  ```
  
  **Part 2: RAG-Specific Graph (Day 4-5)**
  ```python
  from langgraph.graph import StateGraph
  from typing import TypedDict, List
  
  class RAGState(TypedDict):
      question: str
      sub_questions: List[str]
      retrieved_docs: List[str]
      answer: str
      iteration: int
  
  def decompose_query(state: RAGState):
      """Use LLM to break down question"""
      prompt = f"""Break this complex question into simpler sub-questions:
      
      Question: {state['question']}
      
      Sub-questions (JSON list):"""
      
      # Call LLM
      response = llm.generate(prompt)
      sub_questions = json.loads(response)
      
      return {"sub_questions": sub_questions, "iteration": 0}
  
  def retrieve_for_subquestion(state: RAGState):
      """Retrieve docs for current sub-question"""
      current_q = state["sub_questions"][state["iteration"]]
      docs = retriever.retrieve(current_q, k=5)
      
      return {"retrieved_docs": state["retrieved_docs"] + docs}
  
  def should_continue(state: RAGState):
      if state["iteration"] >= len(state["sub_questions"]) - 1:
          return "synthesize"
      return "retrieve_next"
  
  def advance_iteration(state: RAGState):
      return {"iteration": state["iteration"] + 1}
  
  def synthesize_answer(state: RAGState):
      """Combine all retrieved context into final answer"""
      all_context = "\n\n".join(state["retrieved_docs"])
      
      prompt = f"""Based on this context:
      {all_context}
      
      Answer the original question: {state['question']}
      
      Answer:"""
      
      answer = llm.generate(prompt)
      return {"answer": answer}
  
  # Build graph
  workflow = StateGraph(RAGState)
  workflow.add_node("decompose", decompose_query)
  workflow.add_node("retrieve", retrieve_for_subquestion)
  workflow.add_node("advance", advance_iteration)
  workflow.add_node("synthesize", synthesize_answer)
  
  workflow.set_entry_point("decompose")
  workflow.add_edge("decompose", "retrieve")
  workflow.add_conditional_edges("retrieve", should_continue, {
      "retrieve_next": "advance",
      "synthesize": "synthesize"
  })
  workflow.add_edge("advance", "retrieve")
  workflow.add_edge("synthesize", END)
  
  app = workflow.compile()
  ```

- **Exercise:** Build a 5-node graph for your domain
- **Deliverable:** LangGraph tutorial notebook

**Day 6-7: Iterative Retrieval Patterns**
- **Learn:**
  - Retrieve → Reason → Refine pattern
  - Evidence accumulation
  - Stopping criteria (max hops, confidence threshold)
  - Context window management
- **Hands-On Lab:**
  ```python
  class IterativeRAG:
      def __init__(self, max_iterations=3):
          self.max_iterations = max_iterations
      
      def run(self, query: str):
          iteration = 0
          accumulated_context = []
          
          while iteration < self.max_iterations:
              # Retrieve
              docs = self.retrieve(query, iteration)
              accumulated_context.extend(docs)
              
              # Reason about sufficiency
              sufficient = self.check_sufficiency(
                  query, 
                  accumulated_context
              )
              
              if sufficient:
                  break
              
              # Refine query for next iteration
              query = self.refine_query(query, accumulated_context)
              iteration += 1
          
          # Synthesize final answer
          return self.synthesize(query, accumulated_context)
      
      def check_sufficiency(self, query, context):
          """Ask LLM if we have enough info"""
          prompt = f"""Given this context, can we answer the question?
          
          Context: {context}
          Question: {query}
          
          Answer YES or NO:"""
          
          response = llm.generate(prompt).strip().upper()
          return response == "YES"
      
      def refine_query(self, original_query, context):
          """Generate follow-up query"""
          prompt = f"""We're trying to answer: {original_query}
          
          We've gathered: {context}
          
          What specific information are we still missing? 
          Generate a focused follow-up question:"""
          
          return llm.generate(prompt)
  ```

- **Exercise:** Test iterative retrieval on 10 complex queries
- **Deliverable:** Iterative RAG implementation

**Weekend:** Compare single-hop vs multi-hop performance

---

### Week 12: Advanced Multi-Hop Techniques (PRACTICE + BUILD)

**Day 1-2: Contradiction Detection**
- **Learn:**
  - Why contradictions occur (multiple sources, temporal changes)
  - Detection strategies: entailment models, semantic comparison
  - Resolution strategies: timestamp-based, source authority, present both
- **Hands-On Lab:**
  ```python
  from sentence_transformers import CrossEncoder
  
  class ContradictionHandler:
      def __init__(self):
          self.nli_model = CrossEncoder('cross-encoder/nli-deberta-v3-base')
      
      def detect_contradictions(self, statements: List[str]):
          """Find conflicting statements"""
          contradictions = []
          
          for i, stmt1 in enumerate(statements):
              for j, stmt2 in enumerate(statements[i+1:], i+1):
                  # Check entailment
                  score = self.nli_model.predict([
                      [stmt1, stmt2]
                  ])[0]
                  
                  # Classes: entailment, neutral, contradiction
                  if score[2] > 0.7:  # Contradiction score
                      contradictions.append((i, j, stmt1, stmt2))
          
          return contradictions
      
      def resolve(self, stmt1, stmt2, metadata1, metadata2):
          """Resolve contradiction using metadata"""
          # Strategy 1: Prefer more recent
          if metadata1.get("timestamp") and metadata2.get("timestamp"):
              if metadata1["timestamp"] > metadata2["timestamp"]:
                  return stmt1, "more_recent"
              else:
                  return stmt2, "more_recent"
          
          # Strategy 2: Present both
          return f"Conflicting information: [{stmt1}] vs [{stmt2}]", "both"
  ```

- **Exercise:** Create dataset with contradictions, test resolution
- **Deliverable:** Contradiction handling module

**Day 3-5: Citation & Provenance Tracking**
- **Learn:**
  - Why citations matter (transparency, fact-checking)
  - Per-claim attribution vs per-answer
  - Citation formats
  - Handling multi-hop citations
- **Hands-On Lab:**
  ```python
  from typing import List, Dict
  from dataclasses import dataclass
  
  @dataclass
  class Citation:
      source_id: str
      chunk_id: str
      text: str
      confidence: float
      hop_number: int
  
  class CitationTracker:
      def __init__(self):
          self.citations = []
      
      def add_citation(self, source_id, chunk_id, text, hop=0):
          self.citations.append(Citation(
              source_id=source_id,
              chunk_id=chunk_id,
              text=text,
              confidence=1.0,
              hop_number=hop
          ))
      
      def format_citations(self):
          """Format for display"""
          formatted = []
          
          for i, cite in enumerate(self.citations, 1):
              formatted.append(
                  f"[{i}] {cite.source_id} (Hop {cite.hop_number}): "
                  f"{cite.text[:100]}..."
              )
          
          return "\n".join(formatted)
      
      def get_per_claim_citations(self, answer: str):
          """Map claims to citations (simplified)"""
          sentences = answer.split(". ")
          claim_citations = {}
          
          for i, sent in enumerate(sentences):
              # Find most relevant citation
              relevant = self.find_relevant_citation(sent)
              claim_citations[i] = relevant
          
          return claim_citations
      
      def find_relevant_citation(self, claim: str):
          """Find citation that best supports claim"""
          # Use semantic similarity
          scores = []
          for cite in self.citations:
              score = self.similarity(claim, cite.text)
              scores.append(score)
          
          best_idx = max(range(len(scores)), key=scores.__getitem__)
          return self.citations[best_idx]
  ```

- **Exercise:** Add citation tracking to your multi-hop system
- **Deliverable:** Citation system implementation

**Day 6-7: Build Complete Multi-Hop RAG**

**Full Implementation:**
```python
from langgraph.graph import StateGraph, END
from typing import TypedDict, List, Dict

class MultiHopRAGState(TypedDict):
    original_question: str
    sub_questions: List[str]
    current_hop: int
    retrieved_contexts: List[Dict]  # {hop, docs, query}
    accumulated_evidence: List[str]
    contradictions: List[Dict]
    citations: List[Citation]
    final_answer: str

class MultiHopRAG:
    def __init__(self):
        self.max_hops = 3
        self.retriever = EnhancedRetriever()
        self.citation_tracker = CitationTracker()
        self.contradiction_handler = ContradictionHandler()
        
        # Build graph
        self.app = self._build_graph()
    
    def _build_graph(self):
        workflow = StateGraph(MultiHopRAGState)
        
        # Add nodes
        workflow.add_node("decompose", self.decompose)
        workflow.add_node("retrieve", self.retrieve_hop)
        workflow.add_node("check_contradictions", self.check_contradictions)
        workflow.add_node("decide_next", self.decide_next_action)
        workflow.add_node("synthesize", self.synthesize)
        
        # Add edges
        workflow.set_entry_point("decompose")
        workflow.add_edge("decompose", "retrieve")
        workflow.add_edge("retrieve", "check_contradictions")
        workflow.add_conditional_edges(
            "check_contradictions",
            self.should_continue,
            {
                "continue": "decide_next",
                "done": "synthesize"
            }
        )
        workflow.add_edge("decide_next", "retrieve")
        workflow.add_edge("synthesize", END)
        
        return workflow.compile()
    
    def decompose(self, state: MultiHopRAGState):
        """Decompose complex question"""
        prompt = f"""Break down this question into 2-3 sub-questions:
        
        Question: {state['original_question']}
        
        Return as JSON list of strings:"""
        
        response = llm.generate(prompt)
        sub_questions = json.loads(response)
        
        return {
            "sub_questions": sub_questions,
            "current_hop": 0,
            "retrieved_contexts": [],
            "accumulated_evidence": [],
            "contradictions": [],
            "citations": []
        }
    
    def retrieve_hop(self, state: MultiHopRAGState):
        """Retrieve for current hop"""
        hop = state["current_hop"]
        query = state["sub_questions"][hop]
        
        # Retrieve documents
        docs = self.retriever.retrieve(query, k=5)
        
        # Track citations
        for doc in docs:
            self.citation_tracker.add_citation(
                source_id=doc.metadata["source"],
                chunk_id=doc.id,
                text=doc.content,
                hop=hop
            )
        
        # Update state
        state["retrieved_contexts"].append({
            "hop": hop,
            "query": query,
            "docs": [d.content for d in docs]
        })
        
        state["accumulated_evidence"].extend([d.content for d in docs])
        state["citations"] = self.citation_tracker.citations
        
        return state
    
    def check_contradictions(self, state: MultiHopRAGState):
        """Detect and handle contradictions"""
        evidence = state["accumulated_evidence"]
        
        contradictions = self.contradiction_handler.detect_contradictions(
            evidence
        )
        
        if contradictions:
            # Resolve each contradiction
            resolved = []
            for c in contradictions:
                resolution = self.contradiction_handler.resolve(
                    c[2], c[3], {}, {}  # statements and metadata
                )
                resolved.append({
                    "original": [c[2], c[3]],
                    "resolution": resolution
                })
            
            state["contradictions"] = resolved
        
        return state
    
    def should_continue(self, state: MultiHopRAGState):
        """Decide if we need more hops"""
        hop = state["current_hop"]
        
        # Stop if max hops reached
        if hop >= len(state["sub_questions"]) - 1:
            return "done"
        
        # Check if we have sufficient evidence
        sufficient = self._check_sufficiency(state)
        
        if sufficient:
            return "done"
        
        return "continue"
    
    def _check_sufficiency(self, state: MultiHopRAGState):
        """Use LLM to determine if we have enough info"""
        prompt = f"""Question: {state['original_question']}
        
        Evidence gathered so far:
        {state['accumulated_evidence']}
        
        Can we answer the question with this information? YES or NO:"""
        
        response = llm.generate(prompt).strip().upper()
        return response == "YES"
    
    def decide_next_action(self, state: MultiHopRAGState):
        """Move to next hop"""
        state["current_hop"] += 1
        return state
    
    def synthesize(self, state: MultiHopRAGState):
        """Create final answer with citations"""
        evidence = "\n\n".join(state["accumulated_evidence"])
        
        # Handle contradictions in prompt
        contradiction_text = ""
        if state["contradictions"]:
            contradiction_text = "\n\nNote: Some contradictions were found:\n"
            for c in state["contradictions"]:
                contradiction_text += f"- {c['resolution']}\n"
        
        prompt = f"""Answer this question using the provided evidence:
        
        Question: {state['original_question']}
        
        Evidence (from {state['current_hop'] + 1} retrieval hops):
        {evidence}
        
        {contradiction_text}
        
        Provide a comprehensive answer with inline citations [1], [2], etc.:"""
        
        answer = llm.generate(prompt)
        
        # Add citation list
        citations_formatted = self.citation_tracker.format_citations()
        full_answer = f"{answer}\n\nSources:\n{citations_formatted}"
        
        state["final_answer"] = full_answer
        return state
    
    def run(self, question: str):
        """Execute multi-hop RAG"""
        initial_state = {
            "original_question": question
        }
        
        result = self.app.invoke(initial_state)
        return result["final_answer"]

# Usage
multi_hop_rag = MultiHopRAG()
answer = multi_hop_rag.run("How did the 2008 financial crisis impact renewable energy investment in the EU?")
print(answer)
```

**Deliverable:** Complete multi-hop RAG system

**Weekend:** Full testing with complex queries

---

### Week 13: Multi-Hop RAG Refinement (BUILD)

**Day 1-2: Integration with Production System**
- Wrap multi-hop logic in FastAPI
- Add configuration (max_hops, enable_contradiction_checking)
- Performance optimization (parallel retrieval when possible)

**Day 3-4: Comprehensive Evaluation**
```python
# Build multi-hop test suite
test_cases = [
    {
        "question": "Compare X and Y",
        "expected_hops": 2,
        "expected_sources": ["doc1", "doc5"]
    },
    # ... 30 test cases
]

# Evaluate
results = []
for test in test_cases:
    answer = multi_hop_rag.run(test["question"])
    
    # Check correctness
    # Check citation quality
    # Check hop efficiency
    
    results.append({
        "question": test["question"],
        "success": ...,
        "num_hops_used": ...,
        "citation_quality": ...
    })
```

**Day 5-7: Documentation & Demo**
- Architecture diagram
- Multi-hop flow visualization
- API documentation
- Demo notebook with examples

**Deliverable:** Production multi-hop RAG with evaluation

---

## Phase 5: Agentic RAG Systems (Week 9-10)

### Week 9-10: Level 4 - Agentic RAG with Tool Use

**Learning Objectives:**
- Make retrieval a decision, not a fixed step
- Implement agent patterns (ReAct, Plan-and-Execute)
- Manage non-determinism and tool budgets
- Secure agent execution

**Project:**
Autonomous research agent with multiple tools:
- Vector search tool
- Web search tool (via SerpAPI or Vertex AI Search)
- Calculator/Python REPL tool
- Cloud SQL query tool

**Implementation:**

1. **Agent Framework** (3 days)
   - Implement ReAct agent using Vertex AI function calling
   - Tool registry and schema definitions
   - Use Pydantic for tool input validation
   - Deploy on Cloud Run with increased timeout (300s)

2. **Tool Development** (3 days)
   - **Vector Search Tool:** Query Vertex AI Vector Search
   - **Web Search Tool:** Integrate Google Search API or Vertex AI Search
   - **Calculator Tool:** Safe eval with ast.literal_eval
   - **Database Tool:** Parameterized Cloud SQL queries with guardrails

3. **Agent Safety & Control** (2 days)
   - Max iterations: 10
   - Tool call rate limiting
   - Prompt injection defenses (input validation)
   - Tool access control matrix
   - Budget tracking (token usage, API costs)

4. **Observability** (2 days)
   - Log every tool call with inputs/outputs
   - Create agent trace viewer
   - Failure replay capability
   - Set up alerts for excessive iterations

**GCP Services:**
- Vertex AI (Gemini with function calling)
- Cloud SQL (structured data)
- Cloud Run (agent service)
- Cloud Logging (detailed traces)

**Security Considerations:**
- Never execute arbitrary code
- SQL query allowlist
- Input sanitization
- Tool timeout limits

**Deliverable:** Production agent with 4+ tools and safety guardrails

---

## Phase 6: Knowledge Graph RAG (Week 11-12)

### Week 11-12: Level 5 - Graph-RAG / Knowledge-Aware Retrieval

**Learning Objectives:**
- Understand when graphs beat embeddings
- Extract and link entities
- Construct and query knowledge graphs
- Combine graph and vector retrieval

**Project:**
Build a knowledge-graph-enhanced RAG system for a structured domain (e.g., scientific papers, company org structure, product catalogs)

**Implementation:**

1. **Graph Construction** (3 days)
   - Entity extraction using Vertex AI (Gemini or custom NER)
   - Entity linking and canonicalization
   - Relationship extraction
   - Store in Neo4j (deploy on GCP Compute Engine) or use Cloud Spanner's graph features
   - Validation and quality checks

2. **Hybrid Retrieval** (2 days)
   - Vector search for general queries
   - Graph traversal for relationship queries
   - Decision logic: when to use which retrieval method
   - Query classifier using Vertex AI

3. **Graph Query Patterns** (2 days)
   - Subgraph expansion (n-hop neighbors)
   - Path queries (shortest path between entities)
   - Pattern matching (CYPHER queries)
   - Convert graph results to natural language

4. **Synthesis & Grounding** (2 days)
   - Convert subgraph to narrative
   - Cite both graph facts and source documents
   - Handle incomplete graphs gracefully
   - Confidence scoring for graph-derived facts

**Data Model Example:**
```
(Document)-[:CONTAINS]->(Entity)
(Entity)-[:RELATED_TO]->(Entity)
(Entity)-[:DEFINED_IN]->(Document)
```

**Tools:**
- Neo4j (self-hosted on Compute Engine)
- `neo4j` Python driver
- `spacy` or Vertex AI for NER
- `networkx` for graph analysis

**Deliverable:** Graph-RAG system with entity-centric querying

---

## Phase 7: Stateful & Personalized RAG (Week 13-14)

### Week 13-14: Level 6 - Memory-Augmented RAG

**Learning Objectives:**
- Implement durable context across sessions
- Balance personalization with correctness
- Handle multi-tenant memory safely
- Prevent memory poisoning

**Project:**
Personalized research assistant that remembers user preferences, past queries, and work in progress

**Implementation:**

1. **Memory Architecture** (3 days)
   ```
   - Episodic Memory: Cloud SQL (user interaction history)
   - Semantic Memory: Vertex AI Vector Search (user facts/preferences)
   - Task Memory: Redis (active session context)
   ```

2. **Memory Read/Write Policies** (2 days)
   - **What to store:** Verified facts, user preferences, query patterns
   - **When to store:** After confirmed answers, explicit saves
   - **How to expire:** TTL for sessions, archival for long-term
   - Separate "user prefs" namespace from "domain facts"

3. **Personalization Without Corruption** (2 days)
   - Never let user memory override ground truth
   - Use memory to filter/prioritize, not replace facts
   - Explicit user preference panel
   - Memory audit trail

4. **Multi-Tenant Safety** (2 days)
   - Strict tenant isolation in Cloud SQL
   - Row-level security policies
   - PII detection and redaction (Cloud DLP API)
   - Per-tenant vector search namespaces

5. **Memory Debugging** (1 day)
   - Memory inspection UI
   - Reset/clear memory capability
   - Detect memory drift
   - Alert on "memory poisoning" patterns

**GCP Services:**
- Cloud SQL (PostgreSQL)
- Memorystore Redis
- Cloud DLP API (PII detection)
- Vertex AI Vector Search (namespaced)

**Deliverable:** Personalized RAG with safe memory management

---

## Phase 8: Self-Optimization & Production Excellence (Week 15-16)

### Week 15-16: Level 7 - Self-Optimizing RAG + Production Capstone

**Learning Objectives:**
- Build comprehensive evaluation pipelines
- Implement automatic tuning
- Create feedback loops
- Deploy production-grade RAG service

**Final Project:**
Production-ready RAG service with continuous improvement

**Week 15: Evaluation & Optimization**

1. **Evaluation Framework** (3 days)
   - **Retrieval Metrics:** Recall@k, MRR, nDCG
   - **Answer Metrics:** Faithfulness, groundedness, relevance
   - Golden dataset: 200 query-answer pairs
   - Synthetic data generation (carefully)
   - RAGAS evaluation pipeline

2. **Automatic Tuning** (2 days)
   - Hyperparameter sweep:
     - Chunk size: [300, 500, 1000]
     - Overlap: [0, 50, 100]
     - top-k: [3, 5, 10, 20]
     - Reranker threshold: [0.5, 0.7, 0.9]
   - Use Vertex AI Experiments for tracking
   - A/B testing framework

3. **Feedback Loop** (2 days)
   - Explicit feedback: thumbs up/down
   - Implicit signals: follow-up queries, document clicks
   - Store feedback in BigQuery
   - Weekly retraining pipeline

**Week 16: Production Excellence**

4. **Reference Architecture** (2 days)
   ```
   Cloud Load Balancer
       ↓
   Cloud Run (API gateway + auth)
       ↓
   Vertex AI (LLM + embeddings)
   Vertex AI Vector Search
   Cloud SQL (metadata + memory)
   Memorystore Redis (cache)
       ↓
   Cloud Logging + Monitoring + Error Reporting
   ```

5. **Enterprise Features** (2 days)
   - Document-level ACL (Firestore or Cloud SQL)
   - Multi-tenant partitioning
   - Index lifecycle management (refresh, versioning)
   - Cost tracking per tenant
   - Rate limiting (Cloud Armor or API Gateway)

6. **Security & Governance** (2 days)
   - Red teaming exercises:
     - Prompt injection attempts
     - Data exfiltration probes
     - Jailbreak attempts
   - Input validation and sanitization
   - Output filtering
   - Audit logging to Cloud Audit Logs

7. **Documentation & Operations** (1 day)
   - Architecture diagrams
   - SLOs: 99.9% uptime, <2s p95 latency
   - Incident response runbook
   - Cost optimization guide
   - Deployment playbook

**GCP Services (Full Stack):**
- Cloud Load Balancer
- Cloud Run (with authentication)
- Cloud Armor (WAF)
- Vertex AI (LLM, embeddings, vector search)
- Cloud SQL
- Memorystore Redis
- BigQuery (analytics)
- Cloud Logging, Monitoring, Error Reporting
- Cloud Audit Logs
- Cloud DLP
- Secret Manager
- Cloud Build (CI/CD)

**Deliverable:** Production-ready, enterprise-grade RAG system with documentation

---

## Course Projects Progression

### Project Track Summary

| Phase | Project | Technologies | Duration |
|-------|---------|-------------|----------|
| 1-2 | **Basic Doc QA** | Cloud Run, Vertex AI, ChromaDB | 2 weeks |
| 2 | **Production Pipeline** | + Vertex AI Vector Search, Redis, Cloud Functions | 2 weeks |
| 3 | **Hybrid Customer Support** | + Elasticsearch/Cloud SQL, Reranking | 2 weeks |
| 4 | **Multi-Hop Research Agent** | + LangGraph, Citation tracking | 2 weeks |
| 5 | **Tool-Using Agent** | + Function calling, Web search, Safety | 2 weeks |
| 6 | **Graph-RAG System** | + Neo4j, Entity extraction | 2 weeks |
| 7 | **Personalized Assistant** | + Cloud SQL, DLP, Memory management | 2 weeks |
| 8 | **Production Capstone** | Full stack + Evaluation + Operations | 2 weeks |

---

## Library "Golden Path" (GCP Edition)

### Core Stack
```python
# LLM & Embeddings
google-cloud-aiplatform>=1.40.0  # Vertex AI SDK
anthropic>=0.18.0                 # Optional: Claude via Anthropic

# Orchestration (choose one initially, then explore both)
langchain>=0.1.0
langchain-google-vertexai>=0.0.6
# OR
llama-index>=0.9.0

# Vector Storage
chromadb>=0.4.0                   # Weeks 1-2
# google-cloud-aiplatform          # Vertex AI Vector Search (Week 3+)

# Retrieval Enhancement
elasticsearch>=8.0.0              # Hybrid retrieval
rank-bm25>=0.2.2                  # BM25 implementation
sentence-transformers>=2.2.0      # Reranking

# Graph (Week 11-12)
neo4j>=5.0.0
networkx>=3.0

# Agent & Workflow
langgraph>=0.0.20

# Evaluation
ragas>=0.1.0
deepeval>=0.20.0

# GCP Services
google-cloud-storage
google-cloud-logging
google-cloud-monitoring
google-cloud-dlp
google-cloud-secret-manager

# API & Deployment
fastapi>=0.104.0
uvicorn[standard]>=0.24.0
pydantic>=2.0.0

# Document Processing
pypdf>=3.17.0
python-docx>=1.1.0
unstructured>=0.11.0

# Utilities
python-dotenv
tenacity                          # Retries
tiktoken                          # Token counting
```

---

## Weekly Schedule Template

**Typical Week Structure:**

- **Monday-Wednesday (6-8 hours):** Theory + Initial implementation
- **Thursday (2-3 hours):** Deep dive / debugging
- **Friday (2 hours):** Code review + testing
- **Weekend (2-4 hours):** Project completion + documentation

---

## Evaluation & Certification

### Weekly Assessments
- Code reviews (self + peer if in cohort)
- Project functionality checklist
- Performance benchmarks

### Final Capstone Evaluation
1. **System Performance:**
   - Retrieval recall > 80%
   - Answer quality score > 0.85 (RAGAS)
   - p95 latency < 2s
   - Successfully handles 100 concurrent requests

2. **Code Quality:**
   - Production-ready error handling
   - Comprehensive logging
   - Security best practices
   - Documentation completeness

3. **Presentation:**
   - 30-minute architecture walkthrough
   - Demo of all features
   - Cost analysis ($X per 1000 queries)
   - Lessons learned document

---

## Cost Management

### Estimated Monthly GCP Costs (Learning Phase)

| Service | Usage | Cost |
|---------|-------|------|
| Vertex AI (Gemini Flash) | ~1M tokens/day | ~$30 |
| Vertex AI Embeddings | ~500K embeddings | ~$10 |
| Vector Search | Small index | ~$50 |
| Cloud Run | Dev traffic | ~$5 |
| Cloud SQL | db-f1-micro | ~$15 |
| Memorystore Redis | Basic tier | ~$25 |
| Cloud Storage | <100GB | ~$2 |
| Networking | Minimal | ~$5 |
| **Total** | | **~$140-150/month** |

### Cost Optimization Tips
1. Use `gemini-1.5-flash` instead of `pro` for development
2. Set billing alerts at $100, $150, $200
3. Use `us-central1` region (lowest cost)
4. Delete resources when not in use (especially Vector Search indexes)
5. Use Cloud Storage lifecycle policies
6. Cache aggressively

---

## Support & Resources

### Official Documentation
- [Vertex AI Documentation](https://cloud.google.com/vertex-ai/docs)
- [Vector Search Guide](https://cloud.google.com/vertex-ai/docs/vector-search)
- [LangChain GCP Integration](https://python.langchain.com/docs/integrations/platforms/google)

### Community
- Google Cloud Skills Boost (free labs)
- r/GoogleCloud
- LangChain Discord
- Stack Overflow (google-cloud-platform tag)

### Office Hours (Self-Study)
- Weekly reflection: "What worked? What didn't?"
- Bi-weekly code review with peers or mentors
- Monthly architecture review

---

## Next Steps

1. **Week 0 (Preparation):**
   - Create GCP account
   - Request quota increases for Vertex AI
   - Set up billing alerts
   - Install gcloud CLI
   - Review Python async programming (if rusty)

2. **Week 1 (Start Date):**
   - Complete environment setup
   - Begin "Hello RAG" notebook
   - Join community forums

3. **Month 4+ (Post-Completion):**
   - Deploy a production system
   - Contribute to open-source RAG projects
   - Share learnings via blog or talks
   - Explore advanced topics: multimodal RAG, fine-tuning embeddings

---

## Success Criteria

By the end of 16 weeks, you will:

✅ Understand RAG architecture from first principles  
✅ Build 8 progressively complex RAG systems  
✅ Deploy production-ready services on GCP  
✅ Implement evaluation and optimization pipelines  
✅ Handle security, privacy, and cost considerations  
✅ Have a portfolio demonstrating RAG mastery  

**Most importantly:** You'll know *when* to use each RAG pattern and *why*, making you a true RAG architect.

---

## Customization Options

This course can be adapted for:
- **Faster track (8 weeks):** 20-25 hours/week, skip Phases 6-7
- **Deeper track (24 weeks):** Add specialized modules (multimodal RAG, RAG for code, domain-specific fine-tuning)
- **Team learning:** Form cohorts, peer code reviews, shared projects
- **Enterprise focus:** Emphasize governance, compliance, enterprise patterns

---

**Ready to begin your RAG mastery journey? Start with Week 0 prep, and I'll be here to help you through each phase!**
# RAG Mastery Course - Remaining Modules (Week 14-20)

## Module 5: Agentic RAG (Week 14-15)

### Week 14: Agent Fundamentals (LEARN + PRACTICE)

**LEARN Phase (3 days):**
- **Day 1-2: Agent Theory**
  - ReAct pattern (Reason + Act)
  - Plan-and-Execute pattern
  - Tool-use paradigm
  - Read: "ReAct: Synergizing Reasoning and Acting in Language Models"

- **Day 3: Gemini Function Calling**
  - Study Vertex AI function calling documentation
  - Understand tool schemas (Pydantic)
  - Parameter validation

**PRACTICE Phase (4 days):**
- **Day 4-5: Build Simple Tools**
  ```python
  # Tool 1: Calculator
  def calculator(expression: str) -> float:
      """Safely evaluate math expressions"""
      return ast.literal_eval(expression)
  
  # Tool 2: Search Documents
  def search_docs(query: str) -> List[str]:
      """Search vector database"""
      return retriever.retrieve(query, k=3)
  
  # Tool 3: Query Database
  def query_database(sql: str) -> pd.DataFrame:
      """Execute safe SQL query"""
      # Validate SQL first
      return pd.read_sql(sql, connection)
  ```

- **Day 6-7: ReAct Implementation**
  ```python
  def react_agent(question: str, max_iterations=5):
      for i in range(max_iterations):
          # Thought
          thought = llm.generate(f"Think about: {question}")
          
          # Act (choose tool)
          action = llm.generate_with_tools(thought)
          
          # Observe
          observation = execute_tool(action)
          
          # Decide: done or continue?
          if is_answer_sufficient(observation):
              return observation
      
      return "Could not answer after max iterations"
  ```

**Weekend:** Compare agent vs fixed pipeline

### Week 15: Production Agent System (BUILD)

**Day 1-3: Multi-Tool Agent**
```python
from typing import List, Dict, Any
from pydantic import BaseModel, Field

# Define tool schemas
class SearchTool(BaseModel):
    query: str = Field(description="Search query")

class CalculatorTool(BaseModel):
    expression: str = Field(description="Math expression")

class AgenticRAG:
    def __init__(self):
        self.tools = {
            "search": self.search_tool,
            "calculate": self.calculator_tool,
            "query_sql": self.sql_tool
        }
        self.max_iterations = 10
        self.tool_call_log = []
    
    def run(self, question: str):
        from vertexai.generative_models import (
            GenerativeModel,
            Tool,
            FunctionDeclaration
        )
        
        # Define tools for Gemini
        tools = [
            Tool(function_declarations=[
                FunctionDeclaration(
                    name="search",
                    description="Search knowledge base",
                    parameters={
                        "type": "object",
                        "properties": {
                            "query": {"type": "string"}
                        }
                    }
                ),
                # ... other tools
            ])
        ]
        
        model = GenerativeModel("gemini-1.5-pro", tools=tools)
        chat = model.start_chat()
        
        response = chat.send_message(question)
        
        for i in range(self.max_iterations):
            # Check if model wants to use a tool
            if not response.candidates[0].content.parts:
                break
            
            function_call = response.candidates[0].content.parts[0].function_call
            
            if function_call:
                # Execute tool
                tool_name = function_call.name
                tool_args = dict(function_call.args)
                
                result = self.tools[tool_name](**tool_args)
                
                # Log
                self.tool_call_log.append({
                    "iteration": i,
                    "tool": tool_name,
                    "args": tool_args,
                    "result": result
                })
                
                # Send result back
                response = chat.send_message(
                    Part.from_function_response(
                        name=tool_name,
                        response={"result": result}
                    )
                )
            else:
                # Model provided final answer
                return response.text
        
        return "Max iterations reached"
```

**Day 4-5: Safety & Guardrails**
- Rate limiting per tool
- Tool budget (max calls per session)
- Input validation
- Prompt injection defense
- Tool access control matrix

**Day 6-7: Deploy & Test**
- FastAPI wrapper
- Observability (tool call tracing)
- Cost tracking
- Demo with complex queries

**Deliverable:** Production agent system

---

## Module 6: Graph-RAG (Week 16-17)

### Week 16: Knowledge Graphs (LEARN + PRACTICE)

**LEARN Phase (3 days):**
- **Day 1: When to Use Knowledge Graphs**
  - Structured vs unstructured data
  - Entity-relationship modeling
  - Graph vs vector search trade-offs

- **Day 2: Neo4j Basics**
  - Nodes, relationships, properties
  - CYPHER query language
  - Deploy Neo4j on GCP Compute Engine

- **Day 3: Entity Extraction**
  - NER (Named Entity Recognition)
  - Entity linking / canonicalization
  - Relationship extraction

**PRACTICE Phase (4 days):**
- **Day 4-5: Build Knowledge Graph**
  ```python
  from neo4j import GraphDatabase
  import spacy
  
  # Load NER model
  nlp = spacy.load("en_core_web_lg")
  
  class KnowledgeGraphBuilder:
      def __init__(self, uri, user, password):
          self.driver = GraphDatabase.driver(uri, auth=(user, password))
      
      def extract_entities(self, text):
          doc = nlp(text)
          entities = [(ent.text, ent.label_) for ent in doc.ents]
          return entities
      
      def extract_relationships(self, text):
          # Use LLM to extract triples
          prompt = f"""Extract entity relationships from this text:
          
          Text: {text}
          
          Return as JSON: [{{"entity1": "X", "relation": "works_for", "entity2": "Y"}}]"""
          
          response = llm.generate(prompt)
          return json.loads(response)
      
      def add_to_graph(self, entities, relationships):
          with self.driver.session() as session:
              # Add entities
              for entity, entity_type in entities:
                  session.run("""
                      MERGE (e:Entity {name: $name, type: $type})
                  """, name=entity, type=entity_type)
              
              # Add relationships
              for rel in relationships:
                  session.run("""
                      MATCH (a:Entity {name: $e1})
                      MATCH (b:Entity {name: $e2})
                      MERGE (a)-[r:RELATION {type: $rel_type}]->(b)
                  """, e1=rel["entity1"], e2=rel["entity2"], rel_type=rel["relation"])
  ```

- **Day 6-7: Query Patterns**
  ```python
  def subgraph_expansion(entity: str, hops: int = 2):
      """Get n-hop neighborhood"""
      query = f"""
      MATCH (start:Entity {{name: $entity}})
      CALL apoc.path.subgraphAll(start, {{
          relationshipFilter: null,
          minLevel: 1,
          maxLevel: {hops}
      }})
      YIELD nodes, relationships
      RETURN nodes, relationships
      """
      
      with driver.session() as session:
          result = session.run(query, entity=entity)
          return result.single()
  
  def find_path(entity1: str, entity2: str):
      """Shortest path between entities"""
      query = """
      MATCH path = shortestPath((a:Entity {name: $e1})-[*]-(b:Entity {name: $e2}))
      RETURN path
      """
      
      with driver.session() as session:
          result = session.run(query, e1=entity1, e2=entity2)
          return result.single()
  ```

**Weekend:** Build small domain graph (20+ entities)

### Week 17: Graph-RAG Integration (BUILD)

**Day 1-3: Hybrid Retrieval (Graph + Vector)**
```python
class GraphRAG:
    def __init__(self):
        self.vector_search = VectorSearchClient()
        self.graph_db = Neo4jClient()
        self.entity_recognizer = EntityRecognizer()
    
    def route_query(self, query: str):
        """Decide: graph query or vector search?"""
        # Extract entities from query
        entities = self.entity_recognizer.extract(query)
        
        # If 2+ entities mentioned, likely relational query
        if len(entities) >= 2:
            return "graph"
        
        # Check for relationship keywords
        rel_keywords = ["related to", "connected to", "works with", "causes"]
        if any(kw in query.lower() for kw in rel_keywords):
            return "graph"
        
        return "vector"
    
    def graph_query(self, query: str):
        """Use graph traversal"""
        entities = self.entity_recognizer.extract(query)
        
        if len(entities) == 1:
            # Expand neighborhood
            subgraph = self.graph_db.subgraph_expansion(entities[0])
            return self.convert_graph_to_text(subgraph)
        else:
            # Find relationships between entities
            path = self.graph_db.find_path(entities[0], entities[1])
            return self.convert_path_to_text(path)
    
    def hybrid_query(self, query: str):
        """Combine both approaches"""
        # Get graph results
        graph_results = self.graph_query(query)
        
        # Get vector results
        vector_results = self.vector_search.search(query, k=5)
        
        # Combine
        combined_context = graph_results + "\n\n" + "\n".join(vector_results)
        return combined_context
    
    def convert_graph_to_text(self, subgraph):
        """Convert graph structure to natural language"""
        # Extract nodes and relationships
        facts = []
        
        for rel in subgraph.relationships:
            start = rel.start_node["name"]
            rel_type = rel.type
            end = rel.end_node["name"]
            
            facts.append(f"{start} {rel_type} {end}")
        
        return "\n".join(facts)
```

**Day 4-5: Entity Linking in Queries**
- Match query entities to canonical graph entities
- Handle entity variations (nicknames, abbreviations)
- Disambiguate entities

**Day 6-7: End-to-End Testing**
- Build test suite for graph queries
- Compare graph-RAG vs vector-only
- Measure accuracy improvement
- Document when to use graph

**Deliverable:** Graph-RAG system with decision logic

---

## Module 7: Memory & Personalization (Week 18)

### Week 18: Stateful RAG (LEARN + PRACTICE + BUILD)

**LEARN Phase (2 days):**
- Memory types: episodic, semantic, task
- Personalization vs correctness trade-offs
- Privacy considerations

**PRACTICE Phase (3 days):**
```python
# Memory architecture
class MemoryManager:
    def __init__(self):
        # Episodic: user interaction history
        self.episodic_db = CloudSQL()
        
        # Semantic: user facts/preferences  
        self.semantic_store = VectorSearch(namespace="user_prefs")
        
        # Task: current session
        self.task_memory = Redis()
    
    def store_episodic(self, user_id: str, interaction: Dict):
        """Store interaction in history"""
        self.episodic_db.execute("""
            INSERT INTO interactions (user_id, query, response, timestamp)
            VALUES (%s, %s, %s, %s)
        """, (user_id, interaction["query"], interaction["response"], datetime.now()))
    
    def store_semantic(self, user_id: str, fact: str):
        """Store user fact/preference"""
        embedding = embed(fact)
        self.semantic_store.upsert(
            id=f"{user_id}_{uuid.uuid4()}",
            values=embedding,
            metadata={"user_id": user_id, "fact": fact, "type": "preference"}
        )
    
    def recall(self, user_id: str, context: str):
        """Retrieve relevant memories"""
        # Get recent interactions
        recent = self.episodic_db.execute("""
            SELECT query, response FROM interactions
            WHERE user_id = %s
            ORDER BY timestamp DESC
            LIMIT 5
        """, (user_id,))
        
        # Get relevant preferences
        prefs = self.semantic_store.query(
            vector=embed(context),
            filter={"user_id": user_id},
            top_k=3
        )
        
        return {
            "recent_interactions": recent,
            "preferences": prefs
        }
```

**BUILD Phase (2 days):**
- Integrate memory with RAG pipeline
- PII redaction (Cloud DLP)
- Multi-tenant isolation
- Memory reset capability

**Deliverable:** Personalized RAG with memory

---

## Module 8: Evaluation & Self-Optimization (Week 19-20)

### Week 19: Comprehensive Evaluation (LEARN + PRACTICE)

**LEARN Phase (2 days):**
- Retrieval metrics deep dive
- Answer quality metrics (RAGAS)
- Synthetic data generation
- A/B testing methodology

**PRACTICE Phase (5 days):**
```python
# Full evaluation suite
from ragas import evaluate
from ragas.metrics import (
    faithfulness,
    answer_relevancy,
    context_precision,
    context_recall
)

class RAGEvaluationSuite:
    def __init__(self):
        self.golden_data = self.load_golden_dataset()
        self.rag_system = ProductionRAG()
    
    def evaluate_all(self):
        results = {
            "retrieval": self.evaluate_retrieval(),
            "answer_quality": self.evaluate_answers(),
            "latency": self.evaluate_latency(),
            "cost": self.evaluate_cost()
        }
        return results
    
    def hyperparameter_sweep(self):
        """Find optimal hyperparameters"""
        param_grid = {
            "chunk_size": [300, 500, 1000],
            "top_k": [3, 5, 10],
            "alpha": [0.5, 0.7, 0.9],  # fusion weight
        }
        
        best_score = 0
        best_params = None
        
        for chunk_size in param_grid["chunk_size"]:
            for top_k in param_grid["top_k"]:
                for alpha in param_grid["alpha"]:
                    # Reconfigure RAG system
                    self.rag_system.configure(
                        chunk_size=chunk_size,
                        top_k=top_k,
                        fusion_alpha=alpha
                    )
                    
                    # Evaluate
                    score = self.evaluate_answers()["average_score"]
                    
                    if score > best_score:
                        best_score = score
                        best_params = {
                            "chunk_size": chunk_size,
                            "top_k": top_k,
                            "alpha": alpha
                        }
        
        return best_params, best_score
```

**Weekend:** Run full evaluation suite

### Week 20: Production Excellence & Capstone (BUILD)

**Day 1-2: Continuous Improvement Pipeline**
```python
# Feedback ingestion
class FeedbackLoop:
    def __init__(self):
        self.feedback_db = BigQuery()
    
    def collect_feedback(self, query, answer, thumbs_up: bool, comment: str = None):
        """Store user feedback"""
        self.feedback_db.insert({
            "query": query,
            "answer": answer,
            "rating": thumbs_up,
            "comment": comment,
            "timestamp": datetime.now()
        })
    
    def analyze_feedback(self):
        """Identify improvement areas"""
        query = """
        SELECT query, AVG(CAST(rating AS INT)) as avg_rating, COUNT(*) as count
        FROM feedback
        GROUP BY query
        HAVING count >= 5
        ORDER BY avg_rating ASC
        LIMIT 20
        """
        
        # Find queries with consistently poor feedback
        poor_performers = self.feedback_db.query(query)
        return poor_performers
    
    def retrain_pipeline(self):
        """Weekly improvement cycle"""
        # 1. Analyze feedback
        issues = self.analyze_feedback()
        
        # 2. Generate synthetic examples
        # 3. Re-evaluate
        # 4. Tune hyperparameters
        # 5. Deploy if improved
```

**Day 3-4: Security & Red Teaming**
- Prompt injection tests
- Data exfiltration attempts
- Rate limiting validation
- Input sanitization testing

**Day 5-7: Final Documentation**
- Complete architecture diagram
- Deployment guide
- Operations runbook
- Cost optimization guide
- Security checklist
- Demo video

**CAPSTONE PROJECT:**
Build end-to-end enterprise RAG system with:
- Multi-source retrieval (vector + BM25 + SQL + graph)
- Agentic tool use
- Multi-hop reasoning
- Memory & personalization
- Comprehensive evaluation
- Production deployment
- Full documentation

**Deliverable:** Complete production RAG system + portfolio

---

## Course Completion

**Final Assessment:**
1. System performance metrics meet targets
2. Code quality review
3. 45-minute architecture presentation
4. Q&A with "customer"
5. Documentation completeness

**Certification:** RAG Engineering on GCP

**Next Steps:**
- Deploy to production
- Contribute to open source
- Share learnings (blog, talks)
- Explore advanced topics:
  - Multimodal RAG
  - Fine-tuning embeddings
  - RAG for code
  - Domain-specific optimization

---

## Complete Library Requirements

### Installation by Module

**Module 0-1 (Weeks 1-4):**
```bash
pip install --break-system-packages \
    google-cloud-aiplatform \
    google-cloud-storage \
    google-cloud-logging \
    langchain \
    langchain-google-vertexai \
    chromadb \
    fastapi \
    uvicorn[standard] \
    pypdf \
    python-docx \
    pydantic \
    python-dotenv
```

**Module 2 (Weeks 5-7):**
```bash
pip install --break-system-packages \
    redis \
    google-cloud-memorystore \
    unstructured \
    markdown
```

**Module 3 (Weeks 8-10):**
```bash
pip install --break-system-packages \
    elasticsearch \
    rank-bm25 \
    sentence-transformers \
    ragas \
    cohere  # optional, for Cohere Rerank API
```

**Module 4 (Weeks 11-13):**
```bash
pip install --break-system-packages \
    langgraph \
    networkx
```

**Module 5 (Weeks 14-15):**
```bash
# No new dependencies
```

**Module 6 (Weeks 16-17):**
```bash
pip install --break-system-packages \
    neo4j \
    spacy \
    networkx

# Download spaCy model
python -m spacy download en_core_web_lg
```

**Module 7 (Week 18):**
```bash
pip install --break-system-packages \
    google-cloud-sql \
    psycopg2-binary \
    google-cloud-dlp
```

**Module 8 (Weeks 19-20):**
```bash
pip install --break-system-packages \
    deepeval \
    pytest \
    locust  # for load testing
```

---

## Week-by-Week Schedule Summary

| Week | Module | Focus | Time Investment | Deliverable |
|------|--------|-------|----------------|-------------|
| 1 | 0 | RAG Fundamentals + GCP Basics | 12 hrs | Environment + theory doc |
| 2 | 0 | GCP APIs (Vertex AI, Storage) | 12 hrs | Working notebooks |
| 3 | 1 | Core RAG Components | 15 hrs | Chunking + embedding tests |
| 4 | 1 | Build Naive RAG | 15 hrs | Deployed API |
| 5 | 2 | Metadata + Advanced Chunking | 14 hrs | Enhanced pipeline |
| 6 | 2 | Caching + Observability | 14 hrs | Monitored system |
| 7 | 2 | Production RAG Build | 15 hrs | Production system v1 |
| 8 | 3 | Dense vs Sparse + BM25 | 14 hrs | Evaluation framework |
| 9 | 3 | Hybrid Search + Reranking | 15 hrs | Reranking implementation |
| 10 | 3 | Production Hybrid RAG | 15 hrs | Production system v2 |
| 11 | 4 | Multi-hop Theory + LangGraph | 14 hrs | LangGraph basics |
| 12 | 4 | Advanced Multi-hop | 14 hrs | Citation system |
| 13 | 4 | Production Multi-hop | 15 hrs | Production system v3 |
| 14 | 5 | Agent Fundamentals | 13 hrs | Tool implementations |
| 15 | 5 | Production Agent | 14 hrs | Agentic RAG system |
| 16 | 6 | Knowledge Graphs | 14 hrs | Graph construction |
| 17 | 6 | Graph-RAG Integration | 15 hrs | Graph-RAG system |
| 18 | 7 | Memory & Personalization | 14 hrs | Stateful RAG |
| 19 | 8 | Comprehensive Evaluation | 15 hrs | Eval suite + tuning |
| 20 | 8 | Production Excellence | 15 hrs | Final capstone |

**Total:** 285 hours over 20 weeks = ~14.25 hrs/week average

---

## Daily Learning Pattern

**Recommended Daily Schedule** (for 14 hrs/week commitment):

### Weekday Pattern (Mon-Fri, 2 hours/day)
- **Hour 1:** Learning phase
  - Read documentation/papers (30 min)
  - Watch tutorials if available (30 min)
- **Hour 2:** Practice phase
  - Follow hands-on labs (60 min)

### Weekend Pattern (Sat-Sun, 2 hours/day)
- **Saturday:** Build phase
  - Integration work (2 hours)
- **Sunday:** Review & documentation
  - Code review (1 hour)
  - Documentation (1 hour)

### Flexibility Options:
- **Intensive weeks:** 20-25 hrs (compress 2 weeks into 1)
- **Light weeks:** 8-10 hrs (extend learning phase)
- **Catch-up buffer:** Built into 20-week timeline

---

## Progress Tracking

### Weekly Checklist Template

**Week X: [Module Name]**

- [ ] Monday: LEARN - Read documentation
- [ ] Tuesday: LEARN - Complete theory exercises
- [ ] Wednesday: PRACTICE - Hands-on lab 1
- [ ] Thursday: PRACTICE - Hands-on lab 2
- [ ] Friday: PRACTICE - Complete exercises
- [ ] Saturday: BUILD - Integration work
- [ ] Sunday: BUILD - Documentation + review

**Self-Assessment:**
- Concepts understood: [1-5]
- Hands-on comfort: [1-5]
- Ready for next module: [Yes/No]
- Blockers: [List any issues]

---

## Success Metrics by Module

### Module 1 (Basic RAG)
- ✅ Can explain RAG architecture
- ✅ Built working Q&A API
- ✅ Latency < 5s
- ✅ Can debug common issues

### Module 2 (Production RAG)
- ✅ Implemented caching (cache hit rate > 30%)
- ✅ Added observability (dashboard working)
- ✅ Event-driven ingestion working
- ✅ Latency < 2s (p95)

### Module 3 (Hybrid RAG)
- ✅ Recall@5 > 80%
- ✅ Hybrid fusion improves over dense-only
- ✅ Reranking improves precision
- ✅ Can explain when to use each method

### Module 4 (Multi-hop RAG)
- ✅ Handles 2-3 hop queries correctly
- ✅ Citation tracking works
- ✅ Contradiction detection functional
- ✅ Can explain query decomposition

### Module 5 (Agentic RAG)
- ✅ Agent uses 3+ tools correctly
- ✅ Safety guardrails prevent abuse
- ✅ Tool usage logged and traceable
- ✅ Handles 80% of test queries

### Module 6 (Graph-RAG)
- ✅ Built knowledge graph (50+ entities)
- ✅ Graph queries work correctly
- ✅ Hybrid graph+vector working
- ✅ Knows when to use graph vs vector

### Module 7 (Memory)
- ✅ Multi-tenant isolation works
- ✅ PII redacted correctly
- ✅ Memory improves user experience
- ✅ Memory doesn't corrupt facts

### Module 8 (Evaluation)
- ✅ Comprehensive eval suite built
- ✅ Hyperparameter tuning improves metrics
- ✅ Feedback loop implemented
- ✅ Production deployment complete

---

## Troubleshooting Guide

### Common Issues & Solutions

**"GCP quota exceeded"**
- Solution: Request quota increase in GCP Console
- Prevention: Set up billing alerts

**"Vertex AI Vector Search is slow"**
- Check: Index type (tree-AH vs brute force)
- Solution: Optimize number of neighbors

**"LangGraph not executing"**
- Check: State typing is correct
- Solution: Add debug logging to each node

**"Memory usage too high"**
- Check: Batch size, number of documents in context
- Solution: Implement pagination, reduce chunk size

**"Evaluation metrics seem wrong"**
- Check: Golden dataset quality
- Solution: Manual review of 20 examples

**"Cost is higher than expected"**
- Check: LLM model (use Flash instead of Pro)
- Solution: Implement aggressive caching

---

## Cost Management Strategy

### Monthly Budget by Phase

**Months 1-2 (Modules 0-2):** $100-150
- Light usage, learning phase
- Use smallest instances

**Months 3-4 (Modules 3-5):** $150-200
- More intensive usage
- Multiple services running

**Month 5 (Modules 6-8):** $200-250
- Full production stack
- Graph database running
- Comprehensive testing

### Cost Optimization Checklist
- [ ] Use `gemini-1.5-flash` for development
- [ ] Delete resources when not actively using
- [ ] Use `us-central1` region (lowest cost)
- [ ] Implement aggressive caching
- [ ] Set up billing alerts
- [ ] Use committed use discounts if possible
- [ ] Shutdown Vertex AI Workbench when not in use
- [ ] Use Cloud Storage lifecycle policies

---

## Support Resources

### When You're Stuck

**Technical Issues:**
1. Check GCP documentation first
2. Search Stack Overflow (google-cloud-platform tag)
3. LangChain Discord server
4. Post in r/GoogleCloud

**Learning Resources:**
- Google Cloud Skills Boost (free labs)
- Vertex AI documentation
- LangChain documentation
- DeepLearning.AI courses

**Community:**
- Find study buddy on RAG Discord servers
- Weekly reflection with AI mentor (Claude!)
- Monthly code review sessions

---

## Customization Options

### Faster Track (12 weeks, 20-25 hrs/week)
- Combine weeks: 1+2, 5+6, 8+9, 11+12, 16+17
- Skip: Modules 6-7 (Graph-RAG, Memory)
- Focus: Core RAG (Modules 0-5, 8)

### Deeper Track (28 weeks, 10-12 hrs/week)
- Add 1 week buffer between each module
- Add advanced topics:
  - Multimodal RAG (1 week)
  - Fine-tuning embeddings (2 weeks)
  - RAG for code (1 week)

### Team Learning Track
- Form 3-4 person cohort
- Weekly peer code reviews
- Shared project deployment
- Rotating presenter

### Enterprise Focus Track
- Extra emphasis on governance (1 week)
- Compliance deep-dive (1 week)
- Multi-tenancy patterns (1 week)
- Cost optimization (1 week)

---

## Certificate of Completion

**Upon successful completion, you will have:**

1. **Portfolio Projects:**
   - 8 progressively complex RAG systems
   - GitHub repository with clean code
   - Demo videos of each system

2. **Documentation:**
   - Architecture diagrams
   - API documentation
   - Deployment guides
   - Lessons learned document

3. **Metrics:**
   - Performance benchmarks
   - Cost analysis
   - Evaluation results

4. **Skills Demonstrated:**
   - RAG architecture design
   - GCP service integration
   - Production deployment
   - Evaluation & optimization
   - Security & governance

---

## Ready to Start?

### Pre-Course Checklist

**Week 0 (Before Week 1):**
- [ ] Create GCP account
- [ ] Enable billing with $50 alert
- [ ] Request Vertex AI quota increase
- [ ] Install gcloud CLI
- [ ] Set up development environment (VSCode/PyCharm)
- [ ] Join community channels
- [ ] Schedule dedicated study time
- [ ] Review Python async if rusty
- [ ] Read "What is RAG?" introductory article
- [ ] Set up project tracking (Notion/Trello)

**Your First Week Starts:**
- Day 1: RAG theory
- Day 2: Failure modes analysis
- Day 3-4: GCP setup
- Day 5-7: Vertex AI APIs

**Remember:** This is a marathon, not a sprint. Consistency beats intensity. 2 hours/day, 5 days/week will get you across the finish line with deep understanding.

**Good luck on your RAG mastery journey! 🚀**

---

## 📚 Appendix: Complete Learning Resources by Module

### Module 2: Production RAG (Weeks 5-7)

#### Redis & Caching
- **Course:** [Redis University - RU101](https://university.redis.com/courses/ru101/) (Free)
- **Documentation:** [Redis Python Client](https://redis.io/docs/clients/python/)
- **Guide:** [GCP Memorystore for Redis](https://cloud.google.com/memorystore/docs/redis)
- **Article:** [Caching Strategies Explained](https://aws.amazon.com/caching/best-practices/)

#### Cloud Functions
- **Documentation:** [Cloud Functions (Gen 2)](https://cloud.google.com/functions/docs/2nd-gen/overview)
- **Tutorial:** [Event-Driven Functions](https://cloud.google.com/functions/docs/calling/storage)
- **Video:** [Cloud Functions Deep Dive](https://www.youtube.com/watch?v=1r3vMYywNLk) (30 min)
- **Codelab:** [Build Event-Driven Apps](https://codelabs.developers.google.com/codelabs/cloud-functions-gen2)

#### Observability
- **Course:** [Observability in Google Cloud - Coursera](https://www.coursera.org/learn/observability-google-cloud)
- **Documentation:** [Cloud Logging](https://cloud.google.com/logging/docs) | [Cloud Monitoring](https://cloud.google.com/monitoring/docs)
- **Guide:** [Structured Logging Best Practices](https://cloud.google.com/logging/docs/structured-logging)
- **Tool:** [OpenTelemetry](https://opentelemetry.io/docs/languages/python/) - Industry standard

#### Vertex AI Vector Search
- **Documentation:** [Vector Search Overview](https://cloud.google.com/vertex-ai/docs/vector-search/overview)
- **Tutorial:** [Create Vector Search Index](https://cloud.google.com/vertex-ai/docs/vector-search/create-manage-index)
- **Codelab:** [Build RAG with Vector Search](https://codelabs.developers.google.com/codelabs/vertex-ai-vector-search)
- **Video:** [Vector Search Explained](https://www.youtube.com/watch?v=vV1eVo7LfU8) (20 min)

---

### Module 3: Hybrid Retrieval (Weeks 8-10)

#### BM25 & Sparse Retrieval
- **Paper:** [BM25 Algorithm Explained](https://www.staff.city.ac.uk/~sbrp622/papers/foundations_bm25_review.pdf)
- **Tutorial:** [Implementing BM25 from Scratch](https://www.elastic.co/blog/practical-bm25-part-1-how-shards-affect-relevance-scoring)
- **Library:** [rank-bm25 GitHub](https://github.com/dorianbrown/rank_bm25)
- **Comparison:** [Dense vs Sparse Retrieval Study](https://arxiv.org/abs/2104.08663)

#### Elasticsearch
- **Course:** [Elasticsearch Fundamentals - Elastic](https://www.elastic.co/training/free#quick-start) (Free)
- **Documentation:** [Elasticsearch Python Client](https://elasticsearch-py.readthedocs.io/)
- **Tutorial:** [Full-Text Search with ES](https://www.elastic.co/guide/en/elasticsearch/reference/current/full-text-queries.html)
- **Video:** [Elasticsearch Crash Course](https://www.youtube.com/watch?v=gS_nHTWZEJ8) (1 hour)

#### Reranking
- **Paper:** [Cross-Encoders for Reranking](https://arxiv.org/abs/1908.10084)
- **Documentation:** [Cohere Rerank API](https://docs.cohere.com/docs/reranking)
- **Tutorial:** [Sentence-Transformers Reranking](https://www.sbert.net/examples/applications/cross-encoder/README.html)
- **Blog:** [Why Reranking Matters](https://txt.cohere.com/rerank/)
- **Benchmark:** [Reranker Performance Comparison](https://huggingface.co/spaces/mteb/leaderboard)

#### Retrieval Evaluation
- **Paper:** [Information Retrieval Metrics](https://arxiv.org/abs/2104.08663)
- **Documentation:** [RAGAS Metrics](https://docs.ragas.io/en/latest/concepts/metrics/)
- **Tutorial:** [Evaluating RAG Systems](https://www.anyscale.com/blog/a-comprehensive-guide-for-building-rag-based-llm-applications)
- **Tool:** [TruLens Eval](https://www.trulens.org/) - RAG evaluation framework

---

### Module 4: Multi-Hop RAG (Weeks 11-13)

#### LangGraph Fundamentals
- **Documentation:** [LangGraph Official Docs](https://langchain-ai.github.io/langgraph/)
- **Course:** [LangGraph Course - DeepLearning.AI](https://www.deeplearning.ai/short-courses/ai-agents-in-langgraph/) (Free)
- **Tutorial:** [LangGraph Quickstart](https://langchain-ai.github.io/langgraph/tutorials/introduction/)
- **Video:** [LangGraph Explained](https://www.youtube.com/watch?v=9BPCV5TYPmg) (45 min)
- **GitHub:** [LangGraph Examples](https://github.com/langchain-ai/langgraph/tree/main/examples)
- **Blog:** [State Machines for LLM Workflows](https://blog.langchain.dev/langgraph/)

#### Multi-Hop Reasoning
- **Paper:** [Self-Ask Paper](https://arxiv.org/abs/2210.03350) - Query decomposition
- **Paper:** [ReAct: Reasoning and Acting](https://arxiv.org/abs/2210.03629)
- **Tutorial:** [Building Multi-Hop QA Systems](https://github.com/microsoft/semantic-kernel/blob/main/python/samples/concepts/agents/complex_chat_agent.py)
- **Blog:** [Iterative Retrieval Patterns](https://blog.llamaindex.ai/augmenting-llms-with-iterative-retrieval-8c8b01b5fbfa)

#### Contradiction Handling
- **Paper:** [Natural Language Inference Models](https://arxiv.org/abs/1908.10084)
- **Model:** [NLI Models on Hugging Face](https://huggingface.co/models?pipeline_tag=text-classification&search=nli)
- **Tutorial:** [Detecting Contradictions in Text](https://huggingface.co/cross-encoder/nli-deberta-v3-base)

---

### Module 5: Agentic RAG (Weeks 14-15)

#### Agent Foundations
- **Paper:** [ReAct: Synergizing Reasoning and Acting](https://arxiv.org/abs/2210.03629) - Must read
- **Paper:** [Toolformer](https://arxiv.org/abs/2302.04761) - Tool use in LLMs
- **Course:** [AI Agents in LangGraph - DeepLearning.AI](https://www.deeplearning.ai/short-courses/ai-agents-in-langgraph/)
- **Blog:** [Agent Architectures Explained](https://blog.langchain.dev/what-is-an-agent/)
- **Video:** [Building AI Agents](https://www.youtube.com/watch?v=F8NKVhkZZWI) (1 hour)

#### Function Calling / Tool Use
- **Documentation:** [Vertex AI Function Calling](https://cloud.google.com/vertex-ai/docs/generative-ai/multimodal/function-calling)
- **Tutorial:** [Gemini Function Calling Guide](https://github.com/GoogleCloudPlatform/generative-ai/blob/main/gemini/function-calling/intro_function_calling.ipynb)
- **Guide:** [OpenAI Function Calling](https://platform.openai.com/docs/guides/function-calling) - Similar concepts
- **Blog:** [Tool Use Patterns](https://www.anthropic.com/news/tool-use-ga)

#### Agent Safety
- **Paper:** [Red Teaming Language Models](https://arxiv.org/abs/2202.03286)
- **Guide:** [Prompt Injection Defense](https://learnprompting.org/docs/prompt_hacking/defensive_measures/overview)
- **Blog:** [Building Safe AI Agents](https://www.anthropic.com/news/building-effective-agents)
- **Resource:** [OWASP LLM Security](https://owasp.org/www-project-top-10-for-large-language-model-applications/)

---

### Module 6: Graph-RAG (Weeks 16-17)

#### Knowledge Graphs Fundamentals
- **Course:** [Neo4j GraphAcademy](https://graphacademy.neo4j.com/) - Free courses
- **Book:** [Graph Databases (O'Reilly)](https://neo4j.com/graph-databases-book/) - Free download
- **Video:** [Knowledge Graphs Explained](https://www.youtube.com/watch?v=iqHkl_aKVGk) (30 min)
- **Tutorial:** [Introduction to CYPHER](https://neo4j.com/docs/getting-started/cypher-intro/)

#### Neo4j on GCP
- **Guide:** [Deploy Neo4j on GCP](https://neo4j.com/docs/operations-manual/current/cloud-deployments/neo4j-gcp/)
- **Documentation:** [Neo4j Python Driver](https://neo4j.com/docs/python-manual/current/)
- **Tutorial:** [Neo4j with Python](https://neo4j.com/developer/python/)

#### Entity Extraction & NER
- **Documentation:** [spaCy NER](https://spacy.io/usage/linguistic-features#named-entities)
- **Course:** [NER with spaCy - DataCamp](https://www.datacamp.com/tutorial/named-entity-recognition-ner-nlp)
- **API:** [Vertex AI Entity Extraction](https://cloud.google.com/natural-language/docs/analyzing-entities)
- **Tutorial:** [Custom NER Training](https://spacy.io/usage/training#ner)

#### Graph-RAG
- **Paper:** [From Local to Global - Graph RAG](https://arxiv.org/abs/2404.16130) - Microsoft Research
- **Blog:** [Implementing Graph RAG](https://blog.llamaindex.ai/building-a-knowledge-graph-with-llamaindex-c96b9d38be5d)
- **Tutorial:** [LlamaIndex Knowledge Graph](https://docs.llamaindex.ai/en/stable/examples/index_structs/knowledge_graph/)
- **Video:** [Graph RAG Walkthrough](https://www.youtube.com/watch?v=r6fAhGjlKyE) (40 min)

---

### Module 7: Memory & Personalization (Week 18)

#### Memory Systems
- **Paper:** [Augmenting Language Models with Long-Term Memory](https://arxiv.org/abs/2205.05638)
- **Blog:** [Memory in AI Agents](https://blog.langchain.dev/memory-in-agents/)
- **Documentation:** [LangChain Memory](https://python.langchain.com/docs/modules/memory/)
- **Pattern:** [Conversation Buffer Memory](https://python.langchain.com/docs/modules/memory/types/buffer)

#### Cloud SQL & Postgres
- **Documentation:** [Cloud SQL for PostgreSQL](https://cloud.google.com/sql/docs/postgres)
- **Tutorial:** [Python + Cloud SQL](https://cloud.google.com/sql/docs/postgres/connect-instance-private-ip)
- **Guide:** [Connection Pooling](https://cloud.google.com/sql/docs/postgres/manage-connections)

#### PII & Privacy
- **Documentation:** [Cloud DLP API](https://cloud.google.com/dlp/docs)
- **Tutorial:** [De-identifying Sensitive Data](https://cloud.google.com/dlp/docs/deidentify-sensitive-data)
- **Guide:** [Data Redaction Patterns](https://cloud.google.com/sensitive-data-protection/docs/transformations-reference)
- **Compliance:** [GDPR & AI Systems](https://ico.org.uk/for-organisations/uk-gdpr-guidance-and-resources/)

---

### Module 8: Evaluation & Optimization (Weeks 19-20)

#### RAG Evaluation
- **Paper:** [RAGAS: Automated Evaluation](https://arxiv.org/abs/2309.15217)
- **Documentation:** [RAGAS Framework](https://docs.ragas.io/)
- **Blog:** [Evaluating RAG Systems](https://www.anyscale.com/blog/a-comprehensive-guide-for-building-rag-based-llm-applications-part-2)
- **Tool:** [DeepEval](https://docs.confident-ai.com/) - Evaluation framework
- **Tutorial:** [RAG Metrics Explained](https://towardsdatascience.com/evaluating-rag-systems-with-ragas-4e6a2e5b5a2e)

#### Hyperparameter Tuning
- **Guide:** [Vertex AI Experiments](https://cloud.google.com/vertex-ai/docs/experiments/intro-vertex-ai-experiments)
- **Tutorial:** [A/B Testing RAG Systems](https://www.anyscale.com/blog/a-comprehensive-guide-for-building-rag-based-llm-applications-part-3)
- **Tool:** [Optuna for HPO](https://optuna.org/) - Hyperparameter optimization

#### Feedback Loops
- **Paper:** [Learning from Human Feedback](https://arxiv.org/abs/2203.02155)
- **Blog:** [Building Feedback Systems](https://hamel.dev/blog/posts/evals/)
- **Pattern:** [RLHF for RAG](https://huggingface.co/blog/rlhf)

#### Production Best Practices
- **Guide:** [MLOps for LLM Applications](https://cloud.google.com/architecture/mlops-continuous-delivery-and-automation-pipelines-in-machine-learning)
- **Blog:** [LLMOps Best Practices](https://www.databricks.com/blog/llmops-guide-building-deploying-llm-applications)
- **Security:** [OWASP Top 10 for LLMs](https://owasp.org/www-project-top-10-for-large-language-model-applications/)
- **Monitoring:** [Observability for LLMs](https://docs.confident-ai.com/docs/getting-started)

---

## 🎓 Recommended Learning Paths by Background

### For Backend Engineers
**Strengths:** APIs, databases, deployment  
**Focus on:** LLM fundamentals, embedding concepts, evaluation metrics  
**Skip lightly:** FastAPI, Docker, Cloud deployment

### For Data Scientists
**Strengths:** ML concepts, evaluation, experimentation  
**Focus on:** Production engineering, API design, deployment patterns  
**Skip lightly:** Embeddings theory, model evaluation

### For ML Engineers
**Strengths:** Model training, evaluation, optimization  
**Focus on:** RAG-specific patterns, orchestration frameworks  
**Skip lightly:** General ML concepts, evaluation basics

### For Full-Stack Engineers
**Strengths:** End-to-end development, UX  
**Focus on:** RAG fundamentals, LLM behavior, vector databases  
**Skip lightly:** API design, frontend integration

---

## 📖 Essential Books

1. **"Designing Data-Intensive Applications" - Martin Kleppmann**
   - Relevant chapters: 3 (Storage), 11 (Stream Processing)
   
2. **"Building LLM Apps" - Valentina Alto**
   - Focus: Chapters on RAG and production deployment

3. **"Generative AI on Google Cloud" - O'Reilly**
   - GCP-specific patterns and best practices

---

## 🎥 Video Playlists

### RAG Fundamentals
- [RAG from Scratch - LangChain](https://www.youtube.com/playlist?list=PLfaIDFEXuae2LXbO1_PKyVJiQ23ZztA0x) (15 videos)

### GCP for AI/ML
- [Vertex AI Playlist - Google Cloud](https://www.youtube.com/playlist?list=PLIivdWyY5sqK5zSbR-DW-5A_YhRzL-fXN)

### Production RAG
- [Building Production RAG - Weaviate](https://www.youtube.com/playlist?list=PLTL3lDamgFVvKgM-kDlqgJY-Y7KCL7eBi)

---

## 💬 Community & Support

### Where to Ask Questions
1. **Technical Issues:** Stack Overflow ([google-cloud-platform](https://stackoverflow.com/questions/tagged/google-cloud-platform), [langchain](https://stackoverflow.com/questions/tagged/langchain))
2. **RAG Patterns:** LangChain/LlamaIndex Discord servers
3. **GCP-Specific:** [Google Cloud Community](https://www.googlecloudcommunity.com/)
4. **General AI:** r/LocalLLaMA, r/MachineLearning

### Office Hours / Study Groups
- **LangChain Office Hours:** Check Discord for schedule
- **Google Cloud Community Events:** [Events Calendar](https://cloudonair.withgoogle.com/)
- **Local Meetups:** [AI/ML Meetups](https://www.meetup.com/topics/artificial-intelligence/)

---

## 🔬 Research Papers (Optional Deep Dives)

### Foundational Papers
1. **Attention Is All You Need** (2017) - Transformer architecture
2. **BERT: Pre-training of Deep Bidirectional Transformers** (2018)
3. **Language Models are Few-Shot Learners** (GPT-3, 2020)
4. **Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks** (2020) - **Original RAG paper**

### Recent Advances
5. **Lost in the Middle** (2023) - Context window utilization
6. **Self-RAG** (2023) - Self-reflective retrieval
7. **From Local to Global: Graph RAG** (2024) - Microsoft's Graph-RAG
8. **Anthropic's Contextual Retrieval** (2024) - Improving chunk quality

---

## 🛠️ Tools & Utilities

### Development Tools
- **IDE:** VSCode with Python extension
- **Notebooks:** JupyterLab, Google Colab
- **API Testing:** Postman, Thunder Client
- **Version Control:** Git + GitHub

### Monitoring & Debugging
- **Langfuse:** [Open-source LLM observability](https://langfuse.com/)
- **LangSmith:** [LangChain's tracing platform](https://smith.langchain.com/)
- **Helicone:** [LLM observability](https://www.helicone.ai/)

### Evaluation Tools
- **RAGAS:** [RAG evaluation framework](https://github.com/explodinggradients/ragas)
- **TruLens:** [LLM evaluation](https://www.trulens.org/)
- **DeepEval:** [Comprehensive evaluation](https://github.com/confident-ai/deepeval)

---

## 📊 Benchmarks & Leaderboards

- **[MTEB Leaderboard](https://huggingface.co/spaces/mteb/leaderboard)** - Embedding model rankings
- **[LlamaIndex Embedding Benchmarks](https://docs.llamaindex.ai/en/stable/examples/evaluation/benchmarking_rag/)** - RAG performance
- **[Chatbot Arena](https://chat.lmsys.org/)** - LLM comparisons


