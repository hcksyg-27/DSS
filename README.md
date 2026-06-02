# Document Scanning System (DSS)

A comprehensive full-stack application for scanning, processing, and managing documents digitally. The system provides a seamless workflow for capturing documents, extracting text, organizing files, and retrieving information efficiently.

## 📋 Project Overview

The **Document Scanning System** is built with a modern web architecture that separates concerns between frontend and backend, allowing for scalable and maintainable code. Users can upload documents, perform OCR (Optical Character Recognition), manage scans, and organize their document library.

### Key Features
- 📸 Document scanning and image capture
- 🔍 Optical Character Recognition (OCR)
- 📁 Document organization and management
- 🏷️ Tagging and categorization
- 🔎 Full-text search capabilities
- 📊 Document analytics and statistics

## 🏗️ Project Structure

```
DSS/
├── frontend/          # React/JavaScript web application
├── backend/           # Backend API server
└── README.md          # This file
```

## 🎨 Frontend

**Location:** `./frontend/`

### Technology Stack
- **JavaScript** (53.3%)
- **HTML** (22.4%)
- **CSS** (24.3%)

### Purpose
The frontend is a responsive web application that provides the user interface for interacting with the Document Scanning System. It handles:

- **User Interface**: Interactive pages for document upload, viewing, and management
- **Client-side Logic**: Form validation, image processing, and user experience
- **API Communication**: Sends requests to the backend API and handles responses
- **Styling**: Responsive design using CSS for optimal viewing on desktop and mobile devices

### What Users See
- Document upload interface
- Scanned document preview and editing tools
- Search and filter options
- Document management dashboard
- OCR results display

### Getting Started (Frontend)
```bash
cd frontend
npm install          # Install dependencies
npm start           # Start development server
npm run build       # Build for production
```

---

## 🔧 Backend

**Location:** `./backend/`

### Purpose
The backend is the server-side application that powers the Document Scanning System. It handles:

- **API Endpoints**: Processes requests from the frontend (upload, retrieve, delete documents)
- **Document Processing**: Handles OCR, text extraction, and document conversion
- **Database Management**: Stores document metadata, user information, and OCR results
- **File Storage**: Manages document files on the server
- **Authentication**: Validates user credentials and manages sessions
- **Business Logic**: Implements core features like search, categorization, and analytics

### What It Does Behind the Scenes
- Accepts document uploads from the frontend
- Processes images through OCR engines to extract text
- Stores processed documents and metadata in the database
- Provides API endpoints for CRUD operations (Create, Read, Update, Delete)
- Handles user authentication and authorization
- Generates search indexes for fast document retrieval
- Manages file storage and retrieval

### Getting Started (Backend)
```bash
cd backend
npm install              # Install dependencies
npm start               # Start the server
npm run dev             # Start in development mode with auto-reload
npm run build           # Build for production
```

---

## 🔄 How It Works Together

1. **User Uploads Document** → Frontend captures the document image/file
2. **Frontend Sends to Backend** → API request is made to the backend server
3. **Backend Processes** → OCR engine extracts text, metadata is extracted
4. **Backend Stores** → Processed document and data saved to database
5. **Backend Responds** → Returns success response with document ID and extracted text
6. **Frontend Updates** → Displays the processed document to the user
7. **User Can Search/Organize** → Frontend queries backend for documents, applies filters
8. **Backend Retrieves** → Searches database and returns matching results
9. **Frontend Displays** → Shows results to the user

## 🚀 Installation & Setup

### Prerequisites
- Node.js (v14 or higher)
- npm or yarn
- Database (configured in backend)

### Quick Start

1. **Clone the repository**
   ```bash
   git clone https://github.com/hcksyg-27/DSS.git
   cd DSS
   ```

2. **Setup Backend**
   ```bash
   cd backend
   npm install
   # Configure environment variables (.env file)
   npm start
   ```

3. **Setup Frontend**
   ```bash
   cd frontend
   npm install
   npm start
   ```

4. **Access the Application**
   - Frontend: `http://localhost:3000`
   - Backend API: `http://localhost:5000` (or configured port)

---

## 📡 API Communication

The frontend communicates with the backend through RESTful API endpoints. Common operations include:

- `POST /api/documents/upload` - Upload a new document
- `GET /api/documents` - Retrieve list of documents
- `GET /api/documents/:id` - Get specific document details
- `PUT /api/documents/:id` - Update document metadata
- `DELETE /api/documents/:id` - Delete a document
- `POST /api/documents/search` - Search documents
- `POST /api/auth/login` - User authentication

---

## 🛠️ Development Workflow

### Frontend Development
- Modify JavaScript components in `frontend/src`
- Update CSS styles in `frontend/src/styles` or component-level CSS
- Test changes in the browser at `http://localhost:3000`

### Backend Development
- Create/modify API routes in `backend/routes`
- Update business logic in `backend/controllers`
- Modify database models in `backend/models`
- Restart the backend server to see changes

---

## 📦 Dependencies

### Frontend
- React - UI framework
- Axios - HTTP client for API calls
- Various npm packages for document processing and UI components

### Backend
- Express.js - Web framework
- Node.js - Runtime environment
- Database driver (based on your configuration)
- OCR library for text extraction

---

## 🔐 Environment Variables

Both frontend and backend require configuration through environment variables:

### Backend (.env)
```
PORT=5000
DATABASE_URL=your_database_url
OCR_API_KEY=your_ocr_api_key
JWT_SECRET=your_secret_key
```

### Frontend (.env)
```
REACT_APP_API_URL=http://localhost:5000
```

---

## 📝 License

This project is licensed under the MIT License - see the LICENSE file for details.

---

## 🤝 Contributing

Contributions are welcome! Please follow these steps:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

---

## 📞 Support

For issues, questions, or suggestions, please open an issue on the GitHub repository.

---

## 🎯 Roadmap

- [ ] Mobile app support
- [ ] Advanced OCR with multiple language support
- [ ] Document versioning
- [ ] Collaborative document sharing
- [ ] Advanced analytics dashboard
- [ ] Batch processing capabilities

---

**Happy Scanning! 📄✨**