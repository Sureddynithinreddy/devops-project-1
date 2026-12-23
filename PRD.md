# Product Requirements Document (PRD)
## CloudDesk - Service Management Platform

**Document Version:** 1.0  
**Date:** November 20, 2026  
**Status:** Active  
**Owner:** Development Team

---

## 1. Executive Summary

CloudDesk is a modern, full-stack ticket management system designed to streamline customer support operations. It enables organizations to efficiently track, manage, and resolve customer issues through an intuitive web-based interface.

### Key Objectives
- Enable customers to submit and track support tickets
- Provide admins with comprehensive ticket management capabilities
- Deliver real-time status updates to customers
- Ensure secure, role-based access control
- Provide analytics and reporting on ticket metrics

---

## 2. Product Overview

### 2.1 Vision
To create a user-friendly, scalable ticket management platform that improves customer support efficiency while maintaining data security and system reliability.

### 2.2 Core Purpose
CloudDesk bridges the gap between customers and support teams by providing:
- A transparent ticketing system
- Real-time status tracking
- Organized ticket categorization
- Performance analytics

### 2.3 Target Users

**Primary Users:**
- **Support Customers** - Users who create and track support tickets
- **Support Admins** - Team members who manage and resolve tickets
- **System Administrators** - Technical staff managing the platform

**User Groups:**
- Unlimited customer accounts
- 1-5 admin accounts (configurable)
- Enterprise-level multi-tenant support (future)

---

## 3. Market & Business Context

### 3.1 Market Problem
Organizations struggle with:
- Disorganized support ticket management
- Lack of visibility into issue resolution progress
- Poor customer communication
- Inefficient resource allocation
- Limited analytics on support metrics

### 3.2 Competitive Advantages
- **Simple & Intuitive UI** - Easy to learn, quick adoption
- **Real-time Updates** - Customers see status changes instantly
- **Fast Deployment** - Docker-ready for quick deployment
- **Cost-Effective** - Open-source with no licensing fees
- **Customizable** - Easy to extend and modify

### 3.3 Business Model
- **SaaS Potential** - Can be hosted for multiple customers
- **Self-Hosted** - Organizations can deploy on-premise
- **Freemium** - Free for small teams, premium for enterprise

---

## 4. Features & Functionality

### 4.1 Customer Portal

#### 4.1.1 Authentication
- **Registration** - New customers create account with email/password
- **Login** - Secure JWT-based authentication
- **Session Management** - Automatic logout after inactivity
- **Password Security** - Bcryptjs hashing, minimum 6 characters

#### 4.1.2 Ticket Management
- **Create Ticket**
  - Title (required, max 200 characters)
  - Description (required, max 5000 characters)
  - Category selection (Technical, Billing, General, Feature Request)
  - Attachments (future feature)

- **View Tickets**
  - List all own tickets
  - Sort by: Date, Status, Category
  - Filter by: Status, Category
  - Search by: Title, Description
  - Pagination (10 tickets per page)

- **Track Status**
  - Real-time status updates (auto-refresh every 5 seconds)
  - Status progression: Open → In Progress → Resolved → Closed
  - Status color indicators
  - Creation date and last updated timestamp

- **Ticket Details**
  - Full ticket information
  - Current status and history
  - Support agent assignments (future)
  - Comments and notes (future)

#### 4.1.3 Dashboard
- **Statistics**
  - Total tickets
  - Open tickets count
  - In-progress tickets count
  - Resolved tickets count

- **Quick Actions**
  - Create new ticket button
  - View ticket details
  - Delete ticket (own only)

#### 4.1.4 Profile Management
- View profile information
- Update profile settings (future)
- Change password (future)
- View account preferences (future)

### 4.2 Admin Dashboard

#### 4.2.1 Ticket Management
- **View All Tickets**
  - From all customers
  - Sort and filter capabilities
  - Bulk operations (future)

- **Update Ticket Status**
  - Single-click status updates
  - Status options: Open, In Progress, Resolved, Closed
  - Status change logging
  - Automatic customer notification (future)

- **Assign Tickets** (future)
  - Assign to team members
  - Reassignment capabilities
  - Load balancing

- **Priority Management** (future)
  - Set ticket priority
  - SLA tracking
  - Escalation rules

#### 4.2.2 Analytics & Reporting
- **Dashboard Statistics**
  - Total tickets in system
  - Open tickets count
  - Resolved tickets count
  - Active users count

- **Visualizations**
  - Ticket trend chart (line graph)
  - Status distribution (pie chart)
  - Resolution time analysis (future)
  - Customer satisfaction metrics (future)

- **Export Reports** (future)
  - PDF export
  - CSV export
  - Scheduled reports

#### 4.2.3 User Management
- **View All Users**
  - User list with details
  - Role information
  - Activity status

- **Manage Users** (future)
  - Create/delete accounts
  - Assign roles
  - Reset passwords
  - Deactivate accounts

#### 4.2.4 System Settings** (future)
- Configure ticket categories
- Set SLAs
- Customize email templates
- Manage integrations

### 4.3 Core Features

#### 4.3.1 Authentication & Authorization
- **JWT-based Authentication**
  - Token generation on login
  - 7-day token expiration
  - Refresh token mechanism (future)

- **Role-Based Access Control**
  - Customer role (limited access)
  - Admin role (full access)
  - Superuser role (future)

- **Data Isolation**
  - Customers see only their tickets
  - Admins see all tickets
  - No cross-customer data leakage

#### 4.3.2 Data Security
- **Password Security**
  - Bcryptjs hashing with 10 salt rounds
  - Never stored in plain text
  - Secure comparison

- **API Security**
  - CORS protection
  - Input validation
  - SQL injection prevention (via Mongoose)
  - Rate limiting (future)

- **Environment Variables**
  - Sensitive data not in code
  - .env file excluded from git
  - Different configs per environment

#### 4.3.3 Real-Time Updates
- **Auto-Refresh**
  - Customer dashboards auto-refresh every 5 seconds
  - Fetches latest ticket data
  - Displays updated status immediately

- **WebSocket** (future)
  - Real-time notifications
  - Live chat support
  - Push notifications

#### 4.3.4 Activity Logging
- **System Logs**
  - User login/logout events
  - Ticket creation/updates
  - Status changes
  - Admin actions

- **Audit Trail**
  - Complete history of changes
  - Timestamp and user info
  - Exportable logs (future)

---

## 5. Technical Architecture

### 5.1 System Architecture

```
┌─────────────────────────────────────────────────────┐
│              User Browsers                          │
│         (Customer & Admin Portals)                  │
└──────────────────────────────────────────────────────┘
              ↓ HTTPS/REST API
┌──────────────────────────────────────────────────────┐
│          Frontend (React + Vite)                     │
│        http://localhost:5173                        │
│  - Landing Page                                     │
│  - Login/Register Forms                             │
│  - Customer Dashboard                              │
│  - Admin Dashboard                                 │
└──────────────────────────────────────────────────────┘
              ↓ REST API (JSON)
┌──────────────────────────────────────────────────────┐
│      Backend (Express + Node.js)                     │
│        http://localhost:5000                        │
│  - Authentication Routes (/auth)                   │
│  - Ticket Management (/tickets)                    │
│  - Admin Operations (/admin)                       │
│  - Middleware (Auth, Validation)                   │
└──────────────────────────────────────────────────────┘
              ↓ MongoDB Driver
┌──────────────────────────────────────────────────────┐
│   Database (MongoDB Atlas - Cloud)                   │
│   cluster0.byea8fn.mongodb.net                     │
│  - Users Collection                                |
│  - Tickets Collection                             |
│  - Comments Collection                            |
│  - Activity Logs Collection                       |
└──────────────────────────────────────────────────────┘
```

### 5.2 Technology Stack

| Layer | Technology | Justification |
|-------|-----------|-----------------|
| **Frontend** | React 18 | Popular, component-based, large ecosystem |
| **Build Tool** | Vite | Fast, modern, optimized for React |
| **Styling** | Tailwind CSS | Utility-first, responsive, maintainable |
| **Routing** | React Router v6 | Standard routing solution |
| **HTTP Client** | Axios | Promise-based, intercept requests |
| **Charts** | Recharts | React-compatible, responsive, flexible |
| **Icons** | Lucide React | Modern, lightweight, accessible |
| **Backend** | Node.js 14+ | JavaScript runtime, fast I/O |
| **Framework** | Express.js | Minimal, flexible, widely adopted |
| **Database** | MongoDB | Document-based, flexible schema |
| **ODM** | Mongoose | Schema validation, middleware support |
| **Authentication** | JWT | Stateless, scalable, secure |
| **Hashing** | Bcryptjs | Industry standard, secure |
| **Validation** | Express Validator | Built for Express, flexible |
| **Containerization** | Docker | Consistency, portability, scalability |
| **Orchestration** | Docker Compose | Local development, simplified deployment |
| **Package Manager** | npm | Standard for Node.js ecosystem |

### 5.3 Database Schema

#### Users Collection
```javascript
{
  _id: ObjectId,
  name: String,
  email: String (unique),
  password: String (hashed),
  role: String (customer|admin),
  is_active: Boolean,
  created_at: Date,
  updated_at: Date
}
```

#### Tickets Collection
```javascript
{
  _id: ObjectId,
  user_id: ObjectId (reference to Users),
  title: String,
  description: String,
  category: String (technical|billing|general|feature-request),
  status: String (open|in-progress|resolved|closed),
  priority: String (low|medium|high), // future
  assigned_to: ObjectId, // future
  created_at: Date,
  updated_at: Date
}
```

#### TicketComments Collection (future)
```javascript
{
  _id: ObjectId,
  ticket_id: ObjectId (reference to Tickets),
  user_id: ObjectId (reference to Users),
  comment: String,
  attachments: [String], // file URLs
  is_internal: Boolean, // internal notes
  created_at: Date,
  updated_at: Date
}
```

#### ActivityLogs Collection
```javascript
{
  _id: ObjectId,
  user_id: ObjectId,
  action: String,
  entity_type: String (ticket|user|system),
  entity_id: ObjectId,
  details: Object,
  ip_address: String,
  user_agent: String,
  created_at: Date
}
```

### 5.4 API Endpoints

#### Authentication Endpoints
```
POST   /auth/register
POST   /auth/login
POST   /auth/logout
POST   /auth/refresh-token (future)
```

#### Ticket Endpoints
```
GET    /tickets                    # Get all tickets (admin only)
GET    /tickets/my-tickets         # Get user's tickets
POST   /tickets                    # Create new ticket
GET    /tickets/:id                # Get ticket details
PUT    /tickets/:id                # Update ticket
PUT    /tickets/:id/status         # Update status (admin only)
DELETE /tickets/:id                # Delete ticket
GET    /tickets/search             # Search tickets (future)
```

#### Admin Endpoints
```
GET    /admin/stats                # System statistics
GET    /admin/users                # Get all users
GET    /admin/tickets              # Get all tickets
PUT    /admin/users/:id/role       # Change user role (future)
GET    /admin/reports              # Generate reports (future)
```

#### System Endpoints
```
GET    /health                     # Health check
GET    /                           # API info
```

---

## 6. User Stories & Requirements

### 6.1 Customer User Stories

#### US-001: User Registration
**As a** customer  
**I want to** create an account with email and password  
**So that** I can submit and track support tickets

**Acceptance Criteria:**
- Form validates email format
- Password minimum 6 characters
- Duplicate email prevention
- Success message on registration
- Auto-redirect to login

#### US-002: User Login
**As a** customer  
**I want to** login with email and password  
**So that** I can access my dashboard

**Acceptance Criteria:**
- Invalid credentials show error
- Successful login sets JWT token
- Redirect to dashboard
- Remember login for 7 days
- Session timeout after inactivity

#### US-003: Create Ticket
**As a** customer  
**I want to** create a support ticket  
**So that** I can report an issue

**Acceptance Criteria:**
- Form with title, description, category
- Validation for required fields
- Success confirmation
- Ticket appears in list
- Default status: OPEN

#### US-004: View My Tickets
**As a** customer  
**I want to** see all my tickets  
**So that** I can track their status

**Acceptance Criteria:**
- Display all customer's tickets
- Show: ID, Title, Category, Status, Created Date
- Color-coded status badges
- Real-time updates every 5 seconds
- Pagination support

#### US-005: Track Ticket Status
**As a** customer  
**I want to** see ticket status changes in real-time  
**So that** I know when my issue is being worked on

**Acceptance Criteria:**
- Dashboard auto-refreshes every 5 seconds
- Status updates appear immediately
- Color changes with status
- Shows last updated time
- No manual refresh needed

### 6.2 Admin User Stories

#### US-006: Admin Login
**As an** admin  
**I want to** login to the admin dashboard  
**So that** I can manage tickets and customers

**Acceptance Criteria:**
- Login with admin credentials
- Redirect to admin dashboard
- Access to all admin features
- Cannot access as regular customer

#### US-007: View All Tickets
**As an** admin  
**I want to** see all tickets from all customers  
**So that** I can prioritize and manage workload

**Acceptance Criteria:**
- Display all tickets in system
- Show: ID, Title, Customer, Category, Status
- Support for sorting
- Support for filtering
- Pagination

#### US-008: Update Ticket Status
**As an** admin  
**I want to** update ticket status  
**So that** customers see progress on their issues

**Acceptance Criteria:**
- Click Edit button on ticket
- Dropdown with 4 status options
- Save button updates status
- Status change saved to database
- Customer dashboard updates within 5 seconds

#### US-009: View Analytics
**As an** admin  
**I want to** view ticket metrics and trends  
**So that** I can monitor team performance

**Acceptance Criteria:**
- Display total tickets count
- Show open/resolved/closed counts
- Display active users count
- Show ticket trend chart
- Display status distribution pie chart

#### US-010: Manage Users
**As an** admin  
**I want to** see all registered users  
**So that** I can manage accounts

**Acceptance Criteria:**
- Display user list (future implementation)
- Show user details
- Support user management actions
- Display user roles and status

---

## 7. Non-Functional Requirements

### 7.1 Performance
- **Page Load Time** < 2 seconds
- **API Response Time** < 500ms (95th percentile)
- **Database Query** < 200ms (99th percentile)
- **Concurrent Users** Support 100+ simultaneous users
- **Auto-refresh Interval** 5 seconds (configurable)

### 7.2 Scalability
- **Horizontal Scaling** Support multiple backend instances
- **Load Balancing** Support via Docker Compose or Kubernetes
- **Database Scaling** MongoDB Atlas auto-scaling
- **Static Assets** CDN ready (future)

### 7.3 Reliability
- **Uptime** 99.5% availability (3.6 hours downtime/month)
- **Data Backup** Daily automated backups
- **Recovery** < 1 hour RTO (Recovery Time Objective)
- **Data Loss** Zero RPO (Recovery Point Objective)

### 7.4 Security
- **Authentication** JWT with 7-day expiration
- **Encryption** HTTPS/TLS for all traffic
- **Password** Bcryptjs with 10 salt rounds
- **Data Validation** Input sanitization on all endpoints
- **CORS** Restricted to frontend domain
- **SQL Injection** Prevention via Mongoose
- **XSS Protection** React escaping

### 7.5 Availability
- **Browser Support** Chrome, Firefox, Safari, Edge (latest 2 versions)
- **Mobile** Responsive design for tablets and phones
- **Offline** Graceful degradation when offline (future)
- **Accessibility** WCAG 2.1 Level AA compliance (future)

### 7.6 Maintainability
- **Code Quality** ESLint configuration, Prettier formatting
- **Documentation** API docs, code comments, README
- **Testing** Unit tests, integration tests (future)
- **Deployment** Docker containerization, CI/CD ready
- **Monitoring** Activity logs, error tracking (future)

---

## 8. Deployment Architecture

### 8.1 Development Environment
- **Frontend:** Vite dev server on http://localhost:5173
- **Backend:** Node.js dev server on http://localhost:5000
- **Database:** MongoDB Atlas (cloud)
- **Tools:** Git, VSCode, Docker Desktop

### 8.2 Production Environment

#### Option 1: Docker Compose (Recommended)
```yaml
Services:
  - Frontend (Nginx serving React build)
  - Backend (Node.js Express server)
  - Database (MongoDB Atlas connection)
  
Networking:
  - Internal bridge network
  - Shared volume for config
  
Volumes:
  - Application data persistence (future)
```

#### Option 2: Kubernetes (Future)
```yaml
Deployments:
  - Frontend (Nginx pod replicas)
  - Backend (Node.js pod replicas)
  
Services:
  - Load balancer
  - Service discovery
  
Volumes:
  - Persistent volume claims
  - ConfigMaps for configuration
```

#### Option 3: Cloud Platform (Future)
- **AWS** - ECS, RDS, ALB
- **Google Cloud** - App Engine, Cloud SQL
- **Azure** - App Service, CosmosDB
- **Heroku** - Platform as a Service

### 8.3 CI/CD Pipeline (Future)
```
GitHub Push
   ↓
Run Tests
   ↓
Build Docker Images
   ↓
Push to Registry
   ↓
Deploy to Staging
   ↓
Run Integration Tests
   ↓
Deploy to Production
   ↓
Health Check
```

---

## 9. Data Flow

### 9.1 Customer Registration Flow
```
1. User fills registration form
2. Frontend validates input
3. POST /auth/register with user data
4. Backend validates and hashes password
5. Create user in database
6. Return success message
7. Redirect to login page
```

### 9.2 Ticket Creation Flow
```
1. Customer fills ticket form
2. Frontend validates inputs
3. POST /tickets with ticket data
4. Backend validates and creates ticket
5. Save to database with status=OPEN
6. Return success with ticket ID
7. Add to customer's ticket list
8. Display in dashboard
```

### 9.3 Ticket Status Update Flow
```
1. Admin clicks Edit on ticket
2. Frontend shows status dropdown
3. Admin selects new status
4. Admin clicks Save
5. Frontend sends PUT /tickets/:id/status
6. Backend updates database
7. Database change saved
8. Return success
9. Customer dashboard detects change (auto-refresh)
10. Customer sees updated status within 5 seconds
```

### 9.4 Real-Time Update Flow
```
Customer Dashboard (every 5 seconds):
1. Send GET /tickets/my-tickets
2. Backend queries database
3. Return latest ticket data
4. Frontend compares with current data
5. Update if status changed
6. Refresh statistics
7. Update badge colors
```

---

## 10. Success Metrics

### 10.1 Technical Metrics
- **Page Load** < 2 seconds (95th percentile)
- **API Latency** < 500ms (95th percentile)
- **Uptime** > 99.5%
- **Error Rate** < 0.1%
- **Test Coverage** > 80% (future)

### 10.2 Business Metrics
- **User Adoption** 100 users in first month
- **Ticket Resolution** Average 24-hour resolution time
- **Customer Satisfaction** > 4.5/5 stars
- **System Usage** > 80% of target users active
- **Support Cost** 30% reduction (estimated)

### 10.3 User Experience Metrics
- **Task Completion** > 95% success rate
- **Time to Create Ticket** < 2 minutes
- **Status Update Recognition** < 10 seconds
- **User Satisfaction** > 4.0/5 average rating

---

## 11. Risk Analysis

### 11.1 Technical Risks

| Risk | Probability | Impact | Mitigation |
|------|-------------|--------|-----------|
| Database connection failure | Medium | High | Implement connection pooling, retry logic |
| API performance degradation | Medium | Medium | Add caching, optimize queries, monitoring |
| Security breach | Low | Critical | Regular security audits, penetration testing |
| Data loss | Low | Critical | Daily backups, disaster recovery plan |

### 11.2 Business Risks

| Risk | Probability | Impact | Mitigation |
|------|-------------|--------|-----------|
| Low user adoption | Medium | High | User training, documentation, support |
| Feature scope creep | High | Medium | Strict change control, versioning |
| Resource constraints | Medium | Medium | Phased rollout, MVP approach |
| Market competition | Medium | Medium | Continuous improvement, differentiation |

---

## 12. Future Enhancements (Roadmap)

### Phase 2 (Q1 2027)
- Ticket comments and collaboration
- File attachments
- Email notifications
- Advanced search and filtering
- Ticket priority levels
- SLA tracking

### Phase 3 (Q2 2027)
- Customer satisfaction ratings
- Knowledge base integration
- Automated ticket routing
- Ticket templates
- Multi-language support
- Mobile app

### Phase 4 (Q3 2027)
- Live chat integration
- AI-powered ticket categorization
- Predictive analytics
- API for third-party integrations
- Webhook support
- Enterprise features (SSO, LDAP)

---

## 13. Assumptions & Constraints

### 13.1 Assumptions
- Users have internet connectivity
- Users have modern browsers (Chrome, Firefox, Safari)
- MongoDB Atlas remains operational
- Email service available (for future notifications)
- Users understand ticket management concepts

### 13.2 Constraints
- **Deployment** Requires Docker and Docker Compose
- **Database** Must use MongoDB (not SQL)
- **Authentication** JWT-based (no LDAP/SSO initially)
- **Scale** Designed for <10,000 tickets initially
- **Budget** Open-source, minimal infrastructure cost
- **Team** 1-3 developers for maintenance

---

## 14. Approval & Sign-off

| Role | Name | Date | Signature |
|------|------|------|-----------|
| Product Owner | To be assigned | | |
| Tech Lead | To be assigned | | |
| Project Manager | To be assigned | | |

---

## 15. Document History

| Version | Date | Author | Change |
|---------|------|--------|--------|
| 1.0 | Nov 20, 2026 | Development Team | Initial PRD |
| | | | |

---

## 16. Appendix

### A. Glossary
- **JWT** - JSON Web Token, used for authentication
- **API** - Application Programming Interface
- **CORS** - Cross-Origin Resource Sharing
- **SLA** - Service Level Agreement
- **RPO** - Recovery Point Objective
- **RTO** - Recovery Time Objective
- **MVP** - Minimum Viable Product
- **ODM** - Object Document Mapper

### B. References
- [Express.js Documentation](https://expressjs.com/)
- [MongoDB Documentation](https://docs.mongodb.com/)
- [React Documentation](https://react.dev/)
- [JWT Introduction](https://jwt.io/)
- [Docker Documentation](https://docs.docker.com/)

### C. Contact Information
- **GitHub Repository** - https://github.com/Sureddynithinreddy/devops-project-1
- **Issues & Feedback** - GitHub Issues
- **Documentation** - See README.md

---

**End of Document**
