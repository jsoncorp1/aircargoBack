# Users Module — API Spec
> Aircargo SDD — Module 02

---

## POST /users

```yaml
description: Creates a new user in the system
access: private
roles: SUPER_ADMIN, ADMIN

request:
  headers:
    Authorization: Bearer <token>
  body:
    username: string      — required, unique
    email: string         — required, unique, valid email format
    password: string      — required, min 8 chars
    firstName: string     — required
    lastName: string      — required
    phone: string         — required
    role: Role            — required
    branchId: string      — required if role is JEFE_OP, SECRETARIA, CONDUCTOR
    supplierId: string    — required if role is PROVEEDOR

responses:
  201:
    id: string
    username: string
    email: string
    firstName: string
    lastName: string
    phone: string
    role: Role
    isActive: boolean
    branch:
      id: string
      name: string
      city: string
    supplier:
      id: string
      businessName: string
    createdAt: Date
    createdBy: string

  400:
    error: "validation error"
    message: string[]

  403:
    error: "forbidden — insufficient permissions"

  404:
    error: "branch not found"

  404:
    error: "supplier not found"

  409:
    error: "username already exists"

  409:
    error: "email already exists"

business rules:
  - SUPER_ADMIN puede crear usuarios de cualquier rol
  - ADMIN puede crear usuarios de roles JEFE_OP, SECRETARIA, CONDUCTOR y PROVEEDOR
  - ADMIN no puede crear usuarios de rol SUPER_ADMIN ni ADMIN
  - si el rol es JEFE_OP, SECRETARIA o CONDUCTOR el branchId es obligatorio
  - si el rol es PROVEEDOR el supplierId es obligatorio
  - si el rol es SUPER_ADMIN o ADMIN no se asigna branch ni supplier
  - el branchId debe existir y estar activo
  - el supplierId debe existir y estar activo
  - username debe ser único en el sistema
  - email debe ser único en el sistema
  - la contraseña se hashea antes de guardar
  - createdBy se registra con el username del usuario autenticado
```

---

## GET /users

```yaml
description: Returns paginated list of all users
access: private
roles: SUPER_ADMIN, ADMIN

request:
  headers:
    Authorization: Bearer <token>
  query:
    page: number          — optional, default 1
    limit: number         — optional, default 10
    role: Role            — optional, filter by role
    isActive: boolean     — optional, filter by status
    search: string        — optional, search by username, firstName, lastName

responses:
  200:
    data:
      - id: string
        username: string
        email: string
        firstName: string
        lastName: string
        phone: string
        role: Role
        isActive: boolean
        branch:
          id: string
          name: string
          city: string
        supplier:
          id: string
          businessName: string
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
  - excluye usuarios con createdBy = 'system'
  - ADMIN no puede ver usuarios de rol SUPER_ADMIN
  - si se filtra por role SUPER_ADMIN y el solicitante es ADMIN retorna 403
  - la búsqueda por search es case insensitive
```

---

## GET /users/:id

```yaml
description: Returns a single user by id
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
    username: string
    email: string
    firstName: string
    lastName: string
    phone: string
    role: Role
    isActive: boolean
    branch:
      id: string
      name: string
      city: string
    supplier:
      id: string
      businessName: string
    createdAt: Date
    createdBy: string

  403:
    error: "forbidden — insufficient permissions"

  404:
    error: "user not found"

business rules:
  - excluye usuarios con createdBy = 'system'
  - ADMIN no puede ver usuarios de rol SUPER_ADMIN
```

---

## GET /users/me

```yaml
description: Returns the authenticated user's own profile
access: private
roles: all

request:
  headers:
    Authorization: Bearer <token>

responses:
  200:
    id: string
    username: string
    email: string
    firstName: string
    lastName: string
    phone: string
    role: Role
    isActive: boolean
    branch:
      id: string
      name: string
      city: string
    supplier:
      id: string
      businessName: string
    createdAt: Date

  401:
    error: "unauthorized"
```

---

## PATCH /users/:id

```yaml
description: Updates an existing user
access: private
roles: SUPER_ADMIN, ADMIN

request:
  headers:
    Authorization: Bearer <token>
  params:
    id: string — required, UUID
  body:
    email: string         — optional, unique
    firstName: string     — optional
    lastName: string      — optional
    phone: string         — optional
    role: Role            — optional
    isActive: boolean     — optional
    branchId: string      — optional
    supplierId: string    — optional

responses:
  200:
    id: string
    username: string
    email: string
    firstName: string
    lastName: string
    phone: string
    role: Role
    isActive: boolean
    branch:
      id: string
      name: string
      city: string
    supplier:
      id: string
      businessName: string
    updatedAt: Date
    updatedBy: string

  400:
    error: "validation error"
    message: string[]

  403:
    error: "forbidden — insufficient permissions"

  404:
    error: "user not found"

  409:
    error: "email already exists"

business rules:
  - username no es editable
  - password no se actualiza por este endpoint
  - ADMIN no puede editar usuarios de rol SUPER_ADMIN ni ADMIN
  - ADMIN no puede cambiar el rol de un usuario a SUPER_ADMIN ni ADMIN
  - no se puede editar un usuario con createdBy = 'system'
  - si se cambia el rol a JEFE_OP, SECRETARIA o CONDUCTOR el branchId es obligatorio
  - si se cambia el rol a PROVEEDOR el supplierId es obligatorio
  - si se cambia el rol a SUPER_ADMIN o ADMIN se limpia branchId y supplierId
  - updatedBy se registra con el username del usuario autenticado
```

---

## DELETE /users/:id

```yaml
description: Soft deletes a user
access: private
roles: SUPER_ADMIN, ADMIN

request:
  headers:
    Authorization: Bearer <token>
  params:
    id: string — required, UUID

responses:
  200:
    message: "user deleted successfully"

  403:
    error: "forbidden — insufficient permissions"

  404:
    error: "user not found"

business rules:
  - es un soft delete, se registra deletedAt y deletedBy
  - ADMIN no puede eliminar usuarios de rol SUPER_ADMIN ni ADMIN
  - no se puede eliminar un usuario con createdBy = 'system'
  - no se puede eliminar el propio usuario autenticado
  - deletedBy se registra con el username del usuario autenticado
```
