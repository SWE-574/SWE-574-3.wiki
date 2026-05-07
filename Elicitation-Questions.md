> Archived: customer elicitation Q&A from February 2026. Most items are now resolved in the SRS or Meeting Notes; kept here for traceability.

### 1. Connectivity and Accessibility

* **1.** What specific fallback data, such as cached event details or offline QR codes, must remain accessible when the user has no internet connection?
* **2.** Should the system provide a **Send to Calendar** feature that syncs event data directly with the device's native calendar app?
* **3.** Should the **Maps** integration function as an embedded in-app view or as a direct hand-off to external navigation like Google or Apple Maps?
* **4.** Should the system provide a **Send to XXX (social media or IM)** feature that sends information about offer/post (or achievements etc.). If so, what specific data should be included when sharing an offer to external platforms like WhatsApp?

### 2. Business Logic and Algorithms 

* **5.** How should the "offer" voting mechanism for groups to be structured, how posting an offer as a group works?
* **6.** Which specific triggers like proximity to a hot event etc. should initiate a push notification?
* **7.** How offer ranking should work, should the weight be higher for the number of active participants or the remaining time until expiration, how new users should be integrated to the ranking, can you provide a preference list?
* **8.** How should the lifecycle of short-term flash events be managed?

### 3. Technical and Administrative Requirements

* **9.** What is the step-by-step digital handshake process required to officially link a user’s presence to a specific event?
* **10.** For **Task Completion** proof, which technical method is most viable among a unique QR code scan, an NFC tap, or a combination of GPS and device verification?
* **11.** Is Apple/Google **SSO** integration considered a functional requirement for the mobile app to reduce onboarding friction?
* **12.** Should the administrative management of offers and users be handled via an in-app admin mode or a dedicated external web-based dashboard?