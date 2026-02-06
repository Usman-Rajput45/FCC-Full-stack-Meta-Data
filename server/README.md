# File Metadata Microservice

A full-stack application that allows users to upload files and receive metadata about them (filename, file type, and size in bytes).

## Features

- **File Upload Form**: Simple and intuitive UI for uploading files
- **File Metadata**: Returns filename, MIME type, and file size in bytes
- **Responsive Design**: Works on desktop and mobile devices
- **Error Handling**: Clear error messages for failed uploads

## Project Structure

```
server/
├── server.js         # Express server with file upload endpoint
├── package.json      # Dependencies and scripts
├── public/
│   └── index.html    # Frontend form and interface
└── .gitignore        # Git ignore file
```

## Installation

1. Navigate to the server directory:
   ```bash
   cd server
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

## Running the Application

Start the development server:
```bash
npm start
```

The application will be available at `http://localhost:3000`

For development with auto-reload:
```bash
npm run dev
```

## API Endpoints

### GET /
Returns the HTML form for file upload.

### POST /api/fileanalyse
Handles file upload and returns metadata.

**Request:**
- Method: POST
- Form Data: `upfile` (file input)

**Response:**
```json
{
  "name": "example.pdf",
  "type": "application/pdf",
  "size": 12345
}
```

## Requirements Met

✓ Provides your own project (not the example URL)
✓ Form submission includes file upload
✓ File input field has the name attribute set to `upfile`
✓ Returns JSON response with filename, type, and size in bytes

## Technologies Used

- **Backend**: Express.js
- **File Upload**: Multer
- **CORS**: Enable cross-origin requests
- **Frontend**: HTML, CSS, JavaScript

## License

MIT
