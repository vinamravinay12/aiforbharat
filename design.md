# Design Document: AR Waste Warriors

## 1. System Architecture

### 1.1 High-Level Architecture

```
Mobile Application
├── UI Layer (Compose)
├── Game Logic Layer
├── AR Engine (ARCore/ARKit)
├── Domain Layer (Use Cases)
├── Repository Layer
├── AI/ML Layer (TFLite)
└── Local DB (Room)
         ↓
Backend Services
├── Auth Service
├── Rewards Service
├── Analytics Service
├── Bin Management Service
├── Municipal Dashboard Service
└── Storage Service
```

### 1.2 Technology Stack

**Frontend (Android)**
- Kotlin
- Jetpack Compose
- ARCore
- Hilt
- Coroutines & Flow
- Navigation Compose
- CameraX
- Coil
- Google Maps SDK

**AI/ML**
- TensorFlow Lite
- ML Kit
- Custom trained models

**Backend**
- Cloud platform (AWS/GCP/Firebase)
- RESTful API
- Real-time database
- Cloud storage

---

## 2. Application Architecture

### 2.1 Layer Structure

```
app/
├── presentation/
│   ├── screens/
│   │   ├── ar/
│   │   ├── map/
│   │   ├── rewards/
│   │   └── profile/
│   ├── components/
│   └── viewmodels/
├── domain/
│   ├── models/
│   ├── usecases/
│   └── repositories/
├── data/
│   ├── repositories/
│   ├── local/
│   └── remote/
├── ar/
│   ├── engine/
│   ├── rendering/
│   └── tracking/
├── ml/
│   ├── detection/
│   ├── verification/
│   └── capacity/
└── di/
```

---

## 3. Core Components Design

### 3.1 AR Engine Module

```kotlin
interface AREngine {
    fun initialize()
    fun startSession()
    fun stopSession()
    fun detectPlanes(): Flow<List<Plane>>
    fun placeObject(position: Vector3, model: Model3D)
    fun updateFrame(): ARFrame
}

data class ARFrame(
    val camera: Camera,
    val planes: List<Plane>,
    val timestamp: Long
)
```

### 3.2 Garbage Detection Module

```kotlin
interface GarbageDetector {
    suspend fun detectGarbage(frame: Bitmap): List<DetectedGarbage>
    suspend fun classifyGarbage(garbage: DetectedGarbage): GarbageType
}

data class DetectedGarbage(
    val id: String,
    val boundingBox: Rect,
    val confidence: Float,
    val type: GarbageType,
    val position: Vector3
)

enum class GarbageType {
    PLASTIC, PAPER, METAL, GLASS, ORGANIC, ELECTRONIC, HAZARDOUS
}
```

### 3.3 Bin Management Module

```kotlin
data class GarbageBin(
    val id: String,
    val location: LatLng,
    val type: BinType,
    val capacity: BinCapacity,
    val lastUpdated: Long
)

enum class BinType {
    GENERAL, RECYCLABLE, ORGANIC, HAZARDOUS
}

data class BinCapacity(
    val level: CapacityLevel,
    val percentage: Float,
    val lastChecked: Long
)

enum class CapacityLevel {
    EMPTY, MODERATE, NEARLY_FULL, FULL, OVERFLOWING
}

interface BinRepository {
    suspend fun getNearbyBins(location: LatLng, radius: Double): List<GarbageBin>
    suspend fun updateBinCapacity(binId: String, capacity: BinCapacity)
    suspend fun reportNewBin(bin: GarbageBin)
    suspend fun getBinById(binId: String): GarbageBin?
}
```

### 3.4 Bin Capacity Detection Module

```kotlin
interface BinCapacityDetector {
    suspend fun analyzeBinCapacity(frame: Bitmap): BinCapacityResult
}

data class BinCapacityResult(
    val level: CapacityLevel,
    val percentage: Float,
    val confidence: Float,
    val isOverflowing: Boolean
)

class TFLiteBinCapacityDetector(
    private val depthEstimationModel: Interpreter,
    private val volumeCalculator: VolumeCalculator
) : BinCapacityDetector {
    override suspend fun analyzeBinCapacity(frame: Bitmap): BinCapacityResult {
        // Analyze bin depth and calculate fill percentage
    }
}
```

### 3.5 Demon System

```kotlin
data class Demon(
    val id: String,
    val type: DemonType,
    val health: Float,
    val maxHealth: Float,
    val position: Vector3,
    val associatedGarbage: DetectedGarbage,
    val diseases: List<Disease>,
    val environmentalImpact: EnvironmentalImpact
)

enum class DemonType {
    BACTERIA, VIRUS, PARASITE, TOXIC_CLOUD, POLLUTION_BEAST
}

data class Disease(
    val name: String,
    val description: String,
    val severity: Severity
)

data class EnvironmentalImpact(
    val decompositionTime: String,
    val pollutionLevel: Int,
    val wildlifeImpact: String
)

interface DemonManager {
    fun spawnDemon(garbage: DetectedGarbage): Demon
    fun updateDemonHealth(demonId: String, damage: Float)
    fun removeDemon(demonId: String)
    fun getActiveDemons(): List<Demon>
}
```

### 3.6 Action Verification Module

```kotlin
interface ActionVerifier {
    suspend fun verifyPickup(frames: List<Bitmap>): PickupVerification
    suspend fun verifyDisposal(frames: List<Bitmap>, binId: String): DisposalVerification
}

data class PickupVerification(
    val isValid: Boolean,
    val confidence: Float,
    val feedback: String?
)

data class DisposalVerification(
    val isValid: Boolean,
    val isCorrectBin: Boolean,
    val binCapacity: BinCapacity,
    val confidence: Float,
    val feedback: String?
)
```

### 3.7 Game Logic Module

```kotlin
interface GameManager {
    fun startGame()
    fun collectGarbage(garbage: DetectedGarbage, mode: CollectionMode, binId: String?)
    fun calculateScore(action: GameAction): Int
    fun getCurrentState(): GameState
}

enum class CollectionMode {
    REAL_WORLD, VIRTUAL
}

data class GameState(
    val score: Int,
    val demonsDefeated: Int,
    val garbageCollected: Int,
    val activeDemons: List<Demon>
)

sealed class GameAction {
    data class GarbageCollected(
        val garbage: DetectedGarbage,
        val mode: CollectionMode,
        val binCapacity: BinCapacity
    ) : GameAction()
}
```

### 3.8 Municipal Analytics Module

```kotlin
data class BinAnalytics(
    val binId: String,
    val location: LatLng,
    val usageFrequency: Int,
    val overflowIncidents: Int,
    val averageCapacity: Float,
    val peakUsageTimes: List<TimeRange>
)

data class InfrastructureRecommendation(
    val type: RecommendationType,
    val location: LatLng,
    val priority: Priority,
    val reasoning: String
)

enum class RecommendationType {
    NEW_BIN, LARGER_BIN, ADDITIONAL_BIN, COLLECTION_SCHEDULE_CHANGE
}

interface MunicipalAnalyticsService {
    suspend fun getBinAnalytics(cityId: String): List<BinAnalytics>
    suspend fun getRecommendations(cityId: String): List<InfrastructureRecommendation>
    suspend fun exportReport(cityId: String, format: ReportFormat): ByteArray
}
```

---

## 4. Data Models

### 4.1 Domain Models

```kotlin
data class User(
    val id: String,
    val username: String,
    val points: Int,
    val level: Int,
    val statistics: UserStatistics
)

data class UserStatistics(
    val totalGarbageCollected: Int,
    val totalDemonsDefeated: Int,
    val realWorldCollections: Int,
    val binsUsed: Int,
    val properDisposalRate: Float
)

data class Session(
    val id: String,
    val userId: String,
    val startTime: Long,
    val endTime: Long?,
    val garbageCollected: List<DetectedGarbage>,
    val pointsEarned: Int
)
```

### 4.2 Database Schema

```kotlin
@Entity(tableName = "bins")
data class BinEntity(
    @PrimaryKey val id: String,
    val latitude: Double,
    val longitude: Double,
    val type: String,
    val capacityLevel: String,
    val capacityPercentage: Float,
    val lastUpdated: Long
)

@Entity(tableName = "bin_capacity_history")
data class BinCapacityHistoryEntity(
    @PrimaryKey(autoGenerate = true) val id: Long = 0,
    val binId: String,
    val capacityLevel: String,
    val percentage: Float,
    val timestamp: Long
)

@Entity(tableName = "sessions")
data class SessionEntity(
    @PrimaryKey val id: String,
    val userId: String,
    val startTime: Long,
    val endTime: Long?,
    val pointsEarned: Int
)
```

---

## 5. UI/UX Design

### 5.1 Screen Flow

```
Splash → Onboarding → Home
                       ├→ AR Game → Results
                       ├→ Map View
                       ├→ Profile
                       └→ Rewards
```

### 5.2 Map Screen Components

```
┌─────────────────────────────────────┐
│  [Search Bar]              [Filter] │
│                                      │
│  [Map with Bin Markers]              │
│   • Green = Empty                    │
│   • Yellow = Moderate                │
│   • Orange = Nearly Full             │
│   • Red = Full/Overflowing           │
│                                      │
│  [Selected Bin Info Card]            │
│  Type: Recyclable                    │
│  Capacity: 75%                       │
│  Distance: 150m                      │
│  [Navigate] [Report Issue]           │
└─────────────────────────────────────┘
```

### 5.3 AR Game Screen with Bin Warning

```
┌─────────────────────────────────────┐
│  [Camera Feed with AR Overlay]      │
│                                      │
│  ┌──────────────────────────────┐   │
│  │ ⚠️ WARNING                   │   │
│  │ Bin is 95% full!             │   │
│  │ Alternative bin 200m away    │   │
│  │ [Show on Map]                │   │
│  └──────────────────────────────┘   │
│                                      │
│  [Demon with Health Bar]             │
│  [Disease Info]                      │
│                                      │
│  Score: 1250                         │
└─────────────────────────────────────┘
```

### 5.4 Municipal Dashboard

```
┌─────────────────────────────────────┐
│  Municipal Dashboard                 │
│                                      │
│  [City Overview Map]                 │
│   • 45 bins monitored                │
│   • 12 bins nearly full              │
│   • 3 bins overflowing               │
│                                      │
│  [Analytics Charts]                  │
│   - Usage trends                     │
│   - Overflow incidents               │
│   - Peak times                       │
│                                      │
│  [Recommendations]                   │
│   1. Add bin at Location X           │
│   2. Upgrade bin at Location Y       │
│                                      │
│  [Export Report]                     │
└─────────────────────────────────────┘
```

---

## 6. API Design

### 6.1 Bin Management Endpoints

```
GET    /api/v1/bins/nearby?lat={lat}&lng={lng}&radius={radius}
POST   /api/v1/bins
PUT    /api/v1/bins/{binId}/capacity
GET    /api/v1/bins/{binId}
POST   /api/v1/bins/{binId}/report
```

### 6.2 Municipal Analytics Endpoints

```
GET    /api/v1/municipal/analytics?cityId={cityId}
GET    /api/v1/municipal/recommendations?cityId={cityId}
GET    /api/v1/municipal/bins/status?cityId={cityId}
POST   /api/v1/municipal/reports/export
GET    /api/v1/municipal/alerts
```

### 6.3 Example Requests

**Get Nearby Bins**
```json
GET /api/v1/bins/nearby?lat=28.6139&lng=77.2090&radius=500

Response:
{
  "bins": [
    {
      "id": "bin123",
      "location": {"lat": 28.6140, "lng": 77.2095},
      "type": "RECYCLABLE",
      "capacity": {
        "level": "NEARLY_FULL",
        "percentage": 78.5,
        "lastChecked": 1708000000000
      },
      "distance": 150
    }
  ]
}
```

**Update Bin Capacity**
```json
PUT /api/v1/bins/bin123/capacity

Request:
{
  "level": "FULL",
  "percentage": 92.0,
  "verifiedBy": "user456"
}

Response:
{
  "success": true,
  "pointsAwarded": 10
}
```

---

## 7. ML Model Design

### 7.1 Garbage Detection Model

- Architecture: MobileNet SSD
- Input: 320x320 RGB
- Output: Bounding boxes with classes
- Classes: 7 garbage types

### 7.2 Bin Capacity Model

- Architecture: Custom depth estimation + volume calculation
- Input: 224x224 RGB image of bin
- Output: Fill percentage (0-100%)
- Additional: Overflow detection

### 7.3 Action Verification Model

- Pose detection for pickup verification
- Object tracking for disposal verification
- Bin classification for correct disposal

---

## 8. Performance Optimization

- Target 30 FPS for AR
- Inference every 3-5 frames
- Cache bin locations locally
- Batch API requests
- Optimize 3D models

---

## 9. Security & Privacy

- No camera footage stored
- Anonymized location data
- Encrypted communication
- Municipal dashboard authentication
- GDPR compliance

---

## 10. Testing Strategy

- Unit tests for business logic
- Integration tests for API
- UI tests for screens
- Field testing for ML accuracy
- Load testing for municipal dashboard

---

## 11. Deployment

- Alpha: 50 users
- Beta: 500 users
- Soft launch: One city
- Full launch: Global

---

## 12. Monitoring

- Firebase Crashlytics
- Performance monitoring
- Analytics tracking
- User feedback collection
