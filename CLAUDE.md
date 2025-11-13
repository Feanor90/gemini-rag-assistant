# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Development Commands

### Setup and Running
```bash
# Create virtual environment
python3 -m venv venv

# Activate virtual environment
# Windows:
venv\Scripts\activate
# macOS/Linux:
source venv/bin/activate

# Install dependencies
pip install -r requirements.txt

# Configure API key (edit .env file)
# Replace GEMINI_API_KEY=your_actual_api_key_here with actual key

# Run the application
python app.py

# Access the application
# http://localhost:5001
```

### Environment Configuration
- The application requires a `GEMINI_API_KEY` in the `.env` file
- The API key must be from Google Gemini API with access to gemini-2.5-flash model
- File uploads are temporarily stored in `uploads/` directory
- Application state persists in `store_state.json`

## Architecture Overview

This is a Flask-based RAG (Retrieval Augmented Generation) application with a distinctive 23° coffee-style design. The application allows users to upload documents and chat with them using Google's Gemini API.

### Core Components

**Backend (`app.py`)**
- Flask web server with CORS enabled
- Google Gemini API integration using `google-genai>=1.49.0`
- State persistence system using JSON files
- File upload processing with 120-second timeout
- RAG chat functionality with citation tracking
- API documentation generation endpoints

**Frontend (`templates/index.html`)**
- Single-page application with two tabs: "Aplicación" and "Documentación API"
- 23° coffee brand aesthetic with specific color palette and typography
- Drag-and-drop file upload interface
- Real-time chat interface with markdown rendering using marked.js
- API documentation with copy-ready cURL examples

### Key Architecture Patterns

**State Management**
- Global variables: `conversation_history`, `file_search_store`, `uploaded_files`
- JSON persistence in `store_state.json` for store name and file metadata
- Automatic state restoration on server restart
- File verification against Gemini API on startup

**File Processing Pipeline**
1. Temporary file storage in `uploads/` directory
2. Upload to Gemini Files API
3. Import into File Search Store with optional metadata/chunking
4. Wait for operation completion (120s timeout)
5. Clean up temporary files
6. Update persistence state

**Chat System**
- Conversation history limited to last 7 messages
- RAG integration with file search stores
- Citation extraction from grounding metadata
- Markdown rendering for assistant responses

### Design System (23° Coffee Style)

**Color Palette**
- Primary: `rgb(19, 50, 80)` (elegant dark blue)
- Text: `rgb(234, 216, 201)` (warm cream), `rgb(255, 255, 255)` (pure white)
- Accent: `#d4af37` (premium gold)
- Dark: `#0a1f2e` (very dark blue)

**Typography**
- Headers: 'Cormorant SC' serif
- Body: 'Open Sans' sans-serif
- Code: 'Space Mono' monospace

**Visual Elements**
- Glass-morphism effects with backdrop blur
- Sophisticated gradients and overlays
- Premium card-based layouts
- Smooth animations and transitions

### Important Constraints

- File size limit: 100MB
- Supported formats: txt, pdf, doc, docx, json, md, py, js, html, css, xml, csv
- Processing timeout: 120 seconds
- Conversation history: 7 messages max
- All user-facing text in Spanish

### API Endpoints Structure

**File Management**
- `POST /upload` - File upload with metadata and chunking config
- `DELETE /delete-file/<index>` - Delete specific uploaded file
- `GET /files` - List uploaded files
- `GET /store-info` - Get file search store details

**Chat and Interaction**
- `POST /chat` - Send message with RAG processing
- `POST /clear` - Clear conversation history
- `GET /status` - Get application status

**API Documentation**
- `GET /api-info` - Get API information for documentation
- `POST /update-api-key` - Update API key in .env file
- `GET /stores` - List available file search stores
- `DELETE /delete-store` - Delete current file search store

When working with this codebase, maintain the Spanish language interface and preserve the distinctive 23° coffee aesthetic throughout any modifications.