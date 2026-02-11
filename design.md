# Design Document: VIBE Campus Lifestyle App

## Overview

VIBE is a mobile-first campus lifestyle platform that gamifies social connection and campus engagement to address student mental health challenges. The system architecture follows a microservices approach with three primary subsystems: the AI Character System (Vibe Squad), the Location Intelligence System (Vibe Radar), and the Rewards Economy System (Perks Wallet). The platform serves a three-sided marketplace connecting students, local businesses, and educational institutions through a unified mobile application and web-based administration portals.

### Design Philosophy

The design prioritizes:
- **Stigma-free engagement**: All features avoid clinical or therapeutic language
- **Gamification over intervention**: Positive reinforcement through points, rewards, and social discovery
- **Privacy-first location tracking**: Granular user control over location sharing with transparent data usage
- **Scalability**: Multi-tenant architecture supporting multiple campuses
- **Real-time responsiveness**: Sub-second response times for AI interactions and location updates

## Architecture

### System Architecture

```mermaid
graph TB
    subgraph "Client Layer"
        MA[Mobile App - iOS/Android]
        WP[Web Portal - Business]
        AP[Admin Portal - Institution]
    end
    
    subgraph "API Gateway Layer"
        AG[API Gateway]
        AUTH[Authentication Service]
    end
    
    subgraph "Core Services"
        VS[Vibe Squad Service]
        VR[Vibe Radar Service]
        PW[Perks Wallet Service]
        DID[Digital ID Service]
    end
    
    subgraph "Supporting Services"
        NS[Notification Service]
        AS[Analytics Service]
        PS[Payment Service]
        LS[Location Service]
    end
    
    subgraph "Data Layer"
        PDB[(PostgreSQL - Relational Data)]
        MDB[(MongoDB - Conversation Logs)]
        RDB[(Redis - Cache & Sessions)]
        S3[(S3 - Media Storage)]
    end
    
    subgraph "External Services"
        LLM[LLM API - AI Characters]
        MAP[Maps API - Location Data]
        PAY[Payment Gateway]
    end
    
    MA --> AG
    WP --> AG
    AP --> AG
    
    AG --> AUTH
    AUTH --> VS
    AUTH --> VR
    AUTH --> PW
    AUTH --> DID
    
    VS --> LLM
    VS --> MDB
    VS --> NS
    
    VR --> LS
    VR --> RDB
    VR --> NS
    
    PW --> PS
    PW --> PDB
    PW --> AS
    
    DID --> PDB
    DID --> S3
    
    LS --> MAP
    PS --> PAY
    
    NS --> MA
    AS --> WP
    AS --> AP
```

### Technology Stack

**Mobile Applications:**
- React Native or Flutter for cross-platform development (iOS/Android)
- Redux for state management
- React Native Maps for location visualization
- Socket.io client for real-time updates

**Backend Services:**
- Node.js with Express for API services
- Python with FastAPI for AI/ML services (Vibe Squad)
- WebSocket (Socket.io) for real-time communication
- JWT for authentication and authorization

**Data Storage:**
- PostgreSQL for relational data (users, transactions, points, businesses)
- MongoDB for conversation logs and unstructured data
- Redis for caching, session management, and real-time location data
- AWS S3 for profile photos and QR codes

**External Integrations:**
- OpenAI GPT-4 or Anthropic Claude for AI character conversations
- Google Maps API for location services and geocoding
- Razorpay for payment processing (India-focused)
- Firebase Cloud Messaging for push notifications

## Components and Interfaces

### 1. Vibe Squad Service (AI Character System)

**Responsibility:** Manages AI character interactions, conversation context, and personality-driven responses.

**Key Components:**

**CharacterEngine:**
```typescript
interface CharacterEngine {
  // Generate response from specific AI character
  generateResponse(
    characterId: string,
    userId: string,
    message: string,
    conversationHistory: Message[]
  ): Promise<CharacterResponse>;
  
  // Get character personality profile
  getCharacterProfile(characterId: string): CharacterProfile;
  
  // Analyze user context for proactive suggestions
  analyzeUserContext(userId: string): Promise<UserContext>;
}

interface CharacterProfile {
  id: string;
  name: string;
  personality: string;
  systemPrompt: string;
  responseStyle: string;
  specialties: string[];
}

interface CharacterResponse {
  message: string;
  characterId: string;
  timestamp: Date;
  suggestedActions?: Action[];
}

interface UserContext {
  recentActivity: Activity[];
  isolationScore: number;
  stressIndicators: string[];
  academicContext?: AcademicInfo;
}
```

**ConversationManager:**
```typescript
interface ConversationManager {
  // Store conversation message
  saveMessage(userId: string, message: Message): Promise<void>;
  
  // Retrieve conversation history
  getHistory(userId: string, characterId: string, limit: number): Promise<Message[]>;
  
  // Clear conversation history
  clearHistory(userId: string, characterId: string): Promise<void>;
}

interface Message {
  id: string;
  userId: string;
  characterId: string;
  content: string;
  role: 'user' | 'assistant';
  timestamp: Date;
  metadata?: Record<string, any>;
}
```

**Implementation Notes:**
- Use streaming responses for real-time character dialogue
- Implement rate limiting (10 messages per minute per user)
- Cache character profiles in Redis for fast access
- Store full conversation history in MongoDB with 90-day retention
- Use system prompts to enforce non-clinical language

### 2. Vibe Radar Service (Location Intelligence System)

**Responsibility:** Tracks campus activity, manages hotspots, detects isolation patterns, and sends nudges.

**Key Components:**

**HotspotManager:**
```typescript
interface HotspotManager {
  // Get all hotspots with current crowd counts
  getHotspots(campusId: string): Promise<Hotspot[]>;
  
  // Update user location and recalculate crowd density
  updateUserLocation(userId: string, location: Location): Promise<void>;
  
  // Get hotspots near user location
  getNearbyHotspots(location: Location, radiusKm: number): Promise<Hotspot[]>;
  
  // Register new hotspot (admin only)
  createHotspot(campusId: string, hotspot: HotspotInput): Promise<Hotspot>;
}

interface Hotspot {
  id: string;
  campusId: string;
  name: string;
  location: Location;
  category: string;
  currentCrowdCount: number;
  capacity?: number;
  activeFlashDeals?: FlashDeal[];
}

interface Location {
  latitude: number;
  longitude: number;
  accuracy?: number;
  timestamp: Date;
}
```

**IsolationDetector:**
```typescript
interface IsolationDetector {
  // Analyze user location patterns
  analyzeIsolationPattern(userId: string): Promise<IsolationAnalysis>;
  
  // Check if user should receive nudge
  shouldSendNudge(userId: string): Promise<boolean>;
  
  // Generate contextual nudge message
  generateNudge(userId: string, nearbyActivity: Hotspot[]): Promise<Nudge>;
  
  // Record nudge dismissal
  recordNudgeDismissal(userId: string, nudgeId: string): Promise<void>;
}

interface IsolationAnalysis {
  hoursInResidence: number;
  lastCampusVisit: Date;
  isolationScore: number; // 0-100
  recommendNudge: boolean;
}

interface Nudge {
  id: string;
  message: string;
  type: 'fomo' | 'activity' | 'social';
  targetHotspot?: Hotspot;
  expiresAt: Date;
}
```

**LocationTracker:**
```typescript
interface LocationTracker {
  // Start tracking user location
  startTracking(userId: string, settings: TrackingSettings): Promise<void>;
  
  // Stop tracking user location
  stopTracking(userId: string): Promise<void>;
  
  // Get user's current location
  getCurrentLocation(userId: string): Promise<Location | null>;
  
  // Get user's location history
  getLocationHistory(userId: string, startDate: Date, endDate: Date): Promise<LocationRecord[]>;
}

interface TrackingSettings {
  enabled: boolean;
  updateIntervalSeconds: number;
  accuracyMeters: number;
}

interface LocationRecord {
  userId: string;
  location: Location;
  hotspotId?: string;
  timestamp: Date;
}
```

**Implementation Notes:**
- Use geohashing for efficient proximity queries
- Store real-time location data in Redis with 5-minute TTL
- Calculate crowd density using active users within 50m radius
- Run isolation detection job every 6 hours
- Implement geofencing for automatic hotspot check-ins
- Use exponential backoff for location updates to save battery

### 3. Perks Wallet Service (Rewards Economy System)

**Responsibility:** Manages point earning, redemption, rewards catalog, and transaction history.

**Key Components:**

**PointsEngine:**
```typescript
interface PointsEngine {
  // Award points for completed activity
  awardPoints(userId: string, activity: Activity): Promise<PointTransaction>;
  
  // Deduct points for redemption
  deductPoints(userId: string, amount: number, reason: string): Promise<PointTransaction>;
  
  // Get user's current point balance
  getBalance(userId: string): Promise<number>;
  
  // Get transaction history
  getTransactionHistory(userId: string, limit: number): Promise<PointTransaction[]>;
  
  // Validate activity completion
  validateActivity(userId: string, activity: Activity): Promise<boolean>;
}

interface Activity {
  type: 'library_visit' | 'seminar_attendance' | 'hotspot_checkin' | 'custom';
  pointValue: number;
  location?: Location;
  verificationData: Record<string, any>;
  timestamp: Date;
}

interface PointTransaction {
  id: string;
  userId: string;
  amount: number;
  type: 'earn' | 'redeem';
  reason: string;
  balanceAfter: number;
  timestamp: Date;
}
```

**RewardsManager:**
```typescript
interface RewardsManager {
  // Get available rewards for user
  getAvailableRewards(userId: string, location?: Location): Promise<Reward[]>;
  
  // Redeem reward
  redeemReward(userId: string, rewardId: string): Promise<Redemption>;
  
  // Validate redemption code at business
  validateRedemptionCode(code: string, businessId: string): Promise<RedemptionValidation>;
  
  // Create reward (business only)
  createReward(businessId: string, reward: RewardInput): Promise<Reward>;
}

interface Reward {
  id: string;
  businessId: string;
  businessName: string;
  title: string;
  description: string;
  pointCost: number;
  discountType: 'percentage' | 'fixed' | 'freebie';
  discountValue: number;
  validityHours: number;
  maxRedemptionsPerUser?: number;
  location?: Location;
}

interface Redemption {
  id: string;
  userId: string;
  rewardId: string;
  code: string;
  redeemedAt: Date;
  expiresAt: Date;
  status: 'active' | 'used' | 'expired';
}

interface RedemptionValidation {
  valid: boolean;
  redemption?: Redemption;
  reward?: Reward;
  errorMessage?: string;
}
```

**FlashDealManager:**
```typescript
interface FlashDealManager {
  // Create flash deal (business only)
  createFlashDeal(businessId: string, deal: FlashDealInput): Promise<FlashDeal>;
  
  // Get active flash deals near location
  getActiveDeals(location: Location, radiusKm: number): Promise<FlashDeal[]>;
  
  // Notify nearby users about flash deal
  notifyNearbyUsers(dealId: string): Promise<number>;
  
  // Track flash deal performance
  getDealAnalytics(dealId: string): Promise<DealAnalytics>;
}

interface FlashDeal {
  id: string;
  businessId: string;
  title: string;
  description: string;
  discountPercentage: number;
  startTime: Date;
  endTime: Date;
  maxRedemptions?: number;
  currentRedemptions: number;
  targetRadius: number;
  status: 'scheduled' | 'active' | 'expired';
}

interface DealAnalytics {
  views: number;
  redemptions: number;
  conversionRate: number;
  estimatedRevenue: number;
  peakRedemptionTime: Date;
}
```

**Implementation Notes:**
- Use database transactions for point operations to prevent double-spending
- Generate cryptographically secure redemption codes (8 characters, alphanumeric)
- Implement idempotency keys for activity verification
- Cache reward catalog in Redis with 5-minute TTL
- Send push notifications for flash deals within 1km radius
- Track Vibe Prime multipliers (2x points for premium users)

### 4. Digital ID Service

**Responsibility:** Manages student digital identification, QR code generation, and attendance tracking.

**Key Components:**

**DigitalIDManager:**
```typescript
interface DigitalIDManager {
  // Generate digital ID for verified student
  generateDigitalID(userId: string, studentInfo: StudentInfo): Promise<DigitalID>;
  
  // Get digital ID with QR code
  getDigitalID(userId: string): Promise<DigitalID>;
  
  // Verify digital ID authenticity
  verifyDigitalID(qrData: string): Promise<IDVerification>;
  
  // Suspend or reactivate digital ID
  updateIDStatus(userId: string, status: IDStatus): Promise<void>;
}

interface StudentInfo {
  studentId: string;
  name: string;
  email: string;
  campusId: string;
  department: string;
  enrollmentYear: number;
  photoUrl?: string;
}

interface DigitalID {
  userId: string;
  studentId: string;
  qrCode: string; // Base64 encoded QR image
  qrData: string; // Encrypted payload
  status: IDStatus;
  issuedAt: Date;
  expiresAt: Date;
}

type IDStatus = 'active' | 'suspended' | 'expired';

interface IDVerification {
  valid: boolean;
  studentInfo?: StudentInfo;
  status?: IDStatus;
  errorMessage?: string;
}
```

**AttendanceManager:**
```typescript
interface AttendanceManager {
  // Mark attendance by scanning digital ID
  markAttendance(
    adminId: string,
    qrData: string,
    session: AttendanceSession
  ): Promise<AttendanceRecord>;
  
  // Get attendance records for student
  getStudentAttendance(userId: string, courseId?: string): Promise<AttendanceRecord[]>;
  
  // Get attendance report for course
  getCourseAttendance(courseId: string, date: Date): Promise<AttendanceReport>;
  
  // Export attendance data
  exportAttendance(courseId: string, format: 'csv' | 'pdf'): Promise<Buffer>;
}

interface AttendanceSession {
  courseId: string;
  courseName: string;
  sessionType: 'lecture' | 'lab' | 'seminar';
  location: string;
  date: Date;
}

interface AttendanceRecord {
  id: string;
  userId: string;
  studentId: string;
  courseId: string;
  sessionType: string;
  markedAt: Date;
  markedBy: string;
  location: string;
}

interface AttendanceReport {
  courseId: string;
  courseName: string;
  date: Date;
  totalStudents: number;
  presentCount: number;
  absentCount: number;
  attendanceRate: number;
  records: AttendanceRecord[];
}
```

**Implementation Notes:**
- QR codes contain encrypted JWT tokens with student ID and expiration
- Rotate QR codes every 60 seconds to prevent screenshot sharing
- Store QR code images in S3 with CDN distribution
- Implement offline attendance marking with sync when online
- Award 100 Vibe Points for each attendance mark

### 5. Authentication Service

**Responsibility:** Handles user authentication, authorization, and session management.

**Key Components:**

**AuthManager:**
```typescript
interface AuthManager {
  // Register new user with campus email
  register(email: string, password: string, campusId: string): Promise<AuthResult>;
  
  // Verify email with OTP
  verifyEmail(email: string, otp: string): Promise<boolean>;
  
  // Login user
  login(email: string, password: string): Promise<AuthResult>;
  
  // Refresh access token
  refreshToken(refreshToken: string): Promise<AuthResult>;
  
  // Logout user
  logout(userId: string): Promise<void>;
}

interface AuthResult {
  accessToken: string;
  refreshToken: string;
  user: User;
  expiresIn: number;
}

interface User {
  id: string;
  email: string;
  role: 'student' | 'business' | 'admin';
  campusId: string;
  isPremium: boolean;
  createdAt: Date;
}
```

**Implementation Notes:**
- Use bcrypt for password hashing (cost factor 12)
- JWT access tokens expire in 1 hour
- JWT refresh tokens expire in 30 days
- Store refresh tokens in Redis with automatic expiration
- Require campus email domain verification (@campus.edu)
- Implement rate limiting on login attempts (5 per 15 minutes)

### 6. Subscription Service

**Responsibility:** Manages Vibe Prime subscriptions and payment processing.

**Key Components:**

**SubscriptionManager:**
```typescript
interface SubscriptionManager {
  // Create new subscription
  createSubscription(userId: string, plan: SubscriptionPlan): Promise<Subscription>;
  
  // Process subscription payment
  processPayment(subscriptionId: string, paymentDetails: PaymentDetails): Promise<PaymentResult>;
  
  // Cancel subscription
  cancelSubscription(subscriptionId: string): Promise<void>;
  
  // Check subscription status
  getSubscriptionStatus(userId: string): Promise<SubscriptionStatus>;
  
  // Handle subscription renewal
  renewSubscription(subscriptionId: string): Promise<void>;
}

interface SubscriptionPlan {
  id: string;
  name: string;
  priceINR: number;
  durationDays: number;
  features: string[];
}

interface Subscription {
  id: string;
  userId: string;
  planId: string;
  status: 'active' | 'cancelled' | 'expired';
  startDate: Date;
  endDate: Date;
  autoRenew: boolean;
}

interface SubscriptionStatus {
  isPremium: boolean;
  subscription?: Subscription;
  daysRemaining?: number;
}
```

**Implementation Notes:**
- Integrate with Razorpay for Indian payment processing
- Support UPI, cards, and net banking
- Send reminder notifications 3 days before expiration
- Automatically downgrade to free tier on expiration
- Apply 2x point multiplier for premium users
- Enable Focus Mode and premium AI features for subscribers

## Data Models

### User Schema (PostgreSQL)

```sql
CREATE TABLE users (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  email VARCHAR(255) UNIQUE NOT NULL,
  password_hash VARCHAR(255) NOT NULL,
  role VARCHAR(20) NOT NULL CHECK (role IN ('student', 'business', 'admin')),
  campus_id UUID REFERENCES campuses(id),
  is_premium BOOLEAN DEFAULT FALSE,
  email_verified BOOLEAN DEFAULT FALSE,
  created_at TIMESTAMP DEFAULT NOW(),
  updated_at TIMESTAMP DEFAULT NOW()
);

CREATE TABLE student_profiles (
  user_id UUID PRIMARY KEY REFERENCES users(id) ON DELETE CASCADE,
  student_id VARCHAR(50) NOT NULL,
  name VARCHAR(255) NOT NULL,
  department VARCHAR(100),
  enrollment_year INTEGER,
  photo_url TEXT,
  digital_id_status VARCHAR(20) DEFAULT 'active',
  created_at TIMESTAMP DEFAULT NOW()
);

CREATE TABLE campuses (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  name VARCHAR(255) NOT NULL,
  location_lat DECIMAL(10, 8),
  location_lng DECIMAL(11, 8),
  domain VARCHAR(100) UNIQUE NOT NULL,
  created_at TIMESTAMP DEFAULT NOW()
);
```

### Points and Transactions Schema (PostgreSQL)

```sql
CREATE TABLE point_balances (
  user_id UUID PRIMARY KEY REFERENCES users(id) ON DELETE CASCADE,
  balance INTEGER DEFAULT 0 CHECK (balance >= 0),
  lifetime_earned INTEGER DEFAULT 0,
  lifetime_redeemed INTEGER DEFAULT 0,
  updated_at TIMESTAMP DEFAULT NOW()
);

CREATE TABLE point_transactions (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID REFERENCES users(id) ON DELETE CASCADE,
  amount INTEGER NOT NULL,
  type VARCHAR(10) NOT NULL CHECK (type IN ('earn', 'redeem')),
  reason VARCHAR(255) NOT NULL,
  activity_type VARCHAR(50),
  balance_after INTEGER NOT NULL,
  created_at TIMESTAMP DEFAULT NOW(),
  INDEX idx_user_created (user_id, created_at DESC)
);

CREATE TABLE activities (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  campus_id UUID REFERENCES campuses(id),
  type VARCHAR(50) NOT NULL,
  point_value INTEGER NOT NULL,
  description TEXT,
  verification_required BOOLEAN DEFAULT TRUE,
  created_at TIMESTAMP DEFAULT NOW()
);
```

### Rewards and Redemptions Schema (PostgreSQL)

```sql
CREATE TABLE businesses (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID REFERENCES users(id) ON DELETE CASCADE,
  name VARCHAR(255) NOT NULL,
  category VARCHAR(100),
  location_lat DECIMAL(10, 8),
  location_lng DECIMAL(11, 8),
  address TEXT,
  contact_email VARCHAR(255),
  contact_phone VARCHAR(20),
  created_at TIMESTAMP DEFAULT NOW()
);

CREATE TABLE rewards (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  business_id UUID REFERENCES businesses(id) ON DELETE CASCADE,
  title VARCHAR(255) NOT NULL,
  description TEXT,
  point_cost INTEGER NOT NULL,
  discount_type VARCHAR(20) CHECK (discount_type IN ('percentage', 'fixed', 'freebie')),
  discount_value DECIMAL(10, 2),
  validity_hours INTEGER DEFAULT 24,
  max_redemptions_per_user INTEGER,
  is_active BOOLEAN DEFAULT TRUE,
  created_at TIMESTAMP DEFAULT NOW()
);

CREATE TABLE redemptions (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID REFERENCES users(id) ON DELETE CASCADE,
  reward_id UUID REFERENCES rewards(id),
  code VARCHAR(8) UNIQUE NOT NULL,
  redeemed_at TIMESTAMP DEFAULT NOW(),
  expires_at TIMESTAMP NOT NULL,
  used_at TIMESTAMP,
  status VARCHAR(20) DEFAULT 'active' CHECK (status IN ('active', 'used', 'expired')),
  INDEX idx_code (code),
  INDEX idx_user_status (user_id, status)
);

CREATE TABLE flash_deals (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  business_id UUID REFERENCES businesses(id) ON DELETE CASCADE,
  title VARCHAR(255) NOT NULL,
  description TEXT,
  discount_percentage INTEGER NOT NULL,
  start_time TIMESTAMP NOT NULL,
  end_time TIMESTAMP NOT NULL,
  max_redemptions INTEGER,
  current_redemptions INTEGER DEFAULT 0,
  target_radius_km DECIMAL(5, 2) DEFAULT 1.0,
  status VARCHAR(20) DEFAULT 'scheduled' CHECK (status IN ('scheduled', 'active', 'expired')),
  created_at TIMESTAMP DEFAULT NOW(),
  INDEX idx_time_status (start_time, end_time, status)
);
```

### Location and Hotspots Schema (PostgreSQL + Redis)

```sql
CREATE TABLE hotspots (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  campus_id UUID REFERENCES campuses(id),
  name VARCHAR(255) NOT NULL,
  category VARCHAR(100),
  location_lat DECIMAL(10, 8) NOT NULL,
  location_lng DECIMAL(11, 8) NOT NULL,
  capacity INTEGER,
  geohash VARCHAR(12),
  is_active BOOLEAN DEFAULT TRUE,
  created_at TIMESTAMP DEFAULT NOW(),
  INDEX idx_geohash (geohash)
);

CREATE TABLE location_history (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID REFERENCES users(id) ON DELETE CASCADE,
  location_lat DECIMAL(10, 8) NOT NULL,
  location_lng DECIMAL(11, 8) NOT NULL,
  accuracy_meters DECIMAL(6, 2),
  hotspot_id UUID REFERENCES hotspots(id),
  recorded_at TIMESTAMP DEFAULT NOW(),
  INDEX idx_user_time (user_id, recorded_at DESC)
);
```

**Redis Data Structures:**

```
// Real-time user locations (TTL: 5 minutes)
location:user:{userId} -> {lat, lng, timestamp, hotspotId}

// Hotspot crowd counts (TTL: 2 minutes)
hotspot:crowd:{hotspotId} -> SET of userIds

// Active flash deals (TTL: until end_time)
flashdeals:active -> SORTED SET (score: end_time, member: dealId)

// Nudge tracking (TTL: 24 hours)
nudge:sent:{userId} -> LIST of {nudgeId, timestamp}
```

### Attendance Schema (PostgreSQL)

```sql
CREATE TABLE attendance_records (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID REFERENCES users(id) ON DELETE CASCADE,
  student_id VARCHAR(50) NOT NULL,
  course_id VARCHAR(100) NOT NULL,
  course_name VARCHAR(255),
  session_type VARCHAR(50),
  location VARCHAR(255),
  marked_at TIMESTAMP DEFAULT NOW(),
  marked_by UUID REFERENCES users(id),
  INDEX idx_user_course (user_id, course_id),
  INDEX idx_course_date (course_id, marked_at)
);
```

### Conversation Logs Schema (MongoDB)

```javascript
{
  _id: ObjectId,
  userId: String,
  characterId: String,
  messages: [
    {
      role: 'user' | 'assistant',
      content: String,
      timestamp: Date,
      metadata: Object
    }
  ],
  createdAt: Date,
  updatedAt: Date,
  expiresAt: Date // TTL index for 90-day retention
}
```

### Subscriptions Schema (PostgreSQL)

```sql
CREATE TABLE subscriptions (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID REFERENCES users(id) ON DELETE CASCADE,
  plan_id VARCHAR(50) NOT NULL,
  status VARCHAR(20) DEFAULT 'active' CHECK (status IN ('active', 'cancelled', 'expired')),
  start_date TIMESTAMP NOT NULL,
  end_date TIMESTAMP NOT NULL,
  auto_renew BOOLEAN DEFAULT TRUE,
  payment_id VARCHAR(255),
  created_at TIMESTAMP DEFAULT NOW(),
  INDEX idx_user_status (user_id, status)
);

CREATE TABLE subscription_plans (
  id VARCHAR(50) PRIMARY KEY,
  name VARCHAR(100) NOT NULL,
  price_inr INTEGER NOT NULL,
  duration_days INTEGER NOT NULL,
  features JSONB,
  is_active BOOLEAN DEFAULT TRUE
);
```


## Correctness Properties

A property is a characteristic or behavior that should hold true across all valid executions of a system—essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.

### Property Reflection

After analyzing all acceptance criteria, I identified the following redundancies and consolidations:

- Properties 4.1 and 4.6 both test transaction recording - consolidated into a single comprehensive property
- Properties 5.2 and 5.4 both test redemption mechanics - combined into one property about redemption invariants
- Properties 2.1 and 2.4 both test hotspot data completeness - merged into one property
- Properties 7.2 and 7.4 both test attendance record completeness - combined into single property
- Multiple properties test "field presence" which can be generalized into data completeness properties

### Core Properties

**Property 1: AI Character Response Time**
*For any* student user and any AI character, when a conversation message is sent, the system should respond within 2 seconds.
**Validates: Requirements 1.1**

**Property 2: Conversation History Persistence**
*For any* student user and AI character, when messages are saved to conversation history, retrieving the history should return all saved messages in chronological order (round-trip property).
**Validates: Requirements 1.5**

**Property 3: Hotspot Data Completeness**
*For any* registered hotspot, when retrieved by the Vibe Radar, the returned data should contain name, location coordinates, current crowd count, and activity type.
**Validates: Requirements 2.1, 2.4**

**Property 4: Crowd Count Accuracy**
*For any* hotspot with active users, the displayed crowd count should be within ±5 of the actual number of users within 50 meters of the hotspot location.
**Validates: Requirements 2.2**

**Property 5: Crowd Density Update Frequency**
*For any* hotspot, crowd density data should be updated at least once every 60 seconds when users are active.
**Validates: Requirements 2.3**

**Property 6: Proximity Calculation Correctness**
*For any* user location and hotspot location, the calculated distance should match the haversine formula result within 10 meters.
**Validates: Requirements 2.5**

**Property 7: Location History Persistence**
*For any* user, when location data is recorded, retrieving location history should return all recorded locations with timestamps (round-trip property).
**Validates: Requirements 3.1**

**Property 8: Isolation Detection Trigger**
*For any* user who has remained at a residential location for more than 48 consecutive hours, the system should generate a nudge notification.
**Validates: Requirements 3.2**

**Property 9: Nudge Rate Limiting**
*For any* user in any 24-hour period, the system should send no more than 2 nudge notifications.
**Validates: Requirements 3.4**

**Property 10: Nudge Deduplication**
*For any* dismissed nudge, the same nudge message should not be sent to the same user within 24 hours of dismissal.
**Validates: Requirements 3.5**

**Property 11: Point Balance Accuracy**
*For any* user, the current point balance should equal the sum of all earned points minus the sum of all redeemed points (invariant property).
**Validates: Requirements 4.4**

**Property 12: Activity Idempotency**
*For any* activity instance, submitting the same activity verification data multiple times should award points only once (idempotence property).
**Validates: Requirements 4.5**

**Property 13: Transaction Logging Completeness**
*For any* point transaction (earn or redeem), a corresponding transaction record should be created with user ID, amount, type, reason, and timestamp.
**Validates: Requirements 4.1, 4.6**

**Property 14: Reward Data Completeness**
*For any* available reward, the returned data should contain business name, title, description, point cost, discount type, and discount value.
**Validates: Requirements 5.1**

**Property 15: Redemption Invariant**
*For any* successful reward redemption, the user's point balance should decrease by exactly the reward's point cost, and a unique redemption code should be generated.
**Validates: Requirements 5.2, 5.4**

**Property 16: Redemption Code Uniqueness**
*For any* set of redemptions, all redemption codes should be unique across the entire system.
**Validates: Requirements 5.3**

**Property 17: Redemption Code Expiration**
*For any* redemption code, it should be valid for exactly 24 hours from creation time, after which it should be marked as expired.
**Validates: Requirements 5.3**

**Property 18: Redemption History Persistence**
*For any* user, when redemptions are completed, retrieving redemption history should return all redemptions with timestamps and business details (round-trip property).
**Validates: Requirements 5.6**

**Property 19: Flash Deal Creation Validation**
*For any* flash deal, it should be created with start time, end time, discount percentage, and business ID, and the start time should be before the end time.
**Validates: Requirements 6.1**

**Property 20: Flash Deal Proximity Filtering**
*For any* active flash deal, only users within the specified radius (default 1km) of the business location should receive the deal notification.
**Validates: Requirements 6.2**

**Property 21: Flash Deal Automatic Expiration**
*For any* flash deal, when the current time exceeds the end time, the deal status should automatically change to 'expired'.
**Validates: Requirements 6.3**

**Property 22: Flash Deal Notification Trigger**
*For any* flash deal redemption, a notification event should be triggered to the partner business with redemption details.
**Validates: Requirements 6.4**

**Property 23: Flash Deal Metrics Tracking**
*For any* flash deal, the system should track views, redemptions, and calculate conversion rate as (redemptions / views).
**Validates: Requirements 6.5**

**Property 24: Flash Deal Overlap Prevention**
*For any* business, creating a new flash deal with a time window that overlaps an existing active deal should be rejected.
**Validates: Requirements 6.6**

**Property 25: Digital ID Uniqueness**
*For any* set of verified students, each should have a unique digital ID, and no two students should share the same ID.
**Validates: Requirements 7.1**

**Property 26: Digital ID Scan Data Completeness**
*For any* scanned digital ID, the returned data should contain student name, photo URL, student ID number, and verification status.
**Validates: Requirements 7.2**

**Property 27: Attendance Record Completeness**
*For any* attendance marking, the created record should contain user ID, student ID, course ID, timestamp, location, and admin ID who marked it.
**Validates: Requirements 7.3, 7.4**

**Property 28: Digital ID Status Validation**
*For any* digital ID scan, if the ID status is 'suspended' or 'expired', the verification should fail and return an error.
**Validates: Requirements 7.5**

**Property 29: Attendance Export Format**
*For any* attendance export request, the generated CSV should contain headers and rows with all attendance record fields in valid CSV format.
**Validates: Requirements 7.6**

**Property 30: Premium Feature Activation**
*For any* user who subscribes to Vibe Prime, the premium feature flags (Focus Mode, double discounts, premium AI) should be enabled immediately.
**Validates: Requirements 8.3**

**Property 31: Subscription Expiration Downgrade**
*For any* Vibe Prime subscription, when the end date is reached, the user's premium status should be reverted to false and premium features should be disabled.
**Validates: Requirements 8.5**

**Property 32: Subscription Cancellation**
*For any* active subscription, when cancelled by the user, the subscription status should change to 'cancelled' immediately.
**Validates: Requirements 8.6**

**Property 33: Email Verification Requirement**
*For any* user registration, authentication should fail until the campus email is verified with a valid OTP.
**Validates: Requirements 9.1**

**Property 34: Data Deletion Completeness**
*For any* user who requests data deletion, all associated records (profile, locations, transactions, conversations) should be removed within 30 days.
**Validates: Requirements 9.3**

**Property 35: Analytics Metric Accuracy**
*For any* business analytics dashboard, the displayed visit count should equal the number of unique users who redeemed rewards or visited hotspots near the business.
**Validates: Requirements 10.1**

**Property 36: Analytics Time Range**
*For any* analytics query, the returned data should span exactly 30 days from the current date with daily granularity.
**Validates: Requirements 10.2**

**Property 37: Conversion Rate Calculation**
*For any* flash deal, the conversion rate should be calculated as (total redemptions / total views) × 100, expressed as a percentage.
**Validates: Requirements 10.3**

**Property 38: Peak Traffic Hour Calculation**
*For any* business, the peak traffic hour should be the hour with the maximum number of redemptions in the past 30 days.
**Validates: Requirements 10.4**

**Property 39: Analytics Export Format**
*For any* analytics export request, the generated PDF should contain business name, date range, and all metric tables in valid PDF format.
**Validates: Requirements 10.5**

**Property 40: Analytics Data Freshness**
*For any* analytics query, the data should include all events that occurred up to 5 minutes before the query time.
**Validates: Requirements 10.6**

**Property 41: Hotspot CRUD Operations**
*For any* institution admin, creating a hotspot should make it retrievable, updating it should reflect changes, and deleting it should make it unavailable (CRUD invariant).
**Validates: Requirements 11.2**

**Property 42: Hotspot Propagation Delay**
*For any* newly created hotspot, it should appear in the Vibe Radar hotspot list within 5 minutes of creation.
**Validates: Requirements 11.3**

**Property 43: Activity Point Configuration**
*For any* campus activity, when an admin updates the point value, subsequent completions of that activity should award the new point value.
**Validates: Requirements 11.4**

**Property 44: Campus Engagement Metrics**
*For any* campus, the active user count should equal the number of users who performed at least one activity in the past 7 days.
**Validates: Requirements 11.5**

**Property 45: Campus Announcement Delivery**
*For any* campus-wide announcement sent by an admin, all active users belonging to that campus should receive a push notification.
**Validates: Requirements 11.6**

**Property 46: Offline Data Sync**
*For any* data cached while offline, when connectivity is restored, all cached changes should be synced to the server and reflected in the user's account (round-trip property).
**Validates: Requirements 12.3**

**Property 47: Push Notification Trigger**
*For any* event that requires notification (nudge, flash deal, point award), a push notification should be sent to the user's registered device.
**Validates: Requirements 12.5**

## Error Handling

### Error Categories

**1. Authentication Errors**
- Invalid credentials: Return 401 with clear error message
- Unverified email: Return 403 with verification prompt
- Expired token: Return 401 with token refresh instruction
- Rate limit exceeded: Return 429 with retry-after header

**2. Authorization Errors**
- Insufficient permissions: Return 403 with required role information
- Suspended account: Return 403 with suspension reason
- Expired subscription: Return 402 with upgrade prompt

**3. Validation Errors**
- Invalid input format: Return 400 with field-specific error messages
- Missing required fields: Return 400 with list of missing fields
- Business rule violation: Return 422 with explanation

**4. Resource Errors**
- Not found: Return 404 with resource type and ID
- Already exists: Return 409 with conflict details
- Insufficient balance: Return 422 with current balance and required amount

**5. External Service Errors**
- LLM API failure: Retry 3 times with exponential backoff, fallback to cached response
- Maps API failure: Use cached location data, notify user of degraded service
- Payment gateway failure: Return 502 with transaction ID for support

**6. System Errors**
- Database connection failure: Return 503 with retry guidance
- Rate limit exceeded: Return 429 with quota information
- Timeout: Return 504 with partial results if available

### Error Response Format

All errors follow a consistent JSON structure:

```json
{
  "error": {
    "code": "INSUFFICIENT_POINTS",
    "message": "You need 50 more points to redeem this reward",
    "details": {
      "currentBalance": 150,
      "requiredPoints": 200,
      "deficit": 50
    },
    "timestamp": "2024-01-15T10:30:00Z",
    "requestId": "req_abc123"
  }
}
```

### Retry Strategies

**Idempotent Operations** (GET, PUT, DELETE):
- Automatic retry up to 3 times
- Exponential backoff: 1s, 2s, 4s
- Circuit breaker after 5 consecutive failures

**Non-Idempotent Operations** (POST):
- No automatic retry
- Use idempotency keys for safe retry
- Client must explicitly retry with same idempotency key

**Real-Time Operations** (WebSocket):
- Automatic reconnection with exponential backoff
- Resume from last known state
- Maximum 10 reconnection attempts

### Graceful Degradation

**AI Character Service Down:**
- Show cached recent responses
- Display "AI temporarily unavailable" message
- Allow viewing conversation history

**Location Service Down:**
- Use last known location (with timestamp)
- Disable real-time crowd counts
- Show cached hotspot data

**Payment Service Down:**
- Queue subscription requests
- Process when service recovers
- Notify user of delayed activation

## Testing Strategy

### Dual Testing Approach

VIBE requires both unit testing and property-based testing for comprehensive coverage:

**Unit Tests** focus on:
- Specific examples of core functionality
- Edge cases (empty inputs, boundary values, invalid data)
- Error conditions and exception handling
- Integration points between services
- Mock external dependencies (LLM API, Maps API, Payment Gateway)

**Property-Based Tests** focus on:
- Universal properties that hold for all inputs
- Invariants that must be maintained (balance accuracy, uniqueness constraints)
- Round-trip properties (serialization, data persistence)
- Metamorphic properties (conversion rates, distance calculations)
- Comprehensive input coverage through randomization

### Property-Based Testing Configuration

**Framework Selection:**
- **JavaScript/TypeScript**: fast-check library
- **Python**: Hypothesis library

**Test Configuration:**
- Minimum 100 iterations per property test (due to randomization)
- Seed-based reproducibility for failed tests
- Shrinking enabled to find minimal failing examples
- Timeout: 30 seconds per property test

**Test Tagging:**
Each property test must include a comment referencing the design property:
```typescript
// Feature: vibe-campus-app, Property 11: Point Balance Accuracy
test('point balance equals earned minus redeemed', async () => {
  // property test implementation
});
```

### Test Coverage Requirements

**Minimum Coverage Targets:**
- Line coverage: 80%
- Branch coverage: 75%
- Function coverage: 85%
- Property test coverage: All 47 correctness properties

### Testing Priorities

**Critical Path (Must Test):**
1. Point earning and redemption (Properties 11-18)
2. Digital ID generation and verification (Properties 25-29)
3. Location tracking and crowd counting (Properties 3-6)
4. Flash deal proximity and expiration (Properties 19-24)
5. Authentication and authorization (Property 33)

**High Priority:**
1. AI character response time (Property 1)
2. Isolation detection and nudging (Properties 8-10)
3. Subscription management (Properties 30-32)
4. Analytics accuracy (Properties 35-40)

**Medium Priority:**
1. Conversation history (Property 2)
2. Hotspot management (Properties 41-42)
3. Notification delivery (Property 47)
4. Data deletion (Property 34)

### Integration Testing

**External Service Integration:**
- Mock LLM API responses for consistent testing
- Use test payment gateway in staging environment
- Stub Maps API with predefined locations
- Test WebSocket reconnection scenarios

**End-to-End Scenarios:**
1. Complete user journey: Register → Verify Email → Earn Points → Redeem Reward
2. Business journey: Create Flash Deal → Students Redeem → View Analytics
3. Admin journey: Add Hotspot → Students Visit → Mark Attendance
4. Isolation detection: User stays in residence → Receive nudge → Visit hotspot

### Performance Testing

**Load Testing Targets:**
- 10,000 concurrent users per campus
- 1,000 location updates per second
- 500 AI character conversations per minute
- 100 flash deal redemptions per second

**Response Time SLAs:**
- API endpoints: < 200ms (p95)
- AI character responses: < 2 seconds (p99)
- Location updates: < 100ms (p95)
- Push notifications: < 5 seconds delivery

### Security Testing

**Authentication Testing:**
- Brute force protection (rate limiting)
- Token expiration and refresh
- Session hijacking prevention
- Email verification bypass attempts

**Authorization Testing:**
- Role-based access control
- Cross-tenant data access prevention
- Privilege escalation attempts

**Data Privacy Testing:**
- Location data encryption at rest
- PII masking in logs
- Data deletion verification
- GDPR compliance validation

### Monitoring and Observability

**Key Metrics:**
- API response times (p50, p95, p99)
- Error rates by endpoint
- Active user count by campus
- Point transaction volume
- Flash deal conversion rates
- AI character response times

**Alerting Thresholds:**
- Error rate > 1%: Warning
- Error rate > 5%: Critical
- API response time p95 > 500ms: Warning
- Database connection pool > 80%: Warning
- Failed payment transactions > 10/hour: Critical

**Logging Strategy:**
- Structured JSON logs
- Request ID tracing across services
- PII redaction in logs
- 30-day log retention
- Centralized log aggregation (ELK stack)
