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


The Mediator Pattern for the Home Map (implemented in Flutter) is used for managing map functionality as it reduces coupling between components such as filters, location, and points of interest. By centralizing communication through the Mediator, it simplifies state management and allows for easier addition of new features, such as filters. This approach enhances modularity, making the map component more scalable and maintainable within the Flutter application.
![imagen](https://github.com/user-attachments/assets/7e08f579-4e88-4134-a687-936b57c62e23)
- The MapMediator acts as the central coordinator.
- The UI (MapView) sends requests to the mediator, for example: "fetch my location" or "load recycling points"
- The mediator handles these requests by contacting the Location Service and the Recycling Repository.
- Once the data is ready, the mediator notifies the UI via ChangeNotifier, triggering a UI update.



The MVVM Pattern for Login (implemented in Flutter) is well suited for handling authentication as it clearly separates the UI (View) from the business logic (ViewModel). This structure enables efficient bidirectional data binding, ensuring seamless synchronization between the interface and underlying logic. Additionally, it simplifies unit testing by isolating business logic and effectively manages UI states throughout the login process, improving maintainability and scalability.
![image](https://github.com/user-attachments/assets/cac00c1a-406c-4574-87ce-b8df63744dca)



The Factory Pattern for Recycling Point Search (implemented in Kotlin) is used for managing different search types in an efficient way. It allows the creation of search handlers based on the waste type that the scanner can classify, allowing object creation logic to simplify the client code. This approach enhances scalability, making it easy to add new search types in the future while maintaining a consistent interface across all search implementations.
![image](https://github.com/user-attachments/assets/3a3d9e03-cfc3-489a-8555-9e201a3bfeb7)



The Publish-Subscriber Pattern for Camera Identification (implemented in Kotlin) is well suited for handling image capture and processing efficiently. It decouples image capture from processing, allowing multiple components such as the image processor, UI updates, and recycling suggestions to react to a single event. This pattern makes it easy to add new subscribers without modifying existing code and is ideal for asynchronous operations, ensuring smooth image processing and a responsive user experience.
![image](https://github.com/user-attachments/assets/877a484b-93b8-44e8-b2be-c2408d12011f)



The Observer Pattern for Frontend-Backend Connection (implemented in Kotlin) is ideal for ensuring seamless communication between the user interface and backend. It keeps the frontend components synchronized with backend data, enabling real-time updates when changes occur. By decoupling the backend from the UI components, it enhances modularity and maintainability. This pattern also simplifies data update management across the entire application, ensuring a smooth and responsive user experience.
![image](https://github.com/user-attachments/assets/0ca4032b-2a27-4b8e-a569-c789f72c5b0e)



The Integrated Architecture provides a comprehensive view of how all design patterns fit within the MVC framework. It clarifies interactions between subsystems, ensuring a structured and modular approach. By maintaining a clear separation of responsibilities, it enhances scalability and maintainability. Additionally, this architecture facilitates understanding of how different design patterns collaborate to optimize system functionality.
![image](https://github.com/user-attachments/assets/72b924e0-cb03-405d-98eb-b17b2af0f241)



The Sequence Diagram for Waste Identification provides a detailed visualization of the entire identification process. It demonstrates how the Publish-Subscriber and Factory patterns interact to ensure modularity and efficiency. The diagram clarifies the communication flow between the frontend, backend, and machine learning service, ensuring a structured and scalable implementation. Additionally, it offers a user-centric perspective, illustrating how the system responds dynamically to user inputs.
![image](https://github.com/user-attachments/assets/5bcdac69-3f5a-4977-b184-59d320989ad7)






## **4. Implemented Features**
| **ID** | **Name** | **Implemented by** | **Type** | **Screenshot** |
|--------|----------|--------------------|----------|----------------|
| **1** | **Login Authentication (MVVM in Flutter)** | **Gabriel Dicelis Ramos** | E: User Authentification in the login page implemented restrictions, F: External Service in Firebase Authetication |![image](https://github.com/user-attachments/assets/805e5545-3b31-4f2d-a69e-5bcbfc5d63cc)|
| **2** | **App Home Page (Observer in Kotlin)** | **Juan David Guevara** | **C: Context Aware when updating changes in backend** |![image](https://github.com/user-attachments/assets/bb6e7fa3-bc73-408b-a24c-dbc8057bcfd4)|
| **3** | **Near Recycling Points (Factory in Kotlin)** | **Juan Guillermo Gutiérrez** | **A: Phone Sensor in the GPS, B: User Experience in the map navigability, F: External Service in the digital map used** |![image](https://github.com/user-attachments/assets/8879634c-f3cc-48dc-8aa1-26dfff9fa632)|
| **4** | **Camera Scanner (Pub-Sub in Kotlin)** | **Nicolás García** | **A: Phone Sensor in the camera, B: User Experience in the waste recognition accuracy, D: Smart Feature in AI implementation, F: External Service in the training data for the AI** |![image](https://github.com/user-attachments/assets/fc1a4567-caf8-4d19-bf93-f348e404b38f)|
| **5** | **Near Recycling Points (Mediator in Flutter)** | **Daniel Gómez Rey** | **A: Location sensor, B: User Experience in the map navigability, F: External service (OpenStreetMap)** |![imagen](https://github.com/user-attachments/assets/b2ee489a-ec3d-4450-ad9e-bd4cb976b67c)|










## **5. Ethics video**
https://drive.google.com/file/d/1lO93RA7ZkuFZiHCxENVfGQhZBj4qLb04/view?usp=sharing
