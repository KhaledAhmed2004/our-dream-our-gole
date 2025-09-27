# Shop Management Module - Multi-Shop Owner System

## Table of Contents
1. [Module Overview](#module-overview)
2. [Business Model](#business-model)
3. [User Hierarchy](#user-hierarchy)
4. [Problem Statement](#problem-statement)
5. [UX Flows](#ux-flows)
6. [Frontend Behavior](#frontend-behavior)
7. [Backend Logic](#backend-logic)
8. [Edge Cases & Error Handling](#edge-cases--error-handling)

## Module Overview

এই module multi-shop owner business model support করে যেখানে:
- **Shop Owner**: একাধিক shop এর মালিক
- **Manager**: Individual shop manage করে
- **Employee**: Manager এর অধীনে কাজ করে

### Key Features:
- Multi-shop ownership management
- Hierarchical user management (Owner → Manager → Employee)
- Shop-specific permissions and access control
- Cross-shop reporting and analytics
- Centralized business operations

## Business Model

### Hierarchy Structure:
```
Company (Multi-tenant)
├── Shop Owner 1
│   ├── Shop A
│   │   ├── Manager 1
│   │   │   ├── Employee 1
│   │   │   ├── Employee 2
│   │   │   └── Employee 3
│   │   └── Manager 2 (Assistant Manager)
│   │       ├── Employee 4
│   │       └── Employee 5
│   ├── Shop B
│   │   └── Manager 3
│   │       ├── Employee 6
│   │       └── Employee 7
│   └── Shop C (Warehouse)
│       └── Manager 4
└── Shop Owner 2
    ├── Shop D
    └── Shop E
```

### Business Scenarios:
1. **Single Shop Owner**: একটি shop এর মালিক
2. **Multi-Shop Owner**: একাধিক shop এর মালিক
3. **Franchise Model**: Multiple locations with standardized operations
4. **Chain Store Model**: Centralized management with local operations

## User Hierarchy

### 1. Shop Owner (Business Owner)
**Responsibilities**:
- Own and manage multiple shops
- Assign managers to shops
- Set business policies and rules
- Monitor overall business performance
- Financial oversight and reporting

**Permissions**:
- Full access to all owned shops
- Create/edit/delete shops
- Assign/remove managers
- View consolidated reports
- Set pricing and discount rules
- Manage supplier relationships

### 2. Manager (Shop Manager)
**Responsibilities**:
- Manage day-to-day shop operations
- Supervise employees
- Handle inventory management
- Process sales and returns
- Generate shop-specific reports

**Permissions**:
- Full access to assigned shop
- Manage employees in their shop
- Process transactions
- Manage inventory
- View shop-specific reports
- Cannot access other shops

### 3. Employee (Shop Staff)
**Responsibilities**:
- Handle customer service
- Process sales transactions
- Manage inventory (limited)
- Follow manager instructions

**Permissions**:
- Limited access to assigned shop
- Process sales transactions
- View inventory (read-only)
- Cannot manage other employees
- Cannot access financial reports

## Problem Statement

### Current Challenges:
1. **Multi-Shop Management**: Shop owners need to manage multiple locations efficiently
2. **Role-Based Access**: Different users need different levels of access
3. **Centralized Control**: Owners need oversight while allowing local autonomy
4. **Performance Tracking**: Monitor individual shop and manager performance
5. **Scalability**: System should support business growth

### Solution Approach:
- Hierarchical user management system
- Shop-specific permissions and access control
- Centralized dashboard with drill-down capabilities
- Role-based reporting and analytics
- Scalable architecture for business expansion

## UX Flows

### 1. Shop Owner Registration & Setup Flow

#### Step 1: Owner Registration
```
Owner Registration Form:
├── Personal Information
│   ├── Name, Email, Phone
│   ├── Address Details
│   └── Identity Documents
├── Business Information
│   ├── Business License
│   ├── Tax Registration
│   └── Bank Account Details
└── Initial Shop Setup
    ├── Shop Name & Address
    ├── Shop Type (Retail/Warehouse)
    └── Operating Hours
```

#### Step 2: Shop Creation
```
Add New Shop:
├── Shop Details
│   ├── Name, Code, Type
│   ├── Address & Location
│   └── Operating Hours
├── Legal Information
│   ├── License Number
│   ├── Tax Registration
│   └── Lease Details
└── Initial Setup
    ├── Manager Assignment
    ├── Initial Inventory
    └── POS Configuration
```

### 2. Manager Assignment Flow

#### Manager Assignment Process:
```
Manager Assignment:
├── Select Shop
├── Manager Details
│   ├── Personal Information
│   ├── Employment Details
│   └── Salary & Commission
├── Permissions Setup
│   ├── Access Level
│   ├── Specific Permissions
│   └── Reporting Access
└── Confirmation & Notification
```

### 3. Employee Management Flow

#### Employee Onboarding:
```
Employee Registration:
├── Manager Initiates
├── Employee Details
│   ├── Personal Information
│   ├── Job Title & Department
│   └── Work Schedule
├── Access Setup
│   ├── System Access
│   ├── POS Permissions
│   └── Inventory Access
└── Training & Activation
```

## Frontend Behavior

### 1. Shop Owner Dashboard

```html
<!-- Shop Owner Main Dashboard -->
<div class="owner-dashboard">
  <div class="dashboard-header">
    <h1>Business Overview</h1>
    <div class="owner-info">
      <img src="owner-avatar.jpg" alt="Owner">
      <span>John Doe - Business Owner</span>
    </div>
  </div>

  <!-- Business Summary Cards -->
  <div class="summary-cards">
    <div class="card total-shops">
      <h3>Total Shops</h3>
      <div class="metric">5</div>
      <div class="change">+1 this month</div>
    </div>
    <div class="card total-revenue">
      <h3>Total Revenue</h3>
      <div class="metric">$125,450</div>
      <div class="change">+12% vs last month</div>
    </div>
    <div class="card total-employees">
      <h3>Total Staff</h3>
      <div class="metric">23</div>
      <div class="change">5 Managers, 18 Employees</div>
    </div>
  </div>

  <!-- Shop Performance Grid -->
  <div class="shops-grid">
    <div class="shop-card">
      <div class="shop-header">
        <h3>Downtown Store</h3>
        <span class="status active">Active</span>
      </div>
      <div class="shop-metrics">
        <div class="metric">
          <label>Today's Sales</label>
          <value>$2,450</value>
        </div>
        <div class="metric">
          <label>Manager</label>
          <value>Sarah Johnson</value>
        </div>
        <div class="metric">
          <label>Staff</label>
          <value>4 employees</value>
        </div>
      </div>
      <div class="shop-actions">
        <button class="btn-view">View Details</button>
        <button class="btn-manage">Manage</button>
      </div>
    </div>
    <!-- Repeat for other shops -->
  </div>

  <!-- Quick Actions -->
  <div class="quick-actions">
    <button class="btn-primary" onclick="addNewShop()">Add New Shop</button>
    <button class="btn-secondary" onclick="viewConsolidatedReport()">View Reports</button>
    <button class="btn-secondary" onclick="manageManagers()">Manage Managers</button>
  </div>
</div>
```

### 2. Shop Management Interface

```html
<!-- Individual Shop Management -->
<div class="shop-management">
  <div class="shop-header">
    <div class="shop-info">
      <h1>Downtown Store</h1>
      <p>123 Main Street, Downtown</p>
    </div>
    <div class="shop-status">
      <span class="status-badge active">Active</span>
      <button class="btn-settings">Settings</button>
    </div>
  </div>

  <!-- Manager & Staff Section -->
  <div class="staff-management">
    <div class="manager-section">
      <h3>Shop Manager</h3>
      <div class="manager-card">
        <img src="manager-avatar.jpg" alt="Manager">
        <div class="manager-info">
          <h4>Sarah Johnson</h4>
          <p>Primary Manager</p>
          <p>Hired: Jan 2023</p>
        </div>
        <div class="manager-actions">
          <button class="btn-edit">Edit</button>
          <button class="btn-performance">Performance</button>
        </div>
      </div>
    </div>

    <div class="employees-section">
      <div class="section-header">
        <h3>Employees (4)</h3>
        <button class="btn-add" onclick="addEmployee()">Add Employee</button>
      </div>
      <div class="employees-list">
        <div class="employee-row">
          <img src="employee1.jpg" alt="Employee">
          <div class="employee-info">
            <h4>Mike Chen</h4>
            <p>Sales Associate</p>
          </div>
          <div class="employee-status">
            <span class="status active">Active</span>
          </div>
          <div class="employee-actions">
            <button class="btn-edit">Edit</button>
            <button class="btn-schedule">Schedule</button>
          </div>
        </div>
        <!-- Repeat for other employees -->
      </div>
    </div>
  </div>

  <!-- Shop Performance Metrics -->
  <div class="shop-metrics">
    <div class="metrics-grid">
      <div class="metric-card">
        <h4>Today's Sales</h4>
        <div class="value">$2,450</div>
        <div class="change positive">+15%</div>
      </div>
      <div class="metric-card">
        <h4>Inventory Value</h4>
        <div class="value">$45,200</div>
        <div class="change neutral">-2%</div>
      </div>
      <div class="metric-card">
        <h4>Customer Count</h4>
        <div class="value">87</div>
        <div class="change positive">+8%</div>
      </div>
    </div>
  </div>
</div>
```

### 3. Manager Dashboard

```html
<!-- Manager Dashboard -->
<div class="manager-dashboard">
  <div class="dashboard-header">
    <h1>Downtown Store - Manager Dashboard</h1>
    <div class="manager-info">
      <span>Sarah Johnson - Store Manager</span>
    </div>
  </div>

  <!-- Daily Operations -->
  <div class="daily-operations">
    <div class="operation-card">
      <h3>Today's Targets</h3>
      <div class="target-progress">
        <div class="target">
          <label>Sales Target</label>
          <div class="progress-bar">
            <div class="progress" style="width: 75%"></div>
          </div>
          <span>$1,875 / $2,500</span>
        </div>
      </div>
    </div>

    <div class="operation-card">
      <h3>Staff Schedule</h3>
      <div class="staff-schedule">
        <div class="schedule-item">
          <span class="employee">Mike Chen</span>
          <span class="shift">9:00 AM - 5:00 PM</span>
          <span class="status present">Present</span>
        </div>
        <!-- More schedule items -->
      </div>
    </div>
  </div>

  <!-- Quick Actions for Manager -->
  <div class="manager-actions">
    <button class="btn-primary" onclick="openPOS()">Open POS</button>
    <button class="btn-secondary" onclick="manageInventory()">Manage Inventory</button>
    <button class="btn-secondary" onclick="viewReports()">View Reports</button>
    <button class="btn-secondary" onclick="manageEmployees()">Manage Staff</button>
  </div>
</div>
```

## Backend Logic

### 1. Shop Owner Management API

```javascript
// Shop Owner Registration and Management
class ShopOwnerService {
  
  // Register new shop owner
  async registerShopOwner(ownerData) {
    try {
      // Validate owner data
      const validation = await this.validateOwnerData(ownerData);
      if (!validation.isValid) {
        throw new Error(`Validation failed: ${validation.errors.join(', ')}`);
      }

      // Create shop owner record
      const owner = await db.shopOwners.create({
        company_id: ownerData.company_id,
        first_name: ownerData.first_name,
        last_name: ownerData.last_name,
        email: ownerData.email,
        phone: ownerData.phone,
        address: ownerData.address,
        business_license: ownerData.business_license,
        tax_registration: ownerData.tax_registration,
        bank_account_details: ownerData.bank_account_details,
        status: 'active'
      });

      // Create user account for shop owner
      const user = await this.createOwnerUserAccount(owner);

      // Send welcome email
      await this.sendWelcomeEmail(owner, user);

      return {
        success: true,
        owner_id: owner.id,
        user_id: user.id,
        message: 'Shop owner registered successfully'
      };

    } catch (error) {
      console.error('Shop owner registration error:', error);
      throw new Error(`Registration failed: ${error.message}`);
    }
  }

  // Create shop for owner
  async createShop(ownerId, shopData) {
    try {
      // Verify owner exists and is active
      const owner = await db.shopOwners.findById(ownerId);
      if (!owner || owner.status !== 'active') {
        throw new Error('Invalid or inactive shop owner');
      }

      // Create shop record
      const shop = await db.shops.create({
        company_id: owner.company_id,
        shop_owner_id: ownerId,
        name: shopData.name,
        code: shopData.code,
        type: shopData.type,
        address: shopData.address,
        operating_hours: shopData.operating_hours,
        shop_size_sqft: shopData.shop_size_sqft,
        rent_amount: shopData.rent_amount,
        license_number: shopData.license_number,
        status: 'active'
      });

      // Initialize shop settings
      await this.initializeShopSettings(shop.id);

      // Create initial inventory levels
      await this.initializeShopInventory(shop.id);

      return {
        success: true,
        shop_id: shop.id,
        message: 'Shop created successfully'
      };

    } catch (error) {
      console.error('Shop creation error:', error);
      throw new Error(`Shop creation failed: ${error.message}`);
    }
  }

  // Get owner's shops with performance metrics
  async getOwnerShops(ownerId) {
    try {
      const shops = await db.shops.findAll({
        where: { shop_owner_id: ownerId, deleted_at: null },
        include: [
          {
            model: db.managers,
            as: 'managers',
            include: [{ model: db.employees, as: 'employees' }]
          }
        ]
      });

      // Get performance metrics for each shop
      const shopsWithMetrics = await Promise.all(
        shops.map(async (shop) => {
          const metrics = await this.getShopMetrics(shop.id);
          return {
            ...shop.toJSON(),
            metrics
          };
        })
      );

      return {
        success: true,
        shops: shopsWithMetrics
      };

    } catch (error) {
      console.error('Get owner shops error:', error);
      throw new Error(`Failed to retrieve shops: ${error.message}`);
    }
  }

  // Get consolidated business metrics
  async getBusinessMetrics(ownerId) {
    try {
      const shops = await db.shops.findAll({
        where: { shop_owner_id: ownerId }
      });

      const shopIds = shops.map(shop => shop.id);

      // Get consolidated metrics
      const [totalRevenue, totalTransactions, totalEmployees] = await Promise.all([
        this.getTotalRevenue(shopIds),
        this.getTotalTransactions(shopIds),
        this.getTotalEmployees(shopIds)
      ]);

      // Get monthly trends
      const monthlyTrends = await this.getMonthlyTrends(shopIds);

      return {
        success: true,
        metrics: {
          total_shops: shops.length,
          total_revenue: totalRevenue,
          total_transactions: totalTransactions,
          total_employees: totalEmployees,
          monthly_trends: monthlyTrends
        }
      };

    } catch (error) {
      console.error('Business metrics error:', error);
      throw new Error(`Failed to get business metrics: ${error.message}`);
    }
  }
}
```

### 2. Manager Assignment API

```javascript
// Manager Management Service
class ManagerService {

  // Assign manager to shop
  async assignManager(shopId, managerData) {
    try {
      // Verify shop exists and owner permissions
      const shop = await db.shops.findById(shopId);
      if (!shop) {
        throw new Error('Shop not found');
      }

      // Check if shop already has a primary manager
      const existingManager = await db.managers.findOne({
        where: { 
          shop_id: shopId, 
          manager_type: 'primary',
          status: 'active'
        }
      });

      if (existingManager && managerData.manager_type === 'primary') {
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
        hire_date: managerData.hire_date,
        salary: managerData.salary,
        manager_type: managerData.manager_type || 'primary',
        permissions: managerData.permissions,
        status: 'active'
      });

      // Create user account for manager
      const user = await this.createManagerUserAccount(manager);

      // Send welcome email with login credentials
      await this.sendManagerWelcomeEmail(manager, user);

      return {
        success: true,
        manager_id: manager.id,
        user_id: user.id,
        message: 'Manager assigned successfully'
      };

    } catch (error) {
      console.error('Manager assignment error:', error);
      throw new Error(`Manager assignment failed: ${error.message}`);
    }
  }

  // Get manager performance metrics
  async getManagerPerformance(managerId) {
    try {
      const manager = await db.managers.findById(managerId);
      if (!manager) {
        throw new Error('Manager not found');
      }

      // Get shop performance under this manager
      const [salesMetrics, inventoryMetrics, teamMetrics] = await Promise.all([
        this.getManagerSalesMetrics(managerId),
        this.getManagerInventoryMetrics(managerId),
        this.getManagerTeamMetrics(managerId)
      ]);

      return {
        success: true,
        performance: {
          sales: salesMetrics,
          inventory: inventoryMetrics,
          team: teamMetrics
        }
      };

    } catch (error) {
      console.error('Manager performance error:', error);
      throw new Error(`Failed to get manager performance: ${error.message}`);
    }
  }
}
```

### 3. Employee Management API

```javascript
// Employee Management Service
class EmployeeService {

  // Add employee under manager
  async addEmployee(managerId, employeeData) {
    try {
      // Verify manager exists and has permission
      const manager = await db.managers.findById(managerId);
      if (!manager || manager.status !== 'active') {
        throw new Error('Invalid or inactive manager');
      }

      // Generate unique employee code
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
        hire_date: employeeData.hire_date,
        job_title: employeeData.job_title,
        department: employeeData.department,
        hourly_rate: employeeData.hourly_rate,
        work_schedule: employeeData.work_schedule,
        permissions: employeeData.permissions,
        status: 'active'
      });

      // Create user account for employee
      const user = await this.createEmployeeUserAccount(employee);

      // Send welcome email
      await this.sendEmployeeWelcomeEmail(employee, user);

      return {
        success: true,
        employee_id: employee.id,
        employee_code: employeeCode,
        user_id: user.id,
        message: 'Employee added successfully'
      };

    } catch (error) {
      console.error('Employee creation error:', error);
      throw new Error(`Employee creation failed: ${error.message}`);
    }
  }

  // Get employee performance
  async getEmployeePerformance(employeeId) {
    try {
      const employee = await db.employees.findById(employeeId);
      if (!employee) {
        throw new Error('Employee not found');
      }

      // Get performance metrics
      const [salesPerformance, attendanceRecord, customerFeedback] = await Promise.all([
        this.getEmployeeSalesPerformance(employeeId),
        this.getEmployeeAttendance(employeeId),
        this.getEmployeeCustomerFeedback(employeeId)
      ]);

      return {
        success: true,
        performance: {
          sales: salesPerformance,
          attendance: attendanceRecord,
          customer_feedback: customerFeedback
        }
      };

    } catch (error) {
      console.error('Employee performance error:', error);
      throw new Error(`Failed to get employee performance: ${error.message}`);
    }
  }
}
```

### 4. Access Control & Permissions

```javascript
// Role-Based Access Control Service
class AccessControlService {

  // Check user permissions for specific action
  async checkPermission(userId, action, resourceId = null) {
    try {
      // Get user with role information
      const user = await db.users.findOne({
        where: { id: userId },
        include: [
          {
            model: db.shopOwners,
            as: 'shopOwner',
            required: false
          },
          {
            model: db.managers,
            as: 'manager',
            required: false
          },
          {
            model: db.employees,
            as: 'employee',
            required: false
          }
        ]
      });

      if (!user) {
        return { hasPermission: false, reason: 'User not found' };
      }

      // Check permissions based on user type
      switch (user.user_type) {
        case 'shop_owner':
          return this.checkOwnerPermission(user.shopOwner, action, resourceId);
        
        case 'manager':
          return this.checkManagerPermission(user.manager, action, resourceId);
        
        case 'employee':
          return this.checkEmployeePermission(user.employee, action, resourceId);
        
        default:
          return { hasPermission: false, reason: 'Invalid user type' };
      }

    } catch (error) {
      console.error('Permission check error:', error);
      return { hasPermission: false, reason: 'Permission check failed' };
    }
  }

  // Shop owner permissions (full access to owned shops)
  checkOwnerPermission(owner, action, resourceId) {
    if (!owner || owner.status !== 'active') {
      return { hasPermission: false, reason: 'Inactive owner' };
    }

    // Owners have full access to their shops
    const ownerPermissions = [
      'view_all_shops', 'create_shop', 'edit_shop', 'delete_shop',
      'assign_manager', 'remove_manager', 'view_reports',
      'manage_inventory', 'process_sales', 'manage_suppliers',
      'set_pricing', 'view_analytics'
    ];

    return { 
      hasPermission: ownerPermissions.includes(action),
      reason: ownerPermissions.includes(action) ? 'Owner access' : 'Action not allowed'
    };
  }

  // Manager permissions (shop-specific access)
  checkManagerPermission(manager, action, resourceId) {
    if (!manager || manager.status !== 'active') {
      return { hasPermission: false, reason: 'Inactive manager' };
    }

    // Check if action is on manager's shop
    if (resourceId && resourceId !== manager.shop_id) {
      return { hasPermission: false, reason: 'Access denied to other shops' };
    }

    const managerPermissions = manager.permissions || {};
    const defaultManagerPermissions = [
      'view_shop', 'manage_employees', 'process_sales',
      'manage_inventory', 'view_shop_reports', 'handle_returns'
    ];

    const allowedActions = [
      ...defaultManagerPermissions,
      ...Object.keys(managerPermissions).filter(key => managerPermissions[key])
    ];

    return {
      hasPermission: allowedActions.includes(action),
      reason: allowedActions.includes(action) ? 'Manager access' : 'Action not allowed'
    };
  }

  // Employee permissions (limited access)
  checkEmployeePermission(employee, action, resourceId) {
    if (!employee || employee.status !== 'active') {
      return { hasPermission: false, reason: 'Inactive employee' };
    }

    // Check if action is on employee's shop
    if (resourceId && resourceId !== employee.shop_id) {
      return { hasPermission: false, reason: 'Access denied to other shops' };
    }

    const employeePermissions = employee.permissions || {};
    const defaultEmployeePermissions = [
      'process_sales', 'view_inventory', 'handle_customer_service'
    ];

    const allowedActions = [
      ...defaultEmployeePermissions,
      ...Object.keys(employeePermissions).filter(key => employeePermissions[key])
    ];

    return {
      hasPermission: allowedActions.includes(action),
      reason: allowedActions.includes(action) ? 'Employee access' : 'Action not allowed'
    };
  }
}
```

## Edge Cases & Error Handling

### 1. Multi-Shop Ownership Conflicts

**Scenario**: Shop owner tries to assign same manager to multiple shops
```javascript
// Handle manager assignment conflicts
async handleManagerConflict(managerId, newShopId) {
  try {
    const existingAssignment = await db.managers.findOne({
      where: { id: managerId, status: 'active' }
    });

    if (existingAssignment && existingAssignment.shop_id !== newShopId) {
      // Manager is already assigned to another shop
      return {
        success: false,
        error: 'MANAGER_ALREADY_ASSIGNED',
        message: 'Manager is already assigned to another shop',
        current_shop: existingAssignment.shop_id,
        suggested_actions: [
          'Remove manager from current shop first',
          'Assign as assistant manager',
          'Choose different manager'
        ]
      };
    }

    return { success: true };
  } catch (error) {
    throw new Error(`Manager conflict check failed: ${error.message}`);
  }
}
```

### 2. Cross-Shop Data Access

**Scenario**: User tries to access data from unauthorized shop
```javascript
// Validate shop access permissions
async validateShopAccess(userId, shopId) {
  try {
    const user = await this.getUserWithRoles(userId);
    
    switch (user.user_type) {
      case 'shop_owner':
        // Check if user owns this shop
        const ownedShop = await db.shops.findOne({
          where: { id: shopId, shop_owner_id: user.reference_id }
        });
        return ownedShop ? true : false;

      case 'manager':
        // Check if user manages this shop
        const managedShop = await db.managers.findOne({
          where: { id: user.reference_id, shop_id: shopId }
        });
        return managedShop ? true : false;

      case 'employee':
        // Check if user works at this shop
        const employeeShop = await db.employees.findOne({
          where: { id: user.reference_id, shop_id: shopId }
        });
        return employeeShop ? true : false;

      default:
        return false;
    }
  } catch (error) {
    console.error('Shop access validation error:', error);
    return false;
  }
}
```

### 3. Hierarchical Data Consistency

**Scenario**: Maintaining data consistency across hierarchy changes
```javascript
// Handle hierarchy changes (e.g., manager removal)
async handleManagerRemoval(managerId) {
  try {
    const manager = await db.managers.findById(managerId);
    if (!manager) {
      throw new Error('Manager not found');
    }

    // Get all employees under this manager
    const employees = await db.employees.findAll({
      where: { manager_id: managerId, status: 'active' }
    });

    if (employees.length > 0) {
      // Find alternative manager or reassign to shop owner
      const alternativeManager = await db.managers.findOne({
        where: { 
          shop_id: manager.shop_id, 
          id: { [Op.ne]: managerId },
          status: 'active'
        }
      });

      if (alternativeManager) {
        // Reassign employees to alternative manager
        await db.employees.update(
          { manager_id: alternativeManager.id },
          { where: { manager_id: managerId } }
        );
      } else {
        // No alternative manager, need shop owner decision
        return {
          success: false,
          error: 'EMPLOYEES_NEED_REASSIGNMENT',
          message: 'Employees need to be reassigned before manager removal',
          affected_employees: employees.length,
          suggested_actions: [
            'Assign new manager first',
            'Reassign employees to another manager',
            'Transfer employees to different shop'
          ]
        };
      }
    }

    // Deactivate manager
    await db.managers.update(
      { status: 'inactive', updated_at: new Date() },
      { where: { id: managerId } }
    );

    // Deactivate user account
    await db.users.update(
      { status: 'inactive' },
      { where: { user_type: 'manager', reference_id: managerId } }
    );

    return {
      success: true,
      message: 'Manager removed successfully',
      reassigned_employees: employees.length
    };

  } catch (error) {
    console.error('Manager removal error:', error);
    throw new Error(`Manager removal failed: ${error.message}`);
  }
}
```

### 4. Performance & Scalability Issues

**Scenario**: Handling large number of shops and employees
```javascript
// Optimized shop listing with pagination and filtering
async getOwnerShopsOptimized(ownerId, options = {}) {
  try {
    const {
      page = 1,
      limit = 10,
      search = '',
      status = 'active',
      sortBy = 'created_at',
      sortOrder = 'DESC'
    } = options;

    const offset = (page - 1) * limit;

    // Build query conditions
    const whereConditions = {
      shop_owner_id: ownerId,
      deleted_at: null
    };

    if (status !== 'all') {
      whereConditions.status = status;
    }

    if (search) {
      whereConditions[Op.or] = [
        { name: { [Op.iLike]: `%${search}%` } },
        { code: { [Op.iLike]: `%${search}%` } },
        { city: { [Op.iLike]: `%${search}%` } }
      ];
    }

    // Get shops with pagination
    const { rows: shops, count: totalShops } = await db.shops.findAndCountAll({
      where: whereConditions,
      include: [
        {
          model: db.managers,
          as: 'managers',
          attributes: ['id', 'first_name', 'last_name', 'manager_type'],
          where: { status: 'active' },
          required: false
        }
      ],
      order: [[sortBy, sortOrder]],
      limit,
      offset,
      distinct: true
    });

    // Get aggregated metrics for all shops (cached)
    const metricsPromises = shops.map(shop => 
      this.getShopMetricsCached(shop.id)
    );
    const metrics = await Promise.all(metricsPromises);

    // Combine shops with metrics
    const shopsWithMetrics = shops.map((shop, index) => ({
      ...shop.toJSON(),
      metrics: metrics[index]
    }));

    return {
      success: true,
      data: {
        shops: shopsWithMetrics,
        pagination: {
          current_page: page,
          total_pages: Math.ceil(totalShops / limit),
          total_shops: totalShops,
          per_page: limit
        }
      }
    };

  } catch (error) {
    console.error('Optimized shop listing error:', error);
    throw new Error(`Failed to retrieve shops: ${error.message}`);
  }
}
```

### 5. Data Migration & Backup

**Scenario**: Migrating from single-shop to multi-shop model
```javascript
// Migration service for existing single-shop systems
class MigrationService {
  
  async migrateToMultiShop(companyId) {
    try {
      // Start transaction
      const transaction = await db.sequelize.transaction();

      try {
        // Find existing company data
        const company = await db.companies.findById(companyId);
        if (!company) {
          throw new Error('Company not found');
        }

        // Create default shop owner from company admin
        const adminUser = await db.users.findOne({
          where: { company_id: companyId, role: 'admin' }
        });

        const shopOwner = await db.shopOwners.create({
          company_id: companyId,
          first_name: adminUser.first_name,
          last_name: adminUser.last_name,
          email: adminUser.email,
          phone: company.phone,
          address: company.address,
          status: 'active'
        }, { transaction });

        // Convert existing locations to shops
        const locations = await db.locations.findAll({
          where: { company_id: companyId }
        });

        for (const location of locations) {
          await db.shops.create({
            company_id: companyId,
            shop_owner_id: shopOwner.id,
            name: location.name,
            code: location.code,
            type: location.type,
            address: location.address,
            operating_hours: location.operating_hours,
            status: location.status
          }, { transaction });
        }

        // Update user accounts
        await db.users.update(
          { 
            user_type: 'shop_owner',
            reference_id: shopOwner.id
          },
          { 
            where: { id: adminUser.id },
            transaction
          }
        );

        // Commit transaction
        await transaction.commit();

        return {
          success: true,
          message: 'Migration completed successfully',
          shop_owner_id: shopOwner.id,
          shops_created: locations.length
        };

      } catch (error) {
        await transaction.rollback();
        throw error;
      }

    } catch (error) {
      console.error('Migration error:', error);
      throw new Error(`Migration failed: ${error.message}`);
    }
  }
}
```

এই Shop Management module multi-shop owner business model এর জন্য complete solution প্রদান করে। এটি hierarchical user management, role-based access control, এবং scalable architecture support করে যা business growth এর সাথে সাথে expand করতে পারে।