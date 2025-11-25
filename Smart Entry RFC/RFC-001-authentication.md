# SMARTENTRY PRO - RFC: AUTHENTICATION FLOW

**RFC Number:** RFC-001  
**Title:** User Authentication and Session Management  
**Version:** 1.0  
**Date:** 2025-11-05  
**Status:** Draft  
**Authors:** Development Team

---

## TABLE OF CONTENTS

1. [OVERVIEW](#1-overview)
2. [TECHNICAL STACK](#2-technical-stack)
3. [AUTHENTICATION FLOW](#3-authentication-flow)
4. [API SPECIFICATIONS](#4-api-specifications)
5. [DATABASE SCHEMA](#5-database-schema)
6. [SECURITY REQUIREMENTS](#6-security-requirements)
7. [ERROR HANDLING](#7-error-handling)
8. [IMPLEMENTATION DETAILS](#8-implementation-details)

---

## 1. OVERVIEW

### 1.1 Purpose

Ushbu RFC SmartEntry Pro tizimida foydalanuvchi autentifikatsiyasi va sessiya boshqaruvi jarayonini batafsil tavsiflaydi.

### 1.2 Scope

- Foydalanuvchi login jarayoni
- JWT token generatsiyasi va validatsiyasi
- Rol-based access control (RBAC)
- Session lifecycle management
- Security best practices

### 1.3 Goals

- ✅ Xavfsiz autentifikatsiya mexanizmi
- ✅ Token-based stateless authentication
- ✅ Role-based dashboard routing
- ✅ Session tracking va monitoring
- ✅ Brute-force protection

---

## 2. TECHNICAL STACK

```yaml
Backend Framework: NestJS 10.x
Language: TypeScript 5.x
Database: PostgreSQL 16.x
ORM: Prisma 5.x
Authentication: JWT (jsonwebtoken)
Password Hashing: bcrypt (10 rounds)
Validation: class-validator, class-transformer
API Documentation: Swagger/OpenAPI
```

**NestJS Modules:**

```
src/
├── auth/
│   ├── auth.module.ts
│   ├── auth.controller.ts
│   ├── auth.service.ts
│   ├── strategies/
│   │   ├── jwt.strategy.ts
│   │   └── local.strategy.ts
│   ├── guards/
│   │   ├── jwt-auth.guard.ts
│   │   └── roles.guard.ts
│   ├── decorators/
│   │   └── roles.decorator.ts
│   └── dto/
│       ├── login.dto.ts
│       └── auth-response.dto.ts
├── users/
│   ├── users.module.ts
│   ├── users.service.ts
│   └── entities/
│       └── user.entity.ts
└── prisma/
    ├── prisma.module.ts
    └── prisma.service.ts
```

---

## 3. AUTHENTICATION FLOW

### 3.1 High-Level Flow Diagram

```mermaid
sequenceDiagram
    participant Client
    participant API as API Gateway
    participant Auth as Auth Service
    participant User as User Service
    participant DB as PostgreSQL
    participant Cache as Redis

    Client->>API: POST /auth/login
    API->>Auth: Validate credentials
    Auth->>User: Find user by username
    User->>DB: SELECT * FROM User WHERE username=?
    DB-->>User: User record
    User-->>Auth: User object
    Auth->>Auth: bcrypt.compare(password, hash)

    alt Password valid
        Auth->>Auth: Check user status (ACTIVE/BLOCKED)
        Auth->>Auth: Check account lock (failedLoginCount)
        Auth->>Auth: Generate JWT tokens
        Auth->>DB: INSERT INTO Session
        Auth->>DB: UPDATE User SET lastLogin, failedLoginCount=0
        Auth->>Cache: Store session metadata
        Auth-->>API: { user, tokens }
        API-->>Client: 200 OK + tokens
    else Password invalid
        Auth->>DB: UPDATE User SET failedLoginCount++
        Auth->>Auth: Check if failedLoginCount >= 5
        alt Lock account
            Auth->>DB: UPDATE User SET lockedUntil=NOW()+30min
        end
        Auth-->>API: 401 Unauthorized
        API-->>Client: Error response
    end
```

### 3.2 Step-by-Step Flow

```
STEP 1: CLIENT REQUEST
├─ Client sends POST /auth/login
├─ Headers: Content-Type: application/json
└─ Body: { username, password }

STEP 2: REQUEST VALIDATION
├─ DTO validation (class-validator)
├─ Check required fields
├─ Sanitize inputs (trim, lowercase username)
└─ Validate format (username: alphanumeric, password: min 6 chars)

STEP 3: USER LOOKUP
├─ Query: SELECT * FROM "User" WHERE username = ? OR email = ?
├─ Check if user exists
└─ If not found → Return 401

STEP 4: ACCOUNT STATUS CHECK
├─ Check user.status === 'ACTIVE'
│  └─ If BLOCKED/INACTIVE → Return 403 Forbidden
├─ Check user.lockedUntil
│  └─ If NOW() < lockedUntil → Return 423 Locked
└─ Continue if valid

STEP 5: PASSWORD VERIFICATION
├─ bcrypt.compare(inputPassword, user.passwordHash)
├─ If match:
│  ├─ Reset failedLoginCount = 0
│  ├─ Update lastLogin = NOW()
│  ├─ Update lastLoginIp = request.ip
│  └─ Continue to token generation
└─ If no match:
   ├─ Increment failedLoginCount++
   ├─ If failedLoginCount >= 5:
   │  └─ Set lockedUntil = NOW() + 30 minutes
   └─ Return 401

STEP 6: JWT TOKEN GENERATION
├─ Generate Access Token:
│  ├─ Payload: { sub: user.id, username, role, type: 'access' }
│  ├─ Secret: process.env.JWT_ACCESS_SECRET
│  ├─ Expires: 1 hour (3600s)
│  └─ Algorithm: HS256
│
└─ Generate Refresh Token:
   ├─ Payload: { sub: user.id, type: 'refresh', jti: uuid() }
   ├─ Secret: process.env.JWT_REFRESH_SECRET
   ├─ Expires: 7 days (604800s)
   └─ Algorithm: HS256

STEP 7: SESSION CREATION
STEP 7: SESSION CREATION (Login paytida)
├─ INSERT INTO "Session":
│  ├─ userId: user.id
│  ├─ token: accessToken
│  ├─ refreshToken: refreshToken
│  ├─ ipAddress: request.ip
│  ├─ userAgent: request.headers['user-agent']
│  ├─ expiresAt: NOW() + SESSION_LIFETIME (standart: 12 soat)
│  ├─ lastActivity: NOW()
│  └─ isActive: true
│
└─ Cache in Redis (optional):
   ├─ Key: `session:${accessToken}`
   ├─ Value: { userId, role, expiresAt }
   └─ TTL: 3600 seconds

STEP 8: AUDIT LOG
└─ INSERT INTO "AuditLog":
   ├─ userId: user.id
   ├─ action: 'USER_LOGIN'
   ├─ module: 'AUTH'
   ├─ ipAddress: request.ip
   ├─ userAgent: request.headers['user-agent']
   ├─ status: 'SUCCESS'
   └─ createdAt: NOW()

STEP 9: RESPONSE GENERATION
├─ Prepare user object (exclude sensitive fields):
│  └─ { id, username, email, role, firstName, lastName, avatar }
│
├─ Prepare tokens object:
│  └─ { accessToken, refreshToken, expiresIn: 3600 }
│
└─ Return response:
   └─ {
        status: 'success',
        data: { user, tokens },
        timestamp: ISO8601
      }

STEP 10: CLIENT HANDLING
├─ Store accessToken in memory (Redux/Zustand)
├─ Store refreshToken in HttpOnly cookie (if web)
├─ Decode token to get user role
├─ Redirect to role-based dashboard:
│  ├─ ADMIN → /dashboard/admin
│  ├─ OPERATOR → /dashboard/operator
│  └─ TECHNICAL → /dashboard/technical
└─ Initialize WebSocket connection with token
next variant
STEP 10: CLIENT REQUESTS (HAR BIR SO‘ROVDA — SLIDING SESSION)
├─ Access token orqali autentifikatsiya qilinadi
├─ Token valid bo‘lsa → session tekshiriladi
├─ lastActivity = NOW() ga yangilanadi
└─ expiresAt = NOW() + SESSION_LIFETIME qayta hisoblanadi (uzaytiriladi)

```

---

## 4. API SPECIFICATIONS

### 4.1 Login Endpoint

#### **POST** `/api/v1/auth/login`

**Description:**  
Foydalanuvchini tizimga kiritish va JWT tokenlarni generatsiya qilish.

**Request Headers:**

```http
Content-Type: application/json
User-Agent: Mozilla/5.0 ...
X-Forwarded-For: client-ip (optional)
```

**Request Body:**

```typescript
interface LoginDto {
  username: string; // Required, 3-50 chars, alphanumeric + underscore
  password: string; // Required, 6-100 chars
}
```

**Example Request:**

```json
{
  "username": "admin",
  "password": "SecurePass123!"
}
```

**Success Response (200 OK):**

```typescript
interface AuthResponse {
  status: "success";
  data: {
    user: {
      id: string; // UUID
      username: string;
      email: string;
      role: UserRole; // ADMIN | OPERATOR | TECHNICAL | HR
      firstName: string;
      lastName: string;
      avatar: string | null;
    };
    tokens: {
      accessToken: string; // JWT token
      refreshToken: string; // JWT token
      expiresIn: number; // Seconds (3600)
    };
  };
  timestamp: string; // ISO 8601
}
```

**Example Success Response:**

```json
{
  "status": "success",
  "data": {
    "user": {
      "id": "550e8400-e29b-41d4-a716-446655440000",
      "username": "admin",
      "email": "admin@smartentry.uz",
      "role": "ADMIN",
      "firstName": "Adminjon",
      "lastName": "Adminov",
      "avatar": null
    },
    "tokens": {
      "accessToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
      "refreshToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
      "expiresIn": 3600
    }
  },
  "timestamp": "2025-11-05T10:30:00.000Z"
}
```

**Error Responses:**

**400 Bad Request** - Validation error

```json
{
  "status": "error",
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Ma'lumotlar noto'g'ri kiritilgan",
    "details": [
      {
        "field": "username",
        "message": "Username kamida 3 ta belgidan iborat bo'lishi kerak"
      }
    ]
  },
  "timestamp": "2025-11-05T10:30:00.000Z"
}
```

**401 Unauthorized** - Invalid credentials

```json
{
  "status": "error",
  "error": {
    "code": "INVALID_CREDENTIALS",
    "message": "Foydalanuvchi nomi yoki parol noto'g'ri",
    "details": null
  },
  "timestamp": "2025-11-05T10:30:00.000Z"
}
```

**403 Forbidden** - Account inactive/blocked

```json
{
  "status": "error",
  "error": {
    "code": "ACCOUNT_BLOCKED",
    "message": "Hisobingiz bloklangan. Administrator bilan bog'laning",
    "details": {
      "status": "BLOCKED",
      "reason": "Security violation"
    }
  },
  "timestamp": "2025-11-05T10:30:00.000Z"
}
```

**423 Locked** - Too many failed attempts

```json
{
  "status": "error",
  "error": {
    "code": "ACCOUNT_LOCKED",
    "message": "Hisobingiz vaqtincha bloklangan. Qayta urinib ko'ring",
    "details": {
      "lockedUntil": "2025-11-05T11:00:00.000Z",
      "remainingMinutes": 25
    }
  },
  "timestamp": "2025-11-05T10:35:00.000Z"
}
```

**429 Too Many Requests** - Rate limit exceeded

```json
{
  "status": "error",
  "error": {
    "code": "RATE_LIMIT_EXCEEDED",
    "message": "Juda ko'p so'rov yuborildi. Keyinroq qayta urinib ko'ring",
    "details": {
      "retryAfter": 60
    }
  },
  "timestamp": "2025-11-05T10:30:00.000Z"
}
```

---

### 4.2 Logout Endpoint

#### **POST** `/api/v1/auth/logout`

**Description:**  
Joriy sessiyani tugatish va tokenni bekor qilish.

**Request Headers:**

```http
Authorization: Bearer {accessToken}
```

**Request Body:** None (empty)

**Success Response (200 OK):**

```json
{
  "status": "success",
  "message": "Muvaffaqiyatli chiqildi",
  "timestamp": "2025-11-05T10:35:00.000Z"
}
```

---

### 4.3 Refresh Token Endpoint

#### **POST** `/api/v1/auth/refresh`

**Description:**  
Yangi access token olish (refresh token orqali).

**Request Body:**

```json
{
  "refreshToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
}
```

**Success Response (200 OK):**

```json
{
  "status": "success",
  "data": {
    "accessToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
    "expiresIn": 3600
  },
  "timestamp": "2025-11-05T10:40:00.000Z"
}
```

---

## 5. DATABASE SCHEMA

### 5.1 User Table

expiresAt DateTime // SLIDING SESSION EXPIRATION

```prisma
model User {
  id                String      @id @default(uuid())
  username          String      @unique
  passwordHash      String
  role              UserRole
  status            UserStatus  @default(PENDING)

  firstName         String
  lastName          String
  middleName        String?
  phone             String?
  avatar            String?

  // Security fields
  failedLoginCount  Int         @default(0)
  lockedUntil       DateTime?
  lastLogin         DateTime?
  lastLoginIp       String?

  createdAt         DateTime    @default(now())
  updatedAt         DateTime    @updatedAt
  createdBy         String?

  // Relations
  sessions          Session[]
  auditLogs         AuditLog[]

  @@index([email])
  @@index([username])
  @@index([role])
  @@index([status])
}

enum UserRole {
  ADMIN
  OPERATOR
  TECHNICAL
  ACCOUNTANT
  HR
}

enum UserStatus {
  ACTIVE      // Faol foydalanuvchi
  INACTIVE    // Vaqtincha faol emas
  BLOCKED     // Bloklangan
  PENDING     // Tasdiqlanmagan
}
```

### 5.2 Session Table

```prisma
model Session {
  id              String    @id @default(uuid())
  userId          String
  token           String    @unique
  refreshToken    String?   @unique

  ipAddress       String
  userAgent       String
  deviceInfo      String?

  expiresAt       DateTime
  lastActivity    DateTime  @default(now())
  isActive        Boolean   @default(true)

  createdAt       DateTime  @default(now())

  user            User      @relation(fields: [userId], references: [id], onDelete: Cascade)

  @@index([userId])
  @@index([token])
  @@index([expiresAt])
  @@index([isActive])
}
```

### 5.3 AuditLog Table

```prisma
model AuditLog {
  id              String    @id @default(uuid())      // Audit yozuv ID
  userId          String?                             // Qaysi foydalanuvchi harakat qilgan
  action          String                              // Harakat turi (masalan: USER_LOGIN)
  module          String                              // Modul nomi (AUTH, USER, TICKETING va boshqalar)

  entityType      String?                             // O'zgarish qaysi ob'ektga tegishli (User, Session, Ticket, ...)
  entityId        String?                             // O'zgarish qaysi elementga tegishli

  oldValue        Json?                               // O'zgarishdan oldingi qiymat
  newValue        Json?                               // O'zgarishdan keyingi qiymat

  ipAddress       String                              // Harakat qilingan IP
  userAgent       String?                             // Qurilma / brauzer ma'lumoti

  status          String                              // SUCCESS yoki FAILED
  errorMessage    String?                             // Agar xato bo'lsa nima uchun

  createdAt       DateTime   @default(now())          // Yozuv yaratilgan vaqt

  user            User?      @relation(fields: [userId], references: [id], onDelete: SetNull)

  @@index([userId])
  @@index([action])
  @@index([module])
  @@index([createdAt])
}

```

---

## 6. SECURITY REQUIREMENTS

1. Sessiya login paytida yaratiladi
2. Har bir API so‘rovda lastActivity va expiresAt yangilanadi (sliding expiration)
3. Agar foydalanuvchi uzoq vaqt hech nima qilmasa → sessiya tabiiy ravishda tugaydi
4. Logout paytida sessiya isActive = false qilinadi
5. Cron job: eskirgan sessiyalarni tozalaydi

SESSION_LIFETIME = 12 soat (konfiguratsiya: ENV)

### 6.1 Password Security

**Hashing Algorithm:**

```typescript
import * as bcrypt from "bcrypt";

const SALT_ROUNDS = 10;

// Hash password
async function hashPassword(password: string): Promise<string> {
  return await bcrypt.hash(password, SALT_ROUNDS);
}

// Verify password
async function verifyPassword(
  password: string,
  hash: string
): Promise<boolean> {
  return await bcrypt.compare(password, hash);
}
```

**Password Requirements:**

- Minimum length: 8 characters
- Maximum length: 100 characters
- Must contain: 1 uppercase, 1 lowercase, 1 digit, 1 special char
- Cannot be common passwords (check against blacklist)
- Cannot match username or email

### 6.2 JWT Token Security

**Access Token:**

```typescript
interface AccessTokenPayload {
  sub: string; // User ID
  username: string;
  email: string;
  role: UserRole;
  type: "access";
  iat: number; // Issued at
  exp: number; // Expires at
}

const accessToken = jwt.sign(payload, process.env.JWT_ACCESS_SECRET, {
  expiresIn: "1h",
  algorithm: "HS256",
});
```

**Refresh Token:**

```typescript
interface RefreshTokenPayload {
  sub: string; // User ID
  type: "refresh";
  jti: string; // Unique token ID
  iat: number;
  exp: number;
}

const refreshToken = jwt.sign(payload, process.env.JWT_REFRESH_SECRET, {
  expiresIn: "7d",
  algorithm: "HS256",
});
```

### 6.3 Brute Force Protection

```typescript
// Rate limiting configuration
const LOGIN_RATE_LIMIT = {
  windowMs: 15 * 60 * 1000, // 15 minutes
  max: 5, // 5 attempts
  message: "Juda ko'p so'rov. Keyinroq urinib ko'ring",
};

// Account lock configuration
const ACCOUNT_LOCK = {
  maxFailedAttempts: 5,
  lockDurationMinutes: 30,
};
```

### 6.4 Session Management

**Session Lifecycle:**

```
1. Created on successful login
2. Updated on each API request (lastActivity)
3. Expired after 1 hour of inactivity
4. Invalidated on logout
5. Auto-cleanup of expired sessions (cron job)
```

**Concurrent Sessions:**

- Max 3 active sessions per user
- New login pushes out oldest session
- User can view and revoke active sessions

---

## 7. ERROR HANDLING

Frontend Access Token-ni xotirada saqlaydi (memory)

Refresh token → HttpOnly cookie

Har API so‘rovda token bilan so‘rov yuboriladi

Sessiya avtomatik uzayadi

Agar access token muddati tugasa → frontend refresh token orqali yangisini oladi.

### 7.1 Error Codes

| Code                  | HTTP Status | Description              |
| --------------------- | ----------- | ------------------------ |
| `VALIDATION_ERROR`    | 400         | Invalid input data       |
| `INVALID_CREDENTIALS` | 401         | Wrong username/password  |
| `ACCOUNT_BLOCKED`     | 403         | Account is blocked       |
| `ACCOUNT_INACTIVE`    | 403         | Account is inactive      |
| `ACCOUNT_LOCKED`      | 423         | Too many failed attempts |
| `RATE_LIMIT_EXCEEDED` | 429         | Too many requests        |
| `INTERNAL_ERROR`      | 500         | Server error             |

### 7.2 Error Response Format

```typescript
interface ErrorResponse {
  status: "error";
  error: {
    code: string;
    message: string;
    details: any;
  };
  timestamp: string;
}
```

---

## 8. IMPLEMENTATION DETAILS

### 8.1 NestJS Auth Service

```typescript
// auth.service.ts
import { Injectable, UnauthorizedException } from "@nestjs/common";
import { JwtService } from "@nestjs/jwt";
import { PrismaService } from "../prisma/prisma.service";
import * as bcrypt from "bcrypt";

@Injectable()
export class AuthService {
  constructor(private prisma: PrismaService, private jwtService: JwtService) {}

  async login(loginDto: LoginDto, req: Request) {
    // Step 1: Find user
    const user = await this.prisma.user.findFirst({
      where: {
        OR: [
          { username: loginDto.username.toLowerCase() },
          { email: loginDto.username.toLowerCase() },
        ],
      },
    });

    if (!user) {
      throw new UnauthorizedException("Invalid credentials");
    }

    // Step 2: Check account status
    if (user.status !== "ACTIVE") {
      throw new ForbiddenException("Account is not active");
    }

    // Step 3: Check account lock
    if (user.lockedUntil && new Date() < user.lockedUntil) {
      const remainingMinutes = Math.ceil(
        (user.lockedUntil.getTime() - Date.now()) / 60000
      );
      throw new AccountLockedException(
        `Account locked. Try again in ${remainingMinutes} minutes`
      );
    }

    // Step 4: Verify password
    const isPasswordValid = await bcrypt.compare(
      loginDto.password,
      user.passwordHash
    );

    if (!isPasswordValid) {
      // Increment failed login count
      await this.handleFailedLogin(user);
      throw new UnauthorizedException("Invalid credentials");
    }

    // Step 5: Reset failed attempts and update last login
    await this.prisma.user.update({
      where: { id: user.id },
      data: {
        failedLoginCount: 0,
        lockedUntil: null,
        lastLogin: new Date(),
        lastLoginIp: req.ip,
      },
    });

    // Step 6: Generate tokens
    const tokens = await this.generateTokens(user);

    // Step 7: Create session
    await this.createSession(user.id, tokens, req);

    // Step 8: Log audit
    await this.logAudit(user.id, "USER_LOGIN", "SUCCESS", req);

    // Step 9: Return response
    return {
      user: this.sanitizeUser(user),
      tokens,
    };
  }

  private async handleFailedLogin(user: User) {
    const failedCount = user.failedLoginCount + 1;

    if (failedCount >= 5) {
      // Lock account for 30 minutes
      await this.prisma.user.update({
        where: { id: user.id },
        data: {
          failedLoginCount: failedCount,
          lockedUntil: new Date(Date.now() + 30 * 60 * 1000),
        },
      });
    } else {
      await this.prisma.user.update({
        where: { id: user.id },
        data: { failedLoginCount: failedCount },
      });
    }
  }

  private async generateTokens(user: User) {
    const accessPayload = {
      sub: user.id,
      username: user.username,
      email: user.email,
      role: user.role,
      type: "access",
    };

    const refreshPayload = {
      sub: user.id,
      type: "refresh",
      jti: this.generateUUID(),
    };

    return {
      accessToken: this.jwtService.sign(accessPayload, {
        secret: process.env.JWT_ACCESS_SECRET,
        expiresIn: "1h",
      }),
      refreshToken: this.jwtService.sign(refreshPayload, {
        secret: process.env.JWT_REFRESH_SECRET,
        expiresIn: "7d",
      }),
      expiresIn: 3600,
    };
  }

  private async createSession(userId: string, tokens: any, req: Request) {
    return await this.prisma.session.create({
      data: {
        userId,
        token: tokens.accessToken,
        refreshToken: tokens.refreshToken,
        ipAddress: req.ip,
        userAgent: req.headers["user-agent"],
        expiresAt: new Date(Date.now() + 3600 * 1000),
        lastActivity: new Date(),
        isActive: true,
      },
    });
  }

  private sanitizeUser(user: User) {
    const { passwordHash, ...sanitized } = user;
    return sanitized;
  }
}
```

### 8.2 NestJS Controller

```typescript
// auth.controller.ts
import { Controller, Post, Body, Req, UseGuards } from "@nestjs/common";
import { ApiTags, ApiOperation, ApiResponse } from "@nestjs/swagger";
import { AuthService } from "./auth.service";
import { LoginDto } from "./dto/login.dto";
import { JwtAuthGuard } from "./guards/jwt-auth.guard";

@ApiTags("Authentication")
@Controller("api/v1/auth")
export class AuthController {
  constructor(private authService: AuthService) {}

  @Post("login")
  @ApiOperation({ summary: "User login" })
  @ApiResponse({ status: 200, description: "Login successful" })
  @ApiResponse({ status: 401, description: "Invalid credentials" })
  async login(@Body() loginDto: LoginDto, @Req() req) {
    const result = await this.authService.login(loginDto, req);

    return {
      status: "success",
      data: result,
      timestamp: new Date().toISOString(),
    };
  }

  @Post("logout")
  @UseGuards(JwtAuthGuard)
  @ApiOperation({ summary: "User logout" })
  async logout(@Req() req) {
    await this.authService.logout(req.user.id, req.token);

    return {
      status: "success",
      message: "Muvaffaqiyatli chiqildi",
      timestamp: new Date().toISOString(),
    };
  }
}
```

### 8.3 DTO Validation

```typescript
// dto/login.dto.ts
import { IsString, IsNotEmpty, MinLength, MaxLength } from "class-validator";
import { ApiProperty } from "@nestjs/swagger";

export class LoginDto {
  @ApiProperty({ example: "admin" })
  @IsString()
  @IsNotEmpty({ message: "Username bo'sh bo'lishi mumkin emas" })
  @MinLength(3, {
    message: "Username kamida 3 ta belgidan iborat bo'lishi kerak",
  })
  @MaxLength(50, { message: "Username 50 ta belgidan oshmasligi kerak" })
  username: string;

  @ApiProperty({ example: "password123" })
  @IsString()
  @IsNotEmpty({ message: "Parol bo'sh bo'lishi mumkin emas" })
  @MinLength(6, { message: "Parol kamida 6 ta belgidan iborat bo'lishi kerak" })
  @MaxLength(100)
  password: string;
}
```

---

## 9. TESTING STRATEGY

### 9.1 Unit Tests

```typescript
// auth.service.spec.ts
describe("AuthService", () => {
  let service: AuthService;
  let prisma: PrismaService;

  beforeEach(async () => {
    const module = await Test.createTestingModule({
      providers: [AuthService, PrismaService, JwtService],
    }).compile();

    service = module.get<AuthService>(AuthService);
    prisma = module.get<PrismaService>(PrismaService);
  });

  describe("login", () => {
    it("should return tokens on valid credentials", async () => {
      // Test implementation
    });

    it("should throw UnauthorizedException on invalid credentials", async () => {
      // Test implementation
    });

    it("should lock account after 5 failed attempts", async () => {
      // Test implementation
    });
  });
});
```

---

## 10. DEPLOYMENT CHECKLIST

- [ ] Environment variables configured
- [ ] Database migrations applied
- [ ] JWT secrets generated and secured
- [ ] Rate limiting configured
- [ ] CORS settings configured
- [ ] Audit logging enabled
- [ ] Session cleanup cron job configured
- [ ] Monitoring and alerts set up

---

## APPENDIX

### A. Environment Variables

```env
# JWT Configuration
JWT_ACCESS_SECRET=your-super-secret-access-key-min-32-chars
JWT_REFRESH_SECRET=your-super-secret-refresh-key-min-32-chars

# Database
DATABASE_URL=postgresql://user:password@localhost:5432/smartentry

# Redis (optional)
REDIS_URL=redis://localhost:6379

# Security
BCRYPT_ROUNDS=10
MAX_FAILED_LOGIN_ATTEMPTS=5
ACCOUNT_LOCK_DURATION_MINUTES=30
```

### B. SQL Indexes

```sql
-- Performance optimization indexes
CREATE INDEX idx_user_username ON "User"(username);
CREATE INDEX idx_user_email ON "User"(email);
CREATE INDEX idx_session_token ON "Session"(token);
CREATE INDEX idx_session_userId ON "Session"("userId");
CREATE INDEX idx_auditlog_userId_createdAt ON "AuditLog"("userId", "createdAt");
```

---

**End of RFC-001**
