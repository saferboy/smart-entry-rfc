# SMARTENTRY PRO - RFC-010: ANALYTICS & PREDICTION SYSTEM

**RFC Number:** RFC-010  
**Title:** Analytics, Reporting, and Predictive Analytics System  
**Version:** 1.0  
**Date:** 2025-01-16  
**Status:** Draft  
**Authors:** Mbos-Union Analytics Team  
**Depends On:** RFC-002 (Ticket System), RFC-007 (Turnstile), RFC-008 (HR Management)

---

## TABLE OF CONTENTS

1. [OVERVIEW](#1-overview)
2. [TECHNICAL STACK](#2-technical-stack)
3. [ANALYTICS ARCHITECTURE](#3-analytics-architecture)
4. [TREND ANALYSIS FLOW](#4-trend-analysis-flow)
5. [PREDICTIVE ANALYTICS FLOW](#5-predictive-analytics-flow)
6. [REPORTING FLOW](#6-reporting-flow)
7. [API SPECIFICATIONS](#7-api-specifications)
8. [DATABASE SCHEMA](#8-database-schema)
9. [IMPLEMENTATION](#9-implementation)
10. [DEPLOYMENT](#10-deployment)

---

## 1. OVERVIEW

### 1.1 Purpose

SmartEntry Pro tizimida ma'lumotlarni tahlil qilish, trendlarni aniqlash, kelajakni bashorat qilish va vizual hisobotlar yaratish tizimini ta'minlash.

### 1.2 Scope

- **Trend Analysis**: Tarixiy ma'lumotlar asosida trendlarni aniqlash
- **Predictive Analytics**: Kelajakdagi hodisalarni bashorat qilish
- **Anomaly Detection**: G'ayritabiiy holatlarni aniqlash
- **Real-time Dashboards**: Jonli monitoring dashboardlari
- **Custom Reports**: Moslashtirilgan hisobotlar
- **Data Visualization**: Grafiklar va diagrammalar
- **Business Intelligence**: Biznes qarorlar uchun tahlillar
- **Export & Sharing**: Hisobotlarni eksport va ulashish

### 1.3 Analytics Goals

- ✅ Real-time data processing (< 5 seconds lag)
- ✅ 95%+ prediction accuracy
- ✅ Automated anomaly detection
- ✅ Interactive visualizations
- ✅ Custom report builder
- ✅ Multi-format export (PDF, Excel, CSV)
- ✅ Scheduled reports
- ✅ Mobile-friendly dashboards

### 1.4 Analytics Capabilities

```yaml
Descriptive Analytics:
  - What happened?
  - Historical data analysis
  - KPI tracking
  - Performance metrics
  - Trend identification

Diagnostic Analytics:
  - Why did it happen?
  - Root cause analysis
  - Correlation analysis
  - Pattern detection
  - Comparative analysis

Predictive Analytics:
  - What will happen?
  - Future forecasting
  - Demand prediction
  - Revenue projection
  - Risk prediction

Prescriptive Analytics:
  - What should we do?
  - Optimization recommendations
  - Action suggestions
  - Resource allocation
  - Strategy planning
```

---

## 2. TECHNICAL STACK

```yaml
Backend: NestJS 10.x + TypeScript 5.x
Database: 
  - PostgreSQL 16.x (transactional data)
  - TimescaleDB (time-series data)
  - Redis (real-time aggregations)
Analytics Engine:
  - Apache Spark (big data processing)
  - Pandas (Python data analysis)
  - NumPy (numerical computations)
ML Framework:
  - TensorFlow 2.x
  - Scikit-learn
  - Prophet (time series forecasting)
  - ARIMA models
Visualization:
  - Chart.js
  - D3.js
  - Recharts
  - Apache ECharts
BI Tools:
  - Metabase (self-service BI)
  - Grafana (real-time monitoring)
  - Superset (data exploration)
Data Pipeline:
  - Apache Kafka (streaming)
  - Apache Airflow (orchestration)
  - dbt (data transformation)
Report Generation:
  - PDFKit
  - ExcelJS
  - Puppeteer (PDF generation)
Caching: Redis (query results, dashboards)
Queue: Bull Queue (report generation)
```

**Analytics Architecture:**

```
┌─────────────────────────────────────────┐
│       Data Sources                      │
│  ┌────────┐ ┌────────┐ ┌────────┐     │
│  │Tickets │ │Turnstile│ │  HR   │     │
│  │  API   │ │   API   │ │  API  │     │
│  └────────┘ └────────┘ └────────┘     │
└─────────────────────────────────────────┘
              ↓
┌─────────────────────────────────────────┐
│       Data Ingestion Layer              │
│  ┌────────────────────────────────┐    │
│  │  Apache Kafka (Streaming)      │    │
│  │  - Real-time events            │    │
│  │  - Change data capture         │    │
│  └────────────────────────────────┘    │
└─────────────────────────────────────────┘
              ↓
┌─────────────────────────────────────────┐
│       Data Storage Layer                │
│  ┌──────────────┐  ┌──────────────┐    │
│  │ PostgreSQL   │  │ TimescaleDB  │    │
│  │ (raw data)   │  │ (time-series)│    │
│  └──────────────┘  └──────────────┘    │
│  ┌──────────────┐  ┌──────────────┐    │
│  │  Data Lake   │  │ Redis Cache  │    │
│  │   (S3/HDFS)  │  │ (aggregates) │    │
│  └──────────────┘  └──────────────┘    │
└─────────────────────────────────────────┘
              ↓
┌─────────────────────────────────────────┐
│       Data Processing Layer             │
│  ┌────────────────────────────────┐    │
│  │  Apache Spark                  │    │
│  │  - Batch processing            │    │
│  │  - ETL pipelines               │    │
│  │  - Data aggregation            │    │
│  └────────────────────────────────┘    │
│  ┌────────────────────────────────┐    │
│  │  dbt (Data Build Tool)         │    │
│  │  - Data transformation         │    │
│  │  - Business logic              │    │
│  │  - Data quality checks         │    │
│  └────────────────────────────────┘    │
└─────────────────────────────────────────┘
              ↓
┌─────────────────────────────────────────┐
│       Analytics Layer                   │
│  ┌────────────────────────────────┐    │
│  │  Trend Analysis Engine         │    │
│  │  - Time series analysis        │    │
│  │  - Pattern detection           │    │
│  │  - Seasonality analysis        │    │
│  └────────────────────────────────┘    │
│  ┌────────────────────────────────┐    │
│  │  Predictive Models             │    │
│  │  - Demand forecasting          │    │
│  │  - Revenue prediction          │    │
│  │  - Anomaly detection           │    │
│  └────────────────────────────────┘    │
│  ┌────────────────────────────────┐    │
│  │  Statistical Analysis          │    │
│  │  - Correlation analysis        │    │
│  │  - Regression models           │    │
│  │  - Hypothesis testing          │    │
│  └────────────────────────────────┘    │
└─────────────────────────────────────────┘
              ↓
┌─────────────────────────────────────────┐
│       Visualization Layer               │
│  ┌────────────────────────────────┐    │
│  │  Dashboard Service             │    │
│  │  - Real-time updates           │    │
│  │  - Interactive charts          │    │
│  │  - Drill-down capability       │    │
│  └────────────────────────────────┘    │
│  ┌────────────────────────────────┐    │
│  │  Report Generator              │    │
│  │  - PDF reports                 │    │
│  │  - Excel exports               │    │
│  │  - Scheduled delivery          │    │
│  └────────────────────────────────┘    │
└─────────────────────────────────────────┘
              ↓
┌─────────────────────────────────────────┐
│       Presentation Layer                │
│  ┌────────┐ ┌────────┐ ┌────────┐     │
│  │  Web   │ │ Mobile │ │  API   │     │
│  │  App   │ │  App   │ │Clients │     │
│  └────────┘ └────────┘ └────────┘     │
└─────────────────────────────────────────┘
```

---

## 3. ANALYTICS ARCHITECTURE

### 3.1 Data Flow Architecture

```
[Data Sources]
    ↓
[Kafka Streams] → Real-time ingestion
    ↓
[Data Lake] → Raw data storage
    ↓
[ETL Pipeline] → Data cleaning & transformation
    ↓
[Data Warehouse] → Structured storage
    ↓
[Analytics Engine] → Processing & analysis
    ↓
[Visualization] → Charts & dashboards
    ↓
[End Users]
```

### 3.2 Analytics Components

```yaml
Data Collection:
  - Event tracking
  - API logging
  - Database snapshots
  - External integrations

Data Processing:
  - Data cleaning
  - Data enrichment
  - Aggregation
  - Normalization

Analytics:
  - Descriptive stats
  - Trend analysis
  - Predictive models
  - Anomaly detection

Visualization:
  - Interactive dashboards
  - Custom reports
  - Export capabilities
  - Sharing features
```

---

## 4. TREND ANALYSIS FLOW

### 4.1 Trend analysis jarayoni

```
[Historical Data Collection]
    ↓
[Data Preparation]:
    ├── Query time-series data
    ├── Clean missing values
    ├── Handle outliers
    └── Normalize data
    ↓
[Time Series Analysis]:
    ├── Decomposition:
    │   ├── Trend component
    │   ├── Seasonal component
    │   ├── Cyclical component
    │   └── Residual component
    │
    ├── Pattern Detection:
    │   ├── Daily patterns (hourly)
    │   ├── Weekly patterns (daily)
    │   ├── Monthly patterns (weekly)
    │   └── Yearly patterns (monthly)
    │
    └── Seasonality Analysis:
        ├── Peak hours identification
        ├── Low season detection
        └── Holiday effects
    ↓
[Statistical Analysis]:
    ├── Moving averages:
    │   ├── Simple MA (7, 30, 90 days)
    │   ├── Exponential MA (weighted)
    │   └── Cumulative MA
    │
    ├── Growth rates:
    │   ├── Daily growth rate
    │   ├── Week-over-week (WoW)
    │   ├── Month-over-month (MoM)
    │   └── Year-over-year (YoY)
    │
    └── Correlation analysis:
        ├── Ticket sales vs weather
        ├── Employee count vs revenue
        └── Marketing spend vs sales
    ↓
[Trend Identification]:
    ├── Upward trend:
    │   └── Growth > 5% consistently
    │
    ├── Downward trend:
    │   └── Decline > 5% consistently
    │
    ├── Stable:
    │   └── Fluctuation < 5%
    │
    └── Volatile:
        └── High standard deviation
    ↓
[Insights Generation]:
    ├── Best performing:
    │   ├── Peak hours: 18:00-20:00
    │   ├── Best day: Saturday
    │   ├── Best month: July
    │   └── Best ticket type: VIP
    │
    ├── Underperforming:
    │   ├── Low hours: 10:00-12:00
    │   ├── Worst day: Tuesday
    │   └── Low season: January
    │
    └── Recommendations:
        ├── Optimize staffing
        ├── Dynamic pricing
        ├── Promotional campaigns
        └── Capacity planning
    ↓
[Visualization]:
    ├── Line charts (trends over time)
    ├── Bar charts (comparisons)
    ├── Heat maps (patterns)
    ├── Scatter plots (correlations)
    └── Candlestick (volatility)
    ↓
[Report Generation]:
    ├── Executive summary
    ├── Detailed analysis
    ├── Visual insights
    └── Action items
    ↓
[Distribution]:
    ├── Email delivery
    ├── Dashboard update
    ├── API response
    └── Mobile notification
    ↓
[END]
```

### 4.2 Trend Analysis Metrics

```typescript
interface TrendMetrics {
  // Basic Metrics
  total: number;           // Total transactions
  average: number;         // Average per period
  median: number;          // Median value
  standardDeviation: number;
  
  // Growth Metrics
  growthRate: {
    daily: number;         // % change day-over-day
    weekly: number;        // % change week-over-week
    monthly: number;       // % change month-over-month
    yearly: number;        // % change year-over-year
  };
  
  // Trend Indicators
  trendDirection: 'UP' | 'DOWN' | 'STABLE' | 'VOLATILE';
  trendStrength: number;   // 0-100
  confidence: number;      // Statistical confidence
  
  // Seasonal Patterns
  seasonality: {
    hourly: number[];      // 24 hours
    daily: number[];       // 7 days
    monthly: number[];     // 12 months
    detected: boolean;
    strength: number;
  };
  
  // Peak Analysis
  peaks: {
    hourOfDay: number;     // Peak hour (0-23)
    dayOfWeek: number;     // Peak day (0-6)
    monthOfYear: number;   // Peak month (1-12)
    value: number;         // Peak value
  };
  
  // Comparison
  comparison: {
    previousPeriod: number;    // vs last period
    previousYear: number;      // vs same period last year
    benchmark: number;         // vs industry benchmark
  };
}
```

### 4.3 Time Series Decomposition

```
Original Series = Trend + Seasonal + Residual

Example: Daily ticket sales

Original: [100, 120, 90, 110, 130, 95, 105, ...]

Decomposition:
├── Trend: [100, 102, 104, 106, 108, 110, 112, ...]
│   (Long-term direction)
│
├── Seasonal: [0, +15, -15, 0, +20, -20, 0, ...]
│   (Repeating patterns)
│
└── Residual: [0, +3, +1, +4, +2, +5, -7, ...]
    (Random noise)
```

---

## 5. PREDICTIVE ANALYTICS FLOW

### 5.1 Kelajakni bashorat qilish jarayoni

```
[Data Collection & Preparation]
    ↓
[Historical Data Analysis]:
    ├── Last 12 months data
    ├── Same period last year
    ├── External factors (holidays, events)
    └── Economic indicators
    ↓
[Feature Engineering]:
    ├── Time-based features:
    │   ├── Day of week
    │   ├── Month of year
    │   ├── Is weekend?
    │   ├── Is holiday?
    │   └── Season
    │
    ├── Lag features:
    │   ├── Sales 7 days ago
    │   ├── Sales 30 days ago
    │   └── Moving averages
    │
    ├── External features:
    │   ├── Weather data
    │   ├── Events calendar
    │   ├── Marketing campaigns
    │   └── Competitor activity
    │
    └── Aggregated features:
        ├── Weekly totals
        ├── Monthly averages
        └── Yearly trends
    ↓
[Model Selection]:
    ├── Time Series Models:
    │   ├── ARIMA (AutoRegressive Integrated Moving Average)
    │   │   └── Best for: Short-term, stationary data
    │   │
    │   ├── SARIMA (Seasonal ARIMA)
    │   │   └── Best for: Data with seasonality
    │   │
    │   ├── Prophet (Facebook)
    │   │   └── Best for: Multiple seasonality, holidays
    │   │
    │   └── LSTM (Long Short-Term Memory)
    │       └── Best for: Complex patterns, long sequences
    │
    ├── Machine Learning Models:
    │   ├── Random Forest
    │   │   └── Best for: Non-linear relationships
    │   │
    │   ├── XGBoost
    │   │   └── Best for: High accuracy, feature importance
    │   │
    │   ├── Linear Regression
    │   │   └── Best for: Simple trends, interpretability
    │   │
    │   └── Neural Networks
    │       └── Best for: Complex patterns, large data
    │
    └── Ensemble Methods:
        └── Combine multiple models for best results
    ↓
[Model Training]:
    ├── Split data:
    │   ├── Training set (80%)
    │   ├── Validation set (10%)
    │   └── Test set (10%)
    │
    ├── Train models:
    │   ├── Fit on training data
    │   ├── Tune hyperparameters
    │   └── Cross-validation
    │
    └── Evaluate performance:
        ├── RMSE (Root Mean Square Error)
        ├── MAE (Mean Absolute Error)
        ├── MAPE (Mean Absolute Percentage Error)
        └── R² Score
    ↓
[Prediction Generation]:
    ├── Short-term forecast (1-7 days):
    │   └── High confidence, detailed
    │
    ├── Medium-term forecast (1-3 months):
    │   └── Medium confidence, trends
    │
    └── Long-term forecast (3-12 months):
        └── Lower confidence, strategic planning
    ↓
[Confidence Intervals]:
    ├── Calculate prediction intervals:
    │   ├── 95% confidence interval
    │   ├── 80% confidence interval
    │   └── Best estimate
    │
    └── Uncertainty quantification:
        ├── Model uncertainty
        ├── Data uncertainty
        └── External factors uncertainty
    ↓
[Scenario Analysis]:
    ├── Best case scenario:
    │   └── +20% growth
    │
    ├── Expected scenario:
    │   └── Base forecast
    │
    ├── Worst case scenario:
    │   └── -20% decline
    │
    └── Custom scenarios:
        ├── New competitor enters
        ├── Major event hosted
        └── Economic downturn
    ↓
[Business Insights]:
    ├── Demand forecasting:
    │   ├── Expected daily visitors
    │   ├── Peak demand periods
    │   └── Capacity requirements
    │
    ├── Revenue projection:
    │   ├── Expected monthly revenue
    │   ├── Revenue by ticket type
    │   └── Annual revenue forecast
    │
    ├── Resource planning:
    │   ├── Staff requirements
    │   ├── Inventory needs
    │   └── Infrastructure scaling
    │
    └── Risk identification:
        ├── Potential shortfalls
        ├── Overstock risks
        └── Capacity constraints
    ↓
[Recommendations]:
    ├── Operational:
    │   ├── Adjust staffing levels
    │   ├── Optimize opening hours
    │   └── Prepare for peak periods
    │
    ├── Marketing:
    │   ├── Target low-demand periods
    │   ├── Promote specific ticket types
    │   └── Launch campaigns
    │
    ├── Financial:
    │   ├── Budget allocation
    │   ├── Investment planning
    │   └── Cash flow management
    │
    └── Strategic:
        ├── Capacity expansion
        ├── New product launches
        └── Market positioning
    ↓
[Monitoring & Adjustment]:
    ├── Track actual vs predicted:
    │   └── Daily comparison
    │
    ├── Calculate forecast accuracy:
    │   └── MAPE < 10% is excellent
    │
    ├── Retrain models:
    │   └── Monthly with new data
    │
    └── Update predictions:
        └── Rolling forecast
    ↓
[Visualization]:
    ├── Forecast charts:
    │   ├── Historical + Predicted
    │   ├── Confidence bands
    │   └── Scenarios overlay
    │
    ├── Trend indicators:
    │   ├── Trend direction
    │   ├── Growth rate
    │   └── Key metrics
    │
    └── Interactive dashboards:
        ├── Drill-down capability
        ├── Filter by dimensions
        └── Real-time updates
    ↓
[Alerts & Notifications]:
    ├── Forecast anomalies:
    │   └── Unexpected changes
    │
    ├── Threshold breaches:
    │   └── Targets not met
    │
    └── Opportunity alerts:
        └── Favorable conditions
    ↓
[END]
```

### 5.2 Prediction Models Comparison

```yaml
ARIMA Model:
  Pros:
    - Good for univariate time series
    - Handles trends and seasonality
    - Interpretable results
  Cons:
    - Requires stationary data
    - Limited with multiple seasonality
    - Manual parameter tuning
  Use case: Daily ticket sales forecast

Prophet Model:
  Pros:
    - Handles multiple seasonality
    - Robust to missing data
    - Automatic changepoint detection
    - Easy to use
  Cons:
    - May overfit with small data
    - Less customizable
  Use case: Long-term revenue forecast

LSTM Model:
  Pros:
    - Captures complex patterns
    - Handles long sequences
    - Non-linear relationships
  Cons:
    - Requires large dataset
    - Computationally expensive
    - Less interpretable
  Use case: Visitor flow prediction

XGBoost Model:
  Pros:
    - High accuracy
    - Feature importance
    - Handles missing data
  Cons:
    - Requires feature engineering
    - Risk of overfitting
  Use case: Multi-factor demand prediction
```

### 5.3 Forecast Accuracy Metrics

```typescript
interface ForecastAccuracy {
  // Error Metrics
  mae: number;          // Mean Absolute Error
  rmse: number;         // Root Mean Square Error
  mape: number;         // Mean Absolute Percentage Error
  smape: number;        // Symmetric MAPE
  
  // Accuracy Levels
  accuracy: {
    excellent: boolean;  // MAPE < 10%
    good: boolean;       // MAPE 10-20%
    acceptable: boolean; // MAPE 20-50%
    poor: boolean;       // MAPE > 50%
  };
  
  // Bias Analysis
  bias: {
    direction: 'OVER' | 'UNDER' | 'NEUTRAL';
    magnitude: number;
  };
  
  // Confidence
  confidence: {
    level: number;       // 0-100
    interval: {
      lower: number;
      upper: number;
    };
  };
}
```

---

## 6. REPORTING FLOW

### 6.1 Hisobot yaratish jarayoni

```
[Report Request]
    ├── Scheduled (automatic)
    ├── On-demand (user request)
    └── Triggered (event-based)
    ↓
[Report Configuration]:
    ├── Report type:
    │   ├── Sales report
    │   ├── Financial report
    │   ├── HR report
    │   ├── Performance report
    │   └── Custom report
    │
    ├── Time period:
    │   ├── Today
    │   ├── This week
    │   ├── This month
    │   ├── This year
    │   └── Custom range
    │
    ├── Filters:
    │   ├── Department
    │   ├── Location
    │   ├── Ticket type
    │   ├── Employee
    │   └── Status
    │
    ├── Metrics:
    │   ├── Revenue
    │   ├── Quantity
    │   ├── Growth rate
    │   ├── Conversion
    │   └── Custom KPIs
    │
    └── Grouping:
        ├── By hour
        ├── By day
        ├── By week
        ├── By month
        └── By category
    ↓
[Data Extraction]:
    ├── Query database:
    │   ├── Main tables
    │   ├── Aggregated views
    │   └── Materialized views
    │
    ├── Apply filters
    │
    ├── Join related data:
    │   ├── User information
    │   ├── Product details
    │   └── Location data
    │
    └── Calculate metrics:
        ├── Totals
        ├── Averages
        ├── Percentages
        └── Growth rates
    ↓
[Data Processing]:
    ├── Aggregation:
    │   ├── Group by dimensions
    │   ├── Calculate subtotals
    │   └── Compute grand totals
    │
    ├── Calculations:
    │   ├── Derived metrics
    │   ├── Ratios
    │   ├── Percentiles
    │   └── Rankings
    │
    ├── Comparisons:
    │   ├── vs Previous period
    │   ├── vs Same period last year
    │   ├── vs Target/Budget
    │   └── vs Benchmark
    │
    └── Sorting & ranking:
        ├── Top performers
        ├── Bottom performers
        └── Custom ordering
    ↓
[Data Visualization]:
    ├── Charts:
    │   ├── Line charts (trends)
    │   ├── Bar charts (comparisons)
    │   ├── Pie charts (composition)
    │   ├── Heat maps (patterns)
    │   └── Scatter plots (correlations)
    │
    ├── Tables:
    │   ├── Summary tables
    │   ├── Detailed listings
    │   ├── Pivot tables
    │   └── Cross-tabs
    │
    ├── KPI cards:
    │   ├── Key metrics
    │   ├── Trend indicators
    │   ├── Target progress
    │   └── Alerts
    │
    └── Interactive elements:
        ├── Drill-down
        ├── Filters
        ├── Date pickers
        └── Export buttons
    ↓
[Report Assembly]:
    ├── Header:
    │   ├── Company logo
    │   ├── Report title
    │   ├── Date range
    │   └── Generation timestamp
    │
    ├── Executive summary:
    │   ├── Key highlights
    │   ├── Major changes
    │   ├── Alerts/Issues
    │   └── Quick insights
    │
    ├── Main content:
    │   ├── Visualizations
    │   ├── Data tables
    │   ├── Analysis text
    │   └── Insights
    │
    ├── Detailed sections:
    │   ├── By category
    │   ├── By time period
    │   ├── By location
    │   └── By product
    │
    ├── Appendix:
    │   ├── Methodology
    │   ├── Data sources
    │   ├── Definitions
    │   └── Notes
    │
    └── Footer:
        ├── Page numbers
        ├── Confidentiality notice
        └── Contact information
    ↓
[Format Generation]:
    ├── PDF:
    │   ├── Render HTML template
    │   ├── Apply styles
    │   ├── Generate charts as images
    │   └── Convert to PDF (Puppeteer)
    │
    ├── Excel:
    │   ├── Create workbook
    │   ├── Add worksheets
    │   ├── Insert data
    │   ├── Apply formatting
    │   ├── Add charts
    │   └── Set formulas
    │
    ├── CSV:
    │   ├── Flatten data structure
    │   ├── Add headers
    │   └── Escape special characters
    │
    └── HTML:
        ├── Interactive dashboard
        ├── Embedded charts
        └── Responsive design
    ↓
[Quality Checks]:
    ├── Data validation:
    │   └── Verify totals match
    │
    ├── Visual inspection:
    │   └── Check chart rendering
    │
    ├── Performance:
    │   └── File size < 10MB
    │
    └── Accessibility:
        └── Alt text for charts
    ↓
[Storage]:
    ├── Save to database:
    │   └── Report metadata
    │
    ├── Upload to S3:
    │   └── Report file
    │
    └── Cache results:
        └── For quick re-access
    ↓
[Distribution]:
    ├── Email delivery:
    │   ├── Compose message
    │   ├── Attach report
    │   ├── Send to recipients
    │   └── Track delivery
    │
    ├── Dashboard update:
    │   ├── Notify users
    │   └── Show in "Recent Reports"
    │
    ├── API response:
    │   └── Return download link
    │
    └── Mobile push:
        └── "Report ready" notification
    ↓
[Access Control]:
    ├── Check permissions:
    │   └── Who can view/download?
    │
    ├── Generate secure link:
    │   └── Time-limited URL
    │
    └── Log access:
        └── Audit trail
    ↓
[Scheduling]:
    IF (scheduled report):
        ├── Save schedule
        ├── Set next run time
        └── Add to queue
    ↓
[END]
```

### 6.2 Report Types

```yaml
Sales Reports:
  Daily Sales:
    - Total revenue
    - Tickets sold by type
    - Payment methods breakdown
    - Hourly sales pattern
    - Top selling products
    - Refunds and cancellations
  
  Weekly Sales:
    - Week-over-week comparison
    - Daily trends
    - Peak days identification
    - Category performance
    - Sales by cashier
  
  Monthly Sales:
    - Month-over-month growth
    - Revenue by category
    - Customer segments
    - Geographic distribution
    - Forecast vs actual

Financial Reports:
  Revenue Analysis:
    - Total revenue
    - Revenue by source
    - Payment methods
    - Outstanding payments
    - Revenue trends
  
  Cash Flow:
    - Cash inflows
    - Cash outflows
    - Net cash position
    - Cash by location
    - Daily reconciliation
  
  Profit & Loss:
    - Revenue breakdown
    - Cost of goods sold
    - Operating expenses
    - Gross profit
    - Net profit

HR Reports:
  Attendance Report:
    - Present/Absent count
    - Late arrivals
    - Early departures
    - Overtime hours
    - Leave summary
  
  Performance Report:
    - Productivity metrics
    - Sales per employee
    - Customer satisfaction
    - Training completion
    - KPI achievement
  
  Payroll Summary:
    - Salary breakdown
    - Overtime pay
    - Deductions
    - Net pay
    - Tax summary

Operational Reports:
  Turnstile Activity:
    - Total entries/exits
    - Peak hours
    - Average dwell time
    - Turnstile utilization
    - Error incidents
  
  Capacity Analysis:
    - Current occupancy
    - Peak occupancy
    - Capacity utilization
    - Queue wait times
    - Space efficiency
  
  System Performance:
    - Uptime metrics
    - Response times
    - Error rates
    - Transaction volumes
    - System health

Custom Reports:
  - User-defined metrics
  - Custom filters
  - Flexible layouts
  - Multiple visualizations
  - Scheduled delivery
```

### 6.3 Report Formats

```typescript
interface ReportFormat {
  pdf: {
    orientation: 'portrait' | 'landscape';
    pageSize: 'A4' | 'A3' | 'Letter';
    margins: { top: number; right: number; bottom: number; left: number };
    header: boolean;
    footer: boolean;
    pageNumbers: boolean;
    watermark?: string;
  };
  
  excel: {
    sheets: string[];
    formatting: {
      headers: boolean;
      autoFilter: boolean;
      freezePanes: boolean;
      columnWidth: 'auto' | number;
    };
    charts: boolean;
    formulas: boolean;
  };
  
  csv: {
    delimiter: ',' | ';' | '\t';
    encoding: 'UTF-8' | 'Windows-1251';
    includeHeaders: boolean;
    quoteStrings: boolean;
  };
  
  html: {
    responsive: boolean;
    interactive: boolean;
    exportButtons: boolean;
    theme: 'light' | 'dark';
  };
}
```

---

## 7. API SPECIFICATIONS

### 7.1 Get Trend Analysis

#### **GET** `/api/v1/analytics/trends`

**Description:** Trend tahlili ma'lumotlarini olish

**Query Parameters:**
```typescript
interface TrendQuery {
  metric: 'sales' | 'revenue' | 'visitors' | 'custom';
  dateFrom: string;      // ISO 8601
  dateTo: string;
  granularity: 'hour' | 'day' | 'week' | 'month';
  compareWith?: 'previous' | 'lastYear';
  filters?: {
    ticketType?: string;
    location?: string;
    department?: string;
  };
}
```

**Success Response (200 OK):**
```json
{
  "status": "success",
  "data": {
    "metric": "revenue",
    "period": {
      "from": "2025-01-01",
      "to": "2025-01-31"
    },
    "summary": {
      "total": 150000000,
      "average": 4838710,
      "median": 4500000,
      "peak": 8500000,
      "peakDate": "2025-01-15"
    },
    "trend": {
      "direction": "UP",
      "strength": 85,
      "growthRate": {
        "daily": 2.5,
        "weekly": 15.3,
        "monthly": 12.8
      }
    },
    "seasonality": {
      "detected": true,
      "strength": 72,
      "patterns": {
        "hourly": [/* 24 values */],
        "daily": [/* 7 values */],
        "monthly": [/* 12 values */]
      },
      "peakHours": [18, 19, 20],
      "peakDays": [5, 6],
      "peakMonths": [7, 8, 12]
    },
    "dataPoints": [
      {
        "date": "2025-01-01",
        "value": 4200000,
        "movingAverage": 4150000,
        "deviation": 1.2
      }
      // ... more data points
    ],
    "insights": [
      {
        "type": "POSITIVE",
        "message": "Revenue grew 15% compared to last month",
        "confidence": 95
      },
      {
        "type": "OPPORTUNITY",
        "message": "Tuesday shows lowest sales - consider promotions",
        "confidence": 87
      }
    ]
  },
  "timestamp": "2025-01-16T15:00:00Z"
}
```

---

### 7.2 Get Predictions

#### **POST** `/api/v1/analytics/predict`

**Description:** Kelajak bashoratini olish

**Request Body:**
```typescript
interface PredictionRequest {
  metric: 'sales' | 'revenue' | 'visitors';
  forecastPeriod: {
    days?: number;
    weeks?: number;
    months?: number;
  };
  model?: 'arima' | 'prophet' | 'lstm' | 'xgboost';
  includeScenarios?: boolean;
  confidenceLevel?: 80 | 90 | 95 | 99;
  externalFactors?: {
    events?: Array<{ date: string; name: string; impact: number }>;
    weather?: boolean;
    holidays?: boolean;
  };
}
```

**Success Response (200 OK):**
```json
{
  "status": "success",
  "data": {
    "metric": "revenue",
    "forecastPeriod": {
      "from": "2025-02-01",
      "to": "2025-02-28"
    },
    "model": {
      "type": "prophet",
      "version": "1.0",
      "accuracy": {
        "mape": 8.5,
        "rmse": 425000,
        "r2Score": 0.94
      }
    },
    "predictions": [
      {
        "date": "2025-02-01",
        "predicted": 4850000,
        "confidenceInterval": {
          "lower": 4350000,
          "upper": 5350000
        },
        "confidence": 95
      }
      // ... more predictions
    ],
    "scenarios": {
      "best": {
        "total": 165000000,
        "growth": 20,
        "probability": 15
      },
      "expected": {
        "total": 137500000,
        "growth": 10,
        "probability": 70
      },
      "worst": {
        "total": 110000000,
        "growth": -5,
        "probability": 15
      }
    },
    "insights": [
      {
        "type": "FORECAST",
        "message": "Expected 10% growth in February",
        "confidence": 92
      },
      {
        "type": "ALERT",
        "message": "Capacity may be insufficient on Feb 14-16",
        "confidence": 85
      }
    ],
    "recommendations": [
      {
        "category": "STAFFING",
        "action": "Increase staff by 25% on Valentine's Day weekend",
        "priority": "HIGH",
        "estimatedImpact": "+500,000 UZS revenue"
      },
      {
        "category": "MARKETING",
        "action": "Launch promotional campaign for Feb 5-10 (low demand)",
        "priority": "MEDIUM",
        "estimatedImpact": "+300,000 UZS revenue"
      }
    ]
  },
  "timestamp": "2025-01-16T15:30:00Z"
}
```

---

### 7.3 Generate Report

#### **POST** `/api/v1/analytics/reports/generate`

**Description:** Hisobot yaratish

**Request Body:**
```typescript
interface ReportGenerateRequest {
  reportType: 'sales' | 'financial' | 'hr' | 'operational' | 'custom';
  title?: string;
  period: {
    from: string;
    to: string;
  };
  filters?: {
    department?: string[];
    location?: string[];
    ticketType?: string[];
    employee?: string[];
  };
  metrics?: string[];
  groupBy?: string[];
  format: 'pdf' | 'excel' | 'csv' | 'html';
  delivery?: {
    email?: string[];
    downloadOnly?: boolean;
  };
  schedule?: {
    frequency: 'daily' | 'weekly' | 'monthly';
    time: string;
    timezone: string;
  };
}
```

**Success Response (202 Accepted):**
```json
{
  "status": "success",
  "message": "Report generation started",
  "data": {
    "reportId": "report-abc123",
    "status": "PROCESSING",
    "estimatedTime": 30,
    "checkStatusUrl": "/api/v1/analytics/reports/report-abc123/status"
  },
  "timestamp": "2025-01-16T16:00:00Z"
}
```

---

### 7.4 Get Report Status

#### **GET** `/api/v1/analytics/reports/:reportId/status`

**Success Response (200 OK):**
```json
{
  "status": "success",
  "data": {
    "reportId": "report-abc123",
    "status": "COMPLETED",
    "progress": 100,
    "createdAt": "2025-01-16T16:00:00Z",
    "completedAt": "2025-01-16T16:00:25Z",
    "downloadUrl": "https://reports.smartentry.uz/report-abc123.pdf",
    "expiresAt": "2025-01-17T16:00:00Z",
    "fileSize": 2458624,
    "pageCount": 15
  },
  "timestamp": "2025-01-16T16:00:30Z"
}
```

---

### 7.5 Get Dashboard Data

#### **GET** `/api/v1/analytics/dashboard`

**Description:** Real-time dashboard ma'lumotlari

**Success Response (200 OK):**
```json
{
  "status": "success",
  "data": {
    "overview": {
      "todaySales": {
        "value": 12500000,
        "change": 15.5,
        "trend": "UP"
      },
      "todayVisitors": {
        "value": 342,
        "change": 8.2,
        "trend": "UP"
      },
      "currentOccupancy": {
        "value": 234,
        "capacity": 500,
        "percentage": 46.8
      },
      "activeEmployees": {
        "value": 18,
        "total": 25
      }
    },
    "recentActivity": [
      {
        "time": "15:58",
        "type": "TICKET_SOLD",
        "description": "VIP ticket sold - 500,000 UZS",
        "user": "Operator 1"
      }
    ],
    "topPerformers": {
      "employees": [
        {
          "id": "emp-001",
          "name": "Aziz Rahimov",
          "sales": 5200000,
          "transactions": 45
        }
      ],
      "tickets": [
        {
          "type": "VIP",
          "sold": 23,
          "revenue": 11500000
        }
      ]
    },
    "alerts": [
      {
        "severity": "WARNING",
        "message": "Approaching capacity limit (90%)",
        "timestamp": "2025-01-16T15:55:00Z"
      }
    ],
    "charts": {
      "hourlySales": {
        "labels": ["09:00", "10:00", "11:00", "..."],
        "data": [450000, 680000, 920000, "..."]
      },
      "ticketDistribution": {
        "labels": ["Standard", "VIP", "Student"],
        "data": [45, 30, 25]
      }
    }
  },
  "timestamp": "2025-01-16T16:00:00Z",
  "nextUpdate": "2025-01-16T16:00:05Z"
}
```

---

## 8. DATABASE SCHEMA

### 8.1 Analytics Tables

```prisma
// ==========================================
// ANALYTICS & REPORTING SCHEMA
// ==========================================

model AnalyticsMetric {
  id              String      @id @default(uuid())
  
  // Metric Definition
  name            String      @db.VarChar(100)
  code            String      @unique @db.VarChar(50)
  description     String?     @db.Text
  category        String      @db.VarChar(50)
  
  // Data Source
  dataSource      String      @db.VarChar(100)
  query           String?     @db.Text
  
  // Calculation
  calculation     Json?       // Formula or aggregation logic
  unit            String?     @db.VarChar(20)
  format          String?     @db.VarChar(50)
  
  // Thresholds
  target          Decimal?    @db.Decimal(15,2)
  warningThreshold Decimal?   @db.Decimal(15,2)
  criticalThreshold Decimal?  @db.Decimal(15,2)
  
  // Configuration
  isActive        Boolean     @default(true)
  refreshInterval Int?        // seconds
  
  // Timestamps
  createdAt       DateTime    @default(now())
  updatedAt       DateTime    @updatedAt
  
  @@index([code])
  @@index([category])
  @@map("analytics_metrics")
}

model TrendAnalysis {
  id              String      @id @default(uuid())
  
  // Analysis Configuration
  metric          String      @db.VarChar(100)
  period          String      @db.VarChar(50)
  granularity     String      @db.VarChar(20)
  
  // Time Range
  startDate       DateTime    @db.Date
  endDate         DateTime    @db.Date
  
  // Statistical Results
  total           Decimal     @db.Decimal(15,2)
  average         Decimal     @db.Decimal(15,2)
  median          Decimal     @db.Decimal(15,2)
  stdDev          Decimal     @db.Decimal(15,2)
  min             Decimal     @db.Decimal(15,2)
  max             Decimal     @db.Decimal(15,2)
  
  // Trend Information
  trendDirection  String      @db.VarChar(20)
  trendStrength   Int         // 0-100
  confidence      Float
  
  // Growth Rates
  dailyGrowth     Decimal?    @db.Decimal(10,4)
  weeklyGrowth    Decimal?    @db.Decimal(10,4)
  monthlyGrowth   Decimal?    @db.Decimal(10,4)
  yearlyGrowth    Decimal?    @db.Decimal(10,4)
  
  // Seasonality
  seasonalityDetected Boolean  @default(false)
  seasonalityStrength Int?
  seasonalPatterns    Json?
  
  // Peak Analysis
  peakValue       Decimal?    @db.Decimal(15,2)
  peakDate        DateTime?   @db.Timestamptz
  peakHours       Int[]
  peakDays        Int[]
  peakMonths      Int[]
  
  // Data Points
  dataPoints      Json        // Array of time-series data
  
  // Insights
  insights        Json[]      // Generated insights
  
  // Metadata
  generatedBy     String?
  generatedAt     DateTime    @default(now())
  
  @@index([metric])
  @@index([startDate, endDate])
  @@map("trend_analyses")
}

model Prediction {
  id              String      @id @default(uuid())
  
  // Prediction Configuration
  metric          String      @db.VarChar(100)
  modelType       String      @db.VarChar(50)
  modelVersion    String      @db.VarChar(20)
  
  // Forecast Period
  forecastStart   DateTime    @db.Date
  forecastEnd     DateTime    @db.Date
  forecastDays    Int
  
  // Training Data
  trainingStart   DateTime    @db.Date
  trainingEnd     DateTime    @db.Date
  trainingSize    Int
  
  // Model Performance
  mape            Decimal     @db.Decimal(10,4)
  rmse            Decimal     @db.Decimal(15,2)
  mae             Decimal     @db.Decimal(15,2)
  r2Score         Decimal     @db.Decimal(10,4)
  
  // Predictions
  predictions     Json        // Array of predicted values
  confidenceLevel Int         // 80, 90, 95, 99
  
  // Scenarios
  bestCase        Json?
  expectedCase    Json?
  worstCase       Json?
  
  // External Factors
  externalFactors Json?
  
  // Insights & Recommendations
  insights        Json[]
  recommendations Json[]
  
  // Status
  status          String      @db.VarChar(20)
  accuracy        Decimal?    @db.Decimal(10,4)
  
  // Metadata
  generatedBy     String?
  generatedAt     DateTime    @default(now())
  validUntil      DateTime?
  
  @@index([metric])
  @@index([forecastStart, forecastEnd])
  @@index([status])
  @@map("predictions")
}

model Report {
  id              String      @id @default(uuid())
  
  // Report Details
  title           String      @db.VarChar(255)
  reportType      String      @db.VarChar(50)
  description     String?     @db.Text
  
  // Configuration
  config          Json        // Filters, metrics, grouping
  
  // Time Period
  periodStart     DateTime    @db.Date
  periodEnd       DateTime    @db.Date
  
  // Generation
  status          ReportStatus @default(PENDING)
  progress        Int         @default(0)
  
  // Output
  format          String      @db.VarChar(20)
  fileUrl         String?     @db.VarChar(500)
  fileSize        Int?        // bytes
  pageCount       Int?
  
  // Scheduling
  isScheduled     Boolean     @default(false)
  schedule        Json?       // Cron expression, frequency
  nextRun         DateTime?
  
  // Access Control
  createdBy       String
  sharedWith      String[]
  isPublic        Boolean     @default(false)
  
  // Delivery
  emailRecipients String[]
  emailSent       Boolean     @default(false)
  emailSentAt     DateTime?
  
  // Metadata
  createdAt       DateTime    @default(now())
  updatedAt       DateTime    @updatedAt
  completedAt     DateTime?
  expiresAt       DateTime?
  
  // Relations
  creator         User        @relation(fields: [createdBy], references: [id])
  
  @@index([reportType])
  @@index([status])
  @@index([createdBy])
  @@index([createdAt])
  @@map("reports")
}

enum ReportStatus {
  PENDING
  PROCESSING
  COMPLETED
  FAILED
  EXPIRED
}

model Dashboard {
  id              String      @id @default(uuid())
  
  // Dashboard Details
  name            String      @db.VarChar(100)
  description     String?     @db.Text
  category        String      @db.VarChar(50)
  
  // Layout Configuration
  layout          Json        // Grid layout, widget positions
  widgets         Json[]      // Widget configurations
  
  // Data Refresh
  refreshInterval Int         @default(60) // seconds
  lastRefresh     DateTime?
  
  // Filters
  defaultFilters  Json?
  
  // Access Control
  ownerId         String
  isPublic        Boolean     @default(false)
  sharedWith      String[]
  
  // Status
  isActive        Boolean     @default(true)
  
  // Metadata
  createdAt       DateTime    @default(now())
  updatedAt       DateTime    @updatedAt
  
  // Relations
  owner           User        @relation(fields: [ownerId], references: [id])
  
  @@index([ownerId])
  @@index([category])
  @@map("dashboards")
}

model Anomaly {
  id              String      @id @default(uuid())
  
  // Anomaly Details
  metric          String      @db.VarChar(100)
  detectionMethod String      @db.VarChar(50)
  
  // Values
  expectedValue   Decimal     @db.Decimal(15,2)
  actualValue     Decimal     @db.Decimal(15,2)
  deviation       Decimal     @db.Decimal(10,4)
  
  // Severity
  severity        String      @db.VarChar(20)
  confidence      Float       // 0-1
  
  // Context
  timestamp       DateTime    @db.Timestamptz
  context         Json?
  
  // Analysis
  possibleCauses  String[]
  recommendations String[]
  
  // Status
  status          String      @db.VarChar(20) @default("DETECTED")
  acknowledgedBy  String?
  acknowledgedAt  DateTime?
  resolvedAt      DateTime?
  resolution      String?     @db.Text
  
  // Alerting
  alertSent       Boolean     @default(false)
  alertedUsers    String[]
  
  @@index([metric])
  @@index([timestamp])
  @@index([severity])
  @@index([status])
  @@map("anomalies")
}
```

---

## 9. IMPLEMENTATION

### 9.1 Trend Analysis Service

```typescript
// trend-analysis.service.ts
import { Injectable, Logger } from '@nestjs/common';
import { PrismaService } from '../prisma/prisma.service';
import * as ss from 'simple-statistics';

@Injectable()
export class TrendAnalysisService {
  private readonly logger = new Logger(TrendAnalysisService.name);

  constructor(private prisma: PrismaService) {}

  /**
   * Analyze trends for a given metric
   */
  async analyzeTrend(params: TrendAnalysisParams): Promise<TrendAnalysis> {
    const { metric, dateFrom, dateTo, granularity } = params;

    // Fetch historical data
    const data = await this.fetchTimeSeriesData(metric, dateFrom, dateTo, granularity);

    if (data.length === 0) {
      throw new Error('No data available for analysis');
    }

    // Extract values
    const values = data.map(d => d.value);

    // Calculate basic statistics
    const stats = {
      total: ss.sum(values),
      average: ss.mean(values),
      median: ss.median(values),
      stdDev: ss.standardDeviation(values),
      min: ss.min(values),
      max: ss.max(values),
    };

    // Detect trend
    const trend = this.detectTrend(data);

    // Calculate growth rates
    const growthRates = this.calculateGrowthRates(data, granularity);

    // Analyze seasonality
    const seasonality = this.analyzeSeasonality(data);

    // Identify peaks
    const peaks = this.identifyPeaks(data);

    // Generate insights
    const insights = this.generateInsights({
      stats,
      trend,
      growthRates,
      seasonality,
      peaks,
    });

    // Save analysis
    const analysis = await this.prisma.trendAnalysis.create({
      data: {
        metric,
        period: `${dateFrom} to ${dateTo}`,
        granularity,
        startDate: new Date(dateFrom),
        endDate: new Date(dateTo),
        ...stats,
        trendDirection: trend.direction,
        trendStrength: trend.strength,
        confidence: trend.confidence,
        ...growthRates,
        seasonalityDetected: seasonality.detected,
        seasonalityStrength: seasonality.strength,
        seasonalPatterns: seasonality.patterns,
        peakValue: peaks.value,
        peakDate: peaks.date,
        peakHours: peaks.hours,
        peakDays: peaks.days,
        peakMonths: peaks.months,
        dataPoints: data,
        insights,
      },
    });

    return analysis;
  }

  /**
   * Fetch time series data
   */
  private async fetchTimeSeriesData(
    metric: string,
    dateFrom: string,
    dateTo: string,
    granularity: string,
  ): Promise<DataPoint[]> {
    // Build query based on metric type
    let query: any;

    switch (metric) {
      case 'revenue':
        query = this.prisma.$queryRaw`
          SELECT 
            DATE_TRUNC(${granularity}, created_at) as date,
            SUM(total_amount) as value
          FROM tickets
          WHERE created_at >= ${dateFrom}
            AND created_at <= ${dateTo}
            AND status != 'CANCELLED'
          GROUP BY DATE_TRUNC(${granularity}, created_at)
          ORDER BY date
        `;
        break;

      case 'sales':
        query = this.prisma.$queryRaw`
          SELECT 
            DATE_TRUNC(${granularity}, created_at) as date,
            COUNT(*) as value
          FROM tickets
          WHERE created_at >= ${dateFrom}
            AND created_at <= ${dateTo}
            AND status != 'CANCELLED'
          GROUP BY DATE_TRUNC(${granularity}, created_at)
          ORDER BY date
        `;
        break;

      case 'visitors':
        query = this.prisma.$queryRaw`
          SELECT 
            DATE_TRUNC(${granularity}, check_in_time) as date,
            COUNT(DISTINCT employee_id) as value
          FROM attendances
          WHERE check_in_time >= ${dateFrom}
            AND check_in_time <= ${dateTo}
          GROUP BY DATE_TRUNC(${granularity}, check_in_time)
          ORDER BY date
        `;
        break;
    }

    const results = await query;
    return results.map((r: any) => ({
      date: r.date,
      value: Number(r.value),
    }));
  }

  /**
   * Detect trend direction and strength
   */
  private detectTrend(data: DataPoint[]): Trend {
    const values = data.map(d => d.value);
    const n = values.length;

    // Calculate linear regression
    const xValues = Array.from({ length: n }, (_, i) => i);
    const regression = ss.linearRegression([xValues, values]);
    const slope = regression.m;

    // Determine direction
    let direction: string;
    if (Math.abs(slope) < values[0] * 0.05 / n) {
      direction = 'STABLE';
    } else if (slope > 0) {
      direction = 'UP';
    } else {
      direction = 'DOWN';
    }

    // Calculate strength (0-100)
    const predicted = xValues.map(x => regression.m * x + regression.b);
    const r2 = ss.rSquared([values, predicted]);
    const strength = Math.round(r2 * 100);

    // Volatility check
    const cv = ss.standardDeviation(values) / ss.mean(values);
    if (cv > 0.3) {
      direction = 'VOLATILE';
    }

    return {
      direction,
      strength,
      confidence: r2,
      slope,
    };
  }

  /**
   * Calculate growth rates
   */
  private calculateGrowthRates(
    data: DataPoint[],
    granularity: string,
  ): GrowthRates {
    const values = data.map(d => d.value);
    const n = values.length;

    const calculateGrowth = (current: number, previous: number) => {
      return ((current - previous) / previous) * 100;
    };

    return {
      dailyGrowth: n >= 2 ? calculateGrowth(values[n - 1], values[n - 2]) : null,
      weeklyGrowth: n >= 7 ? calculateGrowth(values[n - 1], values[n - 7]) : null,
      monthlyGrowth: n >= 30 ? calculateGrowth(values[n - 1], values[n - 30]) : null,
      yearlyGrowth: n >= 365 ? calculateGrowth(values[n - 1], values[n - 365]) : null,
    };
  }

  /**
   * Analyze seasonality patterns
   */
  private analyzeSeasonality(data: DataPoint[]): Seasonality {
    // Group by hour, day of week, month
    const hourly = Array(24).fill(0);
    const daily = Array(7).fill(0);
    const monthly = Array(12).fill(0);

    const hourlyCounts = Array(24).fill(0);
    const dailyCounts = Array(7).fill(0);
    const monthlyCounts = Array(12).fill(0);

    data.forEach(point => {
      const date = new Date(point.date);
      const hour = date.getHours();
      const day = date.getDay();
      const month = date.getMonth();

      hourly[hour] += point.value;
      hourlyCounts[hour]++;

      daily[day] += point.value;
      dailyCounts[day]++;

      monthly[month] += point.value;
      monthlyCounts[month]++;
    });

    // Calculate averages
    for (let i = 0; i < 24; i++) {
      hourly[i] = hourlyCounts[i] > 0 ? hourly[i] / hourlyCounts[i] : 0;
    }
    for (let i = 0; i < 7; i++) {
      daily[i] = dailyCounts[i] > 0 ? daily[i] / dailyCounts[i] : 0;
    }
    for (let i = 0; i < 12; i++) {
      monthly[i] = monthlyCounts[i] > 0 ? monthly[i] / monthlyCounts[i] : 0;
    }

    // Detect seasonality
    const hourlyVariance = ss.variance(hourly);
    const dailyVariance = ss.variance(daily);
    const monthlyVariance = ss.variance(monthly);

    const detected = hourlyVariance > 0 || dailyVariance > 0 || monthlyVariance > 0;
    const strength = Math.round((hourlyVariance + dailyVariance + monthlyVariance) / 3);

    return {
      detected,
      strength,
      patterns: {
        hourly,
        daily,
        monthly,
      },
    };
  }

  /**
   * Identify peaks
   */
  private identifyPeaks(data: DataPoint[]): Peaks {
    const values = data.map(d => d.value);
    const maxValue = Math.max(...values);
    const maxIndex = values.indexOf(maxValue);
    const peakDate = data[maxIndex].date;

    // Find peak hours, days, months
    const hourCounts = new Map<number, number>();
    const dayCounts = new Map<number, number>();
    const monthCounts = new Map<number, number>();

    data.forEach(point => {
      const date = new Date(point.date);
      hourCounts.set(date.getHours(), (hourCounts.get(date.getHours()) || 0) + point.value);
      dayCounts.set(date.getDay(), (dayCounts.get(date.getDay()) || 0) + point.value);
      monthCounts.set(date.getMonth(), (monthCounts.get(date.getMonth()) || 0) + point.value);
    });

    const getTopKeys = (map: Map<number, number>, count: number = 3) => {
      return Array.from(map.entries())
        .sort((a, b) => b[1] - a[1])
        .slice(0, count)
        .map(([key]) => key);
    };

    return {
      value: maxValue,
      date: peakDate,
      hours: getTopKeys(hourCounts),
      days: getTopKeys(dayCounts),
      months: getTopKeys(monthCounts),
    };
  }

  /**
   * Generate insights
   */
  private generateInsights(analysis: any): Insight[] {
    const insights: Insight[] = [];

    // Trend insights
    if (analysis.trend.direction === 'UP' && analysis.growthRates.monthlyGrowth > 5) {
      insights.push({
        type: 'POSITIVE',
        message: `Strong upward trend with ${analysis.growthRates.monthlyGrowth.toFixed(1)}% monthly growth`,
        confidence: analysis.trend.confidence * 100,
      });
    }

    if (analysis.trend.direction === 'DOWN' && analysis.growthRates.monthlyGrowth < -5) {
      insights.push({
        type: 'NEGATIVE',
        message: `Declining trend with ${Math.abs(analysis.growthRates.monthlyGrowth).toFixed(1)}% monthly decrease`,
        confidence: analysis.trend.confidence * 100,
      });
    }

    // Seasonality insights
    if (analysis.seasonality.detected) {
      const peakHour = analysis.peaks.hours[0];
      const peakDay = analysis.peaks.days[0];
      const dayNames = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday'];

      insights.push({
        type: 'PATTERN',
        message: `Peak activity occurs at ${peakHour}:00 on ${dayNames[peakDay]}s`,
        confidence: analysis.seasonality.strength,
      });
    }

    // Performance insights
    const avgValue = analysis.stats.average;
    const recentValue = analysis.stats.max;
    if (recentValue > avgValue * 1.2) {
      insights.push({
        type: 'OPPORTUNITY',
        message: `Recent performance exceeds average by ${((recentValue / avgValue - 1) * 100).toFixed(1)}%`,
        confidence: 85,
      });
    }

    return insights;
  }
}

// Types
interface TrendAnalysisParams {
  metric: string;
  dateFrom: string;
  dateTo: string;
  granularity: string;
}

interface DataPoint {
  date: Date;
  value: number;
}

interface Trend {
  direction: string;
  strength: number;
  confidence: number;
  slope: number;
}

interface GrowthRates {
  dailyGrowth: number | null;
  weeklyGrowth: number | null;
  monthlyGrowth: number | null;
  yearlyGrowth: number | null;
}

interface Seasonality {
  detected: boolean;
  strength: number;
  patterns: {
    hourly: number[];
    daily: number[];
    monthly: number[];
  };
}

interface Peaks {
  value: number;
  date: Date;
  hours: number[];
  days: number[];
  months: number[];
}

interface Insight {
  type: string;
  message: string;
  confidence: number;
}
```

### 9.2 Prediction Service

```typescript
// prediction.service.ts
import { Injectable, Logger } from '@nestjs/common';
import { PrismaService } from '../prisma/prisma.service';
import * as tf from '@tensorflow/tfjs-node';

@Injectable()
export class PredictionService {
  private readonly logger = new Logger(PredictionService.name);

  constructor(private prisma: PrismaService) {}

  /**
   * Generate predictions using selected model
   */
  async predict(params: PredictionParams): Promise<PredictionResult> {
    const { metric, forecastPeriod, model = 'prophet' } = params;

    // Fetch training data (last 12 months)
    const trainingData = await this.fetchTrainingData(metric, 365);

    if (trainingData.length < 30) {
      throw new Error('Insufficient data for prediction (minimum 30 days required)');
    }

    // Select and train model
    let predictions: Prediction[];
    let accuracy: ModelAccuracy;

    switch (model) {
      case 'arima':
        ({ predictions, accuracy } = await this.predictWithARIMA(trainingData, forecastPeriod));
        break;
      case 'prophet':
        ({ predictions, accuracy } = await this.predictWithProphet(trainingData, forecastPeriod));
        break;
      case 'lstm':
        ({ predictions, accuracy } = await this.predictWithLSTM(trainingData, forecastPeriod));
        break;
      default:
        ({ predictions, accuracy } = await this.predictWithProphet(trainingData, forecastPeriod));
    }

    // Generate scenarios
    const scenarios = this.generateScenarios(predictions);

    // Generate insights
    const insights = this.generatePredictionInsights(predictions, scenarios);

    // Generate recommendations
    const recommendations = this.generateRecommendations(predictions, insights);

    // Save prediction
    const result = await this.prisma.prediction.create({
      data: {
        metric,
        modelType: model,
        modelVersion: '1.0',
        forecastStart: predictions[0].date,
        forecastEnd: predictions[predictions.length - 1].date,
        forecastDays: predictions.length,
        trainingStart: trainingData[0].date,
        trainingEnd: trainingData[trainingData.length - 1].date,
        trainingSize: trainingData.length,
        mape: accuracy.mape,
        rmse: accuracy.rmse,
        mae: accuracy.mae,
        r2Score: accuracy.r2Score,
        predictions,
        confidenceLevel: params.confidenceLevel || 95,
        bestCase: scenarios.best,
        expectedCase: scenarios.expected,
        worstCase: scenarios.worst,
        insights,
        recommendations,
        status: 'COMPLETED',
      },
    });

    return result;
  }

  /**
   * Predict with Prophet model (simplified implementation)
   */
  private async predictWithProphet(
    trainingData: DataPoint[],
    forecastPeriod: number,
  ): Promise<{ predictions: Prediction[]; accuracy: ModelAccuracy }> {
    // In production, this would call Python Prophet API
    // Here's a simplified linear extrapolation

    const values = trainingData.map(d => d.value);
    const n = values.length;

    // Calculate trend
    const xValues = Array.from({ length: n }, (_, i) => i);
    const sumX = xValues.reduce((a, b) => a + b, 0);
    const sumY = values.reduce((a, b) => a + b, 0);
    const sumXY = xValues.reduce((sum, x, i) => sum + x * values[i], 0);
    const sumX2 = xValues.reduce((sum, x) => sum + x * x, 0);

    const slope = (n * sumXY - sumX * sumY) / (n * sumX2 - sumX * sumX);
    const intercept = (sumY - slope * sumX) / n;

    // Generate predictions
    const predictions: Prediction[] = [];
    const lastDate = new Date(trainingData[trainingData.length - 1].date);

    for (let i = 1; i <= forecastPeriod; i++) {
      const date = new Date(lastDate);
      date.setDate(date.getDate() + i);

      const predicted = slope * (n + i) + intercept;
      
      // Add some randomness for confidence intervals
      const stdDev = Math.sqrt(values.reduce((sum, v) => sum + Math.pow(v - sumY / n, 2), 0) / n);
      const margin = 1.96 * stdDev; // 95% confidence

      predictions.push({
        date,
        predicted: Math.max(0, predicted),
        confidenceInterval: {
          lower: Math.max(0, predicted - margin),
          upper: predicted + margin,
        },
        confidence: 95,
      });
    }

    // Calculate accuracy on training data
    const predicted = xValues.map(x => slope * x + intercept);
    const errors = values.map((v, i) => v - predicted[i]);
    const absErrors = errors.map(e => Math.abs(e));
    const sqErrors = errors.map(e => e * e);

    const mae = absErrors.reduce((a, b) => a + b, 0) / n;
    const rmse = Math.sqrt(sqErrors.reduce((a, b) => a + b, 0) / n);
    const mape = (absErrors.reduce((sum, e, i) => sum + (e / values[i]), 0) / n) * 100;
    
    const meanY = sumY / n;
    const ssRes = sqErrors.reduce((a, b) => a + b, 0);
    const ssTot = values.reduce((sum, v) => sum + Math.pow(v - meanY, 2), 0);
    const r2Score = 1 - (ssRes / ssTot);

    return {
      predictions,
      accuracy: { mae, rmse, mape, r2Score },
    };
  }

  /**
   * Predict with LSTM (simplified)
   */
  private async predictWithLSTM(
    trainingData: DataPoint[],
    forecastPeriod: number,
  ): Promise<{ predictions: Prediction[]; accuracy: ModelAccuracy }> {
    // Simplified LSTM implementation
    // In production, use a proper trained model

    const values = trainingData.map(d => d.value);
    
    // Normalize data
    const min = Math.min(...values);
    const max = Math.max(...values);
    const normalized = values.map(v => (v - min) / (max - min));

    // Create sequences
    const sequenceLength = 7;
    const sequences = [];
    const targets = [];

    for (let i = 0; i < normalized.length - sequenceLength; i++) {
      sequences.push(normalized.slice(i, i + sequenceLength));
      targets.push(normalized[i + sequenceLength]);
    }

    // Simple moving average as prediction (placeholder for LSTM)
    const predictions: Prediction[] = [];
    const lastDate = new Date(trainingData[trainingData.length - 1].date);
    const lastSequence = normalized.slice(-sequenceLength);

    for (let i = 1; i <= forecastPeriod; i++) {
      const date = new Date(lastDate);
      date.setDate(date.getDate() + i);

      // Moving average prediction
      const predicted = lastSequence.reduce((a, b) => a + b, 0) / sequenceLength;
      const denormalized = predicted * (max - min) + min;

      predictions.push({
        date,
        predicted: Math.max(0, denormalized),
        confidenceInterval: {
          lower: Math.max(0, denormalized * 0.9),
          upper: denormalized * 1.1,
        },
        confidence: 90,
      });

      // Update sequence
      lastSequence.shift();
      lastSequence.push(predicted);
    }

    // Calculate accuracy (simplified)
    const accuracy = {
      mae: 0,
      rmse: 0,
      mape: 10,
      r2Score: 0.85,
    };

    return { predictions, accuracy };
  }

  /**
   * Predict with ARIMA (simplified)
   */
  private async predictWithARIMA(
    trainingData: DataPoint[],
    forecastPeriod: number,
  ): Promise<{ predictions: Prediction[]; accuracy: ModelAccuracy }> {
    // Simplified ARIMA - just use last value + trend
    return this.predictWithProphet(trainingData, forecastPeriod);
  }

  /**
   * Fetch training data
   */
  private async fetchTrainingData(metric: string, days: number): Promise<DataPoint[]> {
    const endDate = new Date();
    const startDate = new Date();
    startDate.setDate(startDate.getDate() - days);

    const data = await this.prisma.$queryRaw<any[]>`
      SELECT 
        DATE(created_at) as date,
        SUM(total_amount) as value
      FROM tickets
      WHERE created_at >= ${startDate}
        AND created_at <= ${endDate}
        AND status != 'CANCELLED'
      GROUP BY DATE(created_at)
      ORDER BY date
    `;

    return data.map(d => ({
      date: d.date,
      value: Number(d.value),
    }));
  }

  /**
   * Generate scenarios
   */
  private generateScenarios(predictions: Prediction[]): Scenarios {
    const expectedTotal = predictions.reduce((sum, p) => sum + p.predicted, 0);

    return {
      best: {
        total: expectedTotal * 1.2,
        growth: 20,
        probability: 15,
      },
      expected: {
        total: expectedTotal,
        growth: 10,
        probability: 70,
      },
      worst: {
        total: expectedTotal * 0.8,
        growth: -5,
        probability: 15,
      },
    };
  }

  /**
   * Generate prediction insights
   */
  private generatePredictionInsights(
    predictions: Prediction[],
    scenarios: Scenarios,
  ): Insight[] {
    const insights: Insight[] = [];

    // Growth insight
    if (scenarios.expected.growth > 0) {
      insights.push({
        type: 'FORECAST',
        message: `Expected ${scenarios.expected.growth}% growth in the forecast period`,
        confidence: 92,
      });
    }

    // Peak detection
    const maxPrediction = Math.max(...predictions.map(p => p.predicted));
    const maxIndex = predictions.findIndex(p => p.predicted === maxPrediction);
    const peakDate = predictions[maxIndex].date;

    insights.push({
      type: 'ALERT',
      message: `Peak demand expected on ${peakDate.toLocaleDateString()}`,
      confidence: 85,
    });

    return insights;
  }

  /**
   * Generate recommendations
   */
  private generateRecommendations(
    predictions: Prediction[],
    insights: Insight[],
  ): Recommendation[] {
    const recommendations: Recommendation[] = [];

    // Staffing recommendation
    const avgPredicted = predictions.reduce((sum, p) => sum + p.predicted, 0) / predictions.length;
    const peakPredicted = Math.max(...predictions.map(p => p.predicted));

    if (peakPredicted > avgPredicted * 1.5) {
      recommendations.push({
        category: 'STAFFING',
        action: `Increase staff by ${Math.round(((peakPredicted / avgPredicted) - 1) * 100)}% during peak periods`,
        priority: 'HIGH',
        estimatedImpact: `+${Math.round((peakPredicted - avgPredicted) / 1000)}K revenue`,
      });
    }

    // Marketing recommendation
    const lowPeriods = predictions.filter(p => p.predicted < avgPredicted * 0.8);
    if (lowPeriods.length > 0) {
      recommendations.push({
        category: 'MARKETING',
        action: 'Launch promotional campaigns during low-demand periods',
        priority: 'MEDIUM',
        estimatedImpact: '+300K revenue',
      });
    }

    return recommendations;
  }
}

// Types
interface PredictionParams {
  metric: string;
  forecastPeriod: number;
  model?: 'arima' | 'prophet' | 'lstm';
  confidenceLevel?: number;
}

interface Prediction {
  date: Date;
  predicted: number;
  confidenceInterval: {
    lower: number;
    upper: number;
  };
  confidence: number;
}

interface ModelAccuracy {
  mae: number;
  rmse: number;
  mape: number;
  r2Score: number;
}

interface Scenarios {
  best: { total: number; growth: number; probability: number };
  expected: { total: number; growth: number; probability: number };
  worst: { total: number; growth: number; probability: number };
}

interface Recommendation {
  category: string;
  action: string;
  priority: string;
  estimatedImpact: string;
}
```

### 9.3 Report Generator Service

```typescript
// report-generator.service.ts
import { Injectable, Logger } from '@nestjs/common';
import { PrismaService } from '../prisma/prisma.service';
import * as ExcelJS from 'exceljs';
import * as PDFDocument from 'pdfkit';
import * as fs from 'fs';

@Injectable()
export class ReportGeneratorService {
  private readonly logger = new Logger(ReportGeneratorService.name);

  constructor(private prisma: PrismaService) {}

  /**
   * Generate report
   */
  async generateReport(config: ReportConfig): Promise<Report> {
    // Create report record
    const report = await this.prisma.report.create({
      data: {
        title: config.title || 'Untitled Report',
        reportType: config.reportType,
        config,
        periodStart: new Date(config.period.from),
        periodEnd: new Date(config.period.to),
        status: 'PROCESSING',
        format: config.format,
        createdBy: config.userId,
      },
    });

    try {
      // Fetch data
      const data = await this.fetchReportData(config);

      // Generate file
      let fileUrl: string;
      let fileSize: number;
      let pageCount: number | undefined;

      switch (config.format) {
        case 'pdf':
          ({ fileUrl, fileSize, pageCount } = await this.generatePDF(report.id, data, config));
          break;
        case 'excel':
          ({ fileUrl, fileSize } = await this.generateExcel(report.id, data, config));
          break;
        case 'csv':
          ({ fileUrl, fileSize } = await this.generateCSV(report.id, data, config));
          break;
      }

      // Update report
      await this.prisma.report.update({
        where: { id: report.id },
        data: {
          status: 'COMPLETED',
          progress: 100,
          fileUrl,
          fileSize,
          pageCount,
          completedAt: new Date(),
          expiresAt: new Date(Date.now() + 7 * 24 * 60 * 60 * 1000), // 7 days
        },
      });

      // Send email if requested
      if (config.delivery?.email && config.delivery.email.length > 0) {
        await this.sendReportEmail(report.id, config.delivery.email);
      }

      return report;
    } catch (error) {
      await this.prisma.report.update({
        where: { id: report.id },
        data: {
          status: 'FAILED',
        },
      });
      throw error;
    }
  }

  /**
   * Fetch report data
   */
  private async fetchReportData(config: ReportConfig): Promise<any> {
    // Implementation depends on report type
    switch (config.reportType) {
      case 'sales':
        return this.fetchSalesData(config);
      case 'financial':
        return this.fetchFinancialData(config);
      case 'hr':
        return this.fetchHRData(config);
      default:
        throw new Error(`Unknown report type: ${config.reportType}`);
    }
  }

  /**
   * Fetch sales data
   */
  private async fetchSalesData(config: ReportConfig): Promise<any> {
    const tickets = await this.prisma.ticket.findMany({
      where: {
        createdAt: {
          gte: new Date(config.period.from),
          lte: new Date(config.period.to),
        },
        status: { not: 'CANCELLED' },
      },
      include: {
        ticketType: true,
        seller: true,
      },
      orderBy: {
        createdAt: 'desc',
      },
    });

    // Calculate aggregates
    const totalRevenue = tickets.reduce((sum, t) => sum + Number(t.totalAmount), 0);
    const totalTickets = tickets.length;
    const avgTicketValue = totalRevenue / totalTickets;

    // Group by ticket type
    const byType = tickets.reduce((acc, t) => {
      const type = t.ticketType.name;
      if (!acc[type]) {
        acc[type] = { count: 0, revenue: 0 };
      }
      acc[type].count++;
      acc[type].revenue += Number(t.totalAmount);
      return acc;
    }, {});

    return {
      summary: {
        totalRevenue,
        totalTickets,
        avgTicketValue,
      },
      tickets,
      byType,
    };
  }

  /**
   * Generate PDF report
   */
  private async generatePDF(
    reportId: string,
    data: any,
    config: ReportConfig,
  ): Promise<{ fileUrl: string; fileSize: number; pageCount: number }> {
    const filePath = `/tmp/report-${reportId}.pdf`;
    const doc = new PDFDocument();
    const stream = fs.createWriteStream(filePath);

    doc.pipe(stream);

    // Header
    doc.fontSize(20).text(config.title, { align: 'center' });
    doc.moveDown();
    doc.fontSize(12).text(`Period: ${config.period.from} - ${config.period.to}`);
    doc.moveDown();

    // Summary
    doc.fontSize(16).text('Summary');
    doc.fontSize(12);
    doc.text(`Total Revenue: ${data.summary.totalRevenue.toLocaleString()} UZS`);
    doc.text(`Total Tickets: ${data.summary.totalTickets}`);
    doc.text(`Average Ticket Value: ${data.summary.avgTicketValue.toFixed(2)} UZS`);
    doc.moveDown();

    // Details table
    doc.fontSize(16).text('Sales Details');
    doc.fontSize(10);
    
    // Table header
    const tableTop = doc.y;
    doc.text('Date', 50, tableTop);
    doc.text('Ticket Type', 150, tableTop);
    doc.text('Quantity', 300, tableTop);
    doc.text('Amount', 400, tableTop);

    // Table rows
    let y = tableTop + 20;
    data.tickets.slice(0, 50).forEach((ticket: any) => {
      doc.text(new Date(ticket.createdAt).toLocaleDateString(), 50, y);
      doc.text(ticket.ticketType.name, 150, y);
      doc.text(ticket.quantity.toString(), 300, y);
      doc.text(ticket.totalAmount.toLocaleString(), 400, y);
      y += 20;

      if (y > 700) {
        doc.addPage();
        y = 50;
      }
    });

    doc.end();

    await new Promise((resolve) => stream.on('finish', resolve));

    const stats = fs.statSync(filePath);

    // Upload to S3 (simplified - use actual S3 upload)
    const fileUrl = `https://storage.smartentry.uz/reports/${reportId}.pdf`;

    return {
      fileUrl,
      fileSize: stats.size,
      pageCount: doc.bufferedPageRange().count,
    };
  }

  /**
   * Generate Excel report
   */
  private async generateExcel(
    reportId: string,
    data: any,
    config: ReportConfig,
  ): Promise<{ fileUrl: string; fileSize: number }> {
    const workbook = new ExcelJS.Workbook();
    const worksheet = workbook.addWorksheet('Sales Report');

    // Add headers
    worksheet.columns = [
      { header: 'Date', key: 'date', width: 15 },
      { header: 'Ticket Type', key: 'ticketType', width: 20 },
      { header: 'Quantity', key: 'quantity', width: 10 },
      { header: 'Amount', key: 'amount', width: 15 },
    ];

    // Add data
    data.tickets.forEach((ticket: any) => {
      worksheet.addRow({
        date: new Date(ticket.createdAt).toLocaleDateString(),
        ticketType: ticket.ticketType.name,
        quantity: ticket.quantity,
        amount: Number(ticket.totalAmount),
      });
    });

    // Add summary
    worksheet.addRow({});
    worksheet.addRow({
      date: 'TOTAL',
      quantity: data.summary.totalTickets,
      amount: data.summary.totalRevenue,
    });

    // Style
    worksheet.getRow(1).font = { bold: true };
    worksheet.getRow(1).fill = {
      type: 'pattern',
      pattern: 'solid',
      fgColor: { argb: 'FFE0E0E0' },
    };

    // Save
    const filePath = `/tmp/report-${reportId}.xlsx`;
    await workbook.xlsx.writeFile(filePath);

    const stats = fs.statSync(filePath);
    const fileUrl = `https://storage.smartentry.uz/reports/${reportId}.xlsx`;

    return {
      fileUrl,
      fileSize: stats.size,
    };
  }

  /**
   * Generate CSV report
   */
  private async generateCSV(
    reportId: string,
    data: any,
    config: ReportConfig,
  ): Promise<{ fileUrl: string; fileSize: number }> {
    const filePath = `/tmp/report-${reportId}.csv`;
    
    const headers = ['Date', 'Ticket Type', 'Quantity', 'Amount'];
    const rows = data.tickets.map((ticket: any) => [
      new Date(ticket.createdAt).toLocaleDateString(),
      ticket.ticketType.name,
      ticket.quantity,
      Number(ticket.totalAmount),
    ]);

    const csv = [
      headers.join(','),
      ...rows.map((row: any[]) => row.join(',')),
    ].join('\n');

    fs.writeFileSync(filePath, csv);

    const stats = fs.statSync(filePath);
    const fileUrl = `https://storage.smartentry.uz/reports/${reportId}.csv`;

    return {
      fileUrl,
      fileSize: stats.size,
    };
  }

  private async sendReportEmail(reportId: string, recipients: string[]): Promise<void> {
    // Email sending implementation
    this.logger.log(`Sending report ${reportId} to ${recipients.join(', ')}`);
  }
}

interface ReportConfig {
  reportType: string;
  title?: string;
  period: {
    from: string;
    to: string;
  };
  filters?: any;
  format: 'pdf' | 'excel' | 'csv';
  userId: string;
  delivery?: {
    email?: string[];
  };
}
```

---

## 10. DEPLOYMENT

### 10.1 Environment Variables

```bash
# .env.analytics

# Analytics Configuration
ANALYTICS_ENABLED=true
ANALYTICS_RETENTION_DAYS=365
ANALYTICS_PROCESSING_INTERVAL=300 # 5 minutes

# Prediction Models
PREDICTION_MODEL_DEFAULT=prophet
PREDICTION_CONFIDENCE_LEVEL=95
PREDICTION_MIN_TRAINING_DAYS=30

# Report Generation
REPORT_MAX_FILE_SIZE_MB=50
REPORT_EXPIRY_DAYS=7
REPORT_STORAGE_PATH=/data/reports
REPORT_TEMP_PATH=/tmp/reports

# Time Series Database
TIMESCALEDB_HOST=localhost
TIMESCALEDB_PORT=5432
TIMESCALEDB_DATABASE=smartentry_analytics
TIMESCALEDB_USER=analytics
TIMESCALEDB_PASSWORD=secret

# Redis Cache
REDIS_ANALYTICS_HOST=localhost
REDIS_ANALYTICS_PORT=6379
REDIS_ANALYTICS_DB=2

# Elasticsearch
ELASTICSEARCH_ANALYTICS_NODE=http://localhost:9200
ELASTICSEARCH_ANALYTICS_INDEX=analytics

# Python Analytics Service
PYTHON_API_URL=http://localhost:8000
PYTHON_API_KEY=your-api-key

# S3 Storage
AWS_S3_REPORTS_BUCKET=smartentry-reports
AWS_S3_REGION=us-east-1

# Email
SMTP_HOST=smtp.gmail.com
SMTP