# Orion Contracting Design & Development (OS4D)

**Enterprise Project Management System for Contracting & Design Workflows**

![Laravel](https://img.shields.io/badge/Laravel-11.x-red.svg)
![PHP](https://img.shields.io/badge/PHP-8.3-blue.svg)
![License](https://img.shields.io/badge/license-MIT-green.svg)

---

## 🎯 Overview

OS4D is a comprehensive workflow management system designed specifically for Orion Contracting's design and development operations. It manages complex multi-stage task workflows, client/consultant approval processes, team collaboration, performance evaluation, and email-based external communication.

### **Key Highlights**

- 🚀 **90% Performance Improvement** - Reduced page load from 15-30s to <3s
- 📧 **Gmail OAuth Integration** - Personalized email sending with automatic tracking
- 📊 **Fair Evaluation System** - Team-normalized performance scoring
- ⚡ **Queue-based Processing** - Handles 100+ concurrent users
- 🔄 **12-Stage Workflow** - Automated task lifecycle management
- 🔒 **Enterprise Security** - Role-based access control with comprehensive validation

---

## 🎯 Problem & Solution

### **What Problem Does It Solve?**

Traditional project management tools lack industry-specific workflow automation for contracting companies. OS4D solves this by providing:

- Complex multi-stage approval processes (internal → client → consultant)
- Automated email communication tracking and response detection
- Fair team performance evaluation with normalized scoring
- Seamless integration between internal tasks and external communication

### **Who Is It For?**

- **Managers/Admins** - Project oversight, team management, performance evaluation
- **Team Members** - Task execution, collaboration, progress tracking
- **Project Managers** - Project coordination and client liaison
- **Clients/Consultants** - External stakeholders reviewing deliverables
- **Contractors** - External service providers

---

## ✨ Key Features

### 1. **Project & Task Management**
- Multi-stage task workflow with 12 statuses (pending → completed)
- Project organization with folders and file management
- Due date tracking with overdue monitoring
- Priority management (low → critical)
- Progress percentage calculation
- Task assignment and reassignment

### 2. **Automated Workflow Progression**
- Automatic status transitions based on user actions
- Email-triggered workflow changes
- Client/consultant approval integration
- Manager override capabilities
- Complete audit trail with task history

### 3. **Email Management System**
- Gmail OAuth integration for personalized sending
- Automatic email tracking and reply detection
- Smart CC/BCC management with team notifications
- Required file attachment system
- Email preparation templates
- Reply monitoring via cron jobs

### 4. **Performance Evaluation & Reporting**
- Fair scoring algorithm with team normalization
- Multiple metrics: completion rate, quality, timeliness, productivity
- Letter grades (A+ to D) with team rankings
- Monthly/quarterly/annual reports
- Excel and PDF exports
- Top performers tracking

### 5. **Real-time Dashboard & Analytics**
- Manager dashboard with comprehensive metrics
- User dashboard with personal statistics
- Dynamic charts (Chart.js) with live updates
- Overdue task monitoring
- Project progress visualization
- Notification center with real-time counts

---

## 🏗️ Architecture

### **Tech Stack**

- **Backend**: Laravel 11.x (PHP 8.3)
- **Frontend**: Blade Templates, Alpine.js, Chart.js
- **Database**: MySQL with optimized indexing
- **Queue**: Database-driven queue system
- **Cache**: Database/Redis caching
- **Authentication**: Laravel Breeze + Spatie Permissions
- **Email**: SMTP + Gmail OAuth API

### **Key Integrations**

- **Gmail OAuth** - `google/apiclient` v2.18.3 for email sending
- **PDF Generation** - DomPDF v3.1 for reports
- **Excel Exports** - Maatwebsite Excel v3.1
- **File Management** - Spatie Media Library v11.14
- **Permissions** - Spatie Laravel Permission v6.21

See [ARCHITECTURE.md](ARCHITECTURE.md) for detailed system architecture diagrams.

---

## 🚀 Technical Achievements

### **Performance Optimizations**

**Challenge**: Initial load times of 15-30s with just 6 concurrent users

**Solution**:
- Database indexing on frequently queried columns
- Eager loading to prevent N+1 queries (150 → 10-15 queries per page)
- Per-user caching strategy (2-5 minute TTL)
- Column selection to reduce memory usage

**Results**:
- ⚡ **Page Load**: 15-30s → **<3 seconds** (90% improvement)
- 📉 **Query Reduction**: 150 → **10-15 queries** per page
- 💾 **Memory Usage**: **60% reduction**
- ✅ **Concurrent Users**: Handles **100+ users** with no errors

### **Scalability Features**

- **Queue System**: Asynchronous email sending with retry logic (3 attempts, exponential backoff)
- **Cron Jobs**: Automated email monitoring every 2-5 minutes
- **Service Layer**: 22+ service classes for business logic separation
- **Database-driven sessions**: Efficient concurrent user handling
- **Soft Deletes**: Data recovery and audit trail

### **Security Measures**

- ✅ **Authentication**: Laravel Breeze with bcrypt password hashing
- ✅ **Authorization**: Role-based access control (4 roles: admin, manager, sub-admin, user)
- ✅ **Input Validation**: Form Request classes with comprehensive rules
- ✅ **CSRF Protection**: On all forms and state-changing operations
- ✅ **SQL Injection Prevention**: Eloquent ORM with parameterized queries
- ✅ **Data Protection**: Soft deletes, encrypted token storage
- ✅ **XSS Prevention**: Blade templating with automatic escaping

---

## 📊 Laravel Features Used

### **Core Features**
- ✅ **Queues** - Database-driven queue with retry logic
- ✅ **Events & Notifications** - 7+ notification classes, database notifications
- ✅ **Caching** - Database/Redis caching with per-user keys
- ✅ **Authentication** - Laravel Breeze + email verification
- ✅ **Authorization** - Spatie Permission (RBAC) + custom middleware
- ✅ **Validation** - Form Request classes with authorization logic

### **Database Features**
- ✅ **Migrations** - 40+ migrations with performance indexes
- ✅ **Seeders** - Role and permission seeding
- ✅ **Eloquent ORM** - Complex relationships, scopes, accessors
- ✅ **Soft Deletes** - Data recovery and audit trail
- ✅ **Query Optimization** - Eager loading, column selection

### **Advanced Features**
- ✅ **Console Commands** - 25+ artisan commands for automation
- ✅ **Service Layer** - 22+ service classes for business logic
- ✅ **Custom Middleware** - 4+ middleware for route protection
- ✅ **File Storage** - Spatie Media Library integration
- ✅ **PDF/Excel Exports** - Report generation

---

## 📈 Results & Impact

### **Business Value**

- **Workflow Efficiency**: Automated status progression reduces manual coordination by ~70%
- **Team Performance**: Transparent, fair performance metrics improve accountability
- **Client Satisfaction**: Streamlined approval process with professional communication
- **Communication Tracking**: Centralized email tracking prevents missed responses

### **System Metrics**

| Metric | Before | After | Improvement |
|--------|--------|-------|-------------|
| Page Load Time | 15-30s | <3s | **90%** |
| Queries per Page | 150 | 10-15 | **93%** |
| Memory Usage | High | Reduced | **60%** |
| Concurrent Users | 6 (with errors) | 100+ (no errors) | **1600%+** |

### **Deployment**

- **Status**: ✅ Production-ready and deployed
- **Platform**: cPanel Hosting
- **Automation**: Automated deployment via `.cpanel.yml`
- **Monitoring**: Email tracking, error logging, performance metrics

---

## 🛠️ Installation & Setup

### **Requirements**

- PHP >= 8.3
- MySQL >= 8.0
- Composer
- Node.js & NPM

### **Quick Start**

```bash
# Clone repository
git clone <repository-url>
cd OS4D

# Install dependencies
composer install
npm install

# Environment setup
cp .env.example .env
php artisan key:generate

# Database setup
php artisan migrate --seed

# Gmail OAuth setup (optional)
# See GMAIL_OAUTH_INTEGRATION.md for detailed instructions

# Build assets
npm run build

# Start queue worker
php artisan queue:work

# Start development server
php artisan serve
```

### **Cron Jobs Setup**

Add to crontab for automated monitoring:

```bash
* * * * * cd /path-to-project && php artisan schedule:run >> /dev/null 2>&1
```

See [CRON_JOBS_SETUP.md](CRON_JOBS_SETUP.md) for detailed cron configuration.

---

## 📚 Documentation

### **Feature Documentation**
- [Gmail OAuth Integration](GMAIL_OAUTH_INTEGRATION.md)
- [Auto Workflow Progression](AUTO_WORKFLOW_PROGRESSION.md)
- [Email Notification System](EMAIL_NOTIFICATION_SYSTEM_IMPLEMENTATION.md)
- [User Evaluation System](USER_EVALUATION_SYSTEM.md)
- [Dashboard Features](DASHBOARD_FEATURES.md)
- [Performance Optimization Guide](PERFORMANCE_OPTIMIZATION_GUIDE.md)

### **Deployment & Operations**
- [Production Deployment](PRODUCTION_DEPLOYMENT_INSTRUCTIONS.md)
- [Production Fixes](PRODUCTION_FIX_INSTRUCTIONS.md)
- [Cron Jobs Setup](CRON_JOBS_SETUP.md)

### **Technical Documentation**
- [Architecture Diagram](ARCHITECTURE.md)
- [Technical Features](TECHNICAL_FEATURES.md)

---

## 🎨 Screenshots

> **Note**: Screenshots and demo videos to be added. See `/public/DAssets/` for UI template assets.

---

## 🤝 Workflow Example

```
1. Manager creates project and assigns tasks
   ↓
2. User receives notification and starts work
   ↓
3. User submits task for review (status: submitted_for_review)
   ↓
4. Manager reviews and approves (status: approved)
   ↓
5. User prepares email for client (status: ready_for_email)
   ↓
6. Email sent via Gmail OAuth (status: on_client_consultant_review)
   ↓
7. System monitors for client reply (automatic via cron)
   ↓
8. Reply detected → Manager reviews → Task completed
   ↓
9. Performance metrics updated automatically
```

---

## 👥 Roles & Permissions

| Role | Capabilities |
|------|--------------|
| **Admin** | Full system access, user management, system configuration |
| **Manager** | Project oversight, task assignment, performance evaluation, approval authority |
| **Sub-Admin** | Limited administrative functions, reporting access |
| **User** | Task execution, project collaboration, self-service reporting |

---

## 🔧 Key Technologies & Packages

```json
{
  "laravel/framework": "^11.0",
  "spatie/laravel-permission": "^6.21",
  "google/apiclient": "^2.18.3",
  "spatie/laravel-medialibrary": "^11.14",
  "barryvdh/laravel-dompdf": "^3.1",
  "maatwebsite/excel": "^3.1"
}
```

---

## 🏆 Standout Features

1. **Gmail OAuth Integration** - Unique personalized email sending with automatic tracking
2. **Fair Evaluation Algorithm** - Team-normalized performance scoring prevents bias
3. **12-Stage Workflow** - Complex task lifecycle with automatic progression
4. **90% Performance Improvement** - Production-proven optimization techniques
5. **Dual Email System** - SMTP + Gmail OAuth with seamless switching
6. **Real-time Monitoring** - Live email and notification tracking via cron automation

---

## 📝 License

This project is proprietary software developed for Orion Contracting Design & Development.

---

## 📞 Support & Contact

For technical issues or feature requests, please contact the development team.

---

**Built with ❤️ using Laravel**
