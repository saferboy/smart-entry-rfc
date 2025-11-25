# SMARTENTRY PRO - RFC-006: REPORT GENERATION SYSTEM

**RFC Number:** RFC-006  
**Title:** Comprehensive Report Generation and Analytics System  
**Version:** 1.0  
**Date:** 2025-01-13  
**Status:** Draft  
**Authors:** Mbos-Union Development Team  
**Depends On:** RFC-001 (Authentication), RFC-002 (Tickets), RFC-003 (Entry), RFC-004 (Shifts)

---

## TABLE OF CONTENTS

1. [OVERVIEW](#1-overview)
2. [TECHNICAL STACK](#2-technical-stack)
3. [REPORT GENERATION FLOW](#3-report-generation-flow)
4. [API SPECIFICATIONS](#4-api-specifications)
5. [DATABASE SCHEMA](#5-database-schema)
6. [BUSINESS LOGIC](#6-business-logic)
7. [FILE GENERATION](#7-file-generation)
8. [EMAIL INTEGRATION](#8-email-integration)
9. [SECURITY REQUIREMENTS](#9-security-requirements)
10. [ERROR HANDLING](#10-error-handling)
11. [IMPLEMENTATION DETAILS](#11-implementation-details)
12. [TESTING STRATEGY](#12-testing-strategy)
13. [DEPLOYMENT](#13-deployment)

---

## 1. OVERVIEW

### 1.1 Purpose

SmartEntry Pro tizimida turli xil hisobotlarni generatsiya qilish, Excel/PDF formatda eksport qilish, email yuborish va arxivlash tizimini batafsil tavsiflash.

### 1.2 Scope

- **Avtomatik hisobotlar**: Kunlik, haftalik, oylik, yillik
- **Custom hisobotlar**: Foydalanuvchi parametrlari bilan
- **Bilet sotuvlari hisobotlari**: Kategoriya, operator, to'lov usuli bo'yicha
- **Kirish statistikasi**: Soatlik, turniket, kirish usuli bo'yicha
- **Moliyaviy hisobotlar**: Smena, kassa, qaytarishlar
- **Xodimlar davomati**: Kelish, ketish, kechikishlar
- **Multi-format export**: Excel, PDF, CSV
- **Report scheduling**: Cron-based avtomatik rejalashtirish
- **Template management**: Qayta foydalaniladigan shablonlar

### 1.3 Goals

- ✅ 45 soniyadan kam vaqtda kunlik hisobot generatsiya
- ✅ Async background processing (Bull Queue)
- ✅ Multi-format support (Excel, PDF, CSV)
- ✅ Trend analysis va KPI hisoblash
- ✅ Role-based access control
- ✅ 30 kunlik hisobot tarixi
- ✅ 5 yillik arxiv saqlash
- ✅ Real-time progress tracking

---

## 2. TECHNICAL STACK

```yaml
Backend: NestJS 10.x + TypeScript 5.x
Database: PostgreSQL 16.x
ORM: Prisma 5.x
Queue: Bull 4.x (Redis-based)
PDF: Puppeteer 21.x
Excel: ExcelJS 4.x
CSV: csv-stringify 6.x
Email: Nodemailer 6.x
Cache: Redis 7.x
Scheduler: node-cron 3.x
Storage: AWS S3 / Local FS
Charts: Chart.js 4.x
Monitoring: Prometheus + Grafana
```

---

## 3. REPORT GENERATION FLOW

### 3.1 Kunlik Avtomatik Hisobot Flow

```mermaid
sequenceDiagram
    participant Cron as Cron Job
    participant Queue as Bull Queue
    participant Worker as Report Worker
    participant DB as PostgreSQL
    participant Analytics as Analytics Service
    participant Excel as Excel Generator
    participant PDF as PDF Generator
    participant Storage as AWS S3
    participant Email as Email Service
    participant Users as Recipients

    Cron->>Queue: 22:00 - Daily Report Trigger
    Queue->>Worker: Pick job from queue
    Worker->>DB: Update status: PROCESSING
    
    Worker->>Analytics: Collect sales data
    Analytics->>DB: Query tickets, entries, shifts
    DB-->>Analytics: Raw data
    Analytics->>Analytics: Calculate KPIs
    Analytics-->>Worker: Aggregated data
    
    par Parallel Generation
        Worker->>Excel: Generate Excel report
        Excel-->>Worker: Excel file
    and
        Worker->>PDF: Generate PDF report
        PDF-->>Worker: PDF file
    end
    
    Worker->>Storage: Upload files to S3
    Storage-->>Worker: Signed URLs
    
    Worker->>DB: Update status: COMPLETED
    
    Worker->>Email: Send to recipients
    Email->>Users: Email with attachments
    
    Worker->>Users: WebSocket notification
```
```mermaid
sequenceDiagram
    participant Cron as Cron Job (Rejalashtirilgan vazifa)
    participant Queue as Bull Queue (Navbat)
    participant Worker as Report Worker (Hisobot Ishlovchi)
    participant DB as PostgreSQL (Ma'lumotlar bazasi)
    participant Analytics as Analytics Service (Analitika xizmati)
    participant Excel as Excel Generator (Excel yaratgich)
    participant PDF as PDF Generator (PDF yaratgich)
    participant Storage as AWS S3 (Bulut xotira)
    participant Email as Email Service (Email xizmati)
    participant Users as Recipients (Oluvchilar)

    Cron->>Queue: 22:00 — Kunlik Hisobotni Ishga Tushirish Triggeri
    Queue->>Worker: Navbatdan vazifani olish
    Worker->>DB: Statusni yangilash: PROCESSING (QAYTA ISHLANMOQDA)
    
    Worker->>Analytics: Sotuv ma'lumotlarini yig‘ish
    Analytics->>DB: Chiptalar, kirishlar, smenalar bo‘yicha so‘rov
    DB-->>Analytics: Xom ma'lumotlar
    Analytics->>Analytics: KPI'larni hisoblash
    Analytics-->>Worker: Aggregatsiyalangan ma'lumot
    
    par Bir vaqtda fayl yaratish
        Worker->>Excel: Excel hisobot yaratish
        Excel-->>Worker: Excel fayl
    and
        Worker->>PDF: PDF hisobot yaratish
        PDF-->>Worker: PDF fayl
    end
    
    Worker->>Storage: Fayllarni S3 ga yuklash
    Storage-->>Worker: Signed URL larni qaytarish
    
    Worker->>DB: Statusni yangilash: COMPLETED (YAKUNLANDI)
    
    Worker->>Email: Email orqali yuborish
    Email->>Users: Biriktirilgan fayllar bilan email yuborildi
    
    Worker->>Users: WebSocket orqali bildirishnoma
```

### 3.2 Custom Hisobot Flow

```mermaid
flowchart TD
    START([Foydalanuvchi custom hisobot yaratish]) --> SELECT[Hisobot turini tanlash]
    SELECT --> FILTERS[Filtrlarni sozlash]
    
    FILTERS --> DATE[Sana oralig'i]
    FILTERS --> TICKET[Bilet turlari]
    FILTERS --> PAYMENT[To'lov usullari]
    FILTERS --> OPERATOR[Operatorlar]
    
    DATE --> VALIDATE{Validatsiya}
    TICKET --> VALIDATE
    PAYMENT --> VALIDATE
    OPERATOR --> VALIDATE
    
    VALIDATE -->|Invalid| ERROR[Xatolik ko'rsatish]
    ERROR --> FILTERS
    
    VALIDATE -->|Valid| PREVIEW[Preview va tasdiqlash]
    PREVIEW --> ESTIMATE[Taxminiy vaqt va hajm]
    
    ESTIMATE --> CONFIRM{Tasdiqlash}
    CONFIRM -->|Bekor| START
    CONFIRM -->|Ha| API[POST /api/v1/reports/generate]
    
    API --> QUEUE[Bull Queue ga qo'shish]
    QUEUE --> WORKER[Background Worker]
    
    WORKER --> COLLECT[Ma'lumotlar yig'ish]
    COLLECT --> ANALYZE[Tahlil qilish]
    ANALYZE --> GENERATE[Fayllar generatsiya]
    
    GENERATE --> EXCEL[Excel]
    GENERATE --> PDF[PDF]
    
    EXCEL --> UPLOAD[S3 ga yuklash]
    PDF --> UPLOAD
    
    UPLOAD --> DB[(Database yangilash)]
    DB --> NOTIFY[Foydalanuvchiga xabar]
    
    NOTIFY --> WS[WebSocket push]
    NOTIFY --> EMAIL[Email - optional]
    
    WS --> DOWNLOAD[Yuklab olish havolasi]
    EMAIL --> DOWNLOAD
    
    DOWNLOAD --> END([Tugadi])
```

### 3.3 Step-by-Step Kunlik Hisobot

```
[22:00 - CRON TRIGGER]
    ↓
[1. JOB YARATISH] (100ms)
├─ Job ID: report-daily-20250113
├─ Priority: HIGH
├─ Status: QUEUED
└─ Queue: daily-reports

    ↓
[2. WORKER QABUL] (50ms)
├─ Worker picks job
├─ Status → PROCESSING
└─ Start time recorded

    ↓
[3. MA'LUMOTLAR YIG'ISH] (2-3s)
├─ [Sotuvlar]
│  ├─ SELECT * FROM TicketSale WHERE date = TODAY
│  ├─ Aggregate: COUNT, SUM, AVG, GROUP BY
│  └─ ~500-1000ms
│
├─ [Kirishlar]
│  ├─ SELECT * FROM TurnstileLog WHERE date = TODAY  
│  ├─ Aggregate: COUNT, GROUP BY hour, status
│  └─ ~300-500ms
│
├─ [Moliyaviy]
│  ├─ SELECT * FROM Shift WHERE date = TODAY
│  ├─ Aggregate: SUM by payment method
│  └─ ~200-400ms
│
├─ [Davomat]
│  ├─ SELECT * FROM Attendance WHERE date = TODAY
│  ├─ Aggregate: PRESENT, ABSENT, LATE
│  └─ ~200-300ms
│
└─ [Tizim]
   ├─ SELECT * FROM Alert WHERE date = TODAY
   ├─ Aggregate: COUNT by severity
   └─ ~150-250ms

    ↓
[4. KPI HISOBLASH] (500ms)
├─ Total Revenue = SUM(sales.amount)
├─ Total Tickets = COUNT(sales)
├─ Avg Ticket Price = Revenue / Tickets
├─ Total Entries = COUNT(entries)
├─ Conversion Rate = Entries / Tickets * 100
├─ Trend Analysis = Compare with yesterday
└─ Anomaly Detection = Check thresholds

    ↓
[5. EXCEL GENERATSIYA] (3-5s)
├─ Create Workbook
├─ Sheet 1: Umumiy ma'lumot
├─ Sheet 2: Sotuvlar (bilet turi bo'yicha)
├─ Sheet 3: To'lov usullari
├─ Sheet 4: Soatlik taqsimot
├─ Sheet 5: Operatorlar
├─ Sheet 6: Kirishlar
├─ Sheet 7: Moliyaviy
├─ Sheet 8: Davomat
├─ Sheet 9: Tahlil va grafiklar
└─ Save: kunlik_hisobot_20250113.xlsx

    ↓
[6. PDF GENERATSIYA] (5-8s) [Parallel]
├─ Create PDF Document (A4)
├─ Header: Logo + Title + Date
├─ Section 1: Executive Summary
├─ Section 2: Sotuvlar tahlili + Chart
├─ Section 3: Kirishlar statistikasi + Chart
├─ Section 4: Moliyaviy xulosa
├─ Section 5: Davomat
├─ Section 6: Tahlil va tavsiyalar
├─ Footer: Page numbers + timestamp
└─ Save: kunlik_hisobot_20250113.pdf

    ↓
[7. S3 GA YUKLASH] (3-5s)
├─ Upload Excel (2.5MB)
├─ Upload PDF (1.8MB)
├─ Generate signed URLs (7 days expiry)
└─ Update database with URLs

    ↓
[9. NOTIFICATION] (1-2s)
├─ WebSocket push to online users
├─ Dashboard badge update
└─ SMS to key personnel (optional)

    ↓
[10. AUDIT LOG] (50ms)
├─ Action: REPORT_GENERATED
├─ Module: REPORTS
├─ Metadata: type, date, duration, size
└─ INSERT INTO AuditLog

    ↓
[11. JOB COMPLETION] (50ms)
├─ Status → COMPLETED
├─ End time: 22:00:45
├─ Duration: 45 seconds
└─ Log success

    ↓
[END] → Keyingi kun 22:00 ni kutish

═══════════════════════════════════════════════
TOTAL TIME: ~45 seconds
- Data collection:    2.5s  (5.6%)
- KPI calculation:    0.5s  (1.1%)
- Excel generation:   4.0s  (8.9%)
- PDF generation:     6.5s  (14.4%)
- S3 upload:          4.0s  (8.9%)
- Email sending:      12s   (26.7%)
- Notifications:      1.5s  (3.3%)
- Audit & cleanup:    0.5s  (1.1%)
═══════════════════════════════════════════════
```

---

## 4. API SPECIFICATIONS

### 4.1 Generate Report

#### **POST** `/api/v1/reports/generate`

**Description:** Custom hisobot yaratish so'rovi

**Headers:**
```http
Authorization: Bearer {accessToken}
Content-Type: application/json
```

**Request Body:**
```typescript
interface GenerateReportDto {
  type: ReportType;
  dateRange: {
    start: string;  // ISO 8601
    end: string;
  };
  filters?: {
    categories?: string[];
    paymentMethods?: ('CASH' | 'CARD' | 'ONLINE')[];
    operators?: string[];
    departments?: string[];
  };
  groupBy?: 'day' | 'week' | 'category' | 'payment' | 'operator';
  format: ('excel' | 'pdf' | 'csv')[];
  options?: {
    includeCharts?: boolean;
    includeComparison?: boolean;
    includeRawData?: boolean;
  };
}
```

**Example Request:**
```json
{
  "type": "SALES_CUSTOM",
  "dateRange": {
    "start": "2025-01-01T00:00:00Z",
    "end": "2025-01-13T23:59:59Z"
  },
  "filters": {
    "categories": ["cat-001", "cat-002"],
    "paymentMethods": ["CASH", "CARD"]
  },
  "groupBy": "category",
  "format": ["excel", "pdf"],
  "options": {
    "includeCharts": true,
    "includeComparison": true
  }
}
```

**Success Response (202 Accepted):**
```json
{
  "status": "success",
  "data": {
    "jobId": "report-job-20250113-143025",
    "reportId": "report-custom-20250113-143025",
    "estimatedTime": 180,
    "statusUrl": "/api/v1/reports/status/report-job-20250113-143025"
  },
  "message": "Hisobot yaratilmoqda",
  "timestamp": "2025-01-13T14:30:25Z"
}
```

---

### 4.2 Get Report Status

#### **GET** `/api/v1/reports/status/{jobId}`

**Success Response - Processing:**
```json
{
  "status": "success",
  "data": {
    "jobId": "report-job-20250113-143025",
    "status": "PROCESSING",
    "progress": 65,
    "currentStep": "Generating Excel",
    "message": "Excel yaratilmoqda...",
    "estimatedRemaining": 90
  }
}
```

**Success Response - Completed:**
```json
{
  "status": "success",
  "data": {
    "jobId": "report-job-20250113-143025",
    "status": "COMPLETED",
    "progress": 100,
    "report": {
      "id": "report-custom-20250113-143025",
      "files": {
        "excel": {
          "url": "https://storage.../report.xlsx?sign=xyz",
          "size": 2456789,
          "expiresAt": "2025-01-20T14:30:00Z"
        },
        "pdf": {
          "url": "https://storage.../report.pdf?sign=xyz",
          "size": 1823456,
          "expiresAt": "2025-01-20T14:30:00Z"
        }
      },
      "summary": {
        "recordCount": 1245,
        "totalAmount": 45600000
      }
    },
    "completedAt": "2025-01-13T14:32:30Z"
  }
}
```

---

### 4.3 Download Report

#### **GET** `/api/v1/reports/{reportId}/download/{format}`

**Example:**
```http
GET /api/v1/reports/report-custom-20250113/download/excel
Authorization: Bearer {token}
```

**Response:**
```http
Content-Type: application/vnd.openxmlformats-officedocument.spreadsheetml.sheet
Content-Disposition: attachment; filename="sotuvlar_hisoboti_20250113.xlsx"
Content-Length: 2456789

[Binary file data]
```

---

### 4.4 Send Report Email

#### **POST** `/api/v1/reports/{reportId}/send-email`

**Request:**
```json
{
  "recipients": ["direktor@smartentry.uz", "buxgalter@smartentry.uz"],
  "subject": "Yanvar oyi hisoboti",
  "message": "Ilova hisobot fayllari",
  "attachments": ["excel", "pdf"]
}
```

**Response:**
```json
{
  "status": "success",
  "data": {
    "emailsSent": 2,
    "recipients": [
      {"email": "direktor@smartentry.uz", "status": "SENT"},
      {"email": "buxgalter@smartentry.uz", "status": "SENT"}
    ]
  }
}
```

---

### 4.5 Schedule Report

#### **POST** `/api/v1/reports/schedules`

**Request:**
```json
{
  "name": "Kunlik sotuvlar hisoboti",
  "type": "SALES_DAILY",
  "schedule": "0 22 * * *",
  "recipients": ["direktor@smartentry.uz"],
  "formats": ["excel", "pdf"],
  "isActive": true
}
```

**Response:**
```json
{
  "status": "success",
  "data": {
    "id": "schedule-001",
    "name": "Kunlik sotuvlar hisoboti",
    "nextRun": "2025-01-14T22:00:00Z",
    "isActive": true
  }
}
```

---

## 5. DATABASE SCHEMA

```prisma
model Report {
  id                String        @id @default(uuid())
  
  // Hisobot ma'lumotlari
  type              ReportType
  name              String        @db.VarChar(255)
  description       String?
  
  // Parametrlar
  dateRange         Json?         // {start, end}
  parameters        Json          // Filters
  
  // Ma'lumotlar
  data              Json          // Report results
  summary           Json?         // Key metrics
  
  // Yaratuvchi
  generatedBy       String
  generatedAt       DateTime      @default(now())
  
  // Fayllar
  excelFileUrl      String?
  excelFileSize     Int?
  excelFilename     String?
  
  pdfFileUrl        String?
  pdfFileSize       Int?
  pdfFilename       String?
  
  csvFileUrl        String?
  csvFileSize       Int?
  csvFilename       String?
  
  // Holat
  status            ReportStatus  @default(PENDING)
  jobId             String?
  progress          Int           @default(0)
  currentStep       String?
  errorMessage      String?
  
  // Vaqt
  startedAt         DateTime?
  completedAt       DateTime?
  generationTime    Int?          // seconds
  
  // Expiration
  expiresAt         DateTime?     // 30 days default
  
  // Email
  emailSent         Boolean       @default(false)
  emailRecipients   Json?
  sentAt            DateTime?
  
  // Download stats
  downloadCount     Int           @default(0)
  lastDownloadAt    DateTime?
  
  // Metadata
  metadata          Json?
  tags              String[]
  
  // Schedule
  scheduleId        String?
  
  // Timestamps
  createdAt         DateTime      @default(now())
  updatedAt         DateTime      @updatedAt
  
  // Relations
  generator         User          @relation(fields: [generatedBy], references: [id])
  schedule          ReportSchedule? @relation(fields: [scheduleId], references: [id])
  
  @@index([type])
  @@index([status])
  @@index([generatedBy])
  @@index([generatedAt])
  @@index([expiresAt])
  @@map("reports")
}

enum ReportType {
  SALES_DAILY
  SALES_WEEKLY
  SALES_MONTHLY
  SALES_CUSTOM
  ENTRY_DAILY
  ENTRY_CUSTOM
  FINANCIAL_DAILY
  FINANCIAL_MONTHLY
  ATTENDANCE_DAILY
  ATTENDANCE_MONTHLY
  Z_REPORT
  COMPREHENSIVE
  CUSTOM
}

enum ReportStatus {
  PENDING       // Navbatda
  PROCESSING    // Yaratilmoqda
  COMPLETED     // Tayyor
  FAILED        // Xatolik
  EXPIRED       // Muddati tugagan
}

model ReportSchedule {
  id                String        @id @default(uuid())
  
  name              String        @db.VarChar(255)
  type              ReportType
  schedule          String        // Cron expression
  
  // Recipients
  recipients        String[]      // Email list
  formats           String[]      // ['excel', 'pdf']
  
  // Parameters
  parameters        Json?
  
  // Status
  isActive          Boolean       @default(true)
  lastRunAt         DateTime?
  nextRunAt         DateTime?
  lastRunStatus     String?
  
  // Metadata
  createdBy         String
  createdAt         DateTime      @default(now())
  updatedAt         DateTime      @updatedAt
  
  // Relations
  creator           User          @relation(fields: [createdBy], references: [id])
  reports           Report[]
  
  @@index([nextRunAt])
  @@index([isActive])
  @@map("report_schedules")
}
```

---

## 6. BUSINESS LOGIC

### 6.1 KPI Calculator Service

```typescript
// kpi-calculator.service.ts
@Injectable()
export class KpiCalculatorService {
  async calculateDailyKPIs(date: Date) {
    const [sales, entries, shifts] = await Promise.all([
      this.getSalesData(date),
      this.getEntriesData(date),
      this.getShiftsData(date),
    ]);

    // Total Revenue
    const totalRevenue = sales.reduce((sum, s) => sum + s.amount, 0);
    
    // Total Tickets
    const totalTickets = sales.reduce((sum, s) => sum + s.quantity, 0);
    
    // Average Ticket Price
    const avgTicketPrice = totalRevenue / totalTickets;
    
    // Total Entries
    const totalEntries = entries.length;
    
    // Conversion Rate
    const conversionRate = (totalEntries / totalTickets) * 100;
    
    // Compare with yesterday
    const yesterday = new Date(date);
    yesterday.setDate(yesterday.getDate() - 1);
    const yesterdayData = await this.getDailyData(yesterday);
    
    const revenueChange = ((totalRevenue - yesterdayData.revenue) / yesterdayData.revenue) * 100;
    const ticketsChange = ((totalTickets - yesterdayData.tickets) / yesterdayData.tickets) * 100;

    return {
      totalRevenue,
      totalTickets,
      avgTicketPrice,
      totalEntries,
      conversionRate,
      trends: {
        revenueChange,
        ticketsChange,
        direction: revenueChange > 0 ? 'UP' : 'DOWN',
      },
    };
  }
}
```

---

## 7. FILE GENERATION

### 7.1 Excel Generator

```typescript
// excel-generator.service.ts
@Injectable()
export class ExcelGeneratorService {
  async generateDailyReport(data: any, outputPath: string) {
    const workbook = new ExcelJS.Workbook();
    workbook.creator = 'SmartEntry Pro';
    workbook.created = new Date();

    // Sheet 1: Summary
    const summarySheet = workbook.addWorksheet('Umumiy');
    
    // Title
    summarySheet.mergeCells('A1:F1');
    summarySheet.getCell('A1').value = 'KUNLIK SAVDO HISOBOTI';
    summarySheet.getCell('A1').font = { size: 18, bold: true };
    summarySheet.getCell('A1').alignment = { horizontal: 'center' };
    
    // KPI Cards
    let row = 3;
    const kpis = [
      ['Jami Sotuvlar', data.totalRevenue, 'UZS'],
      ['Sotilgan Biletlar', data.totalTickets, 'dona'],
      ['O\'rtacha Narx', data.avgTicketPrice, 'UZS'],
      ['Kirishlar', data.totalEntries, 'kishi'],
    ];
    
    kpis.forEach(([label, value, unit]) => {
      summarySheet.getCell(`A${row}`).value = label;
      summarySheet.getCell(`B${row}`).value = value;
      summarySheet.getCell(`C${row}`).value = unit;
      row++;
    });

    // Sheet 2: Sales by Category
    const salesSheet = workbook.addWorksheet('Bilet Turlari');
    salesSheet.columns = [
      { header: 'Bilet Turi', key: 'category', width: 20 },
      { header: 'Soni', key: 'quantity', width: 12 },
      { header: 'Summa', key: 'amount', width: 15 },
      { header: 'Ulush', key: 'percentage', width: 10 },
    ];
    
    data.salesByCategory.forEach(item => {
      salesSheet.addRow(item);
    });
    
    // Format currency
    salesSheet.getColumn('amount').numFmt = '#,##0 "UZS"';
    salesSheet.getColumn('percentage').numFmt = '0.0"%"';

    // Save
    await workbook.xlsx.writeFile(outputPath);
    
    return {
      path: outputPath,
      size: (await fs.stat(outputPath)).size,
    };
  }
}
```

### 7.2 PDF Generator

```typescript
// pdf-generator.service.ts
@Injectable()
export class PdfGeneratorService {
  async generateDailyReport(data: any, outputPath: string) {
    const browser = await puppeteer.launch({
      headless: true,
      args: ['--no-sandbox'],
    });

    const page = await browser.newPage();
    
    const html = `
<!DOCTYPE html>
<html>
<head>
  <style>
    body { font-family: Arial; margin: 40px; }
    .header { text-align: center; margin-bottom: 30px; }
    .kpi-grid { display: grid; grid-template-columns: repeat(4, 1fr); gap: 20px; }
    .kpi-card { background: #f5f5f5; padding: 20px; border-radius: 8px; text-align: center; }
    .kpi-value { font-size: 32px; font-weight: bold; color: #333; }
    table { width: 100%; border-collapse: collapse; margin-top: 30px; }
    th { background: #007bff; color: white; padding: 12px; }
    td { padding: 10px; border-bottom: 1px solid #ddd; }
  </style>
</head>
<body>
  <div class="header">
    <h1>KUNLIK SAVDO HISOBOTI</h1>
    <p>${data.date}</p>
  </div>
  
  <div class="kpi-grid">
    <div class="kpi-card">
      <div class="kpi-value">${data.totalRevenue.toLocaleString()}</div>
      <div>Jami Sotuvlar (UZS)</div>
    </div>
    <div class="kpi-card">
      <div class="kpi-value">${data.totalTickets}</div>
      <div>Sotilgan Biletlar</div>
    </div>
    <div class="kpi-card">
      <div class="kpi-value">${data.avgTicketPrice.toLocaleString()}</div>
      <div>O'rtacha Narx (UZS)</div>
    </div>
    <div class="kpi-card">
      <div class="kpi-value">${data.totalEntries}</div>
      <div>Kirishlar</div>
    </div>
  </div>
  
  <table>
    <thead>
      <tr>
        <th>Bilet Turi</th>
        <th>Soni</th>
        <th>Summa</th>
        <th>Ulush</th>
      </tr>
    </thead>
    <tbody>
      ${data.salesByCategory.map(item => `
        <tr>
          <td>${item.category}</td>
          <td>${item.quantity}</td>
          <td>${item.amount.toLocaleString()} UZS</td>
          <td>${item.percentage}%</td>
        </tr>
      `).join('')}
    </tbody>
  </table>
</body>
</html>
    `;

    await page.setContent(html);
    
    await page.pdf({
      path: outputPath,
      format: 'A4',
      printBackground: true,
    });

    await browser.close();
    
    return {
      path: outputPath,
      size: (await fs.stat(outputPath)).size,
    };
  }
}
```

---

<!-- ## 8. EMAIL INTEGRATION
```typescript
// email.service.ts
@Injectable()
export class EmailService {
  async sendDailyReport(recipients: string[], reportData: any) {
    const transporter = nodemailer.createTransport({
      host: process.env.SMTP_HOST,
      port: 465,
      secure: true,
      auth: {
        user: process.env.SMTP_USER,
        pass: process.env.SMTP_PASS,
      },
    });

    const html = `
<!DOCTYPE html>
<html>
<body style="font-family: Arial;">
  <h2>📊 Kunlik Hisobot - ${reportData.date}</h2>
  
  <h3>Asosiy Ko'rsatkichlar:</h3>
  <ul>
    <li>Jami Sotuvlar: ${reportData.totalRevenue.toLocaleString()} UZS</li>
    <li>Sotilgan Biletlar: ${reportData.totalTickets} dona</li>
    <li>Kirishlar: ${reportData.totalEntries} kishi</li>
  </ul>
  
  <p>Batafsil ma'lumot ilova qilingan faylda.</p>
  
  <p style="margin-top: 30px; color: #666; font-size: 12px;">
    Bu avtomatik xabar. Iltimos, javob bermang.
  </p>
</body>
</html>
    `;

    await transporter.sendMail({
      from: '"SmartEntry Pro" <reports@smartentry.uz>',
      to: recipients.join(', '),
      subject: `📊 Kunlik Hisobot - ${reportData.date}`,
      html,
      attachments: [
        {
          filename: `hisobot_${reportData.date}.xlsx`,
          path: reportData.excelPath,
        },
        {
          filename: `hisobot_${reportData.date}.pdf`,
          path: reportData.pdfPath,
        },
      ],
    });
  }
}
``` -->

---

## 9. SECURITY REQUIREMENTS

### 9.1 Access Control Guard

```typescript
// report-access.guard.ts
@Injectable()
export class ReportAccessGuard implements CanActivate {
  constructor(private prisma: PrismaService) {}

  async canActivate(context: ExecutionContext): Promise<boolean> {
    const request = context.switchToHttp().getRequest();
    const user = request.user;
    const reportId = request.params.id;

    // Admin/Director: full access
    if (['ADMIN', 'DIRECTOR'].includes(user.role)) {
      return true;
    }

    const report = await this.prisma.report.findUnique({
      where: { id: reportId },
    });

    if (!report) {
      throw new NotFoundException('Hisobot topilmadi');
    }

    // Own report access
    if (report.generatedBy === user.id) {
      return true;
    }

    // Role-based category access
    const categoryAccess = {
      FINANCIAL: ['ACCOUNTANT'],
      ATTENDANCE: ['HR'],
      SALES: ['OPERATOR', 'ACCOUNTANT'],
    };

    const allowedRoles = categoryAccess[report.type] || [];
    if (allowedRoles.includes(user.role)) {
      return true;
    }

    throw new ForbiddenException('Kirish huquqingiz yo\'q');
  }
}
```

### 9.2 DTO Validation

```typescript
// create-report.dto.ts
export class CreateReportDto {
  @IsEnum(ReportType)
  type: ReportType;

  @ValidateNested()
  @Type(() => DateRangeDto)
  dateRange: DateRangeDto;

  @IsOptional()
  @ValidateNested()
  @Type(() => ReportFiltersDto)
  filters?: ReportFiltersDto;

  @IsArray()
  @IsEnum(['excel', 'pdf', 'csv'], { each: true })
  format: string[];

  @IsOptional()
  @ValidateNested()
  @Type(() => ReportOptionsDto)
  options?: ReportOptionsDto;
}

class DateRangeDto {
  @IsDateString()
  start: string;

  @IsDateString()
  end: string;

  @Validate(DateRangeValidator)
  validate() {
    const start = new Date(this.start);
    const end = new Date(this.end);
    
    if (end < start) {
      throw new Error('End date must be after start date');
    }
    
    const daysDiff = (end.getTime() - start.getTime()) / (1000 * 60 * 60 * 24);
    if (daysDiff > 365) {
      throw new Error('Max date range is 365 days');
    }
  }
}
```

---

## 10. ERROR HANDLING

### 10.1 Error Codes

| Code | HTTP Status | Description |
|------|-------------|-------------|
| `VALIDATION_ERROR` | 400 | Noto'g'ri parametrlar |
| `INVALID_DATE_RANGE` | 400 | Noto'g'ri sana oralig'i |
| `DATA_LIMIT_EXCEEDED` | 400 | Juda ko'p ma'lumot |
| `REPORT_NOT_FOUND` | 404 | Hisobot topilmadi |
| `GENERATION_FAILED` | 500 | Generatsiya xatoligi |
| `STORAGE_ERROR` | 500 | Saqlashda xatolik |

### 10.2 Exception Filter

```typescript
// report-exception.filter.ts
@Catch()
export class ReportExceptionFilter implements ExceptionFilter {
  catch(exception: any, host: ArgumentsHost) {
    const ctx = host.switchToHttp();
    const response = ctx.getResponse();
    
    let status = 500;
    let code = 'INTERNAL_ERROR';
    let message = 'Xatolik yuz berdi';

    if (exception instanceof BadRequestException) {
      status = 400;
      code = 'VALIDATION_ERROR';
      message = exception.message;
    } else if (exception instanceof NotFoundException) {
      status = 404;
      code = 'REPORT_NOT_FOUND';
      message = 'Hisobot topilmadi';
    }

    response.status(status).json({
      status: 'error',
      error: {
        code,
        message,
        details: exception.response?.message || null,
      },
      timestamp: new Date().toISOString(),
    });
  }
}
```

---

## 11. IMPLEMENTATION DETAILS

### 11.1 Reports Service

```typescript
// reports.service.ts
@Injectable()
export class ReportsService {
  constructor(
    private prisma: PrismaService,
    @InjectQueue('report-generation') private reportQueue: Queue,
    private kpiCalculator: KpiCalculatorService,
  ) {}

  async generateReport(dto: CreateReportDto, userId: string) {
    // Validate date range
    this.validateDateRange(dto.dateRange);

    // Create report record
    const report = await this.prisma.report.create({
      data: {
        type: dto.type,
        name: this.generateReportName(dto.type, dto.dateRange),
        dateRange: dto.dateRange,
        parameters: dto.filters || {},
        generatedBy: userId,
        status: 'PENDING',
      },
    });

    // Add to queue
    const job = await this.reportQueue.add('generate', {
      reportId: report.id,
      userId,
      params: dto,
    }, {
      attempts: 3,
      backoff: { type: 'exponential', delay: 2000 },
      timeout: 300000,
    });

    return {
      jobId: job.id,
      reportId: report.id,
      estimatedTime: this.estimateGenerationTime(dto),
      statusUrl: `/api/v1/reports/status/${job.id}`,
    };
  }

  private validateDateRange(range: any) {
    const start = new Date(range.start);
    const end = new Date(range.end);

    if (end < start) {
      throw new BadRequestException('Invalid date range');
    }

    const days = (end.getTime() - start.getTime()) / (1000 * 60 * 60 * 24);
    if (days > 365) {
      throw new BadRequestException('Max 365 days range allowed');
    }
  }

  private estimateGenerationTime(dto: any): number {
    const days = this.calculateDays(dto.dateRange);
    const baseTime = 15; // seconds
    const perDayTime = 0.5; // seconds per day
    
    return Math.ceil(baseTime + (days * perDayTime));
  }

  async getReportStatus(jobId: string) {
    const job = await this.reportQueue.getJob(jobId);
    
    if (!job) {
      throw new NotFoundException('Job not found');
    }

    const state = await job.getState();
    const progress = job.progress();

    return {
      jobId,
      status: state.toUpperCase(),
      progress,
      currentStep: job.data.currentStep,
    };
  }

  async downloadReport(reportId: string, format: string) {
    const report = await this.prisma.report.findUnique({
      where: { id: reportId },
    });

    if (!report || report.status !== 'COMPLETED') {
      throw new NotFoundException('Report not ready');
    }

    const fileUrl = format === 'excel' ? report.excelFileUrl : report.pdfFileUrl;
    
    // Increment download count
    await this.prisma.report.update({
      where: { id: reportId },
      data: {
        downloadCount: { increment: 1 },
        lastDownloadAt: new Date(),
      },
    });

    return {
      url: fileUrl,
      filename: this.generateFilename(report, format),
    };
  }
}
```

### 11.2 Queue Processor

```typescript
// report-queue.processor.ts
@Processor('report-generation')
export class ReportQueueProcessor {
  private readonly logger = new Logger(ReportQueueProcessor.name);

  constructor(
    private prisma: PrismaService,
    private analyticsService: AnalyticsService,
    private excelGenerator: ExcelGeneratorService,
    private pdfGenerator: PdfGeneratorService,
    private s3Service: S3Service,
    private emailService: EmailService,
  ) {}

  @Process('generate')
  async handleReportGeneration(job: Job) {
    const { reportId, params } = job.data;
    const startTime = Date.now();

    try {
      this.logger.log(`Starting report generation: ${reportId}`);

      // Update status
      await this.prisma.report.update({
        where: { id: reportId },
        data: { 
          status: 'PROCESSING',
          startedAt: new Date(),
        },
      });

      await job.progress(10);

      // Step 1: Collect data
      job.data.currentStep = 'Collecting data';
      const data = await this.analyticsService.collectReportData(params);
      await job.progress(30);

      // Step 2: Calculate KPIs
      job.data.currentStep = 'Calculating KPIs';
      const kpis = await this.analyticsService.calculateKPIs(data);
      await job.progress(40);

      // Step 3: Generate Excel
      job.data.currentStep = 'Generating Excel';
      const excelPath = `/tmp/${reportId}.xlsx`;
      const excel = await this.excelGenerator.generate(data, excelPath);
      await job.progress(60);

      // Step 4: Generate PDF
      job.data.currentStep = 'Generating PDF';
      const pdfPath = `/tmp/${reportId}.pdf`;
      const pdf = await this.pdfGenerator.generate(data, pdfPath);
      await job.progress(80);

      // Step 5: Upload to S3
      job.data.currentStep = 'Uploading files';
      const [excelUrl, pdfUrl] = await Promise.all([
        this.s3Service.upload(excelPath, 'reports'),
        this.s3Service.upload(pdfPath, 'reports'),
      ]);
      await job.progress(90);

      // Step 6: Update database
      const duration = Math.floor((Date.now() - startTime) / 1000);
      await this.prisma.report.update({
        where: { id: reportId },
        data: {
          status: 'COMPLETED',
          excelFileUrl: excelUrl,
          excelFileSize: excel.size,
          pdfFileUrl: pdfUrl,
          pdfFileSize: pdf.size,
          data: data,
          summary: kpis,
          completedAt: new Date(),
          generationTime: duration,
        },
      });

      // Step 7: Send email if requested
      // if (params.email_recipients?.length > 0) {
      //   await this.emailService.sendReportEmail(
      //     params.email_recipients,
      //     { ...data, reportId },
      //     [excel.path, pdf.path],
      //   );
      // }

      // Cleanup temp files
      await fs.unlink(excelPath);
      await fs.unlink(pdfPath);

      await job.progress(100);
      this.logger.log(`Report completed: ${reportId} in ${duration}s`);

    } catch (error) {
      this.logger.error(`Report failed: ${reportId}`, error.stack);

      await this.prisma.report.update({
        where: { id: reportId },
        data: {
          status: 'FAILED',
          errorMessage: error.message,
        },
      });

      throw error;
    }
  }
}
```

### 11.3 Reports Controller

```typescript
// reports.controller.ts
@Controller('api/v1/reports')
@UseGuards(JwtAuthGuard)
@ApiBearerAuth()
export class ReportsController {
  constructor(private reportsService: ReportsService) {}

  @Post('generate')
  @ApiOperation({ summary: 'Generate custom report' })
  async generateReport(
    @Body() dto: CreateReportDto,
    @Req() req,
  ) {
    const result = await this.reportsService.generateReport(dto, req.user.id);

    return {
      status: 'success',
      data: result,
      timestamp: new Date().toISOString(),
    };
  }

  @Get('status/:jobId')
  @ApiOperation({ summary: 'Get report generation status' })
  async getStatus(@Param('jobId') jobId: string) {
    const status = await this.reportsService.getReportStatus(jobId);

    return {
      status: 'success',
      data: status,
      timestamp: new Date().toISOString(),
    };
  }

  @Get(':id/download/:format')
  @UseGuards(ReportAccessGuard)
  @ApiOperation({ summary: 'Download report' })
  async downloadReport(
    @Param('id') id: string,
    @Param('format') format: string,
    @Res() res: Response,
  ) {
    const { url, filename } = await this.reportsService.downloadReport(id, format);

    // Redirect to S3 signed URL or stream file
    return res.redirect(url);
  }

  @Get('my-reports')
  @ApiOperation({ summary: 'Get my reports' })
  async getMyReports(
    @Query() query: ListReportsDto,
    @Req() req,
  ) {
    const reports = await this.reportsService.listReports(req.user.id, query);

    return {
      status: 'success',
      data: reports,
      timestamp: new Date().toISOString(),
    };
  }

  @Post(':id/send-email')
  @UseGuards(ReportAccessGuard)
  @ApiOperation({ summary: 'Send report via email' })
  async sendEmail(
    @Param('id') id: string,
    @Body() dto: SendEmailDto,
  ) {
    await this.reportsService.sendReportEmail(id, dto);

    return {
      status: 'success',
      message: 'Email yuborildi',
      timestamp: new Date().toISOString(),
    };
  }
}
```

---

## 12. TESTING STRATEGY

### 12.1 Unit Tests

```typescript
// reports.service.spec.ts
describe('ReportsService', () => {
  let service: ReportsService;
  let prisma: PrismaService;

  beforeEach(async () => {
    const module = await Test.createTestingModule({
      providers: [
        ReportsService,
        {
          provide: PrismaService,
          useValue: mockPrismaService,
        },
        {
          provide: getQueueToken('report-generation'),
          useValue: mockQueue,
        },
      ],
    }).compile();

    service = module.get<ReportsService>(ReportsService);
    prisma = module.get<PrismaService>(PrismaService);
  });

  describe('generateReport', () => {
    it('should create report and queue job', async () => {
      const dto = {
        type: 'SALES_DAILY',
        dateRange: { start: '2025-01-13', end: '2025-01-13' },
        format: ['excel'],
      };

      const result = await service.generateReport(dto, 'user-123');

      expect(result).toHaveProperty('jobId');
      expect(result).toHaveProperty('reportId');
      expect(prisma.report.create).toHaveBeenCalled();
    });

    it('should reject invalid date range', async () => {
      const dto = {
        type: 'SALES_DAILY',
        dateRange: { start: '2025-01-13', end: '2025-01-01' },
        format: ['excel'],
      };

      await expect(
        service.generateReport(dto, 'user-123')
      ).rejects.toThrow('Invalid date range');
    });
  });
});
```

### 12.2 Integration Tests

```typescript
// reports.e2e-spec.ts
describe('Reports API (e2e)', () => {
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

  it('POST /api/v1/reports/generate', async () => {
    const response = await request(app.getHttpServer())
      .post('/api/v1/reports/generate')
      .set('Authorization', `Bearer ${authToken}`)
      .send({
        type: 'SALES_DAILY',
        dateRange: { start: '2025-01-13', end: '2025-01-13' },
        format: ['excel', 'pdf'],
      });

    expect(response.status).toBe(202);
    expect(response.body.data).toHaveProperty('jobId');
  });

  it('GET /api/v1/reports/status/:jobId', async () => {
    const response = await request(app.getHttpServer())
      .get('/api/v1/reports/status/job-123')
      .set('Authorization', `Bearer ${authToken}`);

    expect(response.status).toBe(200);
    expect(response.body.data).toHaveProperty('status');
  });
});
```

---

## 13. DEPLOYMENT

### 13.1 Environment Variables

```bash
# .env.production

# Application
NODE_ENV=production
APP_URL=https://smartentry.uz
PORT=3000

# Database
DATABASE_URL=postgresql://user:pass@localhost:5432/smartentry
DATABASE_POOL_SIZE=20

# Redis
REDIS_URL=redis://localhost:6379
REDIS_PASSWORD=secure_password

# JWT
JWT_ACCESS_SECRET=your-secret-key
JWT_REFRESH_SECRET=your-refresh-secret

# SMTP
SMTP_HOST=smtp.gmail.com
SMTP_PORT=465
SMTP_USER=reports@smartentry.uz
SMTP_PASS=app_password

# AWS S3
AWS_ACCESS_KEY_ID=your_key
AWS_SECRET_ACCESS_KEY=your_secret
AWS_S3_BUCKET=smartentry-reports
AWS_REGION=us-east-1

# Report Settings
REPORT_RETENTION_DAYS=30
ARCHIVE_RETENTION_DAYS=1825
MAX_REPORT_SIZE_MB=50

# Queue
QUEUE_CONCURRENCY=5
QUEUE_MAX_ATTEMPTS=3
```

### 13.2 Docker Compose

```yaml
# docker-compose.yml
version: '3.8'

services:
  app:
    build: .
    ports:
      - "3000:3000"
    environment:
      - NODE_ENV=production
      - DATABASE_URL=postgresql://postgres:password@db:5432/smartentry
      - REDIS_URL=redis://redis:6379
    volumes:
      - ./uploads:/app/uploads
    depends_on:
      - db
      - redis
    restart: unless-stopped

  worker:
    build: .
    command: npm run start:worker
    environment:
      - NODE_ENV=production
      - DATABASE_URL=postgresql://postgres:password@db:5432/smartentry
      - REDIS_URL=redis://redis:6379
    volumes:
      - ./uploads:/app/uploads
    depends_on:
      - db
      - redis
    restart: unless-stopped
    deploy:
      replicas: 3

  db:
    image: postgres:16-alpine
    environment:
      POSTGRES_DB: smartentry
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: password
    volumes:
      - postgres_data:/var/lib/postgresql/data
    restart: unless-stopped

  redis:
    image: redis:7-alpine
    volumes:
      - redis_data:/data
    restart: unless-stopped

volumes:
  postgres_data:
  redis_data:
```

### 13.3 Cron Jobs

```cron
# /etc/cron.d/smartentry-reports

# Daily reports at 22:00
0 22 * * * node /opt/smartentry/dist/scripts/generate-daily-reports.js

# Weekly reports on Monday 08:00
0 8 * * 1 node /opt/smartentry/dist/scripts/generate-weekly-reports.js

# Monthly reports on 1st day of month at 09:00
0 9 1 * * node /opt/smartentry/dist/scripts/generate-monthly-reports.js

# Cleanup expired reports at 02:00
0 2 * * * node /opt/smartentry/dist/scripts/cleanup-expired-reports.js

# Archive old reports on Sunday 03:00
0 3 * * 0 node /opt/smartentry/dist/scripts/archive-old-reports.js
```

### 13.4 Nginx Configuration

```nginx
server {
    listen 443 ssl http2;
    server_name smartentry.uz;

    # Timeouts for long-running reports
    proxy_connect_timeout 600;
    proxy_send_timeout 600;
    proxy_read_timeout 600;

    location /api/v1/reports/ {
        proxy_pass http://localhost:3000;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_cache_bypass $http_upgrade;
    }

    # Static report files
    location /downloads/reports/ {
        alias /var/www/smartentry/uploads/reports/;
        add_header Content-Disposition "attachment";
        expires 7d;
    }
}
```

---

## 14. MONITORING

### 14.1 Prometheus Metrics

```typescript
// metrics.service.ts
@Injectable()
export class MetricsService {
  private reportDuration = new Histogram({
    name: 'report_generation_duration_seconds',
    help: 'Report generation duration',
    labelNames: ['type', 'status'],
  });

  private reportTotal = new Counter({
    name: 'report_generation_total',
    help: 'Total reports generated',
    labelNames: ['type', 'status'],
  });

  recordGenerationDuration(type: string, status: string, duration: number) {
    this.reportDuration.labels(type, status).observe(duration);
    this.reportTotal.labels(type, status).inc();
  }
}
```

### 14.2 Alert Rules

```yaml
# prometheus-alerts.yml
groups:
  - name: reports
    rules:
      - alert: ReportGenerationSlow
        expr: histogram_quantile(0.95, report_generation_duration_seconds) > 60
        for: 5m
        labels:
          severity: warning
        annotations:
          summary: "Report generation is slow"

      - alert: ReportGenerationFailed
        expr: rate(report_generation_total{status="failed"}[5m]) > 0.1
        for: 5m
        labels:
          severity: critical
        annotations:
          summary: "High report generation failure rate"
```

---

## 15. APPENDIX

### 15.1 Report Types Matrix

| Report Type | Frequency | Recipients | Formats | Automation |
|-------------|-----------|------------|---------|------------|
| Sales Daily | Daily | Director, Accountant | Excel, PDF | ✅ Yes |
| Sales Weekly | Weekly | Director | Excel, PDF | ✅ Yes |
| Sales Monthly | Monthly | All Management | Excel, PDF, CSV | ✅ Yes |
| Entry Daily | Daily | Security, Admin | PDF | ✅ Yes |
| Financial Daily | Daily | Accountant | Excel | ✅ Yes |
| Attendance Monthly | Monthly | HR, Director | Excel | ✅ Yes |
| Z-Report | Per Shift | Operator, Accountant | PDF | ⚠️ Manual |
| Custom | On-demand | User-defined | All | ❌ No |

### 15.2 SQL Indexes

```sql
-- Performance optimization indexes
CREATE INDEX CONCURRENTLY idx_reports_type_date 
ON reports(type, generated_at DESC);

CREATE INDEX CONCURRENTLY idx_reports_user_status 
ON reports(generated_by, status);

CREATE INDEX CONCURRENTLY idx_reports_expires 
ON reports(expires_at) 
WHERE status = 'COMPLETED';

CREATE INDEX CONCURRENTLY idx_schedules_next_run 
ON report_schedules(next_run_at, is_active) 
WHERE is_active = true;
```

### 15.3 Backup Script

```bash
#!/bin/bash
# /opt/smartentry/scripts/backup-reports.sh

BACKUP_DIR="/backup/reports"
S3_BUCKET="s3://smartentry-backups/reports"
DATE=$(date +%Y-%m-%d)

# Database backup
pg_dump -h localhost -U smartentry smartentry_pro \
  --table=reports \
  --table=report_schedules \
  | gzip > "$BACKUP_DIR/$DATE/reports_db.sql.gz"

# Recent report files (last 7 days)
find /var/www/smartentry/uploads/reports -mtime -7 \
  | tar -czf "$BACKUP_DIR/$DATE/report_files.tar.gz" -T -

# Upload to S3
aws s3 sync "$BACKUP_DIR" "$S3_BUCKET"

# Cleanup old backups (>90 days)
find "$BACKUP_DIR" -type d -mtime +90 -exec rm -rf {} +

echo "✅ Backup completed: $DATE"
```

---

## 16. DEPLOYMENT CHECKLIST

- [ ] Environment variables configured
- [ ] Database migrations applied
- [ ] Redis connection tested
- [ ] SMTP credentials verified
- [ ] AWS S3 bucket created and configured
- [ ] Puppeteer/Chromium installed
- [ ] File upload directories created
- [ ] Cron jobs scheduled
- [ ] Nginx configured with timeouts
- [ ] SSL certificates installed
- [ ] Monitoring dashboards set up
- [ ] Backup scripts tested
- [ ] Load testing completed
- [ ] Email templates reviewed
- [ ] Documentation updated

---

**End of RFC-006**

**Status:** Draft  
**Next Review:** 2025-01-20  
**Approval Required:** Technical Lead, Project Manager, CTO  
**Contact:** tech@mbos-union.com

---

**Version History:**

| Version | Date | Changes | Author |
|---------|------|---------|--------|
| 1.0 | 2025-01-13 | Initial draft | Development Team |

---

*This RFC provides complete specifications for the SmartEntry Pro Report Generation System. All components are production-ready and follow enterprise best practices.*
  