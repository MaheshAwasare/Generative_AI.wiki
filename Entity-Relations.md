## APS Database Entities and Relationships

| **Entity**                  | **Primary Key**        | **Foreign Keys / Relationships**                                                                 |
|----------------------------|------------------------|--------------------------------------------------------------------------------------------------|
| **tenants**                | tenant_id              | —                                                                                                |
| **users**                  | user_id                | tenant_id → tenants, role_id → roles, shift_id → shifts                                         |
| **roles**                  | role_id                | tenant_id → tenants                                                                              |
| **shifts**                 | shift_id               | tenant_id → tenants                                                                              |
| **customers**              | customer_id            | tenant_id → tenants                                                                              |
| **suppliers**              | supplier_id            | tenant_id → tenants                                                                              |
| **items**                  | item_id                | tenant_id → tenants, supplier_id → suppliers                                                     |
| **bom_header**             | bom_id                 | tenant_id → tenants, parent_item_id → items, created_by → users                                  |
| **bom_details**            | bom_detail_id          | bom_id → bom_header, item_id → items                                                            |
| **machines**               | machine_id             | tenant_id → tenants                                                                              |
| **work_centers**           | work_center_id         | tenant_id → tenants                                                                              |
| **routing_header**         | routing_id             | tenant_id → tenants, item_id → items, created_by → users                                        |
| **routing_operations**     | operation_id           | routing_id → routing_header, work_center_id → work_centers, machine_id → machines              |
| **quotations**             | quotation_id           | tenant_id → tenants, customer_id → customers, created_by → users                                |
| **quotation_items**        | quotation_item_id      | quotation_id → quotations, item_id → items                                                      |
| **sales_orders**           | sales_order_id         | tenant_id → tenants, customer_id → customers, quotation_id → quotations, created_by → users     |
| **sales_order_items**      | sales_order_item_id    | sales_order_id → sales_orders, item_id → items                                                 |
| **production_jobs**        | job_id                 | tenant_id → tenants, sales_order_id → sales_orders, sales_order_item_id → sales_order_items, item_id → items, routing_id → routing_header, created_by → users |
| **job_operations**         | job_operation_id       | job_id → production_jobs, operation_id → routing_operations, work_center_id → work_centers, machine_id → machines, assigned_operator_id → users |
| **material_requirements**  | requirement_id         | tenant_id → tenants, job_id → production_jobs, item_id → items                                  |
| **inventory_transactions** | transaction_id         | tenant_id → tenants, item_id → items, created_by → users                                        |
| **current_stock**          | stock_id               | tenant_id → tenants, item_id → items                                                            |
| **purchase_orders**        | po_id                  | tenant_id → tenants, supplier_id → suppliers, created_by → users                                 |
| **purchase_order_items**   | po_item_id             | po_id → purchase_orders, item_id → items                                                         |
| **grn_header**             | grn_id                 | tenant_id → tenants, po_id → purchase_orders, supplier_id → suppliers, received_by → users      |
| **grn_items**              | grn_item_id            | grn_id → grn_header, po_item_id → purchase_order_items, item_id → items                         |
| **job_cards**              | job_card_id            | tenant_id → tenants, job_operation_id → job_operations, job_id → production_jobs, machine_id → machines, assigned_operator_id → users, created_by → users |
| **production_entries**     | entry_id               | job_card_id → job_cards, job_operation_id → job_operations, operator_id → users                 |
| **downtime_log**           | downtime_id            | tenant_id → tenants, machine_id → machines, job_card_id → job_cards, reported_by → users        |
| **quality_inspections**    | inspection_id          | tenant_id → tenants, job_card_id → job_cards, item_id → items, inspector_id → users             |
| **maintenance_schedules**  | schedule_id            | tenant_id → tenants, machine_id → machines, assigned_technician_id → users                      |
| **maintenance_records**    | maintenance_id         | schedule_id → maintenance_schedules, machine_id → machines, technician_id → users               |
| **spare_parts**            | part_id                | tenant_id → tenants, machine_id → machines (nullable), supplier_id → suppliers                  |
| **integration_log**        | log_id                 | tenant_id → tenants                                                                              |
| **audit_log**              | audit_id               | tenant_id → tenants, user_id → users                                                             |
| **notifications**          | notification_id        | tenant_id → tenants, user_id → users                                                             |
| **system_settings**        | setting_id             | tenant_id → tenants, updated_by → users                                                          |

### Key Relationship Highlights

- **Multi‑Tenant Foundation**: Most tables reference `tenant_id → tenants`.
- **User Management**: Users link to roles and shifts.
- **Manufacturing Flow**: Items → BOM → Routing → Jobs → Job Operations → Job Cards → Entries.
- **Order Lifecycle**: Customers → Quotations → Sales Orders → Production Jobs.
- **Inventory Cycle**: Purchase Orders → GRN → Inventory Transactions → Stock.
- **Shop Floor & Maintenance**: Machines connect with downtime, job cards, inspections, and maintenance schedules.

