# SMARTENTRY PRO - RFC-011: INTEGRATION & API GATEWAY SYSTEM

**RFC Number:** RFC-011  
**Title:** Integration, API Gateway, and External Systems  
**Version:** 1.0  
**Date:** 2025-01-16  
**Status:** Draft  
**Authors:** Mbos-Union Integration Team  

---

## TABLE OF CONTENTS

1. [OVERVIEW](#1-overview)
2. [TECHNICAL STACK](#2-technical-stack)
3. [INTEGRATION ARCHITECTURE](#3-integration-architecture)
4. [PAYMENT GATEWAY INTEGRATION FLOW](#4-payment-gateway-integration-flow)
5. [ACCOUNTING SYSTEM INTEGRATION FLOW](#5-accounting-system-integration-flow)
6. [SMS PROVIDER INTEGRATION FLOW](#6-sms-provider-integration-flow)
7. [EMAIL SERVICE INTEGRATION FLOW](#7-email-service-integration-flow)
8. [WEBHOOK SYSTEM FLOW](#8-webhook-system-flow)
9. [API SPECIFICATIONS](#9-api-specifications)
10. [DATABASE SCHEMA](#10-database-schema)
11. [IMPLEMENTATION](#11-implementation)
12. [DEPLOYMENT](#12-deployment)

---

## 1. OVERVIEW

### 1.1 Purpose

SmartEntry Pro tizimini tashqi tizimlar bilan integratsiya qilish, API Gateway yaratish va webhook tizimini ta'minlash.

### 1.2 Scope

- **Payment Gateways**: Payme, Click, Uzcard, HUMO integratsiyasi
- **Accounting Systems**: 1C, SAP, Tafakkur integratsiyasi
- **SMS Providers**: Eskiz, Playmobile, SMS.uz integratsiyasi
- **Email Services**: SMTP, SendGrid, AWS SES
- **Government Systems**: Soliq, INPS integratsiyasi
- **Webhook System**: Event-based notifications
- **API Gateway**: Centralized API management
- **Third-party APIs**: External service integrations

### 1.3 Integration Goals

- ✅ Seamless external system integration
- ✅ Real-time payment processing
- ✅ Automated accounting sync
- ✅ Reliable notification delivery
- ✅ Webhook event system
- ✅ API rate limiting & throttling
- ✅ Retry mechanism for failures
- ✅ Complete audit trail

### 1.4 Integration Types

```yaml
Synchronous Integration:
  - Payment processing
  - Real-time data validation
  - Immediate response required
  - REST API calls
  - Direct database queries

Asynchronous Integration:
  - Accounting data sync
  - Email notifications
  - SMS sending
  - Report generation
  - Batch processing
  - Queue-based processing

Event-Driven Integration:
  - Webhook notifications
  - Real-time updates
  - Microservices communication
  - Message queues
  - Pub/Sub patterns

File-Based Integration:
  - Bulk data import/export
  - CSV/Excel processing
  - FTP/SFTP transfers
  - Scheduled batch jobs
```

---

## 2. TECHNICAL STACK

```yaml
API Gateway: Kong / AWS API Gateway
Message Queue: 
  - RabbitMQ (message broker)
  - Apache Kafka (event streaming)
  - Bull Queue (Redis-based)
Cache: Redis (API responses, rate limiting)
Integration Framework: NestJS + TypeScript
HTTP Client: Axios with retry logic
Payment SDKs:
  - Payme SDK
  - Click SDK
  - Uzcard SDK
SMS SDKs:
  - Eskiz API
  - Playmobile API
Email:
  - Nodemailer
  - SendGrid API
  - AWS SES
Webhook Processing: Event-driven architecture
API Documentation: Swagger/OpenAPI 3.0
Monitoring: 
  - Prometheus (metrics)
  - Grafana (visualization)
  - Sentry (error tracking)
Security:
  - API Key authentication
  - OAuth 2.0
  - JWT tokens
  - IP whitelisting
```

**Integration Architecture:**

```
┌─────────────────────────────────────────┐
│       SmartEntry Pro Core System        │
│  ┌────────────────────────────────┐    │
│  │  Business Logic Layer          │    │
│  │  - Ticket Service              │    │
│  │  - Payment Service             │    │
│  │  - User Service                │    │
│  └────────────────────────────────┘    │
└─────────────────────────────────────────┘
              ↓
┌─────────────────────────────────────────┐
│       Integration Layer                 │
│  ┌────────────────────────────────┐    │
│  │  API Gateway (Kong)            │    │
│  │  - Rate Limiting               │    │
│  │  - Authentication              │    │
│  │  - Load Balancing              │    │
│  └────────────────────────────────┘    │
│  ┌────────────────────────────────┐    │
│  │  Message Queue (RabbitMQ)      │    │
│  │  - Async processing            │    │
│  │  - Event distribution          │    │
│  └────────────────────────────────┘    │
│  ┌────────────────────────────────┐    │
│  │  Integration Services          │    │
│  │  - Payment Gateway Service     │    │
│  │  - SMS Service                 │    │
│  │  - Email Service               │    │
│  │  - Accounting Service          │    │
│  │  - Webhook Service             │    │
│  └────────────────────────────────┘    │
└─────────────────────────────────────────┘
              ↓
┌─────────────────────────────────────────┐
│       External Systems                  │
│  ┌──────────┐  ┌──────────┐           │
│  │  Payme   │  │  Click   │           │
│  └──────────┘  └──────────┘           │
│  ┌──────────┐  ┌──────────┐           │
│  │  Eskiz   │  │   1C     │           │
│  └──────────┘  └──────────┘           │
│  ┌──────────┐  ┌──────────┐           │
│  │  Soliq   │  │  SMTP    │           │
│  └──────────┘  └──────────┘           │
└─────────────────────────────────────────┘
```

---

## 3. INTEGRATION ARCHITECTURE

### 3.1 Integration Patterns

```yaml
Request-Reply Pattern:
  Use Case: Payment processing, data validation
  Flow: Client → API → External System → Response
  Timeout: 30 seconds
  Retry: 3 attempts

Fire-and-Forget Pattern:
  Use Case: SMS sending, email notifications
  Flow: Client → Queue → Worker → External System
  Timeout: 5 minutes
  Retry: 5 attempts with exponential backoff

Publish-Subscribe Pattern:
  Use Case: Event broadcasting, webhooks
  Flow: Event Publisher → Message Broker → Subscribers
  Guaranteed Delivery: Yes
  
Batch Processing Pattern:
  Use Case: Accounting sync, bulk operations
  Flow: Scheduler → Batch Job → Process → External System
  Schedule: Daily/Hourly
  Chunk Size: 1000 records
```

### 3.2 Error Handling Strategy

```yaml
Immediate Retry:
  - Network timeout
  - 5xx server errors
  - Attempts: 3
  - Delay: 1s, 2s, 4s

Delayed Retry:
  - Rate limit exceeded
  - Service unavailable
  - Attempts: 5
  - Delay: Exponential backoff

Dead Letter Queue:
  - Max retries exceeded
  - Permanent failures
  - Manual intervention required
  - Alerting: Email + SMS

Circuit Breaker:
  - Consecutive failures: 5
  - Open duration: 60s
  - Half-open test: 1 request
```

---

## 4. PAYMENT GATEWAY INTEGRATION FLOW

### 4.1 To'lov tizimlari bilan integratsiya

```
[User selects payment method]
    ↓
[Determine Payment Gateway]:
    ├── Payme
    ├── Click
    ├── Uzcard
    └── Cash
    ↓
IF (Cash):
    └── Direct payment processing
        └── Record transaction
        └── Issue receipt
        └── END

IF (Card/Online payment):
    ↓
    [Create Payment Request]
        ↓
        [Generate unique order ID]
            - Format: ORD-{timestamp}-{random}
            - Example: ORD-20250116-ABC123
        ↓
        [Save payment intent to database]:
            - Order ID
            - Amount
            - User ID
            - Gateway type
            - Status: PENDING
            - Created at
            - Expires at (15 minutes)
        ↓
        [Call Payment Gateway API]
            ↓
            [Prepare request data]:
                {
                  "amount": 500000,
                  "orderId": "ORD-20250116-ABC123",
                  "returnUrl": "https://smartentry.uz/payment/callback",
                  "description": "Ticket purchase",
                  "merchant": "SmartEntry"
                }
            ↓
            [Send HTTP POST request]:
                - URL: {gateway_url}/api/create
                - Headers: 
                    - Authorization: Bearer {api_key}
                    - Content-Type: application/json
                - Body: JSON payload
                - Timeout: 30 seconds
            ↓
            [Handle Response]:
                ↓
                SUCCESS (200 OK):
                    {
                      "success": true,
                      "paymentUrl": "https://payme.uz/pay/abc123",
                      "transactionId": "TXN-123456"
                    }
                    ↓
                    [Update payment intent]:
                        - Transaction ID
                        - Payment URL
                        - Status: INITIATED
                    ↓
                    [Redirect user to payment page]
                        └── Open payment URL in browser/webview
                            └── User enters card details
                                └── User confirms payment
                    ↓
                ERROR (4xx/5xx):
                    {
                      "success": false,
                      "error": "INVALID_AMOUNT",
                      "message": "Amount must be positive"
                    }
                    ↓
                    [Update payment intent]:
                        - Status: FAILED
                        - Error message
                    ↓
                    [Show error to user]
                    ↓
                    [Retry mechanism]:
                        IF retries < 3:
                            └── Wait 1-2-4 seconds
                            └── Retry request
                        ELSE:
                            └── Mark as failed
                            └── Alert admin
    ↓
[User completes payment on gateway site]
    ↓
[Payment Gateway processes card]
    ↓
[Gateway redirects user back to SmartEntry]:
    - URL: https://smartentry.uz/payment/callback
    - Query params: ?orderId=XXX&status=success&signature=YYY
    ↓
[Callback Handler receives request]
    ↓
    [Verify callback signature]:
        - Extract signature from request
        - Calculate expected signature:
            hash = HMAC_SHA256(orderId + status + secretKey)
        - Compare signatures
        ↓
        IF signatures don't match:
            └── Reject request (403 Forbidden)
            └── Log security incident
            └── Alert admin
            └── END
    ↓
    [Query payment status from gateway]:
        - API call: GET /api/status/{orderId}
        - Verify with source of truth
        ↓
        [Gateway responds with status]:
            {
              "orderId": "ORD-20250116-ABC123",
              "status": "PAID",
              "amount": 500000,
              "transactionId": "TXN-123456",
              "paidAt": "2025-01-16T10:30:45Z",
              "cardMask": "860006******1234",
              "paymentMethod": "CARD"
            }
    ↓
    [Process payment result]:
        ↓
        IF (status === 'PAID'):
            ↓
            [Update payment intent]:
                - Status: COMPLETED
                - Paid at timestamp
                - Transaction ID
                - Card mask
            ↓
            [Create financial transaction]:
                INSERT INTO transactions (
                    order_id,
                    amount,
                    type,
                    method,
                    status,
                    gateway,
                    transaction_id,
                    paid_at
                )
            ↓
            [Issue ticket(s)]:
                - Generate QR codes
                - Create ticket records
                - Link to payment
                - Send to user
            ↓
            [Send confirmation email]:
                - Payment receipt
                - Ticket details
                - QR codes attached
            ↓
            [Send SMS confirmation]:
                "Payment successful! 500,000 UZS
                 Order: ORD-20250116-ABC123
                 Tickets sent to email."
            ↓
            [Sync with accounting]:
                - Queue accounting sync job
                - Update revenue records
                - Generate invoice
            ↓
            [Update statistics]:
                - Increment sales counter
                - Add to daily revenue
                - Update dashboard
            ↓
            [Webhook notifications]:
                - Notify subscribed services
                - Event: PAYMENT_COMPLETED
            ↓
            [Show success page to user]:
                "✓ Payment Successful!
                 Your tickets have been sent to email."
            ↓
            [END]
        
        ELSE IF (status === 'FAILED'):
            ↓
            [Update payment intent]:
                - Status: FAILED
                - Failed reason
                - Failed at timestamp
            ↓
            [Send failure notification]:
                Email: "Payment failed. Please try again."
                SMS: "Payment failed for order ORD-XXX"
            ↓
            [Show error page]:
                "✗ Payment Failed
                 Reason: {error_message}
                 Please try again or contact support."
            ↓
            [Log failure]:
                - Error details
                - User info
                - Amount
            ↓
            [END]
        
        ELSE IF (status === 'PENDING'):
            ↓
            [Keep checking status]:
                - Poll every 5 seconds
                - Max 3 minutes
                - Show loading to user
            ↓
            IF timeout:
                └── Mark as UNCERTAIN
                └── Manual verification needed
                └── Alert admin
            ↓
            [END]
    ↓
[Reconciliation Job] - Daily at 23:00:
    ↓
    [Fetch all payments from last 24 hours]
    ↓
    [Query gateway for transaction list]
    ↓
    [Compare records]:
        - Match by order ID
        - Verify amounts
        - Check statuses
    ↓
    [Identify discrepancies]:
        ├── Missing in our system
        ├── Missing in gateway
        ├── Status mismatch
        └── Amount mismatch
    ↓
    [Generate reconciliation report]
    ↓
    [Alert finance team if issues found]
    ↓
    [Auto-resolve simple discrepancies]
    ↓
    [Flag complex cases for manual review]
    ↓
    [END]
```

### 4.2 Payment Gateway Providers

```yaml
Payme Integration:
  API URL: https://checkout.paycom.uz/api
  Auth: Merchant ID + Secret Key
  Supported: Cards, Payme wallet
  Commission: 2%
  Settlement: T+1
  Callback: POST webhook
  
  Request Format:
    {
      "method": "receipts.create",
      "params": {
        "amount": 50000000, # in tiyin (1 UZS = 100 tiyin)
        "account": {
          "order_id": "12345"
        }
      }
    }

Click Integration:
  API URL: https://api.click.uz/v2
  Auth: Service ID + Secret Key
  Supported: Cards only
  Commission: 1.5%
  Settlement: T+2
  Callback: GET redirect
  
  Request Format:
    {
      "service_id": 12345,
      "merchant_id": 67890,
      "amount": 500000.00,
      "transaction_param": "ORD-123",
      "return_url": "https://..."
    }

Uzcard Integration:
  API URL: https://test.uzcard.uz/api
  Auth: Terminal ID + Certificate
  Supported: Uzcard, Humo
  Commission: 1%
  Settlement: T+1
  Callback: POST webhook
  
  Request Format:
    {
      "terminal_id": "12345678",
      "amount": "500000.00",
      "currency": "860",
      "order_id": "ORD-123",
      "callback_url": "https://..."
    }
```

### 4.3 Payment Error Codes

```typescript
enum PaymentErrorCode {
  // Gateway Errors
  GATEWAY_UNAVAILABLE = 'GATEWAY_001',
  GATEWAY_TIMEOUT = 'GATEWAY_002',
  INVALID_RESPONSE = 'GATEWAY_003',
  
  // Payment Errors
  INSUFFICIENT_FUNDS = 'PAYMENT_001',
  CARD_EXPIRED = 'PAYMENT_002',
  CARD_BLOCKED = 'PAYMENT_003',
  INVALID_CARD = 'PAYMENT_004',
  DECLINED_BY_BANK = 'PAYMENT_005',
  
  // Validation Errors
  INVALID_AMOUNT = 'VALIDATION_001',
  INVALID_ORDER = 'VALIDATION_002',
  DUPLICATE_ORDER = 'VALIDATION_003',
  
  // Security Errors
  INVALID_SIGNATURE = 'SECURITY_001',
  EXPIRED_REQUEST = 'SECURITY_002',
  IP_NOT_WHITELISTED = 'SECURITY_003',
}
```

---

## 5. ACCOUNTING SYSTEM INTEGRATION FLOW

### 5.1 Buxgalteriya tizimlari bilan integratsiya

```
[Financial Transaction Occurs]:
    - Ticket sale
    - Refund
    - Expense
    - Salary payment
    ↓
[Create Transaction Record in SmartEntry]
    ↓
[Queue for Accounting Sync]:
    - Add to RabbitMQ queue
    - Queue: accounting.sync
    - Priority: Based on amount
    - Retry policy: 5 attempts
    ↓
[Accounting Sync Worker picks job]
    ↓
[Determine Target Accounting System]:
    ├── 1C Enterprise
    ├── SAP
    ├── Tafakkur
    └── Custom system
    ↓
[Prepare Data for Export]:
    ↓
    [Map SmartEntry data to accounting format]:
        
        SmartEntry Transaction:
        {
          "id": "txn-123",
          "type": "SALE",
          "amount": 500000,
          "date": "2025-01-16",
          "ticketType": "VIP",
          "paymentMethod": "CARD",
          "cashier": "Operator 1"
        }
        
        ↓ Transform to ↓
        
        1C Format:
        {
          "ДокументПродажи": {
            "Номер": "txn-123",
            "Дата": "2025-01-16",
            "Сумма": 500000,
            "Контрагент": "Покупатель",
            "ФормаОплаты": "Безналичный",
            "СтатьяДоходов": "Продажа билетов",
            "Товары": [
              {
                "Наименование": "Билет VIP",
                "Количество": 1,
                "Цена": 500000,
                "Сумма": 500000,
                "НДС": 0
              }
            ]
          }
        }
    ↓
    [Validate mapped data]:
        - Required fields present
        - Amounts balance
        - Dates valid
        - References exist
    ↓
[Choose Integration Method]:
    ↓
    ├── API Integration (Modern):
    │   ↓
    │   [Call Accounting System API]:
    │       - POST /api/documents/sales
    │       - Auth: Bearer token / API key
    │       - Content-Type: application/json
    │       - Timeout: 60 seconds
    │   ↓
    │   [Handle API Response]:
    │       ↓
    │       SUCCESS (200 OK):
    │           {
    │             "success": true,
    │             "documentId": "DOC-12345",
    │             "status": "POSTED",
    │             "message": "Document created"
    │           }
    │           ↓
    │           [Update sync status]:
    │               - Status: SYNCED
    │               - External ID: DOC-12345
    │               - Synced at: timestamp
    │           ↓
    │           [Mark as complete]
    │           └── END
    │       ↓
    │       ERROR (4xx/5xx):
    │           {
    │             "success": false,
    │             "error": "DUPLICATE_DOCUMENT",
    │             "message": "Document already exists"
    │           }
    │           ↓
    │           [Handle error]:
    │               - Log error details
    │               - Update sync status: FAILED
    │               - Increment retry counter
    │               ↓
    │               IF retries < max_retries:
    │                   └── Requeue with delay
    │               ELSE:
    │                   └── Move to dead letter queue
    │                   └── Alert finance team
    │           └── END
    │
    └── File-Based Integration (Legacy):
        ↓
        [Generate export file]:
            ↓
            [Choose file format]:
                ├── XML (1C standard)
                ├── DBF (legacy)
                ├── CSV
                └── Excel
            ↓
            [Create file]:
                Filename: SMARTENTRY_SALES_20250116_001.xml
                
                <?xml version="1.0" encoding="UTF-8"?>
                <Документы>
                  <ДокументПродажи>
                    <Номер>txn-123</Номер>
                    <Дата>2025-01-16</Дата>
                    <Сумма>500000</Сумма>
                    <Контрагент>Покупатель</Контрагент>
                    <Товары>
                      <Строка>
                        <Наименование>Билет VIP</Наименование>
                        <Количество>1</Количество>
                        <Цена>500000</Цена>
                      </Строка>
                    </Товары>
                  </ДокументПродажи>
                </Документы>
            ↓
            [Validate XML structure]
            ↓
            [Transfer file]:
                ↓
                [Choose transfer method]:
                    ├── FTP/SFTP:
                    │   - Connect to server
                    │   - Upload file
                    │   - Verify upload
                    │
                    ├── Shared folder:
                    │   - Copy to network drive
                    │   - Set permissions
                    │
                    └── Email:
                        - Attach file
                        - Send to finance team
            ↓
            [Create transfer log]:
                - File name
                - File size
                - Transfer method
                - Transfer time
                - MD5 checksum
            ↓
            [Wait for confirmation]:
                - Polling interval: 5 minutes
                - Max wait: 24 hours
                - Check for response file
            ↓
            [Process confirmation]:
                ↓
                SUCCESS:
                    Response file: SMARTENTRY_SALES_20250116_001.OK
                    ↓
                    [Update sync status]: SYNCED
                    ↓
                    [Archive file]
                    └── END
                
                FAILURE:
                    Response file: SMARTENTRY_SALES_20250116_001.ERR
                    Content: "Error: Invalid date format"
                    ↓
                    [Update sync status]: FAILED
                    ↓
                    [Alert finance team]
                    ↓
                    [Manual intervention required]
                    └── END
    ↓
[Batch Processing] - Daily at 01:00:
    ↓
    [Collect all unsynced transactions]
    ↓
    [Group by type]:
        - Sales
        - Refunds
        - Expenses
    ↓
    [Process each batch]:
        - Max 1000 records per batch
        - Parallel processing
        - Transaction grouping
    ↓
    [Generate summary report]:
        - Total transactions
        - Synced count
        - Failed count
        - Pending count
    ↓
    [Send report to finance team]
    ↓
    [Update dashboard metrics]
    ↓
    [END]

[Reconciliation] - Monthly:
    ↓
    [Export data from SmartEntry]:
        - All transactions for month
        - Group by day/week
    ↓
    [Request data from accounting system]
    ↓
    [Compare records]:
        ├── Match by transaction ID
        ├── Compare amounts
        ├── Check dates
        └── Verify status
    ↓
    [Identify discrepancies]:
        ├── Missing in SmartEntry
        ├── Missing in accounting
        ├── Amount differences
        └── Status conflicts
    ↓
    [Generate reconciliation report]:
        - Summary statistics
        - Detailed differences
        - Resolution suggestions
    ↓
    [Auto-resolve simple cases]
    ↓
    [Escalate complex cases]:
        - Create ticket
        - Assign to finance
        - Track resolution
    ↓
    [Final report]:
        - Approved by finance
        - Signed off
        - Archived
    ↓
    [END]
```

### 5.2 Accounting System Mappings

```yaml
1C Enterprise Mapping:
  Document Types:
    - РеализацияТоваровУслуг (Sales)
    - ВозвратТоваровОтПокупателя (Refund)
    - ПоступлениеНаРасчетныйСчет (Bank receipt)
  
  Field Mapping:
    orderId → Номер
    date → Дата
    amount → Сумма
    customer → Контрагент
    paymentMethod → ФормаОплаты
    ticketType → Номенклатура

SAP Integration:
  Transaction Codes:
    - FB50 (G/L Account Posting)
    - F-28 (Customer Invoice)
    - FB08 (Reversal)
  
  Field Mapping:
    orderId → Document Number
    date → Posting Date
    amount → Amount
    account → G/L Account
    costCenter → Cost Center

Tafakkur System:
  API Endpoints:
    - POST /api/sales/create
    - POST /api/refunds/create
    - GET /api/balance
  
  Field Mapping:
    orderId → hujjat_raqami
    date → sana
    amount → summa
    ticketType → tovar_turi
```

---

## 6. SMS PROVIDER INTEGRATION FLOW

### 6.1 SMS yuborish jarayoni

```
[SMS Send Request]
    ├── Source:
    │   ├── Payment confirmation
    │   ├── Ticket delivery
    │   ├── Security alert
    │   ├── Marketing campaign
    │   └── System notification
    ↓
[Validate SMS Request]:
    - Phone number format (+998XXXXXXXXX)
    - Message length (< 160 chars)
    - Required fields present
    - User consent verified
    ↓
[Create SMS Record]:
    INSERT INTO sms_messages (
        phone,
        message,
        type,
        priority,
        status,
        created_at
    )
    ↓
[Determine Priority]:
    ├── CRITICAL (OTP, security): Send immediately
    ├── HIGH (payment, booking): Send within 1 min
    ├── NORMAL (notifications): Queue for batch
    └── LOW (marketing): Send in off-peak hours
    ↓
[Select SMS Provider]:
    ↓
    [Load balancing strategy]:
        ├── Round-robin
        ├── Least cost
        ├── Best delivery rate
        └── Fallback cascade
    ↓
    [Available providers]:
        ├── Eskiz.uz (Primary)
        │   - Cost: 50 UZS/SMS
        │   - Delivery rate: 98%
        │   - Speed: 3-5 seconds
        │
        ├── Playmobile (Secondary)
        │   - Cost: 45 UZS/SMS
        │   - Delivery rate: 95%
        │   - Speed: 5-10 seconds
        │
        └── SMS.uz (Backup)
            - Cost: 60 UZS/SMS
            - Delivery rate: 97%
            - Speed: 10-15 seconds
    ↓
[Prepare SMS Payload]:
    {
      "messages": [
        {
          "recipient": "998901234567",
          "message-id": "sms-abc123",
          "sms": {
            "originator": "SmartEntry",
            "content": {
              "text": "Your payment of 500,000 UZS is successful. Order: ORD-123"
            }
          },
          "callback-url": "https://smartentry.uz/api/sms/callback"
        }
      ]
    }
    ↓
[Send to Provider API]:
    ↓
    [HTTP POST Request]:
        URL: https://api.eskiz.uz/v1/message/sms/send
        Headers:
            - Authorization: Bearer {api_token}
            - Content-Type: application/json
        Body: JSON payload
        Timeout: 10 seconds
    ↓
    [Handle Response]:
        ↓
        SUCCESS (200 OK):
            {
              "status": "success",
              "message_id": "MSG-789456",
              "balance": "50000",
              "cost": "50"
            }
            ↓
            [Update SMS record]:
                - Status: SENT
                - Provider message ID
                - Cost
                - Sent at timestamp
            ↓
            [Wait for delivery report]
            └── Monitor callback endpoint
        ↓
        ERROR (4xx/5xx):
            {
              "status": "error",
              "code": "INSUFFICIENT_BALANCE",
              "message": "Not enough balance"
            }
            ↓
            [Error handling]:
                ↓
                IF (INSUFFICIENT_BALANCE):
                    ├── Alert admin immediately
                    ├── Switch to backup provider
                    └── Retry with new provider
                
                ELSE IF (RATE_LIMIT_EXCEEDED):
                    ├── Wait for rate limit reset
                    ├── Queue for later
                    └── Retry after cooldown
                
                ELSE IF (INVALID_PHONE):
                    ├── Update SMS status: INVALID
                    ├── Log invalid number
                    └── No retry
                
                ELSE:
                    ├── Update SMS status: FAILED
                    ├── Log error
                    └── Retry with exponential backoff
                        - Attempt 1: 10 seconds
                        - Attempt 2: 30 seconds
                        - Attempt 3: 60 seconds
                        - Max attempts: 3
    ↓
[Delivery Status Webhook]:
    ↓
    [Provider sends delivery report]:
        POST /api/sms/callback
        {
          "message_id": "MSG-789456",
          "status": "DELIVERED",
          "delivered_at": "2025-01-16T10:30:52Z",
          "recipient": "998901234567"
        }
    ↓
    [Verify webhook signature]:
        - Extract signature from header
        - Calculate expected signature
        - Compare and validate
    ↓
    [Update SMS record]:
        - Status: DELIVERED / FAILED
        - Delivered at timestamp
        - Delivery attempts
        - Final status
    ↓
    [Track delivery metrics]:
        - Delivery rate by provider
        - Average delivery time
        - Cost analysis
        - Failed reasons
    ↓
    [Trigger follow-up actions]:
        IF (FAILED after all retries):
            ├── Send email as fallback
            ├── Log for manual follow-up
            └── Alert user via app notification
    ↓
    [END]

[Bulk SMS Campaign] - For marketing:
    ↓
    [Validate campaign]:
        - Recipients list
        - Consent verification
        - Time restrictions (9AM-9PM)
        - Frequency limits
    ↓
    [Split into batches]:
        - Batch size: 100 SMS
        - Rate limit: 10 SMS/second
        - Total time estimate
    ↓
    [Process each batch]:
        ↓
        FOR EACH recipient:
            ├── Check opt-out list
            ├── Personalize message
            ├── Add to queue
            └── Rate limit control
    ↓
    [Monitor campaign]:
        - Sent count
        - Delivered count
        - Failed count
        - Unsubscribed count
    ↓
    [Generate campaign report]:
        - Total sent
        - Delivery rate
        - Total cost
        - ROI metrics
    ↓
    [END]

[SMS Template System]:
    ↓
    [Pre-defined templates]:
        
        PAYMENT_SUCCESS:
            "Payment successful! {amount} UZS. Order: {orderId}"
        
        TICKET_DELIVERED:
            "Your ticket is ready! QR code: {qrCode}. Valid until: {expiryDate}"
        
        OTP_CODE:
            "Your verification code: {code}. Valid for 5 minutes."
        
        SECURITY_ALERT:
            "Security alert: Login from new device. If not you, contact support."
        
        BOOKING_REMINDER:
            "Reminder: Your booking for {date} at {time}. See you soon!"
    ↓
    [Template rendering]:
        - Load template
        - Replace variables
        - Apply formatting
        - Validate length
    ↓
    [Send processed message]
    ↓
    [END]
```

### 6.2 SMS Provider Configuration

```yaml
Eskiz.uz:
  API URL: https://api.eskiz.uz/v1
  Authentication: Bearer token
  Rate Limit: 100 SMS/minute
  Message Length: 160 chars (GSM-7)
  Cost: 50 UZS per SMS
  Features:
    - Delivery reports
    - Unicode support
    - Scheduled sending
    - Multiple originator IDs
  
  Error Codes:
    - 401: Invalid token
    - 402: Insufficient balance
    - 429: Rate limit exceeded
    - 400: Invalid phone number

Playmobile:
  API URL: https://send.playmobile.uz/api
  Authentication: API Key
  Rate Limit: 200 SMS/minute
  Message Length: 160 chars
  Cost: 45 UZS per SMS
  Features:
    - Bulk sending
    - Templates
    - Scheduling
    - Analytics
  
  Error Codes:
    - E001: Authentication failed
    - E002: Low balance
    - E003: Invalid format
    - E004: Blocked number

SMS.uz:
  API URL: https://api.sms.uz/v2
  Authentication: Login + Password
  Rate Limit: 50 SMS/minute
  Message Length: 160 chars
  Cost: 60 UZS per SMS
  Features:
    - Reliable delivery
    - High priority channel
    - 24/7 support
  
  Error Codes:
    - 1: Success
    - 2: Incorrect login
    - 3: Insufficient credits
    - 4: IP not allowed
```

---

## 7. EMAIL SERVICE INTEGRATION FLOW

### 7.1 Email yuborish jarayoni

```
[Email Send Request]
    ├── Trigger:
    │   ├── Payment receipt
    │   ├── Ticket delivery
    │   ├── Password reset
    │   ├── Monthly report
    │   └── Marketing newsletter
    ↓
[Create Email Record]:
    INSERT INTO emails (
        recipient,
        subject,
        template,
        data,
        priority,
        status
    )
    ↓
[Select Email Template]:
    ↓
    [Available templates]:
        ├── payment-receipt.html
        ├── ticket-delivery.html
        ├── password-reset.html
        ├── monthly-report.html
        └── newsletter.html
    ↓
    [Load template from database/file]
    ↓
    [Render template with data]:
        Template: payment-receipt.html
        
        Data:
        {
          "customerName": "Aziz Rahimov",
          "orderId": "ORD-123",
          "amount": 500000,
          "date": "2025-01-16",
          "items": [
            {
              "name": "VIP Ticket",
              "quantity": 1,
              "price": 500000
            }
          ],
          "qrCode": "data:image/png;base64,..."
        }
        
        ↓ Render ↓
        
        HTML Output:
        <!DOCTYPE html>
        <html>
        <head>
          <style>
            .receipt { font-family: Arial; }
            .total { font-weight: bold; }
          </style>
        </head>
        <body>
          <div class="receipt">
            <h1>Payment Receipt</h1>
            <p>Dear Aziz Rahimov,</p>
            <p>Thank you for your payment!</p>
            
            <table>
              <tr>
                <th>Item</th>
                <th>Quantity</th>
                <th>Price</th>
              </tr>
              <tr>
                <td>VIP Ticket</td>
                <td>1</td>
                <td>500,000 UZS</td>
              </tr>
            </table>
            
            <p class="total">Total: 500,000 UZS</p>
            
            <img src="cid:qrcode" alt="QR Code"/>
            
            <p>Order ID: ORD-123</p>
          </div>
        </body>
        </html>
    ↓
[Prepare Email Payload]:
    {
      "from": {
        "email": "noreply@smartentry.uz",
        "name": "SmartEntry"
      },
      "to": [
        {
          "email": "customer@email.com",
          "name": "Aziz Rahimov"
        }
      ],
      "subject": "Payment Receipt - Order ORD-123",
      "html": "<html>...</html>",
      "text": "Plain text version...",
      "attachments": [
        {
          "filename": "ticket.pdf",
          "content": "base64_encoded_content",
          "type": "application/pdf"
        },
        {
          "filename": "qrcode.png",
          "content": "base64_qr_image",
          "type": "image/png",
          "disposition": "inline",
          "content_id": "qrcode"
        }
      ],
      "headers": {
        "X-Order-ID": "ORD-123",
        "X-Priority": "1"
      }
    }
    ↓
[Select Email Service]:
    ↓
    [Provider selection logic]:
        IF (transactional email):
            ├── Use: SendGrid / AWS SES
            └── Reason: High deliverability
        
        ELSE IF (marketing email):
            ├── Use: Mailchimp / SendGrid
            └── Reason: Better analytics
        
        ELSE IF (bulk email):
            ├── Use: AWS SES
            └── Reason: Cost effective
        
        ELSE:
            └── Use: SMTP (fallback)
    ↓
[Send via Selected Provider]:
    ↓
    OPTION 1: SendGrid API
        ↓
        [HTTP POST Request]:
            URL: https://api.sendgrid.com/v3/mail/send
            Headers:
                - Authorization: Bearer {api_key}
                - Content-Type: application/json
            Body: JSON payload (see above)
            Timeout: 30 seconds
        ↓
        [Handle Response]:
            ↓
            SUCCESS (202 Accepted):
                {
                  "success": true,
                  "message_id": "MSG-abc123xyz"
                }
                ↓
                [Update email record]:
                    - Status: SENT
                    - Message ID
                    - Sent at timestamp
                ↓
                [Track in analytics]
                └── Wait for delivery webhook
            ↓
            ERROR (4xx/5xx):
                {
                  "errors": [
                    {
                      "message": "Invalid email address",
                      "field": "to",
                      "help": "Check recipient email"
                    }
                  ]
                }
                ↓
                [Handle error]:
                    IF (INVALID_EMAIL):
                        └── Mark as invalid, no retry
                    
                    ELSE IF (RATE_LIMIT):
                        └── Queue for later
                    
                    ELSE:
                        └── Retry with exponential backoff
    ↓
    OPTION 2: AWS SES
        ↓
        [Use AWS SDK]:
            const ses = new AWS.SES({
              region: 'us-east-1',
              credentials: {...}
            });
            
            await ses.sendEmail({
              Source: 'noreply@smartentry.uz',
              Destination: {
                ToAddresses: ['customer@email.com']
              },
              Message: {
                Subject: { Data: 'Payment Receipt' },
                Body: {
                  Html: { Data: htmlContent },
                  Text: { Data: textContent }
                }
              }
            });
        ↓
        [Handle Response]:
            SUCCESS:
                MessageId: "abc123-def456-ghi789"
            ↓
            [Update email record]
            └── Track delivery
    ↓
    OPTION 3: SMTP (Fallback)
        ↓
        [Connect to SMTP server]:
            Host: smtp.gmail.com
            Port: 587 (TLS)
            User: noreply@smartentry.uz
            Pass: app_password
        ↓
        [Send email via nodemailer]:
            await transporter.sendMail({
              from: '"SmartEntry" <noreply@smartentry.uz>',
              to: 'customer@email.com',
              subject: 'Payment Receipt',
              html: htmlContent,
              attachments: [...]
            });
        ↓
        [Handle delivery]
    ↓
[Track Email Events]:
    ↓
    [Webhook from provider]:
        POST /api/email/webhook
        
        Events:
        - delivered
        - opened
        - clicked
        - bounced
        - spam_report
        - unsubscribed
    ↓
    [Process event]:
        {
          "event": "delivered",
          "email": "customer@email.com",
          "message_id": "MSG-abc123",
          "timestamp": 1705395052,
          "sg_event_id": "xyz",
          "response": "250 OK"
        }
    ↓
    [Update email record]:
        - Status: DELIVERED
        - Delivered at
        - Events log
    ↓
    [Update statistics]:
        - Delivery rate
        - Open rate
        - Click rate
        - Bounce rate
    ↓
    [Trigger automation]:
        IF (opened):
            └── Track engagement
        
        IF (bounced):
            └── Mark email as invalid
            └── Remove from future sends
        
        IF (spam_report):
            └── Unsubscribe user
            └── Review email content
    ↓
    [END]

[Email Queue Processing]:
    ↓
    [Priority Queue]:
        - CRITICAL: OTP, password reset (immediate)
        - HIGH: Receipts, confirmations (1 min)
        - NORMAL: Notifications (5 min)
        - LOW: Marketing (off-peak hours)
    ↓
    [Rate Limiting]:
        - SendGrid: 100 emails/second
        - AWS SES: 14 emails/second
        - SMTP: 5 emails/second
    ↓
    [Batch Processing]:
        - Group similar emails
        - Send in batches of 100
        - Respect rate limits
    ↓
    [Monitor queue health]:
        - Queue size
        - Processing rate
        - Error rate
        - Alert if threshold exceeded
    ↓
    [END]
```

### 7.2 Email Templates

```html
<!-- payment-receipt.html -->
<!DOCTYPE html>
<html>
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <style>
    body {
      font-family: 'Helvetica Neue', Arial, sans-serif;
      line-height: 1.6;
      color: #333;
      max-width: 600px;
      margin: 0 auto;
      padding: 20px;
    }
    .header {
      background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
      color: white;
      padding: 30px;
      text-align: center;
      border-radius: 10px 10px 0 0;
    }
    .content {
      background: #ffffff;
      padding: 30px;
      border: 1px solid #e0e0e0;
    }
    .receipt-table {
      width: 100%;
      margin: 20px 0;
      border-collapse: collapse;
    }
    .receipt-table th {
      background: #f5f5f5;
      padding: 12px;
      text-align: left;
      border-bottom: 2px solid #ddd;
    }
    .receipt-table td {
      padding: 12px;
      border-bottom: 1px solid #eee;
    }
    .total {
      font-size: 24px;
      font-weight: bold;
      color: #667eea;
      margin: 20px 0;
      text-align: right;
    }
    .qr-code {
      text-align: center;
      margin: 30px 0;
    }
    .footer {
      text-align: center;
      padding: 20px;
      color: #888;
      font-size: 12px;
    }
    .button {
      display: inline-block;
      padding: 12px 30px;
      background: #667eea;
      color: white;
      text-decoration: none;
      border-radius: 5px;
      margin: 20px 0;
    }
  </style>
</head>
<body>
  <div class="header">
    <h1>✓ Payment Successful</h1>
    <p>Thank you for your purchase!</p>
  </div>
  
  <div class="content">
    <p>Dear {{customerName}},</p>
    
    <p>Your payment has been successfully processed.</p>
    
    <table class="receipt-table">
      <thead>
        <tr>
          <th>Item</th>
          <th>Quantity</th>
          <th>Price</th>
        </tr>
      </thead>
      <tbody>
        {{#each items}}
        <tr>
          <td>{{name}}</td>
          <td>{{quantity}}</td>
          <td>{{price}} UZS</td>
        </tr>
        {{/each}}
      </tbody>
    </table>
    
    <div class="total">
      Total: {{amount}} UZS
    </div>
    
    <p><strong>Order ID:</strong> {{orderId}}</p>
    <p><strong>Date:</strong> {{date}}</p>
    <p><strong>Payment Method:</strong> {{paymentMethod}}</p>
    
    <div class="qr-code">
      <p><strong>Your Ticket QR Code:</strong></p>
      <img src="cid:qrcode" alt="QR Code" width="200" height="200">
      <p>Show this QR code at the entrance</p>
    </div>
    
    <a href="{{ticketUrl}}" class="button">View Ticket Details</a>
    
    <p>If you have any questions, please contact our support team.</p>
  </div>
  
  <div class="footer">
    <p>&copy; 2025 SmartEntry Pro. All rights reserved.</p>
    <p>
      <a href="{{unsubscribeUrl}}">Unsubscribe</a> | 
      <a href="{{privacyUrl}}">Privacy Policy</a>
    </p>
  </div>
</body>
</html>
```

### 7.3 Email Service Configuration

```yaml
SendGrid:
  API URL: https://api.sendgrid.com/v3
  Authentication: API Key
  Rate Limit: 100 emails/second
  Monthly Quota: 100,000 emails
  Features:
    - Email validation
    - Template engine
    - A/B testing
    - Advanced analytics
    - Webhook events
  
  Events:
    - processed
    - delivered
    - opened
    - clicked
    - bounced
    - dropped
    - spam_report
    - unsubscribe

AWS SES:
  Region: us-east-1
  Authentication: IAM credentials
  Rate Limit: 14 emails/second (default)
  Cost: $0.10 per 1000 emails
  Features:
    - High deliverability
    - Cost effective
    - Scalable
    - Configuration sets
    - Dedicated IPs
  
  Bounce Handling:
    - Hard bounce: Remove from list
    - Soft bounce: Retry 3 times
    - Complaint: Unsubscribe immediately

SMTP Fallback:
  Host: smtp.gmail.com
  Port: 587 (TLS) / 465 (SSL)
  Authentication: Username + Password
  Rate Limit: 500 emails/day
  Features:
    - Simple setup
    - No API key needed
    - Universal compatibility
  
  Limitations:
    - Lower throughput
    - Limited analytics
    - Basic functionality
```

---

## 8. WEBHOOK SYSTEM FLOW

### 8.1 Webhook tizimi

```
[Event Occurs in System]:
    ├── Ticket sold
    ├── Payment completed
    ├── User registered
    ├── Refund processed
    └── Report generated
    ↓
[Event Publisher]:
    ↓
    [Create event payload]:
        {
          "event": "ticket.sold",
          "timestamp": "2025-01-16T10:30:45Z",
          "data": {
            "ticketId": "ticket-123",
            "orderId": "ORD-123",
            "customerId": "user-456",
            "amount": 500000,
            "ticketType": "VIP",
            "quantity": 1
          },
          "metadata": {
            "source": "web-app",
            "version": "1.0"
          }
        }
    ↓
    [Find all subscribers for this event type]
    ↓
    [Query webhook subscriptions]:
        SELECT * FROM webhook_subscriptions
        WHERE event_type = 'ticket.sold'
          AND is_active = true
          AND (expires_at IS NULL OR expires_at > NOW())
    ↓
    [For each subscriber]:
        ↓
        [Prepare webhook delivery]:
            {
              "id": "webhook-delivery-abc123",
              "subscription_id": "sub-789",
              "event": "ticket.sold",
              "attempt": 1,
              "max_attempts": 5,
              "payload": {...event_payload},
              "signature": "sha256=abc123...",
              "created_at": "2025-01-16T10:30:46Z"
            }
        ↓
        [Add to delivery queue]:
            - Queue: webhooks.delivery
            - Priority: Based on subscription tier
            - Delay: 0 (immediate) or scheduled
        ↓
    [Webhook Delivery Worker]:
        ↓
        [Pick job from queue]
        ↓
        [Load subscription details]:
            {
              "id": "sub-789",
              "url": "https://partner.com/webhooks/smartentry",
              "secret": "whsec_abc123...",
              "events": ["ticket.sold", "payment.completed"],
              "is_active": true,
              "retry_policy": {
                "max_attempts": 5,
                "backoff": "exponential"
              }
            }
        ↓
        [Generate webhook signature]:
            - Algorithm: HMAC-SHA256
            - Secret: subscription.secret
            - Payload: JSON string of event data
            
            const signature = crypto
              .createHmac('sha256', secret)
              .update(JSON.stringify(payload))
              .digest('hex');
            
            Header: X-SmartEntry-Signature: sha256={signature}
        ↓
        [Send HTTP POST request]:
            URL: subscription.url
            Headers:
                - Content-Type: application/json
                - X-SmartEntry-Event: ticket.sold
                - X-SmartEntry-Signature: sha256=abc123...
                - X-SmartEntry-Delivery-ID: webhook-delivery-abc123
                - X-SmartEntry-Timestamp: 1705395045
                - User-Agent: SmartEntry-Webhooks/1.0
            Body: JSON payload
            Timeout: 10 seconds
        ↓
        [Handle Response]:
            ↓
            SUCCESS (200-299):
                {
                  "received": true,
                  "processed_at": "2025-01-16T10:30:47Z"
                }
                ↓
                [Update delivery record]:
                    - Status: DELIVERED
                    - Response status: 200
                    - Response body
                    - Delivered at
                    - Duration: 150ms
                ↓
                [Update subscription stats]:
                    - Increment successful_deliveries
                    - Update last_delivered_at
                    - Calculate delivery rate
                ↓
                [Log success]
                └── END (Success path)
            ↓
            ERROR (4xx/5xx):
                {
                  "error": "Internal server error",
                  "code": "500"
                }
                ↓
                [Update delivery record]:
                    - Status: FAILED
                    - Response status
                    - Error message
                    - Failed at
                ↓
                [Retry Logic]:
                    ↓
                    IF (attempt < max_attempts):
                        ↓
                        [Calculate backoff delay]:
                            Exponential backoff:
                            - Attempt 1: 60 seconds
                            - Attempt 2: 300 seconds (5 min)
                            - Attempt 3: 900 seconds (15 min)
                            - Attempt 4: 3600 seconds (1 hour)
                            - Attempt 5: 7200 seconds (2 hours)
                        ↓
                        [Requeue with delay]:
                            - Increment attempt counter
                            - Set next_attempt_at
                            - Add to queue
                        ↓
                        [Log retry scheduled]
                        └── Wait for next attempt
                    ↓
                    ELSE (max attempts reached):
                        ↓
                        [Mark as PERMANENTLY_FAILED]
                        ↓
                        [Move to dead letter queue]
                        ↓
                        [Alert subscription owner]:
                            - Email notification
                            - Dashboard alert
                            - Include error details
                        ↓
                        [Update subscription]:
                            - Increment failed_deliveries
                            - Check failure threshold
                            ↓
                            IF (failure_rate > 50% in last 100):
                                └── Auto-disable subscription
                                └── Notify owner
                        ↓
                        [END] (Failed permanently)
            ↓
            TIMEOUT:
                [Treat as 5xx error]
                └── Follow retry logic
            ↓
    [Webhook Management Dashboard]:
        ↓
        [Real-time monitoring]:
            - Active subscriptions
            - Delivery success rate
            - Average response time
            - Failed deliveries
            - Retry queue size
        ↓
        [Subscription health]:
            - Individual subscription stats
            - Recent deliveries
            - Error trends
            - Performance metrics
        ↓
        [Manual actions]:
            - Retry failed delivery
            - Disable subscription
            - Update endpoint URL
            - Rotate secret
            - Test endpoint
        ↓
    [Webhook Testing Tool]:
        ↓
        [Test endpoint]:
            - Send sample payload
            - Validate response
            - Check signature verification
            - Measure response time
        ↓
        [Provide feedback]:
            ✓ Endpoint is reachable
            ✓ Returns 200 OK
            ✓ Response time: 145ms
            ✓ Signature verified correctly
        ↓
        OR
        ✗ Endpoint timeout
        ✗ Invalid signature verification
        ✗ Returns error status
        ↓
    [END]

[Webhook Security]:
    ↓
    [Signature Verification]:
        - Generate HMAC-SHA256 signature
        - Include timestamp to prevent replay
        - Subscriber validates signature
        - Reject if signature invalid
    ↓
    [Replay Attack Prevention]:
        - Include timestamp in payload
        - Reject requests older than 5 minutes
        - Store delivered webhook IDs (1 hour)
        - Reject duplicate deliveries
    ↓
    [Rate Limiting]:
        - Max 1000 webhook deliveries/minute per subscription
        - Throttle if exceeded
        - Alert subscriber
    ↓
    [IP Whitelisting]:
        - Allow only from SmartEntry IPs
        - Subscriber configures firewall
        - Document IP ranges
    ↓
    [Secret Rotation]:
        - Allow secret rotation
        - Support old and new secret for 24h
        - Notify before rotation
    ↓
    [END]
```

### 8.2 Webhook Event Types

```yaml
Ticket Events:
  ticket.sold:
    Description: New ticket purchased
    Payload:
      - ticketId
      - orderId
      - customerId
      - amount
      - ticketType
      - quantity
  
  ticket.refunded:
    Description: Ticket refunded
    Payload:
      - ticketId
      - refundId
      - amount
      - reason
  
  ticket.cancelled:
    Description: Ticket cancelled
    Payload:
      - ticketId
      - reason

Payment Events:
  payment.completed:
    Description: Payment successfully processed
    Payload:
      - paymentId
      - orderId
      - amount
      - method
      - transactionId
  
  payment.failed:
    Description: Payment failed
    Payload:
      - paymentId
      - orderId
      - error
      - reason

User Events:
  user.registered:
    Description: New user registered
    Payload:
      - userId
      - email
      - name
      - registeredAt
  
  user.updated:
    Description: User profile updated
    Payload:
      - userId
      - changes

System Events:
  report.generated:
    Description: Report ready for download
    Payload:
      - reportId
      - type
      - url
      - expiresAt
```

---

## 9. API SPECIFICATIONS

### 9.1 Create Webhook Subscription

#### **POST** `/api/v1/webhooks/subscriptions`

**Description:** Webhook obuna yaratish

**Request Body:**
```typescript
interface CreateWebhookSubscription {
  url: string;              // Webhook endpoint URL
  events: string[];         // Event types to subscribe
  description?: string;
  secret?: string;          // Optional, auto-generated if not provided
  active?: boolean;
  headers?: Record<string, string>;  // Custom headers
}
```

**Example Request:**
```json
{
  "url": "https://partner.com/webhooks/smartentry",
  "events": [
    "ticket.sold",
    "payment.completed",
    "ticket.refunded"
  ],
  "description": "Partner integration webhook",
  "active": true,
  "headers": {
    "X-Partner-Key": "partner-123"
  }
}
```

**Success Response (201 Created):**
```json
{
  "status": "success",
  "data": {
    "subscription": {
      "id": "sub-abc123",
      "url": "https://partner.com/webhooks/smartentry",
      "events": [
        "ticket.sold",
        "payment.completed",
        "ticket.refunded"
      ],
      "secret": "whsec_xyz789abc...",
      "active": true,
      "createdAt": "2025-01-16T15:00:00Z",
      "stats": {
        "totalDeliveries": 0,
        "successfulDeliveries": 0,
        "failedDeliveries": 0,
        "lastDeliveredAt": null
      }
    }
  },
  "message": "Webhook subscription created successfully",
  "timestamp": "2025-01-16T15:00:00Z"
}
```

---

### 9.2 Send SMS

#### **POST** `/api/v1/integrations/sms/send`

**Description:** SMS yuborish

**Request Body:**
```typescript
interface SendSMSRequest {
  phone: string;           // +998XXXXXXXXX
  message: string;         // Max 160 chars
  priority?: 'CRITICAL' | 'HIGH' | 'NORMAL' | 'LOW';
  provider?: 'eskiz' | 'playmobile' | 'smsuz' | 'auto';
  scheduledAt?: string;    // ISO 8601 for scheduled sending
  templateId?: string;     // Optional template
  templateData?: Record<string, any>;
}
```

**Example Request:**
```json
{
  "phone": "+998901234567",
  "message": "Your payment of 500,000 UZS is successful. Order: ORD-123",
  "priority": "HIGH",
  "provider": "auto"
}
```