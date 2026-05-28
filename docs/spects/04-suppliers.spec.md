# Suppliers Module — API Spec
> Aircargo SDD — Module 04

---

## POST /suppliers

```yaml
description: Creates a new supplier
access: private
roles: SUPER_ADMIN, ADMIN

request:
  headers:
    Authorization: Bearer <token>
  body:
    businessName: string  — required
    nit: string           — required, unique
    address: string       — required
    phone: string         — required

responses:
  201:
    id: string
    businessName: string
    nit: string
    address: string
    phone: string
    isActive: boolean
    createdAt: Date
    createdBy: string

  400:
    error: "validation error"
    message: string[]

  403:
    error: "forbidden — insufficient permissions"

  409:
    error: "nit already exists"

business rules:
  - SUPER_ADMIN y ADMIN pueden crear suppliers
  - nit debe ser único en el sistema
  - isActive es true por defecto al crear
  - createdBy se registra con el username del usuario autenticado
```

---

## GET /suppliers

```yaml
description: Returns paginated list of all suppliers
access: private
roles: SUPER_ADMIN, ADMIN

request:
  headers:
    Authorization: Bearer <token>
  query:
    page: number          — optional, default 1
    limit: number         — optional, default 10
    isActive: boolean     — optional, filter by status
    search: string        — optional, search by businessName, nit

responses:
  200:
    data:
      - id: string
        businessName: string
        nit: string
        address: string
        phone: string
        isActive: boolean
        totalUsers: number
        totalProducts: number
        createdAt: Date
        createdBy: string
    meta:
      page: number
      limit: number
      total: number
      totalPages: number

  403:
    error: "forbidden — insufficient permissions"

business rules:
  - excluye registros con createdBy = 'system'
  - solo SUPER_ADMIN y ADMIN pueden listar suppliers
  - la búsqueda por search es case insensitive
  - totalUsers cuenta solo usuarios activos del supplier
  - totalProducts cuenta solo productos activos del supplier
```

---

## GET /suppliers/:id

```yaml
description: Returns a single supplier by id
access: private
roles: SUPER_ADMIN, ADMIN, PROVEEDOR

request:
  headers:
    Authorization: Bearer <token>
  params:
    id: string — required, UUID

responses:
  200:
    id: string
    businessName: string
    nit: string
    address: string
    phone: string
    isActive: boolean
    users:
      - id: string
        username: string
        firstName: string
        lastName: string
        isActive: boolean
    products:
      - id: string
        name: string
        description: string
        stock: number
        isActive: boolean
    createdAt: Date
    createdBy: string

  403:
    error: "forbidden — insufficient permissions"

  404:
    error: "supplier not found"

business rules:
  - excluye registros con createdBy = 'system'
  - SUPER_ADMIN y ADMIN pueden ver cualquier supplier
  - PROVEEDOR solo puede ver el supplier al que pertenece
  - si PROVEEDOR intenta ver otro supplier retorna 403
  - el listado de users excluye usuarios con createdBy = 'system'
  - el listado de products excluye productos con createdBy = 'system'
```

---

## PATCH /suppliers/:id

```yaml
description: Updates an existing supplier
access: private
roles: SUPER_ADMIN, ADMIN

request:
  headers:
    Authorization: Bearer <token>
  params:
    id: string — required, UUID
  body:
    businessName: string  — optional
    nit: string           — optional, unique
    address: string       — optional
    phone: string         — optional
    isActive: boolean     — optional

responses:
  200:
    id: string
    businessName: string
    nit: string
    address: string
    phone: string
    isActive: boolean
    updatedAt: Date
    updatedBy: string

  400:
    error: "validation error"
    message: string[]

  403:
    error: "forbidden — insufficient permissions"

  404:
    error: "supplier not found"

  409:
    error: "nit already exists"

business rules:
  - SUPER_ADMIN y ADMIN pueden editar suppliers
  - no se puede editar un supplier con createdBy = 'system'
  - si se cambia el nit debe ser único en el sistema
  - si se desactiva un supplier isActive = false sus usuarios
    no se desactivan automáticamente
  - updatedBy se registra con el username del usuario autenticado
```

---

## DELETE /suppliers/:id

```yaml
description: Soft deletes a supplier
access: private
roles: SUPER_ADMIN, ADMIN

request:
  headers:
    Authorization: Bearer <token>
  params:
    id: string — required, UUID

responses:
  200:
    message: "supplier deleted successfully"

  403:
    error: "forbidden — insufficient permissions"

  404:
    error: "supplier not found"

  409:
    error: "supplier has active users assigned"

business rules:
  - SUPER_ADMIN y ADMIN pueden eliminar suppliers
  - es un soft delete, se registra deletedAt y deletedBy
  - no se puede eliminar un supplier con createdBy = 'system'
  - no se puede eliminar un supplier que tenga usuarios activos asignados
  - deletedBy se registra con el username del usuario autenticado
```
