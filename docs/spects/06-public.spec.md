# Public Module — API Spec
> Aircargo SDD — Module 06

---

## GET /

```yaml
description: Returns all active services for the public landing page
access: public
roles: none

responses:
  200:
    data:
      - id: string
        title: string
        description: string
        image: string
        isActive: boolean

business rules:
  - no requiere autenticación
  - solo retorna services con isActive = true
  - excluye registros con createdBy = 'system'
```

---

## POST /information-requests

```yaml
description: Creates a new information request from the landing page
access: public
roles: none

request:
  body:
    name: string          — required
    phone: string         — required
    query: string         — required

responses:
  201:
    id: string
    name: string
    phone: string
    query: string
    attended: boolean     # false by default
    createdAt: Date

  400:
    error: "validation error"
    message: string[]

business rules:
  - no requiere autenticación
  - attended es false por defecto al crear
  - createdBy se registra como 'anonymous'
```

---

## GET /information-requests

```yaml
description: Returns paginated list of information requests
access: private
roles: SUPER_ADMIN, ADMIN

request:
  headers:
    Authorization: Bearer <token>
  query:
    page: number          — optional, default 1
    limit: number         — optional, default 10
    attended: boolean     — optional, filter by attended status
    search: string        — optional, search by name, phone

responses:
  200:
    data:
      - id: string
        name: string
        phone: string
        query: string
        attended: boolean
        createdAt: Date
    meta:
      page: number
      limit: number
      total: number
      totalPages: number

  403:
    error: "forbidden — insufficient permissions"

business rules:
  - solo SUPER_ADMIN y ADMIN pueden ver las solicitudes
  - la búsqueda por search es case insensitive
  - excluye registros con createdBy = 'system'
```

---

## PATCH /information-requests/:id/attend

```yaml
description: Marks an information request as attended
access: private
roles: SUPER_ADMIN, ADMIN

request:
  headers:
    Authorization: Bearer <token>
  params:
    id: string — required, UUID

responses:
  200:
    id: string
    name: string
    phone: string
    query: string
    attended: boolean     # true
    updatedAt: Date
    updatedBy: string

  403:
    error: "forbidden — insufficient permissions"

  404:
    error: "information request not found"

  409:
    error: "information request already attended"

business rules:
  - solo SUPER_ADMIN y ADMIN pueden marcar como atendida
  - no se puede marcar como atendida una solicitud ya atendida
  - updatedBy se registra con el username del usuario autenticado
```

---

## POST /services

```yaml
description: Creates a new service for the landing page
access: private
roles: SUPER_ADMIN, ADMIN

request:
  headers:
    Authorization: Bearer <token>
  body:
    title: string         — required
    description: string   — required
    image: string         — required, URL or path

responses:
  201:
    id: string
    title: string
    description: string
    image: string
    isActive: boolean
    createdAt: Date
    createdBy: string

  400:
    error: "validation error"
    message: string[]

  403:
    error: "forbidden — insufficient permissions"

business rules:
  - SUPER_ADMIN y ADMIN pueden crear services
  - isActive es true por defecto al crear
  - createdBy se registra con el username del usuario autenticado
```

---

## GET /services

```yaml
description: Returns paginated list of all services
access: private
roles: SUPER_ADMIN, ADMIN

request:
  headers:
    Authorization: Bearer <token>
  query:
    page: number          — optional, default 1
    limit: number         — optional, default 10
    isActive: boolean     — optional, filter by status
    search: string        — optional, search by title

responses:
  200:
    data:
      - id: string
        title: string
        description: string
        image: string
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
  - la búsqueda por search es case insensitive
```

---

## GET /services/:id

```yaml
description: Returns a single service by id
access: private
roles: SUPER_ADMIN, ADMIN

request:
  headers:
    Authorization: Bearer <token>
  params:
    id: string — required, UUID

responses:
  200:
    id: string
    title: string
    description: string
    image: string
    isActive: boolean
    createdAt: Date
    createdBy: string

  403:
    error: "forbidden — insufficient permissions"

  404:
    error: "service not found"

business rules:
  - excluye registros con createdBy = 'system'
  - SUPER_ADMIN y ADMIN pueden ver cualquier service
```

---

## PATCH /services/:id

```yaml
description: Updates an existing service
access: private
roles: SUPER_ADMIN, ADMIN

request:
  headers:
    Authorization: Bearer <token>
  params:
    id: string — required, UUID
  body:
    title: string         — optional
    description: string   — optional
    image: string         — optional
    isActive: boolean     — optional

responses:
  200:
    id: string
    title: string
    description: string
    image: string
    isActive: boolean
    updatedAt: Date
    updatedBy: string

  400:
    error: "validation error"
    message: string[]

  403:
    error: "forbidden — insufficient permissions"

  404:
    error: "service not found"

business rules:
  - SUPER_ADMIN y ADMIN pueden editar services
  - no se puede editar un service con createdBy = 'system'
  - updatedBy se registra con el username del usuario autenticado
```

---

## DELETE /services/:id

```yaml
description: Soft deletes a service
access: private
roles: SUPER_ADMIN, ADMIN

request:
  headers:
    Authorization: Bearer <token>
  params:
    id: string — required, UUID

responses:
  200:
    message: "service deleted successfully"

  403:
    error: "forbidden — insufficient permissions"

  404:
    error: "service not found"

business rules:
  - SUPER_ADMIN y ADMIN pueden eliminar services
  - es un soft delete, se registra deletedAt y deletedBy
  - no se puede eliminar un service con createdBy = 'system'
  - deletedBy se registra con el username del usuario autenticado
```
