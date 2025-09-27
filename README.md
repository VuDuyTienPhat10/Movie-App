# VideoStream - YouTube-like Video Streaming Platform

A complete web application that mimics YouTube's core functionality with video streaming, upload capabilities, and a modern Vue.js frontend.

## 🚀 Features

- **Video Upload**: Upload video files with metadata (title, description, tags)
- **Progressive Video Streaming**: HTTP Range request support for smooth video playback
- **Video Gallery**: Browse videos with infinite scroll pagination
- **Video Player**: HTML5 video player with view count tracking
- **Responsive Design**: Modern UI that works on desktop and mobile
- **Docker Support**: Easy deployment with Docker Compose

## 🛠 Tech Stack

### Backend
- **Node.js** with Express.js
- **MongoDB** for data storage
- **Multer** for file uploads
- **HTTP Range requests** for video streaming

### Frontend
- **Vue.js 3** with Composition API
- **Vue Router** for navigation
- **Axios** for API communication
- **Vite** for build tooling

### Infrastructure
- **Docker** and **Docker Compose**
- **Nginx** for reverse proxy
- **MongoDB** containerized database

## 📁 Project Structure

```
Movie App/
├── backend/
│   ├── controllers/
│   │   ├── videoController.js
│   │   └── uploadController.js
│   ├── models/
│   │   └── Video.js
│   ├── routes/
│   │   ├── videoRoutes.js
│   │   └── uploadRoutes.js
│   ├── uploads/
│   ├── Dockerfile
│   ├── package.json
│   └── server.js
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   │   ├── NavBar.vue
│   │   │   ├── VideoCard.vue
│   │   │   └── VideoPlayer.vue
│   │   ├── pages/
│   │   │   ├── Home.vue
│   │   │   ├── VideoDetail.vue
│   │   │   └── Upload.vue
│   │   ├── services/
│   │   │   └── api.js
│   │   ├── App.vue
│   │   └── main.js
│   ├── Dockerfile
│   ├── nginx.conf
│   ├── package.json
│   └── vite.config.js
├── docker-compose.yml
└── README.md
```

## 🚀 Quick Start with Docker

### Prerequisites
- Docker and Docker Compose installed
- Git (to clone the repository)

### Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd "Movie App"
   ```

2. **Create environment file**
   ```bash
   cp backend/.env.example backend/.env
   ```

3. **Start the application**
   ```bash
   docker-compose up --build
   ```

4. **Access the application**
   - Frontend: http://localhost
   - Backend API: http://localhost:5000
   - MongoDB: localhost:27017

## 🛠 Development Setup

### Backend Development

1. **Navigate to backend directory**
   ```bash
   cd backend
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Create environment file**
   ```bash
   cp .env.example .env
   ```

4. **Start MongoDB** (using Docker)
   ```bash
   docker run -d -p 27017:27017 --name mongodb mongo:7.0
   ```

5. **Start the backend server**
   ```bash
   npm run dev
   ```

### Frontend Development

1. **Navigate to frontend directory**
   ```bash
   cd frontend
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Start the development server**
   ```bash
   npm run dev
   ```

## 📡 API Endpoints

### Video Endpoints

- `GET /api/videos` - Get all videos with pagination
  - Query params: `page`, `limit`
- `GET /api/videos/:id` - Get video by ID
- `GET /api/videos/:id/stream` - Stream video with range support
- `POST /api/videos/:id/view` - Increment view count

### Upload Endpoints

- `POST /api/upload` - Upload video file
  - Form data: `video` (file), `title`, `description`, `tags`

### Health Check

- `GET /api/health` - API health status

## 🎥 Video Streaming

The application supports HTTP Range requests for efficient video streaming:

- **Progressive Download**: Videos start playing before fully downloaded
- **Seek Support**: Users can jump to any part of the video
- **Bandwidth Efficient**: Only requested portions are transmitted
- **Mobile Friendly**: Works well on mobile networks

## 📱 Frontend Features

### Home Page
- Video grid with thumbnails
- Infinite scroll pagination
- Responsive design
- Loading states and error handling

### Video Detail Page
- HTML5 video player
- Video metadata display
- View count tracking
- Responsive player

### Upload Page
- File upload with progress
- Form validation
- File size limits (500MB)
- Success/error feedback

## 🔧 Configuration

### Environment Variables

Create a `.env` file in the backend directory:

```env
PORT=5000
MONGODB_URI=mongodb://localhost:27017/videostreaming
UPLOAD_DIR=uploads
```

### Frontend Configuration

The frontend automatically proxies API requests to the backend during development. For production, update the `VITE_API_URL` environment variable.

## 🐳 Docker Configuration

### Services

- **mongodb**: MongoDB database
- **backend**: Node.js Express API
- **frontend**: Vue.js application with Nginx

### Volumes

- `mongodb_data`: Persistent MongoDB data
- `./backend/uploads`: Video file storage

### Networks

- `videostreaming-network`: Internal communication between services

## 📊 Database Schema

### Video Model

```javascript
{
  title: String (required, max 200 chars),
  description: String (max 1000 chars),
  filename: String (required),
  originalName: String (required),
  filePath: String (required),
  thumbnailPath: String,
  duration: Number (seconds),
  fileSize: Number (bytes),
  mimeType: String (required),
  uploadDate: Date (default: now),
  views: Number (default: 0),
  tags: [String]
}
```

## 🚀 Deployment

### Production Deployment

1. **Update environment variables** for production
2. **Build and start containers**
   ```bash
   docker-compose up --build -d
   ```

3. **Monitor logs**
   ```bash
   docker-compose logs -f
   ```

### Scaling

- Use a load balancer for multiple backend instances
- Consider using cloud storage (S3) for video files
- Implement CDN for video delivery
- Use MongoDB Atlas for managed database

## 🔒 Security Considerations

- File upload validation (type and size)
- Input sanitization
- CORS configuration
- Environment variable protection
- File path security

## 🐛 Troubleshooting

### Common Issues

1. **MongoDB Connection Failed**
   - Ensure MongoDB container is running
   - Check connection string in environment variables

2. **Video Upload Fails**
   - Check file size limits
   - Verify upload directory permissions
   - Ensure sufficient disk space

3. **Video Streaming Issues**
   - Verify file exists in uploads directory
   - Check MIME type configuration
   - Test with different browsers

### Logs

View container logs:
```bash
docker-compose logs backend
docker-compose logs frontend
docker-compose logs mongodb
```

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test thoroughly
5. Submit a pull request

## 📄 License

This project is licensed under the MIT License.

## 🙏 Acknowledgments

- Vue.js team for the excellent framework
- Express.js for the robust backend framework
- MongoDB for the flexible database
- Docker for containerization support
# Movie-App
