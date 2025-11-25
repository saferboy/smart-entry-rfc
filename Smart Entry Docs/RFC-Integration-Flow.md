# RFC: INTEGRATSIYA FLOW - SmartEntry Pro

**RFC ID:** SEP-RFC-009  
**Muallif:** MBOS UNION XK  
**Sana:** 2025-11-19  
**Status:** DRAFT ➔ REVIEW ➔ APPROVED  
**Versiya:** 1.0

---

## MUNDARIJA

1. [Umumiy ma'lumot](#1-umumiy-malumot)
2. [Maqsad va vazifalar](#2-maqsad-va-vazifalar)
3. [Integratsiya arxitekturasi](#3-integratsiya-arxitekturasi)
4. [To'lov tizimlari integratsiyasi](#4-tolov-tizimlari-integratsiyasi)
5. [Buxgalteriya tizimlari integratsiyasi](#5-buxgalteriya-tizimlari-integratsiyasi)
6. [SMS va Email xizmatlari](#6-sms-va-email-xizmatlari)
7. [Fiskal qurilmalar integratsiyasi](#7-fiskal-qurilmalar-integratsiyasi)
8. [Tashqi API integratsiyalari](#8-tashqi-api-integratsiyalari)
9. [Xavfsizlik va autentifikatsiya](#9-xavfsizlik-va-autentifikatsiya)
10. [Xatoliklarni boshqarish](#10-xatoliklarni-boshqarish)
11. [Testing strategiyasi](#11-testing-strategiyasi)
12. [Deployment va monitoring](#12-deployment-va-monitoring)
13. [Xulosa va ko'rib chiqish](#13-xulosa-va-korib-chiqish)

---

## 1. UMUMIY MA'LUMOT

### 1.1 Hujjat haqida

Ushbu RFC SmartEntry Pro tizimining barcha tashqi tizimlar va xizmatlar bilan integratsiya jarayonlarini batafsil tavsiflaydi. Integratsiya tizimning muhim qismi bo'lib, to'lov qabul qilish, buxgalteriya hisobotlari, bildirishnomalar va boshqa funksiyalarni ta'minlaydi.

### 1.2 Doira

Bu RFC quyidagi integratsiyalarni qamrab oladi:

- ✅ To'lov tizimlari (Payme, Click, Uzcard, Apelsin)
- ✅ Buxgalteriya tizimlari (1C, SAP)
- ✅ SMS provayderlar (Eskiz, Playmobile)
- ✅ Email xizmatlari (SMTP, SendGrid)
- ✅ Fiskal qurilmalar (OFD интеграция)
- ✅ Davlat tizimlari (SOLIQ API, MyGov)
- ✅ Webhook va callback mexanizmlari
- ✅ RESTful API standartlari

### 1.3 Terminologiya

| Termin | Izoh |
|--------|------|
| **API Gateway** | Barcha tashqi API so'rovlarini boshqaruvchi markaziy nuqta |
| **Webhook** | Tashqi tizimdan kelgan callback URL |
| **OAuth 2.0** | Autentifikatsiya va avtorizatsiya protokoli |
| **Idempotency** | Bir xil so'rovni qayta yuborish havfsizligi |
| **Circuit Breaker** | Tashqi xizmat ishlamasa o'chirib qo'yish mexanizmi |
| **Rate Limiting** | So'rovlar sonini cheklash |
| **Retry Logic** | Muvaffaqiyatsiz so'rovlarni qayta urinish |

---

## 2. MAQSAD VA VAZIFALAR

### 2.1 Asosiy maqsadlar

1. **Yagona integratsiya platformasi** yaratish
2. **Xavfsiz va ishonchli** ma'lumot almashinuvi
3. **Real-time** to'lovlar va bildirishnomalar
4. **Scalable** va **maintainable** arxitektura
5. **Monitoring** va **logging** to'liq qo'llab-quvvatlash

### 2.2 Success Criteria

- ✅ To'lov muvaffaqiyati: **99.9%**
- ✅ API response time: **< 500ms**
- ✅ Downtime: **< 0.1%** per month
- ✅ Webhook delivery success: **99.5%**
- ✅ Data consistency: **100%**

---

## 3. INTEGRATSIYA ARXITEKTURASI

### 3.1 Umumiy arxitektura diagrammasi

```mermaid
graph TB
    A[SmartEntry Pro] --> B[API Gateway]
    B --> C[Integration Layer]
    
    C --> D1[Payment Gateway]
    C --> D2[SMS Service]
    C --> D3[Email Service]
    C --> D4[Accounting System]
    C --> D5[Fiscal Service]
    C --> D6[Government APIs]
    
    D1 --> E1[Payme]
    D1 --> E2[Click]
    D1 --> E3[Uzcard]
    
    D2 --> F1[Eskiz SMS]
    D2 --> F2[Playmobile]
    
    D3 --> G1[SMTP Server]
    D3 --> G2[SendGrid]
    
    D4 --> H1[1C]
    D4 --> H2[SAP]
    
    D5 --> I1[OFD Service]
    
    D6 --> J1[SOLIQ API]
    D6 --> J2[MyGov]
```

### 3.2 Integration Layer komponentlari

```typescript
// Integration layer arxitekturasi
interface IntegrationService {
  // Asosiy metodlar
  connect(): Promise<boolean>;
  disconnect(): Promise<void>;
  healthCheck(): Promise<HealthStatus>;
  
  // Data exchange
  sendRequest(payload: any): Promise<Response>;
  handleCallback(data: any): Promise<void>;
  
  // Error handling
  retry(operation: Function, maxRetries: number): Promise<any>;
  fallback(error: Error): Promise<any>;
}

// Circuit Breaker pattern
class CircuitBreaker {
  private state: 'CLOSED' | 'OPEN' | 'HALF_OPEN';
  private failureCount: number;
  private threshold: number = 5;
  private timeout: number = 60000; // 1 minute
  
  async execute(operation: Function): Promise<any> {
    if (this.state === 'OPEN') {
      throw new Error('Circuit is OPEN');
    }
    
    try {
      const result = await operation();
      this.onSuccess();
      return result;
    } catch (error) {
      this.onFailure();
      throw error;
    }
  }
}
```

### 3.3 Data Flow Architecture

```
┌─────────────────┐
│  SmartEntry Pro │
└────────┬────────┘
         │
    ┌────▼────┐
    │ Request │
    │ Queue   │
    └────┬────┘
         │
    ┌────▼─────────┐
    │ API Gateway  │
    │ - Auth       │
    │ - Rate Limit │
    │ - Validation │
    └────┬─────────┘
         │
    ┌────▼──────────┐
    │ Integration   │
    │ Middleware    │
    │ - Transform   │
    │ - Encrypt     │
    │ - Log         │
    └────┬──────────┘
         │
    ┌────▼──────────┐
    │ External API  │
    └───────────────┘
```

---

## 4. TO'LOV TIZIMLARI INTEGRATSIYASI

### 4.1 Qo'llab-quvvatlanadigan to'lov tizimlari

| To'lov tizimi | URL | Integratsiya turi | Status |
|---------------|-----|-------------------|--------|
| **Payme** | https://api.payme.uz | REST API + Webhook | ✅ Priority |
| **Click** | https://api.click.uz | REST API + Webhook | ✅ Priority |
| **Uzcard** | https://api.uzcard.uz | REST API | ⚡ Secondary |
| **Apelsin** | https://api.apelsin.uz | REST API | ⚡ Secondary |

### 4.2 Payme integratsiyasi flow

```mermaid
sequenceDiagram
    participant U as User/Kassa
    participant SE as SmartEntry
    participant PM as Payme Gateway
    participant DB as Database
    
    U->>SE: Bilet tanlash
    SE->>DB: Buyurtma yaratish
    DB-->>SE: Order ID
    
    SE->>PM: CreateTransaction
    Note over SE,PM: amount, order_id, return_url
    
    PM-->>SE: Transaction ID
    SE->>U: Redirect to Payme
    
    U->>PM: Karta ma'lumotlari
    PM->>PM: To'lov jarayoni
    
    PM->>SE: Callback (Success/Fail)
    Note over PM,SE: webhook to /api/payment/callback
    
    SE->>SE: Verify signature
    SE->>DB: Update transaction status
    
    alt To'lov muvaffaqiyatli
        SE->>DB: Bilet aktivlashtirish
        SE->>U: QR kod generatsiya
    else To'lov muvaffaqiyatsiz
        SE->>DB: Order bekor qilish
        SE->>U: Xato xabari
    end
```

### 4.3 Payment integration kodi

```typescript
// Payment service interface
interface PaymentProvider {
  name: string;
  createTransaction(params: TransactionParams): Promise<TransactionResult>;
  verifyTransaction(transactionId: string): Promise<VerificationResult>;
  cancelTransaction(transactionId: string): Promise<boolean>;
  handleCallback(data: CallbackData): Promise<CallbackResult>;
}

// Payme implementation
class PaymeService implements PaymentProvider {
  name = 'Payme';
  private apiUrl = process.env.PAYME_API_URL;
  private merchantId = process.env.PAYME_MERCHANT_ID;
  private secretKey = process.env.PAYME_SECRET_KEY;
  
  async createTransaction(params: TransactionParams): Promise<TransactionResult> {
    const payload = {
      method: 'CreateTransaction',
      params: {
        amount: params.amount * 100, // Convert to tiyin
        account: {
          order_id: params.orderId
        }
      }
    };
    
    const signature = this.generateSignature(payload);
    
    const response = await axios.post(this.apiUrl, payload, {
      headers: {
        'X-Auth': `${this.merchantId}:${signature}`,
        'Content-Type': 'application/json'
      },
      timeout: 30000 // 30 seconds
    });
    
    return this.parseResponse(response.data);
  }
  
  async handleCallback(data: CallbackData): Promise<CallbackResult> {
    // 1. Verify signature
    if (!this.verifySignature(data)) {
      throw new Error('Invalid signature');
    }
    
    // 2. Check transaction in database
    const transaction = await db.transactions.findOne({
      transactionId: data.transaction_id
    });
    
    if (!transaction) {
      return { error: 'Transaction not found', code: -31001 };
    }
    
    // 3. Process based on method
    switch (data.method) {
      case 'CheckPerformTransaction':
        return this.checkPerformTransaction(transaction);
        
      case 'CreateTransaction':
        return this.createTransactionCallback(data, transaction);
        
      case 'PerformTransaction':
        return this.performTransaction(data, transaction);
        
      case 'CancelTransaction':
        return this.cancelTransactionCallback(data, transaction);
        
      default:
        return { error: 'Unknown method', code: -32601 };
    }
  }
  
  private generateSignature(payload: any): string {
    const jsonString = JSON.stringify(payload);
    const hmac = crypto.createHmac('sha256', this.secretKey);
    hmac.update(jsonString);
    return hmac.digest('hex');
  }
  
  private verifySignature(data: CallbackData): boolean {
    const expectedSignature = this.generateSignature(data);
    return expectedSignature === data.signature;
  }
}

// Click implementation
class ClickService implements PaymentProvider {
  name = 'Click';
  private apiUrl = process.env.CLICK_API_URL;
  private merchantId = process.env.CLICK_MERCHANT_ID;
  private serviceId = process.env.CLICK_SERVICE_ID;
  private secretKey = process.env.CLICK_SECRET_KEY;
  
  async createTransaction(params: TransactionParams): Promise<TransactionResult> {
    const payload = {
      service_id: this.serviceId,
      merchant_id: this.merchantId,
      amount: params.amount,
      transaction_param: params.orderId,
      return_url: params.returnUrl,
      merchant_trans_id: params.merchantTransId
    };
    
    const response = await axios.post(
      `${this.apiUrl}/prepare`,
      payload,
      { timeout: 30000 }
    );
    
    return {
      transactionId: response.data.click_trans_id,
      paymentUrl: response.data.payment_url
    };
  }
  
  async handleCallback(data: CallbackData): Promise<CallbackResult> {
    // Click callback handling
    const {
      click_trans_id,
      service_id,
      click_paydoc_id,
      merchant_trans_id,
      amount,
      action,
      sign_time,
      sign_string
    } = data;
    
    // Verify sign
    const signString = this.generateClickSign(data);
    if (signString !== sign_string) {
      return {
        error: -1,
        error_note: 'Invalid signature'
      };
    }
    
    // Process action
    if (action === 0) {
      // Prepare
      return this.clickPrepare(data);
    } else if (action === 1) {
      // Complete
      return this.clickComplete(data);
    }
  }
  
  private generateClickSign(data: any): string {
    const signString = `${data.click_trans_id}${data.service_id}${this.secretKey}${data.merchant_trans_id}${data.amount}${data.action}${data.sign_time}`;
    return crypto.createHash('md5').update(signString).digest('hex');
  }
}
```

### 4.4 Payment flow diagrammasi

```
┌─────────────────────────────────────────────────────────────┐
│                    TO'LOV JARAYONI                          │
└─────────────────────────────────────────────────────────────┘

[Mijoz] → [Bilet tanlash] → [To'lov usuli]
                                   │
                    ┌──────────────┼──────────────┐
                    │              │              │
                [Payme]        [Click]      [Uzcard]
                    │              │              │
                    └──────────────┼──────────────┘
                                   │
                         [Payment Gateway]
                                   │
                    ┌──────────────┼──────────────┐
                    │              │              │
              [Processing]    [Success]      [Failed]
                    │              │              │
                    │              ▼              │
                    │      [QR generatsiya]      │
                    │      [Bilet aktiv]         │
                    │      [Chek chiqarish]      │
                    │              │              │
                    └──────────────┼──────────────┘
                                   │
                              [Callback]
                                   │
                            [DB Update]
                                   │
                          [Email/SMS notify]
                                   │
                               [END]
```

### 4.5 Idempotency va retry mexanizmi

```typescript
// Idempotency key generator
class IdempotencyManager {
  private redis: RedisClient;
  
  async checkIdempotency(key: string): Promise<boolean> {
    const exists = await this.redis.exists(key);
    return exists === 1;
  }
  
  async setIdempotency(key: string, data: any, ttl: number = 86400): Promise<void> {
    await this.redis.setex(key, ttl, JSON.stringify(data));
  }
  
  async getIdempotencyResult(key: string): Promise<any> {
    const result = await this.redis.get(key);
    return result ? JSON.parse(result) : null;
  }
}

// Retry with exponential backoff
async function retryWithBackoff<T>(
  operation: () => Promise<T>,
  maxRetries: number = 3,
  baseDelay: number = 1000
): Promise<T> {
  let lastError: Error;
  
  for (let attempt = 0; attempt < maxRetries; attempt++) {
    try {
      return await operation();
    } catch (error) {
      lastError = error;
      
      if (attempt < maxRetries - 1) {
        const delay = baseDelay * Math.pow(2, attempt);
        await new Promise(resolve => setTimeout(resolve, delay));
      }
    }
  }
  
  throw lastError;
}

// Usage
const result = await retryWithBackoff(
  async () => await paymeService.createTransaction(params),
  3,
  1000
);
```

---

## 5. BUXGALTERIYA TIZIMLARI INTEGRATSIYASI

### 5.1 1C integratsiyasi

```typescript
// 1C Integration service
class OneCIntegrationService {
  private apiUrl = process.env.ONEC_API_URL;
  private username = process.env.ONEC_USERNAME;
  private password = process.env.ONEC_PASSWORD;
  
  async exportSalesReport(dateFrom: Date, dateTo: Date): Promise<ExportResult> {
    // 1. Ma'lumotlarni SmartEntry DB dan olish
    const sales = await db.sales.find({
      createdAt: { $gte: dateFrom, $lte: dateTo },
      status: 'completed'
    });
    
    // 2. 1C formatiga konvertatsiya
    const oneCFormat = this.convertToOneCFormat(sales);
    
    // 3. XML generatsiya (1C standartiga muvofiq)
    const xmlData = this.generateXML(oneCFormat);
    
    // 4. 1C ga yuborish
    const response = await axios.post(
      `${this.apiUrl}/import/sales`,
      xmlData,
      {
        auth: {
          username: this.username,
          password: this.password
        },
        headers: {
          'Content-Type': 'application/xml'
        }
      }
    );
    
    // 5. Natijani log qilish
    await this.logExport({
      date: new Date(),
      recordsCount: sales.length,
      status: response.data.success ? 'success' : 'failed',
      details: response.data
    });
    
    return response.data;
  }
  
  private convertToOneCFormat(sales: Sale[]): any[] {
    return sales.map(sale => ({
      DocNumber: sale.id,
      DocDate: sale.createdAt,
      Partner: sale.customerName || 'Naqd mijoz',
      Amount: sale.amount,
      PaymentMethod: sale.paymentMethod,
      Items: sale.items.map(item => ({
        Name: item.ticketType,
        Quantity: item.quantity,
        Price: item.price,
        Sum: item.quantity * item.price
      }))
    }));
  }
  
  private generateXML(data: any[]): string {
    // XML generatsiya logikasi
    const builder = new xml2js.Builder({
      rootName: 'SalesDocument',
      xmldec: { version: '1.0', encoding: 'UTF-8' }
    });
    
    return builder.buildObject({
      Header: {
        Version: '3.0',
        Sender: 'SmartEntry Pro',
        Date: new Date().toISOString()
      },
      Sales: data
    });
  }
}
```

### 5.2 SAP integratsiyasi flow

```mermaid
graph LR
    A[SmartEntry] -->|Export Request| B[Integration Service]
    B -->|Transform Data| C[SAP Format]
    C -->|SOAP/REST Call| D[SAP System]
    D -->|Response| E[Validation]
    E -->|Log & Notify| F[Admin Dashboard]
```

---

## 6. SMS VA EMAIL XIZMATLARI

### 6.1 SMS service integratsiyasi

```typescript
// SMS Provider interface
interface SMSProvider {
  sendSMS(phone: string, message: string): Promise<SMSResult>;
  checkBalance(): Promise<number>;
  getDeliveryStatus(messageId: string): Promise<DeliveryStatus>;
}

// Eskiz SMS implementation
class EskizSMSService implements SMSProvider {
  private apiUrl = 'https://notify.eskiz.uz/api';
  private email = process.env.ESKIZ_EMAIL;
  private password = process.env.ESKIZ_PASSWORD;
  private token: string;
  
  async authenticate(): Promise<void> {
    const response = await axios.post(`${this.apiUrl}/auth/login`, {
      email: this.email,
      password: this.password
    });
    
    this.token = response.data.data.token;
  }
  
  async sendSMS(phone: string, message: string): Promise<SMSResult> {
    // Ensure authenticated
    if (!this.token) {
      await this.authenticate();
    }
    
    // Format phone number (+998XXXXXXXXX)
    const formattedPhone = phone.startsWith('+') ? phone : `+${phone}`;
    
    const response = await axios.post(
      `${this.apiUrl}/message/sms/send`,
      {
        mobile_phone: formattedPhone,
        message: message,
        from: '4546' // Eskiz sender ID
      },
      {
        headers: {
          'Authorization': `Bearer ${this.token}`
        }
      }
    );
    
    return {
      success: response.data.status === 'success',
      messageId: response.data.message_id,
      details: response.data
    };
  }
  
  async checkBalance(): Promise<number> {
    const response = await axios.get(`${this.apiUrl}/user/get-limit`, {
      headers: { 'Authorization': `Bearer ${this.token}` }
    });
    
    return response.data.data.sms_count;
  }
}

// SMS notification types
enum SMSNotificationType {
  TICKET_PURCHASED = 'ticket_purchased',
  PAYMENT_SUCCESS = 'payment_success',
  PAYMENT_FAILED = 'payment_failed',
  TICKET_CANCELLED = 'ticket_cancelled',
  EMPLOYEE_LATE = 'employee_late',
  SYSTEM_ALERT = 'system_alert'
}

// SMS templates
class SMSTemplateService {
  private templates: Map<SMSNotificationType, string> = new Map([
    [
      SMSNotificationType.TICKET_PURCHASED,
      'SmartEntry: Sizning biletingiz muvaffaqiyatli sotib olindi. Bilet ID: {ticketId}. QR kodni saqlang.'
    ],
    [
      SMSNotificationType.PAYMENT_SUCCESS,
      'SmartEntry: To\'lov muvaffaqiyatli amalga oshirildi. Summa: {amount} so\'m. Tranzaksiya: {transactionId}'
    ],
    [
      SMSNotificationType.PAYMENT_FAILED,
      'SmartEntry: To\'lov amalga oshmadi. Sabab: {reason}. Qayta urinib ko\'ring.'
    ]
  ]);
  
  getMessage(type: SMSNotificationType, params: Record<string, any>): string {
    let template = this.templates.get(type);
    
    // Replace placeholders
    for (const [key, value] of Object.entries(params)) {
      template = template.replace(`{${key}}`, String(value));
    }
    
    return template;
  }
}
```

### 6.2 Email service integratsiyasi

```typescript
// Email service
class EmailService {
  private transporter: nodemailer.Transporter;
  
  constructor() {
    this.transporter = nodemailer.createTransport({
      host: process.env.SMTP_HOST,
      port: parseInt(process.env.SMTP_PORT),
      secure: true,
      auth: {
        user: process.env.SMTP_USER,
        pass: process.env.SMTP_PASSWORD
      }
    });
  }
  
  async sendTicketEmail(to: string, ticketData: TicketData): Promise<void> {
    const qrCodeBuffer = await this.generateQRCode(ticketData.qrData);
    
    const mailOptions = {
      from: '"SmartEntry Pro" <noreply@smartentry.uz>',
      to: to,
      subject: 'Sizning biletingiz - SmartEntry Pro',
      html: this.getTicketEmailTemplate(ticketData),
      attachments: [
        {
          filename: 'qr-code.png',
          content: qrCodeBuffer,
          cid: 'qrcode'
        }
      ]
    };
    
    await this.transporter.sendMail(mailOptions);
  }
  
  async sendDailyReport(to: string[], reportData: ReportData): Promise<void> {
    const pdfBuffer = await this.generateReportPDF(reportData);
    
    const mailOptions = {
      from: '"SmartEntry Pro Reports" <reports@smartentry.uz>',
      to: to.join(','),
      subject: `Kunlik hisobot - ${reportData.date}`,
      html: this.getDailyReportTemplate(reportData),
      attachments: [
        {
          filename: `report-${reportData.date}.pdf`,
          content: pdfBuffer
        }
      ]
    };
    
    await this.transporter.sendMail(mailOptions);
  }
  
  private getTicketEmailTemplate(data: TicketData): string {
    return `
      <!DOCTYPE html>
      <html>
        <head>
          <style>
            body { font-family: Arial, sans-serif; }
            .container { max-width: 600px; margin: 0 auto; padding: 20px; }
            .ticket { border: 2px solid #4CAF50; border-radius: 10px; padding: 20px; }
            .qr-code { text-align: center; margin: 20px 0; }
          </style>
        </head>
        <body>
          <div class="container">
            <h2>SmartEntry Pro - Sizning biletingiz</h2>
            <div class="ticket">
              <p><strong>Bilet ID:</strong> ${data.ticketId}</p>
              <p><strong>Turi:</strong> ${data.ticketType}</p>
              <p><strong>Narxi:</strong> ${data.price} so'm</p>
              <p><strong>Amal qilish muddati:</strong> ${data.validUntil}</p>
              
              <div class="qr-code">
                <img src="cid:qrcode" alt="QR Code" />
              </div>
              
              <p style="color: #666; font-size: 12px;">
                Ushbu QR kodni kirish uchun taqdim eting.
              </p>
            </div>
          </div>
        </body>
      </html>
    `;
  }
}
```

---

## 7. FISKAL QURILMALAR INTEGRATSIYASI

### 7.1 OFD integratsiyasi

```typescript
// Fiscal printer integration
class FiscalPrinterService {
  private ofdUrl = process.env.OFD_API_URL;
  private tin = process.env.COMPANY_TIN; // STIR
  private terminalId = process.env.TERMINAL_ID;
  
  async printFiscalReceipt(saleData: SaleData): Promise<FiscalReceipt> {
    const fiscalData = {
      tin: this.tin,
      terminalId: this.terminalId,
      cashier: saleData.cashierName,
      items: saleData.items.map(item => ({
        name: item.name,
        quantity: item.quantity,
        price: item.price,
        vatRate: 12, // NDS stavkasi
        amount: item.quantity * item.price
      })),
      totalAmount: saleData.totalAmount,
      paymentType: saleData.paymentType, // 0 - naqd, 1 - plastik
      timestamp: new Date().toISOString()
    };
    
    // OFD ga yuborish
    const response = await axios.post(
      `${this.ofdUrl}/fiscal/receipt`,
      fiscalData,
      {
        headers: {
          'X-Api-Key': process.env.OFD_API_KEY
        }
      }
    );
    
    // Fiskal ma'lumotlarni saqlash
    await db.fiscalReceipts.create({
      receiptId: response.data.fiscalId,
      qrCode: response.data.qrCode,
      fiscalSign: response.data.fiscalSign,
      saleId: saleData.id,
      sentAt: new Date()
    });
    
    return {
      fiscalId: response.data.fiscalId,
      qrCode: response.data.qrCode,
      fiscalSign: response.data.fiscalSign
    };
  }
}
```

---

## 8. TASHQI API INTEGRATSIYALARI

### 8.1 RESTful API standartlari

```typescript
// API versioning
const API_VERSION = 'v1';
const BASE_URL = `/api/${API_VERSION}`;

// Standard API response format
interface APIResponse<T = any> {
  success: boolean;
  data?: T;
  error?: {
    code: string;
    message: string;
    details?: any;
  };
  meta?: {
    timestamp: string;
    requestId: string;
    version: string;
  };
}

// API endpoints
const API_ENDPOINTS = {
  // Ticket operations
  createTicket: `${BASE_URL}/tickets`,
  getTicket: `${BASE_URL}/tickets/:id`,
  cancelTicket: `${BASE_URL}/tickets/:id/cancel`,
  
  // Payment operations
  createPayment: `${BASE_URL}/payments`,
  verifyPayment: `${BASE_URL}/payments/:id/verify`,
  
  // Reporting
  getDailyReport: `${BASE_URL}/reports/daily`,
  getCustomReport: `${BASE_URL}/reports/custom`,
  
  // Webhooks
  paymentCallback: `${BASE_URL}/webhooks/payment`,
  smsCallback: `${BASE_URL}/webhooks/sms`
};
```

### 8.2 Webhook mexanizmi

```typescript
// Webhook handler
class WebhookService {
  private handlers: Map<string, WebhookHandler> = new Map();
  
  register(event: string, handler: WebhookHandler): void {
    this.handlers.set(event, handler);
  }
  
  async handle(event: string, data: any, signature: string): Promise<any> {
    // 1. Verify signature
    if (!this.verifySignature(data, signature)) {
      throw new Error('Invalid webhook signature');
    }
    
    // 2. Check idempotency
    const idempotencyKey = data.idempotencyKey;
    if (await this.isProcessed(idempotencyKey)) {
      return await this.getProcessedResult(idempotencyKey);
    }
    
    // 3. Get handler
    const handler = this.handlers.get(event);
    if (!handler) {
      throw new Error(`No handler for event: ${event}`);
    }
    
    // 4. Process webhook
    const result = await handler(data);
    
    // 5. Mark as processed
    await this.markProcessed(idempotencyKey, result);
    
    return result;
  }
  
  private verifySignature(data: any, signature: string): boolean {
    const secretKey = process.env.WEBHOOK_SECRET;
    const expectedSignature = crypto
      .createHmac('sha256', secretKey)
      .update(JSON.stringify(data))
      .digest('hex');
    
    return signature === expectedSignature;
  }
}

// Webhook retry mechanism
class WebhookRetryService {
  async retryFailedWebhooks(): Promise<void> {
    const failedWebhooks = await db.webhooks.find({
      status: 'failed',
      retryCount: { $lt: 5 }
    });
    
    for (const webhook of failedWebhooks) {
      try {
        await this.sendWebhook(webhook);
        
        await db.webhooks.updateOne(
          { _id: webhook._id },
          { status: 'success', completedAt: new Date() }
        );
      } catch (error) {
        await db.webhooks.updateOne(
          { _id: webhook._id },
          { 
            $inc: { retryCount: 1 },
            lastError: error.message,
            lastRetryAt: new Date()
          }
        );
      }
    }
  }
  
  private async sendWebhook(webhook: Webhook): Promise<void> {
    const delay = Math.pow(2, webhook.retryCount) * 1000; // Exponential backoff
    await new Promise(resolve => setTimeout(resolve, delay));
    
    await axios.post(webhook.url, webhook.data, {
      headers: webhook.headers,
      timeout: 30000
    });
  }
}
```

---

## 9. XAVFSIZLIK VA AUTENTIFIKATSIYA

### 9.1 API Key management

```typescript
// API Key service
class APIKeyService {
  async generateAPIKey(userId: string, scope: string[]): Promise<APIKey> {
    const apiKey = crypto.randomBytes(32).toString('hex');
    const hashedKey = await bcrypt.hash(apiKey, 10);
    
    const key = await db.apiKeys.create({
      userId,
      keyHash: hashedKey,
      scope,
      createdAt: new Date(),
      expiresAt: new Date(Date.now() + 365 * 24 * 60 * 60 * 1000) // 1 year
    });
    
    return {
      id: key._id,
      apiKey: apiKey, // Return only once
      scope: scope
    };
  }
  
  async validateAPIKey(apiKey: string): Promise<boolean> {
    const keys = await db.apiKeys.find({ isActive: true });
    
    for (const key of keys) {
      const isValid = await bcrypt.compare(apiKey, key.keyHash);
      if (isValid && new Date() < key.expiresAt) {
        return true;
      }
    }
    
    return false;
  }
}

// Rate limiting
class RateLimiter {
  private redis: RedisClient;
  
  async checkLimit(apiKey: string, endpoint: string): Promise<boolean> {
    const key = `ratelimit:${apiKey}:${endpoint}`;
    const limit = 100; // 100 requests
    const window = 60; // per minute
    
    const current = await this.redis.incr(key);
    
    if (current === 1) {
      await this.redis.expire(key, window);
    }
    
    return current <= limit;
  }
}
```

### 9.2 Data encryption

```typescript
// Encryption service
class EncryptionService {
  private algorithm = 'aes-256-gcm';
  private key = Buffer.from(process.env.ENCRYPTION_KEY, 'hex');
  
  encrypt(data: string): EncryptedData {
    const iv = crypto.randomBytes(16);
    const cipher = crypto.createCipheriv(this.algorithm, this.key, iv);
    
    let encrypted = cipher.update(data, 'utf8', 'hex');
    encrypted += cipher.final('hex');
    
    const authTag = cipher.getAuthTag();
    
    return {
      iv: iv.toString('hex'),
      encryptedData: encrypted,
      authTag: authTag.toString('hex')
    };
  }
  
  decrypt(encryptedData: EncryptedData): string {
    const decipher = crypto.createDecipheriv(
      this.algorithm,
      this.key,
      Buffer.from(encryptedData.iv, 'hex')
    );
    
    decipher.setAuthTag(Buffer.from(encryptedData.authTag, 'hex'));
    
    let decrypted = decipher.update(encryptedData.encryptedData, 'hex', 'utf8');
    decrypted += decipher.final('utf8');
    
    return decrypted;
  }
}
```

---

## 10. XATOLIKLARNI BOSHQARISH

### 10.1 Error handling strategy

```typescript
// Custom error classes
class IntegrationError extends Error {
  constructor(
    public code: string,
    message: string,
    public statusCode: number = 500,
    public retryable: boolean = false
  ) {
    super(message);
    this.name = 'IntegrationError';
  }
}

class PaymentError extends IntegrationError {
  constructor(message: string, public transactionId?: string) {
    super('PAYMENT_ERROR', message, 400, true);
    this.name = 'PaymentError';
  }
}

class ExternalAPIError extends IntegrationError {
  constructor(message: string, public service: string) {
    super('EXTERNAL_API_ERROR', message, 502, true);
    this.name = 'ExternalAPIError';
  }
}

// Global error handler
class ErrorHandler {
  async handle(error: Error, context: any): Promise<void> {
    // Log error
    logger.error({
      error: error.message,
      stack: error.stack,
      context: context
    });
    
    // Send to monitoring
    if (error instanceof IntegrationError && !error.retryable) {
      await this.notifyAdmin(error, context);
    }
    
    // Store in database
    await db.errors.create({
      type: error.name,
      message: error.message,
      stack: error.stack,
      context: context,
      timestamp: new Date()
    });
  }
  
  private async notifyAdmin(error: Error, context: any): Promise<void> {
    const message = `
      🚨 KRITIK XATOLIK - SmartEntry Pro
      
      Xatolik: ${error.message}
      Modul: ${context.module}
      Vaqt: ${new Date().toLocaleString('uz-UZ')}
      
      Tafsilotlar: ${JSON.stringify(context, null, 2)}
    `;
    
    // Send SMS
    await smsService.sendSMS(process.env.ADMIN_PHONE, message);
    
    // Send Email
    await emailService.sendAlert(process.env.ADMIN_EMAIL, error, context);
  }
}
```

### 10.2 Fallback mechanisms

```typescript
// Fallback service
class FallbackService {
  async executeWithFallback<T>(
    primary: () => Promise<T>,
    fallback: () => Promise<T>,
    condition?: (error: Error) => boolean
  ): Promise<T> {
    try {
      return await primary();
    } catch (error) {
      if (condition && !condition(error)) {
        throw error;
      }
      
      logger.warn('Primary service failed, using fallback', { error });
      return await fallback();
    }
  }
}

// Usage example
const smsService = new FallbackService();

const result = await smsService.executeWithFallback(
  // Primary: Eskiz SMS
  async () => await eskizSMS.send(phone, message),
  
  // Fallback: Playmobile SMS
  async () => await playmobileSMS.send(phone, message),
  
  // Condition: use fallback only for network errors
  (error) => error.code === 'ECONNREFUSED'
);
```

---

## 11. TESTING STRATEGIYASI

### 11.1 Unit tests

```typescript
// Payment service tests
describe('PaymentService', () => {
  let paymentService: PaymentService;
  let mockPaymeService: jest.Mocked<PaymeService>;
  
  beforeEach(() => {
    mockPaymeService = {
      createTransaction: jest.fn(),
      verifyTransaction: jest.fn()
    } as any;
    
    paymentService = new PaymentService(mockPaymeService);
  });
  
  describe('createPayment', () => {
    it('should create payment successfully', async () => {
      mockPaymeService.createTransaction.mockResolvedValue({
        transactionId: 'txn_123',
        status: 'pending'
      });
      
      const result = await paymentService.createPayment({
        amount: 50000,
        orderId: 'order_123'
      });
      
      expect(result.transactionId).toBe('txn_123');
      expect(mockPaymeService.createTransaction).toHaveBeenCalledTimes(1);
    });
    
    it('should handle payment errors', async () => {
      mockPaymeService.createTransaction.mockRejectedValue(
        new Error('Payment gateway error')
      );
      
      await expect(
        paymentService.createPayment({ amount: 50000, orderId: 'order_123' })
      ).rejects.toThrow('Payment gateway error');
    });
  });
});
```

### 11.2 Integration tests

```typescript
// Integration test
describe('Payment Integration', () => {
  it('should complete full payment flow', async () => {
    // 1. Create order
    const order = await request(app)
      .post('/api/v1/orders')
      .send({
        items: [{ ticketType: 'adult', quantity: 2, price: 25000 }]
      })
      .expect(201);
    
    // 2. Initiate payment
    const payment = await request(app)
      .post('/api/v1/payments')
      .send({
        orderId: order.body.data.id,
        amount: 50000,
        provider: 'payme'
      })
      .expect(200);
    
    // 3. Simulate webhook callback
    const callback = await request(app)
      .post('/api/v1/webhooks/payment')
      .send({
        method: 'PerformTransaction',
        transaction_id: payment.body.data.transactionId,
        status: 'success'
      })
      .set('X-Signature', generateSignature())
      .expect(200);
    
    // 4. Verify order status
    const updatedOrder = await request(app)
      .get(`/api/v1/orders/${order.body.data.id}`)
      .expect(200);
    
    expect(updatedOrder.body.data.status).toBe('paid');
  });
});
```

---

## 12. DEPLOYMENT VA MONITORING

### 12.1 Environment variables

```bash
# .env.production
NODE_ENV=production

# Database
DATABASE_URL=postgresql://user:pass@localhost:5432/smartentry
REDIS_URL=redis://localhost:6379

# Payme
PAYME_API_URL=https://checkout.paycom.uz/api
PAYME_MERCHANT_ID=your_merchant_id
PAYME_SECRET_KEY=your_secret_key

# Click
CLICK_API_URL=https://api.click.uz/v2
CLICK_MERCHANT_ID=your_merchant_id
CLICK_SERVICE_ID=your_service_id
CLICK_SECRET_KEY=your_secret_key

# SMS Services
ESKIZ_EMAIL=your_email
ESKIZ_PASSWORD=your_password

# Email
SMTP_HOST=smtp.gmail.com
SMTP_PORT=587
SMTP_USER=noreply@smartentry.uz
SMTP_PASSWORD=your_password

# Security
ENCRYPTION_KEY=your_256_bit_key_in_hex
WEBHOOK_SECRET=your_webhook_secret
JWT_SECRET=your_jwt_secret

# Monitoring
SENTRY_DSN=your_sentry_dsn
```

### 12.2 Monitoring va logging

```typescript
// Winston logger configuration
const logger = winston.createLogger({
  level: 'info',
  format: winston.format.combine(
    winston.format.timestamp(),
    winston.format.errors({ stack: true }),
    winston.format.json()
  ),
  defaultMeta: { service: 'smartentry-integration' },
  transports: [
    new winston.transports.File({ filename: 'error.log', level: 'error' }),
    new winston.transports.File({ filename: 'combined.log' }),
    new winston.transports.Console({
      format: winston.format.combine(
        winston.format.colorize(),
        winston.format.simple()
      )
    })
  ]
});

// Prometheus metrics
const httpRequestDuration = new promClient.Histogram({
  name: 'http_request_duration_seconds',
  help: 'Duration of HTTP requests in seconds',
  labelNames: ['method', 'route', 'status_code']
});

const paymentSuccessCounter = new promClient.Counter({
  name: 'payment_success_total',
  help: 'Total number of successful payments',
  labelNames: ['provider']
});

const paymentFailureCounter = new promClient.Counter({
  name: 'payment_failure_total',
  help: 'Total number of failed payments',
  labelNames: ['provider', 'error_code']
});
```

### 12.3 Health checks

```typescript
// Health check endpoint
app.get('/health', async (req, res) => {
  const health = {
    status: 'ok',
    timestamp: new Date().toISOString(),
    services: {
      database: await checkDatabaseHealth(),
      redis: await checkRedisHealth(),
      payme: await checkPaymeHealth(),
      click: await checkClickHealth(),
      sms: await checkSMSHealth()
    }
  };
  
  const allHealthy = Object.values(health.services).every(s => s.status === 'ok');
  
  res.status(allHealthy ? 200 : 503).json(health);
});

async function checkDatabaseHealth(): Promise<HealthCheckResult> {
  try {
    await db.raw('SELECT 1');
    return { status: 'ok', latency: Date.now() };
  } catch (error) {
    return { status: 'error', error: error.message };
  }
}
```

---

## 13. XULOSA VA KO'RIB CHIQISH

### 13.1 Asosiy natijalар

Ushbu RFC SmartEntry Pro tizimining integratsiya arxitekturasini to'liq qamrab oladi:

✅ **To'lov tizimlari** - Payme, Click, Uzcard bilan to'liq integratsiya  
✅ **Buxgalteriya** - 1C va SAP bilan avtomatik sinxronizatsiya  
✅ **Bildirishnomalar** - SMS va Email xizmatlar  
✅ **Fiskal** - OFD integratsiya va chek chiqarish  
✅ **Xavfsizlik** - Encryption, API keys, rate limiting  
✅ **Monitoring** - Logging, metrics, health checks  
✅ **Testing** - Unit va integration testlar

### 13.2 Ko'rib chiqish savollari

> [!IMPORTANT]
> Quyidagi savollar jamoadan javob kutadi:

1. ❓ **To'lov provayderlari prioriteti** to'g'rimi? (Payme > Click > Uzcard)
2. ❓ **Retry strategiyasi** - 3 marta, exponential backoff yetarlimi?
3. ❓ **Rate limiting** - 100 req/min har bir API key uchun optimalmı?
4. ❓ **Webhook timeout** - 30 soniya yetarlimi?
5. ❓ **Encryption algorithm** - AES-256-GCM to'g'ri tanlovmi?

### 13.3 Keyingi qadamlar

- [ ] Jamoa bilan ko'rib chiqish (Review)
- [ ] Савolларга javoblar olish
- [ ] RFC ni tasdiqlash (Approve)
- [ ] Implementation boshlash
- [ ] Testing va QA
- [ ] Production deployment

### 13.4 Manba va havola

| Resurs | URL |
|--------|-----|
| Payme Docs | https://developer.help.paycom.uz/ |
| Click Docs | https://docs.click.uz/ |
| Uzcard Docs | https://developer.uzcard.uz/ |
| 1C Integration | https://1c-integration.ru/ |
| OFD API | https://ofd.soliq.uz/docs |

---

## ILOVA

### A. API Response kodları

| Code | Description | Action |
|------|-------------|--------|
| 200 | Success | - |
| 201 | Created | Resurs yaratildi |
| 400 | Bad Request | Xato parametrlar |
| 401 | Unauthorized | Autentifikatsiya kerak |
| 403 | Forbidden | Ruxsat yo'q |
| 404 | Not Found | Resurs topilmadi |
| 429 | Too Many Requests | Rate limit oshib ketdi |
| 500 | Internal Server Error | Server xatosi |
| 502 | Bad Gateway | Tashqi service xatosi |
| 503 | Service Unavailable | Service ishlamayapti |

### B. Webhook signature verification

```python
# Python example for webhook signature verification
import hmac
import hashlib
import json

def verify_webhook_signature(payload: dict, signature: str, secret: str) -> bool:
    payload_json = json.dumps(payload, separators=(',', ':'))
    expected_signature = hmac.new(
        secret.encode('utf-8'),
        payload_json.encode('utf-8'),
        hashlib.sha256
    ).hexdigest()
    
    return hmac.compare_digest(expected_signature, signature)
```

---

**© 2025 MBOS UNION XK. Barcha huquqlar himoyalangan.**

**RFC Status:** 🟡 DRAFT - Review kutilmoqda
