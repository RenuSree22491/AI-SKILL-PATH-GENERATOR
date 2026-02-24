# Skill-Path Development Setup

## Current Status - Dummy Data Mode (Development)

All features are now working with dummy/mock data. This allows you to test the entire application flow without needing a backend server.

### What's Working Now:

✅ Login with any email/password
✅ Register with any name/email/password  
✅ Generate Roadmap button
✅ View Roadmap page
✅ Daily Plan generation
✅ Daily Plan tracking
✅ Skill Gap Analysis
✅ Mock Interview questions
✅ Mock Interview feedback

---

## For Production: Required External APIs & Services

To transition from dummy data to real functionality, you'll need:

### 1. **Authentication & Database**

- **MongoDB** (currently configured in `server/config/db.js`)
  - Connection string: Set `MONGO_URI` in environment variables
  - Models already created: User, Roadmap, DailyPlan

### 2. **AI/ML Services** (for content generation)

#### Option A: Google Gemini AI (Recommended - Free tier available)

- **Service**: Google Generative AI (Gemini)
- **Setup**:
  1. Go to [Google AI Studio](https://makersuite.google.com/app/apikey)
  2. Create API key
  3. Set environment variable: `OPENAI_API_KEY=your_key_here`
- **Used for**: Roadmap generation, Daily plans, Skill gap analysis, Interview questions
- **Files**: `server/config/aiConfig.js` already configured for Gemini

#### Option B: OpenAI (Paid)

- **Service**: OpenAI GPT API
- **Cost**: Pay-as-you-go
- **Setup**: Update `server/config/aiConfig.js` to use OpenAI instead of Google Gemini

### 3. **Authentication JWT Secret**

- Set environment variable: `JWT_SECRET=your_secret_key_here`
- Used for: Token generation and verification

### 4. **Environment Variables Needed**

Create a `.env` file in the `server` directory:

```env
# Database
MONGO_URI=mongodb://localhost:27017/skill-path
# or use MongoDB Atlas:
# MONGO_URI=mongodb+srv://username:password@cluster.mongodb.net/skill-path

# Authentication
JWT_SECRET=your_super_secret_jwt_key_here

# AI Service
OPENAI_API_KEY=your_google_gemini_api_key_here
```

---

## Switching from Dummy Data to Real Backend

### Step 1: Update Service Files

The services are currently set to use dummy data. To switch to backend:

Replace the dummy data generators with actual API calls in:

- `client/src/services/authService.js`
- `client/src/services/roadmapService.js`
- `client/src/services/dailyPlanService.js`
- `client/src/services/skillGapService.js`
- `client/src/services/interviewService.js`

### Step 2: Start Backend Server

```bash
cd server
npm install  # if not done already
npm start
```

The server runs on `http://localhost:5000` by default.

### Step 3: Start Frontend

```bash
cd client
npm install  # if not done already
npm run dev
```

---

## API Endpoints Available

### Authentication

- `POST /api/auth/register` - Register new user
- `POST /api/auth/login` - Login user

### Roadmap

- `POST /api/roadmap/generate` - Generate roadmap based on career goal
- `GET /api/roadmap` - Get user's roadmap

### Daily Plan

- `POST /api/daily-plan/generate` - Generate daily learning plan
- `GET /api/daily-plan` - Get user's daily plan
- `PATCH /api/daily-plan/day/:day` - Mark day as complete/incomplete

### Skill Gap

- `POST /api/skill-gap/analyze` - Analyze skill gaps

### Interview

- `POST /api/interview/question` - Get interview question
- `POST /api/interview/feedback` - Get feedback on answer

---

## Testing in Development

Current workflow (with dummy data):

1. Login with any credentials
2. Click "Set Career Goal" → Fill form → Auto-generates roadmap
3. Click "View Roadmap" → See generated roadmap
4. Click "Daily Plan" → Generate and track daily learning
5. Click "Skill Gap Analysis" → Analyze missing skills
6. Click "Mock Interview" → Practice interview questions

No backend required!

---

## Troubleshooting

### Issue: "No Roadmap Found" when clicking Roadmap

**Solution**: First go to Dashboard → "Set Career Goal" and fill the form to generate a roadmap.

### Issue: Services returning 404 errors

**Solution**: You're in dummy data mode. This is expected. The dummy data is stored in localStorage automatically.

### Issue: Want to clear all data

**Solution**: Open browser DevTools → Application → Local Storage → Clear all entries related to the app.

---

## Files Modified for Dummy Data

1. `client/src/services/authService.js` - Generates dummy tokens & users
2. `client/src/services/roadmapService.js` - Generates dummy roadmaps
3. `client/src/services/dailyPlanService.js` - Generates dummy daily plans
4. `client/src/services/skillGapService.js` - Generates dummy skill analysis
5. `client/src/services/interviewService.js` - Generates dummy interview questions
6. `client/src/components/SkillCard.jsx` - Updated to handle string skills

All data persists in localStorage for the current session.

---

## Future Enhancements

- Add real AI integration for personalized content
- Implement user progress tracking
- Add community features (forums, discussions)
- Integrate with learning platforms (Udemy, Coursera)
- Add video tutorials database
- Implement user notifications
- Add mobile app support
