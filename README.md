# Skill Path - AI-Powered Career Roadmap Generator

A full-stack application that helps users achieve their career goals by generating personalized learning roadmaps, daily plans, skill gap analysis, and mock interview preparation using AI.

## 🚀 Features

- **AI-Powered Roadmaps**: Generate personalized skill roadmaps based on career goals
- **Daily Learning Plans**: Track progress with day-by-day learning objectives
- **Skill Gap Analysis**: Identify and address missing skills
- **Mock Interview Practice**: Practice with AI-generated interview questions and feedback
- **User Authentication**: Secure login and registration system

## 🛠️ Tech Stack

### Frontend
- React 18
- Vite
- React Router
- Tailwind CSS
- Axios

### Backend
- Node.js
- Express
- MongoDB
- Mongoose
- Google Generative AI (Gemini Pro)
- JWT Authentication
- bcryptjs

## 📋 Prerequisites

- Node.js (v16 or higher)
- MongoDB (local instance or MongoDB Atlas connection string)
- Google AI API Key (Gemini Pro)

## 🚦 Getting Started

### 1. Clone the repository

```bash
git clone <your-repo-url>
cd Skill-Path
```

### 2. Backend Setup

```bash
cd server
npm install
```

Create a `.env` file in the `server` directory:

```env
MONGO_URI=mongodb://localhost:27017/skillpath
JWT_SECRET=your_super_secret_jwt_key_change_this_in_production
PORT=5000
NODE_ENV=development
OPENAI_API_KEY=your_google_ai_api_key
```

Start the backend server:

```bash
npm run dev
```

The backend will run on `http://localhost:5000`

### 3. Frontend Setup

Open a new terminal:

```bash
cd client
npm install
npm run dev
```

The frontend will run on `http://localhost:3000`

## 📁 Project Structure

```
Skill-Path/
├── client/                 # React Frontend
│   ├── src/
│   │   ├── assets/        # Images, icons
│   │   ├── components/    # Reusable UI components
│   │   ├── pages/         # Page components
│   │   ├── services/      # API service calls
│   │   ├── context/       # React context
│   │   ├── hooks/         # Custom hooks
│   │   ├── utils/         # Utility functions
│   │   └── styles/        # Global styles
│   └── public/            # Static files
│
└── server/                # Node.js Backend
    ├── config/           # Configuration files
    ├── controllers/      # Request handlers
    ├── models/           # Database models
    ├── routes/           # API routes
    ├── middleware/       # Custom middleware
    └── utils/            # Utility functions
```

## 🔌 API Endpoints

### Authentication
- `POST /api/auth/register` - Register new user
- `POST /api/auth/login` - Login user

### Roadmap
- `POST /api/roadmap/generate` - Generate career roadmap
- `GET /api/roadmap` - Get user's roadmap

### Daily Plan
- `POST /api/daily-plan/generate` - Generate daily learning plan
- `GET /api/daily-plan` - Get daily plan
- `PATCH /api/daily-plan/day/:day` - Update day completion status

### Skill Gap
- `POST /api/skill-gap/analyze` - Analyze skill gaps

### Interview
- `POST /api/interview/question` - Get interview question
- `POST /api/interview/feedback` - Get feedback on answer

## 🎨 UI Features

- **Modern Design**: Clean, gradient-based UI with Tailwind CSS
- **Responsive**: Mobile-friendly layout
- **Interactive**: Smooth animations and transitions
- **User-Friendly**: Clear navigation and intuitive controls

## 🐛 Troubleshooting

### MongoDB Connection Issues
- Ensure MongoDB is running locally
- Check your `MONGO_URI` in `.env` file
- For MongoDB Atlas, replace with your connection string

### Backend Not Starting
- Check if port 5000 is already in use
- Verify all dependencies are installed
- Check `.env` file is configured correctly

### Frontend Build Issues
- Clear node_modules and reinstall: `rm -rf node_modules package-lock.json && npm install`
- Ensure all dependencies in `package.json` are correct

## 📝 Environment Variables

### Server (.env)
- `MONGO_URI` - MongoDB connection string
- `JWT_SECRET` - Secret key for JWT token generation
- `PORT` - Server port (default: 5000)
- `NODE_ENV` - Environment (development/production)
- `OPENAI_API_KEY` - Google AI API key for Gemini Pro

## 🔒 Security Notes

- Never commit `.env` files to version control
- Change `JWT_SECRET` in production
- Use strong passwords for MongoDB
- Implement rate limiting for API endpoints in production
- Add HTTPS in production

## 📄 License

This project is open source and available under the MIT License.

## 👥 Contributing

Contributions, issues, and feature requests are welcome!

---

Built with ❤️ to help learners achieve their career goals
