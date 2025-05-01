# Energiaa

***


### Group Members
***

		Yeshvanth Kumar Domala
		Sushrutha Vishal
        	Jashwanth Reddy
		Achyuth Reddy

***


Energiaa:

Energiaa is an innovative meditation platform that creates personalized meditation experiences using the power of Google Vision API, Google Gemini API, Google Cloud Firestore, and AI personalization models.
By analyzing uploaded or selected images for emotions, scenes, and dominant colors, Energiaa tailors a meditation guide uniquely suited to the user’s mental and emotional state.


***


### 🔥 Key Features


***


📸 Photo Upload and Emotional Categorization:
	•	Users can upload their own images or select from Google Photos.
	•	Each image is analyzed using the Google Vision API to detect:
	•	Facial emotions (Joy, Sorrow, Anger, Surprise)
	•	Scene labels (like Nature, Beaches, Cities, etc.)
	•	Dominant colors.
	•	Based on this data, the system generates a detailed emotional profile.
	•	Emotions, scenes, and color-based moods are used to guide meditation generation.

⸻

🧘 Personalized Meditation Generation:
	•	Using the Google Gemini Pro API, Energiaa generates a unique, 5–7 step meditation personalized based on:
	•	The user’s emotion analysis.
	•	The environmental scene extracted from the image.
	•	The psychology of colors associated with the image.
	•	The AI ensures that meditations are gentle, positive, yoga-inspired, and emotionally supportive.

⸻

🖼️ Google Photos Integration:
	•	Through OAuth2 authentication, users can securely connect to their Google Photos account.
	•	Users can select their favorite photo directly from Google Photos for meditation generation.
	•	This seamless integration makes the experience more personal, authentic, and emotionally rich.

⸻

🔎 Search and Retrieval of Past Meditations:
	•	Past meditation sessions are saved in Google Firestore under each user’s ID.
	•	Users can view previous meditations and reflect on their emotional journey over time.
	•	The system supports quick retrieval and visualization of previously generated meditation content.

⸻

🔐 User Authentication:
	•	Anonymous Sign-In (default for fast onboarding).
	•	Google Sign-In (OAuth2) support for personalized user experience and secure photo access.
	•	Authentication handled securely using Firebase Authentication.

⸻

🔥 Cloud-Native Storage and Scaling:
	•	Meditation data (photo URL, emotions, generated guidance, colors) is stored in Google Firestore.
	•	The platform is deployed on Google App Engine (GAE) for scalability and zero downtime.
	•	All APIs (Google Photos, Vision, Gemini) are secured with environment variables and Firebase security rules.
***



### 🧱 Tech Stack
***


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


### Home page

***
Beautiful landing page with background meditative images and simple call-to-action
![image](https://github.com/user-attachments/assets/5017750a-710b-4eac-99a1-eb077af372a8)
![image](https://github.com/user-attachments/assets/1eeb2388-bdd4-4120-a788-9655b76e2256)


***

### Signin Page

***
Google Authentication page (anonymous login supported)
![image](https://github.com/user-attachments/assets/e0720b57-3225-4696-b948-d2b1cab186cb)

***

### About Page

***

![image](https://github.com/user-attachments/assets/82a79877-388b-447a-aa64-74147c42e26f)
![image](https://github.com/user-attachments/assets/74d72679-c8f5-491e-aef2-ffc74dc4c987)


***
### Dashboard

***
![image](https://github.com/user-attachments/assets/1a93c00b-8aa4-42fa-8d46-9c30e17b6a3e)


***
### Meditation Analysis

***
![image](https://github.com/user-attachments/assets/f2977c76-e212-4676-b938-dc39da8a891b)
![image](https://github.com/user-attachments/assets/1d3ebb0d-4f85-4a8f-a372-d8e29308b34a)
![image](https://github.com/user-attachments/assets/7f1f0f7d-586e-45e4-98f3-1e657634a13e)
![image](https://github.com/user-attachments/assets/ee9fc737-fc4e-43e8-9f6d-3b8f1106284c)
