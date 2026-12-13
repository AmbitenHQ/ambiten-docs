---
title: Defining Models
description: Define typed, schema-bound AmbitenModel instances with reusable collection configuration, provider bindings, and explicit relationship declarations while preserving runtime isolation.
---

# Defining Models

This guide explains how to **declare, type, configure, and organize** models in an Ambiten application. It focuses on *definition time*: the stable schema, collection, provider relationship, and other model configuration that can be reused across requests.

For the operation pipeline, effective `ModelContext`, transaction participation, and runtime infrastructure resolution, see [AmbitenModel](/models/ambiten-model). For schema-specific validation and relationship declarations, see the AmbitenSchema documentation.

> **Define structure once. Resolve execution dynamically.**

A model definition is reusable. It should not be reconstructed merely because the request, tenant, database, transaction session, or host framework changes.

## When to Define a Model

`AmbitenModel` is Ambiten's higher-level, **schema-bound** operation surface. It is useful when an application needs reusable document contracts, middleware, collection configuration, and consistent model behavior.

A model is **not required** for every use case. `AmbitenClient` also provides direct, context-aware database access and remains appropriate for scripts, learning examples, small applications, and workflows that do not need schema-bound models.

```text
Direct database access             Schema-bound model access

AmbitenContext                    AmbitenContext
      ↓                                 ↓
AmbitenClient                     AmbitenModel
      ↓                                 ↓
   MongoDB                       Schema / Middleware
                                        ↓
                                Infrastructure Resolution
                                        ↓
                                AmbitenClient / MongoDB
```

Choose a model when its reusable definition adds value; do not adopt it simply to make a direct database operation look more complex.

## Minimal Model Definition

A common model definition brings together three elements:

- `collectionName`: the logical default MongoDB collection;
- `schema`: the associated `AmbitenSchema`;
- `provider`: the persistence provider used by the model.

```ts
import { AmbitenModel } from "@ambiten/core";
import { userSchema } from "./user.schema";
import { db } from "../infrastructure/database";

export const UserModel = new AmbitenModel({
  collectionName: "users",
  schema: userSchema,
  provider: db,
});
```

Here, `db` represents an **existing, configured provider** exported by the application's infrastructure module. The example does not prescribe how that provider is initialized.

This definition associates a model with a collection, schema, and provider. It does **not** permanently bind the model to one request, tenant database, or transaction session. Those values are resolved when supported model operations execute.

## Type the Schema and Model Consistently

Use Ambiten's `Document` type for document interfaces intended for `AmbitenSchema<T>` and `AmbitenModel<T>`. The schema and model should share the **same generic document type**.

```ts
// user.schema.ts
import { AmbitenSchema } from "@ambiten/core";
import type { Document } from "@ambiten/core";

export interface UserDocument extends Document {
  name: string;
  email: string;
}

export const userSchema = new AmbitenSchema<UserDocument>({
  name: { type: "string", required: true },
  email: { type: "string", required: true },
});
```

```ts
// user.model.ts
import { AmbitenModel } from "@ambiten/core";
import { userSchema } from "./user.schema";
import type { UserDocument } from "./user.schema";
import { db } from "../infrastructure/database";

export const UserModel = new AmbitenModel<UserDocument>({
  
  collectionName: "users",
  schema: userSchema,
  provider: db,
});
```

Ordinary model operations now use the model's declared document contract:

```ts
await UserModel.create({
  name: "Ada Lovelace",
  email: "ada@example.com",
});

await UserModel.find({});
```

TypeScript improves editor inference and compile-time checking. It does not replace schema validation or runtime authorization.

> [!NOTE]
> Import `Document` from `@ambiten/core` when the Ambiten generic APIs expect that contract. Do not substitute an unrelated MongoDB `Document` type. If you maintain a separate domain interface, define a document interface that extends both the domain shape and Ambiten's `Document`.

## Definition Time vs Execution Time

A model has a stable definition, but each operation has its own effective runtime context.

| Defined once | Resolved when an operation executes |
| --- | --- |
| Document type and schema association | Effective `ModelContext` |
| Logical collection name | Eligible collection and database bindings |
| Provider relationship | Client and tenant infrastructure |
| Middleware and lifecycle configuration | Active transaction session |
| Model defaults | Request metadata and supported overrides |
| Relationship declarations | Relationship target, scope checks, and authorization |

```text
MODEL DEFINITION
  ├── schema and document type
  ├── logical collection
  ├── provider
  ├── middleware / defaults
  └── relationship metadata
             │
             ▼
MODEL OPERATION
  ├── resolve effective ModelContext
  ├── apply schema and middleware behavior
  ├── enforce applicable access boundaries
  ├── resolve provider / tenant infrastructure
  └── execute supported persistence operation
```

The model object can be shared, while request-specific execution state remains separate.

## Collection Boundaries

`collectionName` is the model's **default logical collection**:

```ts
collectionName: "users"
```

For a tenant-aware application, the same definition may be used against separate authorized tenant databases:

```text
Request A                         Request B
  tenant-a                          tenant-b
     ↓                                 ↓
  UserModel                        UserModel
     ↓                                 ↓
  db_tenantA                        db_tenantB
     ↓                                 ↓
   users                             users
```

The model definition does not change. The operation's resolved infrastructure does.

Where a public operation contract supports database or collection overrides, those overrides remain subject to runtime authorization and namespace isolation. A collection override is not permission to access an arbitrary tenant or protected namespace.

As a general design practice, give a model **one clear logical collection boundary**. This makes its schema behavior, middleware, and operation expectations easier to reason about.

## Schema Responsibilities

`AmbitenSchema` defines persistence-oriented document behavior. Depending on the configured schema features, this can include:

- fields and validation rules;
- normalization and defaults;
- lifecycle configuration and middleware;
- indexes and other schema-level persistence options;
- relationship declarations and their intended scope.

`AmbitenModel` coordinates operations using that schema. The model does not move request authentication, tenant discovery, or infrastructure ownership into the schema definition.

**Keep the distinction explicit:**

```text
AmbitenSchema   → defines document structure and relationships
AmbitenModel    → coordinates persistence and explicit resolution
ModelContext    → describes the effective operation state
Runtime rules   → enforce tenant and namespace access boundaries
```

A schema declaration does not automatically select another tenant's database, authorize access, or populate related documents.

## Defining Relationships

Relationship metadata belongs to the **schema definition**; relationship resolution happens only when a supported model operation explicitly requests it.

Ambiten's relationship architecture distinguishes these concepts:

| Concept | Meaning |
| --- | --- |
| `ObjectId` | A document identifier; it does not itself identify an external tenant. |
| `TenantReference<T>` | A tenant-qualified reference that identifies a target document and its tenant. |
| `Relationship<T>` | Metadata describing a related field, referenced model, and intended relationship scope. |
| `createTenantRef()` / `isTenantRef()` | Helpers for constructing and recognizing tenant-qualified references. |

A relationship declaration can describe an intended **`same-tenant`** or **`cross-tenant`** scope. That scope expresses the relationship's meaning; it is not an access grant.

```text
SCHEMA DEFINITION
  ├── field or reference value
  ├── referenced model
  └── declared relationship scope

OPERATION EXECUTION
  ├── explicit relationship-resolution request
  ├── effective context and target resolution
  ├── applicable scope and authorization checks
  └── permitted related-data read
```

The precise field configuration and generic signatures belong in the AmbitenSchema documentation and API reference. This guide intentionally does not introduce an unverified relationship-declaration syntax.

### Ordinary and Tenant-Qualified References

Use an ordinary document reference when the relation can be interpreted within its permitted local tenant namespace. A `TenantReference<T>` explicitly describes a tenant-qualified target; it does **not** make that tenant available without authorization.

Do not rely on the identifier type alone to decide whether a related document can be read. The declared relationship scope, effective runtime context, and enforced access rules all matter.

### Relationship Declaration Is Not Population

Declaring `Relationship<T>` does not make ordinary reads automatically join related collections, populate references, or cascade updates and deletes.

Related data is resolved using the supported, **explicit** `populateOne()` and `populateMany()` operations. These names describe resolution entry points; the exact argument signatures should be taken from the versioned API reference, not inferred from the declaration.

For their operation flow, see [Explicit Relationship Resolution](/models/ambiten-model#explicit-relationship-resolution).

## Relationship Boundaries and Tenant Isolation

A cross-tenant relationship declaration communicates intent, **not authorization**. Where cross-tenant resolution is supported, it must be explicitly authorized under the runtime's enforcement contract before the target tenant's data can be accessed.

A permitted relationship read must also preserve the caller's execution context rather than permanently switching the current tenant:

```text
Caller: tenant-a
       ↓
Explicit relationship resolution
       ↓
Scope and authorization checks
       ↓
Permitted read from target tenant
       ↓
Return to caller context: tenant-a
```

Unsupported access must fail rather than silently changing persistence targets. Ordinary model definition is therefore not a way to bypass namespace protection.

These are **execution guarantees**, not additional model constructor options. See [Execution Guarantees](/architecture/execution-guarantees) for the wider isolation contract.

## Provider Configuration

The `provider` option associates the model with a persistence provider:

```ts
provider: db
```

A stable provider can be used for a simple application, while an implementation that supports runtime resolution can derive permitted database, collection, client, or session bindings from the effective operation context.

```text
UserModel
    ↓
Effective ModelContext
    ↓
Provider / Infrastructure Resolution
    ↓
AmbitenClient / MongoDB
```

The provider consumes the context. It does not identify the incoming request's tenant or independently grant cross-tenant access. Where tenant infrastructure is involved, provider resolution may cooperate with `MultiTenantManager`.

For the provider's responsibilities and public contract, see [Provider Contract](/models/provider-contract).

## Tenant-Aware Model Definitions

A tenant-aware model is usually **not** a separate class of model. The request boundary establishes tenant identity; the model consumes it during operation execution.

```text
Request / Job
      ↓
TenantResolver or explicit authorized boundary
      ↓
AmbitenContext
      ↓
UserModel operation
      ↓
Effective ModelContext
      ↓
Provider / MultiTenantManager
      ↓
Authorized tenant infrastructure
```

The same `UserModel.find({})` call can be used with tenants registered at startup or discovered through a configured `TenantConfigResolver`. Where lazy activation is enabled, a permitted operation can cause a registered tenant's client to connect when needed.

Neither dynamic tenant discovery nor lazy activation requires changing the shared model definition. They do not mean arbitrary unknown tenants are automatically accepted.

See [MultiTenantManager](/multi-tenancy/multi-tenant-manager) and [Dynamic Tenants](/multi-tenancy/dynamic-tenants) for infrastructure lifecycle details.

## Runtime Context and Supported Overrides

`AmbitenModel` resolves an effective `ModelContext` for each operation. The general precedence is:

```text
Explicit operation context
          ↓
Active AmbitenContext
          ↓
Model defaults
          ↓
Effective ModelContext
```

Higher-precedence values take priority **only where the public operation API supports them**. A supplied `tenantId`, `dbName`, or `collectionName` must not be interpreted as bypassing authorization or tenant isolation.

Normal application code can remain concise:

```ts
await UserModel.find({});
```

The model reads the applicable runtime state from the established execution boundary rather than requiring every service method to pass tenant IDs, database handles, sessions, and request IDs manually. See [Context Binding](/models/context-binding).

## Middleware and Lifecycle Behavior

Schema and model middleware can participate in the operation lifecycle without depending on Express, GraphQL, workers, or any other particular entry environment.

```text
Effective ModelContext
         ↓
Before middleware
         ↓
Model operation
         ↓
After middleware
```

Middleware can contribute validation, normalization, soft-delete behavior, auditing, instrumentation, and result processing, depending on the configured operation. It should not be described as an alternative to the runtime's mandatory isolation and authorization checks.

See [Middleware](/core/middleware) for supported hooks, ordering, and operation-specific behavior.

## Transaction Participation

A model definition does not change when execution enters a supported transaction boundary:

```ts
await AmbitenContext.withTransaction(async () => {
  await UserModel.create(user);
  await AuditModel.create(audit);
});
```

Participating operations can reuse the session carried by the effective runtime context. Commit and abort behavior belongs to the surrounding transaction boundary, not the model constructor.

This does **not** imply a distributed transaction across unrelated tenant clients or external services. For supported behavior, see [Transactions](/core/transactions).

## Aggregation and Namespace Boundaries

A model can participate in supported MongoDB aggregation operations within its permitted namespace. Aggregation is not a mechanism for sidestepping tenant boundaries: under the strict isolation contract, unsupported namespace-crossing stages such as `$lookup` and `$unionWith` are rejected rather than treated as cross-tenant joins.

Where authorized information from more than one tenant is needed, resolve each permitted tenant scope through supported runtime operations and combine the results at the application layer.

For the execution behavior, see [Aggregation and Namespace Boundaries](/models/ambiten-model#aggregation-and-namespace-boundaries).

## Models and AmbitenClient

`AmbitenClient` and `AmbitenModel` solve related problems at different levels:

| Use `AmbitenClient` directly when… | Use `AmbitenModel` when… |
| --- | --- |
| You need direct, context-aware database access. | You want a reusable, schema-bound operation surface. |
| You are writing a script, tutorial, or small service. | You want consistent document validation and middleware. |
| You do not need a dedicated model definition. | You need typed collection behavior and explicit relationships. |

An application may start with direct client operations and add `AmbitenSchema`, `AmbitenModel`, adapters, transactions, and multi-tenant infrastructure as its requirements grow. This is progressive adoption, not a requirement to use every component.

## Recommended Project Structure

For a small project, a `models/` directory keeps related definitions together:

```text
src/
  models/
    user.schema.ts
    user.model.ts
  infrastructure/
    database.ts
```

For a larger application, feature-oriented organization also works:

```text
src/
  users/
    user.schema.ts
    user.model.ts
    user.service.ts
  infrastructure/
    database.ts
```

The names and directories are examples, not mandatory conventions. The conceptual responsibilities stay distinct:

```text
schema   → document structure, validation, relationship metadata
model    → reusable collection-bound operation surface
service  → application workflows
provider → persistence bindings and infrastructure integration
```

When a bootstrap or configuration system loads schemas and models from external modules, keep those definitions reusable and free of request-specific state. Module loading conventions should follow the applicable bootstrap configuration documentation.

## Common Anti-Patterns

### Recreating a Model Per Request or Tenant

Do not rebuild the same schema and model merely because a request uses a different tenant, session, framework, or worker. Resolve execution-specific state at operation time.

### Storing Request State on a Shared Model

Avoid mutable request-specific fields on a shared model:

```ts
// Avoid: a shared model is not a request-state container.
UserModel.currentTenant = tenantId;
```

This is an illustrative anti-pattern, **not** a supported `AmbitenModel` property. Concurrent requests should use isolated runtime context.

### Repeating Context on Every Operation

Do not pass tenant IDs, database names, and sessions throughout application services solely to move state already established in `AmbitenContext`. Use explicit operation context for supported, intentional overrides—not as a substitute for a valid execution boundary.

### Resolving the Tenant Inside the Model

A model should not inspect Express headers, GraphQL context objects, Lambda events, or framework controllers to decide which tenant exists. Tenant identity belongs to the appropriate ingress or authorized execution boundary.

### Creating Connections in Model Declarations

Keep `MongoClient` creation, connection lifecycle, tenant registries, and lazy activation separate from model structure. Those are provider and infrastructure concerns.

### Treating Relationship Metadata as Authorization

Neither `TenantReference<T>` nor a `cross-tenant` relationship declaration grants permission to read another tenant. Keep authorization and namespace enforcement in the supported runtime boundary.

### Assuming Implicit Population or Cross-Tenant Joins

A declared relationship does not make `find()` populate records automatically. Do not replace explicit relationship resolution with unsupported aggregation joins to protected namespaces.

## Framework Independence

The same model definition can be used behind HTTP handlers, GraphQL resolvers, serverless functions, background workers, and scheduled jobs, provided the execution boundary establishes the required runtime state.

```text
HTTP Handler ──────┐
GraphQL Resolver ──┤
Lambda Function ───┤
Background Worker ─┤
Scheduled Job ─────┘
           ↓
      UserModel
```

Framework-specific context extraction stays outside the model definition.

## Design Principles

<AmbitenModelPrinciples />

These principles describe reusable model structure, context-aware execution, explicit relationship resolution, and enforced tenant boundaries. They complement this practical guide without turning model construction into a second runtime-architecture overview.

## Mental Model

```text
AmbitenSchema       → defines data and relationship metadata
AmbitenModel        → defines the reusable operation surface
AmbitenContext      → carries ambient execution state
ModelContext        → supplies effective operation state
Runtime enforcement → protects tenant and namespace boundaries
Provider            → resolves persistence bindings
MultiTenantManager  → owns tenant infrastructure
AmbitenClient       → bridges to MongoDB
```

> **Static model definition. Dynamic runtime execution. Explicit relationship resolution. Enforced tenant boundaries.**

## Summary

Defining an `AmbitenModel` creates a reusable, typed, schema-bound operation surface. The schema, logical collection, provider relationship, middleware, defaults, and relationship declarations belong to the model's stable definition. Tenant identity, transaction sessions, authorized persistence targets, and explicit relationship resolution belong to operation execution.

Applications can also work directly with `AmbitenClient` when a model layer is unnecessary.

**Define structure once. Resolve execution dynamically.**

## See Also

- [AmbitenModel](/models/ambiten-model)
- [Context Binding](/models/context-binding)
- [Provider Contract](/models/provider-contract)
- [Middleware](/core/middleware)
- [Context](/core/context)
- [Transactions](/core/transactions)
- [AmbitenClient](/reference/api/ambiten-client)
- [Execution Guarantees](/architecture/execution-guarantees)
- [Multi-Tenancy Overview](/multi-tenancy/overview)
- [MultiTenantManager](/multi-tenancy/multi-tenant-manager)
- [Dynamic Tenants](/multi-tenancy/dynamic-tenants)
- [Runtime Execution Flow](/architecture/runtime-execution-flow)
