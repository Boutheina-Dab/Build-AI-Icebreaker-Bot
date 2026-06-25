# Build-AI-Icebreaker-Bot
Build an AI Icebreaker Bot with LlamaIndex &amp; IBM Granite


## Step 1: Create your project directory

```bash
wget -qO- https://cf-courses-data.s3.us.cloud-object-storage.appdomain.cloud/bZyisII_msBvxphC3H0MlQ/icebreaker.tar | tar -xf - 
cd icebreaker

```

* Install the virtual environment:
```bash
python3.11 -m venv venv
source venv/bin/activate # activate venv
pip install -r requirements.txt
```

## Part 1: Setting up your configuration

* The `config.py` file centralizes all our settings in one place, making it easier to manage our application parameters.

### Initial Facts Template:
* Purpose: Generates 3 interesting facts about a person's career or education

- Context: Uses the {context_str} placeholder where LinkedIn profile data will be inserted

- Instructions: Tells the LLM to answer based only on the provided context

- Output Format: Requests detailed answers about the person

### User Question Template:
* Purpose: Answers specific questions about the LinkedIn profile

- Context: Uses the {context_str} placeholder for LinkedIn data

- Query: Uses the {query_str} placeholder for the user's question

- Instructions: Tells the LLM to answer based only on the context, and to say "I don't know" if the information isn't available

## Part 2: Understanding the Core Concepts

### What are RAG stages?
In the RAG framework, there are five key stages, though this lab will concentrate on the first four. These stages are essential for most large-scale applications you may develop. They include:

* `Loading`: This step involves importing your data into the workflow, regardless of the source — such as text files, PDFs, websites, databases, or APIs. LlamaHub provides various connectors to simplify this process.

* `Splitting`: After loading, data is divided into smaller, manageable chunks to improve the relevance of retrieval and the quality of responses from the LLM. Splitting strategies vary depending on the data type and use case — for example, using fixed-size windows, semantic segmentation, or recursive character splitting for text documents.

* `Indexing`: In this phase, a data structure is built for efficient querying. For LLMs, this often means creating vector embeddings, numerical representations that capture the meaning of the data, along with metadata strategies to ensure precise and context-aware data retrieval.

An Index is a key data structure in LlamaIndex that allows us to retrieve the relevant context in response to a user query. Indexing is vital because it enables quick and efficient access to relevant chunks of the data, which makes question-answering both faster and more accurate.

At a high level, Indexes are built from the Nodes created in the previous splitting stage. These indexes are then used to construct Retrievers and Query Engines, which power question-answering interactions and conversational experiences based on your data.

* What is vector embedding? Before we can index the nodes, we need to convert them into vector representations. This process, known as embedding, allows the model to better understand the text data and compare its semantic similarity to user queries. Vectors enable efficient search and retrieval operations, as similar pieces of text will have similar vector representations.

* To embed the nodes, we'll use an IBM watsonx Embedding model. Once the data is embedded, we store these vectors in a vector database for retrieval during query processing.

* Storing: Once indexing is complete, it's important to save the index and its associated metadata to avoid re-indexing the data later.

* Querying: Based on the indexing strategy, there are various ways to perform queries using LLMs and LlamaIndex structures. This can include sub-queries, multi-step queries, or hybrid techniques.

* Evaluation: A crucial step in any workflow is evaluating the effectiveness of your approach. Evaluation provides objective metrics to measure the accuracy, relevance, and speed of query results when comparing different methods or making adjustments.



### RAG WOrkflow in the Icebreaker Bot
* In our Icebreaker Bot, the RAG workflow looks like this:

- We load LinkedIn profile data

- We convert it into chunks and generate embeddings

- We store these embeddings in a vector database

- When you ask a question, we retrieve the most relevant pieces of the profile

- We use an LLM to generate personalized answers based on this specific context

This approach ensures that our responses are grounded in the actual LinkedIn profile data rather than the LLM's general knowledge.

## Part 3: Implementing LinkedIn Profile Data Extraction

* In this step, we'll implement the data extraction module that fetches LinkedIn profile data either through API or by using mock data.

### Step 1: Examining the data_extraction.py Starter File
* Let's first look at the starter file structure. 

* In this file, we have to implement the `extract_linkedin_profile` function which retrieves and processes LinkedIn profile data, either by fetching it from the API using a provided URL and API key, or by loading pre-configured mock data when the mock option is enabled.

## Part 4: Implementing Data Processing for RAG

* In this step, we'll implement the data processing module that transforms raw LinkedIn profile data into a format suitable for retrieval and question answering. 
* This involves splitting the data into chunks, creating vector embeddings, and storing them in a searchable database.

### Step 1: Examining the data_processing.py Starter File
* 