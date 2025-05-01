# section 1- Google Analytics
We integrated Google Analytics 4 (GA4) into the Energia Web App to track real-time user behavior across both frontend and backend activities. On the frontend, GA4 captures page views, sign-in interactions, and meditation feature usage. On the backend, events like session starts and content-specific actions are logged using the GA4 Measurement Protocol. This gives us a complete picture of how users navigate and interact with the platform.

<h2>1.1 Metric 1: Active Users Overview</h2>
<h3>Visualization (First Screenshot)</h3>
<ul><li>
Active Users (Last 30 Minutes): 1</li>

<li>Active Users (Last 5 Minutes): 1</li>

<li>Page Views: 7 (focused on the Energiaa – AI Meditation SPA page)</li>
</ul>
<h3>Interpretation</h3>
This shows that one live user is currently engaging with the app, actively navigating key sections, especially the meditation page. This small but real activity proves the tracking system is functioning and offers early insights into user interest patterns.
<h3>Limitations<h3>
<ul><li>No breakdown by geographic region or device type.</li>
<li>No segmentation by acquisition source (direct, referral, organic).</li>
<li>Only reflects live snapshot; trends require longer monitoring.</li>
</ul>
<h2>1.2 Metric 2: Event Breakdown</h2>
<h3>Visualization (Second Screenshot)</h3>

<h4>Events Captured:</h4>
<ul>
<li>Page Views → 7</li>
<li>Google Photos Fetch → 2</li>
<li>Created New Meditation → 1</li>
<li>Successful Login → 1</li>
<li>First Visit → 1</li>
<li>Session Start → 1</li>
</ul>

<h3>Interpretation</h3>
These numbers confirm that the app is logging meaningful backend and frontend events, such as logins and meditation creation. It indicates working integrations between user actions and the analytics system.

<h3>Limitations</h3>
<ul><li>
No event attribution to specific users or sessions.</li>

<li>No data on failed attempts or errors unless separately logged.</li>

<li>Lacks breakdown by device or browser.</li></ul>

<h2>1.3 Metric 3: Realtime Page Views</h2>
<h3>Visualization (Third Screenshot)</h3>

<h4>Top Pages in Last 30 Minutes:</h4>
<ul><li>
/meditate → 2 views, 1 active user</li>

<li>/signin → 1 view, 1 active user</li>

<li>/ (homepage) → 1 view, 0 active users</li></ul>

<h3>Interpretation</h3>
This shows which parts of the site are drawing the most engagement right now, with the meditation page clearly leading. It helps highlight feature usage patterns.

<h3>Limitations</h3>
<ul><li>
Does not show page load times or bounce rates.</li>

<li>Cannot determine session flow or drop-off points.</li>

<li>Only displays the last 30 minutes of activity.</li></ul>

![image](https://github.com/user-attachments/assets/4b546742-7658-4391-8e8d-988da6c5aad8)

# section -2 Google Cloud Logging
While not directly shown in these screenshots, backend logs complement Google Analytics by recording structured event data, including timestamps, result types, and user actions. Google Cloud Logging can be used alongside GA4 to capture deeper system-level events, such as API calls, errors, or system performance, which are not visible from frontend analytics alone.

<h3>Example Backend Log:</h3>
<ul><li>
Event → Meditation Created</li>

<li>Timestamp → Recorded on server</li>

<li>Metadata → Includes user ID, image ID, API status</li></ul>
These backend logs enable correlation with frontend analytics and help troubleshoot or optimize performance behind the scenes.


![image](https://github.com/user-attachments/assets/5519b14c-63ea-4512-90f1-78cb47befc80)

# Section 3: Conclusions 
<ul>
<li>The Energia Web App currently shows one active user engaging live.</li>
 <li>Recent activity is concentrated within the last 5 minutes, proving real-time use.</li>
 <li>The /meditate page is the most visited, highlighting its importance to users.</li>
 <li>Successful event tracking captures page views, logins, and meditation actions.</li>
 <li>The data reflects a smooth user flow: home → sign-in → meditation.</li>
 <li>We can clearly see the technical setup is working as intended.</li>
 <li>Although traffic is low, the captured events confirm feature engagement.</li>
 <li>There is no segmented audience data yet, as only one user is active.</li>
 <li>The system logs meaningful backend and frontend interactions effectively.</li>
 <li>Overall, the platform is operational and showing healthy early-stage activity.</li></ul>

![image](https://github.com/user-attachments/assets/befc3553-6804-454f-94bf-7e5e78d7e738)
