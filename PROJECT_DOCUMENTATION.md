# JobMate AI – Project Documentation

## 1. Project Introduction

JobMate AI is an AI-powered career development platform that helps job seekers improve their professional skills and career opportunities.

The platform combines modern web technologies, database management, and Google Gemini AI to provide resume analysis, job discovery, career guidance, and interview preparation.

## 2. Problem Statement

Job seekers often face difficulties identifying suitable job opportunities, understanding skill gaps, improving their resumes, and preparing for interviews.

JobMate AI aims to bring these career development activities together in one platform with AI-powered assistance.

## 3. Project Objectives

- Provide AI-powered resume analysis.
- Help users discover relevant job opportunities.
- Identify skills that need improvement.
- Generate personalized career roadmaps.
- Provide an interactive interview practice experience.
- Track interview performance and feedback.
- Provide administrative tools for managing the platform.

## 4. System Architecture

The application follows a frontend-backend-database architecture.

**Frontend Layer**
- Built using React.js.
- Provides the user interface.
- Handles navigation, forms, dashboards, and user interactions.
- Communicates with the backend APIs.

**Backend Layer**
- Built using Python and Flask.
- Handles application logic and API requests.
- Manages authentication and authorization.
- Connects the application with MySQL and Gemini AI.

**Database Layer**
- Uses MySQL to store application data.
- Supports user, job, application, and interview-related data.

**AI Layer**
- Uses Google Gemini AI for resume analysis, career roadmap generation, and interview answer evaluation.

## 5. Main Modules

### 5.1 User Authentication
Provides user registration and login using JWT-based authentication.

### 5.2 Job Management
Allows users to explore available jobs, save interesting opportunities, and submit applications.

### 5.3 Resume Analyzer
Allows users to upload resumes in PDF or DOCX format. The backend extracts resume content and uses AI to generate analysis and improvement suggestions.

### 5.4 Skill Gap Analysis
Helps users understand their existing skills and identify areas where additional learning may be required.

### 5.5 Career Roadmap
Uses AI to generate personalized career development guidance based on the user's career goals and skills.

### 5.6 Interview Practice
Provides role-based interview questions and evaluates submitted answers using AI.

### 5.7 Interview History
Stores interview attempts and allows users to review scores, feedback, strengths, and improvement suggestions.

### 5.8 User Dashboard
Provides access to user-related activities, profile information, saved jobs, applications, and career tools.

### 5.9 Admin Dashboard
Allows administrators to manage users, jobs, applications, and interview analytics. Admin interview records can also be reviewed.

## 6. Technology Stack

| Layer | Technologies |
|---|---|
| Frontend | React.js, JavaScript, HTML5, CSS3 |
| Build Tool | Vite |
| Routing | React Router DOM |
| Backend | Python, Flask |
| Database | MySQL |
| AI Integration | Google Gemini AI |
| Authentication | JWT |
| API Communication | HTTP/REST |
| Development Tools | VS Code, MySQL Workbench, Postman, Git |

## 7. Database Design

The application uses MySQL with the database name `jobmate_ai`.

The database supports user accounts, job information, applications, saved jobs, and interview-related records.

### Interview Attempts Table

The `interview_attempts` table stores interview practice records.

| Field | Description |
|---|---|
| id | Unique interview attempt ID |
| user_id | Associated user ID |
| target_role | Interview role |
| question | Interview question |
| answer | User's submitted answer |
| score | AI evaluation score |
| evaluation | Detailed evaluation stored as JSON |
| created_at | Record creation timestamp |

The table uses a primary key and an index on user ID and creation date.

## 8. Application Workflows

### Resume Analysis Workflow

1. User logs into the application.
2. User uploads a PDF or DOCX resume.
3. Backend extracts the resume text.
4. Extracted content is processed using Gemini AI.
5. AI returns resume analysis and suggestions.
6. Results are displayed to the user.

### Interview Practice Workflow

1. User selects an interview role.
2. Application provides an interview question.
3. User submits an answer.
4. Backend sends the answer for AI evaluation.
5. AI generates feedback and a score.
6. Interview attempt is stored in MySQL.
7. User can view the result in Interview History.

### Career Roadmap Workflow

1. User provides career-related information.
2. Backend processes the request.
3. Gemini AI generates a personalized roadmap.
4. Roadmap information is returned and saved for the user.

## 9. Security and Authentication

The application uses JWT-based authentication to manage authenticated user access.

Environment variables are used to store sensitive configuration such as:
- Gemini API key.
- MySQL credentials.
- JWT secret key.

Administrative APIs apply admin authorization checks. Secret configuration files must not be committed to the public GitHub repository.

## 10. Testing

The following areas have been functionally tested during development:

- User registration and login.
- Job browsing, saving, and applications.
- Resume upload and analysis.
- Career roadmap generation.
- Interview question evaluation.
- Interview history and performance records.
- Admin dashboard and interview analytics.
- Responsive navigation and page layouts.

## 11. Future Scope

- More advanced resume scoring.
- Improved job recommendation algorithms.
- Additional interview roles and difficulty levels.
- Enhanced career analytics.
- More personalized learning recommendations.
- Additional AI-powered career tools.

## 12. Conclusion

JobMate AI provides an integrated platform for career development by combining React.js, Python Flask, MySQL, and Google Gemini AI.

It helps job seekers analyze their resumes, explore job opportunities, identify skill gaps, prepare for interviews, and plan their professional growth through a single application.

---

**Project Name:** JobMate AI  
**Project Domain:** Artificial Intelligence / Career Development  
**Frontend:** React.js  
**Backend:** Python Flask  
**Database:** MySQL  
**AI Technology:** Google Gemini AI  
**Developer:** Sunny Ramesh Ghodke