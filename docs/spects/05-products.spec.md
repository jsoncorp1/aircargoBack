# Products Module — API Spec
> Aircargo SDD — Module 05

---

## POST /products

```yaml
description: Creates a new product for a supplier
access: private
roles: PROVEEDOR

request:
  headers:
    Authorization: Bearer <token>
  body:
    name: string          — required
    description: string   — required
    stock: number         — required, min 1

responses:
  201:
    id: string
    name: string
    description: string
    stock: number
    isActive: boolean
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

business rules:
  - solo PROVEEDOR puede crear products
  - el supplier se obtiene automáticamente del token JWT
  - el producto queda asignado al supplier del usuario autenticado
  - stock debe ser mayor a 0
  - isActive es true por defecto al crear
  - createdBy se registra con el username del usuario autenticado
```

---

## GET /products

```yaml
description: Returns paginated list of products
access: private
roles: PROVEEDOR, SUPER_ADMIN, ADMIN

request:
  headers:
    Authorization: Bearer <token>
  query:
    page: number          — optional, default 1
    limit: number         — optional, default 10
    isActive: boolean     — optional, filter by status
    search: string        — optional, search by name, description
    supplierId: string    — optional, filter by supplier — only SUPER_ADMIN, ADMIN

responses:
  200:
    data:
      - id: string
        name: string
        description: string
        stock: number
        isActive: boolean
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
  - excluye registros con createdBy = 'system'
  - PROVEEDOR solo puede ver sus propios productos
    filtrados automáticamente por su supplierId del token
  - SUPER_ADMIN y ADMIN pueden ver productos de cualquier supplier
  - SUPER_ADMIN y ADMIN pueden filtrar por supplierId
  - si PROVEEDOR intenta filtrar por supplierId retorna 403
  - la búsqueda por search es case insensitive
```

---

## GET /products/:id

```yaml
description: Returns a single product by id
access: private
roles: PROVEEDOR, SUPER_ADMIN, ADMIN

request:
  headers:
    Authorization: Bearer <token>
  params:
    id: string — required, UUID

responses:
  200:
    id: string
    name: string
    description: string
    stock: number
    isActive: boolean
    supplier:
      id: string
      businessName: string
    createdAt: Date
    createdBy: string

  403:
    error: "forbidden — insufficient permissions"

  404:
    error: "product not found"

business rules:
  - excluye registros con createdBy = 'system'
  - PROVEEDOR solo puede ver productos de su propio supplier
  - si PROVEEDOR intenta ver un producto de otro supplier retorna 403
  - SUPER_ADMIN y ADMIN pueden ver cualquier producto
```

---

## PATCH /products/:id

```yaml
description: Updates an existing product
access: private
roles: PROVEEDOR

request:
  headers:
    Authorization: Bearer <token>
  params:
    id: string — required, UUID
  body:
    name: string          — optional
    description: string   — optional
    isActive: boolean     — optional

responses:
  200:
    id: string
    name: string
    description: string
    stock: number
    isActive: boolean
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
    error: "product not found"

business rules:
  - solo PROVEEDOR puede editar productos
  - PROVEEDOR solo puede editar productos de su propio supplier
  - si intenta editar un producto de otro supplier retorna 403
  - el stock NO se actualiza por este endpoint
  - el supplier NO es editable
  - no se puede editar un producto con createdBy = 'system'
  - updatedBy se registra con el username del usuario autenticado
```

---

## PATCH /products/:id/increase-stock

```yaml
description: Increases the stock of an existing product
access: private
roles: PROVEEDOR

request:
  headers:
    Authorization: Bearer <token>
  params:
    id: string — required, UUID
  body:
    quantity: number      — required, min 1

responses:
  200:
    id: string
    name: string
    description: string
    stock: number         # nuevo stock total después del incremento
    isActive: boolean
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
    error: "product not found"

  422:
    error: "product is inactive"

business rules:
  - solo PROVEEDOR puede aumentar stock
  - PROVEEDOR solo puede aumentar stock de sus propios productos
  - si intenta modificar un producto de otro supplier retorna 403
  - quantity debe ser mayor a 0
  - el nuevo stock = stock actual + quantity
  - no se puede aumentar stock de un producto inactivo
  - updatedBy se registra con el username del usuario autenticado
```

---

## DELETE /products/:id

```yaml
description: Soft deletes a product
access: private
roles: PROVEEDOR

request:
  headers:
    Authorization: Bearer <token>
  params:
    id: string — required, UUID

responses:
  200:
    message: "product deleted successfully"

  403:
    error: "forbidden — insufficient permissions"

  404:
    error: "product not found"

  409:
    error: "product has been used in shipments"

business rules:
  - solo PROVEEDOR puede eliminar productos
  - PROVEEDOR solo puede eliminar productos de su propio supplier
  - si intenta eliminar un producto de otro supplier retorna 403
  - es un soft delete, se registra deletedAt y deletedBy
  - no se puede eliminar un producto con createdBy = 'system'
  - no se puede eliminar un producto que haya sido usado
    en algún shipment detail
  - deletedBy se registra con el username del usuario autenticado
```
