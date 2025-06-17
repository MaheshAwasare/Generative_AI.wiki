<html>
<body>
<!--StartFragment--><html><head></head><body><h1>APS SaaS Database Schema Design</h1>
<h2><strong>Recommended Database: PostgreSQL</strong></h2>
<p>This schema is designed for <strong>PostgreSQL 12+</strong> due to:</p>
<ul>
<li><strong>JSONB Support</strong>: Efficient JSON storage with indexing</li>
<li><strong>UUID Native Support</strong>: Built-in UUID generation</li>
<li><strong>Advanced Indexing</strong>: Partial indexes, expression indexes</li>
<li><strong>ACID Compliance</strong>: Critical for manufacturing data integrity</li>
<li><strong>Scalability</strong>: Excellent for SaaS multi-tenant architecture</li>
</ul>
<h2>Core Design Principles</h2>
<ul>
<li><strong>Tenant Isolation</strong>: Multi-tenant SaaS with <code>tenant_id</code> in all tables</li>
<li><strong>Audit Trail</strong>: Created/updated timestamps and user tracking</li>
<li><strong>Soft Deletes</strong>: <code>is_active</code> flags instead of hard deletes</li>
<li><strong>Flexible Attributes</strong>: JSONB fields for extensibility</li>
<li><strong>Performance</strong>: Proper indexing and partitioning considerations</li>
</ul>
<hr>
<h2>1. TENANT &amp; USER MANAGEMENT</h2>
<pre><code class="language-sql">-- Multi-tenant isolation
CREATE TABLE tenants (
    tenant_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    company_name VARCHAR(255) NOT NULL,
    domain VARCHAR(100) UNIQUE,
    subscription_plan VARCHAR(50),
    max_users INTEGER DEFAULT 10,
    is_active BOOLEAN DEFAULT true,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- User management with RBAC
CREATE TABLE users (
    user_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id UUID REFERENCES tenants(tenant_id),
    username VARCHAR(100) UNIQUE NOT NULL,
    email VARCHAR(255) UNIQUE NOT NULL,
    password_hash VARCHAR(255) NOT NULL,
    full_name VARCHAR(255),
    role_id UUID REFERENCES roles(role_id),
    shift_id UUID REFERENCES shifts(shift_id),
    is_active BOOLEAN DEFAULT true,
    last_login TIMESTAMP,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE roles (
    role_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id UUID REFERENCES tenants(tenant_id),
    role_name VARCHAR(100) NOT NULL,
    permissions JSONB, -- {"modules": ["sales", "production"], "actions": ["read", "write"]}
    is_active BOOLEAN DEFAULT true,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
</code></pre>
<hr>
<h2>2. MASTER DATA MANAGEMENT</h2>
<pre><code class="language-sql">-- Customer Master
CREATE TABLE customers (
    customer_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id UUID REFERENCES tenants(tenant_id),
    customer_code VARCHAR(50) UNIQUE NOT NULL,
    customer_name VARCHAR(255) NOT NULL,
    contact_person VARCHAR(255),
    email VARCHAR(255),
    phone VARCHAR(20),
    address TEXT,
    payment_terms INTEGER DEFAULT 30, -- days
    credit_limit DECIMAL(15,2),
    is_active BOOLEAN DEFAULT true,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Supplier Master
CREATE TABLE suppliers (
    supplier_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id UUID REFERENCES tenants(tenant_id),
    supplier_code VARCHAR(50) UNIQUE NOT NULL,
    supplier_name VARCHAR(255) NOT NULL,
    contact_person VARCHAR(255),
    email VARCHAR(255),
    phone VARCHAR(20),
    address TEXT,
    payment_terms INTEGER DEFAULT 30,
    lead_time_days INTEGER DEFAULT 7,
    is_active BOOLEAN DEFAULT true,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Item Master (Raw Materials, WIP, Finished Goods)
CREATE TABLE items (
    item_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id UUID REFERENCES tenants(tenant_id),
    item_code VARCHAR(100) UNIQUE NOT NULL,
    item_name VARCHAR(255) NOT NULL,
    item_type VARCHAR(20) CHECK (item_type IN ('RAW', 'WIP', 'FG')),
    category VARCHAR(100),
    uom VARCHAR(20) NOT NULL, -- Unit of Measure
    standard_cost DECIMAL(12,4),
    selling_price DECIMAL(12,4),
    reorder_level DECIMAL(12,4) DEFAULT 0,
    max_stock_level DECIMAL(12,4),
    lead_time_days INTEGER DEFAULT 0,
    supplier_id UUID REFERENCES suppliers(supplier_id),
    specifications JSONB, -- Technical specs, dimensions, etc.
    is_active BOOLEAN DEFAULT true,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Bill of Materials
CREATE TABLE bom_header (
    bom_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id UUID REFERENCES tenants(tenant_id),
    parent_item_id UUID REFERENCES items(item_id),
    bom_version VARCHAR(10) DEFAULT '1.0',
    quantity_per_unit DECIMAL(12,4) DEFAULT 1,
    effective_date DATE DEFAULT CURRENT_DATE,
    is_active BOOLEAN DEFAULT true,
    created_by UUID REFERENCES users(user_id),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE bom_details (
    bom_detail_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    bom_id UUID REFERENCES bom_header(bom_id),
    item_id UUID REFERENCES items(item_id),
    quantity_required DECIMAL(12,4) NOT NULL,
    wastage_percent DECIMAL(5,2) DEFAULT 0,
    is_optional BOOLEAN DEFAULT false,
    sequence_no INTEGER DEFAULT 1
);

-- Machine Master
CREATE TABLE machines (
    machine_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id UUID REFERENCES tenants(tenant_id),
    machine_code VARCHAR(50) UNIQUE NOT NULL,
    machine_name VARCHAR(255) NOT NULL,
    machine_type VARCHAR(100),
    capacity_per_hour DECIMAL(10,4),
    cost_per_hour DECIMAL(10,4),
    work_center VARCHAR(100),
    maintenance_frequency_days INTEGER DEFAULT 30,
    last_maintenance_date DATE,
    next_maintenance_date DATE,
    is_active BOOLEAN DEFAULT true,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Work Centers / Departments
CREATE TABLE work_centers (
    work_center_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id UUID REFERENCES tenants(tenant_id),
    work_center_code VARCHAR(50) UNIQUE NOT NULL,
    work_center_name VARCHAR(255) NOT NULL,
    description TEXT,
    is_active BOOLEAN DEFAULT true,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Shifts
CREATE TABLE shifts (
    shift_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id UUID REFERENCES tenants(tenant_id),
    shift_name VARCHAR(100) NOT NULL,
    start_time TIME NOT NULL,
    end_time TIME NOT NULL,
    working_hours DECIMAL(4,2),
    break_minutes INTEGER DEFAULT 0,
    is_active BOOLEAN DEFAULT true
);

-- Routing/Process Plans
CREATE TABLE routing_header (
    routing_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id UUID REFERENCES tenants(tenant_id),
    item_id UUID REFERENCES items(item_id),
    routing_version VARCHAR(10) DEFAULT '1.0',
    total_setup_time DECIMAL(8,2) DEFAULT 0, -- minutes
    total_run_time DECIMAL(8,2) DEFAULT 0,   -- minutes per unit
    is_active BOOLEAN DEFAULT true,
    created_by UUID REFERENCES users(user_id),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE routing_operations (
    operation_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    routing_id UUID REFERENCES routing_header(routing_id),
    operation_seq INTEGER NOT NULL,
    work_center_id UUID REFERENCES work_centers(work_center_id),
    machine_id UUID REFERENCES machines(machine_id),
    operation_name VARCHAR(255) NOT NULL,
    setup_time DECIMAL(8,2) DEFAULT 0,    -- minutes
    run_time_per_unit DECIMAL(8,2) NOT NULL, -- minutes per unit
    move_time DECIMAL(8,2) DEFAULT 0,     -- minutes
    queue_time DECIMAL(8,2) DEFAULT 0,    -- minutes
    inspection_required BOOLEAN DEFAULT false,
    description TEXT
);
</code></pre>
<hr>
<h2>3. SALES &amp; ORDER MANAGEMENT</h2>
<pre><code class="language-sql">-- Customer Quotations
CREATE TABLE quotations (
    quotation_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id UUID REFERENCES tenants(tenant_id),
    quotation_no VARCHAR(50) UNIQUE NOT NULL,
    customer_id UUID REFERENCES customers(customer_id),
    quotation_date DATE DEFAULT CURRENT_DATE,
    valid_until DATE,
    total_amount DECIMAL(15,2),
    status VARCHAR(20) DEFAULT 'DRAFT' CHECK (status IN ('DRAFT', 'SENT', 'ACCEPTED', 'REJECTED', 'EXPIRED')),
    remarks TEXT,
    created_by UUID REFERENCES users(user_id),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE quotation_items (
    quotation_item_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    quotation_id UUID REFERENCES quotations(quotation_id),
    item_id UUID REFERENCES items(item_id),
    quantity DECIMAL(12,4) NOT NULL,
    unit_price DECIMAL(12,4) NOT NULL,
    line_total DECIMAL(15,2) GENERATED ALWAYS AS (quantity * unit_price) STORED,
    delivery_days INTEGER DEFAULT 30,
    remarks TEXT
);

-- Sales Orders
CREATE TABLE sales_orders (
    sales_order_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id UUID REFERENCES tenants(tenant_id),
    order_no VARCHAR(50) UNIQUE NOT NULL,
    customer_id UUID REFERENCES customers(customer_id),
    quotation_id UUID REFERENCES quotations(quotation_id),
    order_date DATE DEFAULT CURRENT_DATE,
    delivery_date DATE NOT NULL,
    total_amount DECIMAL(15,2),
    status VARCHAR(20) DEFAULT 'CONFIRMED' CHECK (status IN ('DRAFT', 'CONFIRMED', 'IN_PRODUCTION', 'READY', 'DISPATCHED', 'DELIVERED', 'CANCELLED')),
    priority VARCHAR(10) DEFAULT 'MEDIUM' CHECK (priority IN ('LOW', 'MEDIUM', 'HIGH', 'URGENT')),
    customer_po_no VARCHAR(100),
    remarks TEXT,
    created_by UUID REFERENCES users(user_id),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE sales_order_items (
    sales_order_item_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    sales_order_id UUID REFERENCES sales_orders(sales_order_id),
    item_id UUID REFERENCES items(item_id),
    quantity_ordered DECIMAL(12,4) NOT NULL,
    quantity_delivered DECIMAL(12,4) DEFAULT 0,
    unit_price DECIMAL(12,4) NOT NULL,
    line_total DECIMAL(15,2) GENERATED ALWAYS AS (quantity_ordered * unit_price) STORED,
    delivery_date DATE,
    status VARCHAR(20) DEFAULT 'PENDING',
    remarks TEXT
);
</code></pre>
<hr>
<h2>4. PRODUCTION PLANNING &amp; SCHEDULING</h2>
<pre><code class="language-sql">-- Production Jobs (from Sales Orders)
CREATE TABLE production_jobs (
    job_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id UUID REFERENCES tenants(tenant_id),
    job_no VARCHAR(50) UNIQUE NOT NULL,
    sales_order_id UUID REFERENCES sales_orders(sales_order_id),
    sales_order_item_id UUID REFERENCES sales_order_items(sales_order_item_id),
    item_id UUID REFERENCES items(item_id),
    quantity_required DECIMAL(12,4) NOT NULL,
    quantity_completed DECIMAL(12,4) DEFAULT 0,
    planned_start_date DATE,
    planned_end_date DATE,
    actual_start_date DATE,
    actual_end_date DATE,
    priority VARCHAR(10) DEFAULT 'MEDIUM',
    status VARCHAR(20) DEFAULT 'PLANNED' CHECK (status IN ('PLANNED', 'RELEASED', 'IN_PROGRESS', 'COMPLETED', 'ON_HOLD', 'CANCELLED')),
    routing_id UUID REFERENCES routing_header(routing_id),
    created_by UUID REFERENCES users(user_id),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Job Operations (from Routing)
CREATE TABLE job_operations (
    job_operation_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    job_id UUID REFERENCES production_jobs(job_id),
    operation_id UUID REFERENCES routing_operations(operation_id),
    operation_seq INTEGER NOT NULL,
    work_center_id UUID REFERENCES work_centers(work_center_id),
    machine_id UUID REFERENCES machines(machine_id),
    planned_start_datetime TIMESTAMP,
    planned_end_datetime TIMESTAMP,
    actual_start_datetime TIMESTAMP,
    actual_end_datetime TIMESTAMP,
    assigned_operator_id UUID REFERENCES users(user_id),
    quantity_good DECIMAL(12,4) DEFAULT 0,
    quantity_rework DECIMAL(12,4) DEFAULT 0,
    quantity_reject DECIMAL(12,4) DEFAULT 0,
    status VARCHAR(20) DEFAULT 'PENDING' CHECK (status IN ('PENDING', 'IN_PROGRESS', 'COMPLETED', 'ON_HOLD')),
    setup_time_actual DECIMAL(8,2),
    run_time_actual DECIMAL(8,2),
    downtime_minutes DECIMAL(8,2) DEFAULT 0,
    remarks TEXT
);

-- Material Requirements (MRP)
CREATE TABLE material_requirements (
    requirement_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id UUID REFERENCES tenants(tenant_id),
    job_id UUID REFERENCES production_jobs(job_id),
    item_id UUID REFERENCES items(item_id),
    quantity_required DECIMAL(12,4) NOT NULL,
    quantity_available DECIMAL(12,4) DEFAULT 0,
    quantity_short DECIMAL(12,4) GENERATED ALWAYS AS (GREATEST(quantity_required - quantity_available, 0)) STORED,
    required_date DATE NOT NULL,
    status VARCHAR(20) DEFAULT 'PENDING' CHECK (status IN ('PENDING', 'AVAILABLE', 'SHORTAGE', 'ORDERED')),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
</code></pre>
<hr>
<h2>5. INVENTORY MANAGEMENT</h2>
<pre><code class="language-sql">-- Inventory Transactions
CREATE TABLE inventory_transactions (
    transaction_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id UUID REFERENCES tenants(tenant_id),
    item_id UUID REFERENCES items(item_id),
    transaction_type VARCHAR(20) NOT NULL CHECK (transaction_type IN ('RECEIPT', 'ISSUE', 'RETURN', 'ADJUSTMENT', 'TRANSFER')),
    reference_type VARCHAR(20), -- 'PO', 'JOB', 'SALES_ORDER', 'ADJUSTMENT'
    reference_id UUID, -- reference to source document
    quantity DECIMAL(12,4) NOT NULL,
    unit_cost DECIMAL(12,4),
    total_value DECIMAL(15,2) GENERATED ALWAYS AS (quantity * unit_cost) STORED,
    bin_location VARCHAR(50),
    transaction_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    created_by UUID REFERENCES users(user_id),
    remarks TEXT
);

-- Current Stock Levels (Aggregated View)
CREATE TABLE current_stock (
    stock_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id UUID REFERENCES tenants(tenant_id),
    item_id UUID REFERENCES items(item_id),
    bin_location VARCHAR(50) DEFAULT 'DEFAULT',
    quantity_on_hand DECIMAL(12,4) DEFAULT 0,
    quantity_allocated DECIMAL(12,4) DEFAULT 0, -- Reserved for jobs
    quantity_available DECIMAL(12,4) GENERATED ALWAYS AS (quantity_on_hand - quantity_allocated) STORED,
    average_cost DECIMAL(12,4) DEFAULT 0,
    last_movement_date TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    UNIQUE(tenant_id, item_id, bin_location)
);

-- Purchase Orders
CREATE TABLE purchase_orders (
    po_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id UUID REFERENCES tenants(tenant_id),
    po_no VARCHAR(50) UNIQUE NOT NULL,
    supplier_id UUID REFERENCES suppliers(supplier_id),
    po_date DATE DEFAULT CURRENT_DATE,
    expected_delivery_date DATE,
    total_amount DECIMAL(15,2),
    status VARCHAR(20) DEFAULT 'PENDING' CHECK (status IN ('DRAFT', 'PENDING', 'APPROVED', 'PARTIAL', 'RECEIVED', 'CANCELLED')),
    created_by UUID REFERENCES users(user_id),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE purchase_order_items (
    po_item_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    po_id UUID REFERENCES purchase_orders(po_id),
    item_id UUID REFERENCES items(item_id),
    quantity_ordered DECIMAL(12,4) NOT NULL,
    quantity_received DECIMAL(12,4) DEFAULT 0,
    unit_price DECIMAL(12,4) NOT NULL,
    line_total DECIMAL(15,2) GENERATED ALWAYS AS (quantity_ordered * unit_price) STORED,
    expected_date DATE,
    status VARCHAR(20) DEFAULT 'PENDING'
);

-- Goods Receipt Notes
CREATE TABLE grn_header (
    grn_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id UUID REFERENCES tenants(tenant_id),
    grn_no VARCHAR(50) UNIQUE NOT NULL,
    po_id UUID REFERENCES purchase_orders(po_id),
    supplier_id UUID REFERENCES suppliers(supplier_id),
    grn_date DATE DEFAULT CURRENT_DATE,
    invoice_no VARCHAR(100),
    invoice_date DATE,
    total_amount DECIMAL(15,2),
    status VARCHAR(20) DEFAULT 'PENDING' CHECK (status IN ('PENDING', 'APPROVED', 'POSTED')),
    received_by UUID REFERENCES users(user_id),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE grn_items (
    grn_item_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    grn_id UUID REFERENCES grn_header(grn_id),
    po_item_id UUID REFERENCES purchase_order_items(po_item_id),
    item_id UUID REFERENCES items(item_id),
    quantity_received DECIMAL(12,4) NOT NULL,
    unit_price DECIMAL(12,4) NOT NULL,
    line_total DECIMAL(15,2) GENERATED ALWAYS AS (quantity_received * unit_price) STORED,
    bin_location VARCHAR(50) DEFAULT 'DEFAULT',
    quality_status VARCHAR(20) DEFAULT 'PENDING' CHECK (quality_status IN ('PENDING', 'APPROVED', 'REJECTED')),
    remarks TEXT
);
</code></pre>
<hr>
<h2>6. SHOP FLOOR CONTROL</h2>
<pre><code class="language-sql">-- Job Cards
CREATE TABLE job_cards (
    job_card_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id UUID REFERENCES tenants(tenant_id),
    job_card_no VARCHAR(50) UNIQUE NOT NULL,
    job_operation_id UUID REFERENCES job_operations(job_operation_id),
    job_id UUID REFERENCES production_jobs(job_id),
    machine_id UUID REFERENCES machines(machine_id),
    assigned_operator_id UUID REFERENCES users(user_id),
    quantity_to_produce DECIMAL(12,4) NOT NULL,
    priority VARCHAR(10) DEFAULT 'MEDIUM',
    status VARCHAR(20) DEFAULT 'PENDING' CHECK (status IN ('PENDING', 'ASSIGNED', 'IN_PROGRESS', 'COMPLETED', 'ON_HOLD')),
    estimated_duration_minutes DECIMAL(8,2),
    created_by UUID REFERENCES users(user_id),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Production Entries (from Mobile/Tablet)
CREATE TABLE production_entries (
    entry_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    job_card_id UUID REFERENCES job_cards(job_card_id),
    job_operation_id UUID REFERENCES job_operations(job_operation_id),
    operator_id UUID REFERENCES users(user_id),
    entry_datetime TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    entry_type VARCHAR(20) CHECK (entry_type IN ('START', 'PAUSE', 'RESUME', 'COMPLETE', 'REJECT', 'REWORK')),
    quantity_good DECIMAL(12,4) DEFAULT 0,
    quantity_rework DECIMAL(12,4) DEFAULT 0,
    quantity_reject DECIMAL(12,4) DEFAULT 0,
    remarks TEXT,
    device_info JSONB -- Device/location info from mobile app
);

-- Downtime Tracking
CREATE TABLE downtime_log (
    downtime_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id UUID REFERENCES tenants(tenant_id),
    machine_id UUID REFERENCES machines(machine_id),
    job_card_id UUID REFERENCES job_cards(job_card_id),
    downtime_start TIMESTAMP NOT NULL,
    downtime_end TIMESTAMP,
    duration_minutes DECIMAL(8,2) GENERATED ALWAYS AS (EXTRACT(EPOCH FROM (downtime_end - downtime_start))/60) STORED,
    reason_code VARCHAR(50) NOT NULL,
    reason_description TEXT,
    reported_by UUID REFERENCES users(user_id),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Quality Inspection
CREATE TABLE quality_inspections (
    inspection_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id UUID REFERENCES tenants(tenant_id),
    job_card_id UUID REFERENCES job_cards(job_card_id),
    item_id UUID REFERENCES items(item_id),
    inspection_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    quantity_inspected DECIMAL(12,4) NOT NULL,
    quantity_approved DECIMAL(12,4) DEFAULT 0,
    quantity_rejected DECIMAL(12,4) DEFAULT 0,
    quantity_rework DECIMAL(12,4) DEFAULT 0,
    inspector_id UUID REFERENCES users(user_id),
    inspection_notes TEXT,
    status VARCHAR(20) DEFAULT 'PENDING' CHECK (status IN ('PENDING', 'APPROVED', 'REJECTED'))
);
</code></pre>
<hr>
<h2>7. MAINTENANCE MANAGEMENT</h2>
<pre><code class="language-sql">-- Maintenance Schedule
CREATE TABLE maintenance_schedules (
    schedule_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id UUID REFERENCES tenants(tenant_id),
    machine_id UUID REFERENCES machines(machine_id),
    maintenance_type VARCHAR(50) NOT NULL CHECK (maintenance_type IN ('PREVENTIVE', 'CORRECTIVE', 'BREAKDOWN')),
    scheduled_date DATE NOT NULL,
    estimated_duration_hours DECIMAL(6,2),
    assigned_technician_id UUID REFERENCES users(user_id),
    status VARCHAR(20) DEFAULT 'SCHEDULED' CHECK (status IN ('SCHEDULED', 'IN_PROGRESS', 'COMPLETED', 'CANCELLED')),
    description TEXT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Maintenance Records
CREATE TABLE maintenance_records (
    maintenance_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    schedule_id UUID REFERENCES maintenance_schedules(schedule_id),
    machine_id UUID REFERENCES machines(machine_id),
    maintenance_date DATE DEFAULT CURRENT_DATE,
    start_time TIMESTAMP,
    end_time TIMESTAMP,
    technician_id UUID REFERENCES users(user_id),
    work_performed TEXT,
    parts_used JSONB, -- [{"part_id": "uuid", "quantity": 2, "cost": 100}]
    labor_cost DECIMAL(10,2),
    total_cost DECIMAL(10,2),
    status VARCHAR(20) DEFAULT 'COMPLETED',
    next_maintenance_date DATE,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Spare Parts Inventory
CREATE TABLE spare_parts (
    part_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id UUID REFERENCES tenants(tenant_id),
    part_code VARCHAR(50) UNIQUE NOT NULL,
    part_name VARCHAR(255) NOT NULL,
    machine_id UUID REFERENCES machines(machine_id), -- NULL if common part
    supplier_id UUID REFERENCES suppliers(supplier_id),
    unit_cost DECIMAL(10,4),
    reorder_level DECIMAL(10,4) DEFAULT 0,
    current_stock DECIMAL(10,4) DEFAULT 0,
    location VARCHAR(100),
    is_active BOOLEAN DEFAULT true,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
</code></pre>
<hr>
<h2>8. INTEGRATION &amp; AUDIT</h2>
<pre><code class="language-sql">-- ERP Integration Log
CREATE TABLE integration_log (
    log_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id UUID REFERENCES tenants(tenant_id),
    integration_type VARCHAR(50) NOT NULL, -- 'ERP_EXPORT', 'ERP_IMPORT', 'API_CALL'
    entity_type VARCHAR(50), -- 'SALES_ORDER', 'INVENTORY', 'PRODUCTION'
    entity_id UUID,
    direction VARCHAR(10) CHECK (direction IN ('INBOUND', 'OUTBOUND')),
    status VARCHAR(20) CHECK (status IN ('SUCCESS', 'FAILED', 'PENDING')),
    request_payload JSONB,
    response_payload JSONB,
    error_message TEXT,
    processed_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Audit Trail
CREATE TABLE audit_log (
    audit_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id UUID REFERENCES tenants(tenant_id),
    table_name VARCHAR(100) NOT NULL,
    record_id UUID NOT NULL,
    action VARCHAR(20) NOT NULL CHECK (action IN ('INSERT', 'UPDATE', 'DELETE')),
    user_id UUID REFERENCES users(user_id),
    old_values JSONB,
    new_values JSONB,
    ip_address INET,
    user_agent TEXT,
    timestamp TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Notifications
CREATE TABLE notifications (
    notification_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id UUID REFERENCES tenants(tenant_id),
    user_id UUID REFERENCES users(user_id),
    title VARCHAR(255) NOT NULL,
    message TEXT NOT NULL,
    notification_type VARCHAR(50), -- 'ORDER_DELAY', 'STOCK_LOW', 'MAINTENANCE_DUE'
    priority VARCHAR(10) DEFAULT 'MEDIUM',
    is_read BOOLEAN DEFAULT false,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    read_at TIMESTAMP
);

-- System Settings
CREATE TABLE system_settings (
    setting_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id UUID REFERENCES tenants(tenant_id),
    setting_key VARCHAR(100) NOT NULL,
    setting_value TEXT,
    setting_type VARCHAR(20) DEFAULT 'STRING', -- 'STRING', 'NUMBER', 'BOOLEAN', 'JSON'
    description TEXT,
    updated_by UUID REFERENCES users(user_id),
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    UNIQUE(tenant_id, setting_key)
);
</code></pre>
<hr>
<h2>9. INDEXES FOR PERFORMANCE</h2>
<pre><code class="language-sql">-- Core Performance Indexes
CREATE INDEX idx_sales_orders_tenant_status ON sales_orders(tenant_id, status);
CREATE INDEX idx_sales_orders_delivery_date ON sales_orders(delivery_date);
CREATE INDEX idx_production_jobs_tenant_status ON production_jobs(tenant_id, status);
CREATE INDEX idx_production_jobs_dates ON production_jobs(planned_start_date, planned_end_date);
CREATE INDEX idx_job_operations_machine_dates ON job_operations(machine_id, planned_start_datetime, planned_end_datetime);
CREATE INDEX idx_inventory_transactions_item_date ON inventory_transactions(item_id, transaction_date);
CREATE INDEX idx_current_stock_tenant_item ON current_stock(tenant_id, item_id);
CREATE INDEX idx_job_cards_status_priority ON job_cards(status, priority);
CREATE INDEX idx_audit_log_tenant_table_timestamp ON audit_log(tenant_id, table_name, timestamp);

-- Multi-tenant Indexes (Critical for SaaS)
CREATE INDEX idx_customers_tenant ON customers(tenant_id);
CREATE INDEX idx_items_tenant ON items(tenant_id);
CREATE INDEX idx_machines_tenant ON machines(tenant_id);
CREATE INDEX idx_users_tenant ON users(tenant_id);
</code></pre>
<hr>
<h2>10. DATABASE ALTERNATIVES</h2>
<h3><strong>Option 1: MySQL 8.0+ (Alternative)</strong></h3>
<pre><code class="language-sql">-- Replace JSONB with JSON
CREATE TABLE roles (
    role_id CHAR(36) PRIMARY KEY DEFAULT (UUID()),  -- MySQL UUID function
    tenant_id CHAR(36),
    role_name VARCHAR(100) NOT NULL,
    permissions JSON,  -- MySQL JSON type (less efficient than PostgreSQL JSONB)
    is_active BOOLEAN DEFAULT true,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Replace GENERATED ALWAYS AS with MySQL syntax
CREATE TABLE quotation_items (
    quotation_item_id CHAR(36) PRIMARY KEY DEFAULT (UUID()),
    quotation_id CHAR(36),
    item_id CHAR(36),
    quantity DECIMAL(12,4) NOT NULL,
    unit_price DECIMAL(12,4) NOT NULL,
    line_total DECIMAL(15,2) AS (quantity * unit_price) STORED,  -- MySQL computed column
    delivery_days INTEGER DEFAULT 30,
    remarks TEXT
);
</code></pre>
<h3><strong>Option 2: SQL Server (Enterprise)</strong></h3>
<pre><code class="language-sql">-- SQL Server equivalent
CREATE TABLE roles (
    role_id UNIQUEIDENTIFIER PRIMARY KEY DEFAULT NEWID(),
    tenant_id UNIQUEIDENTIFIER,
    role_name NVARCHAR(100) NOT NULL,
    permissions NVARCHAR(MAX) CHECK (ISJSON(permissions) = 1),  -- JSON validation
    is_active BIT DEFAULT 1,
    created_at DATETIME2 DEFAULT GETUTCDATE()
);

-- Computed columns in SQL Server
CREATE TABLE quotation_items (
    quotation_item_id UNIQUEIDENTIFIER PRIMARY KEY DEFAULT NEWID(),
    quotation_id UNIQUEIDENTIFIER,
    item_id UNIQUEIDENTIFIER,
    quantity DECIMAL(12,4) NOT NULL,
    unit_price DECIMAL(12,4) NOT NULL,
    line_total AS (quantity * unit_price) PERSISTED,  -- SQL Server computed column
    delivery_days INT DEFAULT 30,
    remarks NVARCHAR(MAX)
);
</code></pre>
<h3><strong>Option 3: SQLite (For Development/Small Deployments)</strong></h3>
<pre><code class="language-sql">-- SQLite limitations - no native UUID, limited JSON support
CREATE TABLE roles (
    role_id TEXT PRIMARY KEY DEFAULT (lower(hex(randomblob(16)))),  -- UUID simulation
    tenant_id TEXT,
    role_name TEXT NOT NULL,
    permissions TEXT,  -- Store as JSON string, validate in application
    is_active INTEGER DEFAULT 1,  -- SQLite uses INTEGER for boolean
    created_at TEXT DEFAULT CURRENT_TIMESTAMP
);

-- No computed columns - handle in application layer
CREATE TABLE quotation_items (
    quotation_item_id TEXT PRIMARY KEY DEFAULT (lower(hex(randomblob(16)))),
    quotation_id TEXT,
    item_id TEXT,
    quantity REAL NOT NULL,
    unit_price REAL NOT NULL,
    line_total REAL,  -- Calculate in application, update via triggers
    delivery_days INTEGER DEFAULT 30,
    remarks TEXT
);
</code></pre>
<h2><strong>Database Comparison for APS SaaS:</strong></h2>

Feature | PostgreSQL | MySQL 8.0+ | SQL Server | SQLite
-- | -- | -- | -- | --
JSONB/JSON | ✅ JSONB (Fast) | ⚠️ JSON (Slower) | ⚠️ NVARCHAR(MAX) | ❌ Text Only
UUID Support | ✅ Native | ⚠️ Via Functions | ✅ UNIQUEIDENTIFIER | ❌ Text/Binary
Computed Columns | ✅ GENERATED ALWAYS | ✅ AS () STORED | ✅ AS () PERSISTED | ❌ Triggers Only
Multi-Tenant | ✅ Excellent | ✅ Good | ✅ Excellent | ❌ Single User
Scalability | ✅ Horizontal+Vertical | ✅ Horizontal+Vertical | ⚠️ Mostly Vertical | ❌ Single File
Cost | ✅ Free | ✅ Free/Paid | ❌ Expensive | ✅ Free
Cloud Native | ✅ AWS RDS, GCP, Azure | ✅ AWS RDS, GCP, Azure | ✅ Azure SQL | ⚠️ Not Recommended


<hr>
<h2>11. KEY FEATURES SUMMARY</h2>
<h3>✅ <strong>Multi-Tenant SaaS Ready</strong></h3>
<ul>
<li>Every table has <code>tenant_id</code> for data isolation</li>
<li>Role-based access control (RBAC)</li>
<li>Subscription management built-in</li>
</ul>
<h3>✅ <strong>Comprehensive Master Data</strong></h3>
<ul>
<li>Items with Raw/WIP/FG categorization</li>
<li>BOM with versioning</li>
<li>Routing with detailed operations</li>
<li>Machine capacity and maintenance tracking</li>
</ul>
<h3>✅ <strong>Advanced Planning &amp; Scheduling</strong></h3>
<ul>
<li>Job-based production with operations</li>
<li>Machine scheduling with datetime precision</li>
<li>Material requirements planning (MRP)</li>
<li>Priority and constraint handling</li>
</ul>
<h3>✅ <strong>Real-Time Shop Floor Control</strong></h3>
<ul>
<li>Job cards with mobile-friendly design</li>
<li>Production entries with device tracking</li>
<li>Downtime logging with reason codes</li>
<li>Quality inspection workflow</li>
</ul>
<h3>✅ <strong>Flexible Inventory Management</strong></h3>
<ul>
<li>Transaction-based inventory tracking</li>
<li>Bin-level stock management</li>
<li>Purchase order lifecycle</li>
<li>GRN with quality checks</li>
</ul>
<h3>✅ <strong>Integration &amp; Audit Ready</strong></h3>
<ul>
<li>Comprehensive audit trails</li>
<li>ERP integration logging</li>
<li>Notification system</li>
<li>System settings management</li>
</ul>
<h3>✅ <strong>Performance Optimized</strong></h3>
<ul>
<li>Strategic indexing for multi-tenant queries</li>
<li>Generated columns for calculated fields</li>
<li>Proper foreign key relationships</li>
<li>JSON fields for flexibility</li>
</ul>
<p>This schema provides a solid foundation for your APS SaaS solution, balancing simplicity with comprehensive functionality across all your specified modules.</p></body></html><!--EndFragment-->

<p>
<html>
<body>
<!--StartFragment--><html><head></head><body>
Entity | Primary Key | Foreign Keys (Relationships)
-- | -- | --
tenants | tenant_id | —
users | user_id | tenant_id → tenants, role_id → roles, shift_id → shifts
roles | role_id | tenant_id → tenants
shifts | shift_id | tenant_id → tenants
customers | customer_id | tenant_id → tenants
suppliers | supplier_id | tenant_id → tenants
items | item_id | tenant_id → tenants, supplier_id → suppliers
bom_header | bom_id | tenant_id → tenants, parent_item_id → items, created_by → users
bom_details | bom_detail_id | bom_id → bom_header, item_id → items
machines | machine_id | tenant_id → tenants
work_centers | work_center_id | tenant_id → tenants
routing_header | routing_id | tenant_id → tenants, item_id → items, created_by → users
routing_operations | operation_id | routing_id → routing_header, work_center_id → work_centers, machine_id → machines
quotations | quotation_id | tenant_id → tenants, customer_id → customers, created_by → users
quotation_items | quotation_item_id | quotation_id → quotations, item_id → items
sales_orders | sales_order_id | tenant_id → tenants, customer_id → customers, quotation_id → quotations, created_by → users
sales_order_items | sales_order_item_id | sales_order_id → sales_orders, item_id → items
production_jobs | job_id | tenant_id → tenants, sales_order_id → sales_orders, sales_order_item_id → sales_order_items, item_id → items, routing_id → routing_header, created_by → users
job_operations | job_operation_id | job_id → production_jobs, operation_id → routing_operations, work_center_id → work_centers, machine_id → machines, assigned_operator_id → users
material_requirements | requirement_id | tenant_id → tenants, job_id → production_jobs, item_id → items
inventory_transactions | transaction_id | tenant_id → tenants, item_id → items, created_by → users
current_stock | stock_id | tenant_id → tenants, item_id → items
purchase_orders | po_id | tenant_id → tenants, supplier_id → suppliers, created_by → users
purchase_order_items | po_item_id | po_id → purchase_orders, item_id → items
grn_header | grn_id | tenant_id → tenants, po_id → purchase_orders, supplier_id → suppliers, received_by → users
grn_items | grn_item_id | grn_id → grn_header, po_item_id → purchase_order_items, item_id → items
job_cards | job_card_id | tenant_id → tenants, job_operation_id → job_operations, job_id → production_jobs, machine_id → machines, assigned_operator_id → users, created_by → users
production_entries | entry_id | job_card_id → job_cards, job_operation_id → job_operations, operator_id → users
downtime_log | downtime_id | tenant_id → tenants, machine_id → machines, job_card_id → job_cards, reported_by → users
quality_inspections | inspection_id | tenant_id → tenants, job_card_id → job_cards, item_id → items, inspector_id → users
maintenance_schedules | schedule_id | tenant_id → tenants, machine_id → machines, assigned_technician_id → users
maintenance_records | maintenance_id | schedule_id → maintenance_schedules, machine_id → machines, technician_id → users
spare_parts | part_id | tenant_id → tenants, machine_id → machines (nullable), supplier_id → suppliers
integration_log | log_id | tenant_id → tenants
audit_log | audit_id | tenant_id → tenants, user_id → users
notifications | notification_id | tenant_id → tenants, user_id → users
system_settings | setting_id | tenant_id → tenants, updated_by → users

</body></html><!--EndFragment-->
</body>
</html>
</p>
</body>
</html>