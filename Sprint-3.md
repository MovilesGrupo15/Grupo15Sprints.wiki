## **1. Eventual Connectivity Scenarios**

### Kotlin:
We have implemented a hybrid connectivity model that combines online data fetching with local storage mechanisms. The application prioritizes fresh data from the server when available but falls back to cached data during network outages. This approach is evident in the recycling points feature, where the app attempts to fetch the latest points of interest from the server while maintaining a local copy for offline access.
For authentication, we've implemented anonymous login capabilities, allowing users to access core functionality even without a persistent connection. The app clearly communicates connection status to users through visual indicators in both the map interface by showing "Offline Mode" and the camera functionality, where connection status is prominently displayed.

Scenario 1: Full Connectivity
When fully connected, the application fetches real-time data from the server, displaying the most up-to-date recycling points on the map. The UI operates in regular mode with no connectivity warnings.

Scenario 2: Intermittent Connectivity
During temporary connection loss, the application transparently switches to cached data, displaying an "Offline Mode" indicator and a refresh button. When connectivity is restored, users can manually trigger a refresh to update the displayed information.

Scenario 3: No Connectivity (First Launch)
If a user launches the application for the first time without network connectivity, appropriate error messages are displayed with guidance on connectivity requirements for initial setup.

Scenario 4: No Connectivity (Subsequent Use)
For users who have previously used the application, core functionality remains available through cached data, with clear indicators about offline operation. The map displays previously downloaded recycling points prioritized by proximity to the user's last known location.

### Flutter 
We have implemented a hybrid connectivity model that combines online data fetching with local caching mechanisms.
The application prioritizes fresh data from Firebase Firestore and Storage when available but falls back to cached data during network outages.
This approach is evident in the coupons feature, where the app attempts to fetch the latest offers from the server while maintaining cached images locally for offline access.
For authentication, we've implemented persistent session capabilities, allowing users to remain logged in even without a network connection.

Scenario 1: Full Connectivity
When fully connected, the application fetches real-time data from the server, displaying the most up-to-date coupons and allowing seamless navigation to the map view.

Scenario 2: Intermittent Connectivity
During temporary connection loss, the application transparently switches to cached images and previously loaded coupons.
An "Offline Mode" banner is displayed at the top of the screen.
Users can continue using the app without interruption, and upon restoring connectivity, data can be refreshed manually or automatically.

Scenario 3: No Connectivity (First Launch)
If a user launches the application for the first time without network connectivity, appropriate error messages are displayed, guiding users to establish a connection for initial data synchronization.
Map functionality and real-time data fetching are restricted until the first online setup is completed.

Scenario 4: No Connectivity (Subsequent Use)
For users who have previously used the application, core functionality remains available through cached coupons and images.
The app displays clear "Offline Mode" indicators, while navigation to features like the map remains enabled.
Cached coupons are prioritized to maintain a smooth user experience.

Regarding the map feature:
| Scenario | Description | Behavior Implemented |
|:---|:---|:---|
| **Opening the map without internet** | When the user opens the main map and has no internet. | The app loads locally cached recycling points and displays a message. |
| **Opening a recycling point detail without internet** | When the user taps on a recycling point but has no internet. | A dedicated offline page appears, with  options to return to the map, or send feedback of that point. |
| **Trying to calculate a route (navigation) without internet** | When the user tries to navigate to a point but has no internet or server connection fails. | A friendly error page is shown with 3 options: Retry route calculation, Open in Google Maps, Return to map. |
| **Losing connection after opening a recycling point detail** | The user enters a point with internet, but loses connection while browsing. | The navigation button disables, but the feedback button remains available. |
| **Recovering connection after entering detail without internet** | After entering a recycling point with no internet, the connection comes back. | The app automatically reloads the full point details. |


## **2. Business Questions to be implemented**
| **ID** | **Implemented by** | **Implemented in** | **Type** | **Question** | **Rationale** |
|--------|--------------------|--------------------|----------|--------------|---------------|
| **6**  | Daniel | **Analytics Engine** | **Type 2 - Direct User Experience Improvement** | How clearly and effective does the app direct users to the nearest appropriate recycling points for the identified material? | When dealing with multiple kind of materials, the application must provide the most effective places or combinations to allow the user to recycle in the best possible way. |
| **7**  | Juan Guillermo Gutiérrez | **Analytics Engine** | **Type #3 - New/deprecated Features** | How can we implement a comprenhensive, searchable recycling guide section with the app to educate users on proper waste disposal practices? | When the user is not sure about the methods they can use to dispose of waste, the application must provide a propper guide to solve their doubts. |
| **8**  | Juan David Guevara | **Analytics Engine** | **Type #1 - App Telemetry** | What are the most common sequences of future usage withing a typical usser session? | Understanding the most common usage sequences helps optimize the user experience by anticipating user needs, streamlining navigation, and identifying opportunities for personalization or feature prioritization. |
| **9**  | Gabriel Dicelis | **Analytics Engine** | **Type 4 - Aggregated data insights** | How can we convert our aggregated recycling data into simple, actionable insights that truly resonate with users and energize local recycling initiatives? | The application should provide relevant insights through an analytics pipeline to support decision-making in recycling initiatives. |
| **10**  | Juan Nicolas García | **Analytics Engine** | **Type #5 - Benefits from the data and telemetry (NEW)** | Which device models and OS versions are used most often, and how does scan latency vary across them? | Tracking scan latency by device model and OS helps identify hardware and software combinations needing performance fixes. Knowing which device models and OS versions our users prefer lets marketing and partnerships teams target campaigns and develop optimizations for key segments. |


## **3. Multi-threading/Concurrency Strategies**
### Kotlin:
We employ a comprehensive multithreading architecture to maintain responsive user experiences across all application functions. The camera functionality operates on a three-thread system (photo capture, backend communication, and UI rendering), while map rendering processes marker loading in the background with intelligent limiting to prevent UI freezing. All network operations leverage Kotlin Coroutines for background processing, and storage operations run asynchronously to keep the main thread unblocked, resulting in smooth performance even during resource-intensive tasks like data serialization and location processing.

### Flutter:
To improve app responsiveness and avoid blocking the main UI thread during heavy operations, we applied multithreading using Flutter's compute() function. Specifically, when the app fetches and parses the recycling points list from the backend, the JSON parsing is offloaded to a separate isolate via compute(). This ensures that even when loading large datasets, the UI remains smooth and reactive for the user. The concurrency is automatically triggered when calling getRecyclingPoints(), which delegates the heavy JSON decoding to a background isolate. This prevents UI freezes and improves perceived performance, especially under slower networks or large responses.

## **4. Local Storage Managing Strategies**
### Flutter:
The app uses Hive to locally store detailed information about recycling points, including their name, location, type of waste, and operating hours. This information is saved permanently on the device, allowing the app to access and display it even without an internet connection. Local storage ensures that users always have access to important point data without relying on a network connection.

### Kotlin:
Our local storage implementation utilizes SharedPreferences with Gson JSON serialization to efficiently cache recycling point data for offline access. The system selectively stores only essential information while implementing proximity-based prioritization algorithms that display the most relevant nearby points even without connectivity. This approach ensures persistent data across application sessions with transparent communication to users through clear "Offline Mode" indicators, balancing minimal storage footprint with maximized offline functionality.

## **5. Caching Strategies**
### Flutter:
The app implements caching by automatically fetching all recycling points from the server every time the app detects an available internet connection at startup or refresh. This data is then saved locally to be reused in future sessions. This caching approach reduces loading times, minimizes unnecessary API calls, and ensures that users can quickly view points even when temporarily offline.
We also utilize CachedNetworkImage for automatic disk caching of images and leverages Firebase Authentication's built-in session persistence to maintain user authentication state.
The system selectively caches essential visual assets (coupon images) while relying on dynamic in-memory data handling during runtime to minimize storage overhead.
Persistent login sessions and locally cached images ensure a consistent experience across application sessions, even when offline.

### Kotlin: 
LRU cache was selected because it ensures a fixed size memory store that automatically drops the least recently used entries when new data arrives, so recently accessed information is always ready but memory remains under control. Embedding the cache in the repository lets all data requests take advantage of performance gains without any extra work in the UI. The implementation uses only standard library primitives and simple synchronization, delivering a safe and lightweight way to improve response times while respecting mobile device constraints.

## **6. Implemented Features**
| **ID** | **Name** | **Implemented by** | **Type** | **Screenshot** |
|--------|----------|--------------------|----------|----------------|
| **1** | **Login Authentication (MVVM in Flutter)** | **Gabriel Dicelis Ramos** | E: User Authentification in the login page implemented restrictions, F: External Service in Firebase Authetication |![image](https://github.com/user-attachments/assets/805e5545-3b31-4f2d-a69e-5bcbfc5d63cc)|
| **2** | **App Home Page (Observer in Kotlin)** | **Juan David Guevara** | **C: Context Aware when updating changes in backend** |![image](https://github.com/user-attachments/assets/bb6e7fa3-bc73-408b-a24c-dbc8057bcfd4)|
| **3** | **Near Recycling Points (Factory in Kotlin)** | **Juan Guillermo Gutiérrez** | **A: Phone Sensor in the GPS, B: User Experience in the map navigability, F: External Service in the digital map used** |![image](https://github.com/user-attachments/assets/8879634c-f3cc-48dc-8aa1-26dfff9fa632)|
| **4** | **Camera Scanner (Pub-Sub in Kotlin)** | **Nicolás García** | **A: Phone Sensor in the camera, B: User Experience in the waste recognition accuracy, D: Smart Feature in AI implementation, F: External Service in the training data for the AI** |![image](https://github.com/user-attachments/assets/fc1a4567-caf8-4d19-bf93-f348e404b38f)|
| **5** | **Near Recycling Points (Mediator in Flutter)** | **Daniel Gómez Rey** | **A: Location sensor, B: User Experience in the map navigability, F: External service (OpenStreetMap)** |![imagen](https://github.com/user-attachments/assets/b2ee489a-ec3d-4450-ad9e-bd4cb976b67c)|

## **7. Ethics video**
https://drive.google.com/file/d/1EK5Dk3jEwXybMoIrboxQ3woq2yI9YkNI/view?usp=sharing