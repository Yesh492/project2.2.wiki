## Project Description – Energiaa

Energiaa is a full-stack AI-powered Single Page Application (SPA) designed to provide users with personalized, image-driven meditation experiences. By integrating cutting-edge tools like Google Gemini API, Google Photos, Google Cloud Vision, and OpenAI, the platform intelligently analyzes user-uploaded or selected images and generates relaxing meditation content.

The project harnesses cloud-native capabilities (Google App Engine & Firestore) to deliver scalable performance and modern authentication through Google OAuth. It’s structured with a clean separation of frontend and backend, using Node.js, React, Firebase, and Docker for deployment.

⸻

### 📌 Scope of Work

🔐 User Authentication
	•	Google OAuth-based secure login.
	•	OAuth setup uses [Google Identity Services](https://developers.google.com/identity) instead of deprecated gapi.
	•	Session tokens handled securely with Firebase Auth.

🖼️ Image Upload & Integration
	•	Upload local images or choose directly from Google Photos.
	•	Photos are previewed and sent for intelligent analysis.

🧠 AI-Driven Meditation Generation
	•	Google Vision API extracts objects, scenes, and contexts from images.
	•	Gemini API uses image descriptions to generate relaxing meditation scripts.
	•	OpenAI generates witty or reflective captions to enhance the experience.

📊 Analytics Integration
	•	Google Analytics is integrated to monitor:
	•	Page visits
	•	User session durations
	•	Event counts (uploads, generation, login)
	•	Optional backend-based event tracking also enabled through analytics.js.

💾 Firestore Database Integration
	•	Meditation sessions, metadata, and user actions are saved per UID.
	•	Each document stores photo URL, detected tags, meditation script, and timestamps.
	•	Used for past session retrieval and insights.


***
### 🧱 Tech Stack

| Layer              | Technology                                                                 |
|--------------------|----------------------------------------------------------------------------|
| Frontend           | React.js, JavaScript, HTML5, CSS3                                           |
| Backend            | Node.js, Express.js                                                         |
| Authentication     | Google Identity Services (OAuth 2.0)                                        |
| AI/ML APIs         | Google Cloud Vision API, Google Gemini API, OpenAI GPT                      |
| Database           | Google Cloud Firestore                                                     |
| Speech Recognition | Google Cloud Speech-to-Text API                                            |
| Deployment         | Google App Engine (Frontend), Google Cloud Run (Backend via Docker)        |
| DevOps             | Docker, Bash Shell Scripts, Google Cloud CLI (gcloud)                      |
| Analytics          | Google Analytics 4 (GA4), Manual Event Logging via GA API                  |
***
### 🗂️ Major Code Files & Responsibilities

 📦 Backend (project2-backend/)

| File / Folder               | Responsibility                                                                 |
|----------------------------|----------------------------------------------------------------------------------|
| index.js                   | Entry point of Express server. Initializes routing and middlewares.             |
| basic-server.js / simple-server.js | Alternate Express server setups for testing and CORS handling.              |
| routes/firestoreProxy.js   | Handles proxy requests from frontend to Firestore DB securely.                  |
| analytics.js               | Implements Google Analytics backend event tracking using HTTP requests.         |
| update-cors.js             | Dynamically sets CORS rules for backend endpoints.                              |
| test-analytics.js / test-ga.js | Scripts for testing analytics event delivery to GA4.                         |
| deploy-cloudrun.sh         | Shell script to containerize and deploy backend to Google Cloud Run.            |
| Dockerfile                 | Builds a Node.js backend image for Cloud Run deployment.                        |
| .env / gcloud-key.json     | Contains sensitive configs and service account key (excluded in .gitignore).    |


🎨 Frontend (project2-frontend/)

| File / Folder                  | Responsibility                                                                 |
|-------------------------------|----------------------------------------------------------------------------------|
| src/pages/Home.js             | Displays animated homepage with CTA and intro to Energiaa.                      |
| src/pages/SignIn.js           | Handles user login via Google Identity Services.                                |
| src/pages/Meditate.js         | Triggers photo analysis and displays generated meditation steps.                |
| src/components/UploadPhoto.js | Lets users upload images or pick from Google Photos.                            |
| src/components/MeditationDisplay.js | Renders AI-generated meditation content in readable format.            |
| src/services/aiService.js     | Communicates with backend for Gemini/OpenAI-generated content.                  |
| src/services/dataService.js   | Interfaces with Firestore and backend API for history/saving data.             |
| src/firebase.js               | Initializes Firebase SDKs for Firestore and Authentication.                     |
| public/index.html             | Static HTML entry point for the SPA.                                            |
| app.yaml (frontend)           | Defines deployment settings for Google App Engine.                              |
| build/                        | Contains compiled production-ready static files (created by `npm run build`).   |


***

###  🧪 Future Scope
	•	Add AI-based sentiment detection to further personalize meditation tone.
	•	Integrate with YouTube API to fetch meditative music per session.
	•	Gamify user engagement with streaks and mindful rewards.
	•	Enable analytics dashboards using Google Looker or Data Studio.
