## TABLE OF CONTENTS

1. [OVERVIEW](#1-overview)
2. [BUSINESS FLOW](#2-business-flow)
3. [API SPECIFICATIONS](#3-api-specifications)
4. [DATABASE SCHEMA](#4-database-schema)
5. [WEBSOCKET EVENTS](#5-websocket-events)
6. [ALERT RULES](#6-alert-rules)
7. [ERROR HANDLING](#7-error-handling)
8. [IMPLEMENTATION](#8-implementation)
9. [TESTING](#9-testing)

---

## 1. OVERVIEW

### 1.1 Purpose

Real-time monitoring, xatoliklarni aniqlash, tizim holatini kuzatish va avtomatik alert yuborish tizimini tavsiflash.

### 1.2 Scope

- Real-time dashboard monitoring
- System health checks
- Performance metrics tracking
- Turnstile status monitoring
- Error detection and alerts
- Alert priority management
- Incident logging

### 1.3 Key Features

- ✅ Real-time WebSocket updates (1 soniya interval)
- ✅ Automatic alert generation
- ✅ Priority-based alert routing
- ✅ Multi-channel notifications (SMS, Email, Push)
- ✅ Performance metrics (CPU, RAM, Response time)
- ✅ Turnstile health monitoring
- ✅ Error pattern detection
- ✅ Alert acknowledgement system
- ✅ Historical alert analysis

### 1.4 Monitoring Categories

```yaml
System Monitoring:
  - Server health (CPU, RAM, Disk)
  - Database performance
  - API response times
  - Error rates

Business Monitoring:
  - Real-time sales
  - Entry statistics
  - Turnstile status
  - Operator activity

Security Monitoring:
  - Failed login attempts
  - Suspicious activities
  - Unauthorized access
  - Data breaches

Performance Monitoring:
  - Query execution time
  - Cache hit rate
  - WebSocket connections
  - Concurrent users
```

---

## 2. BUSINESS FLOW

### 2.1 Real-time Monitoring Flow

```
┌─────────────────────────────────────────────────────────────┐
│              REAL-TIME MONITORING JARAYONI                   │
└─────────────────────────────────────────────────────────────┘

[SYSTEM START]
    ↓
[STEP 1: MONITORING SERVISINI ISHGA TUSHIRISH]
├─ Initialize monitoring service
├─ Connect to Redis for metrics storage
├─ Start WebSocket server
├─ Register health check endpoints
├─ Load alert rules from database
    ↓
[STEP 2: METRICS COLLECTION (Har 1 soniyada)]
├─ PARALLEL TASKS:
│
│  [Task 1: System Metrics]
│  ├─ CPU usage: process.cpuUsage()
│  ├─ Memory: process.memoryUsage()
│  ├─ Disk space: diskusage.check()
│  └─ Store in Redis: `metrics:system:${timestamp}`
│
│  [Task 2: Database Metrics]
│  ├─ Active connections: pg.pool.totalCount
│  ├─ Idle connections: pg.pool.idleCount
│  ├─ Query duration: AVG(queryTime)
│  └─ Store in Redis: `metrics:db:${timestamp}`
│
│  [Task 3: Application Metrics]
│  ├─ Active sessions: COUNT(Session WHERE isActive)
│  ├─ WebSocket connections: ws.clients.size
│  ├─ API requests/sec: counter/interval
│  ├─ Error rate: errors/total * 100
│  └─ Store in Redis: `metrics:app:${timestamp}`
│
│  [Task 4: Business Metrics]
│  ├─ Current visitors: Redis GET stats:current_visitors
│  ├─ Today's sales: Redis GET stats:daily:today
│  ├─ Tickets sold: Redis GET stats:tickets:today
│  ├─ Active operators: COUNT(Shift WHERE status=OPEN)
│  └─ Store in Redis: `metrics:business:${timestamp}`
│
│  [Task 5: Turnstile Status]
│  ├─ FOR EACH turnstile:
│  │  ├─ Ping device (TCP socket)
│  │  ├─ Check response time
│  │  ├─ Update isOnline status
│  │  └─ Store lastPingAt
│  └─ Store in Redis: `turnstile:status:${id}`
│
    ↓
[STEP 3: THRESHOLD CHECKING]
├─ FOR EACH metric:
│  ├─ Compare with threshold
│  ├─ IF exceeded:
│  │  ├─ Check alert history (avoid spam)
│  │  ├─ Generate alert if needed
│  │  └─ Queue notification
│
├─ Example thresholds:
│  ├─ CPU > 80% → Warning
│  ├─ Memory > 85% → Warning
│  ├─ Disk < 10% → Critical
│  ├─ Response time > 1000ms → Warning
│  ├─ Error rate > 5% → Critical
│  └─ Turnstile offline > 5min → High
    ↓
[STEP 4: WEBSOCKET BROADCAST]
├─ Build dashboard update payload:
│  └─ {
│      systemHealth: {...},
│      businessMetrics: {...},
│      alerts: [...],
│      turnstileStatus: [...]
│    }
│
├─ Broadcast to all connected clients:
│  └─ ws.clients.forEach(client => {
│      if (client.readyState === OPEN) {
│        client.send(JSON.stringify(data))
│      }
│    })
│
├─ Time: ~50-100ms
    ↓
[STEP 5: ALERT PROCESSING]
├─ IF new alerts generated:
│
│  [5.1: Alert Categorization]
│  ├─ Determine severity:
│  │  ├─ LOW: Informational
│  │  ├─ MEDIUM: Needs attention
│  │  ├─ HIGH: Urgent
│  │  └─ CRITICAL: Immediate action
│
│  [5.2: Alert Deduplication]
│  ├─ Check if similar alert exists (last 5 min)
│  ├─ If exists: Increment count, update timestamp
│  ├─ If not: Create new alert
│
│  [5.3: Notification Routing]
│  ├─ Based on severity:
│  │  ├─ LOW → Dashboard only
│  │  ├─ MEDIUM → Dashboard + Email
│  │  ├─ HIGH → Dashboard + Email + SMS
│  │  └─ CRITICAL → All channels + Phone call
│
│  [5.4: Send Notifications]
│  ├─ Dashboard: WebSocket push (immediate)
│  ├─ Email: Queue job (send in 30s)
│  ├─ SMS: Queue job (send in 10s)
│  └─ Phone: Immediate call (Twilio API)
    ↓
[STEP 6: DATA RETENTION]
├─ Redis: Keep last 1 hour (detailed)
├─ Database: Aggregate to 5-minute intervals
├─ Long-term: Daily aggregates only
├─ Cleanup old data (>30 days)
    ↓
[REPEAT] → Go back to STEP 2 (after 1 second)

═══════════════════════════════════════════════════════════════

ALERT GENERATION EXAMPLE:

[High CPU Detected: 85%]
    ↓
[Create Alert Record]
├─ type: "HIGH_CPU_USAGE"
├─ severity: "WARNING"
├─ message: "Server CPU usage at 85%"
├─ threshold: 80
├─ currentValue: 85
├─ timestamp: NOW()
    ↓
[Check Duplication]
├─ Query: Last alert of same type in 5 minutes?
├─ If found:
│  └─ UPDATE alert SET
│      occurrenceCount++,
│      lastOccurrence=NOW()
├─ If not found:
│  └─ Create new alert
    ↓
[Determine Recipients]
├─ Severity: WARNING
├─ Recipients:
│  ├─ Dashboard: All admins + technicals
│  └─ Email: technical@smartentry.uz
    ↓
[Queue Notifications]
├─ Dashboard: Immediate (WebSocket)
├─ Email: Queue with 30s delay
    ↓
[Log to Database]
    ↓
[END]
```

### 2.2 Xatoliklarni Monitoring Flow

```
┌─────────────────────────────────────────────────────────────┐
│              XATOLIKLARNI KUZATISH JARAYONI                  │
└─────────────────────────────────────────────────────────────┘

[Application Error Occurs]
    ↓
[STEP 1: ERROR CAPTURE]
├─ Middleware catches error
├─ Extract error details:
│  ├─ Error type
│  ├─ Error message
│  ├─ Stack trace
│  ├─ Request context (URL, method, user)
│  ├─ Timestamp
│  └─ Environment info
    ↓
[STEP 2: ERROR CLASSIFICATION]
├─ Determine error level:
│  ├─ DEBUG: Development only
│  ├─ INFO: Informational
│  ├─ WARNING: Potential issue
│  ├─ ERROR: Handled error
│  └─ CRITICAL: System failure
│
├─ Determine error category:
│  ├─ DATABASE_ERROR
│  ├─ NETWORK_ERROR
│  ├─ VALIDATION_ERROR
│  ├─ AUTHORIZATION_ERROR
│  ├─ EXTERNAL_SERVICE_ERROR
│  └─ UNKNOWN_ERROR
    ↓
[STEP 3: ERROR LOGGING]
├─ Write to SystemLog table:
│  └─ INSERT INTO SystemLog (
│      level, module, message,
│      stackTrace, data, timestamp
│    )
│
├─ Write to file (optional):
│  └─ logs/error-YYYY-MM-DD.log
│
├─ Send to external logging (optional):
│  └─ Sentry / LogRocket / CloudWatch
    ↓
[STEP 4: ERROR PATTERN DETECTION]
├─ Check error frequency:
│  └─ Query: COUNT(*) WHERE
│      module=? AND level=?
│      AND timestamp > NOW() - 5min
│
├─ IF count > threshold (e.g., 10 errors in 5 min):
│  └─ Create CRITICAL alert:
│     "Multiple errors detected in [module]"
    ↓
[STEP 5: AUTO-RECOVERY ATTEMPT]
├─ Based on error type:
│
│  [DATABASE_ERROR]
│  ├─ Retry connection
│  ├─ If failed 3 times:
│  │  └─ Create CRITICAL alert
│
│  [NETWORK_ERROR]
│  ├─ Retry request (exponential backoff)
│  ├─ Max 3 retries
│
│  [EXTERNAL_SERVICE_ERROR]
│  ├─ Use fallback service
│  └─ Or queue for later
    ↓
[STEP 6: NOTIFICATION]
├─ IF severity >= ERROR:
│  ├─ Dashboard: Real-time alert
│  ├─ Email: To technical team
│  └─ IF CRITICAL: SMS + Phone call
    ↓
[STEP 7: ERROR AGGREGATION]
├─ Every 5 minutes:
│  ├─ Aggregate errors by type
│  ├─ Create summary report
│  └─ Send to admin dashboard
    ↓
[END]

═══════════════════════════════════════════════════════════════

CRITICAL ERROR EXAMPLE:

[Database Connection Lost]
    ↓
[Attempt Reconnection]
├─ Try 1: Failed
├─ Try 2: Failed
├─ Try 3: Failed
    ↓
[Create CRITICAL Alert]
├─ Type: "DATABASE_OFFLINE"
├─ Severity: "CRITICAL"
├─ Message: "Database connection lost after 3 attempts"
├─ Impact: "All operations halted"
    ↓
[Send URGENT Notifications]
├─ Dashboard: Red banner with sound
├─ Email: Immediate to all admins
├─ SMS: To on-call engineer
├─ Phone Call: To CTO (if not acknowledged in 2 min)
    ↓
[System Action]
├─ Switch to maintenance mode
├─ Return 503 to all requests
├─ Display maintenance page
    ↓
[Wait for resolution...]
```

### 2.3 Performance Monitoring Flow

```
┌─────────────────────────────────────────────────────────────┐
│              PERFORMANCE MONITORING JARAYONI                 │
└─────────────────────────────────────────────────────────────┘

[Every 5 seconds]
    ↓
[COLLECT PERFORMANCE METRICS]
├─
├─ [API Response Times]
│  ├─ FOR EACH endpoint:
│  │  ├─ Calculate AVG response time (last 1 min)
│  │  ├─ Calculate P95 response time
│  │  ├─ Calculate P99 response time
│  │  └─ Count requests per second
│  │
│  ├─ Example metrics:
│  │  ├─ POST /tickets: AVG=245ms, P95=450ms, RPS=2.3
│  │  ├─ POST /entries/validate-qr: AVG=180ms, P95=320ms, RPS=8.5
│  │  └─ GET /reports: AVG=1250ms, P95=2300ms, RPS=0.2
│  │
│  └─ Store in Redis: `perf:api:${endpoint}:${timestamp}`
│
├─ [Database Query Performance]
│  ├─ Track slow queries (>500ms)
│  ├─ Log query with execution plan
│  ├─ Alert if consistent slow queries
│  └─ Example:
│     "SELECT * FROM Ticket WHERE..." took 1250ms
│
├─ [Cache Performance]
│  ├─ Cache hit rate = hits / (hits + misses) * 100
│  ├─ Example: 2450 hits, 150 misses = 94.2% hit rate
│  ├─ Alert if hit rate < 80%
│  └─ Store in Redis: `perf:cache:${timestamp}`
│
├─ [Network Latency]
│  ├─ Ping external services
│  ├─ Measure round-trip time
│  └─ Example:
│     ├─ Payment Gateway: 89ms
│     ├─ SMS Provider: 156ms
│     └─ Cloud Storage: 45ms
│
└─ [Resource Usage]
   ├─ CPU per process
   ├─ Memory per process
   ├─ Open file descriptors
   └─ Network connections
    ↓
[ANALYZE TRENDS]
├─ Compare with historical data (last hour, day, week)
├─ Detect anomalies:
│  ├─ Sudden spike in response time
│  ├─ Gradual increase in memory usage
│  └─ Drop in cache hit rate
│
├─ Example anomaly:
│  "API response time increased by 300% in last 10 minutes"
    ↓
[GENERATE ALERTS IF NEEDED]
├─ IF response time > threshold:
│  └─ Create alert: "API_SLOW_RESPONSE"
│
├─ IF cache hit rate < 80%:
│  └─ Create alert: "CACHE_EFFICIENCY_LOW"
│
├─ IF memory usage > 85%:
│  └─ Create alert: "MEMORY_HIGH"
    ↓
[OPTIMIZATION SUGGESTIONS]
├─ IF slow queries detected:
│  └─ Suggest: "Add index on Ticket.soldAt"
│
├─ IF cache miss rate high:
│  └─ Suggest: "Increase cache TTL for category data"
│
├─ IF CPU spike during specific operation:
│  └─ Suggest: "Optimize report generation algorithm"
    ↓
[STORE METRICS]
├─ Short-term (Redis): Last 1 hour (5-second intervals)
├─ Medium-term (DB): Last 7 days (1-minute aggregates)
├─ Long-term (DB): Last 90 days (1-hour aggregates)
    ↓
[UPDATE DASHBOARD]
├─ WebSocket push to all connected clients
├─ Update performance graphs in real-time
    ↓
[END]
```

---

## 3. API SPECIFICATIONS

### 3.1 Get System Health

#### **GET** `/api/v1/monitoring/health`

**Description:**  
Tizim holatini tekshirish (health check endpoint).

**Headers:**

```http
Authorization: Bearer {accessToken}
```

**Success Response (200 OK):**

```json
{
  "status": "healthy",
  "timestamp": "2025-11-05T15:30:00.000Z",
  "uptime": 345678,
  "checks": {
    "database": {
      "status": "healthy",
      "responseTime": 12,
      "activeConnections": 8,
      "maxConnections": 100
    },
    "redis": {
      "status": "healthy",
      "responseTime": 3,
      "memoryUsage": 45.6,
      "connectedClients": 12
    },
    "turnstiles": {
      "status": "healthy",
      "total": 5,
      "online": 5,
      "offline": 0
    },
    "externalServices": {
      "paymentGateway": {
        "status": "healthy",
        "responseTime": 89
      },
      "smsProvider": {
        "status": "healthy",
        "responseTime": 156
      }
    }
  },
  "metrics": {
    "cpu": 45.2,
    "memory": 68.5,
    "disk": 42.3
  }
}
```

**Error Response (503 Service Unavailable):**

```json
{
  "status": "unhealthy",
  "timestamp": "2025-11-05T15:30:00.000Z",
  "checks": {
    "database": {
      "status": "unhealthy",
      "error": "Connection timeout after 5 seconds",
      "lastSuccessful": "2025-11-05T15:25:00.000Z"
    },
    "redis": {
      "status": "healthy"
    }
  },
  "criticalIssues": ["Database connection lost", "All operations halted"]
}
```

---

### 3.2 Get Real-time Metrics

#### **GET** `/api/v1/monitoring/metrics`

**Description:**  
Real-time metrikalarni olish.

**Query Parameters:**

```typescript
interface MetricsQuery {
  category?: "system" | "business" | "performance";
  period?: "realtime" | "1h" | "24h" | "7d";
  interval?: "1s" | "5s" | "1m" | "5m" | "1h";
}
```

**Example Request:**

```http
GET /api/v1/monitoring/metrics?category=business&period=realtime
```

**Success Response (200 OK):**

```json
{
  "status": "success",
  "data": {
    "category": "business",
    "period": "realtime",
    "timestamp": "2025-11-05T15:30:00.000Z",
    "metrics": {
      "currentVisitors": 187,
      "todaySales": {
        "amount": 19600000,
        "tickets": 424,
        "trend": "+8.5%"
      },
      "activeOperators": 3,
      "activeShifts": 3,
      "peakHour": {
        "hour": "14:00-15:00",
        "visitors": 89,
        "sales": 4450000
      },
      "turnstiles": {
        "total": 5,
        "active": 5,
        "averageProcessingTime": 245
      }
    },
    "lastUpdate": "2025-11-05T15:30:00.000Z",
    "nextUpdate": "2025-11-05T15:30:01.000Z"
  }
}
```

---

### 3.3 Get Active Alerts

#### **GET** `/api/v1/monitoring/alerts`

**Description:**  
Faol alertlarni olish.

**Query Parameters:**

```typescript
interface AlertsQuery {
  status?: "active" | "resolved" | "acknowledged" | "all";
  severity?: "LOW" | "MEDIUM" | "HIGH" | "CRITICAL";
  type?: string;
  limit?: number;
  offset?: number;
}
```

**Example Request:**

```http
GET /api/v1/monitoring/alerts?status=active&severity=HIGH
```

**Success Response (200 OK):**

```json
{
  "status": "success",
  "data": {
    "alerts": [
      {
        "id": "alert-001",
        "type": "TURNSTILE_OFFLINE",
        "severity": "HIGH",
        "status": "ACTIVE",
        "title": "Turniket offline",
        "message": "Gate 1 turniketi 10 daqiqadan beri javob bermayapti",
        "source": "TURNSTILE",
        "sourceId": "turnstile-001",
        "sourceName": "Gate 1 - Main Entrance",
        "createdAt": "2025-11-05T15:20:00.000Z",
        "lastOccurrence": "2025-11-05T15:30:00.000Z",
        "occurrenceCount": 5,
        "isAcknowledged": false,
        "acknowledgedBy": null,
        "acknowledgedAt": null,
        "metadata": {
          "lastPing": "2025-11-05T15:19:45.000Z",
          "ipAddress": "192.168.1.101",
          "port": 8080
        }
      },
      {
        "id": "alert-002",
        "type": "HIGH_MEMORY_USAGE",
        "severity": "HIGH",
        "status": "ACTIVE",
        "title": "Yuqori xotira ishlatilishi",
        "message": "Server xotirasi 87% ishlatilmoqda",
        "source": "SYSTEM",
        "createdAt": "2025-11-05T15:28:00.000Z",
        "threshold": 85,
        "currentValue": 87,
        "isAcknowledged": true,
        "acknowledgedBy": {
          "id": "user-001",
          "name": "Technical Admin"
        },
        "acknowledgedAt": "2025-11-05T15:29:00.000Z"
      }
    ],
    "pagination": {
      "total": 2,
      "limit": 20,
      "offset": 0,
      "hasMore": false
    },
    "summary": {
      "critical": 0,
      "high": 2,
      "medium": 3,
      "low": 5,
      "total": 10
    }
  },
  "timestamp": "2025-11-05T15:30:00.000Z"
}
```

---

### 3.4 Acknowledge Alert

#### **POST** `/api/v1/monitoring/alerts/{alertId}/acknowledge`

**Description:**  
Alertni tasdiqlash (acknowledgement).

**Request Body:**

```typescript
interface AcknowledgeAlertDto {
  note?: string; // Optional note
}
```

**Example Request:**

```json
{
  "note": "Texnik xodim yuborildi. 15 daqiqada tuzatiladi"
}
```

**Success Response (200 OK):**

```json
{
  "status": "success",
  "data": {
    "alert": {
      "id": "alert-001",
      "status": "ACKNOWLEDGED",
      "acknowledgedBy": {
        "id": "user-001",
        "name": "Technical Admin"
      },
      "acknowledgedAt": "2025-11-05T15:31:00.000Z",
      "note": "Texnik xodim yuborildi. 15 daqiqada tuzatiladi"
    }
  },
  "message": "Alert tasdiqlandi",
  "timestamp": "2025-11-05T15:31:00.000Z"
}
```

---

### 3.5 Resolve Alert

#### **POST** `/api/v1/monitoring/alerts/{alertId}/resolve`

**Description:**  
Alertni hal qilish (resolve).

**Request Body:**

```typescript
interface ResolveAlertDto {
  resolution: string; // Required - Qanday hal qilindi
}
```

**Example Request:**

```json
{
  "resolution": "Turniket qayta ishga tushirildi. Router restart qilindi."
}
```

**Success Response (200 OK):**

```json
{
  "status": "success",
  "data": {
    "alert": {
      "id": "alert-001",
      "status": "RESOLVED",
      "resolvedBy": {
        "id": "user-002",
        "name": "Technical Engineer"
      },
      "resolvedAt": "2025-11-05T15:45:00.000Z",
      "resolution": "Turniket qayta ishga tushirildi. Router restart qilindi.",
      "duration": "25 minutes"
    }
  },
  "message": "Alert hal qilindi",
  "timestamp": "2025-11-05T15:45:00.000Z"
}
```

---

## 4. DATABASE SCHEMA

### 4.2 SystemLog Model

```prisma
// SystemLog - Tizim loglari va xatoliklar
model SystemLog {
  id              String    @id @default(uuid())  // Log darajasi (level)
  level           LogLevel    // DEBUG, INFO, WARNING, ERROR, CRITICAL
  
  // Log manbai
  module          String    // Qaysi modulda (AUTH, TICKET, ENTRY, etc.)
  source          String?   // Aniq manba (class.method yoki file:line)
  
  // Xabar
  message         String              // Asosiy xabar
  stackTrace      String?   @db.Text  // Stack trace (xatoliklar uchun)

  // Kontekst ma'lumotlari
  data            Json?     // Qo'shimcha ma'lumotlar (JSON formatda)
  userId          String?   // Agar foydalanuvchi bilan bog'liq bo'lsa

  // Request ma'lumotlari (agar API request bilan bog'liq bo'lsa)
  requestId       String?   // Unique request ID (tracing uchun)
  requestMethod   String?   // HTTP method (GET, POST, etc.)
  requestUrl      String?   // Request URL
  ipAddress       String?   // Client IP address
  userAgent       String?   // User agent string

  // Response ma'lumotlari
  statusCode      Int?      // HTTP status code
  responseTime    Int?      // Response time (milliseconds)

  // Vaqt
  createdAt       DateTime  @default(now())  // Log yozilgan vaqt

  // Munosabatlar
  user            User?     @relation(fields: [userId], references: [id], onDelete: SetNull)

  // Indexlar (tez qidiruv va analiz uchun)
  @@index([level])               // Log darajasi bo'yicha
  @@index([module])              // Modul bo'yicha
  @@index([createdAt])           // Vaqt bo'yicha
  @@index([level, module])       // Level + module kombinatsiyasi
  @@index([userId])              // Foydalanuvchi bo'yicha
  @@index([requestId])           // Request tracing uchun
  @@index([createdAt, level])    // Vaqt + level (alert detection uchun)
}

// Log darajasi
enum LogLevel {
  DEBUG     // Debug ma'lumotlar (development only)
  INFO      // Informatsion xabarlar
  WARNING   // Ogohlantirishlar (potensial muammo)
  ERROR     // Xatoliklar (handled)
  CRITICAL  // Kritik xatoliklar (system failure)
}
```

### 4.3 PerformanceMetric Model

```prisma
// PerformanceMetric - Performance metrikalarini saqlash (aggregated data)
model PerformanceMetric {
  id              String    @id @default(uuid())
  // Metrika kategoriyasi
  category        String    // SYSTEM, DATABASE, API, CACHE, BUSINESS
  metricName      String    // CPU_USAGE, MEMORY_USAGE, RESPONSE_TIME, etc.

  // Metrika qiymatlari
  value           Decimal   @db.Decimal(10, 2)  // Asosiy qiymat
  minValue        Decimal?  @db.Decimal(10, 2)  // Minimal qiymat (interval ichida)
  maxValue        Decimal?  @db.Decimal(10, 2)  // Maksimal qiymat
  avgValue        Decimal?  @db.Decimal(10, 2)  // O'rtacha qiymat

  // O'lchov birligi
  unit            String?   // Percent, MB, ms, count, etc.

  // Vaqt oralig'i
  timestamp       DateTime  // Bu metrika qachongi
  interval        String    // 1s, 5s, 1m, 5m, 1h, 1d (agregatsiya intervali)

  // Qo'shimcha kontekst
  tags            Json?     // Qo'shimcha taglar (JSON: {server: "prod-1", region: "uz"})
  metadata        Json?     // Qo'shimcha ma'lumotlar

  // Audit
  createdAt       DateTime  @default(now())

  // Indexlar (time-series data uchun optimallashtirilgan)
  @@index([category, metricName])           // Metrika turi bo'yicha
  @@index([timestamp])                      // Vaqt bo'yicha
  @@index([category, metricName, timestamp]) // Kombinatsiya (eng ko'p ishlatiladigan)
  @@index([interval, timestamp])            // Interval bo'yicha
}
```

### 4.4 Notification Model

```prisma
// Notification - Yuborilgan bildirishnomalar
model Notification {
  id              String    @id @default(uuid())
  // Qabul qiluvchi
  userId          String?   // Foydalanuvchi ID (agar user-specific bo'lsa)
  recipientEmail  String?   // Email address
  recipientPhone  String?   // Phone number
  // Bildirishnoma turi
  type            NotificationType  // INFO, WARNING, ERROR, SUCCESS, ALERT
  channel         NotificationChannel  // SYSTEM, EMAIL, SMS, PUSH
  // Bildirishnoma mazmuni
  title           String    // Sarlavha
  message         String    @db.Text  // Asosiy xabar
  // Holat
  status          NotificationStatus @default(PENDING)  // PENDING, SENT, FAILED, READ
  isRead          Boolean   @default(false)  // O'qilganmi (system notifications uchun)
  readAt          DateTime?  // Qachon o'qilgan
  // Yuborish ma'lumotlari
  sentAt          DateTime?  // Qachon yuborilgan
  deliveredAt     DateTime?  // Qachon yetib borgan (agar tracking bo'lsa)
  failedAt        DateTime?  // Agar yuborilmagan bo'lsa
  errorMessage    String?    // Xatolik xabari (agar failed bo'lsa)
  // Qayta urinishlar (retry logic)
  retryCount      Int       @default(0)  // Necha marta qayta urinilgan
  maxRetries      Int       @default(3)  // Maksimal urinishlar soni
  nextRetryAt     DateTime?  // Keyingi urinish vaqti
  // Bog'liq entity (agar biror entity bilan bog'liq bo'lsa)
  relatedEntity   String?   // Entity turi (Alert, Shift, Ticket)
  relatedId       String?   // Entity ID
  // Qo'shimcha ma'lumotlar
  data            Json?     // Qo'shimcha JSON data
  metadata        Json?     // Metadata (provider response, tracking ID, etc.)
  // Priority
  priority        Int       @default(0)  // 0=normal, 1=high, 2=urgent
  // Expiration (vaqtinchalik bildirishnomalar uchun)
  expiresAt       DateTime?  // Qachon eskiradi
  // Audit
  createdAt       DateTime  @default(now())
  updatedAt       DateTime  @updatedAt
  // Munosabatlar
  user            User?     @relation(fields: [userId], references: [id], onDelete: Cascade)
  // Indexlar
  @@index([userId])                  // User bo'yicha
  @@index([status])                  // Holat bo'yicha
  @@index([isRead])                  // O'qilganlik bo'yicha
  @@index([createdAt])               // Vaqt bo'yicha
  @@index([userId, isRead])          // User + unread
  @@index([status, nextRetryAt])     // Retry queue uchun
  @@index([channel, status])         // Channel bo'yicha statistika
}

// Bildirishnoma turi
enum NotificationType {
  INFO      // Informatsion
  WARNING   // Ogohlantirish
  ERROR     // Xatolik
  SUCCESS   // Muvaffaqiyatli
  ALERT     // Alert
}

// Bildirishnoma kanali
enum NotificationChannel {
  SYSTEM    // Tizim ichidagi bildirishnoma (dashboard)
  EMAIL     // Email orqali
  SMS       // SMS orqali
  PUSH      // Push notification (mobil app)
  WEBHOOK   // Webhook (external integration)
}

// Bildirishnoma holati
enum NotificationStatus {
  PENDING   // Kutilmoqda (queue'da)
  SENT      // Yuborildi
  DELIVERED // Yetib bordi
  FAILED    // Yuborilmadi (xatolik)
  READ      // O'qildi
}
```

### 4.5 Turnstile Updates (Monitoring Fields)

```prisma
// Turnstile modeliga qo'shimcha monitoring fieldlar
model Turnstile {
  // ... existing fields ...

  // Health monitoring
  isOnline        Boolean   @default(true)   // Online/Offline holati
  lastPingAt      DateTime?                  // Oxirgi ping vaqti
  lastPingResponse Int?                      // Oxirgi ping response time (ms)
  consecutiveFailures Int   @default(0)      // Ketma-ket muvaffaqiyatsiz pinglar
  // Performance metrics
  avgResponseTime Int?                   // O'rtacha javob vaqti (ms)
  totalRequests   Int       @default(0)  // Jami requestlar
  successRequests Int       @default(0)  // Muvaffaqiyatli requestlar
  failedRequests  Int       @default(0)  // Muvaffaqiyatsiz requestlar

  // Maintenance
  lastMaintenanceAt DateTime?  // Oxirgi texnik xizmat
  nextMaintenanceAt DateTime?  // Keyingi rejalashtirilgan texnik xizmat
  maintenanceNotes  String?    // Texnik xizmat izohlari

  // ... existing relations ...

  alerts          Alert[]   // Ushbu turniket bilan bog'liq alertlar
}
```

### 4.6 User Updates (Notification Preferences)

```prisma
// User modeliga qo'shimcha notification preferences
model User {
  // ... existing fields ...

  // Notification preferences (JSON)
  notificationPreferences Json?  // {
                                 //   email: { enabled: true, alerts: true },
                                 //   sms: { enabled: false },
                                 //   push: { enabled: true }
                                 // }

  // ... existing relations ...

  notifications   Notification[]
  acknowledgedAlerts Alert[] @relation("AlertAcknowledger")
  resolvedAlerts     Alert[] @relation("AlertResolver")
  systemLogs         SystemLog[]
}
```

---

## 5. WEBSOCKET EVENTS

### 5.1 Event Types

```typescript
// WebSocket event types for real-time monitoring

// 1. Metrics Update (Har 1 soniyada)
interface MetricsUpdateEvent {
  event: "metrics.update";
  data: {
    timestamp: string;
    system: {
      cpu: number; // 0-100
      memory: number; // 0-100
      disk: number; // 0-100
    };
    business: {
      currentVisitors: number;
      todaySales: number;
      activeOperators: number;
    };
    performance: {
      avgResponseTime: number;
      requestsPerSecond: number;
    };
  };
  timestamp: string;
}

// 2. Alert Created
interface AlertCreatedEvent {
  event: "alert.created";
  data: {
    id: string;
    type: string;
    severity: "LOW" | "MEDIUM" | "HIGH" | "CRITICAL";
    title: string;
    message: string;
    source: string;
    sourceId?: string;
    timestamp: string;
  };
  timestamp: string;
}

// 3. Alert Acknowledged
interface AlertAcknowledgedEvent {
  event: "alert.acknowledged";
  data: {
    id: string;
    acknowledgedBy: {
      id: string;
      name: string;
    };
    note?: string;
    timestamp: string;
  };
  timestamp: string;
}

// 4. Alert Resolved
interface AlertResolvedEvent {
  event: "alert.resolved";
  data: {
    id: string;
    resolvedBy: {
      id: string;
      name: string;
    };
    resolution: string;
    timestamp: string;
  };
  timestamp: string;
}

// 5. Turnstile Status Change
interface TurnstileStatusEvent {
  event: "turnstile.status";
  data: {
    turnstileId: string;
    name: string;
    isOnline: boolean;
    lastPingAt?: string;
    responseTime?: number;
  };
  timestamp: string;
}

// 6. System Error
interface SystemErrorEvent {
  event: "system.error";
  data: {
    level: "WARNING" | "ERROR" | "CRITICAL";
    module: string;
    message: string;
    stackTrace?: string;
    timestamp: string;
  };
  timestamp: string;
}

// 7. Performance Alert
interface PerformanceAlertEvent {
  event: "performance.alert";
  data: {
    metric: string;
    threshold: number;
    currentValue: number;
    severity: "LOW" | "MEDIUM" | "HIGH";
    message: string;
  };
  timestamp: string;
}
```

### 5.2 WebSocket Connection Flow

```typescript
// Client-side WebSocket connection
const ws = new WebSocket(
  "wss://api.smartentry.uz/ws/monitoring?token=JWT_TOKEN"
);

// Connection opened
ws.onopen = () => {
  console.log("✅ Monitoring WebSocket connected");

  // Subscribe to specific channels
  ws.send(
    JSON.stringify({
      action: "subscribe",
      channels: ["metrics", "alerts", "turnstiles"],
    })
  );
};

// Receive messages
ws.onmessage = (event) => {
  const message = JSON.parse(event.data);

  switch (message.event) {
    case "metrics.update":
      updateDashboardMetrics(message.data);
      break;

    case "alert.created":
      showAlertNotification(message.data);
      playAlertSound(message.data.severity);
      break;

    case "turnstile.status":
      updateTurnstileStatus(message.data);
      break;

    // ... other event handlers
  }
};

// Connection closed
ws.onclose = () => {
  console.log("❌ Monitoring WebSocket disconnected");
  // Attempt reconnection after 5 seconds
  setTimeout(() => connectWebSocket(), 5000);
};

// Error handling
ws.onerror = (error) => {
  console.error("WebSocket error:", error);
};
```

---

## 6. ALERT RULES

### 6.1 System Alert Rules

```typescript
// Alert rules configuration
const ALERT_RULES = {
  // System metrics
  CPU_USAGE: {
    thresholds: {
      warning: 80, // CPU > 80%
      critical: 95, // CPU > 95%
    },
    checkInterval: 5000, // Check every 5 seconds
    minDuration: 60000, // Must persist for 1 minute
    severity: "HIGH",
    notification: {
      channels: ["DASHBOARD", "EMAIL"],
      recipients: ["technical@smartentry.uz"],
    },
  },

  MEMORY_USAGE: {
    thresholds: {
      warning: 85,
      critical: 95,
    },
    checkInterval: 5000,
    minDuration: 60000,
    severity: "HIGH",
    notification: {
      channels: ["DASHBOARD", "EMAIL"],
      recipients: ["technical@smartentry.uz"],
    },
  },

  DISK_SPACE: {
    thresholds: {
      warning: 15, // < 15% free
      critical: 5, // < 5% free
    },
    checkInterval: 60000, // Check every minute
    minDuration: 300000, // 5 minutes
    severity: "CRITICAL",
    notification: {
      channels: ["DASHBOARD", "EMAIL", "SMS"],
      recipients: ["admin@smartentry.uz", "+998901234567"],
    },
  },

  // Database metrics
  DATABASE_CONNECTIONS: {
    thresholds: {
      warning: 80, // > 80 connections
      critical: 95, // > 95 connections (max=100)
    },
    checkInterval: 5000,
    severity: "MEDIUM",
    notification: {
      channels: ["DASHBOARD", "EMAIL"],
    },
  },

  SLOW_QUERY: {
    thresholds: {
      warning: 1000, // > 1 second
      critical: 5000, // > 5 seconds
    },
    checkInterval: "realtime",
    severity: "MEDIUM",
    notification: {
      channels: ["DASHBOARD"],
    },
  },

  // Application metrics
  API_RESPONSE_TIME: {
    thresholds: {
      warning: 1000, // > 1 second
      critical: 3000, // > 3 seconds
    },
    checkInterval: 5000,
    minDuration: 60000,
    severity: "MEDIUM",
    notification: {
      channels: ["DASHBOARD", "EMAIL"],
    },
  },

  ERROR_RATE: {
    thresholds: {
      warning: 5, // > 5% error rate
      critical: 15, // > 15% error rate
    },
    checkInterval: 60000,
    minDuration: 300000,
    severity: "HIGH",
    notification: {
      channels: ["DASHBOARD", "EMAIL", "SMS"],
    },
  },

  // Turnstile monitoring
  TURNSTILE_OFFLINE: {
    thresholds: {
      warning: 300000, // 5 minutes
      critical: 600000, // 10 minutes
    },
    checkInterval: 10000, // Check every 10 seconds
    severity: "HIGH",
    notification: {
      channels: ["DASHBOARD", "EMAIL", "SMS"],
      recipients: ["technical@smartentry.uz", "+998901234567"],
    },
  },

  TURNSTILE_SLOW_RESPONSE: {
    thresholds: {
      warning: 500, // > 500ms
      critical: 1000, // > 1 second
    },
    checkInterval: 30000,
    minDuration: 180000,
    severity: "MEDIUM",
    notification: {
      channels: ["DASHBOARD"],
    },
  },

  // Business metrics
  NO_SALES: {
    thresholds: {
      warning: 3600000, // No sales for 1 hour during business hours
    },
    checkInterval: 300000, // Check every 5 minutes
    severity: "MEDIUM",
    notification: {
      channels: ["DASHBOARD", "EMAIL"],
      recipients: ["admin@smartentry.uz"],
    },
  },

  HIGH_REFUND_RATE: {
    thresholds: {
      warning: 10, // > 10% refund rate
      critical: 25, // > 25% refund rate
    },
    checkInterval: 3600000, // Check every hour
    severity: "MEDIUM",
    notification: {
      channels: ["DASHBOARD", "EMAIL"],
      recipients: ["admin@smartentry.uz"],
    },
  },
};
```

### 6.2 Alert Deduplication Logic

```typescript
// Alert deduplication to avoid spam
async function createOrUpdateAlert(alertData: CreateAlertDto): Promise<Alert> {
  // Check if similar alert exists in last 5 minutes
  const existingAlert = await prisma.alert.findFirst({
    where: {
      type: alertData.type,
      sourceId: alertData.sourceId,
      isResolved: false,
      createdAt: {
        gte: new Date(Date.now() - 5 * 60 * 1000),
      },
    },
  });

  if (existingAlert) {
    // Update existing alert
    return await prisma.alert.update({
      where: { id: existingAlert.id },
      data: {
        occurrenceCount: { increment: 1 },
        lastOccurrence: new Date(),
        currentValue: alertData.currentValue,
        message: alertData.message,
      },
    });
  } else {
    // Create new alert
    return await prisma.alert.create({
      data: {
        ...alertData,
        occurrenceCount: 1,
        firstOccurrence: new Date(),
        lastOccurrence: new Date(),
      },
    });
  }
}
```

---

## 7. ERROR HANDLING

### 7.1 Custom Exceptions

```typescript
// exceptions/monitoring.exceptions.ts

export class AlertNotFoundException extends HttpException {
  constructor(alertId: string) {
    super(
      {
        status: "error",
        error: {
          code: "ALERT_NOT_FOUND",
          message: "Alert topilmadi",
          details: { alertId },
        },
        timestamp: new Date().toISOString(),
      },
      HttpStatus.NOT_FOUND
    );
  }
}

export class AlertAlreadyResolvedException extends HttpException {
  constructor(alertId: string, resolvedAt: Date) {
    super(
      {
        status: "error",
        error: {
          code: "ALERT_ALREADY_RESOLVED",
          message: "Bu alert allaqachon hal qilingan",
          details: {
            alertId,
            resolvedAt,
            action: "NO_ACTION_REQUIRED",
          },
        },
        timestamp: new Date().toISOString(),
      },
      HttpStatus.BAD_REQUEST
    );
  }
}

export class MonitoringServiceException extends HttpException {
  constructor(service: string, error: any) {
    super(
      {
        status: "error",
        error: {
          code: "MONITORING_SERVICE_ERROR",
          message: `${service} monitoring xizmatida xatolik`,
          details: {
            service,
            error: error.message,
          },
        },
        timestamp: new Date().toISOString(),
      },
      HttpStatus.INTERNAL_SERVER_ERROR
    );
  }
}

export class NotificationSendException extends HttpException {
  constructor(channel: string, recipient: string, error: any) {
    super(
      {
        status: "error",
        error: {
          code: "NOTIFICATION_SEND_FAILED",
          message: "Bildirishnoma yuborishda xatolik",
          details: {
            channel,
            recipient,
            error: error.message,
          },
        },
        timestamp: new Date().toISOString(),
      },
      HttpStatus.INTERNAL_SERVER_ERROR
    );
  }
}
```

---

## 8. IMPLEMENTATION

### 8.1 Monitoring Service

```typescript
// monitoring/monitoring.service.ts
import { Injectable, OnModuleInit } from "@nestjs/common";
import { PrismaService } from "../prisma/prisma.service";
import { WebSocketGateway } from "../websocket/websocket.gateway";
import { NotificationService } from "../notifications/notifications.service";
import * as os from "os";

@Injectable()
export class MonitoringService implements OnModuleInit {
  private monitoringInterval: NodeJS.Timeout;
  private metricsCache: Map<string, any> = new Map();

  constructor(
    private prisma: PrismaService,
    private websocketGateway: WebSocketGateway,
    private notificationService: NotificationService,
    @Inject("REDIS_CLIENT") private redis: Redis
  ) {}

  async onModuleInit() {
    // Start monitoring on application startup
    await this.startMonitoring();
  }

  async startMonitoring() {
    console.log("🔍 Starting monitoring service...");

    // Start metrics collection (every 1 second)
    this.monitoringInterval = setInterval(async () => {
      try {
        await this.collectMetrics();
      } catch (error) {
        console.error("Metrics collection error:", error);
      }
    }, 1000);

    // Start turnstile health check (every 10 seconds)
    setInterval(async () => {
      try {
        await this.checkTurnstileHealth();
      } catch (error) {
        console.error("Turnstile health check error:", error);
      }
    }, 10000);

    // Start performance monitoring (every 5 seconds)
    setInterval(async () => {
      try {
        await this.monitorPerformance();
      } catch (error) {
        console.error("Performance monitoring error:", error);
      }
    }, 5000);
  }

  async collectMetrics() {
    const timestamp = new Date();

    // System metrics
    const systemMetrics = await this.getSystemMetrics();

    // Business metrics
    const businessMetrics = await this.getBusinessMetrics();

    // Application metrics
    const appMetrics = await this.getApplicationMetrics();

    // Store in Redis (short-term - 1 hour)
    await this.redis.setex(
      `metrics:${timestamp.getTime()}`,
      3600,
      JSON.stringify({
        system: systemMetrics,
        business: businessMetrics,
        app: appMetrics,
        timestamp,
      })
    );

    // Check thresholds and generate alerts if needed
    await this.checkThresholds(systemMetrics, businessMetrics, appMetrics);

    // Broadcast to WebSocket clients
    this.websocketGateway.broadcastMetrics({
      system: systemMetrics,
      business: businessMetrics,
      app: appMetrics,
      timestamp,
    });
  }

  private async getSystemMetrics() {
    // CPU usage
    const cpuUsage = (os.loadavg()[0] / os.cpus().length) * 100;

    // Memory usage
    const totalMem = os.totalmem();
    const freeMem = os.freemem();
    const memoryUsage = ((totalMem - freeMem) / totalMem) * 100;

    // Disk usage (simplified - use actual diskusage library)
    const diskUsage = 42.3; // Placeholder

    return {
      cpu: Math.round(cpuUsage * 100) / 100,
      memory: Math.round(memoryUsage * 100) / 100,
      disk: diskUsage,
      uptime: os.uptime(),
    };
  }

  private async getBusinessMetrics() {
    // Get from Redis cache
    const currentVisitors =
      (await this.redis.get("stats:current_visitors")) || "0";
    const todaySales = (await this.redis.get("stats:daily:today")) || "0";

    // Get active operators (from database)
    const activeOperators = await this.prisma.shift.count({
      where: { status: "OPEN" },
    });

    return {
      currentVisitors: parseInt(currentVisitors),
      todaySales: parseFloat(todaySales),
      activeOperators,
    };
  }

  private async getApplicationMetrics() {
    // Database connections
    const dbConnections = await this.prisma.$queryRaw`
      SELECT count(*) as count 
      FROM pg_stat_activity 
      WHERE datname = current_database()
    `;

    // WebSocket connections
    const wsConnections = this.websocketGateway.getConnectionCount();

    // API metrics (from cache)
    const apiMetrics = await this.getAPIMetrics();

    return {
      dbConnections: dbConnections[0].count,
      wsConnections,
      apiRequestsPerSecond: apiMetrics.rps,
      avgResponseTime: apiMetrics.avgResponseTime,
    };
  }

  private async checkThresholds(system: any, business: any, app: any) {
    // Check CPU
    if (system.cpu > ALERT_RULES.CPU_USAGE.thresholds.critical) {
      await this.createAlert({
        type: "HIGH_CPU_USAGE",
        severity: "CRITICAL",
        source: "SYSTEM",
        title: "Kritik CPU yuklamasi",
        message: `Server CPU ${system.cpu}% ishlatilmoqda`,
        threshold: ALERT_RULES.CPU_USAGE.thresholds.critical,
        currentValue: system.cpu,
      });
    } else if (system.cpu > ALERT_RULES.CPU_USAGE.thresholds.warning) {
      await this.createAlert({
        type: "HIGH_CPU_USAGE",
        severity: "WARNING",
        source: "SYSTEM",
        title: "Yuqori CPU yuklamasi",
        message: `Server CPU ${system.cpu}% ishlatilmoqda`,
        threshold: ALERT_RULES.CPU_USAGE.thresholds.warning,
        currentValue: system.cpu,
      });
    }

    // Check Memory
    if (system.memory > ALERT_RULES.MEMORY_USAGE.thresholds.warning) {
      await this.createAlert({
        type: "HIGH_MEMORY_USAGE",
        severity: "HIGH",
        source: "SYSTEM",
        title: "Yuqori xotira ishlatilishi",
        message: `Server xotirasi ${system.memory}% ishlatilmoqda`,
        threshold: ALERT_RULES.MEMORY_USAGE.thresholds.warning,
        currentValue: system.memory,
      });
    }

    // ... other threshold checks
  }

  private async createAlert(alertData: any) {
    // Check for existing similar alert
    const existingAlert = await this.prisma.alert.findFirst({
      where: {
        type: alertData.type,
        isResolved: false,
        createdAt: {
          gte: new Date(Date.now() - 5 * 60 * 1000),
        },
      },
    });

    let alert;
    if (existingAlert) {
      // Update existing
      alert = await this.prisma.alert.update({
        where: { id: existingAlert.id },
        data: {
          occurrenceCount: { increment: 1 },
          lastOccurrence: new Date(),
          currentValue: alertData.currentValue,
        },
      });
    } else {
      // Create new
      alert = await this.prisma.alert.create({
        data: {
          type: alertData.type,
          severity: alertData.severity,
          source: alertData.source,
          sourceId: alertData.sourceId,
          title: alertData.title,
          message: alertData.message,
          threshold: alertData.threshold,
          currentValue: alertData.currentValue,
          occurrenceCount: 1,
          firstOccurrence: new Date(),
          lastOccurrence: new Date(),
        },
      });

      // Send notifications
      await this.sendAlertNotifications(alert);
    }

    // WebSocket broadcast
    this.websocketGateway.broadcastAlert(alert);
  }

  private async sendAlertNotifications(alert: Alert) {
    const rule = ALERT_RULES[alert.type];
    if (!rule || !rule.notification) return;

    const { channels, recipients } = rule.notification;

    // Email notifications
    if (channels.includes("EMAIL")) {
      for (const email of recipients.filter((r) => r.includes("@"))) {
        await this.notificationService.sendEmail({
          to: email,
          subject: `[${alert.severity}] ${alert.title}`,
          body: this.buildAlertEmailBody(alert),
        });
      }
    }

    // SMS notifications
    if (channels.includes("SMS")) {
      for (const phone of recipients.filter((r) => r.startsWith("+"))) {
        await this.notificationService.sendSMS({
          to: phone,
          message: `[${alert.severity}] ${alert.title}: ${alert.message}`,
        });
      }
    }

    // Mark notifications as sent
    await this.prisma.alert.update({
      where: { id: alert.id },
      data: {
        notificationsSent: true,
        notificationLog: {
          channels,
          recipients,
          sentAt: new Date(),
        },
      },
    });
  }

  private async checkTurnstileHealth() {
    const turnstiles = await this.prisma.turnstile.findMany({
      where: { isActive: true },
    });

    for (const turnstile of turnstiles) {
      try {
        const startTime = Date.now();

        // Ping turnstile
        const isOnline = await this.pingTurnstile(
          turnstile.ipAddress,
          turnstile.port
        );

        const responseTime = Date.now() - startTime;

        if (isOnline) {
          // Update status
          await this.prisma.turnstile.update({
            where: { id: turnstile.id },
            data: {
              isOnline: true,
              lastPingAt: new Date(),
              lastPingResponse: responseTime,
              consecutiveFailures: 0,
            },
          });

          // Resolve any existing offline alerts
          await this.resolveAlerts("TURNSTILE_OFFLINE", turnstile.id);
        } else {
          // Increment consecutive failures
          const failures = turnstile.consecutiveFailures + 1;

          await this.prisma.turnstile.update({
            where: { id: turnstile.id },
            data: {
              isOnline: false,
              consecutiveFailures: failures,
            },
          });

          // Create alert if offline > threshold
          const offlineTime =
            Date.now() - (turnstile.lastPingAt?.getTime() || Date.now());

          if (offlineTime > ALERT_RULES.TURNSTILE_OFFLINE.thresholds.warning) {
            await this.createAlert({
              type: "TURNSTILE_OFFLINE",
              severity:
                offlineTime > ALERT_RULES.TURNSTILE_OFFLINE.thresholds.critical
                  ? "CRITICAL"
                  : "HIGH",
              source: "TURNSTILE",
              sourceId: turnstile.id,
              title: "Turniket offline",
              message: `${turnstile.name} ${Math.round(
                offlineTime / 60000
              )} daqiqadan beri javob bermayapti`,
              metadata: {
                ipAddress: turnstile.ipAddress,
                port: turnstile.port,
                lastPing: turnstile.lastPingAt,
                consecutiveFailures: failures,
              },
            });
          }
        }

        // Broadcast status update
        this.websocketGateway.broadcastTurnstileStatus({
          turnstileId: turnstile.id,
          name: turnstile.name,
          isOnline,
          lastPingAt: new Date(),
          responseTime: isOnline ? responseTime : null,
        });
      } catch (error) {
        console.error(`Error checking turnstile ${turnstile.name}:`, error);
      }
    }
  }

  private async pingTurnstile(ip: string, port: number): Promise<boolean> {
    return new Promise((resolve) => {
      const socket = new Socket();
      const timeout = setTimeout(() => {
        socket.destroy();
        resolve(false);
      }, 5000);

      socket.connect(port, ip, () => {
        clearTimeout(timeout);
        socket.destroy();
        resolve(true);
      });

      socket.on("error", () => {
        clearTimeout(timeout);
        resolve(false);
      });
    });
  }

  private async resolveAlerts(type: string, sourceId: string) {
    await this.prisma.alert.updateMany({
      where: {
        type,
        sourceId,
        isResolved: false,
      },
      data: {
        isResolved: true,
        resolvedAt: new Date(),
        resolution: "Auto-resolved: Service recovered",
      },
    });
  }

  async acknowledgeAlert(alertId: string, userId: string, note?: string) {
    const alert = await this.prisma.alert.findUnique({
      where: { id: alertId },
    });

    if (!alert) {
      throw new AlertNotFoundException(alertId);
    }

    if (alert.isResolved) {
      throw new AlertAlreadyResolvedException(alertId, alert.resolvedAt);
    }

    const updatedAlert = await this.prisma.alert.update({
      where: { id: alertId },
      data: {
        status: "ACKNOWLEDGED",
        isAcknowledged: true,
        acknowledgedBy: userId,
        acknowledgedAt: new Date(),
        acknowledgeNote: note,
      },
      include: {
        acknowledger: {
          select: { id: true, firstName: true, lastName: true },
        },
      },
    });

    // WebSocket broadcast
    this.websocketGateway.broadcastAlertAcknowledged(updatedAlert);

    return updatedAlert;
  }

  async resolveAlert(alertId: string, userId: string, resolution: string) {
    const alert = await this.prisma.alert.findUnique({
      where: { id: alertId },
    });

    if (!alert) {
      throw new AlertNotFoundException(alertId);
    }

    if (alert.isResolved) {
      throw new AlertAlreadyResolvedException(alertId, alert.resolvedAt);
    }

    const updatedAlert = await this.prisma.alert.update({
      where: { id: alertId },
      data: {
        status: "RESOLVED",
        isResolved: true,
        resolvedBy: userId,
        resolvedAt: new Date(),
        resolution,
      },
      include: {
        resolver: {
          select: { id: true, firstName: true, lastName: true },
        },
      },
    });

    // WebSocket broadcast
    this.websocketGateway.broadcastAlertResolved(updatedAlert);

    // Audit log
    await this.prisma.auditLog.create({
      data: {
        userId,
        action: "ALERT_RESOLVED",
        module: "MONITORING",
        entityType: "Alert",
        entityId: alertId,
        newValue: { resolution },
        ipAddress: "127.0.0.1",
        status: "SUCCESS",
      },
    });

    return updatedAlert;
  }

  async getActiveAlerts(query: AlertsQuery) {
    const where: any = {};

    if (query.status === "active") {
      where.isResolved = false;
    } else if (query.status === "resolved") {
      where.isResolved = true;
    } else if (query.status === "acknowledged") {
      where.isAcknowledged = true;
      where.isResolved = false;
    }

    if (query.severity) {
      where.severity = query.severity;
    }

    if (query.type) {
      where.type = query.type;
    }

    const [alerts, total] = await Promise.all([
      this.prisma.alert.findMany({
        where,
        include: {
          acknowledger: {
            select: { id: true, firstName: true, lastName: true },
          },
          resolver: {
            select: { id: true, firstName: true, lastName: true },
          },
        },
        orderBy: { createdAt: "desc" },
        take: query.limit || 20,
        skip: query.offset || 0,
      }),
      this.prisma.alert.count({ where }),
    ]);

    // Get summary counts
    const summary = await this.prisma.alert.groupBy({
      by: ["severity"],
      where: { isResolved: false },
      _count: true,
    });

    return {
      alerts,
      pagination: {
        total,
        limit: query.limit || 20,
        offset: query.offset || 0,
        hasMore: total > (query.offset || 0) + (query.limit || 20),
      },
      summary: {
        critical: summary.find((s) => s.severity === "CRITICAL")?._count || 0,
        high: summary.find((s) => s.severity === "HIGH")?._count || 0,
        medium: summary.find((s) => s.severity === "MEDIUM")?._count || 0,
        low: summary.find((s) => s.severity === "LOW")?._count || 0,
        total: summary.reduce((sum, s) => sum + s._count, 0),
      },
    };
  }

  private buildAlertEmailBody(alert: Alert): string {
    return `
      <html>
        <body style="font-family: Arial, sans-serif;">
          <h2 style="color: ${this.getSeverityColor(alert.severity)}">
            ${alert.title}
          </h2>
          <p><strong>Jiddiylik:</strong> ${alert.severity}</p>
          <p><strong>Manba:</strong> ${alert.source}</p>
          <p><strong>Vaqt:</strong> ${alert.createdAt.toLocaleString()}</p>
          <hr>
          <p>${alert.message}</p>
          ${
            alert.threshold
              ? `
            <p><strong>Chegara:</strong> ${alert.threshold}</p>
            <p><strong>Hozirgi qiymat:</strong> ${alert.currentValue}</p>
          `
              : ""
          }
          <hr>
          <p>
            <a href="https://smartentry.uz/monitoring/alerts/${alert.id}">
              Alertni ko'rish
            </a>
          </p>
        </body>
      </html>
    `;
  }

  private getSeverityColor(severity: string): string {
    const colors = {
      LOW: "#2196F3",
      MEDIUM: "#FF9800",
      HIGH: "#FF5722",
      CRITICAL: "#F44336",
    };
    return colors[severity] || "#000000";
  }
}
```

### 8.2 Monitoring Controller

```typescript
// monitoring/monitoring.controller.ts
import {
  Controller,
  Get,
  Post,
  Param,
  Body,
  Query,
  UseGuards,
} from "@nestjs/common";
import { ApiTags, ApiOperation, ApiBearerAuth } from "@nestjs/swagger";
import { MonitoringService } from "./monitoring.service";
import { JwtAuthGuard } from "../auth/guards/jwt-auth.guard";
import { RolesGuard } from "../auth/guards/roles.guard";
import { Roles } from "../auth/decorators/roles.decorator";

@ApiTags("Monitoring")
@Controller("api/v1/monitoring")
@UseGuards(JwtAuthGuard, RolesGuard)
@ApiBearerAuth()
export class MonitoringController {
  constructor(private monitoringService: MonitoringService) {}

  @Get("health")
  @ApiOperation({ summary: "System health check" })
  async getHealth() {
    const health = await this.monitoringService.getSystemHealth();

    return {
      status: health.isHealthy ? "healthy" : "unhealthy",
      timestamp: new Date().toISOString(),
      ...health,
    };
  }

  @Get("metrics")
  @Roles("ADMIN", "TECHNICAL")
  @ApiOperation({ summary: "Get real-time metrics" })
  async getMetrics(@Query() query: MetricsQuery) {
    const metrics = await this.monitoringService.getMetrics(query);

    return {
      status: "success",
      data: metrics,
      timestamp: new Date().toISOString(),
    };
  }

  @Get("alerts")
  @Roles("ADMIN", "TECHNICAL")
  @ApiOperation({ summary: "Get active alerts" })
  async getAlerts(@Query() query: AlertsQuery) {
    const result = await this.monitoringService.getActiveAlerts(query);

    return {
      status: "success",
      data: result,
      timestamp: new Date().toISOString(),
    };
  }

  @Post("alerts/:id/acknowledge")
  @Roles("ADMIN", "TECHNICAL")
  @ApiOperation({ summary: "Acknowledge alert" })
  async acknowledgeAlert(
    @Param("id") alertId: string,
    @Body() dto: AcknowledgeAlertDto,
    @Req() req
  ) {
    const alert = await this.monitoringService.acknowledgeAlert(
      alertId,
      req.user.id,
      dto.note
    );

    return {
      status: "success",
      data: { alert },
      message: "Alert tasdiqlandi",
      timestamp: new Date().toISOString(),
    };
  }

  @Post("alerts/:id/resolve")
  @Roles("ADMIN", "TECHNICAL")
  @ApiOperation({ summary: "Resolve alert" })
  async resolveAlert(
    @Param("id") alertId: string,
    @Body() dto: ResolveAlertDto,
    @Req() req
  ) {
    const alert = await this.monitoringService.resolveAlert(
      alertId,
      req.user.id,
      dto.resolution
    );

    return {
      status: "success",
      data: { alert },
      message: "Alert hal qilindi",
      timestamp: new Date().toISOString(),
    };
  }

  @Get("turnstiles/status")
  @Roles("ADMIN", "TECHNICAL", "OPERATOR")
  @ApiOperation({ summary: "Get all turnstile statuses" })
  async getTurnstileStatus() {
    const statuses = await this.monitoringService.getTurnstileStatuses();

    return {
      status: "success",
      data: statuses,
      timestamp: new Date().toISOString(),
    };
  }

  @Get("performance")
  @Roles("ADMIN", "TECHNICAL")
  @ApiOperation({ summary: "Get performance metrics" })
  async getPerformance(@Query() query: PerformanceQuery) {
    const performance = await this.monitoringService.getPerformanceMetrics(
      query
    );

    return {
      status: "success",
      data: performance,
      timestamp: new Date().toISOString(),
    };
  }
}
```

---

## 9. TESTING

### 9.1 Unit Tests

```typescript
describe("MonitoringService", () => {
  let service: MonitoringService;
  let prisma: PrismaService;
  let websocket: WebSocketGateway;

  beforeEach(async () => {
    const module = await Test.createTestingModule({
      providers: [
        MonitoringService,
        PrismaService,
        WebSocketGateway,
        NotificationService,
      ],
    }).compile();

    service = module.get<MonitoringService>(MonitoringService);
    prisma = module.get<PrismaService>(PrismaService);
    websocket = module.get<WebSocketGateway>(WebSocketGateway);
  });

  describe("createAlert", () => {
    it("should create new alert if none exists", async () => {
      jest.spyOn(prisma.alert, "findFirst").mockResolvedValue(null);
      jest.spyOn(prisma.alert, "create").mockResolvedValue({
        id: "alert-001",
        type: "HIGH_CPU_USAGE",
      } as any);

      await service.createAlert({
        type: "HIGH_CPU_USAGE",
        severity: "HIGH",
        source: "SYSTEM",
        title: "High CPU",
        message: "CPU at 85%",
      });

      expect(prisma.alert.create).toHaveBeenCalled();
    });

    it("should update existing alert if similar exists", async () => {
      const existingAlert = {
        id: "alert-001",
        type: "HIGH_CPU_USAGE",
        occurrenceCount: 1,
      };

      jest
        .spyOn(prisma.alert, "findFirst")
        .mockResolvedValue(existingAlert as any);
      jest.spyOn(prisma.alert, "update").mockResolvedValue({
        ...existingAlert,
        occurrenceCount: 2,
      } as any);

      await service.createAlert({
        type: "HIGH_CPU_USAGE",
        severity: "HIGH",
        source: "SYSTEM",
        title: "High CPU",
        message: "CPU at 85%",
      });

      expect(prisma.alert.update).toHaveBeenCalledWith({
        where: { id: "alert-001" },
        data: expect.objectContaining({
          occurrenceCount: { increment: 1 },
        }),
      });
    });
  });

  describe("checkTurnstileHealth", () => {
    it("should mark turnstile as offline if ping fails", async () => {
      const turnstile = {
        id: "turnstile-001",
        ipAddress: "192.168.1.101",
        port: 8080,
        consecutiveFailures: 0,
      };

      jest
        .spyOn(prisma.turnstile, "findMany")
        .mockResolvedValue([turnstile] as any);
      jest.spyOn(service as any, "pingTurnstile").mockResolvedValue(false);

      await service["checkTurnstileHealth"]();

      expect(prisma.turnstile.update).toHaveBeenCalledWith(
        expect.objectContaining({
          data: expect.objectContaining({
            isOnline: false,
            consecutiveFailures: 1,
          }),
        })
      );
    });
  });

  describe("acknowledgeAlert", () => {
    it("should acknowledge alert successfully", async () => {
      const alert = {
        id: "alert-001",
        isResolved: false,
      };

      jest.spyOn(prisma.alert, "findUnique").mockResolvedValue(alert as any);
      jest.spyOn(prisma.alert, "update").mockResolvedValue({
        ...alert,
        isAcknowledged: true,
      } as any);

      const result = await service.acknowledgeAlert(
        "alert-001",
        "user-001",
        "Working on it"
      );

      expect(result.isAcknowledged).toBe(true);
      expect(websocket.broadcastAlertAcknowledged).toHaveBeenCalled();
    });

    it("should throw error if alert not found", async () => {
      jest.spyOn(prisma.alert, "findUnique").mockResolvedValue(null);

      await expect(
        service.acknowledgeAlert("invalid-id", "user-001")
      ).rejects.toThrow(AlertNotFoundException);
    });

    it("should throw error if alert already resolved", async () => {
      const alert = {
        id: "alert-001",
        isResolved: true,
        resolvedAt: new Date(),
      };

      jest.spyOn(prisma.alert, "findUnique").mockResolvedValue(alert as any);

      await expect(
        service.acknowledgeAlert("alert-001", "user-001")
      ).rejects.toThrow(AlertAlreadyResolvedException);
    });
  });
});
```

### 9.2 Integration Tests

```typescript
describe("Monitoring (e2e)", () => {
  let app: INestApplication;
  let accessToken: string;

  beforeAll(async () => {
    const moduleRef = await Test.createTestingModule({
      imports: [AppModule],
    }).compile();

    app = moduleRef.createNestApplication();
    await app.init();

    // Login
    const loginResponse = await request(app.getHttpServer())
      .post("/api/v1/auth/login")
      .send({ username: "admin", password: "password" });

    accessToken = loginResponse.body.data.tokens.accessToken;
  });

  it("should get system health", () => {
    return request(app.getHttpServer())
      .get("/api/v1/monitoring/health")
      .set("Authorization", `Bearer ${accessToken}`)
      .expect(200)
      .expect((res) => {
        expect(res.body.status).toBeDefined();
        expect(res.body.checks).toBeDefined();
      });
  });

  it("should get active alerts", () => {
    return request(app.getHttpServer())
      .get("/api/v1/monitoring/alerts?status=active")
      .set("Authorization", `Bearer ${accessToken}`)
      .expect(200)
      .expect((res) => {
        expect(res.body.data.alerts).toBeInstanceOf(Array);
        expect(res.body.data.summary).toBeDefined();
      });
  });

  it("should acknowledge alert", async () => {
    // First create an alert
    const createResponse = await request(app.getHttpServer())
      .post("/api/v1/monitoring/test/create-alert")
      .set("Authorization", `Bearer ${accessToken}`)
      .send({
        type: "TEST_ALERT",
        severity: "LOW",
      });

    const alertId = createResponse.body.data.alert.id;

    // Then acknowledge it
    return request(app.getHttpServer())
      .post(`/api/v1/monitoring/alerts/${alertId}/acknowledge`)
      .set("Authorization", `Bearer ${accessToken}`)
      .send({ note: "Test acknowledgement" })
      .expect(200)
      .expect((res) => {
        expect(res.body.data.alert.isAcknowledged).toBe(true);
      });
  });
});
```

---

## 10. PERFORMANCE & OPTIMIZATION

### 10.1 Database Indexes

```sql
-- Critical indexes for monitoring operations
CREATE INDEX idx_alert_unresolved ON "Alert"("isResolved", "severity", "createdAt" DESC);
CREATE INDEX idx_alert_type_source ON "Alert"("type", "sourceId", "isResolved");
CREATE INDEX idx_systemlog_level_time ON "SystemLog"("level", "createdAt" DESC);
CREATE INDEX idx_systemlog_module ON "SystemLog"("module", "createdAt" DESC);
CREATE INDEX idx_metric_category_time ON "PerformanceMetric"("category", "metricName", "timestamp" DESC);
CREATE INDEX idx_notification_status ON "Notification"("status", "nextRetryAt");
```

### 10.2 Data Retention Policy

```typescript
// Cleanup old data periodically
async function cleanupOldData() {
  const thirtyDaysAgo = new Date(Date.now() - 30 * 24 * 60 * 60 * 1000);

  // Delete old resolved alerts
  await prisma.alert.deleteMany({
    where: {
      isResolved: true,
      resolvedAt: { lt: thirtyDaysAgo },
    },
  });

  // Delete old INFO/DEBUG logs
  await prisma.systemLog.deleteMany({
    where: {
      level: { in: ["INFO", "DEBUG"] },
      createdAt: { lt: thirtyDaysAgo },
    },
  });

  // Delete old performance metrics (keep aggregated data)
  await prisma.performanceMetric.deleteMany({
    where: {
      interval: "1s",
      timestamp: { lt: new Date(Date.now() - 24 * 60 * 60 * 1000) },
    },
  });
}

// Run cleanup daily at 2 AM
cron.schedule("0 2 * * *", cleanupOldData);
```

---

## 11. DEPLOYMENT CHECKLIST

- [ ] Monitoring service configured
- [ ] WebSocket server running
- [ ] Redis configured for metrics cache
- [ ] Alert rules configured
- [ ] Notification channels configured (Email, SMS)
- [ ] Turnstile health check enabled
- [ ] Performance monitoring enabled
- [ ] Error tracking enabled
- [ ] Log retention policy configured
- [ ] Database indexes created
- [ ] Cleanup cron jobs scheduled
- [ ] Dashboard UI deployed
- [ ] Alert testing completed
- [ ] Load testing completed

---

**End of RFC-005**# SMARTENTRY PRO - RFC-005: MONITORING & ALERTS SYSTEM

**RFC Number:** RFC-005  
**Title:** Real-time Monitoring and Alert Management System  
**Version:** 1.0  
**Date:** 2025-11-05  
**Status:** Draft  
**Authors:** Development Team  
**Depends On:** RFC-001, RFC-002, RFC-003, RFC-004

---
Ushbu hujjat SmartEntry tizimi uchun **real-time monitoring va alerting** tizimini tavsiflaydi.  
Maqsad – tizimning barcha komponentlarini (API, DB, Turniketlar, Performance) **doimiy kuzatish**,  
xatoliklarni avtomatik aniqlash va ogohlantirish mexanizmini yo‘lga qo‘yishdir.

---

## ✅ 1. REAL-TIME MONITORING FLOW (6 bosqich)

1. **Metrics yig‘ish:** Har 1 soniyada tizim, biznes va ilova metrikalarini yig‘adi
2. **System Metrics:** CPU, RAM, Disk, Network
3. **Business Metrics:** Sotilgan chiptalar soni, foydalanuvchilar soni
4. **Threshold Checking:** Belgilangan chegaralar bilan solishtiriladi
5. **WebSocket Broadcast:** Dashboardga real-time ma’lumot yuboriladi
6. **Alert Processing:** Chegara oshsa – alert yaratiladi va bildirishnoma yuboriladi

---

## ⚠️ 2. XATOLIKLARNI MONITORING FLOW (7 bosqich)

1. **Error Capture:** Exception yoki 5xx xatolikni ushlaydi
2. **Classification:** Xatolik turi (Network, Database, Auth, Turnstile, App) aniqlanadi
3. **Error Logging:** Ma’lumot bazasiga va fayl tizimiga yoziladi
4. **Pattern Detection:** Takrorlanuvchi xatoliklarni aniqlaydi
5. **Auto-Recovery:** Ba’zi xatoliklarni avtomatik qayta ishga tushirish
6. **Notification Routing:** Severity darajasiga ko‘ra xabar yuborish
7. **Aggregation:** Bir xil xatoliklar umumlashtiriladi

---

## 🚀 3. PERFORMANCE MONITORING FLOW

- **API Response Times:** Har endpoint uchun o‘rtacha va P95 o‘lchovlar
- **Database Query Performance:** Sekundlik ishlash tahlili
- **Cache Hit Rate:** Redis ishlash samaradorligi
- **Network Latency:** So‘rovlar kechikishi
- **Resource Usage Tracking:** CPU, RAM, Disk ishlatilish foizi
- **Trend Analysis:** So‘nggi 24 soatlik tahlil
- **Optimization Suggestions:** Zaif joylarni tahlil qilib tavsiyalar beradi

---

## 🌐 4. COMPLETE API SPECIFICATIONS

| Method | Endpoint                   | Description                          |
| ------ | -------------------------- | ------------------------------------ |
| `GET`  | `/monitoring/health`       | Tizim holatini tekshirish            |
| `GET`  | `/monitoring/metrics`      | Real-time metrikalar olish           |
| `GET`  | `/monitoring/alerts`       | Faol alertlar ro‘yxati               |
| `POST` | `/alerts/{id}/acknowledge` | Alertni tasdiqlash                   |
| `POST` | `/alerts/{id}/resolve`     | Alertni hal qilingan deb belgilash   |
| `GET`  | `/turnstiles/status`       | Turniketlar on/off statusini ko‘rish |
| `GET`  | `/monitoring/performance`  | Performance metrikalar olish         |

---

## 🗄️ 5. DATABASE SCHEMA 

### **Alert Model**

```prisma
model Alert {
  id                String    @id @default(uuid())
  type              String    // Alert turi (TURNSTILE_OFFLINE, HIGH_CPU, etc.)
  severity          AlertSeverity  // Jiddiylik darajasi
  message           String?        // Alert matni
  occurrenceCount   Int       @default(1)       // Necha marta takrorlangan
  isAcknowledged    Boolean   @default(false)  // Tasdiqlanganmi
  resolvedBy        String?       // Kim hal qilgan (user ID)
  threshold         Decimal?      // Chegara qiymati
  currentValue      Decimal?      // Hozirgi o‘lchov qiymati
  notificationsSent Boolean       // Bildirishnomalar yuborilganmi
  createdAt         DateTime  @default(now())
  updatedAt         DateTime  @updatedAt
}
```
# SMARTENTRY PRO - RFC-004: MONITORING & ALERTING SYSTEM (QISQA TALQIN)

**Bo‘lim:** Database Models, WebSocket Events, Alert Rules, Notification Logic  
**Versiya:** 1.0  
**Sana:** 2025-11-11  
**Status:** Draft  

---

## 🗄️ 5. DATABASE SCHEMA (BATAFSIL IZOHLAR BILAN)

### **SystemLog Model**
```prisma
model SystemLog {
  id            String   @id @default(uuid())
  level         LogLevel  // DEBUG, INFO, WARNING, ERROR, CRITICAL
  module        String    // Qaysi modulda (AUTH, TICKET, ENTRY, etc.)
  message       String
  stackTrace    String?   // Stack trace (xatolik tafsiloti)
  requestId     String?   // Unique request ID (tracing uchun)
  responseTime  Int?      // Response time (milliseconds)
  createdAt     DateTime  @default(now())
}
```
Izohlar:

level → Xatolik yoki log darajasi (DEBUG, INFO, WARNING, ERROR, CRITICAL)

module → Qaysi tizim modulida hodisa sodir bo‘lgan (masalan: AUTH, ENTRY, TICKET)

message → Log matni, hodisaning qisqa tavsifi

stackTrace → Dasturiy xatolikning texnik tafsiloti (debug uchun)

requestId → So‘rovni kuzatish (tracing) uchun unikal identifikator

responseTime → API yoki funksiyaning ishlash tezligi (millisekundlarda)

createdAt → Log yozilgan vaqt

---

### **PerformanceMetric Model**
```prisma
model PerformanceMetric {
  id          String    @id @default(uuid())
  category    String    // SYSTEM, DATABASE, API, CACHE, BUSINESS
  metricName  String    // CPU_USAGE, MEMORY_USAGE, RESPONSE_TIME, etc.
  value       Decimal
  interval    String    // 1s, 5s, 1m, 5m, 1h, 1d (agregatsiya)
  timestamp   DateTime  // Metrika o‘lchangan vaqt
}
```
Izohlar:

category → Metrika turi (System, Database, API, Cache, Business)

metricName → O‘lchanayotgan parametr (CPU_USAGE, MEMORY_USAGE, RESPONSE_TIME)

value → O‘lchov qiymati (foiz yoki millisekundlarda)

interval → Yig‘ish oraliqlari (1s, 5s, 1m, 1h va h.k.)

timestamp → Metrika o‘lchangan vaqt

---
### **Notification Model**
```
prisma
model Notification {
  id             String    @id @default(uuid())
  channel        NotificationChannel  // SYSTEM, EMAIL, SMS, PUSH
  status         NotificationStatus   // PENDING, SENT, FAILED, READ
  message        String
  priority       Int       @default(0) // 0=normal, 1=high, 2=urgent
  retryCount     Int       @default(0) // Necha marta qayta urinilgan
  nextRetryAt    DateTime?  // Keyingi urinish vaqti
  createdAt      DateTime  @default(now())
}
```
Izohlar:

channel → Bildirishnoma kanali (SYSTEM, EMAIL, SMS, PUSH)

status → Bildirishnoma holati (PENDING, SENT, FAILED, READ)

message → Xabarning matni

priority → Muhimlik darajasi (0=oddiy, 1=yuqori, 2=zudlik bilan)

retryCount → Bildirishnoma yuborishda necha marta urinish bo‘lgan

nextRetryAt → Keyingi qayta yuborish vaqti (agar oldingi urinish muvaffaqiyatsiz bo‘lgan bo‘lsa)

createdAt → Bildirishnoma yaratilgan vaqt

---

### **🔔 6. WEBSOCKET EVENTS (7 xil)**
Event Name	Tavsif
metrics.update	Har 1 soniyada yangilangan tizim metrikalarini yuboradi
alert.created	Yangi alert (ogohlantirish) yaratildi
alert.acknowledged	Alert operator tomonidan tasdiqlandi
alert.resolved	Alert hal qilindi va yopildi
turnstile.status	Turniketlarning real-time holatini ko‘rsatadi
system.error	Tizimda xatolik yuz berdi
performance.alert	Performance bilan bog‘liq ogohlantirishlar yuboriladi

⚙️ 7. ALERT RULES CONFIGURATION
Rule	Warning Threshold	Critical Threshold
CPU_USAGE	80%	95%
MEMORY_USAGE	85%	95%
DISK_SPACE	15% bo‘sh joy	5% bo‘sh joy
DATABASE_CONNECTIONS	80 connections	95 connections
API_RESPONSE_TIME	1s	3s
ERROR_RATE	5%	15%
TURNSTILE_OFFLINE	5 min	10 min
NO_SALES	1 hour	—
HIGH_REFUND_RATE	10%	25%

🔁 8. ALERT DEDUPLICATION LOGIC
5 daqiqa ichida bir xil alert qayta yaratilmaydi

Agar takrorlansa: occurrenceCount++ oshiriladi

Bu orqali spam va keraksiz ogohlantirishlarning oldi olinadi

📡 9. MULTI-CHANNEL NOTIFICATIONS
Channel	Tavsif	Delay
DASHBOARD	Real-time ogohlantirish (WebSocket orqali)	0s
EMAIL	Elektron pochta orqali xabar yuborish	30s
SMS	SMS orqali tezkor ogohlantirish	10s
PHONE CALL	Faqat CRITICAL darajadagi alertlar uchun qo‘ng‘iroq	0s

🧭 10. SEVERITY-BASED ROUTING
text
Копировать код
LOW      → Dashboard only
MEDIUM   → Dashboard + Email
HIGH     → Dashboard + Email + SMS
CRITICAL → All channels + Phone call
💻 11. FULL IMPLEMENTATION
MonitoringService – barcha metrikalarni yig‘adi va qayta ishlaydi

Metrics collection – tizim, biznes va ilova metrikalarini real-time yig‘ish

Turnstile health check – har 10 soniyada turniket statusini tekshirish

Alert creation / acknowledgement / resolution – alertlar hayot sikli

Notification integration – ko‘p kanalli ogohlantirishlar

WebSocket broadcasting – dashboardga real-time ma’lumot yuborish

Performance tracking – API va DB tezligini monitoring qilish

Error aggregation – takrorlanuvchi xatoliklarni aniqlash

🧪 12. TESTING
✅ Unit tests — Alert creation, deduplication logikasi
✅ Integration tests (E2E) — Butun monitoring oqimini sinovdan o‘tkazish
✅ Health check tests — CPU, Redis, DB monitoring holatini tekshirish
✅ Performance benchmarking — 1000 so‘rov/sekund test

🎯 KEY FEATURES
Real-time monitoring (1s interval)

Spam-free alert deduplication

Multi-channel notifications (Dashboard, Email, SMS, Call)

Auto-recovery attempts (xatoliklar uchun)

Performance optimization tracking

Turnstile health monitoring

30-day data retention (eski ma’lumotlar avtomatik o‘chiriladi)

WebSocket dashboard updates

📊 ALERT LIFECYCLE
text
Копировать код
ACTIVE → ACKNOWLEDGED → RESOLVED
          ↓
        IGNORED (manual)
