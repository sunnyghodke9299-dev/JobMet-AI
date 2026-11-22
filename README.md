# 🚀 JobMate AI – AI-Powered Career Platform

JobMate AI is an AI-powered career development platform designed to help job seekers improve their career opportunities through intelligent tools and personalized guidance.

The platform helps users analyze resumes, discover relevant jobs, practice interviews, identify skill gaps, and build personalized career roadmaps using AI.

## ✨ Key Features

- **User Authentication:** Secure user registration and login using JWT.
- **Resume Analyzer:** Analyze PDF and DOCX resumes with AI-powered feedback.
- **Job Recommendations:** Explore relevant job opportunities based on skills.
- **Skill Gap Analysis:** Identify missing skills and improvement areas.
- **Interview Practice:** Practice interview questions and receive AI evaluations.
- **Interview History:** Track previous interview attempts, scores, and feedback.
- **Career Roadmap:** Generate personalized career development roadmaps.
- **AI Project Generator:** Generate project ideas using AI.
- **Saved Jobs:** Save interesting job opportunities.
- **User Dashboard:** Manage profile and career activities.
- **Admin Panel:** Manage users, jobs, applications, and interview analytics.
- **Interview PDF Report:** Save interview evaluation reports as PDF.

## 🛠️ Technologies Used

### Frontend
- React.js 19
- JavaScript
- HTML5
- CSS3
- React Router DOM 7
- Vite 8

### Backend
- Python
- Flask
- Flask-CORS
- Flask-JWT-Extended
- Google Gemini AI
- Google GenAI SDK

### Database
- MySQL 8.0
- MySQL Connector/Python

### Additional Libraries
- PyPDF
- python-docx
- python-dotenv

### Development Tools
- Visual Studio Code
- Git
- GitHub
- MySQL Workbench
- Postman

## 📂 Project Structure

```text
JobMet-AI/
│
├── Backend/
│   ├── app.py
│   ├── requirements.txt
│   └── .env                 # Local environment file; not uploaded
│
├── Frontend/
│   ├── public/
│   ├── src/
│   │   ├── Pages/
│   │   ├── App.jsx
│   │   ├── App.css
│   │   └── main.jsx
│   ├── package.json
│   └── index.html
│
├── .gitignore
└── README.md
```

## ⚙️ Installation & Setup

### 1. Clone the Repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
cd JobMet-AI
```

### 2. Frontend Setup

```bash
cd Frontend
npm install
npm run dev
```

### 3. Backend Setup

Open another terminal from the project root:

```bash
cd Backend
py -m venv venv
```

Activate the virtual environment on Windows:

```powershell
.\venv\Scripts\Activate.ps1
```

Install backend dependencies:

```bash
py -m pip install -r requirements.txt
```

Start the Flask application:

```bash
py app.py
```

### 4. Database Setup

1. Start MySQL Server.
2. Open MySQL Workbench.
3. Create the project database:

```sql
CREATE DATABASE jobmate_ai;
```

4. Configure your database credentials in the backend `.env` file.
5. Ensure the required application tables are created before using the platform.

## 🔐 Environment Configuration

Create a `.env` file inside the `Backend` folder.

Add your own credentials:

```env
GEMINI_API_KEY=your_gemini_api_key

DB_HOST=localhost
DB_USER=root
DB_PASSWORD=your_mysql_password
DB_NAME=jobmate_ai
DB_PORT=3306

JWT_SECRET_KEY=your_secure_random_secret
```

**Security Note:** Never upload `.env` files, API keys, database passwords, or JWT secrets to GitHub.

## 🤖 AI Integration

JobMate AI integrates Google Gemini AI to provide intelligent career assistance, including:

- Resume analysis and feedback.
- Skill matching and gap identification.
- Personalized career roadmap generation.
- Interview answer evaluation.
- AI-powered project ideas.

## 🎯 Project Objective

The main objective of JobMate AI is to simplify the job search and career development process by combining modern web technologies, database management, and AI-powered career assistance.

## 🔮 Future Enhancements

- Advanced job recommendation algorithms.
- More interview categories and difficulty levels.
- Enhanced career analytics.
- Advanced resume evaluation.
- More personalized career guidance.

## 👨‍💻 Developer

**Sunny Ramesh Ghodke**

Python Developer | React.js | MySQL | Full Stack Web Development

GitHub: https://github.com/sunnyghodke9299-dev

Location: Pune, Maharashtra, India