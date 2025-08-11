# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a Course Materials RAG (Retrieval-Augmented Generation) System - a full-stack web application that enables semantic search and AI-powered responses for educational content. The system uses ChromaDB for vector storage, Anthropic's Claude for AI generation, and provides both REST API and web interface.

## Development Commands

### Running the Application
```bash
# Quick start (recommended)
chmod +x run.sh
./run.sh

# Manual start
cd backend && uv run uvicorn app:app --reload --port 8000
```

### Package Management
```bash
# Install dependencies
uv sync

# Add new package
uv add package_name
```

### Environment Setup
```bash
# Required: Create .env file with Anthropic API key
cp .env.example .env
# Edit .env to add your ANTHROPIC_API_KEY
```

## Architecture Overview

### Core Components
- **RAGSystem** (`backend/rag_system.py`): Main orchestrator that coordinates all components
- **VectorStore** (`backend/vector_store.py`): ChromaDB interface with dual collections (course catalog + content)
- **AIGenerator** (`backend/ai_generator.py`): Claude API client with tool execution capabilities
- **DocumentProcessor** (`backend/document_processor.py`): Text chunking and course metadata extraction
- **SessionManager** (`backend/session_manager.py`): Conversation history management
- **ToolManager** (`backend/search_tools.py`): Tool-based search system for Claude

### Data Flow
1. Course documents (PDF/DOCX/TXT) in `/docs` are processed into chunks
2. Two ChromaDB collections store: course metadata (titles, instructors) and content chunks
3. User queries trigger AI tool-based search → semantic retrieval → response generation
4. Sessions maintain conversation context with configurable history limits

### Key Design Patterns
- **Tool-based Search**: Claude uses structured tools rather than direct retrieval for more precise responses
- **Dual Vector Collections**: Separate storage for course metadata vs content enables better search resolution  
- **Session-based Context**: Conversation memory with configurable MAX_HISTORY
- **Chunked Processing**: Documents split into 800-char chunks with 100-char overlap

### Configuration
All settings centralized in `backend/config.py`:
- Claude model: `claude-sonnet-4-20250514`
- Embedding model: `all-MiniLM-L6-v2`
- Chunk size: 800 chars, overlap: 100 chars
- ChromaDB path: `./chroma_db`

### API Endpoints
- `POST /api/query`: Main RAG query endpoint
- `GET /api/courses`: Course analytics and statistics
- Static files served from `/frontend`

### File Structure
- `/backend`: Python FastAPI backend
- `/frontend`: Static HTML/CSS/JS client  
- `/docs`: Course documents for ingestion
- `/chroma_db`: Vector database storage