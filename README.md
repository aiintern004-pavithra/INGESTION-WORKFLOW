
# Institute360 – Intelligent Data Ingestion Platform

## Project Overview

Institute360 Intelligent Data Ingestion Platform is a Python-based data ingestion system designed to automatically extract, process, clean, transform, and store data from multiple Kaggle datasets.

The platform uses Ollama for generating text embeddings and Qdrant as a vector database for storing and retrieving information through semantic search.

A Streamlit dashboard provides an interface for managing datasets, monitoring ingestion activities, viewing statistics, and searching indexed records.

## Key Features

- Automated ZIP file extraction
- Automatic dataset discovery
- CSV, JSON, and TXT data extraction
- Data cleaning and preprocessing
- Intelligent record-based chunking
- Automatic metadata generation
- Ollama embedding generation
- 768-dimensional vector generation
- Qdrant vector storage
- Semantic search
- Duplicate record handling
- Incremental data ingestion
- Modified-file detection
- Deleted-file synchronization
- Real-time monitoring
- SQLite ingestion manifest
- Error logging
- Interactive Streamlit dashboard

## Eight Ingestion Processes

### Process 1 – ZIP Extraction and Automatic File Discovery
Automatically extracts the five configured ZIP datasets and discovers supported files.

### Process 2 – Data Extraction
Reads and extracts information from CSV, JSON, and TXT files using Python and Pandas.

### Process 3 – Data Cleaning and Preprocessing
Removes duplicate records, empty rows, unnecessary columns, and selected sensitive identifiers.

### Process 4 – Intelligent Chunking
Converts individual dataset records into text chunks suitable for embedding generation.

### Process 5 – Metadata Generation
Generates metadata containing dataset names, source filenames, row numbers, chunk numbers, timestamps, and content hashes.

### Process 6 – Ollama Embedding Generation
Uses the `nomic-embed-text` model through Ollama to convert text chunks into numerical vectors with 768 dimensions.

### Process 7 – Qdrant Vector Storage
Stores generated embeddings and associated metadata in the Qdrant vector database.

### Process 8 – Real-Time Monitoring and Synchronization
Detects new, modified, and deleted files and synchronizes the corresponding information with Qdrant and the SQLite manifest.

## Kaggle Datasets

The platform is configured to process five Kaggle ZIP datasets.

| ZIP File | Dataset |
|---|---|
| archive (2).zip | IBM HR Employee Attrition |
| archive (3).zip | Job Change / Recruitment Dataset |
| archive (4).zip | Data Science Salaries |
| archive (5).zip | AI Job Skills Index 2026 |
| archive (6).zip | HR Dataset V14 |

The ZIP files contain the source datasets and are automatically extracted by the ingestion workflow.

## Technologies Used

| Technology | Purpose |
|---|---|
| Python | Main programming language |
| Streamlit | Interactive dashboard |
| Pandas | Data extraction and preprocessing |
| NumPy | Numerical operations and vector validation |
| Ollama | Local embedding generation |
| nomic-embed-text | Text embedding model |
| Qdrant | Vector database |
| SQLite | Ingestion manifest and tracking |
| Requests | Communication with Ollama |
| Docker | Running the Qdrant instance |

## Project Structure

```text
ingestion workflow/
│
├── universal_ingestion.py
│
├── archive (2).zip
├── archive (3).zip
├── archive (4).zip
├── archive (5).zip
├── archive (6).zip
│
├── extracted_data/
│
├── logs/
│   └── ingestion.log
│
└── institute360_manifest.db
```

The `extracted_data`, `logs`, and SQLite manifest are generated or maintained by the application.

## System Requirements

- Windows 10 or Windows 11
- Python 3.10 or later
- Docker Desktop
- Ollama
- Qdrant
- Internet connection for initial software and model installation

## Installation and Setup

### 1. Install Python Dependencies

Open PowerShell in the project folder and install the required packages:

```powershell
python -m pip install streamlit pandas numpy requests qdrant-client streamlit-autorefresh
```

### 2. Install and Configure Ollama

Download and install Ollama.

Pull the embedding model:

```powershell
ollama pull nomic-embed-text
```

Check the installed model:

```powershell
ollama list
```

Ollama should be running at:

```text
http://localhost:11434
```

### 3. Start Qdrant

Start Docker Desktop and ensure the existing Qdrant container is running.

Qdrant endpoint:

```text
http://localhost:6333
```

Qdrant dashboard:

```text
http://localhost:6333/dashboard
```

The application uses the existing Qdrant instance and creates the configured collection if it does not already exist.

## Running the Application

Navigate to the project directory:

```powershell
cd "C:\Users\pavit\Downloads\ingestion workflow"
```

Start the Streamlit application:

```powershell
streamlit run universal_ingestion.py
```

Open the application in your browser:

```text
http://localhost:8501
```

## Dashboard Modules

### 1. Dashboard
Displays total vectors, processed files, datasets, indexed records, dataset distribution, and processed file information.

### 2. Data Ingestion
Displays the five configured ZIP datasets and provides an option to start complete ingestion or force reprocessing.

### 3. Semantic Search
Allows users to enter natural-language queries and retrieve relevant records using vector similarity.

### 4. Dataset Management
Displays indexed datasets and provides dataset deletion functionality.

### 5. Real-Time Monitoring
Checks for new, modified, or deleted source files and synchronizes changes.

### 6. System Logs
Displays application activity, ingestion progress, and error information.

## Semantic Search Examples

Users can enter natural-language questions such as:

- What skills are required for artificial intelligence jobs?
- How does experience level affect salary?
- What factors influence employee attrition?
- Which technical skills are important for machine learning jobs?
- What factors influence employee performance?

The system converts the search query into an embedding and retrieves similar records from Qdrant.

## Data Storage

The platform uses two storage systems:

**Qdrant Vector Database**
- Stores numerical embeddings.
- Stores associated dataset metadata.
- Supports similarity-based retrieval.

**SQLite Database**
- Tracks processed source files.
- Stores file hashes and processing information.
- Maintains record and chunk identifiers.
- Supports incremental ingestion and synchronization.

## Configuration

The application uses the following configuration:

| Configuration | Value |
|---|---|
| Embedding Model | nomic-embed-text:latest |
| Vector Dimensions | 768 |
| Qdrant URL | http://localhost:6333 |
| Ollama URL | http://localhost:11434 |
| Collection Name | institute360_knowledge |
| Batch Size | 32 |
| Maximum Chunk Length | 1800 characters |
| Monitoring Interval | 10 seconds |

## Expected Workflow

```text
Five Kaggle ZIP Datasets
          |
          v
    ZIP Extraction
          |
          v
    File Discovery
          |
          v
    Data Extraction
          |
          v
  Data Cleaning
          |
          v
 Intelligent Chunking
          |
          v
 Metadata Generation
          |
          v
 Ollama Embeddings
          |
          v
   Qdrant Storage
          |
          v
   Semantic Search
```

Real-time monitoring and SQLite synchronization support the ingestion workflow.

## Important Notes

- All five ZIP files must be placed in the same directory as `universal_ingestion.py`.
- Ollama and the embedding model must be available before starting ingestion.
- The existing Qdrant Docker instance must be running.
- The first ingestion may take time depending on dataset size and hardware.
- Force reprocessing can be enabled when all files need to be processed again.
- Semantic search retrieves relevant stored records; it does not independently generate conversational AI answers.

## Project Outcome

The Institute360 Intelligent Data Ingestion Platform provides a unified workflow for processing multiple Kaggle datasets, generating embeddings, storing vector representations, and retrieving relevant information through semantic search.

It demonstrates the practical integration of data engineering, text embeddings, vector databases, and real-time data synchronization in a single Python application.
