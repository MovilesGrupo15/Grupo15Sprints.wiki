## **1. Value proposition**

EcoSnap addresses the critical gap in urban waste management by transforming recycling from a confusing guessing game into an effortless, rewarded experience. Our implemented AI-powered camera scanning feature eliminates uncertainty by instantly identifying waste types and directing users to verified recycling locations, while the comprehensive mapping system with nearby points reduces the friction of finding appropriate disposal sites. The integrated gamification through our rewards system and scan history tracking not only encourages continued engagement but also generates valuable user behavior data that validates our revenue model of context-aware advertising and brand partnerships. By combining seamless user experience with environmental impact measurement through our business intelligence analytics, EcoSnap creates a sustainable ecosystem where users, eco-friendly businesses, and the environment all benefit—making proper recycling accessible, engaging, and profitable while contributing to Bogotá's environmental goals.



## **2. Business Questions to be implemented**
| **ID** | **Implemented by** | **Implemented in** | **Type** | **Question** | **Rationale** |
|--------|--------------------|--------------------|----------|--------------|---------------|
| **6**  | Daniel Gomez| **Analytics Engine** | **Type 2 - Direct User Experience Improvement** | How relevant and unobtrusive do users find the advertisements from associated stores displayed within the app, and do these ads provide value to their recycling or ecologic experience | It is important to know how the users perceive the amount and size of advertisements|
| **7**  | Juan Guillermo Gutiérrez | **Analytics Engine** | **Type 1 - App Telemetry** | What is the average response time for ML waste detection and which factors affect accuracy rates across different lighting conditions? | Understanding detection performance helps optimize the AI model and improve user satisfaction with scanning reliability. |
| **8**  | Juan David Guevara | **Analytics Engine** | Type 2 - Direct User Experience Improvement | How does the scan history feature influence user retention and encourage repeat usage of the recycling functionality? | Tracking user engagement with historical data provides insights into gamification effectiveness and guides feature enhancement decisions. |
| **9**  | Gabriel Dicelis | **Analytics Engine** | **Type 1 - App Telemetry** |How can we convert our aggregated recycling data into simple, actionable insights that truly resonate with users and energize local recycling initiatives? |The application should provide relevant insights through an analytics pipeline to support decision-making in recycling initiatives. |
| **10**  | Juan Nicolas García | **Analytics Engine** | **Type 3 - New/Deprecated Features** | Which recycling point categories generate the most user interactions and should we deprecate less-used point types to streamline the map interface? |Analyzing point interaction data helps prioritize valuable locations and optimize map performance by removing unused features. |

## **3. Micro-optimization strategies**}
### Kotlin

The three implemented micro-optimization strategies for Kotlin address the main memory bottlenecks identified by the profiler. The first strategy optimizes the image capture system in CameraScanScreen.kt through smart resource management, implementing ByteArray pooling and controlling concurrent captures to avoid ImageProxy memory leaks. The second strategy improves HomeViewModel.kt by limiting the infinite accumulation of offers and adding TTL and smart refresh mechanisms to prevent uncontrolled growth of String and TypeAdapter objects. The third strategy transforms InMemoryCache.kt from a simple LRU cache into a memory-aware cache that calculates the real size of objects (Bitmaps, Strings, Collections) and avoids storing them if they exceed predefined memory limits, thus controlling the accumulation of heavy objects in the heap.

Key momnts before implementing strategies...

Home Screen Loading:
![image](https://github.com/user-attachments/assets/a8a88390-4dee-4ccf-a202-ed546415bd8f)

Recycling Points Loading:
![image](https://github.com/user-attachments/assets/d5e17310-2009-4449-9a2d-a9b15ed23570)

Recycling Guides Loading:
![image](https://github.com/user-attachments/assets/2239278e-c48d-40d3-8910-c0781ba8eb1a)



Implemented Strategies...

![image](https://github.com/user-attachments/assets/449ee53d-e46f-40d7-b005-27baa37a9a18)
This code implements a reusable ByteArray pool to avoid allocating new arrays for every image capture. The getPooledByteArray() method reuses existing arrays from the pool, and returnToPool() returns them for future reuse. The finally block ensures the ImageProxy is always closed, preventing critical memory leaks. The pendingCaptures counter limits concurrent captures to a maximum of 3, avoiding memory overload.




![image](https://github.com/user-attachments/assets/8e534211-bf2d-4320-9491-358536d52a4b)
This code prevents the infinite accumulation of offers that previously caused memory leaks. It first removes duplicates by checking for existing offers with the same ID, then adds the new offer at the beginning. The critical part is currentOffers.take(maxOffers), which limits the number of offers to a maximum of 20, discarding the oldest ones. The lastRefreshTime implements a TTL mechanism to avoid unnecessary reloads, reducing the creation of TypeAdapter and String objects.


![image](https://github.com/user-attachments/assets/a57ecc34-e767-4dcb-96ff-2252918e2bea)
This code transforms the cache from a simple entry count tracker into a memory-aware system. calculateSize() computes the real byte size of different object types: Strings (2 bytes per character), Bitmaps (4 bytes per pixel), and Collections (with estimated content size). In put(), before adding an object, it checks whether it exceeds the memory limit (default is 8MB) and rejects objects that are too large. evictToMakeSpace() removes LRU items until enough space is available, effectively controlling total memory usage instead of just the number of entries.


Key momnts after implementing strategies...

Home Screen Loading:
![image](https://github.com/user-attachments/assets/9a385799-f33f-4ee9-9b8d-4598eecf6cee)

Recycling Points Loading:
![image](https://github.com/user-attachments/assets/a2875590-b01f-4463-8ccc-5448046c3c9b)

Recycling Guides Loading:
![image](https://github.com/user-attachments/assets/3b39eccc-9003-4f6e-a067-69900d3cfeb3)


App Performance Comparison

![image](https://github.com/user-attachments/assets/2066b61d-8b9c-4c01-900e-2258fe7bdea0)

![image](https://github.com/user-attachments/assets/b5221507-2ef2-460f-a51a-683fcc081e18)





### Flutter 
Map feature

We implemented a micro-optimization in the MapMediator by avoiding unnecessary operations during the filtering of recycling points, which reduces per-frame workload and improves the app’s responsiveness when applying filters. Additionally, we removed unused dependencies and avoided redundant use of local storage libraries, which contributed to a reduction in the final APK size. These improvements resulted in smoother loading of recycling points and lower resource usage, while preserving the full functionality of the application.

Before
![imagen](https://github.com/user-attachments/assets/7d13f58c-bad9-4e65-af82-8178388932f9)
![imagen](https://github.com/user-attachments/assets/0fc356cd-daa2-471e-baa3-56ab171064a7)

After
![imagen](https://github.com/user-attachments/assets/82604de1-d000-4f79-bc9d-80691eb06234)
![imagen](https://github.com/user-attachments/assets/a97bf14e-74af-4702-8a68-ccb91071247b)


Camera feature 

1. Reduce camera resolution (ResolutionPreset.medium)
Why implement it:
We are currently using ResolutionPreset.high, which produces large image files, increases CPU and RAM usage, and can slow down the capture process—especially on mid-range or low-end devices. Switching to ResolutionPreset.medium provides sufficient visual quality for purposes like analyzing waste or displaying previews, while significantly lowering processing demands. This results in faster picture capture and better overall app performance.

2. Extract the capture button into its own StatelessWidget
Why implement it:
Right now, the capture button lives inside the main build() method of CameraView. This means any state change (like _isInitialized) triggers a rebuild of the entire widget tree—including the button, even though it doesn't need to change. By moving the button into a separate widget, you isolate it from unnecessary rebuilds. This lightens the render workload, improves UI responsiveness, and reduces battery consumption—especially in UI-heavy screens.

Home Page 

One key optimization for improving performance in HomeView is to extract the coupon card from the ListView.builder into its own StatelessWidget. Currently, each card is built inline, which means that on any rebuild all the coupon cards are recreated. By separating the card into a reusable widget, Flutter can avoid unnecessary rebuilds and better manage widget identity and rendering. This not only enhances scroll performance but also results in cleaner, more maintainable code and allows for the use of const constructors, further optimizing rendering.

## **4. List of features**
| **ID** | **Name**              | **Implemented by**          | **Type**                                                                                             | **Screenshot**                                                                                                                                           |
|--------|-----------------------|------------------------------|--------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------|
| **1**  | Camera Scan (Flutter) | Gabriel Dicelis Ramos        | A: Phone Sensor in the camera, B: User Experience in waste recognition accuracy, D: Smart Feature in AI implementation, F: External Service (AI training data) | ![Camera Scan](https://github.com/user-attachments/assets/0d34d427-d357-4ef1-a67c-e68ba26a149e) |
| **2**  | Scan History View | Juan David Guevara | A: Phone Sensor in local storage, B: User Experience in engagement tracking, D: Smart Feature in data persistence | *(Optional)*                                                                                                                                             |
| **3**  | User Statistics Dashboard | Juan Guillermo Gutiérrez     | A: Phone Sensor in analytics collection, B: User Experience in gamification, F: External Service in data visualization  | *(Optional)*                                                                                                                                             |
| **4**  | Recycling Point Details | Nicolás García               | B: User Experience in information display, D: Smart Feature in location services integration  | *(Optional)*                                                                                                                                             |
| **5**  | *(Pending)*           | Daniel Gómez Rey             | *(Pending)*                                                                                           | *(Optional)*                                                                                                                                             |


## **5. Eventual connectivity strategies**
Flutter:

We designed the route history view to function offline by loading data from local storage when no connection is available. A red banner notifies users that they’re viewing cached data.

kotlin 
Offline-first architecture caches essential recycling point data and scan history locally using SharedPreferences, enabling core functionality when network is unavailable while queuing sync operations for later connectivity restoration.

## **6. Local storage strategies**
Flutter:

Map feature:

We used SharedPreferences to store each route visited locally as a JSON-encoded list. This allows persistent access to route history across app sessions, even without an internet connection.

Camera feature:

To enhance the functionality and reliability of the camera feature, local storage can be used to persist both the captured images and their related metadata. When a user takes a photo, the image file can be moved to a permanent directory using Flutter’s file system utilities. Alongside this, key metadata such as the file path, capture timestamp, and user confirmation status can be saved using Hive, a lightweight NoSQL database well-suited for Flutter apps. This approach enables the app to maintain a history of scans, work offline by queuing data for later upload, and offer a smoother user experience by retaining data across sessions or interruptions.


Kotlin 
Scan History feature uses SharedPreferences with JSON serialization to persist scan metadata including timestamps, detected types, and confidence scores, maintaining user engagement data across app sessions while implementing size limits to prevent storage bloat.

## **7. Multithreading strategies**
Flutter:

We used the compute() function when parsing large JSON route data to offload heavy computation from the main UI thread. This prevents UI jank and keeps navigation interactions smooth.

kotlin 
Camera scanning utilizes separate threads for image capture, ML processing, and UI updates to maintain responsive user experience, while map rendering processes recycling points in background threads with intelligent batching to prevent interface freezing.

## **8. Caching strategies**

kotlin 
Memory-aware LRU cache manages recycling point data and images with automatic size calculation and TTL expiration, optimizing performance while controlling memory usage through intelligent eviction of least-used content.

## **9. Ethics video**
https://drive.google.com/file/d/1TGvCr6Wu21SdCHJioRd_88sY5tDHqJ3f/view?usp=sharing
