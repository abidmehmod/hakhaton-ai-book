# Physical AI & Humanoid Robotics Book

An educational book on Physical AI and Humanoid Robotics with integrated RAG chatbot for student support.

## Overview

This project contains a comprehensive educational resource covering the complete end-to-end robotics pipeline:
- **Module 1**: ROS 2 fundamentals (Nodes, Topics, Services, rclpy, URDF)
- **Module 2**: Digital Twin (Gazebo physics, sensor simulation, Unity rendering)
- **Module 3**: AI-Robot Brain (Isaac Sim, VSLAM/navigation, Nav2)
- **Module 4**: Vision-Language-Action (Whisper, LLM planning, capstone)

The book is built with Docusaurus and includes an integrated RAG chatbot using FastAPI, Qdrant, and Neon Postgres.

## Project Structure

```
├── book/                   # Docusaurus book content
│   ├── docs/              # Book content organized by modules
│   ├── src/               # Docusaurus custom components
│   ├── static/            # Static assets
│   └── docusaurus.config.js # Docusaurus configuration
├── backend/               # FastAPI backend for RAG functionality
│   ├── src/
│   │   ├── models/        # Data models
│   │   ├── services/      # Core services
│   │   ├── api/           # API endpoints
│   │   └── utils/         # Utility functions
│   └── requirements.txt   # Python dependencies
├── scripts/
│   └── build/             # Build and processing scripts
└── specs/                 # Project specifications
    └── 001-physical-ai-book/ # Feature specifications
```

## Setup Instructions

### Prerequisites
- Node.js 18+ (for Docusaurus)
- Python 3.11+ (for backend services)
- Access to OpenAI API
- Access to Neon Serverless Postgres
- Access to Qdrant Cloud

### Book Setup (Frontend)
1. Navigate to the book directory: `cd book`
2. Install dependencies: `npm install`
3. Start development server: `npm start`

### Backend Setup
1. Navigate to the backend directory: `cd backend`
2. Create virtual environment: `python -m venv venv`
3. Activate virtual environment:
   - Windows: `venv\Scripts\activate`
   - Unix/Mac: `source venv/bin/activate`
4. Install dependencies: `pip install -r requirements.txt`
5. Create `.env` file with your API keys
6. Start backend: `uvicorn src.main:app --reload`

### Environment Variables
Create a `.env` file in the backend directory with:
```
OPENAI_API_KEY=your_openai_api_key
NEON_DATABASE_URL=your_neon_database_url
QDRANT_URL=your_qdrant_url
QDRANT_API_KEY=your_qdrant_api_key
```

## Features

- **4-Module Educational Content**: Complete robotics pipeline coverage
- **RAG Chatbot**: Integrated question-answering system using book content
- **Streaming Responses**: Real-time answers with citations
- **User-Selected Text Grounding**: Strict answer-only-from-selected-text mode
- **Content Chunking**: 500-900 token segments for optimal retrieval
- **Citation Support**: Proper attribution to sources

## Development Workflow

1. Content Creation: Add chapters to the appropriate module directories in `book/docs/`
2. Content Processing: Use scripts in `scripts/build/` to chunk and index content
3. RAG Integration: Content automatically becomes searchable via the backend API
4. Testing: Run backend tests with pytest and validate Docusaurus build

## Deployment

The book is deployed to GitHub Pages, while the backend is deployed separately to support the RAG functionality.

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Ensure all tests pass
5. Submit a pull request

## License

This project is licensed under the terms specified in the LICENSE file.# hakhaton-ai-book
