# User Hierarchy & Role Management System

## Table of Contents
1. [Overview](#overview)
2. [User Hierarchy Structure](#user-hierarchy-structure)
3. [Role Definitions](#role-definitions)
4. [Permission Matrix](#permission-matrix)
5. [Access Control Implementation](#access-control-implementation)
6. [User Management Workflows](#user-management-workflows)
7. [Security & Authentication](#security--authentication)
8. [Edge Cases & Error Handling](#edge-cases--error-handling)

## Overview

এই document multi-shop inventory management system এর user hierarchy এবং role-based access control (RBAC) system এর complete specification প্রদান করে। System টি hierarchical business structure support করে যেখানে Shop Owner → Manager → Employee এর clear chain of command রয়েছে।

### Key Features:
- **Hierarchical User Management**: Clear organizational structure
- **Role-Based Access Control**: Granular permissions based on user roles
- **Multi-Tenant Architecture**: Support for multiple business owners
- **Dynamic Permission Assignment**: Flexible permission management
- **Audit Trail**: Complete user activity tracking

## User Hierarchy Structure

### 1. System-Level Hierarchy

```
Platform (Multi-tenant System)
├── Company 1
│   ├── Shop Owner 1
│   │   ├── Shop A
│   │   │   ├── Manager 1 (Primary)
│   │   │   │   ├── Employee 1
│   │   │   │   ├── Employee 2
│   │   │   │   └── Employee 3
│   │   │   └── Manager 2 (Assistant)
│   │   │       ├── Employee 4
│   │   │       └── Employee 5
│   │   ├── Shop B
│   │   │   └── Manager 3
│   │   │       ├── Employee 6
│   │   │       └── Employee 7
│   │   └── Shop C (Warehouse)
│   │       └── Manager 4
│   └── Shop Owner 2
│       ├── Shop D
│       └── Shop E
└── Company 2
    └── Shop Owner 3
        └── Shop F
```

### 2. Database Relationship Structure

```sql
-- User hierarchy relationships
companies (1) ←→ (many) shop_owners
shop_owners (1) ←→ (many) shops
shops (1) ←→ (many) managers
managers (1) ←→ (many) employees

-- User account relationships
users (1) ←→ (1) shop_owners (user_type = 'shop_owner')
users (1) ←→ (1) managers (user_type = 'manager')
users (1) ←→ (1) employees (user_type = 'employee')
```

## Role Definitions

### 1. Shop Owner (Business Owner)

#### Primary Responsibilities:
- **Business Strategy**: Set overall business direction and goals
- **Shop Management**: Create, manage, and close shops
- **Manager Assignment**: Hire, assign, and manage shop managers
- **Financial Oversight**: Monitor financial performance across all shops
- **Policy Setting**: Establish business policies and procedures
- **Reporting**: Access consolidated reports across all owned shops

#### Key Characteristics:
- **Scope**: Multiple shops under ownership
- **Authority Level**: Highest within owned business
- **Decision Making**: Strategic and operational decisions
- **Financial Access**: Full financial data access
- **User Management**: Can manage managers and employees

### 2. Manager (Shop Manager)

#### Primary Responsibilities:
- **Shop Operations**: Day-to-day management of assigned shop
- **Staff Management**: Supervise and manage shop employees
- **Inventory Control**: Manage shop inventory and stock levels
- **Sales Management**: Oversee sales operations and customer service
- **Reporting**: Generate and review shop-specific reports
- **Policy Implementation**: Implement owner's policies at shop level

#### Manager Types:
- **Primary Manager**: Main shop manager with full shop authority
- **Assistant Manager**: Secondary manager with limited authority
- **Department Manager**: Specialized manager for specific departments

#### Key Characteristics:
- **Scope**: Single shop assignment
- **Authority Level**: High within assigned shop
- **Decision Making**: Operational decisions within shop
- **Financial Access**: Shop-specific financial data
- **User Management**: Can manage shop employees only

### 3. Employee (Shop Staff)

#### Primary Responsibilities:
- **Customer Service**: Handle customer interactions and support
- **Sales Processing**: Process sales transactions and payments
- **Inventory Tasks**: Basic inventory management tasks
- **Operational Support**: Support daily shop operations
- **Policy Compliance**: Follow established procedures and policies

#### Employee Types:
- **Sales Associate**: Customer-facing sales and service
- **Cashier**: Transaction processing and payment handling
- **Stock Clerk**: Inventory management and stock organization
- **Customer Service Representative**: Customer support and issue resolution

#### Key Characteristics:
- **Scope**: Single shop assignment with specific duties
- **Authority Level**: Limited to assigned tasks
- **Decision Making**: Operational decisions within defined limits
- **Financial Access**: Limited to transaction-level data
- **User Management**: No user management capabilities

## Permission Matrix

### 1. Shop Owner Permissions

| Module | Create | Read | Update | Delete | Special Permissions |
|--------|--------|------|--------|--------|-------------------|
| **Shops** | ✅ | ✅ | ✅ | ✅ | Transfer ownership |
| **Managers** | ✅ | ✅ | ✅ | ✅ | Assign to shops |
| **Employees** | ✅ | ✅ | ✅ | ✅ | Cross-shop management |
| **Products** | ✅ | ✅ | ✅ | ✅ | Global product catalog |
| **Inventory** | ✅ | ✅ | ✅ | ✅ | Cross-shop transfers |
| **Sales** | ✅ | ✅ | ✅ | ✅ | All shop transactions |
| **Suppliers** | ✅ | ✅ | ✅ | ✅ | Global supplier management |
| **Reports** | ✅ | ✅ | ✅ | ✅ | Consolidated reporting |
| **Settings** | ✅ | ✅ | ✅ | ✅ | Business-wide settings |

### 2. Manager Permissions

| Module | Create | Read | Update | Delete | Special Permissions |
|--------|--------|------|--------|--------|-------------------|
| **Shops** | ❌ | ✅ (Own) | ✅ (Own) | ❌ | Shop settings only |
| **Managers** | ❌ | ✅ (Own) | ✅ (Own) | ❌ | View other managers |
| **Employees** | ✅ | ✅ | ✅ | ✅ | Shop employees only |
| **Products** | ✅ | ✅ | ✅ | ❌ | Shop-specific products |
| **Inventory** | ✅ | ✅ | ✅ | ❌ | Shop inventory only |
| **Sales** | ✅ | ✅ | ✅ | ✅ | Shop transactions only |
| **Suppliers** | ❌ | ✅ | ❌ | ❌ | View supplier info |
| **Reports** | ✅ | ✅ | ❌ | ❌ | Shop reports only |
| **Settings** | ❌ | ✅ | ✅ | ❌ | Shop settings only |

### 3. Employee Permissions

| Module | Create | Read | Update | Delete | Special Permissions |
|--------|--------|------|--------|--------|-------------------|
| **Shops** | ❌ | ✅ (Own) | ❌ | ❌ | Basic shop info |
| **Managers** | ❌ | ✅ (Own) | ❌ | ❌ | View own manager |
| **Employees** | ❌ | ✅ (Own) | ✅ (Own) | ❌ | Own profile only |
| **Products** | ❌ | ✅ | ❌ | ❌ | Product catalog view |
| **Inventory** | ❌ | ✅ | ❌ | ❌ | Stock level view |
| **Sales** | ✅ | ✅ | ❌ | ❌ | Process transactions |
| **Suppliers** | ❌ | ❌ | ❌ | ❌ | No access |
| **Reports** | ❌ | ✅ | ❌ | ❌ | Basic sales reports |
| **Settings** | ❌ | ✅ | ❌ | ❌ | View settings only |

## Access Control Implementation

### 1. Authentication System

```javascript
// JWT-based authentication with role information
class AuthenticationService {
  
  async authenticateUser(email, password) {
    try {
      // Validate credentials
      const user = await db.users.findOne({
        where: { email, status: 'active' },
        include: [
          { model: db.shopOwners, as: 'shopOwner', required: false },
          { model: db.managers, as: 'manager', required: false },
          { model: db.employees, as: 'employee', required: false }
        ]
      });

      if (!user || !await bcrypt.compare(password, user.password_hash)) {
        throw new Error('Invalid credentials');
      }

      // Generate JWT token with role information
      const tokenPayload = {
        user_id: user.id,
        user_type: user.user_type,
        reference_id: user.reference_id,
        company_id: user.company_id,
        permissions: await this.getUserPermissions(user)
      };

      const token = jwt.sign(tokenPayload, process.env.JWT_SECRET, {
        expiresIn: '24h'
      });

      return {
        success: true,
        token,
        user: {
          id: user.id,
          email: user.email,
          user_type: user.user_type,
          profile: this.getUserProfile(user)
        }
      };

    } catch (error) {
      console.error('Authentication error:', error);
      throw new Error(`Authentication failed: ${error.message}`);
    }
  }

  async getUserPermissions(user) {
    const permissions = {};

    switch (user.user_type) {
      case 'shop_owner':
        permissions = await this.getOwnerPermissions(user.shopOwner);
        break;
      case 'manager':
        permissions = await this.getManagerPermissions(user.manager);
        break;
      case 'employee':
        permissions = await this.getEmployeePermissions(user.employee);
        break;
    }

    return permissions;
  }
}
```

### 2. Authorization Middleware

```javascript
// Express middleware for route authorization
class AuthorizationMiddleware {
  
  // Check if user has permission for specific action
  static checkPermission(requiredPermission, resourceType = null) {
    return async (req, res, next) => {
      try {
        const user = req.user; // From JWT token
        const resourceId = req.params.id || req.body.shop_id;

        // Check basic permission
        if (!user.permissions[requiredPermission]) {
          return res.status(403).json({
            error: 'INSUFFICIENT_PERMISSIONS',
            message: 'You do not have permission to perform this action'
          });
        }

        // Check resource-specific access
        if (resourceType && resourceId) {
          const hasResourceAccess = await this.checkResourceAccess(
            user, resourceType, resourceId
          );

          if (!hasResourceAccess) {
            return res.status(403).json({
              error: 'RESOURCE_ACCESS_DENIED',
              message: 'You do not have access to this resource'
            });
          }
        }

        next();
      } catch (error) {
        console.error('Authorization error:', error);
        res.status(500).json({
          error: 'AUTHORIZATION_ERROR',
          message: 'Authorization check failed'
        });
      }
    };
  }

  // Check access to specific resource (shop, manager, employee)
  static async checkResourceAccess(user, resourceType, resourceId) {
    switch (user.user_type) {
      case 'shop_owner':
        return await this.checkOwnerResourceAccess(user, resourceType, resourceId);
      case 'manager':
        return await this.checkManagerResourceAccess(user, resourceType, resourceId);
      case 'employee':
        return await this.checkEmployeeResourceAccess(user, resourceType, resourceId);
      default:
        return false;
    }
  }

  // Shop owner can access all owned resources
  static async checkOwnerResourceAccess(user, resourceType, resourceId) {
    switch (resourceType) {
      case 'shop':
        const shop = await db.shops.findOne({
          where: { id: resourceId, shop_owner_id: user.reference_id }
        });
        return !!shop;

      case 'manager':
        const manager = await db.managers.findOne({
          where: { id: resourceId },
          include: [{
            model: db.shops,
            where: { shop_owner_id: user.reference_id }
          }]
        });
        return !!manager;

      case 'employee':
        const employee = await db.employees.findOne({
          where: { id: resourceId },
          include: [{
            model: db.shops,
            where: { shop_owner_id: user.reference_id }
          }]
        });
        return !!employee;

      default:
        return false;
    }
  }

  // Manager can access only their shop resources
  static async checkManagerResourceAccess(user, resourceType, resourceId) {
    const manager = await db.managers.findById(user.reference_id);
    if (!manager) return false;

    switch (resourceType) {
      case 'shop':
        return resourceId === manager.shop_id;

      case 'employee':
        const employee = await db.employees.findOne({
          where: { id: resourceId, shop_id: manager.shop_id }
        });
        return !!employee;

      default:
        return false;
    }
  }

  // Employee can access only their own resources
  static async checkEmployeeResourceAccess(user, resourceType, resourceId) {
    const employee = await db.employees.findById(user.reference_id);
    if (!employee) return false;

    switch (resourceType) {
      case 'shop':
        return resourceId === employee.shop_id;

      case 'employee':
        return resourceId === employee.id;

      default:
        return false;
    }
  }
}
```

## User Management Workflows

### 1. Shop Owner Registration Workflow

```javascript
// Complete shop owner onboarding process
class OwnerOnboardingService {
  
  async registerShopOwner(registrationData) {
    const transaction = await db.sequelize.transaction();
    
    try {
      // Step 1: Create company if new
      let company;
      if (registrationData.company_id) {
        company = await db.companies.findById(registrationData.company_id);
      } else {
        company = await db.companies.create({
          name: registrationData.company_name,
          registration_number: registrationData.company_registration,
          tax_id: registrationData.tax_id,
          address: registrationData.company_address,
          status: 'active'
        }, { transaction });
      }

      // Step 2: Create shop owner record
      const shopOwner = await db.shopOwners.create({
        company_id: company.id,
        first_name: registrationData.first_name,
        last_name: registrationData.last_name,
        email: registrationData.email,
        phone: registrationData.phone,
        address: registrationData.address,
        business_license: registrationData.business_license,
        tax_registration: registrationData.tax_registration,
        status: 'active'
      }, { transaction });

      // Step 3: Create user account
      const passwordHash = await bcrypt.hash(registrationData.password, 12);
      const user = await db.users.create({
        company_id: company.id,
        email: registrationData.email,
        password_hash: passwordHash,
        user_type: 'shop_owner',
        reference_id: shopOwner.id,
        status: 'active'
      }, { transaction });

      // Step 4: Create initial shop if provided
      if (registrationData.initial_shop) {
        await db.shops.create({
          company_id: company.id,
          shop_owner_id: shopOwner.id,
          name: registrationData.initial_shop.name,
          code: registrationData.initial_shop.code,
          type: registrationData.initial_shop.type,
          address: registrationData.initial_shop.address,
          status: 'active'
        }, { transaction });
      }

      // Step 5: Send welcome email
      await this.sendWelcomeEmail(shopOwner, user);

      await transaction.commit();

      return {
        success: true,
        shop_owner_id: shopOwner.id,
        user_id: user.id,
        company_id: company.id,
        message: 'Shop owner registered successfully'
      };

    } catch (error) {
      await transaction.rollback();
      console.error('Shop owner registration error:', error);
      throw new Error(`Registration failed: ${error.message}`);
    }
  }
}
```

### 2. Manager Assignment Workflow

```javascript
// Manager assignment and onboarding
class ManagerAssignmentService {
  
  async assignManagerToShop(shopId, managerData, assignedBy) {
    const transaction = await db.sequelize.transaction();
    
    try {
      // Validate shop ownership
      const shop = await db.shops.findOne({
        where: { id: shopId },
        include: [{ model: db.shopOwners, as: 'owner' }]
      });

      if (!shop) {
        throw new Error('Shop not found');
      }

      // Check if assigner has permission
      if (assignedBy.user_type !== 'shop_owner' || 
          assignedBy.reference_id !== shop.shop_owner_id) {
        throw new Error('Insufficient permissions to assign manager');
      }

      // Check for existing primary manager
      const existingPrimaryManager = await db.managers.findOne({
        where: { 
          shop_id: shopId, 
          manager_type: 'primary',
          status: 'active'
        }
      });

      if (existingPrimaryManager && managerData.manager_type === 'primary') {
        throw new Error('Shop already has a primary manager');
      }

      // Create manager record
      const manager = await db.managers.create({
        company_id: shop.company_id,
        shop_id: shopId,
        shop_owner_id: shop.shop_owner_id,
        first_name: managerData.first_name,
        last_name: managerData.last_name,
        email: managerData.email,
        phone: managerData.phone,
        hire_date: managerData.hire_date || new Date(),
        salary: managerData.salary,
        manager_type: managerData.manager_type || 'primary',
        permissions: managerData.permissions || this.getDefaultManagerPermissions(),
        status: 'active'
      }, { transaction });

      // Create user account
      const temporaryPassword = this.generateTemporaryPassword();
      const passwordHash = await bcrypt.hash(temporaryPassword, 12);
      
      const user = await db.users.create({
        company_id: shop.company_id,
        email: managerData.email,
        password_hash: passwordHash,
        user_type: 'manager',
        reference_id: manager.id,
        status: 'active',
        password_reset_required: true
      }, { transaction });

      // Send welcome email with temporary password
      await this.sendManagerWelcomeEmail(manager, user, temporaryPassword);

      await transaction.commit();

      return {
        success: true,
        manager_id: manager.id,
        user_id: user.id,
        temporary_password: temporaryPassword,
        message: 'Manager assigned successfully'
      };

    } catch (error) {
      await transaction.rollback();
      console.error('Manager assignment error:', error);
      throw new Error(`Manager assignment failed: ${error.message}`);
    }
  }

  getDefaultManagerPermissions() {
    return {
      manage_employees: true,
      process_sales: true,
      manage_inventory: true,
      view_reports: true,
      handle_returns: true,
      manage_customers: true,
      view_financial_summary: false,
      modify_prices: false,
      manage_suppliers: false
    };
  }
}
```

### 3. Employee Onboarding Workflow

```javascript
// Employee onboarding by manager
class EmployeeOnboardingService {
  
  async addEmployee(managerId, employeeData) {
    const transaction = await db.sequelize.transaction();
    
    try {
      // Validate manager
      const manager = await db.managers.findOne({
        where: { id: managerId, status: 'active' },
        include: [{ model: db.shops, as: 'shop' }]
      });

      if (!manager) {
        throw new Error('Manager not found or inactive');
      }

      // Generate employee code
      const employeeCode = await this.generateEmployeeCode(manager.shop_id);

      // Create employee record
      const employee = await db.employees.create({
        company_id: manager.company_id,
        shop_id: manager.shop_id,
        manager_id: managerId,
        employee_code: employeeCode,
        first_name: employeeData.first_name,
        last_name: employeeData.last_name,
        email: employeeData.email,
        phone: employeeData.phone,
        hire_date: employeeData.hire_date || new Date(),
        job_title: employeeData.job_title,
        department: employeeData.department,
        hourly_rate: employeeData.hourly_rate,
        work_schedule: employeeData.work_schedule,
        permissions: employeeData.permissions || this.getDefaultEmployeePermissions(),
        status: 'active'
      }, { transaction });

      // Create user account
      const temporaryPassword = this.generateTemporaryPassword();
      const passwordHash = await bcrypt.hash(temporaryPassword, 12);
      
      const user = await db.users.create({
        company_id: manager.company_id,
        email: employeeData.email,
        password_hash: passwordHash,
        user_type: 'employee',
        reference_id: employee.id,
        status: 'active',
        password_reset_required: true
      }, { transaction });

      // Send welcome email
      await this.sendEmployeeWelcomeEmail(employee, user, temporaryPassword);

      await transaction.commit();

      return {
        success: true,
        employee_id: employee.id,
        employee_code: employeeCode,
        user_id: user.id,
        temporary_password: temporaryPassword,
        message: 'Employee added successfully'
      };

    } catch (error) {
      await transaction.rollback();
      console.error('Employee onboarding error:', error);
      throw new Error(`Employee onboarding failed: ${error.message}`);
    }
  }

  getDefaultEmployeePermissions() {
    return {
      process_sales: true,
      view_inventory: true,
      handle_customer_service: true,
      view_product_catalog: true,
      process_returns: false,
      modify_inventory: false,
      view_reports: false,
      manage_customers: false
    };
  }
}
```

## Security & Authentication

### 1. Password Security

```javascript
// Password security implementation
class PasswordSecurity {
  
  static validatePasswordStrength(password) {
    const requirements = {
      minLength: 8,
      hasUppercase: /[A-Z]/.test(password),
      hasLowercase: /[a-z]/.test(password),
      hasNumbers: /\d/.test(password),
      hasSpecialChars: /[!@#$%^&*(),.?":{}|<>]/.test(password)
    };

    const errors = [];
    
    if (password.length < requirements.minLength) {
      errors.push(`Password must be at least ${requirements.minLength} characters long`);
    }
    
    if (!requirements.hasUppercase) {
      errors.push('Password must contain at least one uppercase letter');
    }
    
    if (!requirements.hasLowercase) {
      errors.push('Password must contain at least one lowercase letter');
    }
    
    if (!requirements.hasNumbers) {
      errors.push('Password must contain at least one number');
    }
    
    if (!requirements.hasSpecialChars) {
      errors.push('Password must contain at least one special character');
    }

    return {
      isValid: errors.length === 0,
      errors,
      strength: this.calculatePasswordStrength(password)
    };
  }

  static calculatePasswordStrength(password) {
    let score = 0;
    
    // Length bonus
    score += Math.min(password.length * 2, 20);
    
    // Character variety bonus
    if (/[a-z]/.test(password)) score += 5;
    if (/[A-Z]/.test(password)) score += 5;
    if (/\d/.test(password)) score += 5;
    if (/[!@#$%^&*(),.?":{}|<>]/.test(password)) score += 10;
    
    // Pattern penalties
    if (/(.)\1{2,}/.test(password)) score -= 10; // Repeated characters
    if (/123|abc|qwe/i.test(password)) score -= 10; // Common patterns

    if (score < 30) return 'weak';
    if (score < 60) return 'medium';
    return 'strong';
  }
}
```

### 2. Session Management

```javascript
// Session and token management
class SessionManager {
  
  static async createSession(user) {
    const sessionData = {
      user_id: user.id,
      user_type: user.user_type,
      reference_id: user.reference_id,
      company_id: user.company_id,
      login_time: new Date(),
      ip_address: req.ip,
      user_agent: req.get('User-Agent')
    };

    // Store session in Redis
    const sessionId = uuidv4();
    await redis.setex(
      `session:${sessionId}`, 
      86400, // 24 hours
      JSON.stringify(sessionData)
    );

    return sessionId;
  }

  static async validateSession(sessionId) {
    const sessionData = await redis.get(`session:${sessionId}`);
    
    if (!sessionData) {
      throw new Error('Session expired or invalid');
    }

    return JSON.parse(sessionData);
  }

  static async invalidateSession(sessionId) {
    await redis.del(`session:${sessionId}`);
  }

  static async invalidateAllUserSessions(userId) {
    const pattern = `session:*`;
    const keys = await redis.keys(pattern);
    
    for (const key of keys) {
      const sessionData = await redis.get(key);
      if (sessionData) {
        const session = JSON.parse(sessionData);
        if (session.user_id === userId) {
          await redis.del(key);
        }
      }
    }
  }
}
```

## Edge Cases & Error Handling

### 1. Concurrent User Management

```javascript
// Handle concurrent user operations
class ConcurrentUserManager {
  
  async handleConcurrentManagerAssignment(shopId, managerData) {
    // Use database locks to prevent race conditions
    const lockKey = `manager_assignment:${shopId}`;
    const lock = await this.acquireLock(lockKey, 30000); // 30 second timeout
    
    try {
      if (!lock) {
        throw new Error('Another manager assignment is in progress for this shop');
      }

      // Check current manager status
      const currentManager = await db.managers.findOne({
        where: { shop_id: shopId, manager_type: 'primary', status: 'active' }
      });

      if (currentManager) {
        return {
          success: false,
          error: 'MANAGER_ALREADY_EXISTS',
          message: 'Shop already has a primary manager',
          current_manager: {
            id: currentManager.id,
            name: `${currentManager.first_name} ${currentManager.last_name}`,
            email: currentManager.email
          }
        };
      }

      // Proceed with assignment
      return await this.assignManager(shopId, managerData);

    } finally {
      await this.releaseLock(lockKey);
    }
  }

  async acquireLock(key, timeout) {
    const lockValue = uuidv4();
    const result = await redis.set(key, lockValue, 'PX', timeout, 'NX');
    return result === 'OK' ? lockValue : null;
  }

  async releaseLock(key) {
    await redis.del(key);
  }
}
```

### 2. User Deactivation Cascade

```javascript
// Handle user deactivation with proper cascade
class UserDeactivationService {
  
  async deactivateManager(managerId, deactivatedBy) {
    const transaction = await db.sequelize.transaction();
    
    try {
      const manager = await db.managers.findById(managerId);
      if (!manager) {
        throw new Error('Manager not found');
      }

      // Check permissions
      if (deactivatedBy.user_type !== 'shop_owner' || 
          deactivatedBy.reference_id !== manager.shop_owner_id) {
        throw new Error('Insufficient permissions');
      }

      // Get all employees under this manager
      const employees = await db.employees.findAll({
        where: { manager_id: managerId, status: 'active' }
      });

      if (employees.length > 0) {
        // Find alternative manager in the same shop
        const alternativeManager = await db.managers.findOne({
          where: { 
            shop_id: manager.shop_id,
            id: { [Op.ne]: managerId },
            status: 'active'
          }
        });

        if (alternativeManager) {
          // Reassign employees
          await db.employees.update(
            { manager_id: alternativeManager.id },
            { where: { manager_id: managerId }, transaction }
          );
        } else {
          // No alternative manager available
          return {
            success: false,
            error: 'EMPLOYEES_NEED_REASSIGNMENT',
            message: 'Cannot deactivate manager with active employees and no alternative manager',
            affected_employees: employees.length,
            employees: employees.map(emp => ({
              id: emp.id,
              name: `${emp.first_name} ${emp.last_name}`,
              job_title: emp.job_title
            }))
          };
        }
      }

      // Deactivate manager
      await db.managers.update(
        { 
          status: 'inactive',
          deactivated_at: new Date(),
          deactivated_by: deactivatedBy.user_id
        },
        { where: { id: managerId }, transaction }
      );

      // Deactivate user account
      await db.users.update(
        { status: 'inactive' },
        { where: { user_type: 'manager', reference_id: managerId }, transaction }
      );

      // Invalidate all sessions
      await SessionManager.invalidateAllUserSessions(manager.user_id);

      await transaction.commit();

      return {
        success: true,
        message: 'Manager deactivated successfully',
        reassigned_employees: employees.length
      };

    } catch (error) {
      await transaction.rollback();
      console.error('Manager deactivation error:', error);
      throw new Error(`Manager deactivation failed: ${error.message}`);
    }
  }
}
```

### 3. Permission Inheritance Issues

```javascript
// Handle complex permission inheritance scenarios
class PermissionInheritanceManager {
  
  async resolvePermissionConflicts(userId, requestedPermissions) {
    try {
      const user = await this.getUserWithHierarchy(userId);
      const basePermissions = await this.getBasePermissions(user);
      const inheritedPermissions = await this.getInheritedPermissions(user);
      
      // Resolve conflicts between base and inherited permissions
      const resolvedPermissions = this.mergePermissions(
        basePermissions, 
        inheritedPermissions, 
        requestedPermissions
      );

      // Validate permission consistency
      const validationResult = this.validatePermissionConsistency(
        user, 
        resolvedPermissions
      );

      if (!validationResult.isValid) {
        return {
          success: false,
          error: 'PERMISSION_CONFLICT',
          message: 'Permission assignment conflicts with user role',
          conflicts: validationResult.conflicts
        };
      }

      return {
        success: true,
        permissions: resolvedPermissions
      };

    } catch (error) {
      console.error('Permission resolution error:', error);
      throw new Error(`Permission resolution failed: ${error.message}`);
    }
  }

  mergePermissions(base, inherited, requested) {
    const merged = { ...base };

    // Apply inherited permissions (can only add, not remove)
    Object.keys(inherited).forEach(permission => {
      if (inherited[permission] && !merged[permission]) {
        merged[permission] = true;
      }
    });

    // Apply requested permissions (within role limits)
    Object.keys(requested).forEach(permission => {
      if (this.isPermissionAllowedForRole(permission, base.user_type)) {
        merged[permission] = requested[permission];
      }
    });

    return merged;
  }
}
```

এই comprehensive user hierarchy এবং role management system multi-shop business model এর জন্য complete security এবং access control প্রদান করে। এটি scalable, secure, এবং flexible architecture maintain করে যা business growth এর সাথে সাথে adapt করতে পারে।