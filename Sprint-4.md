## **1. Value proposition**

## **2. Business Questions to be implemented**
| **ID** | **Implemented by** | **Implemented in** | **Type** | **Question** | **Rationale** |
|--------|--------------------|--------------------|----------|--------------|---------------|
| **6**  | Daniel Gomez| **Analytics Engine** | **Type 2 - Direct User Experience Improvement** | How relevant and unobtrusive do users find the advertisements from associated stores displayed within the app, and do these ads provide value to their recycling or ecologic experience | |
| **7**  | Juan Guillermo Gutiérrez | **Analytics Engine** | **Type #** |  |  |
| **8**  | Juan David Guevara | **Analytics Engine** | **Type #** |  |  |
| **9**  | Gabriel Dicelis | **Analytics Engine** | **Type #** |How can we convert our aggregated recycling data into simple, actionable insights that truly resonate with users and energize local recycling initiatives? |The application should provide relevant insights through an analytics pipeline to support decision-making in recycling initiatives. |
| **10**  | Juan Nicolas García | **Analytics Engine** | **Type #** |  | |

## **3. Micro-optimization strategies**}

### Flutter 

Camera feature 

1. Reduce camera resolution (ResolutionPreset.medium)
Why implement it:
You're currently using ResolutionPreset.high, which produces large image files, increases CPU and RAM usage, and can slow down the capture process—especially on mid-range or low-end devices. Switching to ResolutionPreset.medium provides sufficient visual quality for purposes like analyzing waste or displaying previews, while significantly lowering processing demands. This results in faster picture capture and better overall app performance.

2. Extract the capture button into its own StatelessWidget
Why implement it:
Right now, the capture button lives inside the main build() method of CameraView. This means any state change (like _isInitialized) triggers a rebuild of the entire widget tree—including the button, even though it doesn't need to change. By moving the button into a separate widget, you isolate it from unnecessary rebuilds. This lightens the render workload, improves UI responsiveness, and reduces battery consumption—especially in UI-heavy screens.

## **4. List of features**

## **5. Eventual connectivity strategies**

## **6. Local storage strategies**

## **7. Multithreading strategies**

## **8. Caching strategies**