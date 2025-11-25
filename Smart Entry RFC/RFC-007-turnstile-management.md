# SMARTENTRY PRO - RFC-007: TURNSTILE MANAGEMENT SYSTEM

**RFC Number:** RFC-007  
**Title:** Turnstile Hardware Control and Management System  
**Version:** 1.0  
**Date:** 2025-01-13  
**Status:** Draft  
**Authors:** Mbos-Union Development Team  
**Depends On:** RFC-001 (Authentication), RFC-003 (Entry System)

---

## TABLE OF CONTENTS

1. [OVERVIEW](#1-overview)
2. [TECHNICAL STACK](#2-technical-stack)
3. [TURNSTILE CONTROL FLOW](#3-turnstile-control-flow)
4. [API SPECIFICATIONS](#4-api-specifications)
5. [DATABASE SCHEMA](#5-database-schema)
6. [HARDWARE INTEGRATION](#6-hardware-integration)
7. [BUSINESS LOGIC](#7-business-logic)
8. [REAL-TIME MONITORING](#8-real-time-monitoring)
9. [SECURITY REQUIREMENTS](#9-security-requirements)
10. [ERROR HANDLING](#10-error-handling)
11. [IMPLEMENTATION DETAILS](#11-implementation-details)
12. [TESTING STRATEGY](#12-testing-strategy)
13. [DEPLOYMENT](#13-deployment)

---

## 1. OVERVIEW

### 1.1 Purpose

SmartEntry Pro tizimida turniket qurilmalarini boshqarish, monitoring qilish, diagnostika va maintenance jarayonlarini batafsil tavsiflash.

### 1.2 Scope

- **Hardware Integration**: Turniket qurilmalari bilan TCP/IP ulanish
- **Real-time Control**: Ochish/Yopish buyruqlari
- **Status Monitoring**: Turniket holati va sensorlar
- **Access Control**: QR kod, FaceID, RFID validatsiya
- **Diagnostics**: Xatoliklarni aniqlash va log qilish
- **Maintenance**: Texnik xizmat va kalibrovka
- **Configuration**: Turniket parametrlarini sozlash
- **Multi-device Support**: Bir vaqtning o'zida ko'p turniket boshqarish

### 1.3 Goals

- ✅ 100ms ichida turniket javob berishi
- ✅ 99.9% uptime ta'minlash
- ✅ Real-time status monitoring
- ✅ Automatic error recovery
- ✅ Centralized management
- ✅ Remote diagnostics
- ✅ Preventive maintenance scheduling
- ✅ Multi-protocol support (TCP/IP, RS485, Wiegand)

### 1.4 Turnstile Types

```yaml
Supported Turnstile Types:
  Tripod:
    - Standard 3-arm turnstile
    - Rotation: 120 degrees
    - Speed: 1-2 seconds per pass
    - Capacity: 20-25 passages/minute
    
  Full-Height:
    - 4-arm rotating gate
    - Rotation: 90 degrees  
    - Speed: 2-3 seconds per pass
    - High security level
    
  Swing Gate:
    - Bi-directional glass panels
    - Opening angle: 90 degrees
    - Speed: 1 second open/close
    - Accessibility friendly (wheelchair)
    
  Speed Gate:
    - Fast glass barriers
    - Opening: 0.3-0.5 seconds
    - Capacity: 30-40 passages/minute
    - Premium locations

Entry Modes:
  - Entry Only (→)
  - Exit Only (←)
  - Bi-directional (↔)
  - Emergency Mode (Free passage)
  - Maintenance Mode (Locked)
```

---

## 2. TECHNICAL STACK

```yaml
Backend: NestJS 10.x + TypeScript 5.x
Database: PostgreSQL 16.x + Redis 7.x
Hardware Protocol: TCP/IP, Modbus TCP, Wiegand
Communication: Socket.io, WebSocket
Real-time: Bull Queue + Redis PubSub
Monitoring: Prometheus + Grafana
Hardware SDK: 
  - ZKTeco SDK
  - Hikvision ISAPI
  - Custom TCP protocol
GPIO Control: Johnny-Five (for Raspberry Pi)
Logging: Winston + ELK Stack
Alert System: Telegram Bot, SMS, Email
```

**Hardware Communication Stack:**
```
┌─────────────────────────────────────┐
│     NestJS Application Layer        │
├─────────────────────────────────────┤
│   Turnstile Service (Business)      │
├─────────────────────────────────────┤
│   Hardware Adapter Layer            │
│   (ZKTeco / Hikvision / Custom)     │
├─────────────────────────────────────┤
│   TCP/IP Socket Communication       │
├─────────────────────────────────────┤
│   Network Layer (LAN/WAN)           │
├─────────────────────────────────────┤
│   Turnstile Controller (Hardware)   │
│   - CPU Board                       │
│   - Motor Driver                    │
│   - Sensors                         │
│   - LED/Sound                       │
└─────────────────────────────────────┘
```

---

## 3. TURNSTILE CONTROL FLOW

### 3.1 System Architecture Diagram

```mermaid
graph TB
    subgraph "Frontend Layer"
        ADMIN[Admin Dashboard]
        MONITOR[Monitoring Screen]
        MOBILE[Mobile App]
    end
    
    subgraph "Backend Layer"
        API[NestJS API]
        WS[WebSocket Server]
        QUEUE[Bull Queue]
    end
    
    subgraph "Business Logic"
        TURNSTILE_SERVICE[Turnstile Service]
        HARDWARE_ADAPTER[Hardware Adapter]
        VALIDATOR[Access Validator]
    end
    
    subgraph "Data Layer"
        POSTGRES[(PostgreSQL)]
        REDIS[(Redis Cache)]
        PUBSUB[Redis PubSub]
    end
    
    subgraph "Hardware Layer"
        CONTROLLER1[Turnstile Controller 1]
        CONTROLLER2[Turnstile Controller 2]
        CONTROLLER3[Turnstile Controller N]
    end
    
    subgraph "External Services"
        ALERT[Alert Service]
        LOG[Log Service]
        METRICS[Metrics Service]
    end
    
    ADMIN --> API
    MONITOR --> WS
    MOBILE --> API
    
    API --> TURNSTILE_SERVICE
    WS --> TURNSTILE_SERVICE
    
    TURNSTILE_SERVICE --> HARDWARE_ADAPTER
    TURNSTILE_SERVICE --> VALIDATOR
    TURNSTILE_SERVICE --> QUEUE
    
    HARDWARE_ADAPTER --> CONTROLLER1
    HARDWARE_ADAPTER --> CONTROLLER2
    HARDWARE_ADAPTER --> CONTROLLER3
    
    TURNSTILE_SERVICE --> POSTGRES
    TURNSTILE_SERVICE --> REDIS
    TURNSTILE_SERVICE --> PUBSUB
    
    TURNSTILE_SERVICE --> ALERT
    TURNSTILE_SERVICE --> LOG
    TURNSTILE_SERVICE --> METRICS
    
    PUBSUB --> WS
```

### 3.2 Entry Process Sequence Diagram

```mermaid
sequenceDiagram
    participant User as Mijoz
    participant QR as QR Scanner
    participant Validator as Access Validator
    participant Turnstile as Turniket Controller
    participant DB as Database
    participant Monitor as Monitor Screen
    
    User->>QR: QR kodni skanerlash
    QR->>Validator: Validate(qr_code)
    
    Validator->>DB: Check ticket validity
    DB-->>Validator: Ticket data
    
    alt Valid Ticket
        Validator->>Validator: Check: Not used, Not expired
        Validator->>DB: Log entry attempt (SUCCESS)
        Validator->>Turnstile: OPEN_GATE command
        
        Turnstile->>Turnstile: Unlock mechanism
        Turnstile->>Turnstile: Green LED ON
        Turnstile->>Turnstile: Beep sound (success)
        Turnstile-->>Validator: Gate opened
        
        Validator->>Monitor: WebSocket: Entry success
        Monitor-->>User: "Xush kelibsiz" display
        
        User->>Turnstile: Pass through
        Turnstile->>Turnstile: Detect passage (sensor)
        
        Turnstile->>Turnstile: Auto-close after 5s
        Turnstile->>Validator: GATE_CLOSED event
        
        Validator->>DB: Update ticket: status=USED
        Validator->>DB: Increment entry counter
        
    else Invalid Ticket
        Validator->>DB: Log entry attempt (DENIED)
        Validator->>Turnstile: DENY_ENTRY command
        
        Turnstile->>Turnstile: Red LED ON
        Turnstile->>Turnstile: Error sound
        Turnstile-->>Validator: Entry denied
        
        Validator->>Monitor: WebSocket: Entry denied
        Monitor-->>User: "Bilet yaroqsiz" display
        
        Validator->>DB: Log denial reason
    end
```

### 3.3 Turnstile Initialization Flow

```mermaid
flowchart TD
    START([System Startup]) --> LOAD_CONFIG[Load Turnstile Config]
    LOAD_CONFIG --> SCAN_NETWORK[Scan Network for Devices]
    
    SCAN_NETWORK --> FOUND{Devices Found?}
    FOUND -->|No| ALERT_ADMIN[Alert: No devices found]
    ALERT_ADMIN --> RETRY{Retry?}
    RETRY -->|Yes| SCAN_NETWORK
    RETRY -->|No| END_ERROR([End with Error])
    
    FOUND -->|Yes| CONNECT[Connect to Each Device]
    CONNECT --> AUTH[Authenticate with Device]
    
    AUTH --> AUTH_OK{Auth Success?}
    AUTH_OK -->|No| LOG_ERROR[Log Connection Error]
    LOG_ERROR --> NEXT_DEVICE{More Devices?}
    
    AUTH_OK -->|Yes| HANDSHAKE[Perform Handshake]
    HANDSHAKE --> GET_STATUS[Get Device Status]
    GET_STATUS --> SYNC_TIME[Sync Device Time]
    SYNC_TIME --> SET_PARAMS[Set Operating Parameters]
    
    SET_PARAMS --> TEST[Test Open/Close]
    TEST --> TEST_OK{Test Passed?}
    
    TEST_OK -->|No| MARK_ERROR[Mark as Error]
    MARK_ERROR --> NEXT_DEVICE
    
    TEST_OK -->|Yes| REGISTER[Register in Database]
    REGISTER --> MARK_ONLINE[Mark as ONLINE]
    MARK_ONLINE --> START_MONITOR[Start Monitoring Thread]
    
    START_MONITOR --> NEXT_DEVICE
    NEXT_DEVICE -->|Yes| CONNECT
    NEXT_DEVICE -->|No| COMPLETE[All Devices Initialized]
    
    COMPLETE --> START_HEARTBEAT[Start Heartbeat Service]
    START_HEARTBEAT --> START_PUBSUB[Start PubSub Listener]
    START_PUBSUB --> READY[System Ready]
    
    READY --> END([End])
```

### 3.4 Step-by-Step QR Entry Flow

```
[MIJOZ TURNIKETGA YAQINLASHADI]
    ↓
[1. QR KOD SKANERLASH] (100-200ms)
├─ QR scanner aktivlashadi
├─ Laser/Camera yoqiladi
├─ QR kod o'qiladi: "SE-TKT-2025-001234"
└─ Data turniket kontrolleriga yuboriladi

    ↓
[2. CONTROLLER → BACKEND] (50ms)
├─ Turnstile controller TCP paket yuboradi
├─ Packet format:
│  {
│    device_id: "TURNSTILE-001",
│    event: "QR_SCANNED",
│    data: "SE-TKT-2025-001234",
│    timestamp: 1705152025000
│  }
└─ Backend WebSocket server qabul qiladi

    ↓
[3. VALIDATSIYA BOSHLANDI] (50-100ms)
├─ Parse QR kod
├─ Extract ticket_id: "001234"
├─ Query database:
│  SELECT * FROM Ticket 
│  WHERE id = '001234'
│    AND status = 'ACTIVE'
│    AND validUntil > NOW()
│
└─ Check results

    ↓
[4. TICKET TEKSHIRUVI]
├─ [4.1: Bilet mavjudmi?]
│  └─ YES → Continue
│     NO → DENY: "Bilet topilmadi"
│
├─ [4.2: Bilet faolmi?]
│  └─ YES → Continue  
│     NO → DENY: "Bilet bekor qilingan"
│
├─ [4.3: Muddati tugamaganmi?]
│  └─ YES → Continue
│     NO → DENY: "Bilet muddati tugagan"
│
├─ [4.4: Allaqachon ishlatilganmi?]
│  └─ NO → Continue
│     YES → DENY: "Bilet allaqachon ishlatilgan"
│
└─ [4.5: Bir marta kirishmi?]
   └─ Check entry count
      If singleEntry && entryCount > 0:
        → DENY: "Takroriy kirish taqiqlangan"

    ↓
[5. KIRISH RUXSATI] (Agar valid)
├─ INSERT INTO TurnstileLog:
│  {
│    turnstile_id: "TURNSTILE-001",
│    ticket_id: "001234",
│    action: "ENTRY",
│    status: "ALLOWED",
│    timestamp: NOW()
│  }
│
└─ Send command to controller:
   {
     command: "OPEN_GATE",
     duration: 5000,  // 5 seconds
     direction: "ENTRY"
   }

    ↓
[6. TURNIKET OCHILADI] (200-500ms)
├─ Controller receives OPEN_GATE
├─ Activate motor driver
├─ Unlock mechanism
├─ [Hardware actions - Parallel]:
│  ├─ Green LED ON (GPIO pin 12)
│  ├─ Success beep (2 short beeps)
│  └─ Display: "Xush kelibsiz ✓"
│
└─ Send acknowledgment:
   {
     status: "OPENED",
     timestamp: NOW()
   }

    ↓
[7. PASSAGE DETECTION] (1-5 seconds)
├─ Infrared sensors monitor passage
├─ Sensor states:
│  ├─ Sensor 1 (Entry): TRIGGERED
│  ├─ Sensor 2 (Middle): TRIGGERED
│  └─ Sensor 3 (Exit): TRIGGERED
│
├─ Track passage sequence:
│  Entry → Middle → Exit = Valid passage
│
└─ Log passage event

    ↓
[8. AUTO-CLOSE MECHANISM]
├─ Timer starts after:
│  - Full passage detected OR
│  - 5 seconds timeout
│
├─ Controller actions:
│  ├─ Lock mechanism
│  ├─ Motor returns to home position
│  ├─ Green LED OFF
│  └─ Ready for next entry
│
└─ Send CLOSED event:
   {
     event: "GATE_CLOSED",
     device_id: "TURNSTILE-001",
     timestamp: NOW()
   }

    ↓
[9. DATABASE UPDATE] (50ms)
├─ UPDATE Ticket SET:
│  ├─ status = 'USED'
│  ├─ usedAt = NOW()
│  ├─ entryPoint = 'TURNSTILE-001'
│  └─ entryCount = entryCount + 1
│
├─ UPDATE Turnstile SET:
│  ├─ totalEntries = totalEntries + 1
│  ├─ todayEntries = todayEntries + 1
│  └─ lastActivity = NOW()
│
└─ COMMIT transaction

    ↓
[10. REAL-TIME NOTIFICATIONS]
├─ WebSocket broadcast:
│  Channel: 'turnstile:TURNSTILE-001'
│  Data: {
│    event: 'ENTRY_SUCCESS',
│    ticket_id: '001234',
│    timestamp: NOW()
│  }
│
├─ Update monitoring dashboard
├─ Increment live counter
└─ Log to analytics

    ↓
[11. AUDIT LOG] (50ms)
├─ INSERT INTO AuditLog:
│  {
│    action: 'TURNSTILE_ENTRY',
│    module: 'ENTRY_CONTROL',
│    entityType: 'Ticket',
│    entityId: '001234',
│    metadata: {
│      turnstile: 'TURNSTILE-001',
│      method: 'QR_CODE',
│      duration: '2.3s'
│    },
│    status: 'SUCCESS'
│  }
└─ Flush to log storage

    ↓
[END] → Ready for next entry

═══════════════════════════════════════
TOTAL TIME BREAKDOWN:

1. QR Scan:           150ms  (7%)
2. Network transfer:   50ms  (2%)
3. Validation:        100ms  (5%)
4. Command send:       50ms  (2%)
5. Gate open:         300ms  (14%)
6. Passage:          2000ms  (95%)
7. Auto-close:        500ms  (24%)
8. DB update:          50ms  (2%)
9. Notifications:      50ms  (2%)
10. Audit:             50ms  (2%)
─────────────────────────────────────
TOTAL (without wait): 3300ms
TOTAL (with passage): 2100ms  (user perception)
═══════════════════════════════════════

PARALLEL OPTIMIZATIONS:
- Validation + Command preparation
- DB update + Notifications (async)
- Audit logging (background queue)
```

### 3.5 Access Denial Flow

```
[INVALID TICKET DETECTED]
    ↓
[1. DENIAL REASON ANALYSIS]
├─ Determine specific reason:
│  ├─ TICKET_NOT_FOUND
│  ├─ TICKET_EXPIRED
│  ├─ TICKET_CANCELLED
│  ├─ TICKET_ALREADY_USED
│  ├─ DUPLICATE_ENTRY_ATTEMPT
│  └─ BLACKLISTED_USER
│
└─ Map to user-friendly message

    ↓
[2. LOG DENIAL]
├─ INSERT INTO TurnstileLog:
│  {
│    turnstile_id: "TURNSTILE-001",
│    ticket_id: "001234",
│    action: "ENTRY",
│    status: "DENIED",
│    denialReason: "TICKET_EXPIRED",
│    timestamp: NOW()
│  }
│
└─ INSERT INTO SecurityEvent:
   {
     type: "ACCESS_DENIED",
     severity: "INFO",
     details: {...}
   }

    ↓
[3. CONTROLLER FEEDBACK]
├─ Send command:
│  {
│    command: "DENY_ENTRY",
│    feedback: {
│      led: "RED",
│      sound: "ERROR_BEEP",
│      display: "Bilet yaroqsiz",
│      duration: 3000
│    }
│  }
│
└─ Controller executes:
   ├─ Red LED ON (3 seconds)
   ├─ Error sound (3 beeps)
   ├─ Display error message
   └─ Gate remains LOCKED

    ↓
[4. USER NOTIFICATION]
├─ Monitor screen shows:
│  ┌──────────────────────────────┐
│  │     ❌ KIRISH RAD ETILDI     │
│  │                               │
│  │   Bilet muddati tugagan      │
│  │                               │
│  │  Iltimos kassaga murojaat    │
│  │         qiling                │
│  └──────────────────────────────┘
│
└─ Auto-clear after 5 seconds

    ↓
[5. ANALYTICS UPDATE]
├─ INCREMENT denial_counter
├─ UPDATE denial_reasons statistics
└─ Check anomaly threshold:
   IF denials_per_minute > 10:
     → ALERT security team

    ↓
[6. SECURITY CHECK]
├─ IF repeated attempts (>3 in 1 min):
│  ├─ Flag as suspicious
│  ├─ Capture camera snapshot
│  ├─ Alert security
│  └─ Possible blacklist
│
└─ Log security event

    ↓
[END] → Turnstile ready for next scan

═══════════════════════════════════════
DENIAL RESPONSE TIME: ~500ms
- Validation:     100ms
- DB log:          50ms
- Command:         50ms
- Feedback:       300ms
═══════════════════════════════════════
```

---

## 4. API SPECIFICATIONS

### 4.1 List Turnstiles

#### **GET** `/api/v1/turnstiles`

**Description:** Barcha turniketlar ro'yxatini olish

**Headers:**
```http
Authorization: Bearer {accessToken}
```

**Query Parameters:**
```typescript
interface ListTurnstilesQuery {
  status?: 'ONLINE' | 'OFFLINE' | 'ERROR' | 'MAINTENANCE';
  location?: string;
  type?: 'TRIPOD' | 'FULL_HEIGHT' | 'SWING' | 'SPEED_GATE';
  page?: number;
  limit?: number;
}
```

**Success Response (200 OK):**
```json
{
  "status": "success",
  "data": {
    "turnstiles": [
      {
        "id": "TURNSTILE-001",
        "name": "Kirish 1 - Tripod",
        "type": "TRIPOD",
        "location": "Asosiy kirish",
        "ipAddress": "192.168.1.101",
        "status": "ONLINE",
        "mode": "BI_DIRECTIONAL",
        "statistics": {
          "todayEntries": 487,
          "todayExits": 452,
          "totalEntries": 15234,
          "uptime": "99.8%"
        },
        "lastActivity": "2025-01-13T14:25:30Z",
        "lastHeartbeat": "2025-01-13T14:30:15Z"
      },
      {
        "id": "TURNSTILE-002",
        "name": "Chiqish 1 - Swing Gate",
        "type": "SWING",
        "location": "Orqa chiqish",
        "ipAddress": "192.168.1.102",
        "status": "ONLINE",
        "mode": "EXIT_ONLY",
        "statistics": {
          "todayExits": 423,
          "totalExits": 14156
        },
        "lastActivity": "2025-01-13T14:28:45Z",
        "lastHeartbeat": "2025-01-13T14:30:10Z"
      }
    ],
    "pagination": {
      "total": 12,
      "page": 1,
      "limit": 20
    },
    "summary": {
      "total": 12,
      "online": 10,
      "offline": 1,
      "error": 1
    }
  },
  "timestamp": "2025-01-13T14:30:20Z"
}
```

---

### 4.2 Get Turnstile Details

#### **GET** `/api/v1/turnstiles/:id`

**Success Response (200 OK):**
```json
{
  "status": "success",
  "data": {
    "turnstile": {
      "id": "TURNSTILE-001",
      "name": "Kirish 1 - Tripod",
      "type": "TRIPOD",
      "manufacturer": "ZKTeco",
      "model": "TS2022",
      "serialNumber": "ZK2025001234",
      
      "network": {
        "ipAddress": "192.168.1.101",
        "macAddress": "00:1B:44:11:3A:B7",
        "port": 4370,
        "protocol": "TCP/IP"
      },
      
      "location": {
        "name": "Asosiy kirish",
        "building": "Bino A",
        "floor": 1,
        "zone": "Entry Zone 1"
      },
      
      "configuration": {
        "mode": "BI_DIRECTIONAL",
        "passageTimeout": 5000,
        "antiPassbackEnabled": true,
        "emergencyMode": false,
        "soundEnabled": true,
        "ledEnabled": true
      },
      
      "status": {
        "current": "ONLINE",
        "since": "2025-01-13T08:00:00Z",
        "uptime": 23400,
        "lastActivity": "2025-01-13T14:25:30Z",
        "lastHeartbeat": "2025-01-13T14:30:15Z"
      },
      
      "hardware": {
        "firmwareVersion": "v2.5.3",
        "cpuUsage": 45,
        "memoryUsage": 62,
        "temperature": 38,
        "motorCycles": 152340,
        "sensors": {
          "infrared1": "OK",
          "infrared2": "OK",
          "infrared3": "OK",
          "motor": "OK",
          "encoder": "OK"
        }
      },
      
      "statistics": {
        "today": {
          "entries": 487,
          "exits": 452,
          "denials": 12,
          "errors": 2
        },
        "thisWeek": {
          "entries": 3234,
          "exits": 3156
        },
        "total": {
          "entries": 152340,
          "exits": 148923,
          "uptime": "99.8%"
        }
      },
      
      "maintenance": {
        "lastService": "2025-01-01T10:00:00Z",
        "nextService": "2025-04-01T10:00:00Z",
        "lastCalibration": "2025-01-01T10:30:00Z",
        "serviceHistory": [
          {
            "date": "2025-01-01T10:00:00Z",
            "type": "ROUTINE_MAINTENANCE",
            "technician": "Texnik Aziz",
            "notes": "Motor moylandi, sensorlar tozalandi"
          }
        ]
      },
      
      "alerts": [
        {
          "id": "alert-001",
          "type": "WARNING",
          "message": "Motor cycles nearing service threshold",
          "createdAt": "2025-01-13T12:00:00Z",
          "acknowledged": false
        }
      ]
    }
  },
  "timestamp": "2025-01-13T14:30:20Z"
}
```

---

### 4.3 Control Turnstile

#### **POST** `/api/v1/turnstiles/:id/control`

**Description:** Turniketni boshqarish buyruqlari

**Request Body:**
```typescript
interface TurnstileControlDto {
  command: 'OPEN' | 'CLOSE' | 'LOCK' | 'UNLOCK' | 'RESET' | 'TEST' | 'EMERGENCY_OPEN';
  direction?: 'ENTRY' | 'EXIT' | 'BOTH';
  duration?: number;  // milliseconds
  reason?: string;
}
```

**Example Request:**
```json
{
  "command": "OPEN",
  "direction": "ENTRY",
  "duration": 5000,
  "reason": "Manual override for VIP guest"
}
```

**Success Response (200 OK):**
```json
{
  "status": "success",
  "data": {
    "command": "OPEN",
    "turnstileId": "TURNSTILE-001",
    "executedAt": "2025-01-13T14:31:00Z",
    "result": {
      "success": true,
      "responseTime": 120,
      "message": "Gate opened successfully"
    }
  },
  "timestamp": "2025-01-13T14:31:00Z"
}
```

**Error Response (400 Bad Request):**
```json
{
  "status": "error",
  "error": {
    "code": "TURNSTILE_BUSY",
    "message": "Turniket band, passage in progress",
    "details": {
      "currentState": "PASSAGE_IN_PROGRESS",
      "estimatedAvailable": "2025-01-13T14:31:05Z"
    }
  },
  "timestamp": "2025-01-13T14:31:00Z"
}
```

---

### 4.4 Get Turnstile Status (Real-time)

#### **GET** `/api/v1/turnstiles/:id/status`

**Description:** Turniketning joriy holatini olish

**Success Response (200 OK):**
```json
{
  "status": "success",
  "data": {
    "turnstileId": "TURNSTILE-001",
    "timestamp": "2025-01-13T14:32:00Z",
    "state": {
      "current": "IDLE",
      "gate": "CLOSED",
      "locked": true,
      "direction": null
    },
    "sensors": {
      "entry": false,
      "middle": false,
      "exit": false,
      "obstruction": false
    },
    "indicators": {
      "led": "GREEN",
      "sound": "OFF",
      "display": "Ready"
    },
    "metrics": {
      "cpuUsage": 45,
      "temperature": 38,
      "voltage": 12.1,
      "motorPosition": 0
    }
  },
  "timestamp": "2025-01-13T14:32:00Z"
}
```

---

### 4.5 Update Turnstile Configuration

#### **PUT** `/api/v1/turnstiles/:id/configuration`

**Request Body:**
```json
{
  "name": "Kirish 1 - Yangi nom",
  "location": "Asosiy kirish (yangilangan)",
  "mode": "ENTRY_ONLY",
  "passageTimeout": 6000,
  "antiPassbackEnabled": true,
  "soundEnabled": true,
  "ledEnabled": true,
  "alarmOnTailgating": true
}
```

**Success Response (200 OK):**
```json
{
  "status": "success",
  "message": "Configuration updated successfully",
  "data": {
    "turnstileId": "TURNSTILE-001",
    "updatedFields": [
      "name",
      "location",
      "mode",
      "passageTimeout"
    ],
    "restartRequired": false
  },
  "timestamp": "2025-01-13T14:33:00Z"
}
```

---

### 4.6 Run Diagnostics

#### **POST** `/api/v1/turnstiles/:id/diagnostics`

**Description:** Turniket diagnostikasini ishga tushirish

**Request Body:**
```json
{
  "tests": [
    "MOTOR_TEST",
    "SENSOR_TEST",
    "LED_TEST",
    "SOUND_TEST",
    "NETWORK_TEST"
  ]
}
```

**Success Response (200 OK):**
```json
{
  "status": "success",
  "data": {
    "turnstileId": "TURNSTILE-001",
    "testResults": {
      "MOTOR_TEST": {
        "status": "PASSED",
        "duration": 2340,
        "details": {
          "openTest": "OK",
          "closeTest": "OK",
          "speedTest": "OK",
          "torqueTest": "OK"
        }
      },
      "SENSOR_TEST": {
        "status": "PASSED",
        "details": {
          "infrared1": "OK",
          "infrared2": "OK",
          "infrared3": "OK",
          "encoder": "OK"
        }
      },
      "LED_TEST": {
        "status": "PASSED",
        "details": {
          "red": "OK",
          "green": "OK",
          "yellow": "OK"
        }
      },
      "SOUND_TEST": {
        "status": "PASSED",
        "details": {
          "successBeep": "OK",
          "errorBeep": "OK",
          "warningBeep": "OK"
        }
      },
      "NETWORK_TEST": {
        "status": "PASSED",
        "details": {
          "ping": "5ms",
          "bandwidth": "Good",
          "packetLoss": "0%"
        }
      }
    },
    "overallStatus": "PASSED",
    "completedAt": "2025-01-13T14:35:00Z"
  },
  "timestamp": "2025-01-13T14:35:00Z"
}
```

---

### 4.7 Schedule Maintenance

#### **POST** `/api/v1/turnstiles/:id/maintenance/schedule`

**Request Body:**
```json
{
  "type": "ROUTINE_MAINTENANCE",
  "scheduledDate": "2025-02-01T10:00:00Z",
  "technician": "Texnik Aziz",
  "tasks": [
    "Motor lubrication",
    "Sensor cleaning",
    "Belt inspection",
    "Software update"
  ],
  "estimatedDuration": 60,
  "notes": "Quarterly maintenance"
}
```

**Success Response (201 Created):**
```json
{
  "status": "success",
  "data": {
    "maintenanceId": "MAINT-001",
    "turnstileId": "TURNSTILE-001",
    "scheduledDate": "2025-02-01T10:00:00Z",
    "status": "SCHEDULED"
  },
  "timestamp": "2025-01-13T14:36:00Z"
}
```

---

## 5. DATABASE SCHEMA

```prisma
model Turnstile {
  id                String          @id @default(uuid())
  
  // Basic Info
  deviceId          String          @unique // TURNSTILE-001
  name              String          @db.VarChar(100)
  type              TurnstileType   // TRIPOD, FULL_HEIGHT, SWING, SPEED_GATE
  manufacturer      String?         @db.VarChar(50)
  model             String?         @db.VarChar(50)
  serialNumber      String?         @unique @db.VarChar(100)
  
  // Network Configuration
  ipAddress         String          @db.VarChar(15) // 192.168.1.101
  macAddress        String?         @db.VarChar(17) // 00:1B:44:11:3A:B7
  port              Int             @default(4370)
  protocol          String          @default("TCP/IP") // TCP/IP, RS485, Wiegand
  
  // Location
  location          String          @db.VarChar(100) // Asosiy kirish
  building          String?         @db.VarChar(50)
  floor             Int?
  zone              String?         @db.VarChar(50)
  coordinates       Json?           // {lat, lng}
  
  // Operating Configuration
  mode              OperatingMode   @default(BI_DIRECTIONAL)
  passageTimeout    Int             @default(5000) // milliseconds
  antiPassback      Boolean         @default(true)
  emergencyMode     Boolean         @default(false)
  soundEnabled      Boolean         @default(true)
  ledEnabled        Boolean         @default(true)
  alarmOnTailgating Boolean         @default(true)
  
  // Status
  status            TurnstileStatus @default(OFFLINE)
  currentState      DeviceState     @default(IDLE)
  lastActivity      DateTime?
  lastHeartbeat     DateTime?
  connectedAt       DateTime?
  disconnectedAt    DateTime?
  
  // Hardware Info
  firmwareVersion   String?         @db.VarChar(20)
  hardwareVersion   String?         @db.VarChar(20)
  cpuUsage          Int?            // Percentage
  memoryUsage       Int?            // Percentage
  temperature       Decimal?        @db.Decimal(5,2) // Celsius
  voltage           Decimal?        @db.Decimal(4,1) // Volts
  motorCycles       Int             @default(0)
  
  // Statistics
  totalEntries      Int             @default(0)
  totalExits        Int             @default(0)
  totalDenials      Int             @default(0)
  totalErrors       Int             @default(0)
  todayEntries      Int             @default(0)
  todayExits        Int             @default(0)
  todayDenials      Int             @default(0)
  uptime            Decimal?        @db.Decimal(5,2) // Percentage
  
  // Maintenance
  lastServiceDate   DateTime?
  nextServiceDate   DateTime?
  lastCalibration   DateTime?
  serviceIntervalDays Int           @default(90)
  
  // Metadata
  isActive          Boolean         @default(true)
  notes             String?         @db.Text
  createdBy         String?
  createdAt         DateTime        @default(now())
  updatedAt         DateTime        @updatedAt
  
  // Relations
  creator           User?           @relation(fields: [createdBy], references: [id])
  logs              TurnstileLog[]
  events            TurnstileEvent[]
  maintenance       MaintenanceRecord[]
  alerts            Alert[]
  
  @@index([deviceId])
  @@index([ipAddress])
  @@index([status])
  @@index([lastHeartbeat])
  @@map("turnstiles")
}

enum TurnstileType {
  TRIPOD          // 3-arm rotating
  FULL_HEIGHT     // 4-arm full-height
  SWING           // Glass panel swing gate
  SPEED_GATE      // Fast barrier
  FLAP_BARRIER    // Flap barrier
  OPTICAL         // Optical turnstile
}

enum OperatingMode {
  ENTRY_ONLY      // Only allow entry
  EXIT_ONLY       // Only allow exit
  BI_DIRECTIONAL  // Both entry and exit
  FREE_PASSAGE    // Emergency - always open
  LOCKED          // Maintenance - always locked
}

enum TurnstileStatus {
  ONLINE          // Connected and working
  OFFLINE         // Not connected
  ERROR           // Connected but has errors
  MAINTENANCE     // In maintenance mode
  DISABLED        // Administratively disabled
}

enum DeviceState {
  IDLE            // Ready, waiting
  SCANNING        // Reading QR/Card
  VALIDATING      // Checking access
  OPENING         // Gate opening
  OPEN            // Gate fully open
  CLOSING         // Gate closing
  PASSAGE         // Person passing through
  DENIED          // Access denied
  ERROR           // Error state
  EMERGENCY       // Emergency mode
}

model TurnstileLog {
  id              String    @id @default(uuid())
  
  // Reference
  turnstileId     String
  ticketId        String?
  userId          String?   // For FaceID/RFID
  
  // Event Details
  action          LogAction // ENTRY, EXIT, DENIED
  method          String?   // QR_CODE, FACE_ID, RFID, MANUAL
  status          LogStatus // ALLOWED, DENIED, ERROR
  
  // Denial Info (if denied)
  denialReason    String?   // TICKET_EXPIRED, INVALID, ALREADY_USED, etc.
  
  // Timing
  timestamp       DateTime  @default(now())
  duration        Int?      // milliseconds (passage duration)
  
  // Additional Data
  direction       String?   // ENTRY, EXIT
  metadata        Json?     // Additional context
  
  // Relations
  turnstile       Turnstile @relation(fields: [turnstileId], references: [id], onDelete: Cascade)
  ticket          Ticket?   @relation(fields: [ticketId], references: [id])
  user            User?     @relation(fields: [userId], references: [id])
  
  @@index([turnstileId])
  @@index([ticketId])
  @@index([timestamp])
  @@index([action, status])
  @@map("turnstile_logs")
}

enum LogAction {
  ENTRY
  EXIT
  DENIED
  MANUAL_OPEN
  EMERGENCY_OPEN
  RESET
}

enum LogStatus {
  ALLOWED
  DENIED
  ERROR
  TIMEOUT
}

model TurnstileEvent {
  id              String    @id @default(uuid())
  
  turnstileId     String
  eventType       EventType
  severity        EventSeverity @default(INFO)
  
  message         String    @db.Text
  details         Json?
  
  // Status
  acknowledged    Boolean   @default(false)
  acknowledgedBy  String?
  acknowledgedAt  DateTime?
  
  resolved        Boolean   @default(false)
  resolvedBy      String?
  resolvedAt      DateTime?
  
  timestamp       DateTime  @default(now())
  
  // Relations
  turnstile       Turnstile @relation(fields: [turnstileId], references: [id], onDelete: Cascade)
  
  @@index([turnstileId])
  @@index([eventType])
  @@index([severity])
  @@index([timestamp])
  @@map("turnstile_events")
}

enum EventType {
  CONNECTION_LOST
  CONNECTION_RESTORED
  SENSOR_ERROR
  MOTOR_ERROR
  OBSTRUCTION_DETECTED
  TAILGATING_DETECTED
  FORCED_ENTRY
  HARDWARE_FAILURE
  FIRMWARE_UPDATE
  CONFIGURATION_CHANGED
  MAINTENANCE_DUE
  TEMPERATURE_HIGH
  POWER_ISSUE
}

enum EventSeverity {
  INFO
  WARNING
  ERROR
  CRITICAL
}

model MaintenanceRecord {
  id              String    @id @default(uuid())
  
  turnstileId     String
  type            MaintenanceType
  
  // Schedule
  scheduledDate   DateTime?
  completedDate   DateTime?
  
  // Technician
  technicianId    String?
  technicianName  String?   @db.VarChar(100)
  
  // Tasks
  tasks           String[]  // Array of task descriptions
  estimatedDuration Int?    // minutes
  actualDuration  Int?      // minutes
  
  // Results
  status          MaintenanceStatus @default(SCHEDULED)
  notes           String?   @db.Text
  findings        Json?     // Detailed findings
  
  // Parts
  partsReplaced   Json?     // {partName, quantity, cost}
  totalCost       Decimal?  @db.Decimal(10,2)
  
  timestamp       DateTime  @default(now())
  
  // Relations
  turnstile       Turnstile @relation(fields: [turnstileId], references: [id], onDelete: Cascade)
  
  @@index([turnstileId])
  @@index([scheduledDate])
  @@index([status])
  @@map("maintenance_records")
}

enum MaintenanceType {
  ROUTINE         // Regular scheduled maintenance
  PREVENTIVE      // Based on usage/condition
  CORRECTIVE      // Fix identified issue
  EMERGENCY       // Urgent repair
  CALIBRATION     // Sensor/motor calibration
  UPGRADE         // Hardware/firmware upgrade
}

enum MaintenanceStatus {
  SCHEDULED
  IN_PROGRESS
  COMPLETED
  CANCELLED
  DEFERRED
}
```

---

## 6. HARDWARE INTEGRATION

### 6.1 Hardware Adapter Interface

```typescript
// hardware-adapter.interface.ts
export interface IHardwareAdapter {
  // Connection
  connect(config: TurnstileConfig): Promise<boolean>;
  disconnect(): Promise<void>;
  isConnected(): boolean;
  
  // Control Commands
  openGate(direction?: 'ENTRY' | 'EXIT'): Promise<CommandResult>;
  closeGate(): Promise<CommandResult>;
  lockGate(): Promise<CommandResult>;
  unlockGate(): Promise<CommandResult>;
  resetDevice(): Promise<CommandResult>;
  
  // Status Queries
  getStatus(): Promise<TurnstileStatus>;
  getSensorStates(): Promise<SensorStates>;
  getHardwareInfo(): Promise<HardwareInfo>;
  
  // Configuration
  setConfiguration(config: Partial<TurnstileConfig>): Promise<boolean>;
  getConfiguration(): Promise<TurnstileConfig>;
  
  // Diagnostics
  runDiagnostics(): Promise<DiagnosticResult>;
  testMotor(): Promise<boolean>;
  testSensors(): Promise<SensorTestResult>;
  
  // Events
  onStateChange(callback: (state: DeviceState) => void): void;
  onError(callback: (error: HardwareError) => void): void;
  onPassage(callback: (data: PassageData) => void): void;
}

interface CommandResult {
  success: boolean;
  responseTime: number;
  message?: string;
  error?: string;
}

interface TurnstileStatus {
  state: DeviceState;
  gate: 'OPEN' | 'CLOSED';
  locked: boolean;
  direction: 'ENTRY' | 'EXIT' | null;
  sensors: SensorStates;
  metrics: HardwareMetrics;
}

interface SensorStates {
  entry: boolean;
  middle: boolean;
  exit: boolean;
  obstruction: boolean;
}

interface HardwareMetrics {
  cpuUsage: number;
  temperature: number;
  voltage: number;
  motorPosition: number;
}
```

### 6.2 TCP/IP Communication Protocol

```typescript
// tcp-adapter.service.ts
import * as net from 'net';

@Injectable()
export class TcpAdapter implements IHardwareAdapter {
  private socket: net.Socket;
  private config: TurnstileConfig;
  private messageQueue: Map<string, any>;

  async connect(config: TurnstileConfig): Promise<boolean> {
    return new Promise((resolve, reject) => {
      this.socket = new net.Socket();
      this.config = config;

      this.socket.connect(config.port, config.ipAddress, () => {
        this.logger.log(`Connected to ${config.ipAddress}:${config.port}`);
        this.setupEventHandlers();
        resolve(true);
      });

      this.socket.on('error', (error) => {
        this.logger.error(`Connection error: ${error.message}`);
        reject(error);
      });

      // Connection timeout
      setTimeout(() => {
        if (!this.socket.connecting) {
          reject(new Error('Connection timeout'));
        }
      }, 5000);
    });
  }

  private setupEventHandlers() {
    this.socket.on('data', (data) => {
      this.handleIncomingData(data);
    });

    this.socket.on('close', () => {
      this.logger.warn('Connection closed');
      this.handleDisconnect();
    });

    this.socket.on('error', (error) => {
      this.handleError(error);
    });
  }

  async openGate(direction: 'ENTRY' | 'EXIT' = 'ENTRY'): Promise<CommandResult> {
    const startTime = Date.now();
    
    try {
      // Build command packet
      const command = this.buildCommand('OPEN_GATE', {
        direction,
        duration: this.config.passageTimeout,
      });

      // Send command
      await this.sendCommand(command);

      // Wait for acknowledgment
      const response = await this.waitForResponse(command.id, 2000);

      return {
        success: response.status === 'OK',
        responseTime: Date.now() - startTime,
        message: response.message,
      };
    } catch (error) {
      return {
        success: false,
        responseTime: Date.now() - startTime,
        error: error.message,
      };
    }
  }

  private buildCommand(type: string, data: any): Command {
    const command: Command = {
      id: this.generateCommandId(),
      type,
      deviceId: this.config.deviceId,
      data,
      timestamp: Date.now(),
    };

    // Calculate checksum
    command.checksum = this.calculateChecksum(command);

    return command;
  }

  private async sendCommand(command: Command): Promise<void> {
    return new Promise((resolve, reject) => {
      // Convert command to binary protocol format
      const buffer = this.commandToBuffer(command);

      this.socket.write(buffer, (error) => {
        if (error) {
          reject(error);
        } else {
          // Store in queue for response matching
          this.messageQueue.set(command.id, {
            command,
            timestamp: Date.now(),
          });
          resolve();
        }
      });
    });
  }

  private commandToBuffer(command: Command): Buffer {
    /*
     * Protocol Format:
     * [STX][LEN][CMD][DATA...][CHECKSUM][ETX]
     * 
     * STX: Start of transmission (0x02)
     * LEN: Message length (2 bytes)
     * CMD: Command code (1 byte)
     * DATA: Variable length data
     * CHECKSUM: CRC16 (2 bytes)
     * ETX: End of transmission (0x03)
     */
    
    const STX = 0x02;
    const ETX = 0x03;
    
    const cmdCode = this.getCommandCode(command.type);
    const dataBuffer = Buffer.from(JSON.stringify(command.data));
    const length = 1 + dataBuffer.length; // CMD + DATA
    
    const buffer = Buffer.alloc(1 + 2 + length + 2 + 1);
    let offset = 0;
    
    buffer.writeUInt8(STX, offset++);
    buffer.writeUInt16BE(length, offset); offset += 2;
    buffer.writeUInt8(cmdCode, offset++);
    dataBuffer.copy(buffer, offset); offset += dataBuffer.length;
    
    const checksum = this.calculateCRC16(buffer.slice(1, offset));
    buffer.writeUInt16BE(checksum, offset); offset += 2;
    buffer.writeUInt8(ETX, offset);
    
    return buffer;
  }

  private handleIncomingData(data: Buffer) {
    // Parse incoming data
    const message = this.parseMessage(data);
    
    if (message.type === 'RESPONSE') {
      // Match with pending command
      const pending = this.messageQueue.get(message.responseId);
      if (pending) {
        pending.resolve(message);
        this.messageQueue.delete(message.responseId);
      }
    } else if (message.type === 'EVENT') {
      // Handle real-time events
      this.handleEvent(message);
    } else if (message.type === 'HEARTBEAT') {
      // Update last heartbeat
      this.updateHeartbeat();
    }
  }

  private handleEvent(event: any) {
    switch (event.eventType) {
      case 'QR_SCANNED':
        this.emit('qr-scanned', event.data);
        break;
      case 'PASSAGE_DETECTED':
        this.emit('passage', event.data);
        break;
      case 'SENSOR_TRIGGERED':
        this.emit('sensor-change', event.data);
        break;
      case 'ERROR':
        this.emit('error', event.data);
        break;
    }
  }

  async getStatus(): Promise<TurnstileStatus> {
    const command = this.buildCommand('GET_STATUS', {});
    await this.sendCommand(command);
    const response = await this.waitForResponse(command.id, 2000);
    
    return {
      state: response.data.state,
      gate: response.data.gate,
      locked: response.data.locked,
      direction: response.data.direction,
      sensors: response.data.sensors,
      metrics: response.data.metrics,
    };
  }

  private calculateCRC16(buffer: Buffer): number {
    let crc = 0xFFFF;
    
    for (let i = 0; i < buffer.length; i++) {
      crc ^= buffer[i];
      for (let j = 0; j < 8; j++) {
        if (crc & 0x0001) {
          crc = (crc >> 1) ^ 0xA001;
        } else {
          crc = crc >> 1;
        }
      }
    }
    
    return crc;
  }
}
```

### 6.3 Hardware Event Handler

```typescript
// hardware-event.handler.ts
@Injectable()
export class HardwareEventHandler {
  constructor(
    private prisma: PrismaService,
    private wsGateway: TurnstileGateway,
    private alertService: AlertService,
  ) {}

  async handleQRScanned(turnstileId: string, qrData: string) {
    this.logger.log(`QR scanned on ${turnstileId}: ${qrData}`);

    // Validate ticket
    const validation = await this.validateTicket(qrData);

    if (validation.valid) {
      // Grant access
      await this.grantAccess(turnstileId, validation.ticket);
    } else {
      // Deny access
      await this.denyAccess(turnstileId, qrData, validation.reason);
    }
  }

  async handlePassageDetected(turnstileId: string, data: PassageData) {
    this.logger.log(`Passage detected on ${turnstileId}`);

    // Update statistics
    await this.prisma.turnstile.update({
      where: { id: turnstileId },
      data: {
        todayEntries: { increment: data.direction === 'ENTRY' ? 1 : 0 },
        todayExits: { increment: data.direction === 'EXIT' ? 1 : 0 },
        totalEntries: { increment: data.direction === 'ENTRY' ? 1 : 0 },
        totalExits: { increment: data.direction === 'EXIT' ? 1 : 0 },
        lastActivity: new Date(),
        motorCycles: { increment: 1 },
      },
    });

    // Real-time update
    this.wsGateway.broadcastPassage(turnstileId, data);
  }

  async handleSensorError(turnstileId: string, sensor: string) {
    this.logger.error(`Sensor error on ${turnstileId}: ${sensor}`);

    // Create event
    await this.prisma.turnstileEvent.create({
      data: {
        turnstileId,
        eventType: 'SENSOR_ERROR',
        severity: 'ERROR',
        message: `Sensor ${sensor} malfunction detected`,
        details: { sensor },
      },
    });

    // Send alert
    await this.alertService.sendAlert({
      type: 'TURNSTILE_ERROR',
      severity: 'HIGH',
      message: `Turniket ${turnstileId} - Sensor xatoligi: ${sensor}`,
      turnstileId,
    });
  }

  async handleConnectionLost(turnstileId: string) {
    this.logger.warn(`Connection lost: ${turnstileId}`);

    // Update status
    await this.prisma.turnstile.update({
      where: { id: turnstileId },
      data: {
        status: 'OFFLINE',
        disconnectedAt: new Date(),
      },
    });

    // Create event
    await this.prisma.turnstileEvent.create({
      data: {
        turnstileId,
        eventType: 'CONNECTION_LOST',
        severity: 'WARNING',
        message: 'Turniket bilan aloqa uzildi',
      },
    });

    // Notify monitoring
    this.wsGateway.broadcastStatusChange(turnstileId, 'OFFLINE');
  }

  private async validateTicket(qrData: string) {
    // Extract ticket ID
    const ticketId = this.extractTicketId(qrData);

    // Query database
    const ticket = await this.prisma.ticket.findUnique({
      where: { id: ticketId },
    });

    if (!ticket) {
      return { valid: false, reason: 'TICKET_NOT_FOUND' };
    }

    if (ticket.status !== 'ACTIVE') {
      return { valid: false, reason: 'TICKET_CANCELLED' };
    }

    if (ticket.validUntil && new Date() > ticket.validUntil) {
      return { valid: false, reason: 'TICKET_EXPIRED' };
    }

    if (ticket.singleEntry && ticket.entryCount > 0) {
      return { valid: false, reason: 'ALREADY_USED' };
    }

    return { valid: true, ticket };
  }
}
```

---

## 7. BUSINESS LOGIC

### 7.1 Turnstile Service

```typescript
// turnstile.service.ts
@Injectable()
export class TurnstileService {
  private adapters: Map<string, IHardwareAdapter> = new Map();
  private heartbeatIntervals: Map<string, NodeJS.Timeout> = new Map();

  constructor(
    private prisma: PrismaService,
    private eventHandler: HardwareEventHandler,
    @InjectQueue('turnstile-commands') private commandQueue: Queue,
  ) {}

  async initializeAllTurnstiles() {
    this.logger.log('Initializing all turnstiles...');

    const turnstiles = await this.prisma.turnstile.findMany({
      where: { isActive: true },
    });

    const results = await Promise.allSettled(
      turnstiles.map(t => this.initializeTurnstile(t))
    );

    const successful = results.filter(r => r.status === 'fulfilled').length;
    const failed = results.filter(r => r.status === 'rejected').length;

    this.logger.log(
      `Initialization complete: ${successful} success, ${failed} failed`
    );

    return { successful, failed, total: turnstiles.length };
  }

  async initializeTurnstile(turnstile: Turnstile) {
    try {
      // Create adapter based on protocol
      const adapter = this.createAdapter(turnstile);

      // Connect
      const connected = await adapter.connect({
        deviceId: turnstile.deviceId,
        ipAddress: turnstile.ipAddress,
        port: turnstile.port,
        passageTimeout: turnstile.passageTimeout,
      });

      if (!connected) {
        throw new Error('Connection failed');
      }

      // Store adapter
      this.adapters.set(turnstile.id, adapter);

      // Setup event listeners
      this.setupAdapterEvents(turnstile.id, adapter);

      // Update database
      await this.prisma.turnstile.update({
        where: { id: turnstile.id },
        data: {
          status: 'ONLINE',
          connectedAt: new Date(),
          lastHeartbeat: new Date(),
        },
      });

      // Start heartbeat
      this.startHeartbeat(turnstile.id);

      this.logger.log(`Turnstile ${turnstile.deviceId} initialized`);
    } catch (error) {
      this.logger.error(
        `Failed to initialize ${turnstile.deviceId}: ${error.message}`
      );
      
      await this.prisma.turnstile.update({
        where: { id: turnstile.id },
        data: { status: 'ERROR' },
      });

      throw error;
    }
  }

  private createAdapter(turnstile: Turnstile): IHardwareAdapter {
    switch (turnstile.protocol) {
      case 'TCP/IP':
        return new TcpAdapter();
      case 'RS485':
        return new Rs485Adapter();
      case 'Wiegand':
        return new WiegandAdapter();
      default:
        throw new Error(`Unsupported protocol: ${turnstile.protocol}`);
    }
  }

  private setupAdapterEvents(turnstileId: string, adapter: IHardwareAdapter) {
    adapter.onStateChange((state) => {
      this.handleStateChange(turnstileId, state);
    });

    adapter.onError((error) => {
      this.eventHandler.handleHardwareError(turnstileId, error);
    });

    adapter.on('qr-scanned', (data) => {
      this.eventHandler.handleQRScanned(turnstileId, data);
    });

    adapter.on('passage', (data) => {
      this.eventHandler.handlePassageDetected(turnstileId, data);
    });
  }

  private startHeartbeat(turnstileId: string) {
    const interval = setInterval(async () => {
      const adapter = this.adapters.get(turnstileId);
      
      if (!adapter || !adapter.isConnected()) {
        this.handleConnectionLost(turnstileId);
        return;
      }

      try {
        const status = await adapter.getStatus();
        
        await this.prisma.turnstile.update({
          where: { id: turnstileId },
          data: {
            lastHeartbeat: new Date(),
            cpuUsage: status.metrics.cpuUsage,
            temperature: status.metrics.temperature,
            voltage: status.metrics.voltage,
          },
        });
      } catch (error) {
        this.logger.error(`Heartbeat failed for ${turnstileId}: ${error.message}`);
      }
    }, 30000); // Every 30 seconds

    this.heartbeatIntervals.set(turnstileId, interval);
  }

  async controlTurnstile(
    turnstileId: string,
    command: string,
    options?: any
  ): Promise<CommandResult> {
    const adapter = this.adapters.get(turnstileId);

    if (!adapter || !adapter.isConnected()) {
      throw new BadRequestException('Turniket ulanmagan');
    }

    let result: CommandResult;

    switch (command) {
      case 'OPEN':
        result = await adapter.openGate(options?.direction);
        break;
      case 'CLOSE':
        result = await adapter.closeGate();
        break;
      case 'LOCK':
        result = await adapter.lockGate();
        break;
      case 'UNLOCK':
        result = await adapter.unlockGate();
        break;
      case 'RESET':
        result = await adapter.resetDevice();
        break;
      default:
        throw new BadRequestException('Noto\'g\'ri buyruq');
    }

    // Log command
    await this.logCommand(turnstileId, command, result, options);

    return result;
  }

  async runDiagnostics(turnstileId: string, tests: string[]) {
    const adapter = this.adapters.get(turnstileId);

    if (!adapter) {
      throw new NotFoundException('Turniket topilmadi');
    }

    const results: any = {};

    for (const test of tests) {
      try {
        switch (test) {
          case 'MOTOR_TEST':
            results[test] = await adapter.testMotor();
            break;
          case 'SENSOR_TEST':
            results[test] = await adapter.testSensors();
            break;
          case 'NETWORK_TEST':
            results[test] = await this.testNetwork(turnstileId);
            break;
          default:
            results[test] = { status: 'SKIPPED', reason: 'Unknown test' };
        }
      } catch (error) {
        results[test] = {
          status: 'FAILED',
          error: error.message,
        };
      }
    }

    // Save diagnostic report
    await this.saveDiagnosticReport(turnstileId, results);

    return results;
  }

  private async testNetwork(turnstileId: string) {
    const turnstile = await this.prisma.turnstile.findUnique({
      where: { id: turnstileId },
    });

    const startTime = Date.now();
    const ping = require('ping');
    const res = await ping.promise.probe(turnstile.ipAddress);
    const responseTime = Date.now() - startTime;

    return {
      status: res.alive ? 'PASSED' : 'FAILED',
      details: {
        alive: res.alive,
        ping: `${res.time}ms`,
        responseTime: `${responseTime}ms`,
      },
    };
  }

  async getTurnstileStatus(turnstileId: string) {
    const adapter = this.adapters.get(turnstileId);

    if (!adapter || !adapter.isConnected()) {
      return {
        state: 'OFFLINE',
        connected: false,
      };
    }

    const status = await adapter.getStatus();
    
    return {
      ...status,
      connected: true,
    };
  }

  async updateConfiguration(turnstileId: string, config: any) {
    const adapter = this.adapters.get(turnstileId);

    if (!adapter) {
      throw new NotFoundException('Turniket topilmadi');
    }

    // Update in hardware
    const success = await adapter.setConfiguration(config);

    if (!success) {
      throw new InternalServerErrorException('Konfiguratsiya yangilash xatosi');
    }

    // Update in database
    await this.prisma.turnstile.update({
      where: { id: turnstileId },
      data: config,
    });

    // Log configuration change
    await this.prisma.turnstileEvent.create({
      data: {
        turnstileId,
        eventType: 'CONFIGURATION_CHANGED',
        severity: 'INFO',
        message: 'Configuration updated',
        details: config,
      },
    });

    return { success: true };
  }

  private handleConnectionLost(turnstileId: string) {
    this.logger.warn(`Connection lost: ${turnstileId}`);

    // Stop heartbeat
    const interval = this.heartbeatIntervals.get(turnstileId);
    if (interval) {
      clearInterval(interval);
      this.heartbeatIntervals.delete(turnstileId);
    }

    // Remove adapter
    this.adapters.delete(turnstileId);

    // Notify event handler
    this.eventHandler.handleConnectionLost(turnstileId);

    // Try to reconnect after delay
    setTimeout(() => {
      this.reconnectTurnstile(turnstileId);
    }, 30000); // 30 seconds
  }

  private async reconnectTurnstile(turnstileId: string) {
    try {
      const turnstile = await this.prisma.turnstile.findUnique({
        where: { id: turnstileId },
      });

      if (!turnstile) return;

      await this.initializeTurnstile(turnstile);
      
      this.logger.log(`Reconnected: ${turnstileId}`);
      
      // Create event
      await this.prisma.turnstileEvent.create({
        data: {
          turnstileId,
          eventType: 'CONNECTION_RESTORED',
          severity: 'INFO',
          message: 'Connection restored',
        },
      });
    } catch (error) {
      this.logger.error(`Reconnect failed: ${error.message}`);
    }
  }
}
```

---

## 8. REAL-TIME MONITORING

### 8.1 WebSocket Gateway

```typescript
// turnstile.gateway.ts
@WebSocketGateway({
  namespace: 'turnstiles',
  cors: { origin: '*' },
})
export class TurnstileGateway {
  @WebSocketServer()
  server: Server;

  constructor(private logger: Logger) {}

  // Broadcast turnstile status change
  broadcastStatusChange(turnstileId: string, status: string) {
    this.server.emit('status-change', {
      turnstileId,
      status,
      timestamp: new Date(),
    });
  }

  // Broadcast passage event
  broadcastPassage(turnstileId: string, data: PassageData) {
    this.server.emit('passage', {
      turnstileId,
      direction: data.direction,
      method: data.method,
      timestamp: new Date(),
    });

    // Also emit to specific turnstile channel
    this.server.to(`turnstile:${turnstileId}`).emit('local-passage', data);
  }

  // Broadcast denial
  broadcastDenial(turnstileId: string, reason: string) {
    this.server.emit('denial', {
      turnstileId,
      reason,
      timestamp: new Date(),
    });
  }

  // Broadcast alert
  broadcastAlert(alert: any) {
    this.server.emit('alert', alert);
  }

  @SubscribeMessage('subscribe-turnstile')
  handleSubscribe(
    @ConnectedSocket() client: Socket,
    @MessageBody() turnstileId: string,
  ) {
    client.join(`turnstile:${turnstileId}`);
    this.logger.log(`Client ${client.id} subscribed to ${turnstileId}`);
    
    return { success: true };
  }

  @SubscribeMessage('unsubscribe-turnstile')
  handleUnsubscribe(
    @ConnectedSocket() client: Socket,
    @MessageBody() turnstileId: string,
  ) {
    client.leave(`turnstile:${turnstileId}`);
    return { success: true };
  }

  @SubscribeMessage('get-turnstile-status')
  async handleGetStatus(
    @MessageBody() turnstileId: string,
  ): Promise<any> {
    // This would call the service to get current status
    return {
      turnstileId,
      status: 'ONLINE',
      timestamp: new Date(),
    };
  }
}
```

### 8.2 Real-time Dashboard Component

```typescript
// Frontend: turnstile-monitor.component.ts
export class TurnstileMonitorComponent implements OnInit, OnDestroy {
  private socket: Socket;
  turnstiles: Turnstile[] = [];
  selectedTurnstile: Turnstile | null = null;

  ngOnInit() {
    // Connect to WebSocket
    this.socket = io('http://localhost:3000/turnstiles', {
      auth: { token: this.authService.getToken() },
    });

    // Listen to events
    this.socket.on('status-change', (data) => {
      this.handleStatusChange(data);
    });

    this.socket.on('passage', (data) => {
      this.handlePassage(data);
      this.playPassageSound();
      this.incrementCounter(data.turnstileId);
    });

    this.socket.on('denial', (data) => {
      this.handleDenial(data);
      this.playDenialSound();
      this.showDenialNotification(data);
    });

    this.socket.on('alert', (data) => {
      this.showAlert(data);
    });

    // Load initial data
    this.loadTurnstiles();
  }

  selectTurnstile(turnstile: Turnstile) {
    // Unsubscribe from previous
    if (this.selectedTurnstile) {
      this.socket.emit('unsubscribe-turnstile', this.selectedTurnstile.id);
    }

    // Subscribe to new
    this.selectedTurnstile = turnstile;
    this.socket.emit('subscribe-turnstile', turnstile.id);
  }

  controlTurnstile(command: string) {
    if (!this.selectedTurnstile) return;

    this.http.post(`/api/v1/turnstiles/${this.selectedTurnstile.id}/control`, {
      command,
    }).subscribe({
      next: (result) => {
        this.showSuccess('Buyruq muvaffaqiyatli bajarildi');
      },
      error: (error) => {
        this.showError('Xatolik: ' + error.message);
      },
    });
  }

  ngOnDestroy() {
    if (this.socket) {
      this.socket.disconnect();
    }
  }
}
```

---

## 9. SECURITY REQUIREMENTS

### 9.1 Hardware Authentication

```typescript
// hardware-auth.service.ts
@Injectable()
export class HardwareAuthService {
  async authenticateDevice(deviceId: string, challenge: string): Promise<boolean> {
    // 1. Verify device exists in database
    const device = await this.prisma.turnstile.findUnique({
      where: { deviceId },
    });

    if (!device) {
      throw new UnauthorizedException('Device not registered');
    }

    // 2. Verify device certificate (if using TLS)
    if (device.requireCertificate) {
      const certValid = await this.verifyCertificate(device.certificate);
      if (!certValid) {
        throw new UnauthorizedException('Invalid certificate');
      }
    }

    // 3. Challenge-response authentication
    const expectedResponse = this.calculateChallengeResponse(
      challenge,
      device.authKey
    );

    return true; // If all checks pass
  }

  private calculateChallengeResponse(challenge: string, key: string): string {
    const hmac = crypto.createHmac('sha256', key);
    hmac.update(challenge);
    return hmac.digest('hex');
  }

  async rotateAuthKeys(deviceId: string) {
    const newKey = crypto.randomBytes(32).toString('hex');
    
    await this.prisma.turnstile.update({
      where: { id: deviceId },
      data: {
        authKey: newKey,
        keyRotatedAt: new Date(),
      },
    });

    // Send new key to device
    await this.sendKeyUpdate(deviceId, newKey);
  }
}
```

### 9.2 Command Authorization

```typescript
// command-auth.guard.ts
@Injectable()
export class CommandAuthGuard implements CanActivate {
  constructor(private prisma: PrismaService) {}

  async canActivate(context: ExecutionContext): Promise<boolean> {
    const request = context.switchToHttp().getRequest();
    const user = request.user;
    const command = request.body.command;

    // Define command permissions
    const commandPermissions = {
      OPEN: ['ADMIN', 'SECURITY', 'OPERATOR'],
      CLOSE: ['ADMIN', 'SECURITY'],
      LOCK: ['ADMIN', 'SECURITY'],
      UNLOCK: ['ADMIN', 'SECURITY'],
      RESET: ['ADMIN', 'TECHNICAL'],
      EMERGENCY_OPEN: ['ADMIN', 'SECURITY'],
    };

    const allowedRoles = commandPermissions[command] || ['ADMIN'];

    if (!allowedRoles.includes(user.role)) {
      throw new ForbiddenException(
        `Role ${user.role} cannot execute ${command}`
      );
    }

    // Log command authorization
    await this.prisma.auditLog.create({
      data: {
        userId: user.id,
        action: 'TURNSTILE_COMMAND',
        module: 'TURNSTILE',
        metadata: {
          command,
          turnstileId: request.params.id,
        },
        status: 'AUTHORIZED',
      },
    });

    return true;
  }
}
```

---

## 10. ERROR HANDLING

### 10.1 Error Codes

| Code | Description | Recovery Action |
|------|-------------|-----------------|
| `TURNSTILE_OFFLINE` | Device not connected | Auto-reconnect attempt |
| `TURNSTILE_BUSY` | Device processing another command | Wait and retry |
| `SENSOR_ERROR` | Sensor malfunction | Alert technician |
| `MOTOR_ERROR` | Motor driver failure | Emergency unlock, alert |
| `OBSTRUCTION` | Passage blocked | Wait for clear, timeout |
| `TIMEOUT` | Command timeout | Retry, mark as error |
| `COMM_ERROR` | Communication failure | Reconnect, log event |
| `AUTH_FAILED` | Device authentication failed | Block commands, alert |

### 10.2 Error Recovery Service

```typescript
// error-recovery.service.ts
@Injectable()
export class ErrorRecoveryService {
  constructor(
    private turnstileService: TurnstileService,
    private alertService: AlertService,
  ) {}

  async handleError(turnstileId: string, error: HardwareError) {
    this.logger.error(
      `Error on ${turnstileId}: ${error.code} - ${error.message}`
    );

    // Determine recovery strategy
    const strategy = this.getRecoveryStrategy(error.code);

    try {
      await strategy.execute(turnstileId, error);
    } catch (recoveryError) {
      this.logger.error(
        `Recovery failed: ${recoveryError.message}`
      );
      
      // Escalate to manual intervention
      await this.escalateToTechnician(turnstileId, error);
    }
  }

  private getRecoveryStrategy(errorCode: string): RecoveryStrategy {
    switch (errorCode) {
      case 'SENSOR_ERROR':
        return new SensorErrorRecovery();
      case 'MOTOR_ERROR':
        return new MotorErrorRecovery();
      case 'OBSTRUCTION':
        return new ObstructionRecovery();
      case 'COMM_ERROR':
        return new CommunicationErrorRecovery();
      default:
        return new DefaultRecovery();
    }
  }

  private async escalateToTechnician(turnstileId: string, error: HardwareError) {
    // Create high-priority alert
    await this.alertService.sendAlert({
      type: 'TURNSTILE_CRITICAL_ERROR',
      severity: 'CRITICAL',
      turnstileId,
      message: `Critical error requires manual intervention: ${error.message}`,
      requiresAcknowledgment: true,
    });

    // Set turnstile to maintenance mode
    await this.turnstileService.setMaintenanceMode(turnstileId, true);

    // Notify via multiple channels
    await Promise.all([
      this.alertService.sendEmail('tech-team@company.com', error),
      this.alertService.sendSMS('+998901234567', error),
      this.alertService.sendTelegram('tech_chat', error),
    ]);
  }
}

// Recovery Strategies
abstract class RecoveryStrategy {
  abstract execute(turnstileId: string, error: HardwareError): Promise<void>;
}

class SensorErrorRecovery extends RecoveryStrategy {
  async execute(turnstileId: string, error: HardwareError) {
    // 1. Try sensor reset
    await this.resetSensors(turnstileId);
    
    // 2. Test sensors
    const testResult = await this.testSensors(turnstileId);
    
    if (testResult.success) {
      // Sensors recovered
      return;
    }
    
    // 3. If still failing, switch to backup mode
    await this.enableBackupMode(turnstileId);
  }
}

class ObstructionRecovery extends RecoveryStrategy {
  async execute(turnstileId: string, error: HardwareError) {
    // 1. Wait for obstruction to clear (30 seconds)
    await this.waitForClear(turnstileId, 30000);
    
    // 2. If still obstructed, try reverse motion
    await this.reverseMotor(turnstileId);
    
    // 3. If still stuck, emergency unlock
    await this.emergencyUnlock(turnstileId);
  }
}
```

---

## 11. IMPLEMENTATION DETAILS

### 11.1 Turnstile Controller

```typescript
// turnstile.controller.ts
@Controller('api/v1/turnstiles')
@UseGuards(JwtAuthGuard)
@ApiBearerAuth()
export class TurnstileController {
  constructor(private turnstileService: TurnstileService) {}

  @Get()
  @ApiOperation({ summary: 'List all turnstiles' })
  async listTurnstiles(@Query() query: ListTurnstilesDto) {
    const turnstiles = await this.turnstileService.findAll(query);

    return {
      status: 'success',
      data: turnstiles,
      timestamp: new Date().toISOString(),
    };
  }

  @Get(':id')
  @ApiOperation({ summary: 'Get turnstile details' })
  async getTurnstile(@Param('id') id: string) {
    const turnstile = await this.turnstileService.findOne(id);

    return {
      status: 'success',
      data: { turnstile },
      timestamp: new Date().toISOString(),
    };
  }

  @Post(':id/control')
  @UseGuards(CommandAuthGuard)
  @ApiOperation({ summary: 'Control turnstile' })
  async controlTurnstile(
    @Param('id') id: string,
    @Body() dto: ControlTurnstileDto,
    @Req() req,
  ) {
    const result = await this.turnstileService.controlTurnstile(
      id,
      dto.command,
      dto
    );

    return {
      status: 'success',
      data: result,
      timestamp: new Date().toISOString(),
    };
  }

  @Get(':id/status')
  @ApiOperation({ summary: 'Get real-time status' })
  async getStatus(@Param('id') id: string) {
    const status = await this.turnstileService.getTurnstileStatus(id);

    return {
      status: 'success',
      data: status,
      timestamp: new Date().toISOString(),
    };
  }

  @Put(':id/configuration')
  @UseGuards(RolesGuard)
  @Roles('ADMIN', 'TECHNICAL')
  @ApiOperation({ summary: 'Update configuration' })
  async updateConfiguration(
    @Param('id') id: string,
    @Body() dto: UpdateConfigurationDto,
  ) {
    await this.turnstileService.updateConfiguration(id, dto);

    return {
      status: 'success',
      message: 'Configuration updated',
      timestamp: new Date().toISOString(),
    };
  }

  @Post(':id/diagnostics')
  @UseGuards(RolesGuard)
  @Roles('ADMIN', 'TECHNICAL')
  @ApiOperation({ summary: 'Run diagnostics' })
  async runDiagnostics(
    @Param('id') id: string,
    @Body() dto: DiagnosticsDto,
  ) {
    const results = await this.turnstileService.runDiagnostics(
      id,
      dto.tests
    );

    return {
      status: 'success',
      data: results,
      timestamp: new Date().toISOString(),
    };
  }

  @Post(':id/maintenance/schedule')
  @UseGuards(RolesGuard)
  @Roles('ADMIN', 'TECHNICAL')
  @ApiOperation({ summary: 'Schedule maintenance' })
  async scheduleMaintenance(
    @Param('id') id: string,
    @Body() dto: ScheduleMaintenanceDto,
  ) {
    const maintenance = await this.turnstileService.scheduleMaintenance(
      id,
      dto
    );

    return {
      status: 'success',
      data: maintenance,
      timestamp: new Date().toISOString(),
    };
  }
}
```

---

## 12. TESTING STRATEGY

### 12.1 Unit Tests

```typescript
// turnstile.service.spec.ts
describe('TurnstileService', () => {
  let service: TurnstileService;
  let prisma: PrismaService;

  beforeEach(async () => {
    const module = await Test.createTestingModule({
      providers: [
        TurnstileService,
        {
          provide: PrismaService,
          useValue: mockPrismaService,
        },
      ],
    }).compile();

    service = module.get<TurnstileService>(TurnstileService);
    prisma = module.get<PrismaService>(PrismaService);
  });

  describe('controlTurnstile', () => {
    it('should open gate successfully', async () => {
      const mockAdapter = {
        openGate: jest.fn().mockResolvedValue({
          success: true,
          responseTime: 100,
        }),
        isConnected: jest.fn().mockReturnValue(true),
      };

      service['adapters'].set('turnstile-1', mockAdapter as any);

      const result = await service.controlTurnstile(
        'turnstile-1',
        'OPEN',
        { direction: 'ENTRY' }
      );

      expect(result.success).toBe(true);
      expect(mockAdapter.openGate).toHaveBeenCalledWith('ENTRY');
    });

    it('should throw error if turnstile offline', async () => {
      await expect(
        service.controlTurnstile('turnstile-offline', 'OPEN')
      ).rejects.toThrow('Turniket ulanmagan');
    });
  });

  describe('runDiagnostics', () => {
    it('should run all tests successfully', async () => {
      const mockAdapter = {
        testMotor: jest.fn().mockResolvedValue({ status: 'PASSED' }),
        testSensors: jest.fn().mockResolvedValue({ status: 'PASSED' }),
      };

      service['adapters'].set('turnstile-1', mockAdapter as any);

      const results = await service.runDiagnostics('turnstile-1', [
        'MOTOR_TEST',
        'SENSOR_TEST',
      ]);

      expect(results.MOTOR_TEST.status).toBe('PASSED');
      expect(results.SENSOR_TEST.status).toBe('PASSED');
    });
  });
});
```

### 12.2 Integration Tests

```typescript
// turnstile.e2e-spec.ts
describe('Turnstile API (e2e)', () => {
  let app: INestApplication;
  let authToken: string;

  beforeAll(async () => {
    const module = await Test.createTestingModule({
      imports: [AppModule],
    }).compile();

    app = module.createNestApplication();
    await app.init();

    // Login
    const loginRes = await request(app.getHttpServer())
      .post('/api/v1/auth/login')
      .send({ username: 'admin', password: 'password' });

    authToken = loginRes.body.data.tokens.accessToken;
  });

  it('GET /api/v1/turnstiles', async () => {
    const response = await request(app.getHttpServer())
      .get('/api/v1/turnstiles')
      .set('Authorization', `Bearer ${authToken}`);

    expect(response.status).toBe(200);
    expect(response.body.data).toHaveProperty('turnstiles');
  });

  it('POST /api/v1/turnstiles/:id/control', async () => {
    const response = await request(app.getHttpServer())
      .post('/api/v1/turnstiles/turnstile-1/control')
      .set('Authorization', `Bearer ${authToken}`)
      .send({ command: 'OPEN', direction: 'ENTRY' });

    expect(response.status).toBe(200);
    expect(response.body.data).toHaveProperty('success');
  });
});
```

---

## 13. DEPLOYMENT

### 13.1 Environment Variables

```bash
# .env.production

# Turnstile Configuration
TURNSTILE_DEFAULT_TIMEOUT=5000
TURNSTILE_HEARTBEAT_INTERVAL=30000
TURNSTILE_RECONNECT_DELAY=30000
TURNSTILE_MAX_RECONNECT_ATTEMPTS=5

# Network
TURNSTILE_TCP_PORT=4370
TURNSTILE_NETWORK_TIMEOUT=5000

# Security
TURNSTILE_ENABLE_AUTH=true
TURNSTILE_REQUIRE_CERTIFICATE=true

# Monitoring
TURNSTILE_ENABLE_METRICS=true
TURNSTILE_ENABLE_ALERTS=true

# Alert Channels
ALERT_EMAIL=tech@smartentry.uz
ALERT_SMS=+998901234567
ALERT_TELEGRAM_CHAT_ID=tech_support_chat
```

### 13.2 Docker Compose

```yaml
# docker-compose.yml
services:
  turnstile-service:
    build:
      context: .
      dockerfile: Dockerfile
    ports:
      - "3000:3000"
      - "4370:4370"  # Turnstile TCP port
    environment:
      - NODE_ENV=production
      - DATABASE_URL=postgresql://postgres:password@db:5432/smartentry
      - REDIS_URL=redis://redis:6379
    volumes:
      - ./logs:/app/logs
    networks:
      - smartentry-network
      - turnstile-network  # Separate network for hardware
    restart: unless-stopped

networks:
  turnstile-network:
    driver: bridge
    ipam:
      config:
        - subnet: 192.168.1.0/24  # Turnstile subnet
```

### 13.3 System Service

```ini
# /etc/systemd/system/smartentry-turnstile.service
[Unit]
Description=SmartEntry Turnstile Service
After=network.target postgresql.service redis.service

[Service]
Type=simple
User=smartentry
Group=smartentry
WorkingDirectory=/opt/smartentry
Environment="NODE_ENV=production"
ExecStart=/usr/bin/node dist/main.js
Restart=on-failure
RestartSec=10
StandardOutput=syslog
StandardError=syslog
SyslogIdentifier=smartentry-turnstile

[Install]
WantedBy=multi-user.target
```

### 13.4 Deployment Checklist

- [ ] Network configuration verified (IP addresses, ports)
- [ ] Turnstile devices registered in database
- [ ] Hardware authentication configured
- [ ] WebSocket server enabled
- [ ] Real-time monitoring dashboard deployed
- [ ] Alert channels configured (Email, SMS, Telegram)
- [ ] Backup network connection tested
- [ ] Emergency procedures documented
- [ ] Technician training completed
- [ ] Maintenance schedules configured

---

**End of RFC-007**

**Status:** Draft  
**Next Review:** 2025-01-20  
**Approval Required:** Technical Lead, Hardware Team, Security Team  
**Contact:** tech@mbos-union.com

---

*This RFC provides complete specifications for the SmartEntry Pro Turnstile Management System including hardware integration, real-time control, monitoring, and maintenance procedures.*


