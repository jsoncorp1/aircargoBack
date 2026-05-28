# Base Entities & Enums — Spec
> Aircargo SDD — Module 00

---

## BaseEntity

```typescript
abstract class BaseEntity {
  id: string          // UUID v4, auto-generated

  createdAt: Date
  updatedAt: Date
  deletedAt: Date     // soft delete — nullable

  createdBy: string   // username of user who created the record
  updatedBy: string   // username of user who last updated the record
  deletedBy: string   // username of user who deleted the record — nullable
}
```

### Rules
- Every entity in the system extends BaseEntity
- No entity is physically deleted — all deletions are soft deletes via deletedAt
- createdBy, updatedBy, deletedBy store the username as plain string, not a FK
- Records created by seeding have createdBy = 'system'
- Records with createdBy = 'system' are excluded from all GET listing endpoints
- Records with createdBy = 'system' cannot be edited or deleted via any endpoint
- Records with createdBy = 'system' CAN authenticate (SuperAdmin case)

---

## Enums

```typescript
enum Role {
  SUPER_ADMIN  = 'super_admin',
  ADMIN        = 'admin',
  JEFE_OP      = 'jefe_operativo',
  SECRETARIA   = 'secretaria',
  CONDUCTOR    = 'conductor',
  PROVEEDOR    = 'proveedor'
}

enum Department {
  LA_PAZ        = 'la_paz',
  SANTA_CRUZ    = 'santa_cruz',
  COCHABAMBA    = 'cochabamba',
  ORURO         = 'oruro',
  POTOSI        = 'potosi',
  CHUQUISACA    = 'chuquisaca',
  TARIJA        = 'tarija',
  BENI          = 'beni',
  PANDO         = 'pando'
}

enum ShipmentType {
  DIRECT        = 'direct',       // tipo 1 — free description, no stock
  FROM_STOCK    = 'from_stock'    // tipo 2 — from pre-delivered product stock
}

enum ShipmentModality {
  EXPRESS       = 'express',
  NORMAL        = 'normal'
}

enum ShipmentStatus {
  CREATED               = 'created',
  AT_CENTRAL_BRANCH     = 'at_central_branch',
  IN_PARCEL             = 'in_parcel',
  IN_TRANSIT            = 'in_transit',
  AT_DESTINATION_BRANCH = 'at_destination_branch',
  ASSIGNED_TO_DRIVER    = 'assigned_to_driver',
  DELIVERED             = 'delivered'
}

enum TransportType {
  AIR     = 'air',
  GROUND  = 'ground',
  TRAIN   = 'train'
}

enum BatchStatus {
  OPEN        = 'open',
  DISPATCHED  = 'dispatched',
  RECEIVED    = 'received',
  PARTIAL     = 'partial'
}

enum ShipmentReceptionStatus {
  PENDING             = 'pending',
  RECEIVED            = 'received',
  PARTIALLY_RECEIVED  = 'partially_received',
  LOST                = 'lost'
}
```

---

## Entity Map

```
BaseEntity
    ├── User
    ├── Branch
    ├── Supplier
    ├── Product
    ├── Service
    ├── InformationRequest
    ├── Shipment
    │     └── ShipmentDetail
    └── Batch
```

---

## Entity Relationships

```yaml
User → Branch:
  type: many-to-one
  nullable: true
  applies to: JEFE_OP, SECRETARIA, CONDUCTOR

User → Supplier:
  type: many-to-one
  nullable: true
  applies to: PROVEEDOR

Supplier → Product:
  type: one-to-many
  each product belongs to one supplier
  products are not shared between suppliers

Supplier → Shipment:
  type: one-to-many
  each shipment is created by one supplier

Shipment → ShipmentDetail:
  type: one-to-many
  nullable: only exists for ShipmentType.FROM_STOCK

ShipmentDetail → Product:
  type: many-to-one
  quantity is validated against product stock at creation

Shipment → Batch:
  type: many-to-one
  nullable: only when shipment passes through inter-branch dispatch

Batch → User (dispatcher):
  type: many-to-one
  dispatcher is JEFE_OP or SECRETARIA of central branch
```

---

## Shipment Status Flow

```
CREATED
  └─→ AT_CENTRAL_BRANCH
        ├─→ (same department) ──────────────────→ ASSIGNED_TO_DRIVER
        └─→ (different department)
              └─→ IN_PARCEL
                    └─→ IN_TRANSIT
                          └─→ AT_DESTINATION_BRANCH
                                └─→ ASSIGNED_TO_DRIVER
                                      └─→ DELIVERED
```

---

## Database Seeding

```yaml
superadmin seed:
  username: defined in .env — SEED_SUPER_ADMIN_USERNAME
  email: defined in .env — SEED_SUPER_ADMIN_EMAIL
  password: defined in .env — SEED_SUPER_ADMIN_PASSWORD (hashed)
  role: SUPER_ADMIN
  isActive: true
  createdBy: 'system'
  branch: null
  supplier: null

visibility rules:
  - the seeded SuperAdmin does NOT appear in any user listing
  - the seeded SuperAdmin CAN login normally
  - the seeded SuperAdmin CANNOT be edited or deleted via API
```
