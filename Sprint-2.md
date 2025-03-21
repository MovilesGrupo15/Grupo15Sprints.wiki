## **1. Business Questions to be implemented**
| **ID** | **Implemented in**      | **Type**                                      | **Question**                                                                 | **Rationale**                                                                                                                       |
|--------|-------------------------|-----------------------------------------------|-----------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------|
| **1**  | **Analytics Engine**     | **Type 1 - App's Telemetry**                 | What are the peak days and times of app usage in Bogotá?                     | Understanding user activity helps in optimizing server load, scheduling notifications, and planning marketing campaigns. It also helps predict demand for recycling services. |
| **2**  | **Analytics Engine**     | **Type 2 - Direct User Experience Improvement** | How accurately does the app's real-time image recognition identify common recyclable materials? | AI model performance is critical for user trust. Tracking accuracy allows for continuous improvements, reducing misclassification errors, and refining AI training data. |
| **3**  | **Analytics Engine**     | **Type 2 - Direct User Experience Improvement** | How up-to-date and accurate do users find the information provided within the app regarding recycling point locations, accepted materials, and any temporary closures or disruptions? | Recycling point data must remain reliable. If users report outdated or incorrect info, we can improve crowdsourcing updates and collaborate with recycling centers. |
| **4**  | **Analytics Engine**     | **Type 3 - Features Analysis**               | What percentage of users are actively utilizing the real-time image recognition feature for waste identification, as opposed to directly uploading an image or searching the map to find recycling points? | Helps measure engagement with the AI scanner vs. manual input. If adoption is low, we may need UX improvements, onboarding tutorials, or incentives. |
| **5**  | **Analytics Engine**     | **Type 3 - Features Analysis**               | What is the distribution of recycled material types based on picture scans, and are there any material types that are significantly underrepresented? | Identifying underrepresented materials allows us to improve awareness campaigns, enhance AI detection, and provide incentives for recycling specific waste types. |



## **2. Analytics Pipeline**
![imagen](https://github.com/user-attachments/assets/baef4a6f-0eb1-4356-9b35-ce32d337787a)

Above is the EcoSnap Analytics Pipeline, designed to efficiently collect, process, and analyze data while ensuring scalability and real time insights. Each layer was chosen based on the app’s functionalities, technology compatibility, and performance requirements.

For the data source layer, the pipeline collects structured and unstructured data from the EcoSnap mobile app, GPS location tracking, AI scanner logs, and external recycling APIs. This combination allows us to capture user behavior, material classification accuracy, and recycling center information.

The ingestion & integration layer relies on Firebase Analytics, REST API, and Pub/Sub messaging to efficiently transmit real-time and batch data to storage. This ensures that high-frequency events, such as AI scanner interactions and user feedback, are handled asynchronously without overloading the system.

For storage, we use Google BigQuery for structured data, Firebase Firestore for real-time app data, and Google Cloud Storage for image files. This hybrid approach allows fast querying for analytics while supporting AI training with image data.

In the processing & computation layer, we employ Apache Spark for batch analytics and Apache Flink for real-time event processing. This enables us to track feature adoption rates, AI scanner performance, and peak usage patterns. Additionally, an AI model feedback loop ensures continuous learning by refining waste classification based on real-world user interactions.

Lastly, in the presentation layer, we utilize Power BI and Google Data Studio for dashboard visualizations, providing insights on user engagement, material recycling trends, and system performance. Additionally, in-app notifications inform users about personalized recycling tips and feature usage updates.


## **3. Architectural Design**

The General MVC Architecture is ideal for this application as it ensures a clear separation between business logic (Model) and presentation (View), with the Controller acting as an intermediary to handle user requests. This structure allows the five team members to work in parallel on specific components, improving development efficiency. Additionally, it supports the integration of multiple design patterns in different modules, enhancing scalability and maintainability.
![image](https://github.com/user-attachments/assets/9e050d1b-d94a-4937-9889-13d8513768f1)







## **4. Implemented Features**