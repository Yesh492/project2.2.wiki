# Energiaa: AI-Powered Personalized Meditation Insights from SocialNetwork X
***


# Introduction
***

Energiaa is an AI-powered Single Page Application (SPA) that transforms user images into personalized meditation experiences. By integrating the Google Vision API and Google Gemini AI, the application analyzes photos uploaded or fetched from Pinterest or Google Photos to detect moods, environments, and emotional cues. It then generates tailored meditation techniques, detailed descriptions, and step-by-step guidance based on each user’s current emotional state and environment.

All AI-generated insights are securely stored in Google Firestore, enabling users to revisit recommendations, track mood patterns, and build a personalized wellness archive. Energiaa goes beyond basic photo analysis — it transforms personal visuals into meaningful self-care guidance.

The project is built on a modern tech stack using NodeJS, Express, and ReactJS, deployed on Google Cloud Run for scalability and performance.


# Purpose & Key Features
Energiaa’s mission is to use AI to help users connect their daily life moments to mindful meditation practices. The application will:

Detect objects, nature elements, scenes, and emotions in photos using the Google Vision API.
Use Google Gemini AI to generate personalized meditation techniques, explanations, and step-by-step guidance.
Provide mood-based journal prompts and daily affirmations.
Store meditation histories and insights in Google Firestore for easy retrieval and tracking.
Deliver a smooth, intuitive user experience through a calming ReactJS front-end and NodeJS/Express back-end.
How Google Vision & Gemini AI Will Be Used
The Google Vision API will analyze user photos to detect key visual cues — nature, water, sunsets, crowded settings, or calm faces — and extract objects, emotions, and settings.
This data will feed into Google Gemini AI, prompting it to generate meditation techniques customized to the user's mood, environment, and stress level.
Results will include meditation recommendations, detailed descriptions, and guided steps for practice, along with optional affirmations.
How Results Are Displayed in the Interface
The Energiaa user interface will consist of:

Image Upload & Import Section — Users can upload images or import them via Pinterest/Google Photos.
AI Insights Panel — Displays:
Detected keywords and mood analysis from the Vision API.
Gemini-generated meditation techniques, detailed descriptions, and steps.
Daily affirmations or journal prompts based on mood indicators.
User History Dashboard — Users can revisit analyzed photos, view saved meditation techniques, and track changes in emotional well-being over time.
User Interaction & Data Storage
Users log in via Pinterest or Google Photos, import photos, and initiate AI analysis. Results are displayed and securely stored in Google Firestore, allowing users to return and refine their meditation recommendations or export their personal meditation logs.

# System Architecture:

![image](https://github.com/user-attachments/assets/e0cded17-4eed-44d0-b0c6-334d72fa6c4b)



*Frontend:*  
The frontend component is built using HTML, CSS, JavaScript, and React.js, forming an interactive Single-Page Application (SPA). It focuses on delivering a responsive and engaging user interface, managing client-side interactions, and communicating securely with the backend via HTTPS requests using AJAX or Axios.

*Backend:*  
The backend component is developed using Node.js and Express.js, providing a robust RESTful API layer. It includes defined routes and controllers that handle incoming requests from the frontend, alongside middleware functions for authentication, error handling, logging, and request validation. The backend communicates directly with Google Firestore for data management, handling real-time data storage and retrieval through its document-based NoSQL database structure. Additionally, the backend integrates advanced services through Google APIs, including the Gemini API for generative AI tasks, Google Vision API for image processing and analysis, and Google Cloud Speech-to-Text API for audio transcription, extending the application's functional capabilities.

Both frontend and backend are deployed using Google Cloud App Engine, providing scalability, reliability, and seamless cloud management.

# Mockups:
***


<img width="1058" alt="Screenshot 2025-03-18 at 2 09 59 AM" src="https://github.com/user-attachments/assets/a10c4369-c753-490e-bf21-9be9c2f36b26" />
<img width="783" alt="Screenshot 2025-03-20 at 10 17 41 AM" src="https://github.com/user-attachments/assets/4237865c-8e6d-4be5-9ad9-dc78c5e5895a" />

<img width="1062" alt="Screenshot 2025-03-20 at 10 16 23 AM" src="https://github.com/user-attachments/assets/43395119-47a4-4cc5-b50c-d39f8f506d9f" />
<img width="915" alt="Screenshot 2025-03-20 at 10 18 32 AM" src="https://github.com/user-attachments/assets/16a1a4cf-e82d-4ffb-adb6-423550be29c7" />











What Makes Energiaa Unique?
Energiaa stands out by blending computer vision, generative AI, and mindfulness practices into one unified experience. It transforms everyday visuals into deeply personal wellness suggestions and meditation routines. The application’s ability to provide personalized, dynamic, and scientifically informed meditation guidance — along with tracking historical mood patterns — makes Energiaa a groundbreaking tool for users seeking daily mindfulness rooted in real-life moments.

Next Steps
Set up OAuth authentication and photo import from Pinterest/Google Photos.
Integrate the Google Vision API for content detection.
Craft structured prompts and integrate Google Gemini AI for generating meditation content.
Develop a user-friendly ReactJS front-end UI.
Store results and user data in Google Firestore for history and recall.
Deploy the complete SPA on Google Cloud Run for scalability and performance.
Energiaa will offer an innovative AI-powered mindfulness platform that transforms daily images into actionable meditation practices and emotional insights — empowering users to nurture their mental wellness with each captured moment.

