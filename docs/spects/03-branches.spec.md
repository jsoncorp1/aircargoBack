# Branches Module — API Spec
> Aircargo SDD — Module 03

---

## POST /branches

```yaml
description: Creates a new branch
access: private
roles: SUPER_ADMIN

request:
  headers:
    Authorization: Bearer <token>
  body:
    name: string          — required
    address: string       — required
    city: string          — required
    phone: string         — required

responses:
  201:
    id: string
    name: string
    address: string
    city: string
    phone: string
    isActive: boolean
    createdAt: Date
    createdBy: string

  400:
    error: "validation error"
    message: string[]

  403:
    error: "forbidden — insufficient permissions"

business rules:
  - solo SUPER_ADMIN puede crear branches
  - pueden existir múltiples branches en la misma ciudad
  - isActive es true por defecto al crear
  - createdBy se registra con el username del usuario autenticado
```

---

## GET /branches

```yaml
description: Returns paginated list of all branches
access: private
roles: SUPER_ADMIN, ADMIN, JEFE_OP, SECRETARIA, CONDUCTOR

request:
  headers:
    Authorization: Bearer <token>
  query:
    page: number          — optional, default 1
    limit: number         — optional, default 10
    city: string          — optional, filter by city
    isActive: boolean     — optional, filter by status
    search: string        — optional, search by name, city

responses:
  200:
    data:
      - id: string
        name: string
        address: string
        city: string
        phone: string
        isActive: boolean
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
  - JEFE_OP, SECRETARIA y CONDUCTOR solo pueden ver su propia branch
  - SUPER_ADMIN y ADMIN pueden ver todas las branches
  - la búsqueda por search es case insensitive
```

---

## GET /branches/:id

```yaml
description: Returns a single branch by id
access: private
roles: SUPER_ADMIN, ADMIN, JEFE_OP, SECRETARIA, CONDUCTOR

request:
  headers:
    Authorization: Bearer <token>
  params:
    id: string — required, UUID

responses:
  200:
    id: string
    name: string
    address: string
    city: string
    phone: string
    isActive: boolean
    staff:
      - id: string
        username: string
        firstName: string
        lastName: string
        role: Role
        isActive: boolean
    createdAt: Date
    createdBy: string

  403:
    error: "forbidden — insufficient permissions"

  404:
    error: "branch not found"

business rules:
  - excluye registros con createdBy = 'system'
  - JEFE_OP, SECRETARIA y CONDUCTOR solo pueden ver su propia branch
  - si intentan ver otra branch retorna 403
  - el listado de staff excluye usuarios con createdBy = 'system'
```

---

## PATCH /branches/:id

```yaml
description: Updates an existing branch
access: private
roles: SUPER_ADMIN

request:
  headers:
    Authorization: Bearer <token>
  params:
    id: string — required, UUID
  body:
    name: string          — optional
    address: string       — optional
    city: string          — optional
    phone: string         — optional
    isActive: boolean     — optional

responses:
  200:
    id: string
    name: string
    address: string
    city: string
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
    error: "branch not found"

business rules:
  - solo SUPER_ADMIN puede editar branches
  - no se puede editar una branch con createdBy = 'system'
  - si se desactiva una branch isActive = false el personal
    asignado a ella no se desactiva automáticamente
  - updatedBy se registra con el username del usuario autenticado
```

---

## DELETE /branches/:id

```yaml
description: Soft deletes a branch
access: private
roles: SUPER_ADMIN

request:
  headers:
    Authorization: Bearer <token>
  params:
    id: string — required, UUID

responses:
  200:
    message: "branch deleted successfully"

  403:
    error: "forbidden — insufficient permissions"

  404:
    error: "branch not found"

  409:
    error: "branch has active staff assigned"

business rules:
  - solo SUPER_ADMIN puede eliminar branches
  - es un soft delete, se registra deletedAt y deletedBy
  - no se puede eliminar una branch con createdBy = 'system'
  - no se puede eliminar una branch que tenga personal activo asignado
  - deletedBy se registra con el username del usuario autenticado
```
