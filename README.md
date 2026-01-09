# Base Chatbot

A full-stack AI chatbot application that enables users to interact with AI models, upload documents to build a personalized knowledge base, and manage conversations within organizations.

## Features

### Core Functionality

- **AI Chat**: Real-time streaming conversations with AI models using Langchain and Ollama
- **Document Upload**: Support for multiple file formats (PDF, DOCX, TXT, CSV, Excel) to build a knowledge base
- **Vector Search**: ChromaDB-powered semantic search for retrieving relevant context from uploaded documents
- **Chat Management**: Create, view, and continue existing chat conversations
- **Organization Support**: Multi-tenant architecture with organization-based data isolation

### User Management

- User authentication (login/register)
- Role-based access control (admin/member roles)
- Organization management
- JWT-based secure authentication

### File Processing

- Automatic text extraction from various document formats
- Chunking and embedding generation for efficient retrieval
- Support for large files with streaming processing
- Duplicate file detection and prevention

### UI/UX

- Modern, responsive React interface with Tailwind CSS
- Real-time streaming message display
- File upload progress tracking
- Chat history sidebar
- Dark theme with glassmorphism effects

## Tech Stack

### Backend

- **Runtime**: Node.js
- **Framework**: Express.js
- **Database**: MongoDB (via Mongoose)
- **Vector Database**: ChromaDB
- **AI/ML**: Langchain, Ollama
- **Authentication**: JWT (jsonwebtoken)
- **File Processing**:
  - PDF: pdf-parse
  - DOCX: mammoth
  - CSV: csv-parser
  - Excel: xlsx
- **Other Libraries**:
  - bcryptjs for password hashing
  - multer for file uploads
  - cors for cross-origin requests
  - morgan for logging

### Frontend

- **Framework**: React 19
- **Build Tool**: Vite
- **Styling**: Tailwind CSS
- **Routing**: React Router DOM
- **State Management**: Zustand
- **HTTP Client**: Axios
- **Icons**: Lucide React
- **Markdown Rendering**: React Markdown

## Architecture

### Backend Structure

```
base-chatbot-backend/
├── src/
│   ├── config/          # Database and server configuration
│   ├── controllers/     # Request handlers (AI, Auth, Organization, Chat)
│   ├── middlewares/     # Authentication and upload middleware
│   ├── models/          # MongoDB schemas (User, Organization, Chat, etc.)
│   ├── routes/          # API route definitions
│   ├── services/        # Business logic (AI, embedding, document processing)
│   └── utils/           # Helper functions (text splitting)
├── chroma_db/           # Vector database storage
└── index.js             # Server entry point
```

### Frontend Structure

```
base-chatbot-frontend/
├── src/
│   ├── components/      # Reusable UI components
│   ├── pages/           # Main application pages
│   ├── store/           # Zustand state stores
│   ├── api/             # API client configuration
│   └── assets/          # Static assets
├── public/              # Public static files
└── index.html           # HTML template
```

## Getting Started

### Prerequisites

- Node.js (v16 or higher)
- MongoDB
- Ollama (for local AI models)

### Installation

1. **Clone the repository**

   ```bash
   git clone <repository-url>
   cd base-chatbot
   ```

2. **Backend Setup**

   ```bash
   cd base-chatbot-backend
   npm install
   # Configure environment variables in .env
   npm run dev
   ```

3. **Frontend Setup**
   ```bash
   cd base-chatbot-frontend
   npm install
   npm run dev
   ```

### Environment Configuration

Create `.env` files in both backend and frontend directories with appropriate values:

**Backend (.env)**

```
MONGODB_URI=mongodb://localhost:27017/base-chatbot
JWT_SECRET=your-secret-key
OLLAMA_BASE_URL=http://localhost:11434
```

**Frontend (.env)**

```
VITE_API_BASE_URL=http://localhost:3009/api
```

## API Endpoints

### Authentication

- `POST /api/auth/login` - User login
- `POST /api/auth/register` - User registration
- `GET /api/auth/me` - Get current user info

### AI Chat

- `POST /api/ai/chat` - Stream AI responses
- `POST /api/ai/upload` - Upload documents
- `GET /api/ai/documents` - Get organization documents
- `DELETE /api/ai/documents/:id` - Delete document

### Organizations

- `GET /api/ai/organizations` - List organizations
- `POST /api/ai/organizations` - Create organization
- `GET /api/ai/organizations/:id` - Get organization details

### Chats

- `GET /api/ai/chats` - Get user chats
- `GET /api/ai/chats/:id` - Get chat with messages

## Usage

1. **Register/Login**: Create an account or log in with existing credentials
2. **Upload Documents**: Use the file upload interface to add documents to your knowledge base
3. **Start Chatting**: Begin conversations with the AI, which will use your uploaded documents for context
4. **Manage Chats**: View chat history in the sidebar and continue previous conversations
5. **Organization Management**: Admin users can manage organization settings and members

## Development

### Running in Development

```bash
# Backend
cd base-chatbot-backend
npm run dev

# Frontend
cd base-chatbot-frontend
npm run dev
```

### Building for Production

```bash
# Backend
cd base-chatbot-backend
npm run build

# Frontend
cd base-chatbot-frontend
npm run build
```

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Add tests if applicable
5. Submit a pull request

## License

This project is licensed under the MIT License.
