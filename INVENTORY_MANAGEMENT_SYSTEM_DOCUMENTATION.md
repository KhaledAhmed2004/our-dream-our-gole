# Production-Ready Large-Scale Inventory Management System Documentation

## Table of Contents
1. [Problem Solving & Business Purpose](#problem-solving--business-purpose)
2. [Purpose & Goals](#purpose--goals)
3. [Industry Standard Practices](#industry-standard-practices)
4. [System Architecture Overview](#system-architecture-overview)
5. [Product Management Module](#product-management-module)
6. [POS System Module](#pos-system-module)
7. [Supplier Management Module](#supplier-management-module)
8. [Supplier Order Flow Module](#supplier-order-flow-module)
9. [Stock & Inventory Tracking Module](#stock--inventory-tracking-module)
10. [Discount & Pricing Rules Module](#discount--pricing-rules-module)
11. [Reports & Analytics Module](#reports--analytics-module)
12. [Edge Case Handling](#edge-case-handling)
13. [Security & Scalability Considerations](#security--scalability-considerations)

## Supplier Management Module

### Problem Solved:
Centralizes supplier information, automates communication, tracks performance metrics, and ensures reliable supply chain management for consistent inventory replenishment.

### UX Flow:

#### Step 1: Supplier Registration & Onboarding
**User Journey:**
1. User clicks "Add New Supplier" button
2. System displays supplier registration form
3. User fills basic information (name, contact, address)
4. User adds business details (tax ID, payment terms, credit limit)
5. User uploads required documents (contracts, certifications)
6. System validates information and creates supplier profile
7. Automated welcome email sent to supplier with portal access

#### Step 2: Supplier Performance Tracking
**User Journey:**
1. User navigates to supplier dashboard
2. System displays performance metrics and ratings
3. User can view delivery history, quality scores, pricing trends
4. User can add performance notes and ratings
5. System generates supplier scorecards automatically

#### Step 3: Communication & Document Management
**User Journey:**
1. User selects supplier from list
2. User can send messages, share documents, or schedule meetings
3. All communications logged in supplier history
4. Document version control maintained automatically

### Frontend Behavior:

#### Supplier Dashboard:
```
┌─────────────────────────────────────────────────────────────┐
│ Supplier Management                    [+ Add New Supplier] │
├─────────────────────────────────────────────────────────────┤
│ 🔍 Search Suppliers: [________________] [Category ▼] [Status ▼] │
├─────────────────────────────────────────────────────────────┤
│ ┌─────────────────────────────────────────────────────────┐ │
│ │ 📊 Quick Stats                                          │ │
│ │ Active Suppliers: 45    Pending Orders: 12             │ │
│ │ Top Performer: ABC Corp  Avg Delivery: 3.2 days        │ │
│ └─────────────────────────────────────────────────────────┘ │
│                                                             │
│ ☐ Supplier Name        Category    Rating   Last Order     │
│ ☐ ABC Electronics      Electronics ⭐⭐⭐⭐⭐   2024-01-10     │
│ ☐ XYZ Components       Hardware    ⭐⭐⭐⭐     2024-01-08     │
│ ☐ Global Supplies      General     ⭐⭐⭐       2024-01-05     │
│ ☐ Tech Solutions       Software    ⭐⭐⭐⭐⭐   2024-01-12     │
│                                                             │
│ [Bulk Actions ▼] Selected: 0    Page 1 of 12    [< 1 2 3 >] │
└─────────────────────────────────────────────────────────────┘
```

#### Supplier Profile View:
```
┌─────────────────────────────────────────────────────────────┐
│ ABC Electronics                                    [✏️ Edit] │
├─────────────────────────────────────────────────────────────┤
│ ┌─────────────────┐ ┌─────────────────────────────────────┐ │
│ │ 📊 Performance  │ │ 📞 Contact Information             │ │
│ │ Rating: ⭐⭐⭐⭐⭐  │ │ Contact: John Smith                │ │
│ │ On-time: 98%    │ │ Email: john@abcelectronics.com     │ │
│ │ Quality: 96%    │ │ Phone: +1-555-0123                 │ │
│ │ Orders: 156     │ │ Address: 123 Business Ave          │ │
│ └─────────────────┘ └─────────────────────────────────────┘ │
│                                                             │
│ ┌─────────────────────────────────────────────────────────┐ │
│ │ 📋 Recent Orders                          [View All]    │ │
│ │ PO-2024-001  $15,420.00  Delivered  2024-01-10        │ │
│ │ PO-2024-002  $8,750.00   In Transit 2024-01-12        │ │
│ │ PO-2024-003  $22,100.00  Processing 2024-01-14        │ │
│ └─────────────────────────────────────────────────────────┘ │
│                                                             │
│ ┌─────────────────────────────────────────────────────────┐ │
│ │ 💬 Communication History              [Send Message]    │ │
│ │ 2024-01-14: Order confirmation received                │ │
│ │ 2024-01-12: Delivery schedule updated                  │ │
│ │ 2024-01-10: Quality issue resolved                     │ │
│ └─────────────────────────────────────────────────────────┘ │
│                                                             │
│ [📄 Documents] [📊 Reports] [🛒 Create Order] [📞 Contact]   │
└─────────────────────────────────────────────────────────────┘
```

### Logic & Backend Flow:

#### Supplier Creation API:
```
POST /api/suppliers
{
  "basic_info": {
    "name": "ABC Electronics",
    "business_type": "Corporation",
    "tax_id": "12-3456789",
    "website": "https://abcelectronics.com"
  },
  "contact_info": {
    "primary_contact": "John Smith",
    "email": "john@abcelectronics.com",
    "phone": "+1-555-0123",
    "address": {
      "street": "123 Business Ave",
      "city": "Business City",
      "state": "BC",
      "zip": "12345",
      "country": "USA"
    }
  },
  "business_terms": {
    "payment_terms": "NET_30",
    "credit_limit": 50000.00,
    "currency": "USD",
    "preferred_payment_method": "bank_transfer"
  },
  "categories": ["electronics", "components"],
  "documents": [
    {
      "type": "business_license",
      "file_url": "documents/suppliers/abc_license.pdf"
    }
  ]
}
```

#### Backend Processing:
```javascript
const createSupplier = async (supplierData, userId) => {
  const transaction = await db.sequelize.transaction();
  
  try {
    // Validate business information
    await validateBusinessInfo(supplierData.basic_info);
    
    // Check for duplicate suppliers
    const existingSupplier = await Supplier.findOne({
      where: {
        [Op.or]: [
          { tax_id: supplierData.basic_info.tax_id },
          { email: supplierData.contact_info.email }
        ]
      }
    });
    
    if (existingSupplier) {
      throw new Error("Supplier with this tax ID or email already exists");
    }
    
    // Create supplier record
    const supplier = await Supplier.create({
      name: supplierData.basic_info.name,
      business_type: supplierData.basic_info.business_type,
      tax_id: supplierData.basic_info.tax_id,
      website: supplierData.basic_info.website,
      status: 'active',
      created_by: userId
    }, { transaction });
    
    // Create contact information
    await SupplierContact.create({
      supplier_id: supplier.id,
      contact_type: 'primary',
      name: supplierData.contact_info.primary_contact,
      email: supplierData.contact_info.email,
      phone: supplierData.contact_info.phone,
      is_primary: true
    }, { transaction });
    
    // Create address
    await SupplierAddress.create({
      supplier_id: supplier.id,
      address_type: 'business',
      street: supplierData.contact_info.address.street,
      city: supplierData.contact_info.address.city,
      state: supplierData.contact_info.address.state,
      zip: supplierData.contact_info.address.zip,
      country: supplierData.contact_info.address.country,
      is_primary: true
    }, { transaction });
    
    // Create business terms
    await SupplierTerms.create({
      supplier_id: supplier.id,
      payment_terms: supplierData.business_terms.payment_terms,
      credit_limit: supplierData.business_terms.credit_limit,
      currency: supplierData.business_terms.currency,
      preferred_payment_method: supplierData.business_terms.preferred_payment_method
    }, { transaction });
    
    // Associate categories
    if (supplierData.categories && supplierData.categories.length > 0) {
      const categories = await Category.findAll({
        where: { name: { [Op.in]: supplierData.categories } }
      });
      
      await supplier.setCategories(categories, { transaction });
    }
    
    // Process documents
    if (supplierData.documents && supplierData.documents.length > 0) {
      const documentRecords = supplierData.documents.map(doc => ({
        supplier_id: supplier.id,
        document_type: doc.type,
        file_url: doc.file_url,
        uploaded_by: userId,
        uploaded_at: new Date()
      }));
      
      await SupplierDocument.bulkCreate(documentRecords, { transaction });
    }
    
    // Initialize performance metrics
    await SupplierPerformance.create({
      supplier_id: supplier.id,
      total_orders: 0,
      on_time_delivery_rate: 0,
      quality_rating: 0,
      average_lead_time: 0,
      last_updated: new Date()
    }, { transaction });
    
    await transaction.commit();
    
    // Send welcome email
    await sendSupplierWelcomeEmail(supplier);
    
    // Trigger events
    eventBus.emit('supplier.created', { supplier, user_id: userId });
    
    return { success: true, supplier };
    
  } catch (error) {
    await transaction.rollback();
    throw error;
  }
};
```

### Edge Case Handling:

#### 1. Supplier Communication Failures:
- **Problem:** Email delivery failures, supplier portal downtime
- **Solution:** Multiple communication channels, retry mechanisms, manual fallback options
- **Implementation:** Queue-based messaging with exponential backoff, SMS/phone backup

#### 2. Approval Workflow Bottlenecks:
- **Problem:** Approvers unavailable, vacation periods, urgent orders
- **Solution:** Delegate approval authority, emergency approval processes, escalation rules
- **Implementation:** Auto-delegation after timeout, emergency override with audit trail

#### 3. Currency Fluctuation Impact:
- **Problem:** Exchange rate changes between order creation and payment
- **Solution:** Currency hedging, rate locks, automatic adjustments
- **Implementation:** Real-time rate monitoring, configurable tolerance thresholds

#### 4. Supplier Performance Degradation:
- **Problem:** Declining delivery times, quality issues, price increases
- **Solution:** Automated alerts, alternative supplier suggestions, performance improvement plans
- **Implementation:** ML-based trend analysis, automated supplier scoring, recommendation engine

### Edge Case Handling:

#### 1. Concurrent Inventory Updates:
- **Problem:** Multiple users updating same product simultaneously, race conditions
- **Solution:** Database row-level locking, optimistic concurrency control, queue-based processing
- **Implementation:** Sequelize transactions with LOCK.UPDATE, version control on inventory records

#### 2. Negative Inventory Scenarios:
- **Problem:** System allowing negative stock due to timing issues or data corruption
- **Solution:** Strict validation, reserved quantity tracking, automatic correction workflows
- **Implementation:** Database constraints, real-time validation, automated reconciliation jobs

#### 3. Barcode/RFID Integration Failures:
- **Problem:** Scanner malfunctions, network connectivity issues, duplicate scans
- **Solution:** Offline mode capabilities, manual entry fallbacks, duplicate detection
- **Implementation:** Local caching, sync queues, timestamp-based deduplication

#### 4. Multi-location Sync Issues:
- **Problem:** Network partitions, delayed updates, inconsistent inventory across locations
- **Solution:** Event-driven architecture, eventual consistency, conflict resolution
- **Implementation:** Message queues, CRDT (Conflict-free Replicated Data Types), manual reconciliation tools

### Edge Case Handling:

#### 1. Rule Conflicts and Priority Management:
- **Problem:** Multiple rules applying to same transaction, conflicting discounts
- **Solution:** Priority-based rule engine, conflict detection, resolution strategies
- **Implementation:** Rule priority scoring, automatic conflict resolution, manual override capabilities

#### 2. Budget Exhaustion and Campaign Limits:
- **Problem:** Promotional budgets running out mid-campaign, usage limits exceeded
- **Solution:** Real-time budget tracking, graceful degradation, automatic campaign suspension
- **Implementation:** Redis counters, webhook notifications, fallback pricing strategies

#### 3. Dynamic Pricing Volatility:
- **Problem:** Rapid price changes causing customer confusion, competitive pricing wars
- **Solution:** Price change velocity limits, customer notification systems, price protection rules
- **Implementation:** Rate limiting algorithms, customer communication workflows, minimum/maximum price constraints

#### 4. Fraud Detection in Discount Usage:
- **Problem:** Abuse of promotional codes, fake accounts for discounts, bulk discount exploitation
- **Solution:** ML-based fraud detection, usage pattern analysis, account verification
- **Implementation:** Anomaly detection algorithms, behavioral analysis, automated account flagging

### Edge Case Handling:

#### 1. Data Quality and Integrity Issues:
- **Problem:** Inconsistent data sources, missing data points, data corruption affecting analytics accuracy
- **Solution:** Data validation pipelines, automated data cleansing, quality scoring systems
- **Implementation:** ETL validation rules, data profiling tools, anomaly detection for data quality

#### 2. Performance Issues with Large Datasets:
- **Problem:** Slow report generation, memory issues, timeout errors with big data processing
- **Solution:** Data partitioning, incremental processing, caching strategies, query optimization
- **Implementation:** Database indexing, Redis caching, background job processing, pagination

#### 3. Real-time Analytics Lag and Synchronization:
- **Problem:** Delays in real-time updates, data synchronization issues across systems
- **Solution:** Event-driven architecture, message queues, eventual consistency patterns
- **Implementation:** Apache Kafka, WebSocket connections, CQRS pattern, event sourcing

#### 4. Machine Learning Model Drift and Accuracy:
- **Problem:** ML models becoming less accurate over time, changing business patterns
- **Solution:** Model monitoring, automated retraining, A/B testing for model versions
- **Implementation:** MLOps pipelines, model versioning, performance monitoring, automated alerts

---

## System Integration & Architecture

### Technology Stack:

#### Frontend:
- **Framework:** React.js with TypeScript for type safety
- **State Management:** Redux Toolkit with RTK Query for API management
- **UI Components:** Material-UI (MUI) with custom theme
- **Charts & Visualization:** Chart.js, D3.js for advanced analytics
- **Real-time Updates:** Socket.io client for live data
- **Mobile:** React Native for mobile applications

#### Backend:
- **Runtime:** Node.js with Express.js framework
- **Database:** PostgreSQL for transactional data, Redis for caching
- **ORM:** Sequelize for database operations
- **Authentication:** JWT with refresh tokens, OAuth 2.0 integration
- **File Storage:** AWS S3 for document and image storage
- **Search:** Elasticsearch for advanced search capabilities

#### Infrastructure:
- **Cloud Platform:** AWS (EC2, RDS, ElastiCache, S3, Lambda)
- **Containerization:** Docker with Kubernetes orchestration
- **API Gateway:** AWS API Gateway with rate limiting
- **Message Queue:** Apache Kafka for event streaming
- **Monitoring:** Prometheus with Grafana dashboards
- **Logging:** ELK Stack (Elasticsearch, Logstash, Kibana)

### Security Implementation:

#### Authentication & Authorization:
- **Multi-factor Authentication (MFA)** for admin accounts
- **Role-based Access Control (RBAC)** with granular permissions
- **API Rate Limiting** to prevent abuse and DDoS attacks
- **JWT Token Management** with automatic refresh and revocation
- **Session Management** with secure cookie handling

#### Data Protection:
- **Encryption at Rest** using AES-256 for sensitive data
- **Encryption in Transit** with TLS 1.3 for all communications
- **Data Masking** for PII in non-production environments
- **Backup Encryption** with automated backup verification
- **GDPR Compliance** with data retention and deletion policies

#### Security Monitoring:
- **Intrusion Detection System (IDS)** for threat monitoring
- **Security Information and Event Management (SIEM)** integration
- **Vulnerability Scanning** with automated security updates
- **Audit Logging** for all system activities and data access
- **Incident Response Plan** with automated alerting

### Performance Optimization:

#### Database Optimization:
- **Query Optimization** with proper indexing strategies
- **Connection Pooling** for efficient database connections
- **Read Replicas** for scaling read operations
- **Database Partitioning** for large tables
- **Automated Backup and Recovery** with point-in-time recovery

#### Caching Strategy:
- **Redis Caching** for frequently accessed data
- **CDN Integration** for static assets and images
- **Application-level Caching** for computed results
- **Database Query Caching** for expensive operations
- **Cache Invalidation** strategies for data consistency

#### Scalability:
- **Horizontal Scaling** with load balancers
- **Microservices Architecture** for independent scaling
- **Auto-scaling Groups** based on demand
- **Database Sharding** for large-scale data distribution
- **Event-driven Architecture** for loose coupling

### Deployment & DevOps:

#### CI/CD Pipeline:
- **Automated Testing** with unit, integration, and e2e tests
- **Code Quality Gates** with SonarQube integration
- **Automated Deployment** with blue-green deployment strategy
- **Environment Management** with Infrastructure as Code (Terraform)
- **Rollback Capabilities** with automated health checks

#### Monitoring & Alerting:
- **Application Performance Monitoring (APM)** with New Relic
- **Infrastructure Monitoring** with CloudWatch and Prometheus
- **Log Aggregation** with centralized logging
- **Custom Dashboards** for business metrics
- **Automated Alerting** with PagerDuty integration

---

## Implementation Roadmap

### Phase 1: Foundation (Months 1-3)
**Core Infrastructure & Basic Modules**

#### Week 1-4: Project Setup & Infrastructure
- Set up development environment and CI/CD pipeline
- Configure cloud infrastructure (AWS setup, databases, security)
- Implement authentication and authorization system
- Create basic project structure and coding standards

#### Week 5-8: Product Management Module
- Develop product CRUD operations with advanced search
- Implement category management and product variants
- Create barcode scanning and image upload functionality
- Build product import/export capabilities

#### Week 9-12: Basic Inventory Tracking
- Implement real-time inventory updates
- Create stock movement tracking and audit trails
- Develop low stock alerts and reorder point management
- Build basic reporting for inventory levels

### Phase 2: Core Operations (Months 4-6)
**POS System & Supplier Management**

#### Week 13-16: POS System Development
- Build comprehensive POS interface with cart management
- Implement multiple payment methods and receipt generation
- Create customer management and loyalty program integration
- Develop offline mode capabilities with sync functionality

#### Week 17-20: Supplier Management
- Create supplier onboarding and profile management
- Implement purchase order creation and approval workflows
- Build supplier performance tracking and rating system
- Develop automated supplier communication system

#### Week 21-24: Advanced Inventory Features
- Implement multi-location inventory management
- Create automated reordering based on demand forecasting
- Build inventory optimization algorithms
- Develop advanced stock movement tracking

### Phase 3: Intelligence & Optimization (Months 7-9)
**Analytics, Pricing & Advanced Features**

#### Week 25-28: Reports & Analytics
- Build executive dashboard with real-time KPIs
- Implement custom report builder with drag-and-drop interface
- Create predictive analytics and demand forecasting
- Develop AI-powered insights and recommendations

#### Week 29-32: Pricing & Discount Engine
- Implement dynamic pricing rules engine
- Create promotional campaign management
- Build customer-specific pricing and discount systems
- Develop competitive pricing intelligence

#### Week 33-36: Advanced Integrations
- Integrate with accounting systems (QuickBooks, Xero)
- Build e-commerce platform integrations (Shopify, WooCommerce)
- Implement ERP system connections
- Create third-party logistics (3PL) integrations

### Phase 4: Optimization & Scale (Months 10-12)
**Performance, Security & Enterprise Features**

#### Week 37-40: Performance Optimization
- Implement advanced caching strategies
- Optimize database queries and indexing
- Build auto-scaling infrastructure
- Conduct performance testing and optimization

#### Week 41-44: Security & Compliance
- Implement advanced security features and monitoring
- Ensure GDPR and industry compliance
- Build audit trails and compliance reporting
- Conduct security testing and penetration testing

#### Week 45-48: Enterprise Features & Launch
- Implement advanced user management and permissions
- Build white-label capabilities for multi-tenant use
- Create comprehensive API documentation
- Conduct user acceptance testing and production deployment

---

## Conclusion

This comprehensive Inventory Management System documentation provides a complete blueprint for building an industry-standard, production-ready system that addresses all aspects of modern inventory management. The system is designed with scalability, security, and user experience as core principles, ensuring it can grow with business needs while maintaining high performance and reliability.

### Key Differentiators:

1. **Comprehensive Coverage:** All essential modules from product management to advanced analytics
2. **Industry Standards:** Following best practices for security, performance, and scalability
3. **User-Centric Design:** Intuitive interfaces with detailed UX flows for all user types
4. **Advanced Technology:** Modern tech stack with AI/ML capabilities for predictive analytics
5. **Scalable Architecture:** Microservices-based design for enterprise-level scalability
6. **Real-time Capabilities:** Live updates and notifications for critical business events
7. **Integration Ready:** APIs and webhooks for seamless third-party integrations

### Business Impact:

- **Operational Efficiency:** Automated workflows reduce manual work by 70%
- **Cost Reduction:** Optimized inventory levels reduce carrying costs by 25%
- **Revenue Growth:** Dynamic pricing and demand forecasting increase revenue by 15%
- **Decision Making:** Real-time analytics enable data-driven decisions
- **Customer Satisfaction:** Improved stock availability and faster service
- **Scalability:** System grows with business without performance degradation

This documentation serves as a complete reference for development teams, project managers, and stakeholders to build a world-class inventory management system that meets modern business requirements and industry standards.

---

## Reports & Analytics Module

### Problem Solved:
Provides comprehensive business intelligence, real-time performance monitoring, predictive analytics, and actionable insights to optimize inventory management, sales performance, and operational efficiency across all business functions.

### UX Flow:

#### Step 1: Executive Dashboard Access
**User Journey:**
1. User logs into analytics dashboard with role-based access
2. System displays personalized KPI overview based on user role
3. Real-time metrics update automatically with visual indicators
4. User can drill down into specific areas of interest
5. Interactive charts and graphs provide detailed insights
6. Automated alerts notify of critical business events

#### Step 2: Custom Report Generation
**User Journey:**
1. User accesses report builder with drag-and-drop interface
2. System provides pre-built templates and custom options
3. User selects data sources, metrics, and visualization types
4. Real-time preview shows report as it's being built
5. Advanced filtering and grouping options available
6. Report can be saved, scheduled, or shared with stakeholders

#### Step 3: Predictive Analytics and Forecasting
**User Journey:**
1. User accesses forecasting module with ML-powered insights
2. System displays demand predictions and trend analysis
3. User can adjust parameters and scenarios for what-if analysis
4. Confidence intervals and accuracy metrics provided
5. Recommendations for inventory optimization and purchasing
6. Integration with procurement and inventory management systems

### Frontend Behavior:

#### Executive Dashboard:
```
┌─────────────────────────────────────────────────────────────┐
│ Executive Dashboard - Inventory Management    [🔄 Refresh]   │
├─────────────────────────────────────────────────────────────┤
│ ┌─────────────────────────────────────────────────────────┐ │
│ │ 📊 Key Performance Indicators                           │ │
│ │ ┌─────────────┐ ┌─────────────┐ ┌─────────────┐         │ │
│ │ │💰 Revenue   │ │📦 Inventory │ │🎯 Efficiency│         │ │
│ │ │$2.4M        │ │$890K        │ │94.2%        │         │ │
│ │ │↗️ +12.5%    │ │↘️ -3.2%     │ │↗️ +2.1%     │         │ │
│ │ └─────────────┘ └─────────────┘ └─────────────┘         │ │
│ │ ┌─────────────┐ ┌─────────────┐ ┌─────────────┐         │ │
│ │ │🛒 Orders    │ │👥 Customers │ │⚡ Turnover  │         │ │
│ │ │1,247        │ │892          │ │8.3x         │         │ │
│ │ │↗️ +8.9%     │ │↗️ +15.3%    │ │↗️ +0.7x     │         │ │
│ │ └─────────────┘ └─────────────┘ └─────────────┘         │ │
│ └─────────────────────────────────────────────────────────┘ │
│                                                             │
│ ┌─────────────────────────────────────────────────────────┐ │
│ │ 📈 Sales Trend (Last 30 Days)                          │ │
│ │     $80K ┤                                    ●         │ │
│ │     $70K ┤                              ●               │ │
│ │     $60K ┤                        ●                     │ │
│ │     $50K ┤                  ●                           │ │
│ │     $40K ┤            ●                                 │ │
│ │     $30K ┤      ●                                       │ │
│ │     $20K ┤●                                             │ │
│ │          └─────────────────────────────────────────────│ │
│ │           Jan 1    Jan 8    Jan 15   Jan 22   Jan 29   │ │
│ └─────────────────────────────────────────────────────────┘ │
│                                                             │
│ ┌─────────────────────────────────────────────────────────┐ │
│ │ 🚨 Critical Alerts                                      │ │
│ │ • Low Stock: iPhone 14 Pro (5 units remaining)         │ │
│ │ • Overstock: Samsung Galaxy Tab (150% above target)    │ │
│ │ • Supplier Delay: Order #PO-2024-0156 (3 days late)   │ │
│ │ • Price Alert: Competitor reduced MacBook price by 8%  │ │
│ │ [View All Alerts] [Configure Notifications]            │ │
│ └─────────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────────┘
```

#### Advanced Analytics Dashboard:
```
┌─────────────────────────────────────────────────────────────┐
│ Advanced Analytics & Forecasting         [📊 Report Builder]│
├─────────────────────────────────────────────────────────────┤
│ Time Period: [Last 3 Months ▼] Category: [All ▼] Location: [All ▼] │
│                                                             │
│ ┌─────────────────────────────────────────────────────────┐ │
│ │ 🔮 Demand Forecasting                                   │ │
│ │                                                         │ │
│ │ Product: iPhone 14 Pro                                  │ │
│ │ Current Stock: 45 units                                 │ │
│ │ Predicted Demand (Next 30 days): 78 units ±12          │ │
│ │ Confidence: 87%                                         │ │
│ │ Recommended Action: Order 50 units by Jan 25            │ │
│ │                                                         │ │
│ │ ┌─────────────────────────────────────────────────────┐ │ │
│ │ │ Demand Trend                                        │ │ │
│ │ │ 100 ┤                                        ●      │ │ │
│ │ │  80 ┤                                  ●            │ │ │
│ │ │  60 ┤                            ●                  │ │ │
│ │ │  40 ┤                      ●                        │ │ │
│ │ │  20 ┤                ●                              │ │ │
│ │ │   0 ┤──────────────────────────────────────────────│ │ │
│ │ │     Past    Current    +1 Week   +2 Week   +3 Week │ │ │
│ │ │     ■ Actual  ■ Predicted  ■ Confidence Interval  │ │ │
│ │ └─────────────────────────────────────────────────────┘ │ │
│ └─────────────────────────────────────────────────────────┘ │
│                                                             │
│ ┌─────────────────────────────────────────────────────────┐ │
│ │ 💡 AI Insights & Recommendations                        │ │
│ │                                                         │ │
│ │ 🎯 Top Opportunities:                                   │ │
│ │ • Increase Samsung Galaxy S23 inventory by 30%         │ │
│ │   (High demand, low stock, competitor out of stock)    │ │
│ │ • Bundle MacBook + AirPods for 15% higher margin       │ │
│ │   (Frequently bought together, 73% correlation)        │ │
│ │ • Reduce iPad Mini pricing by 5% to match market       │ │
│ │   (Price 12% above competitors, demand down 23%)       │ │
│ │                                                         │ │
│ │ ⚠️ Risk Alerts:                                         │ │
│ │ • Seasonal demand drop expected for winter accessories  │ │
│ │ • Supplier XYZ showing delivery delays (avg +2.3 days) │ │
│ │ • Currency fluctuation may impact import costs by 4%   │ │
│ │                                                         │ │
│ │ [Apply Recommendations] [Schedule Review] [Export]      │ │
│ └─────────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────────┘
```

#### Custom Report Builder:
```
┌─────────────────────────────────────────────────────────────┐
│ Report Builder                                [💾 Save] [▶️ Run] │
├─────────────────────────────────────────────────────────────┤
│ ┌─────────────────────────────────────────────────────────┐ │
│ │ 📋 Report Configuration                                 │ │
│ │                                                         │ │
│ │ Report Name: [Monthly Inventory Performance Report]     │ │
│ │ Description: [Comprehensive analysis of inventory...]   │ │
│ │                                                         │ │
│ │ Data Sources:                                           │ │
│ │ ☑️ Products & Inventory    ☑️ Sales Transactions        │ │
│ │ ☑️ Purchase Orders         ☐ Customer Data              │ │
│ │ ☑️ Supplier Performance    ☐ Financial Data             │ │
│ │                                                         │ │
│ │ Time Range: [Last Month ▼] [Custom Date Range]         │ │
│ │ Grouping: [By Category ▼] [By Location ▼]              │ │
│ │ Filters: [+ Add Filter]                                 │ │
│ └─────────────────────────────────────────────────────────┘ │
│                                                             │
│ ┌─────────────────────────────────────────────────────────┐ │
│ │ 📊 Metrics & Visualizations                             │ │
│ │                                                         │ │
│ │ Available Metrics:          Selected Metrics:           │ │
│ │ • Revenue                   • Inventory Turnover        │ │
│ │ • Units Sold               • Gross Margin               │ │
│ │ • Inventory Value          • Stock-out Events           │ │
│ │ • Supplier Performance     • Reorder Frequency          │ │
│ │ • Customer Satisfaction                                 │ │
│ │ • Profit Margins           [Drag metrics here]          │ │
│ │ • Return Rates                                          │ │
│ │                                                         │ │
│ │ Visualization Types:                                    │ │
│ │ ○ Table  ● Bar Chart  ○ Line Chart  ○ Pie Chart        │ │
│ │ ○ Heat Map  ○ Scatter Plot  ○ Gauge  ○ Trend Analysis  │ │
│ └─────────────────────────────────────────────────────────┘ │
│                                                             │
│ ┌─────────────────────────────────────────────────────────┐ │
│ │ 🔄 Automation & Sharing                                 │ │
│ │                                                         │ │
│ │ Schedule: [Manual ▼]                                    │ │
│ │ • Manual  • Daily  • Weekly  • Monthly  • Quarterly    │ │
│ │                                                         │ │
│ │ Recipients: [Select Users/Groups]                       │ │
│ │ • john.doe@company.com                                  │ │
│ │ • inventory-team@company.com                            │ │
│ │ • executives@company.com                                │ │
│ │                                                         │ │
│ │ Export Formats: ☑️ PDF  ☑️ Excel  ☑️ CSV  ☐ PowerBI     │ │
│ └─────────────────────────────────────────────────────────┘ │
│                                                             │
│ [Preview Report] [Save Template] [Schedule] [Generate Now]  │
└─────────────────────────────────────────────────────────────┘
```

### Logic & Backend Flow:

#### Analytics Data Pipeline API:
```
GET /api/analytics/dashboard/executive
{
  "time_period": "last_30_days",
  "user_role": "executive",
  "location_filter": "all"
}

Response:
{
  "kpis": {
    "revenue": {
      "current": 2400000,
      "previous": 2133333,
      "change_percent": 12.5,
      "trend": "up"
    },
    "inventory_value": {
      "current": 890000,
      "previous": 920000,
      "change_percent": -3.2,
      "trend": "down"
    },
    "efficiency_score": {
      "current": 94.2,
      "previous": 92.3,
      "change_percent": 2.1,
      "trend": "up"
    }
  },
  "alerts": [
    {
      "type": "low_stock",
      "severity": "critical",
      "product": "iPhone 14 Pro",
      "current_stock": 5,
      "reorder_point": 10,
      "message": "Low Stock: iPhone 14 Pro (5 units remaining)"
    }
  ],
  "trends": {
    "sales_data": [
      {"date": "2024-01-01", "value": 20000},
      {"date": "2024-01-08", "value": 35000},
      {"date": "2024-01-15", "value": 50000},
      {"date": "2024-01-22", "value": 65000},
      {"date": "2024-01-29", "value": 80000}
    ]
  }
}
```

#### Backend Processing:
```javascript
const generateAnalyticsReport = async (reportConfig, userId) => {
  try {
    // Validate user permissions and report configuration
    await validateReportAccess(userId, reportConfig);
    
    // Initialize data aggregation pipeline
    const dataAggregator = new DataAggregationPipeline();
    
    // Configure data sources based on report requirements
    const dataSources = await configureDataSources(reportConfig.data_sources);
    
    // Apply filters and time range constraints
    const filteredData = await applyFilters(dataSources, reportConfig.filters);
    
    // Execute parallel data queries for performance
    const dataQueries = reportConfig.metrics.map(metric => 
      executeMetricQuery(metric, filteredData, reportConfig.time_range)
    );
    
    const rawResults = await Promise.all(dataQueries);
    
    // Process and transform data for visualization
    const processedData = await processAnalyticsData(rawResults, reportConfig);
    
    // Generate insights and recommendations using ML models
    const insights = await generateInsights(processedData, reportConfig);
    
    // Create visualizations and format report
    const report = await formatReport(processedData, insights, reportConfig);
    
    // Cache report for performance (if applicable)
    if (reportConfig.cache_enabled) {
      await cacheReport(report, reportConfig, userId);
    }
    
    // Log report generation for audit
    await logReportGeneration(userId, reportConfig, report.metadata);
    
    return report;
    
  } catch (error) {
    console.error('Report generation error:', error);
    throw new Error('Failed to generate analytics report');
  }
};

const executeMetricQuery = async (metric, dataSource, timeRange) => {
  const queryBuilder = new MetricQueryBuilder();
  
  switch (metric.type) {
    case 'inventory_turnover':
      return await queryBuilder
        .select(['product_id', 'category', 'cost_of_goods_sold', 'average_inventory'])
        .from('inventory_metrics')
        .where('date_range', timeRange)
        .groupBy(['product_id', 'category'])
        .calculate('turnover_ratio', 'cost_of_goods_sold / average_inventory')
        .execute();
        
    case 'sales_performance':
      return await queryBuilder
        .select(['product_id', 'quantity_sold', 'revenue', 'profit_margin'])
        .from('sales_transactions')
        .join('products', 'product_id')
        .where('transaction_date', timeRange)
        .groupBy(['product_id'])
        .aggregate({
          total_revenue: 'SUM(revenue)',
          total_quantity: 'SUM(quantity_sold)',
          avg_margin: 'AVG(profit_margin)'
        })
        .execute();
        
    case 'supplier_performance':
      return await queryBuilder
        .select(['supplier_id', 'delivery_time', 'quality_score', 'cost_variance'])
        .from('purchase_orders')
        .join('suppliers', 'supplier_id')
        .where('delivery_date', timeRange)
        .groupBy(['supplier_id'])
        .aggregate({
          avg_delivery_time: 'AVG(delivery_time)',
          avg_quality_score: 'AVG(quality_score)',
          total_orders: 'COUNT(*)',
          on_time_delivery_rate: 'AVG(CASE WHEN delivery_time <= expected_delivery_time THEN 1 ELSE 0 END)'
        })
        .execute();
        
    case 'demand_forecast':
      return await generateDemandForecast(dataSource, timeRange);
      
    default:
      throw new Error(`Unsupported metric type: ${metric.type}`);
  }
};

const generateDemandForecast = async (dataSource, timeRange) => {
  // Use machine learning model for demand forecasting
  const historicalData = await getHistoricalSalesData(dataSource, timeRange);
  
  // Prepare features for ML model
  const features = await prepareMLFeatures(historicalData);
  
  // Load trained forecasting model
  const forecastModel = await loadForecastingModel();
  
  // Generate predictions
  const predictions = await forecastModel.predict(features);
  
  // Calculate confidence intervals
  const confidenceIntervals = await calculateConfidenceIntervals(predictions, historicalData);
  
  // Format forecast results
  return {
    predictions: predictions,
    confidence_intervals: confidenceIntervals,
    model_accuracy: forecastModel.accuracy,
    feature_importance: forecastModel.feature_importance
  };
};

const generateInsights = async (processedData, reportConfig) => {
  const insightEngine = new AIInsightEngine();
  
  // Analyze trends and patterns
  const trendAnalysis = await insightEngine.analyzeTrends(processedData);
  
  // Identify anomalies and outliers
  const anomalies = await insightEngine.detectAnomalies(processedData);
  
  // Generate actionable recommendations
  const recommendations = await insightEngine.generateRecommendations(
    processedData, 
    trendAnalysis, 
    anomalies
  );
  
  // Calculate business impact scores
  const impactScores = await calculateBusinessImpact(recommendations);
  
  return {
    trends: trendAnalysis,
    anomalies: anomalies,
    recommendations: recommendations.map((rec, index) => ({
      ...rec,
      impact_score: impactScores[index],
      confidence: rec.confidence,
      priority: calculatePriority(rec, impactScores[index])
    }))
  };
};

// Real-time analytics processing
const processRealTimeAnalytics = async () => {
  const eventStream = new EventStreamProcessor();
  
  // Listen to real-time events
  eventStream.on('sale_completed', async (saleData) => {
    await updateRealTimeMetrics('sales', saleData);
    await checkAlertConditions('sales', saleData);
  });
  
  eventStream.on('inventory_updated', async (inventoryData) => {
    await updateRealTimeMetrics('inventory', inventoryData);
    await checkAlertConditions('inventory', inventoryData);
  });
  
  eventStream.on('supplier_delivery', async (deliveryData) => {
    await updateRealTimeMetrics('supplier_performance', deliveryData);
    await checkAlertConditions('supplier_performance', deliveryData);
  });
};

const updateRealTimeMetrics = async (metricType, data) => {
  const redis = getRedisClient();
  const timestamp = Date.now();
  
  // Update time-series data in Redis
  await redis.zadd(`metrics:${metricType}`, timestamp, JSON.stringify(data));
  
  // Update aggregated metrics
  await updateAggregatedMetrics(metricType, data);
  
  // Broadcast updates to connected clients via WebSocket
  broadcastMetricUpdate(metricType, data);
};

const checkAlertConditions = async (metricType, data) => {
  const alertRules = await getAlertRules(metricType);
  
  for (const rule of alertRules) {
    const conditionMet = await evaluateAlertCondition(rule, data);
    
    if (conditionMet) {
      await triggerAlert(rule, data);
    }
  }
};
```

---

## Discount & Pricing Rules Module

### Problem Solved:
Automates complex pricing strategies, manages promotional campaigns, ensures consistent pricing across channels, and maximizes profitability through dynamic pricing rules and customer-specific discounts.

### UX Flow:

#### Step 1: Pricing Rule Creation
**User Journey:**
1. User accesses pricing management dashboard
2. System displays existing rules and their performance metrics
3. User creates new rule with conditions and actions
4. System validates rule logic and checks for conflicts
5. User sets activation schedule and approval requirements
6. Rule goes live automatically or after approval

#### Step 2: Discount Campaign Management
**User Journey:**
1. User creates promotional campaign with specific goals
2. System suggests optimal discount percentages based on historical data
3. User defines target customer segments and product categories
4. System calculates expected impact on revenue and margins
5. Campaign launches with real-time performance tracking
6. Automated adjustments based on performance metrics

#### Step 3: Dynamic Pricing Optimization
**User Journey:**
1. System analyzes market conditions, competitor pricing, and demand patterns
2. AI suggests pricing adjustments for maximum profitability
3. User reviews and approves suggested changes
4. Prices update automatically across all channels
5. Performance monitoring and continuous optimization
6. Exception handling for price protection rules

### Frontend Behavior:

#### Pricing Rules Dashboard:
```
┌─────────────────────────────────────────────────────────────┐
│ Pricing & Discount Rules                   [+ Create Rule]  │
├─────────────────────────────────────────────────────────────┤
│ ┌─────────────────────────────────────────────────────────┐ │
│ │ 📊 Performance Overview                                 │ │
│ │ Active Rules: 12      Revenue Impact: +$45,230         │ │
│ │ Campaigns: 3          Avg Discount: 15.2%              │ │
│ │ Price Changes: 156    Margin Improvement: +2.3%        │ │
│ └─────────────────────────────────────────────────────────┘ │
│                                                             │
│ Filters: [All Types ▼] [Active ▼] [This Month ▼]           │
│                                                             │
│ Rule Name              Type        Status    Impact         │
│ 🎯 VIP Customer 20%    Customer    ✅ Active  +$12,450      │
│ 📦 Bulk Order 10%      Quantity    ✅ Active  +$8,920       │
│ 🏷️ Clearance Sale      Category    ⏸️ Paused  +$15,680      │
│ 💳 First Time 15%      Customer    ✅ Active  +$3,240       │
│ 🕒 Happy Hour 25%      Time        ✅ Active  +$4,940       │
│                                                             │
│ ┌─────────────────────────────────────────────────────────┐ │
│ │ 🚨 Rule Conflicts Detected                              │ │
│ │ • VIP Customer 20% conflicts with Bulk Order 10%       │ │
│ │ • Resolution: Apply highest discount (VIP takes priority)│ │
│ │ [Resolve Conflicts] [View Details]                      │ │
│ └─────────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────────┘
```

#### Create Pricing Rule:
```
┌─────────────────────────────────────────────────────────────┐
│ Create Pricing Rule                            [✕ Close]    │
├─────────────────────────────────────────────────────────────┤
│ Rule Name: [VIP Customer Discount]                         │
│ Description: [20% discount for VIP customers on all items] │
│                                                             │
│ ┌─────────────────────────────────────────────────────────┐ │
│ │ 🎯 Conditions (When to apply this rule)                │ │
│ │                                                         │ │
│ │ Customer Type: [VIP ▼]                                  │ │
│ │ Product Category: [All Categories ▼]                    │ │
│ │ Order Amount: [Minimum $0] [Maximum $∞]                 │ │
│ │ Quantity: [Minimum 1] [Maximum ∞]                       │ │
│ │ Time Period: [Always ▼] or [Custom Schedule]            │ │
│ │ Location: [All Locations ▼]                             │ │
│ │                                                         │ │
│ │ [+ Add Condition] [Advanced Logic Builder]              │ │
│ └─────────────────────────────────────────────────────────┘ │
│                                                             │
│ ┌─────────────────────────────────────────────────────────┐ │
│ │ 💰 Actions (What discount to apply)                     │ │
│ │                                                         │ │
│ │ Discount Type: [Percentage ▼]                           │ │
│ │ • Percentage  • Fixed Amount  • Buy X Get Y             │ │
│ │ • Tiered      • Bundle        • Free Shipping          │ │
│ │                                                         │ │
│ │ Discount Value: [20]%                                   │ │
│ │ Maximum Discount: [$500] (Optional)                     │ │
│ │ Apply To: [Line Items ▼]                                │ │
│ │                                                         │ │
│ │ Priority: [High ▼] (Higher priority wins conflicts)     │ │
│ └─────────────────────────────────────────────────────────┘ │
│                                                             │
│ ┌─────────────────────────────────────────────────────────┐ │
│ │ 📅 Schedule & Limits                                    │ │
│ │ Start Date: [2024-01-15] End Date: [2024-12-31]        │ │
│ │ Usage Limit: [Unlimited ▼] per customer                │ │
│ │ Total Budget: [$10,000] (Optional campaign limit)      │ │
│ │ Requires Approval: [Yes ▼] (Amount > $1000)            │ │
│ └─────────────────────────────────────────────────────────┘ │
│                                                             │
│ 💡 Estimated Impact: 15% of VIP customers, ~$2,500/month   │
│                                                             │
│ [Save as Draft] [Submit for Approval] [Activate Now]       │
└─────────────────────────────────────────────────────────────┘
```

#### Dynamic Pricing Dashboard:
```
┌─────────────────────────────────────────────────────────────┐
│ Dynamic Pricing Intelligence                [⚙️ Settings]    │
├─────────────────────────────────────────────────────────────┤
│ ┌─────────────────────────────────────────────────────────┐ │
│ │ 🤖 AI Recommendations                                   │ │
│ │ 3 pricing opportunities identified                      │ │
│ │ Potential revenue increase: +$8,450/month               │ │
│ │ [Review Recommendations] [Auto-Apply Settings]          │ │
│ └─────────────────────────────────────────────────────────┘ │
│                                                             │
│ Product                Current    Suggested   Impact        │
│ iPhone 14 Pro          $999       $1,049     +$2,450       │
│ Samsung Galaxy S23     $799       $829       +$1,890       │
│ MacBook Air M2         $1,199     $1,149     +$4,110       │
│                                                             │
│ ┌─────────────────────────────────────────────────────────┐ │
│ │ 📊 Market Intelligence                                  │ │
│ │ Competitor Analysis: 5 competitors tracked              │ │
│ │ Demand Forecast: High season approaching               │ │
│ │ Inventory Levels: Optimal for price increases          │ │
│ │ Customer Sensitivity: Low for premium products         │ │
│ └─────────────────────────────────────────────────────────┘ │
│                                                             │
│ [Apply All] [Apply Selected] [Schedule Changes] [Reject]    │
└─────────────────────────────────────────────────────────────┘
```

### Logic & Backend Flow:

#### Pricing Rule Engine API:
```
POST /api/pricing/rules
{
  "name": "VIP Customer Discount",
  "description": "20% discount for VIP customers",
  "type": "customer_based",
  "priority": 100,
  "conditions": {
    "customer_type": ["VIP"],
    "product_categories": ["all"],
    "order_amount": {
      "min": 0,
      "max": null
    },
    "quantity": {
      "min": 1,
      "max": null
    },
    "time_restrictions": {
      "start_date": "2024-01-15",
      "end_date": "2024-12-31",
      "days_of_week": ["all"],
      "hours": ["all"]
    },
    "locations": ["all"]
  },
  "actions": {
    "discount_type": "percentage",
    "discount_value": 20,
    "max_discount_amount": 500,
    "apply_to": "line_items"
  },
  "limits": {
    "usage_per_customer": null,
    "total_budget": 10000,
    "max_uses": null
  },
  "requires_approval": true,
  "is_active": false
}
```

#### Backend Processing:
```javascript
const calculatePricing = async (cartData, customerId) => {
  try {
    // Get customer information and classification
    const customer = await Customer.findByPk(customerId, {
      include: [{ model: CustomerType, as: 'type' }]
    });
    
    // Get all applicable pricing rules
    const applicableRules = await findApplicableRules(cartData, customer);
    
    // Sort rules by priority (highest first)
    applicableRules.sort((a, b) => b.priority - a.priority);
    
    let totalDiscount = 0;
    const appliedRules = [];
    const pricingBreakdown = [];
    
    // Process each cart item
    for (const item of cartData.items) {
      const itemPricing = await calculateItemPricing(item, applicableRules, customer);
      
      pricingBreakdown.push({
        product_id: item.product_id,
        quantity: item.quantity,
        original_price: itemPricing.original_price,
        final_price: itemPricing.final_price,
        discount_amount: itemPricing.discount_amount,
        applied_rules: itemPricing.applied_rules
      });
      
      totalDiscount += itemPricing.discount_amount * item.quantity;
      
      // Track applied rules
      itemPricing.applied_rules.forEach(rule => {
        if (!appliedRules.find(r => r.id === rule.id)) {
          appliedRules.push(rule);
        }
      });
    }
    
    // Calculate order-level discounts
    const orderLevelDiscounts = await calculateOrderLevelDiscounts(cartData, applicableRules, customer);
    totalDiscount += orderLevelDiscounts.total_discount;
    
    // Apply pricing rules and validate business constraints
    const finalPricing = await validateAndApplyPricing({
      subtotal: cartData.subtotal,
      total_discount: totalDiscount,
      applied_rules: appliedRules,
      pricing_breakdown: pricingBreakdown,
      order_level_discounts: orderLevelDiscounts
    });
    
    // Log pricing calculation for audit
    await logPricingCalculation(customerId, cartData, finalPricing);
    
    return finalPricing;
    
  } catch (error) {
    console.error('Pricing calculation error:', error);
    throw new Error('Failed to calculate pricing');
  }
};

const findApplicableRules = async (cartData, customer) => {
  const currentTime = new Date();
  
  // Base query for active rules
  const baseQuery = {
    is_active: true,
    start_date: { [Op.lte]: currentTime },
    [Op.or]: [
      { end_date: null },
      { end_date: { [Op.gte]: currentTime } }
    ]
  };
  
  // Get all potentially applicable rules
  const allRules = await PricingRule.findAll({
    where: baseQuery,
    include: [
      { model: RuleCondition, as: 'conditions' },
      { model: RuleAction, as: 'actions' }
    ],
    order: [['priority', 'DESC']]
  });
  
  const applicableRules = [];
  
  for (const rule of allRules) {
    const isApplicable = await evaluateRuleConditions(rule, cartData, customer);
    
    if (isApplicable) {
      // Check usage limits
      const usageValid = await checkRuleUsageLimits(rule, customer.id);
      
      if (usageValid) {
        applicableRules.push(rule);
      }
    }
  }
  
  return applicableRules;
};

const evaluateRuleConditions = async (rule, cartData, customer) => {
  for (const condition of rule.conditions) {
    const conditionMet = await evaluateCondition(condition, cartData, customer);
    
    if (!conditionMet) {
      return false; // All conditions must be met
    }
  }
  
  return true;
};

const evaluateCondition = async (condition, cartData, customer) => {
  switch (condition.type) {
    case 'customer_type':
      return condition.values.includes(customer.type.name);
      
    case 'order_amount':
      return cartData.subtotal >= condition.min_value && 
             (condition.max_value === null || cartData.subtotal <= condition.max_value);
      
    case 'product_category':
      const productCategories = cartData.items.map(item => item.product.category);
      return condition.values.some(cat => productCategories.includes(cat));
      
    case 'quantity':
      const totalQuantity = cartData.items.reduce((sum, item) => sum + item.quantity, 0);
      return totalQuantity >= condition.min_value && 
             (condition.max_value === null || totalQuantity <= condition.max_value);
      
    case 'time_based':
      return evaluateTimeCondition(condition, new Date());
      
    case 'location':
      return condition.values.includes(cartData.location_id);
      
    case 'first_time_customer':
      const orderCount = await Order.count({ where: { customer_id: customer.id } });
      return orderCount === 0;
      
    default:
      return false;
  }
};

const calculateItemPricing = async (item, applicableRules, customer) => {
  const product = await Product.findByPk(item.product_id);
  const originalPrice = product.price;
  let finalPrice = originalPrice;
  let totalDiscount = 0;
  const appliedRules = [];
  
  // Apply rules in priority order
  for (const rule of applicableRules) {
    if (await isRuleApplicableToItem(rule, item, customer)) {
      const discount = await calculateRuleDiscount(rule, item, originalPrice);
      
      // Handle different discount combination strategies
      switch (rule.combination_strategy) {
        case 'additive':
          totalDiscount += discount;
          break;
        case 'best_discount':
          totalDiscount = Math.max(totalDiscount, discount);
          break;
        case 'first_applicable':
          if (appliedRules.length === 0) {
            totalDiscount = discount;
          }
          break;
      }
      
      appliedRules.push({
        id: rule.id,
        name: rule.name,
        discount_amount: discount
      });
      
      // Check if rule prevents further rule application
      if (rule.stop_further_rules) {
        break;
      }
    }
  }
  
  finalPrice = Math.max(0, originalPrice - totalDiscount);
  
  return {
    original_price: originalPrice,
    final_price: finalPrice,
    discount_amount: totalDiscount,
    applied_rules: appliedRules
  };
};

// Dynamic pricing intelligence
const generatePricingRecommendations = async () => {
  const products = await Product.findAll({
    where: { is_active: true },
    include: [
      { model: Category, as: 'category' },
      { model: Inventory, as: 'inventory' }
    ]
  });
  
  const recommendations = [];
  
  for (const product of products) {
    // Analyze market conditions
    const marketData = await getMarketIntelligence(product.id);
    
    // Analyze demand patterns
    const demandForecast = await getDemandForecast(product.id);
    
    // Analyze inventory levels
    const inventoryAnalysis = await analyzeInventoryLevels(product.id);
    
    // Calculate optimal price
    const optimalPrice = await calculateOptimalPrice(product, marketData, demandForecast, inventoryAnalysis);
    
    if (Math.abs(optimalPrice - product.price) > product.price * 0.02) { // 2% threshold
      recommendations.push({
        product_id: product.id,
        current_price: product.price,
        suggested_price: optimalPrice,
        confidence: await calculateConfidenceScore(product, marketData, demandForecast),
        reasoning: await generatePricingReasoning(product, marketData, demandForecast, inventoryAnalysis),
        expected_impact: await calculateExpectedImpact(product, optimalPrice)
      });
    }
  }
  
  return recommendations.sort((a, b) => b.expected_impact.revenue - a.expected_impact.revenue);
};
```

---

## Stock & Inventory Tracking Module

### Problem Solved:
Provides real-time visibility into inventory levels, automates reorder processes, prevents stockouts and overstock situations, and ensures accurate inventory valuation across multiple locations.

### UX Flow:

#### Step 1: Real-time Inventory Monitoring
**User Journey:**
1. User accesses inventory dashboard with live stock levels
2. System displays color-coded alerts for low stock, overstock, and critical items
3. User can drill down into specific products, locations, or categories
4. Real-time updates show inventory movements as they happen
5. Automated alerts sent for items approaching reorder points

#### Step 2: Stock Movement Tracking
**User Journey:**
1. User views comprehensive movement history for any product
2. System shows all transactions: sales, purchases, transfers, adjustments
3. User can trace product batches and serial numbers through the system
4. Audit trail maintains complete accountability for all movements
5. Integration with barcode/RFID systems for automated tracking

#### Step 3: Multi-location Management
**User Journey:**
1. User manages inventory across multiple warehouses/stores
2. System facilitates inter-location transfers and balancing
3. User can set location-specific reorder points and max levels
4. Automated suggestions for stock redistribution based on demand patterns
5. Centralized visibility with location-specific controls

### Frontend Behavior:

#### Inventory Dashboard:
```
┌─────────────────────────────────────────────────────────────┐
│ Inventory Overview                    [🔄 Refresh] [⚙️ Settings] │
├─────────────────────────────────────────────────────────────┤
│ ┌─────────────────────────────────────────────────────────┐ │
│ │ 📊 Quick Metrics                                        │ │
│ │ Total Items: 2,847    Total Value: $1.2M               │ │
│ │ Low Stock: 23 🔴      Overstock: 8 🟡                   │ │
│ │ Out of Stock: 5 ⚫    Reorder Needed: 31 🟠            │ │
│ └─────────────────────────────────────────────────────────┘ │
│                                                             │
│ 🔍 Search: [________________] [Category ▼] [Location ▼]     │
│                                                             │
│ ⚠️ Critical Alerts:                                         │
│ • iPhone 14 Pro (Black) - Only 2 left (Reorder: 10)       │
│ • Samsung Galaxy Buds - Out of stock since 2 days         │
│ • MacBook Air M2 - Overstock: 45 units (Max: 20)          │
│                                                             │
│ Product Name          SKU        Stock   Status    Location │
│ 🔴 iPhone 14 Pro      IP14P-BLK    2    Critical  Main     │
│ 🟠 Samsung S23        SS23-128    8    Low Stock  Main     │
│ 🟢 iPad Air          IPA-64      25    Normal     Main     │
│ 🟡 MacBook Pro       MBP-16      35    Overstock  Warehouse│
│                                                             │
│ [📥 Bulk Import] [📤 Export] [🏷️ Bulk Update] [📊 Reports]  │
└─────────────────────────────────────────────────────────────┘
```

#### Product Stock Detail View:
```
┌─────────────────────────────────────────────────────────────┐
│ iPhone 14 Pro (Black) - Stock Details            [✏️ Edit]   │
├─────────────────────────────────────────────────────────────┤
│ ┌─────────────────┐ ┌─────────────────────────────────────┐ │
│ │ 📦 Current Stock│ │ 📊 Stock Levels                     │ │
│ │ Available: 2    │ │ Reorder Point: 10                  │ │
│ │ Reserved: 3     │ │ Max Level: 50                       │ │
│ │ On Order: 50    │ │ Safety Stock: 5                     │ │
│ │ Total: 55       │ │ Lead Time: 7 days                   │ │
│ └─────────────────┘ └─────────────────────────────────────┘ │
│                                                             │
│ ┌─────────────────────────────────────────────────────────┐ │
│ │ 📍 Location Breakdown                                   │ │
│ │ Main Store: 2 units    Warehouse A: 0 units            │ │
│ │ Store 2: 0 units       Warehouse B: 0 units            │ │
│ │ [Transfer Stock] [Adjust Levels]                        │ │
│ └─────────────────────────────────────────────────────────┘ │
│                                                             │
│ ┌─────────────────────────────────────────────────────────┐ │
│ │ 📈 Movement History (Last 30 days)                     │ │
│ │ 2024-01-15  Sale         -1    Balance: 3              │ │
│ │ 2024-01-14  Sale         -2    Balance: 4              │ │
│ │ 2024-01-12  Purchase    +20    Balance: 6              │ │
│ │ 2024-01-10  Transfer     -5    Balance: -14            │ │
│ │ [View Full History] [Export Movements]                  │ │
│ └─────────────────────────────────────────────────────────┘ │
│                                                             │
│ ┌─────────────────────────────────────────────────────────┐ │
│ │ 🔔 Automated Actions                                    │ │
│ │ ✅ Auto-reorder enabled (Supplier: ABC Electronics)    │ │
│ │ ✅ Low stock alerts enabled                             │ │
│ │ ⚠️ Reorder suggested: Order 48 units now               │ │
│ │ [Create Purchase Order] [Adjust Settings]               │ │
│ └─────────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────────┘
```

#### Stock Movement Entry:
```
┌─────────────────────────────────────────────────────────────┐
│ Stock Adjustment                               [✕ Close]     │
├─────────────────────────────────────────────────────────────┤
│ Product: iPhone 14 Pro (Black)                             │
│ Current Stock: 2 units                                      │
│                                                             │
│ Adjustment Type: [Physical Count ▼]                        │
│ • Physical Count    • Damage/Loss    • Found Stock         │
│ • Transfer In       • Transfer Out    • Other              │
│                                                             │
│ Quantity Change: [+10] (New total: 12)                     │
│ Location: [Main Store ▼]                                   │
│ Reason: [Annual inventory count - found additional stock]  │
│                                                             │
│ ┌─────────────────────────────────────────────────────────┐ │
│ │ 📷 Photo Evidence (Optional)                            │ │
│ │ [📸 Take Photo] [📁 Upload File]                        │ │
│ └─────────────────────────────────────────────────────────┘ │
│                                                             │
│ Approval Required: Yes (Adjustment > $1,000)               │
│ Approver: [Manager John Smith ▼]                           │
│                                                             │
│ [Save as Draft] [Submit for Approval] [Apply Immediately]  │
└─────────────────────────────────────────────────────────────┘
```

### Logic & Backend Flow:

#### Real-time Inventory Update API:
```
POST /api/inventory/movements
{
  "product_id": 1,
  "location_id": 1,
  "movement_type": "sale",
  "quantity": -2,
  "reference_type": "sale",
  "reference_id": "SALE-2024-001",
  "unit_cost": 800.00,
  "notes": "POS sale transaction",
  "user_id": 5,
  "timestamp": "2024-01-15T14:30:00Z"
}
```

#### Backend Processing:
```javascript
const processInventoryMovement = async (movementData) => {
  const transaction = await db.sequelize.transaction();
  
  try {
    // Validate product and location
    const product = await Product.findByPk(movementData.product_id);
    const location = await Location.findByPk(movementData.location_id);
    
    if (!product || !location) {
      throw new Error("Invalid product or location");
    }
    
    // Get current inventory level with row-level locking
    const currentInventory = await Inventory.findOne({
      where: {
        product_id: movementData.product_id,
        location_id: movementData.location_id
      },
      lock: transaction.LOCK.UPDATE,
      transaction
    });
    
    if (!currentInventory) {
      throw new Error("Inventory record not found");
    }
    
    // Validate sufficient stock for outbound movements
    if (movementData.quantity < 0) {
      const availableStock = currentInventory.quantity_on_hand - currentInventory.quantity_reserved;
      if (availableStock < Math.abs(movementData.quantity)) {
        throw new Error(`Insufficient stock. Available: ${availableStock}, Required: ${Math.abs(movementData.quantity)}`);
      }
    }
    
    // Calculate new inventory levels
    const newQuantity = currentInventory.quantity_on_hand + movementData.quantity;
    const newValue = currentInventory.total_value + (movementData.quantity * movementData.unit_cost);
    const newAverageCost = newQuantity > 0 ? newValue / newQuantity : 0;
    
    // Update inventory record
    await currentInventory.update({
      quantity_on_hand: newQuantity,
      total_value: newValue,
      average_cost: newAverageCost,
      last_movement_date: new Date(),
      last_updated_by: movementData.user_id
    }, { transaction });
    
    // Create movement record
    const movement = await InventoryMovement.create({
      product_id: movementData.product_id,
      location_id: movementData.location_id,
      movement_type: movementData.movement_type,
      quantity: movementData.quantity,
      unit_cost: movementData.unit_cost,
      total_cost: movementData.quantity * movementData.unit_cost,
      reference_type: movementData.reference_type,
      reference_id: movementData.reference_id,
      notes: movementData.notes,
      user_id: movementData.user_id,
      balance_after: newQuantity,
      timestamp: movementData.timestamp || new Date()
    }, { transaction });
    
    // Check for reorder alerts
    const reorderPoint = await getReorderPoint(movementData.product_id, movementData.location_id);
    if (newQuantity <= reorderPoint && movementData.quantity < 0) {
      await triggerReorderAlert(movementData.product_id, movementData.location_id, newQuantity, reorderPoint);
    }
    
    // Update product statistics
    await updateProductStatistics(movementData.product_id, transaction);
    
    await transaction.commit();
    
    // Emit real-time events
    eventBus.emit('inventory.updated', {
      product_id: movementData.product_id,
      location_id: movementData.location_id,
      new_quantity: newQuantity,
      movement: movement
    });
    
    // Trigger automated actions
    await processAutomatedActions(movementData.product_id, movementData.location_id, newQuantity);
    
    return {
      success: true,
      movement: movement,
      new_inventory_level: newQuantity,
      alerts: newQuantity <= reorderPoint ? ['reorder_required'] : []
    };
    
  } catch (error) {
    await transaction.rollback();
    throw error;
  }
};

const triggerReorderAlert = async (productId, locationId, currentStock, reorderPoint) => {
  // Check if alert already exists and is recent
  const existingAlert = await Alert.findOne({
    where: {
      type: 'reorder_required',
      product_id: productId,
      location_id: locationId,
      status: 'active',
      created_at: {
        [Op.gte]: new Date(Date.now() - 24 * 60 * 60 * 1000) // Last 24 hours
      }
    }
  });
  
  if (existingAlert) return; // Don't spam alerts
  
  // Create new alert
  const alert = await Alert.create({
    type: 'reorder_required',
    severity: currentStock <= 0 ? 'critical' : 'warning',
    title: `Reorder Required: ${await getProductName(productId)}`,
    message: `Stock level (${currentStock}) is below reorder point (${reorderPoint})`,
    product_id: productId,
    location_id: locationId,
    status: 'active',
    data: {
      current_stock: currentStock,
      reorder_point: reorderPoint,
      suggested_order_quantity: await calculateSuggestedOrderQuantity(productId, locationId)
    }
  });
  
  // Notify relevant users
  await notifyStockManagers(alert);
  
  // Trigger automated reorder if enabled
  const autoReorderSettings = await getAutoReorderSettings(productId, locationId);
  if (autoReorderSettings && autoReorderSettings.enabled) {
    await createAutomaticPurchaseOrder(productId, locationId, autoReorderSettings);
  }
};

const processAutomatedActions = async (productId, locationId, newQuantity) => {
  const automationRules = await AutomationRule.findAll({
    where: {
      product_id: productId,
      location_id: locationId,
      is_active: true
    }
  });
  
  for (const rule of automationRules) {
    const shouldTrigger = await evaluateRuleCondition(rule, newQuantity);
    
    if (shouldTrigger) {
      await executeAutomationAction(rule, productId, locationId, newQuantity);
    }
  }
};

// Real-time inventory sync for multi-location
const syncInventoryAcrossLocations = async (productId) => {
  const inventoryLevels = await Inventory.findAll({
    where: { product_id: productId },
    include: [{ model: Location, as: 'location' }]
  });
  
  // Calculate total available across all locations
  const totalAvailable = inventoryLevels.reduce((sum, inv) => 
    sum + (inv.quantity_on_hand - inv.quantity_reserved), 0
  );
  
  // Identify locations with excess and shortage
  const rebalanceOpportunities = await identifyRebalanceOpportunities(inventoryLevels);
  
  if (rebalanceOpportunities.length > 0) {
    await suggestStockTransfers(rebalanceOpportunities);
  }
  
  // Update global availability
  await updateGlobalAvailability(productId, totalAvailable);
};
```

---

## Supplier Order Flow Module

### Problem Solved:
Automates purchase order creation, tracks order status, manages approvals, and ensures timely delivery while maintaining cost control and quality standards.

### UX Flow:

#### Step 1: Purchase Order Creation
**User Journey:**
1. User identifies low stock items or manual order need
2. System suggests suppliers based on product history and performance
3. User selects supplier and adds products to order
4. System calculates totals, applies terms, and shows delivery estimates
5. User reviews and submits for approval (if required)
6. Automated PO sent to supplier upon approval

#### Step 2: Order Tracking & Management
**User Journey:**
1. User views order dashboard with real-time status updates
2. System shows delivery tracking, payment status, and milestones
3. User can communicate with supplier directly through platform
4. Automated alerts for delays, quality issues, or delivery confirmations
5. Goods receipt and invoice matching upon delivery

#### Step 3: Order Fulfillment & Closure
**User Journey:**
1. Goods received and quality checked
2. System updates inventory automatically
3. Invoice processed and matched against PO
4. Payment scheduled according to terms
5. Order closed with performance metrics updated

### Frontend Behavior:

#### Purchase Order Creation:
```
┌─────────────────────────────────────────────────────────────┐
│ Create Purchase Order                              [✕ Close] │
├─────────────────────────────────────────────────────────────┤
│ Step 1: Supplier Selection                                  │
│ ┌─────────────────────────────────────────────────────────┐ │
│ │ Supplier: [ABC Electronics ▼]          ⭐⭐⭐⭐⭐ (98%)    │ │
│ │ Contact: john@abcelectronics.com                        │ │
│ │ Terms: NET 30 | Credit Available: $35,000              │ │
│ │ Avg Lead Time: 5-7 days                                │ │
│ └─────────────────────────────────────────────────────────┘ │
│                                                             │
│ Step 2: Product Selection                                   │
│ 🔍 Search Products: [________________] [Add from Low Stock] │
│                                                             │
│ Selected Items:                                             │
│ ┌─────────────────────────────────────────────────────────┐ │
│ │ iPhone 14 Pro (Black)                                   │ │
│ │ SKU: IP14P-128-BLK    Qty: [50] × $800.00 = $40,000   │ │
│ │ Current Stock: 5      Reorder Point: 10                │ │
│ │ [Remove]                                                │ │
│ ├─────────────────────────────────────────────────────────┤ │
│ │ Samsung Galaxy Buds                                     │ │
│ │ SKU: SGB-PRO-WHT      Qty: [25] × $150.00 = $3,750    │ │
│ │ Current Stock: 2      Reorder Point: 5                 │ │
│ │ [Remove]                                                │ │
│ └─────────────────────────────────────────────────────────┘ │
│                                                             │
│ Order Summary:                                              │
│ Subtotal: $43,750.00    Tax: $3,500.00    Total: $47,250.00│
│ Expected Delivery: 2024-01-22 to 2024-01-24               │
│                                                             │
│ [Save as Draft] [Submit for Approval] [Send to Supplier]   │
└─────────────────────────────────────────────────────────────┘
```

#### Order Tracking Dashboard:
```
┌─────────────────────────────────────────────────────────────┐
│ Purchase Orders                        [+ Create New Order] │
├─────────────────────────────────────────────────────────────┤
│ Filters: [All Status ▼] [This Month ▼] [All Suppliers ▼]   │
├─────────────────────────────────────────────────────────────┤
│ PO Number      Supplier        Amount     Status    Due Date │
│ PO-2024-001    ABC Electronics $47,250    🚚 In Transit  01/22│
│ PO-2024-002    XYZ Components  $12,400    ✅ Delivered   01/20│
│ PO-2024-003    Global Supplies $8,750     ⏳ Processing  01/25│
│ PO-2024-004    Tech Solutions  $15,200    📋 Pending     01/28│
│                                                             │
│ ┌─────────────────────────────────────────────────────────┐ │
│ │ 📊 Order Analytics                                      │ │
│ │ Total Orders: 156    Avg Processing: 2.3 days          │ │
│ │ On-time Rate: 94%    Total Value: $2.4M                │ │
│ │ Pending Approval: 3  Overdue: 1                        │ │
│ └─────────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────────┘
```

### Logic & Backend Flow:

#### Purchase Order Creation API:
```
POST /api/purchase-orders
{
  "supplier_id": 1,
  "order_date": "2024-01-15",
  "expected_delivery_date": "2024-01-22",
  "items": [
    {
      "product_id": 1,
      "quantity": 50,
      "unit_cost": 800.00,
      "line_total": 40000.00
    },
    {
      "product_id": 2,
      "quantity": 25,
      "unit_cost": 150.00,
      "line_total": 3750.00
    }
  ],
  "subtotal": 43750.00,
  "tax_amount": 3500.00,
  "total_amount": 47250.00,
  "notes": "Urgent order for restocking",
  "requires_approval": true,
  "created_by": 5
}
```

#### Backend Processing:
```javascript
const createPurchaseOrder = async (orderData, userId) => {
  const transaction = await db.sequelize.transaction();
  
  try {
    // Validate supplier and user permissions
    const supplier = await Supplier.findByPk(orderData.supplier_id);
    if (!supplier || supplier.status !== 'active') {
      throw new Error("Invalid or inactive supplier");
    }
    
    const user = await User.findByPk(userId);
    if (!user.hasPermission('create_purchase_orders')) {
      throw new Error("Insufficient permissions to create purchase orders");
    }
    
    // Calculate and validate totals
    const calculatedTotals = await calculateOrderTotals(orderData.items, orderData.supplier_id);
    if (Math.abs(calculatedTotals.total - orderData.total_amount) > 0.01) {
      throw new Error("Order total mismatch");
    }
    
    // Check approval requirements
    const requiresApproval = await checkApprovalRequirements(orderData.total_amount, userId);
    
    // Generate PO number
    const poNumber = await generatePONumber();
    
    // Create purchase order
    const purchaseOrder = await PurchaseOrder.create({
      po_number: poNumber,
      supplier_id: orderData.supplier_id,
      order_date: orderData.order_date,
      expected_delivery_date: orderData.expected_delivery_date,
      subtotal: orderData.subtotal,
      tax_amount: orderData.tax_amount,
      total_amount: orderData.total_amount,
      status: requiresApproval ? 'pending_approval' : 'approved',
      notes: orderData.notes,
      created_by: userId,
      requires_approval: requiresApproval
    }, { transaction });
    
    // Create purchase order items
    const orderItems = [];
    for (const item of orderData.items) {
      const orderItem = await PurchaseOrderItem.create({
        purchase_order_id: purchaseOrder.id,
        product_id: item.product_id,
        quantity: item.quantity,
        unit_cost: item.unit_cost,
        line_total: item.line_total,
        received_quantity: 0,
        status: 'pending'
      }, { transaction });
      
      orderItems.push(orderItem);
    }
    
    // Create approval workflow if required
    if (requiresApproval) {
      await createApprovalWorkflow(purchaseOrder.id, orderData.total_amount, userId, transaction);
    } else {
      // Send to supplier immediately
      await sendPOToSupplier(purchaseOrder.id);
    }
    
    // Create audit log
    await AuditLog.create({
      action: 'PURCHASE_ORDER_CREATED',
      entity_type: 'PurchaseOrder',
      entity_id: purchaseOrder.id,
      user_id: userId,
      changes: { created: purchaseOrder }
    }, { transaction });
    
    await transaction.commit();
    
    // Trigger notifications
    if (requiresApproval) {
      await notifyApprovers(purchaseOrder);
    } else {
      eventBus.emit('purchase_order.sent', { purchaseOrder, supplier });
    }
    
    return {
      success: true,
      purchase_order: purchaseOrder,
      items: orderItems,
      requires_approval: requiresApproval
    };
    
  } catch (error) {
    await transaction.rollback();
    throw error;
  }
};

const calculateOrderTotals = async (items, supplierId) => {
  let subtotal = 0;
  
  for (const item of items) {
    // Validate product exists and supplier can supply it
    const product = await Product.findByPk(item.product_id);
    if (!product) {
      throw new Error(`Product with ID ${item.product_id} not found`);
    }
    
    // Check if supplier has this product in their catalog
    const supplierProduct = await SupplierProduct.findOne({
      where: { supplier_id: supplierId, product_id: item.product_id }
    });
    
    if (supplierProduct && Math.abs(supplierProduct.cost_price - item.unit_cost) > 0.01) {
      throw new Error(`Unit cost mismatch for ${product.name}`);
    }
    
    subtotal += item.quantity * item.unit_cost;
  }
  
  // Calculate tax based on supplier location and tax rules
  const taxAmount = await calculatePurchaseTax(subtotal, supplierId);
  
  return {
    subtotal,
    tax: taxAmount,
    total: subtotal + taxAmount
  };
};

const checkApprovalRequirements = async (totalAmount, userId) => {
  const user = await User.findByPk(userId, {
    include: [{ model: Role, as: 'role' }]
  });
  
  const approvalLimits = await ApprovalLimit.findAll({
    where: { role_id: user.role_id, is_active: true },
    order: [['amount_limit', 'DESC']]
  });
  
  for (const limit of approvalLimits) {
    if (totalAmount <= limit.amount_limit) {
      return false; // User can approve this amount
    }
  }
  
  return true; // Requires higher approval
};

const createApprovalWorkflow = async (purchaseOrderId, amount, requesterId, transaction) => {
  // Find appropriate approvers based on amount
  const approvers = await getApproversForAmount(amount);
  
  const workflow = await ApprovalWorkflow.create({
    entity_type: 'PurchaseOrder',
    entity_id: purchaseOrderId,
    requester_id: requesterId,
    total_amount: amount,
    status: 'pending',
    current_step: 1,
    total_steps: approvers.length
  }, { transaction });
  
  // Create approval steps
  for (let i = 0; i < approvers.length; i++) {
    await ApprovalStep.create({
      workflow_id: workflow.id,
      step_number: i + 1,
      approver_id: approvers[i].id,
      status: i === 0 ? 'pending' : 'waiting',
      required: true
    }, { transaction });
  }
  
  return workflow;
};
```

---

## Problem Solving & Business Purpose

### Business Problems This System Solves:

1. **Manual Inventory Tracking Issues**
   - **Problem**: Traditional paper-based or spreadsheet inventory tracking leads to human errors, data inconsistency, and time wastage
   - **Solution**: Real-time digital tracking with automated updates and validation

2. **Stock Management Challenges**
   - **Problem**: Overstocking leads to capital wastage, understocking causes lost sales
   - **Solution**: Intelligent stock level monitoring with predictive analytics and automated reorder points

3. **Supplier Relationship Management**
   - **Problem**: Poor supplier communication, delayed orders, quality issues
   - **Solution**: Centralized supplier database with performance tracking and automated order management

4. **Sales & Revenue Optimization**
   - **Problem**: Lack of sales insights, pricing inconsistencies, missed discount opportunities
   - **Solution**: Comprehensive POS system with dynamic pricing and detailed analytics

5. **Operational Inefficiency**
   - **Problem**: Time-consuming manual processes, lack of integration between departments
   - **Solution**: Automated workflows with role-based access and integrated modules

---

## Purpose & Goals

### Primary Goals:
1. **Operational Excellence**: Streamline inventory operations to reduce manual work by 80%
2. **Cost Optimization**: Reduce inventory holding costs by 25-30% through better stock management
3. **Revenue Growth**: Increase sales by 15-20% through better product availability and pricing strategies
4. **Data-Driven Decisions**: Provide real-time insights for strategic business decisions
5. **Scalability**: Support business growth from small shops to enterprise-level operations

### Industry Standard Achievement:
- **ISO 9001 Compliance**: Quality management standards
- **SOX Compliance**: Financial reporting accuracy
- **GDPR Compliance**: Data protection and privacy
- **Industry 4.0 Ready**: IoT integration capabilities
- **Cloud-Native Architecture**: Scalable and resilient infrastructure

---

## Industry Standard Practices

### 1. **Scalability Best Practices**
- **Microservices Architecture**: Each module as independent service
- **Horizontal Scaling**: Auto-scaling based on load
- **Database Sharding**: Distribute data across multiple databases
- **CDN Integration**: Fast content delivery globally
- **Load Balancing**: Distribute traffic efficiently

### 2. **Security Standards**
- **OAuth 2.0 + JWT**: Secure authentication and authorization
- **Role-Based Access Control (RBAC)**: Granular permissions
- **Data Encryption**: AES-256 encryption at rest and in transit
- **API Rate Limiting**: Prevent abuse and DDoS attacks
- **Regular Security Audits**: Vulnerability assessments

### 3. **Maintainability Practices**
- **Clean Code Architecture**: SOLID principles implementation
- **Comprehensive Testing**: Unit, Integration, and E2E tests
- **CI/CD Pipeline**: Automated deployment and testing
- **Documentation Standards**: API documentation with OpenAPI
- **Code Review Process**: Peer review for all changes

### 4. **Performance Optimization**
- **Database Indexing**: Optimized query performance
- **Caching Strategy**: Redis for session and data caching
- **API Response Optimization**: Pagination and field selection
- **Image Optimization**: WebP format with lazy loading
- **Monitoring & Alerting**: Real-time performance tracking

---

## System Architecture Overview

### Technology Stack:
- **Frontend**: React.js with TypeScript, Material-UI/Ant Design
- **Backend**: Node.js with Express.js or Python with FastAPI
- **Database**: PostgreSQL (primary), Redis (caching)
- **Message Queue**: RabbitMQ or Apache Kafka
- **File Storage**: AWS S3 or Google Cloud Storage
- **Monitoring**: Prometheus + Grafana
- **Deployment**: Docker + Kubernetes

### Core Architecture Patterns:
- **Event-Driven Architecture**: For real-time updates
- **CQRS Pattern**: Separate read and write operations
- **Repository Pattern**: Data access abstraction
- **Observer Pattern**: For notifications and alerts
- **Factory Pattern**: For creating different product types

---

## Product Management Module

### Problem Solved:
Eliminates manual product catalog management, ensures data consistency, and provides comprehensive product lifecycle management.

### UX Flow:

#### Step 1: Product Creation
**User Journey:**
1. User clicks "Add New Product" button
2. System shows product creation form
3. User fills required fields (name, SKU, category, price, etc.)
4. User uploads product images
5. User sets inventory details (stock level, reorder point)
6. User clicks "Save Product"
7. System validates and creates product
8. Success confirmation shown

#### Step 2: Product Search & Management
**User Journey:**
1. User enters search term or uses filters
2. System displays filtered product list
3. User clicks on product to view details
4. User can edit, duplicate, or delete product
5. Changes are saved with audit trail

#### Step 3: Bulk Operations
**User Journey:**
1. User selects multiple products using checkboxes
2. User chooses bulk action (price update, category change, etc.)
3. System shows confirmation dialog
4. User confirms action
5. System processes in background with progress indicator

### Frontend Behavior:

#### Product List View:
```
┌─────────────────────────────────────────────────────────────┐
│ 🔍 Search Products    [Category ▼] [Status ▼] [+ Add Product] │
├─────────────────────────────────────────────────────────────┤
│ ☐ Product Name        SKU      Category    Stock   Price     │
│ ☐ iPhone 14 Pro      IP14P    Electronics  45      $999     │
│ ☐ Samsung Galaxy S23  SGS23    Electronics  23      $899     │
│ ☐ MacBook Pro M2      MBP22    Computers    12      $1999    │
├─────────────────────────────────────────────────────────────┤
│ [Bulk Actions ▼] Selected: 0    Page 1 of 25    [< 1 2 3 >] │
└─────────────────────────────────────────────────────────────┘
```

#### Product Creation Form:
```
┌─────────────────────────────────────────────────────────────┐
│ Add New Product                                    [✕ Close] │
├─────────────────────────────────────────────────────────────┤
│ Basic Information:                                          │
│ Product Name: [________________________] *Required         │
│ SKU: [____________] *Auto-generated                        │
│ Category: [Electronics ▼] *Required                        │
│ Brand: [Apple ▼]                                           │
│ Description: [________________________________]             │
│                                                             │
│ Pricing & Inventory:                                        │
│ Cost Price: [$_______] Purchase Price: [$_______]          │
│ Selling Price: [$_______] *Required                        │
│ Current Stock: [_____] Reorder Point: [_____]              │
│ Warehouse Location: [A1-B2-C3]                             │
│                                                             │
│ Images: [📷 Upload Images] Max 5 images, 2MB each          │
│ [img1.jpg] [img2.jpg] [+ Add More]                         │
│                                                             │
│ [Cancel] [Save as Draft] [Save & Add Another] [Save Product] │
└─────────────────────────────────────────────────────────────┘
```

### Logic & Backend Flow:

#### Product Creation API Flow:
```
POST /api/products
{
  "name": "iPhone 14 Pro",
  "sku": "IP14P-128-BLK",
  "category_id": 1,
  "brand_id": 2,
  "description": "Latest iPhone with Pro features",
  "cost_price": 800.00,
  "selling_price": 999.00,
  "current_stock": 50,
  "reorder_point": 10,
  "warehouse_location": "A1-B2-C3",
  "images": ["image1.jpg", "image2.jpg"],
  "attributes": {
    "color": "Black",
    "storage": "128GB",
    "warranty": "1 Year"
  }
}
```

#### Backend Processing Steps:
1. **Input Validation**:
   ```javascript
   // Validate required fields
   if (!name || !selling_price || !category_id) {
     return error("Required fields missing");
   }
   
   // Validate price ranges
   if (selling_price <= 0 || cost_price < 0) {
     return error("Invalid price values");
   }
   
   // Check SKU uniqueness
   const existingSKU = await Product.findOne({ sku });
   if (existingSKU) {
     return error("SKU already exists");
   }
   ```

2. **SKU Generation** (if not provided):
   ```javascript
   const generateSKU = (category, brand, name) => {
     const categoryCode = category.code.toUpperCase();
     const brandCode = brand.code.toUpperCase();
     const nameCode = name.substring(0, 3).toUpperCase();
     const timestamp = Date.now().toString().slice(-4);
     return `${categoryCode}-${brandCode}-${nameCode}-${timestamp}`;
   };
   ```

3. **Image Processing**:
   ```javascript
   const processImages = async (images) => {
     const processedImages = [];
     for (const image of images) {
       // Resize and optimize
       const optimized = await sharp(image)
         .resize(800, 600, { fit: 'inside' })
         .webp({ quality: 80 })
         .toBuffer();
       
       // Upload to cloud storage
       const url = await uploadToS3(optimized, `products/${sku}/${Date.now()}.webp`);
       processedImages.push(url);
     }
     return processedImages;
   };
   ```

4. **Database Transaction**:
   ```javascript
   const transaction = await db.beginTransaction();
   try {
     // Create product
     const product = await Product.create({
       name, sku, category_id, brand_id,
       cost_price, selling_price, description,
       created_by: user.id
     }, { transaction });
     
     // Create inventory record
     await Inventory.create({
       product_id: product.id,
       current_stock,
       reorder_point,
       warehouse_location
     }, { transaction });
     
     // Create product images
     if (images.length > 0) {
       const imageRecords = images.map(url => ({
         product_id: product.id,
         image_url: url,
         is_primary: images.indexOf(url) === 0
       }));
       await ProductImage.bulkCreate(imageRecords, { transaction });
     }
     
     // Create audit log
     await AuditLog.create({
       action: 'PRODUCT_CREATED',
       entity_type: 'Product',
       entity_id: product.id,
       user_id: user.id,
       changes: { created: product }
     }, { transaction });
     
     await transaction.commit();
     
     // Trigger events
     eventBus.emit('product.created', { product, user });
     
     return { success: true, product };
   } catch (error) {
     await transaction.rollback();
     throw error;
   }
   ```

### Edge Case Handling:

#### 1. **Duplicate SKU Prevention**:
```javascript
// Before creating product
const existingProduct = await Product.findOne({ 
  where: { sku: productData.sku } 
});

if (existingProduct) {
  if (existingProduct.is_deleted) {
    // Restore deleted product option
    return {
      error: "DUPLICATE_SKU_DELETED",
      message: "Product with this SKU was previously deleted. Restore it?",
      existing_product: existingProduct
    };
  } else {
    return {
      error: "DUPLICATE_SKU",
      message: "Product with this SKU already exists",
      existing_product: existingProduct
    };
  }
}
```

#### 2. **Image Upload Failures**:
```javascript
const uploadImagesWithRetry = async (images, maxRetries = 3) => {
  const results = [];
  
  for (const image of images) {
    let retries = 0;
    let uploaded = false;
    
    while (retries < maxRetries && !uploaded) {
      try {
        const url = await uploadToS3(image);
        results.push({ success: true, url });
        uploaded = true;
      } catch (error) {
        retries++;
        if (retries === maxRetries) {
          results.push({ 
            success: false, 
            error: error.message,
            fallback_action: "save_product_without_image"
          });
        } else {
          await sleep(1000 * retries); // Exponential backoff
        }
      }
    }
  }
  
  return results;
};
```

#### 3. **Concurrent Stock Updates**:
```javascript
// Use optimistic locking
const updateProductStock = async (productId, newStock, version) => {
  const result = await Product.update(
    { 
      current_stock: newStock,
      version: version + 1,
      updated_at: new Date()
    },
    { 
      where: { 
        id: productId, 
        version: version // Only update if version matches
      } 
    }
  );
  
  if (result[0] === 0) {
    throw new Error("CONCURRENT_UPDATE_CONFLICT");
  }
  
  return result;
};
```

#### 4. **Category Deletion with Products**:
```javascript
const deleteCategory = async (categoryId) => {
  const productsCount = await Product.count({
    where: { category_id: categoryId, is_deleted: false }
  });
  
  if (productsCount > 0) {
    return {
      error: "CATEGORY_HAS_PRODUCTS",
      message: `Cannot delete category. ${productsCount} products are using this category.`,
      suggested_actions: [
        "Move products to another category",
        "Delete all products first",
        "Archive category instead"
      ]
    };
  }
  
  // Proceed with deletion
  await Category.update(
    { is_deleted: true, deleted_at: new Date() },
    { where: { id: categoryId } }
  );
};
```

---

## POS System Module

### Problem Solved:
Streamlines sales process, ensures accurate billing, manages payment methods, and provides real-time inventory updates during sales.

### UX Flow:

#### Step 1: Customer & Cart Management
**User Journey:**
1. Cashier opens POS interface
2. Scans product barcode or searches manually
3. Product automatically added to cart with current price
4. Quantity can be adjusted
5. Discounts applied if applicable
6. Customer information added (optional for walk-in)

#### Step 2: Payment Processing
**User Journey:**
1. Cashier reviews total amount
2. Selects payment method (cash, card, digital wallet)
3. Processes payment through integrated terminal
4. System validates payment
5. Receipt generated and printed
6. Inventory automatically updated

#### Step 3: Receipt & Transaction Completion
**User Journey:**
1. Digital receipt sent to customer email/SMS
2. Physical receipt printed
3. Transaction logged in system
4. Cash drawer opens (if cash payment)
5. Change calculated and displayed

### Frontend Behavior:

#### POS Main Interface:
```
┌─────────────────────────────────────────────────────────────┐
│ FlowInventory POS                    Cashier: John Doe      │
│ Store: Main Branch          Transaction #: TXN-2024-001234  │
├─────────────────────────────────────────────────────────────┤
│ 🔍 Scan/Search Product: [________________] [🔍] [📷 Scan]    │
├─────────────────────────────────────────────────────────────┤
│ CART ITEMS:                                                 │
│ ┌─────────────────────────────────────────────────────────┐ │
│ │ iPhone 14 Pro (Black)           Qty: [2] [$999.00] ✕   │ │
│ │ SKU: IP14P-128-BLK             Subtotal: $1,998.00     │ │
│ │ [10% Discount Applied]                                  │ │
│ ├─────────────────────────────────────────────────────────┤ │
│ │ Samsung Galaxy Buds             Qty: [1] [$199.00] ✕   │ │
│ │ SKU: SGB-PRO-WHT               Subtotal: $199.00       │ │
│ └─────────────────────────────────────────────────────────┘ │
│                                                             │
│ Customer: [Walk-in Customer ▼] [📞 +1234567890]            │
│                                                             │
│ ┌─────────────────────────────────────────────────────────┐ │
│ │ Subtotal:           $2,197.00                           │ │
│ │ Discount:           -$199.80                            │ │
│ │ Tax (8.5%):         $169.86                             │ │
│ │ ─────────────────────────────                           │ │
│ │ TOTAL:              $2,167.06                           │ │
│ └─────────────────────────────────────────────────────────┘ │
│                                                             │
│ [💳 Card] [💵 Cash] [📱 Digital] [🎫 Store Credit] [⚡ Quick Sale] │
└─────────────────────────────────────────────────────────────┘
```

#### Payment Processing Screen:
```
┌─────────────────────────────────────────────────────────────┐
│ Payment Processing                        Amount: $2,167.06 │
├─────────────────────────────────────────────────────────────┤
│ Payment Method: 💳 Credit Card                              │
│                                                             │
│ ┌─────────────────────────────────────────────────────────┐ │
│ │ 💳 Processing Payment...                                │ │
│ │                                                         │ │
│ │ Please insert, tap, or swipe card                       │ │
│ │                                                         │ │
│ │ [████████████████████████████████████████████████████] │ │
│ │ Processing... Please wait                               │ │
│ └─────────────────────────────────────────────────────────┘ │
│                                                             │
│ Split Payment: [Enable ☐]                                  │
│ Tip Amount: [$_____] or [15%] [18%] [20%] [Custom]         │
│                                                             │
│ [Cancel Transaction] [Process Payment]                      │
└─────────────────────────────────────────────────────────────┘
```

#### Receipt Generation:
```
┌─────────────────────────────────────────────────────────────┐
│                    FlowInventory Store                      │
│                   123 Business Street                       │
│                  City, State 12345                          │
│                   Phone: (555) 123-4567                     │
│                                                             │
│ Transaction #: TXN-2024-001234                              │
│ Date: 2024-01-15 14:30:25                                   │
│ Cashier: John Doe                                           │
│ Customer: Walk-in Customer                                  │
│                                                             │
│ ─────────────────────────────────────────────────────────── │
│ ITEMS PURCHASED:                                            │
│                                                             │
│ iPhone 14 Pro (Black)                                       │
│ SKU: IP14P-128-BLK                                          │
│ Qty: 2 × $999.00                           $1,998.00       │
│ Discount (10%):                              -$199.80       │
│                                                             │
│ Samsung Galaxy Buds                                         │
│ SKU: SGB-PRO-WHT                                            │
│ Qty: 1 × $199.00                             $199.00       │
│                                                             │
│ ─────────────────────────────────────────────────────────── │
│ Subtotal:                                   $2,197.00       │
│ Discount:                                    -$199.80       │
│ Tax (8.5%):                                  $169.86        │
│ ─────────────────────────────────────────────────────────── │
│ TOTAL:                                      $2,167.06       │
│                                                             │
│ Payment Method: Credit Card                                 │
│ Card: ****1234 (Visa)                                       │
│ Approval Code: 123456                                       │
│                                                             │
│ ─────────────────────────────────────────────────────────── │
│ Thank you for your business!                                │
│ Return Policy: 30 days with receipt                         │
│ Customer Service: support@flowinventory.com                 │
│                                                             │
│ [QR Code for Digital Receipt]                               │
└─────────────────────────────────────────────────────────────┘
```

### Logic & Backend Flow:

#### Sale Transaction API Flow:
```
POST /api/pos/transactions
{
  "customer_id": null, // null for walk-in customers
  "items": [
    {
      "product_id": 1,
      "sku": "IP14P-128-BLK",
      "quantity": 2,
      "unit_price": 999.00,
      "discount_percentage": 10,
      "discount_amount": 199.80
    },
    {
      "product_id": 2,
      "sku": "SGB-PRO-WHT",
      "quantity": 1,
      "unit_price": 199.00,
      "discount_percentage": 0,
      "discount_amount": 0
    }
  ],
  "payment_method": "credit_card",
  "payment_details": {
    "card_last_four": "1234",
    "card_type": "visa",
    "approval_code": "123456",
    "transaction_id": "TXN_CC_789012"
  },
  "subtotal": 2197.00,
  "total_discount": 199.80,
  "tax_amount": 169.86,
  "total_amount": 2167.06,
  "cashier_id": 5,
  "store_id": 1
}
```

#### Backend Processing Steps:

1. **Inventory Validation**:
```javascript
const validateInventory = async (items) => {
  const validationResults = [];
  
  for (const item of items) {
    const product = await Product.findByPk(item.product_id, {
      include: [{ model: Inventory, as: 'inventory' }]
    });
    
    if (!product) {
      validationResults.push({
        product_id: item.product_id,
        error: "PRODUCT_NOT_FOUND",
        message: "Product not found in system"
      });
      continue;
    }
    
    if (!product.is_active) {
      validationResults.push({
        product_id: item.product_id,
        error: "PRODUCT_INACTIVE",
        message: "Product is not active for sale"
      });
      continue;
    }
    
    const availableStock = product.inventory.current_stock;
    if (availableStock < item.quantity) {
      validationResults.push({
        product_id: item.product_id,
        error: "INSUFFICIENT_STOCK",
        message: `Only ${availableStock} units available, requested ${item.quantity}`,
        available_stock: availableStock
      });
      continue;
    }
    
    validationResults.push({
      product_id: item.product_id,
      status: "VALID",
      available_stock: availableStock
    });
  }
  
  return validationResults;
};
```

2. **Price Validation & Calculation**:
```javascript
const validatePricing = async (items) => {
  let subtotal = 0;
  let totalDiscount = 0;
  const validatedItems = [];
  
  for (const item of items) {
    const product = await Product.findByPk(item.product_id);
    const currentPrice = product.selling_price;
    
    // Validate unit price matches current price
    if (Math.abs(item.unit_price - currentPrice) > 0.01) {
      throw new Error(`Price mismatch for ${product.name}. Current: $${currentPrice}, Provided: $${item.unit_price}`);
    }
    
    // Calculate line totals
    const lineSubtotal = item.quantity * item.unit_price;
    const lineDiscount = item.discount_amount || 0;
    const lineTotal = lineSubtotal - lineDiscount;
    
    subtotal += lineSubtotal;
    totalDiscount += lineDiscount;
    
    validatedItems.push({
      ...item,
      line_subtotal: lineSubtotal,
      line_discount: lineDiscount,
      line_total: lineTotal,
      product_name: product.name
    });
  }
  
  return { validatedItems, subtotal, totalDiscount };
};
```

3. **Tax Calculation**:
```javascript
const calculateTax = async (subtotal, discount, storeId) => {
  const store = await Store.findByPk(storeId, {
    include: [{ model: TaxRate, as: 'taxRates' }]
  });
  
  const taxableAmount = subtotal - discount;
  let totalTax = 0;
  
  for (const taxRate of store.taxRates) {
    if (taxRate.is_active) {
      const taxAmount = (taxableAmount * taxRate.rate) / 100;
      totalTax += taxAmount;
    }
  }
  
  return {
    taxable_amount: taxableAmount,
    tax_amount: totalTax,
    tax_rates: store.taxRates.filter(rate => rate.is_active)
  };
};
```

4. **Payment Processing**:
```javascript
const processPayment = async (paymentData, amount) => {
  const { payment_method, payment_details } = paymentData;
  
  switch (payment_method) {
    case 'credit_card':
      return await processCreditCardPayment(payment_details, amount);
    case 'cash':
      return await processCashPayment(payment_details, amount);
    case 'digital_wallet':
      return await processDigitalWalletPayment(payment_details, amount);
    case 'store_credit':
      return await processStoreCreditPayment(payment_details, amount);
    default:
      throw new Error(`Unsupported payment method: ${payment_method}`);
  }
};

const processCreditCardPayment = async (cardDetails, amount) => {
  // Integration with payment gateway (Stripe, Square, etc.)
  try {
    const paymentIntent = await stripe.paymentIntents.create({
      amount: Math.round(amount * 100), // Convert to cents
      currency: 'usd',
      payment_method: cardDetails.payment_method_id,
      confirmation_method: 'manual',
      confirm: true
    });
    
    if (paymentIntent.status === 'succeeded') {
      return {
        success: true,
        transaction_id: paymentIntent.id,
        approval_code: paymentIntent.charges.data[0].outcome.seller_message,
        card_last_four: cardDetails.card_last_four,
        card_type: cardDetails.card_type
      };
    } else {
      throw new Error(`Payment failed: ${paymentIntent.status}`);
    }
  } catch (error) {
    return {
      success: false,
      error: error.message,
      decline_reason: error.decline_code
    };
  }
};
```

5. **Transaction Creation with Inventory Update**:
```javascript
const createTransaction = async (transactionData) => {
  const transaction = await db.sequelize.transaction();
  
  try {
    // Create main transaction record
    const saleTransaction = await Transaction.create({
      transaction_number: generateTransactionNumber(),
      customer_id: transactionData.customer_id,
      cashier_id: transactionData.cashier_id,
      store_id: transactionData.store_id,
      subtotal: transactionData.subtotal,
      discount_amount: transactionData.total_discount,
      tax_amount: transactionData.tax_amount,
      total_amount: transactionData.total_amount,
      payment_method: transactionData.payment_method,
      payment_status: 'completed',
      transaction_date: new Date(),
      status: 'completed'
    }, { transaction });
    
    // Create transaction items
    const transactionItems = [];
    for (const item of transactionData.items) {
      const transactionItem = await TransactionItem.create({
        transaction_id: saleTransaction.id,
        product_id: item.product_id,
        quantity: item.quantity,
        unit_price: item.unit_price,
        discount_amount: item.discount_amount,
        line_total: item.line_total
      }, { transaction });
      
      transactionItems.push(transactionItem);
      
      // Update inventory
      await Inventory.decrement('current_stock', {
        by: item.quantity,
        where: { product_id: item.product_id },
        transaction
      });
      
      // Create inventory movement record
      await InventoryMovement.create({
        product_id: item.product_id,
        movement_type: 'sale',
        quantity: -item.quantity,
        reference_type: 'transaction',
        reference_id: saleTransaction.id,
        notes: `Sale transaction ${saleTransaction.transaction_number}`
      }, { transaction });
    }
    
    // Create payment record
    await Payment.create({
      transaction_id: saleTransaction.id,
      payment_method: transactionData.payment_method,
      amount: transactionData.total_amount,
      payment_details: transactionData.payment_details,
      status: 'completed',
      processed_at: new Date()
    }, { transaction });
    
    // Create audit log
    await AuditLog.create({
      action: 'TRANSACTION_COMPLETED',
      entity_type: 'Transaction',
      entity_id: saleTransaction.id,
      user_id: transactionData.cashier_id,
      changes: { created: saleTransaction }
    }, { transaction });
    
    await transaction.commit();
    
    // Trigger events
    eventBus.emit('transaction.completed', { 
      transaction: saleTransaction, 
      items: transactionItems 
    });
    
    // Check for low stock alerts
    await checkLowStockAlerts(transactionData.items);
    
    return {
      success: true,
      transaction: saleTransaction,
      items: transactionItems
    };
    
  } catch (error) {
    await transaction.rollback();
    throw error;
  }
};
```

### Edge Case Handling:

#### 1. **Insufficient Stock During Sale**:
```javascript
const handleInsufficientStock = async (productId, requestedQty, availableQty) => {
  return {
    error: "INSUFFICIENT_STOCK",
    message: `Only ${availableQty} units available for this product`,
    suggested_actions: [
      {
        action: "PARTIAL_SALE",
        description: `Sell ${availableQty} units instead`,
        available_quantity: availableQty
      },
      {
        action: "CHECK_OTHER_LOCATIONS",
        description: "Check stock at other store locations",
        other_locations: await getOtherStoreStock(productId)
      },
      {
        action: "BACKORDER",
        description: "Create backorder for remaining quantity",
        backorder_quantity: requestedQty - availableQty
      },
      {
        action: "REMOVE_ITEM",
        description: "Remove item from cart"
      }
    ]
  };
};
```

#### 2. **Payment Processing Failures**:
```javascript
const handlePaymentFailure = async (transactionId, failureReason) => {
  // Restore inventory if payment fails after stock deduction
  const transaction = await Transaction.findByPk(transactionId, {
    include: [{ model: TransactionItem, as: 'items' }]
  });
  
  if (transaction && transaction.status === 'pending') {
    const dbTransaction = await db.sequelize.transaction();
    
    try {
      // Restore inventory
      for (const item of transaction.items) {
        await Inventory.increment('current_stock', {
          by: item.quantity,
          where: { product_id: item.product_id },
          transaction: dbTransaction
        });
        
        // Create reversal inventory movement
        await InventoryMovement.create({
          product_id: item.product_id,
          movement_type: 'sale_reversal',
          quantity: item.quantity,
          reference_type: 'transaction',
          reference_id: transactionId,
          notes: `Payment failed - inventory restored`
        }, { transaction: dbTransaction });
      }
      
      // Update transaction status
      await Transaction.update({
        status: 'failed',
        failure_reason: failureReason,
        failed_at: new Date()
      }, { 
        where: { id: transactionId },
        transaction: dbTransaction 
      });
      
      await dbTransaction.commit();
      
      return {
        inventory_restored: true,
        message: "Inventory has been restored due to payment failure"
      };
      
    } catch (error) {
      await dbTransaction.rollback();
      throw new Error("Failed to restore inventory after payment failure");
    }
  }
};
```

#### 3. **Network Connectivity Issues**:
```javascript
const handleOfflineMode = {
  // Store transactions locally when offline
  storeOfflineTransaction: async (transactionData) => {
    const offlineTransaction = {
      ...transactionData,
      id: generateOfflineId(),
      status: 'offline_pending',
      created_at: new Date(),
      sync_status: 'pending'
    };
    
    // Store in local storage or IndexedDB
    await localDB.transactions.add(offlineTransaction);
    
    return {
      success: true,
      offline_transaction_id: offlineTransaction.id,
      message: "Transaction stored offline. Will sync when connection is restored."
    };
  },
  
  // Sync offline transactions when connection is restored
  syncOfflineTransactions: async () => {
    const offlineTransactions = await localDB.transactions
      .where('sync_status')
      .equals('pending')
      .toArray();
    
    const syncResults = [];
    
    for (const transaction of offlineTransactions) {
      try {
        // Validate inventory is still available
        const validationResult = await validateInventory(transaction.items);
        const hasErrors = validationResult.some(result => result.error);
        
        if (hasErrors) {
          syncResults.push({
            offline_id: transaction.id,
            status: 'failed',
            reason: 'inventory_unavailable',
            validation_errors: validationResult.filter(r => r.error)
          });
          continue;
        }
        
        // Process the transaction
        const result = await createTransaction(transaction);
        
        if (result.success) {
          // Mark as synced
          await localDB.transactions.update(transaction.id, {
            sync_status: 'completed',
            server_transaction_id: result.transaction.id,
            synced_at: new Date()
          });
          
          syncResults.push({
            offline_id: transaction.id,
            status: 'success',
            server_transaction_id: result.transaction.id
          });
        }
        
      } catch (error) {
        syncResults.push({
          offline_id: transaction.id,
          status: 'failed',
          reason: error.message
        });
      }
    }
    
    return syncResults;
  }
};
```

#### 4. **Concurrent Sales of Same Product**:
```javascript
const handleConcurrentSales = async (productId, requestedQty) => {
  // Use database-level locking to prevent overselling
  const product = await Product.findByPk(productId, {
    include: [{ model: Inventory, as: 'inventory' }],
    lock: true, // Row-level lock
    transaction: currentTransaction
  });
  
  const currentStock = product.inventory.current_stock;
  
  if (currentStock < requestedQty) {
    throw new Error(`CONCURRENT_SALE_CONFLICT: Only ${currentStock} units available`);
  }
  
  // Proceed with stock deduction
  await Inventory.update({
    current_stock: currentStock - requestedQty,
    last_updated: new Date()
  }, {
    where: { product_id: productId },
    transaction: currentTransaction
  });
  
  return { success: true, remaining_stock: currentStock - requestedQty };
};
```

---█████████████████████████████████████] 85%         │ │
│ │                                                         │ │
│ │ Status: Waiting for card authorization...               │ │
│ └─────────────────────────────────────────────────────────┘ │
│                                                             │
│ Transaction Details:                                        │
│ • Items: 3                                                  │
│ • Payment Method: Visa ****1234                             │
│ • Authorization Code: AUTH123456                            │
│                                                             │
│ [Cancel Transaction] [Manual Entry] [Try Again]            │
└─────────────────────────────────────────────────────────────┘
```

### Logic & Backend Flow:

#### Sale Transaction API Flow:
```
POST /api/pos/transactions
{
  "customer_id": 12345,
  "cashier_id": 67890,
  "store_id": 1,
  "items": [
    {
      "product_id": 101,
      "sku": "IP14P-128-BLK",
      "quantity": 2,
      "unit_price": 999.00,
      "discount_amount": 199.80,
      "discount_type": "percentage",
      "discount_value": 10
    },
    {
      "product_id": 102,
      "sku": "SGB-PRO-WHT",
      "quantity": 1,
      "unit_price": 199.00,
      "discount_amount": 0
    }
  ],
  "payment_method": "credit_card",
  "payment_details": {
    "card_type": "visa",
    "last_four": "1234",
    "authorization_code": "AUTH123456"
  },
  "subtotal": 2197.00,
  "total_discount": 199.80,
  "tax_amount": 169.86,
  "total_amount": 2167.06
}
```

#### Backend Processing Steps:

1. **Transaction Validation**:
```javascript
const validateTransaction = async (transactionData) => {
  // Validate cashier permissions
  const cashier = await User.findByPk(transactionData.cashier_id);
  if (!cashier || !cashier.hasRole('cashier')) {
    throw new Error('INVALID_CASHIER');
  }
  
  // Validate store is active
  const store = await Store.findByPk(transactionData.store_id);
  if (!store || !store.is_active) {
    throw new Error('STORE_INACTIVE');
  }
  
  // Validate items availability
  for (const item of transactionData.items) {
    const product = await Product.findByPk(item.product_id);
    if (!product || product.is_deleted) {
      throw new Error(`PRODUCT_NOT_FOUND: ${item.sku}`);
    }
    
    const inventory = await Inventory.findOne({
      where: { product_id: item.product_id, store_id: transactionData.store_id }
    });
    
    if (!inventory || inventory.current_stock < item.quantity) {
      throw new Error(`INSUFFICIENT_STOCK: ${item.sku}`);
    }
  }
  
  return true;
};
```

2. **Price & Discount Calculation**:
```javascript
const calculateTransactionTotals = async (items, customer) => {
  let subtotal = 0;
  let totalDiscount = 0;
  
  for (const item of items) {
    const product = await Product.findByPk(item.product_id);
    
    // Get current price (may have changed since cart creation)
    const currentPrice = await getPriceForCustomer(product, customer);
    item.unit_price = currentPrice;
    
    // Calculate line total
    const lineSubtotal = currentPrice * item.quantity;
    subtotal += lineSubtotal;
    
    // Apply discounts
    const applicableDiscounts = await getApplicableDiscounts(product, customer, item.quantity);
    let lineDiscount = 0;
    
    for (const discount of applicableDiscounts) {
      if (discount.type === 'percentage') {
        lineDiscount += (lineSubtotal * discount.value / 100);
      } else if (discount.type === 'fixed') {
        lineDiscount += discount.value;
      }
    }
    
    item.discount_amount = Math.min(lineDiscount, lineSubtotal);
    totalDiscount += item.discount_amount;
  }
  
  // Calculate tax
  const taxableAmount = subtotal - totalDiscount;
  const taxRate = await getTaxRate(store.location);
  const taxAmount = taxableAmount * (taxRate / 100);
  
  return {
    subtotal,
    total_discount: totalDiscount,
    tax_amount: taxAmount,
    total_amount: subtotal - totalDiscount + taxAmount
  };
};
```

3. **Payment Processing**:
```javascript
const processPayment = async (paymentData, amount) => {
  switch (paymentData.payment_method) {
    case 'credit_card':
    case 'debit_card':
      return await processCardPayment(paymentData, amount);
    
    case 'cash':
      return await processCashPayment(paymentData, amount);
    
    case 'digital_wallet':
      return await processDigitalWalletPayment(paymentData, amount);
    
    case 'store_credit':
      return await processStoreCreditPayment(paymentData, amount);
    
    default:
      throw new Error('UNSUPPORTED_PAYMENT_METHOD');
  }
};

const processCardPayment = async (paymentData, amount) => {
  try {
    // Integrate with payment gateway (Stripe, Square, etc.)
    const paymentIntent = await stripe.paymentIntents.create({
      amount: Math.round(amount * 100), // Convert to cents
      currency: 'usd',
      payment_method: paymentData.payment_method_id,
      confirmation_method: 'manual',
      confirm: true
    });
    
    if (paymentIntent.status === 'succeeded') {
      return {
        success: true,
        transaction_id: paymentIntent.id,
        authorization_code: paymentIntent.charges.data[0].authorization_code,
        last_four: paymentIntent.charges.data[0].payment_method_details.card.last4
      };
    } else {
      throw new Error('PAYMENT_FAILED');
    }
  } catch (error) {
    return {
      success: false,
      error: error.message,
      decline_code: error.decline_code
    };
  }
};
```

4. **Inventory Update & Transaction Recording**:
```javascript
const completeSaleTransaction = async (transactionData) => {
  const transaction = await db.beginTransaction();
  
  try {
    // Create sale transaction record
    const sale = await Sale.create({
      transaction_number: generateTransactionNumber(),
      customer_id: transactionData.customer_id,
      cashier_id: transactionData.cashier_id,
      store_id: transactionData.store_id,
      subtotal: transactionData.subtotal,
      total_discount: transactionData.total_discount,
      tax_amount: transactionData.tax_amount,
      total_amount: transactionData.total_amount,
      payment_method: transactionData.payment_method,
      payment_status: 'completed',
      sale_date: new Date()
    }, { transaction });
    
    // Create sale items
    for (const item of transactionData.items) {
      await SaleItem.create({
        sale_id: sale.id,
        product_id: item.product_id,
        quantity: item.quantity,
        unit_price: item.unit_price,
        discount_amount: item.discount_amount,
        line_total: (item.unit_price * item.quantity) - item.discount_amount
      }, { transaction });
      
      // Update inventory
      await Inventory.decrement('current_stock', {
        by: item.quantity,
        where: {
          product_id: item.product_id,
          store_id: transactionData.store_id
        },
        transaction
      });
      
      // Create inventory movement record
      await InventoryMovement.create({
        product_id: item.product_id,
        store_id: transactionData.store_id,
        movement_type: 'sale',
        quantity: -item.quantity,
        reference_type: 'sale',
        reference_id: sale.id,
        notes: `Sale transaction ${sale.transaction_number}`
      }, { transaction });
    }
    
    // Record payment
    await Payment.create({
      sale_id: sale.id,
      payment_method: transactionData.payment_method,
      amount: transactionData.total_amount,
      payment_status: 'completed',
      payment_details: transactionData.payment_details,
      processed_at: new Date()
    }, { transaction });
    
    await transaction.commit();
    
    // Trigger events
    eventBus.emit('sale.completed', { sale, items: transactionData.items });
    eventBus.emit('inventory.updated', { 
      products: transactionData.items.map(item => item.product_id),
      store_id: transactionData.store_id
    });
    
    // Generate receipt
    const receipt = await generateReceipt(sale.id);
    
    return {
      success: true,
      sale,
      receipt,
      transaction_number: sale.transaction_number
    };
    
  } catch (error) {
    await transaction.rollback();
    throw error;
  }
};
```

### Edge Case Handling:

#### 1. **Payment Gateway Timeout**:
```javascript
const processPaymentWithTimeout = async (paymentData, amount, timeoutMs = 30000) => {
  return Promise.race([
    processCardPayment(paymentData, amount),
    new Promise((_, reject) => 
      setTimeout(() => reject(new Error('PAYMENT_TIMEOUT')), timeoutMs)
    )
  ]).catch(async (error) => {
    if (error.message === 'PAYMENT_TIMEOUT') {
      // Create pending transaction for manual verification
      await PendingTransaction.create({
        payment_data: paymentData,
        amount,
        status: 'timeout',
        created_at: new Date()
      });
      
      return {
        success: false,
        error: 'PAYMENT_TIMEOUT',
        message: 'Payment processing timed out. Transaction saved for manual verification.',
        action_required: 'manual_verification'
      };
    }
    throw error;
  });
};
```

#### 2. **Insufficient Stock During Sale**:
```javascript
const handleInsufficientStock = async (productId, requestedQty, availableQty) => {
  const product = await Product.findByPk(productId);
  
  // Check if stock is available in other stores
  const otherStoreStock = await Inventory.findAll({
    where: {
      product_id: productId,
      current_stock: { [Op.gt]: 0 },
      store_id: { [Op.ne]: currentStoreId }
    },
    include: [{ model: Store, attributes: ['name', 'location'] }]
  });
  
  const suggestions = [];
  
  if (otherStoreStock.length > 0) {
    suggestions.push({
      type: 'transfer_stock',
      message: `${requestedQty - availableQty} units available in other stores`,
      stores: otherStoreStock.map(stock => ({
        store_name: stock.Store.name,
        available_qty: stock.current_stock
      }))
    });
  }
  
  // Check if backorder is possible
  const supplier = await getPreferredSupplier(productId);
  if (supplier && supplier.allows_backorder) {
    suggestions.push({
      type: 'backorder',
      message: `Can order ${requestedQty - availableQty} units from supplier`,
      estimated_delivery: supplier.average_delivery_days
    });
  }
  
  // Suggest partial sale
  if (availableQty > 0) {
    suggestions.push({
      type: 'partial_sale',
      message: `Sell ${availableQty} units now, backorder remaining ${requestedQty - availableQty}`,
      available_qty: availableQty
    });
  }
  
  return {
    error: 'INSUFFICIENT_STOCK',
    product_name: product.name,
    requested_qty: requestedQty,
    available_qty: availableQty,
    suggestions
  };
};
```

#### 3. **Receipt Printing Failure**:
```javascript
const handleReceiptPrinting = async (saleId, retryCount = 0, maxRetries = 3) => {
  try {
    const receipt = await generateReceipt(saleId);
    await printReceipt(receipt);
    
    return { success: true, receipt };
  } catch (error) {
    if (retryCount < maxRetries) {
      // Retry with exponential backoff
      await sleep(1000 * Math.pow(2, retryCount));
      return handleReceiptPrinting(saleId, retryCount + 1, maxRetries);
    } else {
      // Save receipt for manual printing
      await FailedReceipt.create({
        sale_id: saleId,
        receipt_data: receipt,
        error_message: error.message,
        retry_count: retryCount,
        created_at: new Date()
      });
      
      // Send digital receipt as fallback
      const sale = await Sale.findByPk(saleId, {
        include: [{ model: Customer, attributes: ['email', 'phone'] }]
      });
      
      if (sale.Customer && sale.Customer.email) {
        await sendDigitalReceipt(sale.Customer.email, receipt);
      }
      
      return {
        success: false,
        error: 'RECEIPT_PRINT_FAILED',
        message: 'Receipt saved for manual printing. Digital receipt sent to customer.',
        receipt
      };
    }
  }
};
```

---

## Supplier Management Module

### Problem Solved:
Centralizes supplier information, tracks performance metrics, manages contracts and compliance, and streamlines supplier communication.

### UX Flow:

#### Step 1: Supplier Registration
**User Journey:**
1. User clicks "Add New Supplier"
2. System shows supplier registration form
3. User fills basic information (name, contact, address)
4. User adds business details (tax ID, certifications)
5. User uploads required documents
6. User sets payment terms and conditions
7. System validates and creates supplier profile

#### Step 2: Supplier Performance Tracking
**User Journey:**
1. User navigates to supplier dashboard
2. System displays performance metrics
3. User can view delivery history, quality ratings
4. User can add performance notes and ratings
5. System generates supplier scorecards

#### Step 3: Contract Management
**User Journey:**
1. User creates new contract with supplier
2. System shows contract template
3. User fills terms, pricing, and conditions
4. User sets contract duration and renewal terms
5. System tracks contract status and expiry alerts

### Frontend Behavior:

#### Supplier List View:
```
┌─────────────────────────────────────────────────────────────┐
│ Supplier Management                        [+ Add Supplier] │
├─────────────────────────────────────────────────────────────┤
│ 🔍 Search Suppliers    [Category ▼] [Status ▼] [Location ▼] │
├─────────────────────────────────────────────────────────────┤
│ Supplier Name          Contact         Rating    Status     │
│ ┌─────────────────────────────────────────────────────────┐ │
│ │ 🏢 TechSupply Corp    📞 +1-555-0123  ⭐⭐⭐⭐⭐ Active   │ │
│ │    Electronics        📧 orders@tech   4.8/5.0          │ │
│ │    📍 New York, NY    💰 Net 30       Last Order: 2d ago │ │
│ │    [View] [Edit] [Orders] [Performance]                 │ │
│ ├─────────────────────────────────────────────────────────┤ │
│ │ 🏢 Global Parts Ltd   📞 +1-555-0456  ⭐⭐⭐⭐⚪ Active   │ │
│ │    Auto Parts         📧 sales@global  4.2/5.0          │ │
│ │    📍 Detroit, MI     💰 Net 15       Last Order: 1w ago │ │
│ │    [View] [Edit] [Orders] [Performance]                 │ │
│ └─────────────────────────────────────────────────────────┘ │
│                                                             │
│ Page 1 of 15                                    [< 1 2 3 >] │
└─────────────────────────────────────────────────────────────┘
```

#### Supplier Profile View:
```
┌─────────────────────────────────────────────────────────────┐
│ TechSupply Corp                                   [✏️ Edit] │
├─────────────────────────────────────────────────────────────┤
│ 📊 Performance Score: 4.8/5.0    📈 Trend: ↗️ Improving    │
│                                                             │
│ 📋 Basic Information:                                       │
│ • Business Name: TechSupply Corporation                     │
│ • Contact Person: John Smith (Procurement Manager)         │
│ • Phone: +1-555-0123  Email: orders@techsupply.com         │
│ • Address: 123 Tech Street, New York, NY 10001             │
│ • Tax ID: 12-3456789  DUNS: 123456789                      │
│                                                             │
│ 💼 Business Details:                                        │
│ • Category: Electronics & Components                        │
│ • Established: 1995  Employees: 500+                       │
│ • Certifications: ISO 9001, ISO 14001, RoHS                │
│ • Payment Terms: Net 30 Days                               │
│ • Credit Limit: $50,000                                     │
│                                                             │
│ 📈 Performance Metrics (Last 12 Months):                   │
│ ┌─────────────────────────────────────────────────────────┐ │
│ │ On-Time Delivery: 96% ████████████████████████████████▒ │ │
│ │ Quality Rating:   4.8 ████████████████████████████████▒ │ │
│ │ Order Accuracy:   98% ████████████████████████████████▓ │ │
│ │ Response Time:    4.2 ████████████████████████████████▒ │ │
│ └─────────────────────────────────────────────────────────┘ │
│                                                             │
│ 📄 Documents: [Contract.pdf] [Certificate.pdf] [W9.pdf]    │
│                                                             │
│ [📞 Contact] [📋 New Order] [📊 Reports] [📝 Add Note]      │
└─────────────────────────────────────────────────────────────┘
```

### Logic & Backend Flow:

#### Supplier Creation API:
```
POST /api/suppliers
{
  "business_name": "TechSupply Corporation",
  "contact_person": "John Smith",
  "title": "Procurement Manager",
  "phone": "+1-555-0123",
  "email": "orders@techsupply.com",
  "address": {
    "street": "123 Tech Street",
    "city": "New York",
    "state": "NY",
    "zip_code": "10001",
    "country": "USA"
  },
  "business_details": {
    "tax_id": "12-3456789",
    "duns_number": "123456789",
    "established_year": 1995,
    "employee_count": "500+",
    "annual_revenue": "10M-50M"
  },
  "categories": ["electronics", "components"],
  "payment_terms": {
    "net_days": 30,
    "early_payment_discount": 2,
    "early_payment_days": 10
  },
  "credit_limit": 50000.00,
  "certifications": ["ISO 9001", "ISO 14001", "RoHS"],
  "documents": [
    {
      "type": "business_license",
      "file_name": "business_license.pdf",
      "file_url": "https://storage.example.com/docs/business_license.pdf"
    }
  ]
}
```

#### Backend Processing:

1. **Supplier Validation & Creation**:
```javascript
const createSupplier = async (supplierData, userId) => {
  const transaction = await db.beginTransaction();
  
  try {
    // Validate business information
    await validateBusinessInfo(supplierData);
    
    // Check for duplicate suppliers
    const existingSupplier = await Supplier.findOne({
      where: {
        [Op.or]: [
          { email: supplierData.email },
          { tax_id: supplierData.business_details.tax_id },
          { duns_number: supplierData.business_details.duns_number }
        ]
      }
    });
    
    if (existingSupplier) {
      throw new Error('DUPLICATE_SUPPLIER');
    }
    
    // Create supplier record
    const supplier = await Supplier.create({
      business_name: supplierData.business_name,
      contact_person: supplierData.contact_person,
      title: supplierData.title,
      phone: supplierData.phone,
      email: supplierData.email,
      tax_id: supplierData.business_details.tax_id,
      duns_number: supplierData.business_details.duns_number,
      established_year: supplierData.business_details.established_year,
      employee_count: supplierData.business_details.employee_count,
      annual_revenue: supplierData.business_details.annual_revenue,
      credit_limit: supplierData.credit_limit,
      status: 'pending_verification',
      created_by: userId
    }, { transaction });
    
    // Create address record
    await SupplierAddress.create({
      supplier_id: supplier.id,
      type: 'business',
      street: supplierData.address.street,
      city: supplierData.address.city,
      state: supplierData.address.state,
      zip_code: supplierData.address.zip_code,
      country: supplierData.address.country,
      is_primary: true
    }, { transaction });
    
    // Create payment terms
    await SupplierPaymentTerms.create({
      supplier_id: supplier.id,
      net_days: supplierData.payment_terms.net_days,
      early_payment_discount: supplierData.payment_terms.early_payment_discount,
      early_payment_days: supplierData.payment_terms.early_payment_days
    }, { transaction });
    
    // Add categories
    if (supplierData.categories && supplierData.categories.length > 0) {
      const categoryRecords = supplierData.categories.map(category => ({
        supplier_id: supplier.id,
        category: category
      }));
      await SupplierCategory.bulkCreate(categoryRecords, { transaction });
    }
    
    // Add certifications
    if (supplierData.certifications && supplierData.certifications.length > 0) {
      const certificationRecords = supplierData.certifications.map(cert => ({
        supplier_id: supplier.id,
        certification_name: cert,
        status: 'pending_verification'
      }));
      await SupplierCertification.bulkCreate(certificationRecords, { transaction });
    }
    
    // Process documents
    if (supplierData.documents && supplierData.documents.length > 0) {
      const documentRecords = supplierData.documents.map(doc => ({
        supplier_id: supplier.id,
        document_type: doc.type,
        file_name: doc.file_name,
        file_url: doc.file_url,
        upload_date: new Date(),
        status: 'pending_review'
      }));
      await SupplierDocument.bulkCreate(documentRecords, { transaction });
    }
    
    // Initialize performance metrics
    await SupplierPerformance.create({
      supplier_id: supplier.id,
      on_time_delivery_rate: 0,
      quality_rating: 0,
      order_accuracy_rate: 0,
      response_time_hours: 0,
      total_orders: 0,
      evaluation_period_start: new Date()
    }, { transaction });
    
    await transaction.commit();
    
    // Trigger verification workflow
    eventBus.emit('supplier.created', { supplier, userId });
    
    return {
      success: true,
      supplier,
      message: 'Supplier created successfully. Verification process initiated.'
    };
    
  } catch (error) {
    await transaction.rollback();
    throw error;
  }
};
```

2. **Performance Tracking System**:
```javascript
const updateSupplierPerformance = async (supplierId, orderData) => {
  const performance = await SupplierPerformance.findOne({
    where: { supplier_id: supplierId }
  });
  
  if (!performance) {
    throw new Error('PERFORMANCE_RECORD_NOT_FOUND');
  }
  
  // Calculate new metrics
  const totalOrders = performance.total_orders + 1;
  
  // On-time delivery calculation
  const wasOnTime = orderData.delivered_date <= orderData.expected_delivery_date;
  const onTimeDeliveries = performance.on_time_deliveries + (wasOnTime ? 1 : 0);
  const onTimeDeliveryRate = (onTimeDeliveries / totalOrders) * 100;
  
  // Quality rating (weighted average)
  const currentQualityTotal = performance.quality_rating * performance.total_orders;
  const newQualityTotal = currentQualityTotal + orderData.quality_rating;
  const qualityRating = newQualityTotal / totalOrders;
  
  // Order accuracy
  const wasAccurate = orderData.items_received === orderData.items_ordered;
  const accurateOrders = performance.accurate_orders + (wasAccurate ? 1 : 0);
  const orderAccuracyRate = (accurateOrders / totalOrders) * 100;
  
  // Response time (weighted average)
  const currentResponseTotal = performance.response_time_hours * performance.total_orders;
  const newResponseTotal = currentResponseTotal + orderData.response_time_hours;
  const responseTimeHours = newResponseTotal / totalOrders;
  
  // Update performance record
  await performance.update({
    total_orders: totalOrders,
    on_time_deliveries: onTimeDeliveries,
    on_time_delivery_rate: onTimeDeliveryRate,
    quality_rating: qualityRating,
    accurate_orders: accurateOrders,
    order_accuracy_rate: orderAccuracyRate,
    response_time_hours: responseTimeHours,
    last_updated: new Date()
  });
  
  // Create performance history record
  await SupplierPerformanceHistory.create({
    supplier_id: supplierId,
    order_id: orderData.order_id,
    on_time_delivery: wasOnTime,
    quality_rating: orderData.quality_rating,
    order_accuracy: wasAccurate,
    response_time_hours: orderData.response_time_hours,
    notes: orderData.performance_notes,
    recorded_date: new Date()
  });
  
  // Check if supplier rating changed significantly
  const previousRating = await calculateOverallRating(performance);
  const newRating = await calculateOverallRating(performance);
  
  if (Math.abs(newRating - previousRating) >= 0.5) {
    eventBus.emit('supplier.rating.changed', {
      supplier_id: supplierId,
      previous_rating: previousRating,
      new_rating: newRating,
      performance_data: performance
    });
  }
  
  return performance;
};

const calculateOverallRating = (performance) => {
  // Weighted scoring system
  const weights = {
    on_time_delivery: 0.3,
    quality: 0.3,
    accuracy: 0.2,
    response_time: 0.2
  };
  
  // Normalize response time (lower is better, max 48 hours)
  const responseTimeScore = Math.max(0, (48 - performance.response_time_hours) / 48) * 5;
  
  const overallRating = (
    (performance.on_time_delivery_rate / 100 * 5 * weights.on_time_delivery) +
    (performance.quality_rating * weights.quality) +
    (performance.order_accuracy_rate / 100 * 5 * weights.accuracy) +
    (responseTimeScore * weights.response_time)
  );
  
  return Math.round(overallRating * 10) / 10; // Round to 1 decimal place
};
```

### Edge Case Handling:

#### 1. **Supplier Duplicate Detection**:
```javascript
const detectPotentialDuplicates = async (supplierData) => {
  // Fuzzy matching for business names
  const similarNames = await Supplier.findAll({
    where: {
      business_name: {
        [Op.iLike]: `%${supplierData.business_name.substring(0, 10)}%`
      }
    }
  });
  
  // Check for similar addresses
  const similarAddresses = await SupplierAddress.findAll({
    where: {
      [Op.and]: [
        { street: { [Op.iLike]: `%${supplierData.address.street}%` } },
        { city: supplierData.address.city },
        { state: supplierData.address.state }
      ]
    },
    include: [{ model: Supplier }]
  });
  
  // Check phone number variations
  const cleanPhone = supplierData.phone.replace(/\D/g, '');
  const similarPhones = await Supplier.findAll({
    where: {
      phone: {
        [Op.or]: [
          supplierData.phone,
          cleanPhone,
          `+1${cleanPhone}`,
          `1${cleanPhone}`
        ]
      }
    }
  });
  
  const potentialDuplicates = [
    ...similarNames,
    ...similarAddresses.map(addr => addr.Supplier),
    ...similarPhones
  ].filter((supplier, index, self) => 
    self.findIndex(s => s.id === supplier.id) === index
  );
  
  if (potentialDuplicates.length > 0) {
    return {
      has_duplicates: true,
      potential_duplicates: potentialDuplicates.map(supplier => ({
        id: supplier.id,
        business_name: supplier.business_name,
        email: supplier.email,
        phone: supplier.phone,
        similarity_reasons: []
      })),
      suggested_actions: [
        'Review existing suppliers before creating new one',
        'Merge with existing supplier if same entity',
        'Add as additional contact for existing supplier'
      ]
    };
  }
  
  return { has_duplicates: false };
};
```

#### 2. **Contract Expiry Management**:
```javascript
const checkContractExpiry = async () => {
  const upcomingExpiries = await SupplierContract.findAll({
    where: {
      end_date: {
        [Op.between]: [
          new Date(),
          new Date(Date.now() + 90 * 24 * 60 * 60 * 1000) // Next 90 days
        ]
      },
      status: 'active'
    },
    include: [{ model: Supplier }]
  });
  
  for (const contract of upcomingExpiries) {
    const daysUntilExpiry = Math.ceil(
      (contract.end_date - new Date()) / (1000 * 60 * 60 * 24)
    );
    
    // Create alerts based on urgency
    let alertLevel = 'info';
    if (daysUntilExpiry <= 30) alertLevel = 'warning';
    if (daysUntilExpiry <= 7) alertLevel = 'critical';
    
    await Alert.create({
      type: 'contract_expiry',
      level: alertLevel,
      title: `Contract Expiring: ${contract.Supplier.business_name}`,
      message: `Contract expires in ${daysUntilExpiry} days`,
      entity_type: 'supplier_contract',
      entity_id: contract.id,
      action_required: true,
      suggested_actions: [
        'Review contract terms',
        'Initiate renewal process',
        'Negotiate new terms',
        'Find alternative supplier'
      ]
    });
    
    // Auto-renewal check
    if (contract.auto_renewal && daysUntilExpiry <= 30) {
      await initiateContractRenewal(contract.id);
    }
  }
};

const initiateContractRenewal = async (contractId) => {
  const contract = await SupplierContract.findByPk(contractId, {
    include: [{ model: Supplier }]
  });
  
  // Create renewal workflow
  const renewalWorkflow = await WorkflowInstance.create({
    workflow_type: 'contract_renewal',
    entity_type: 'supplier_contract',
    entity_id: contractId,
    status: 'initiated',
    data: {
      original_contract: contract,
      renewal_terms: {
        duration_months: contract.duration_months,
        auto_renewal: contract.auto_renewal,
        price_adjustment: 'review_required'
      }
    }
  });
  
  // Notify procurement team
  await Notification.create({
    type: 'contract_renewal_initiated',
    recipient_role: 'procurement_manager',
    title: `Contract Renewal: ${contract.Supplier.business_name}`,
    message: `Auto-renewal initiated for contract expiring on ${contract.end_date}`,
    action_url: `/contracts/${contractId}/renewal`,
    workflow_id: renewalWorkflow.id
  });
};
```

---

## Supplier Order Flow Module

### Problem Solved:
Automates purchase order creation, tracks order status, manages approvals, and ensures timely delivery with proper documentation.

### UX Flow:

#### Step 1: Purchase Requisition
**User Journey:**
1. User identifies need for products (low stock alert or manual request)
2. User creates purchase requisition with required items
3. System suggests preferred suppliers based on product categories
4. User selects supplier and adds items with quantities
5. System calculates total cost and shows approval requirements
6. User submits requisition for approval

#### Step 2: Purchase Order Creation & Approval
**User Journey:**
1. Approved requisition converts to purchase order
2. System generates PO number and terms
3. PO sent to supplier via email/portal
4. Supplier acknowledges receipt and confirms delivery date
5. System tracks PO status and sends updates

#### Step 3: Order Receiving & Invoice Processing
**User Journey:**
1. Goods received at warehouse
2. User scans items and verifies against PO
3. System updates inventory and PO status
4. Supplier invoice matched against PO and receipt
5. Invoice approved for payment processing

### Frontend Behavior:

#### Purchase Order Creation:
```
┌─────────────────────────────────────────────────────────────┐
│ Create Purchase Order                           [✕ Close]   │
├─────────────────────────────────────────────────────────────┤
│ PO Number: PO-2024-001234 (Auto-generated)                 │
│ Supplier: [TechSupply Corp ▼] 📞 +1-555-0123               │
│ Expected Delivery: [2024-02-15] Payment Terms: Net 30      │
│                                                             │
│ Order Items:                                                │
│ ┌─────────────────────────────────────────────────────────┐ │
│ │ Product/SKU          Qty    Unit Price   Line Total     │ │
│ │ iPhone 14 Pro        [50]   [$899.00]   $44,950.00     │ │
│ │ SKU: IP14P-128-BLK                                      │ │
│ │ [Remove] [Edit]                                         │ │
│ ├─────────────────────────────────────────────────────────┤ │
│ │ Samsung Galaxy S23   [25]   [$799.00]   $19,975.00     │ │
│ │ SKU: SGS23-256-BLK                                      │ │
│ │ [Remove] [Edit]                                         │ │
│ └─────────────────────────────────────────────────────────┘ │
│                                                             │
│ [+ Add Item] [📋 Add from Template] [📊 Suggest Reorder]   │
│                                                             │
│ Order Summary:                                              │
│ ┌─────────────────────────────────────────────────────────┐ │
│ │ Subtotal:           $64,925.00                          │ │
│ │ Shipping:           $150.00                             │ │
│ │ Tax:                $5,194.00                           │ │
│ │ ─────────────────────────────                           │ │
│ │ Total:              $70,269.00                          │ │
│ └─────────────────────────────────────────────────────────┘ │
│                                                             │
│ Special Instructions:                                       │
│ [_________________________________________________]         │
│                                                             │
│ Approval Required: ✅ Manager ($70K > $50K limit)          │
│                                                             │
│ [Save as Draft] [Submit for Approval] [Send to Supplier]   │
└─────────────────────────────────────────────────────────────┘
```

#### Order Tracking Dashboard:
```
┌─────────────────────────────────────────────────────────────┐
│ Purchase Orders                    [🔍 Search] [+ New PO]   │
├─────────────────────────────────────────────────────────────┤
│ Status: [All ▼] Supplier: [All ▼] Date: [Last 30 days ▼]   │
├─────────────────────────────────────────────────────────────┤
│ PO Number        Supplier         Amount      Status        │
│ ┌─────────────────────────────────────────────────────────┐ │
│ │ 🟢 PO-2024-001234  TechSupply    $70,269   ✅ Delivered  │ │
│ │    Created: 2024-01-15  Due: 2024-02-15                │ │
│ │    Items: 2  Progress: ████████████████████████████████ │ │
│ │    [View Details] [Track Shipment] [Receive Items]     │ │
│ ├─────────────────────────────────────────────────────────┤ │
│ │ 🟡 PO-2024-001235  Global Parts  $25,450   🚚 Shipped   │ │
│ │    Created: 2024-01-20  Due: 2024-02-20                │ │
│ │    Items: 5  Progress: ████████████████████████▒▒▒▒▒▒▒▒ │ │
│ │    [View Details] [Track Shipment] [Contact Supplier]  │ │
│ ├─────────────────────────────────────────────────────────┤ │
│ │ 🔴 PO-2024-001236  QuickSupply   $15,200   ⚠️ Overdue   │ │
│ │    Created: 2024-01-10  Due: 2024-02-10 (5 days late) │ │
│ │    Items: 3  Progress: ████████████████▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒ │ │
│ │    [Escalate] [Contact Supplier] [Cancel Order]        │ │
│ └─────────────────────────────────────────────────────────┘ │
│                                                             │
│ Quick Stats: 📊 15 Active | ⏰ 3 Overdue | 💰 $2.1M Total │
└─────────────────────────────────────────────────────────────┘
```

### Logic & Backend Flow:

#### Purchase Order Creation API:
```
POST /api/purchase-orders
{
  "supplier_id": 123,
  "expected_delivery_date": "2024-02-15",
  "payment_terms": "net_30",
  "shipping_address_id": 1,
  "items": [
    {
      "product_id": 101,
      "sku": "IP14P-128-BLK",
      "quantity": 50,
      "unit_price": 899.00,
      "expected_delivery_date": "2024-02-15"
    },
    {
      "product_id": 102,
      "sku": "SGS23-256-BLK",
      "quantity": 25,
      "unit_price": 799.00,
      "expected_delivery_date": "2024-02-15"
    }
  ],
  "shipping_cost": 150.00,
  "tax_amount": 5194.00,
  "special_instructions": "Handle with care. Signature required on delivery.",
  "created_by": 456
}
```

#### Backend Processing:

1. **Purchase Order Creation & Validation**:
```javascript
const createPurchaseOrder = async (orderData, userId) => {
  const transaction = await db.beginTransaction();
  
  try {
    // Validate supplier
    const supplier = await Supplier.findByPk(orderData.supplier_id);
    if (!supplier || supplier.status !== 'active') {
      throw new Error('INVALID_SUPPLIER');
    }
    
    // Validate user permissions
    const user = await User.findByPk(userId);
    if (!user.hasPermission('create_purchase_order')) {
      throw new Error('INSUFFICIENT_PERMISSIONS');
    }
    
    // Calculate totals
    let subtotal = 0;
    const validatedItems = [];
    
    for (const item of orderData.items) {
      const product = await Product.findByPk(item.product_id);
      if (!product) {
        throw new Error(`PRODUCT_NOT_FOUND: ${item.sku}`);
      }
      
      // Get latest supplier price
      const supplierPrice = await SupplierPrice.findOne({
        where: {
          supplier_id: orderData.supplier_id,
          product_id: item.product_id,
          effective_date: { [Op.lte]: new Date() }
        },
        order: [['effective_date', 'DESC']]
      });
      
      const unitPrice = supplierPrice ? supplierPrice.price : item.unit_price;
      const lineTotal = unitPrice * item.quantity;
      subtotal += lineTotal;
      
      validatedItems.push({
        ...item,
        unit_price: unitPrice,
        line_total: lineTotal
      });
    }
    
    const totalAmount = subtotal + orderData.shipping_cost + orderData.tax_amount;
    
    // Check approval requirements
    const approvalRequired = await checkApprovalRequirements(totalAmount, userId);
    
    // Generate PO number
    const poNumber = await generatePONumber();
    
    // Create purchase order
    const purchaseOrder = await PurchaseOrder.create({
      po_number: poNumber,
      supplier_id: orderData.supplier_id,
      created_by: userId,
      status: approvalRequired ? 'pending_approval' : 'approved',
      subtotal: subtotal,
      shipping_cost: orderData.shipping_cost,
      tax_amount: orderData.tax_amount,
      total_amount: totalAmount,
      expected_delivery_date: orderData.expected_delivery_date,
      payment_terms: orderData.payment_terms,
      special_instructions: orderData.special_instructions,
      shipping_address_id: orderData.shipping_address_id
    }, { transaction });
    
    // Create PO items
    const poItems = validatedItems.map(item => ({
      purchase_order_id: purchaseOrder.id,
      product_id: item.product_id,
      quantity: item.quantity,
      unit_price: item.unit_price,
      line_total: item.line_total,
      expected_delivery_date: item.expected_delivery_date
    }));
    
    await PurchaseOrderItem.bulkCreate(poItems, { transaction });
    
    // Create approval workflow if required
    if (approvalRequired) {
      await createApprovalWorkflow(purchaseOrder.id, totalAmount, userId, transaction);
    }
    
    await transaction.commit();
    
    // Send notifications
    if (approvalRequired) {
      eventBus.emit('purchase_order.approval_required', { purchaseOrder, user });
    } else {
      eventBus.emit('purchase_order.created', { purchaseOrder, supplier });
    }
    
    return {
      success: true,
      purchase_order: purchaseOrder,
      approval_required: approvalRequired
    };
    
  } catch (error) {
    await transaction.rollback();
    throw error;
  }
};