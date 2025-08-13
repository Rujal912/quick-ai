# AI SaaS Platform

A modern, full-stack AI-powered SaaS application built with React, Node.js, and cutting-edge AI technologies.

## 🌟 Project Overview

This is my personal AI SaaS platform that showcases modern full-stack development capabilities. The application provides various AI-powered tools including content generation, image processing, and resume analysis.

## 🏗️ Architecture

- **Frontend**: React.js with Tailwind CSS
- **Backend**: Node.js with Express.js
- **Database**: PostgreSQL (Neon)
- **Authentication**: Clerk
- **AI Services**: OpenAI API
- **Image Processing**: Cloudinary

## 📁 Project Structure

```
├── client/          # React frontend application
├── server/          # Node.js backend API
├── README.md        # This file
└── .gitignore       # Git ignore file
```

## 🚀 Quick Start

1. **Clone the repository**
   ```bash
   git clone <your-repo-url>
   cd ai-saas-platform
   ```

2. **Install dependencies**
   ```bash
   # Frontend
   cd client
   npm install
   
   # Backend
   cd ../server
   npm install
   ```

3. **Set up environment variables**
   ```bash
   cd server
   # Create .env file with your API keys
   ```

4. **Run the application**
   ```bash
   # Backend (Terminal 1)
   cd server
   npm run server
   
   # Frontend (Terminal 2)
   cd client
   npm run dev
   ```

## ✨ Features

- **AI Content Generation**: Articles, blog titles, creative writing
- **Image AI Tools**: Generation, background removal, object editing
- **Resume Analysis**: AI-powered resume review and suggestions
- **User Dashboard**: Personalized workspace for all AI tools
- **Modern UI**: Responsive design with beautiful animations

## 🛠️ Technologies Used

- **Frontend**: React 19, Tailwind CSS, Vite, React Router
- **Backend**: Node.js, Express.js, Multer, CORS
- **Database**: PostgreSQL with Neon
- **AI**: OpenAI API integration
- **Authentication**: Clerk
- **Deployment**: Vercel ready

## 📱 Screenshots

The application features a modern, responsive interface with:
- Clean hero section
- Intuitive dashboard
- Beautiful AI tool interfaces
- Mobile-responsive design

## 🔧 Configuration

Required environment variables:
- `OPENAI_API_KEY`: Your OpenAI API key
- `CLOUDINARY_CLOUD_NAME`: Cloudinary cloud name
- `CLOUDINARY_API_KEY`: Cloudinary API key
- `CLOUDINARY_API_SECRET`: Cloudinary API secret
- `DATABASE_URL`: Neon PostgreSQL connection string
- `CLERK_SECRET_KEY`: Clerk authentication secret

## 📄 License

MIT License - feel free to use this project for learning and personal projects.

## 🤝 Contributing

This is a personal project, but contributions and feedback are welcome!

---

**Built with ❤️ using modern web technologies**
