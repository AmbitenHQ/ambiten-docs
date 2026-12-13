---
title: AmbitenModel
description: Understand how AmbitenModel coordinates schema-aware operations, effective ModelContext, explicit relationship resolution, tenant isolation, and transaction-aware MongoDB persistence.
---

# AmbitenModel

`AmbitenModel` is the schema-bound runtime execution surface for data operations in Ambiten.

A model describes a logical collection and its schema-defined behavior, but it is not merely a document or MongoDB collection wrapper. Each operation executes against an **effective `ModelContext`**, allowing request state, tenant identity, transaction sessions, operation controls, and resolved infrastructure to participate without being manually passed through every application layer.

If `AmbitenContext` carries execution state and the infrastructure layer determines the persistence target, `AmbitenModel` is where application intent becomes a runtime-aware persistence operation.

> **Context carries execution state. Model coordinates the operation. Infrastructure resolution determines where it runs.**

For how model operations receive tenant, database, and session state, see [Context Binding](/models/context-binding).

## What AmbitenModel Is

An `AmbitenModel` is a typed, schema-bound execution surface for MongoDB persistence operations. It exposes familiar operations:

```ts
await UserModel.find({});
await UserModel.create(data);
await UserModel.updateOne(filter, update);
```

Those operations execute inside Ambiten's runtime architecture:

```text
Application
    ↓
AmbitenModel
    ↓
Effective ModelContext
    ↓
Schema / Middleware / Validation
    ↓
Infrastructure Resolution
    ↓
AmbitenClient
    ↓
MongoDB
```

The model coordinates execution. It does not own HTTP transport, tenant discovery, authorization policy, connection lifecycles, or application request lifecycles.

Relationship population is a separate, explicit model operation, not an automatic side effect of reading a document. See [Explicit Relationship Resolution](#explicit-relationship-resolution).

## Static Definition, Dynamic Execution

An `AmbitenModel` has a reusable structural definition. Its schema, logical collection configuration, middleware, defaults, and relationship declarations are established independently of any individual request.

```text
MODEL DEFINITION
─────────────────────────
schema and document types
logical collection defaults
middleware and lifecycle behavior
relationship declarations
model configuration

OPERATION EXECUTION
─────────────────────────
tenant identity
resolved database / collection
transaction session
request and operation metadata
provider / tenant infrastructure
authorization and namespace checks
```

The model does not need to bind eagerly to a request's tenant database during initialization. Eligible runtime values are resolved for each operation.

> **Static model definition. Dynamic runtime execution.**

This distinction also applies to relationships: the declaration is stable, while the target and permission to resolve it depend on the effective execution context.

## Runtime Responsibilities

Depending on the operation and model configuration, `AmbitenModel` coordinates:

- effective `ModelContext` resolution;
- schema validation, defaults, and normalization;
- pre-operation and post-operation middleware;
- operation preparation and collection resolution;
- provider and tenant infrastructure resolution;
- transaction session participation;
- explicit relationship resolution and applicable isolation checks;
- MongoDB persistence, result processing, and instrumentation.

The public model API remains focused on data operations. Application code normally does not have to pass a tenant `MongoClient`, database, session, request ID, or provider handle to every call.

## Context-Aware Execution

A model operation can execute within an established runtime boundary:

```ts
await AmbitenContext.run(
  {
    tenantId: "tenant-a",
    requestId: "req-123",
  },
  async () => UserModel.find({})
);
```

Within that boundary, `AmbitenContext` makes the established request state available to the model. The model consumes the active context rather than independently discovering which tenant made the request.

```text
TenantResolver / Explicit Boundary
                ↓
          AmbitenContext
                ↓
           AmbitenModel
                ↓
       Infrastructure Resolution
```

An established tenant identity is **execution input, not proof of authorization**. The applicable runtime rules still govern which tenant namespace and relationships may be accessed.

## Effective Operation Context

A model operation may combine runtime state from several sources. The general precedence is:

```text
Explicit operation context
           ↓
Active AmbitenContext
           ↓
Model defaults
           ↓
Effective ModelContext
```

Higher-precedence values replace lower-precedence values **only where the operation contract permits the override**. An override must not be interpreted as permission to bypass tenant isolation, authorization, or namespace restrictions.

The resulting effective context is used by schema-aware behavior, middleware, provider resolution, and persistence execution. Equivalent inputs and runtime conditions can produce consistent behavior, but this is not a guarantee that external infrastructure or middleware side effects are universally deterministic.

## Tenant-Aware Execution

When the effective context identifies a tenant, the model can resolve that tenant's authorized persistence infrastructure:

```text
AmbitenModel
     ↓
Effective ModelContext
     ↓
Runtime Isolation Checks
     ↓
MultiTenantManager
     ↓
Tenant Configuration / Client
     ↓
Tenant Database
```

The responsibilities remain distinct:

```text
TenantResolver      → identifies the request tenant
AmbitenContext      → carries execution state
AmbitenModel        → coordinates model operations
Runtime enforcement → guards namespace and access boundaries
MultiTenantManager  → resolves and manages tenant resources
```

The model does not itself authenticate a caller or establish that a requested cross-tenant operation is authorized.

## Dynamic Tenants

The model API is the same whether a tenant was registered at startup or discovered dynamically:

```ts
await UserModel.find({});
```

Where dynamic discovery is configured, an unknown tenant may be resolved through `TenantConfigResolver`, registered with `MultiTenantManager`, and then supplied with an appropriate client. Unknown tenants are **not** implicitly provisioned when no permitted resolver or tenant configuration exists.

Dynamic discovery is an infrastructure concern, not a different model API.

## Lazy Tenant Activation

Registration and connection are separate concerns. A registered tenant may have configuration available while its MongoDB client remains disconnected. When an operation needs the client, `MultiTenantManager.getClient()` may activate it according to the configured lazy-connection policy.

```text
AmbitenModel
     ↓
MultiTenantManager.getClient()
     ↓
Activate permitted tenant client
     ↓
Resolved tenant database
```

The model uses the same operation syntax for eagerly connected and lazily activated tenants.

## Transaction Participation

Model operations can participate in an active transaction session carried by the effective runtime context:

```ts
await AmbitenContext.withTransaction(async () => {
  await UserModel.create(data);
  await AuditModel.create(log);
});
```

Participating operations reuse the applicable transaction session rather than requiring the session to be passed through each service call. The enclosing transaction boundary controls commit and abort behavior; individual model operations do not independently complete that transaction.

**Transaction participation does not imply a distributed transaction across distinct tenant clients, databases on unrelated deployments, or external services.** Such work requires an explicitly supported coordination strategy.

## Explicit and Adapter-Managed Transactions

From a model's perspective, an active transaction may have been established explicitly using `AmbitenContext.withTransaction()` or by a supported adapter-managed execution boundary. The model consumes the session according to the runtime's transaction contract, independent of the framework that established the boundary.

## Middleware Participation

Operations executed through `AmbitenModel` participate in the configured middleware lifecycle:

```text
Before middleware
        ↓
Model operation
        ↓
After middleware
```

Middleware can support validation, normalization, auditing, soft-delete behavior, logging, instrumentation, and result transformation. Middleware may observe the effective execution context, but middleware policies are not a substitute for runtime isolation and authorization enforcement.

## Middleware and Runtime State

Middleware and the model operation participate in the same effective execution boundary:

```text
AmbitenContext
  tenantId = tenant-a
        ↓
Effective ModelContext
        ↓
Before middleware
        ↓
Model operation
        ↓
After middleware
```

The host may be an HTTP adapter, GraphQL resolver, worker, or scheduled job. As long as a supported boundary establishes the appropriate context, the model can apply the same configured middleware behavior without depending on host-specific request objects.

## Schema Participation

`AmbitenModel` is associated with an `AmbitenSchema`. The schema owns document structure and schema-level concerns, including validation, normalization, defaults, lifecycle configuration, middleware declarations, and relationship metadata.

```text
AmbitenSchema
     ↓
AmbitenModel
     ↓
Effective ModelContext
     ↓
Model Operation
```

The schema defines **what the data and its declared relationships mean**. The model coordinates **how an operation executes**. Infrastructure and runtime enforcement determine **where the operation may execute and which access is permitted**.

A schema declaration does not bind a model to a specific tenant database, authorize cross-tenant access, or cause relationships to populate automatically.

## Explicit Relationship Resolution

Ambiten v1.3.0 distinguishes relationship *declaration* from relationship *resolution*.

Relationship metadata can be expressed through `Relationship<T>`, including its referenced model, local field, and intended scope (`same-tenant` or `cross-tenant`). `AmbitenModel` participates in resolving those declarations through explicit `populateOne()` and `populateMany()` operations.

```text
Schema relationship declaration
              ↓
Explicit populateOne() / populateMany()
              ↓
Effective ModelContext
              ↓
Scope and authorization checks
              ↓
Authorized target infrastructure
              ↓
Resolved related data
```

Declaring a relationship does **not** imply automatic joins, implicit population on `find()`, cascading updates, or cascading deletions. Population occurs only when explicitly requested through the supported API.

## Reference Types and Tenant Scope

Relationship references may carry different scope semantics:

- `ObjectId` represents an ordinary document identifier and does not, by itself, identify an external tenant.
- `TenantReference<T>` carries both the tenant identity and document identifier required to describe a tenant-qualified reference.
- `createTenantRef()` and `isTenantRef()` are helpers for constructing and recognizing tenant-qualified references.
- `Relationship<T>` declares which field is related, its referenced model, and its intended resolution scope.

A `cross-tenant` declaration describes the *intended relationship scope*. It is **not an authorization grant**. Runtime enforcement and the configured authorization callback must permit the target access before cross-tenant population proceeds.

Do not assume that a tenant-qualified reference is equivalent to an unrestricted database selector or that relationship metadata changes how ordinary MongoDB reads are scoped.

## Relationship Isolation and Context Restoration

Same-tenant resolution remains within the permitted tenant namespace. Cross-tenant resolution, where supported, must pass explicit authorization before reading another tenant's data.

For an authorized cross-tenant relationship, runtime resolution must preserve the calling operation's context boundary. Once the target operation completes or fails, the surrounding execution state is restored rather than leaving a subsequent model call pointed at the related tenant.

```text
Calling context: tenant-a
          ↓
Explicit relationship request
          ↓
Authorization for tenant-b
          ↓
Scoped resolution in tenant-b
          ↓
Restore calling context: tenant-a
```

This protects the separation between a **temporary, authorized relationship read** and a **persistent change to the request's tenant identity**. Failed or rejected resolutions must not silently fall back to a different tenant.

## Aggregation and Namespace Boundaries

`AmbitenModel` continues to use MongoDB aggregation semantics for permitted tenant-local operations, including ordinary stages such as `$match` and `$group`.

Aggregation is **not** an alternative way to bypass tenant isolation. Under the strict isolation behavior, unsupported namespace-crossing stages such as `$lookup` and `$unionWith` are rejected rather than being used for direct cross-tenant joins.

When a workflow requires information from multiple authorized tenants, the supported pattern is to resolve each permitted tenant scope through the application/runtime layer and combine the authorized results at the application level.

```text
Tenant A → authorized local operation ─┐
                                       ├→ application-level composition
Tenant B → authorized local operation ─┘
```

This distinction preserves MongoDB's tenant-local query capabilities without promising unrestricted server-side cross-tenant joins.

## Infrastructure Resolution

`AmbitenModel` delegates concrete persistence bindings to the runtime layers responsible for them:

```text
AmbitenModel
     ↓
Effective ModelContext
     ↓
Provider / Infrastructure Resolution
     ↓
MultiTenantManager (where tenant-aware)
     ↓
AmbitenClient
     ↓
MongoDB
```

Connection strings, tenant registries, driver client creation, and framework request objects do not need to be embedded in application-facing model methods.

## Provider Relationship

Where a provider abstraction participates, it resolves persistence bindings using the effective context. Conceptually:

```ts
const db = await provider.db(ctx);
```

Provider resolution may determine the database, collection, client, and applicable session. It consumes the execution state and may work with `MultiTenantManager`; it does not establish the request's tenant identity or independently authorize namespace switching.

## MultiTenantManager Relationship

`MultiTenantManager` owns tenant-resource concerns: registration, tenant configuration, permitted dynamic discovery, lazy activation, MongoDB client management, and related runtime tenant state.

```text
AmbitenModel
     ↓
Tenant-aware operation
     ↓
MultiTenantManager
     ↓
Tenant infrastructure
```

Model code remains separate from tenant discovery and connection-management policies.

## AmbitenClient Relationship

`AmbitenClient` bridges resolved runtime infrastructure to MongoDB driver operations. The relevant client, database, collection, session, and operation options should already have been established before execution reaches that bridge.

```text
AmbitenModel
     ↓
Infrastructure Resolution
     ↓
AmbitenClient
     ↓
MongoDB Driver
```

`AmbitenClient` should not be confused with tenant identity discovery or application authorization.

## MongoDB Relationship

Ambiten retains MongoDB concepts—collections, document queries, updates, aggregation, indexes, sessions, transactions, and driver behavior. It adds a schema-aware and context-aware coordination layer rather than replacing MongoDB with a separate persistence language.

MongoDB capabilities remain subject to Ambiten's supported operation contract and runtime isolation rules.

## Runtime Relationship

<AmbitenModelRuntimeFlow />

The overall relationship is:

```text
Execution Boundary
       ↓
AmbitenContext
       ↓
Application Logic
       ↓
AmbitenModel
       ↓
Effective ModelContext
       ↓
Schema / Middleware / Operation
       ↓
Authorization + Infrastructure Resolution
       ↓
Provider / MultiTenantManager
       ↓
AmbitenClient
       ↓
MongoDB
```

Each layer has a distinct responsibility:

```text
Execution Boundary  → establishes execution
AmbitenContext      → carries execution state
AmbitenSchema       → defines schema behavior and relationships
AmbitenModel        → coordinates operations and explicit resolution
Runtime enforcement → protects tenant and namespace boundaries
Provider            → resolves persistence bindings
MultiTenantManager  → owns tenant resources
AmbitenClient       → bridges operations to MongoDB
MongoDB             → performs persistence
```

Explicit relationship population adds an authorized resolution path; it does not replace the ordinary operation pipeline.

## Application Services Remain Infrastructure-Independent

A service can focus on application behavior:

```ts
export async function createUser(input: CreateUserInput) {
  return UserModel.create(input);
}
```

The service does not need to accept `tenantId`, `db`, `session`, and `requestId` merely to transport runtime infrastructure values to the model. When explicit tenant-scope changes are requested, the relevant runtime contract and authorization requirements still apply.

## Framework Independence

The same model definition can be used from different host environments when each integrates with Ambiten's execution-context contract:

```text
HTTP Handler ───────┐
GraphQL Resolver ───┤
Lambda Handler ─────┤
Background Worker ──┤
Scheduled Job ──────┘
           ↓
      AmbitenModel
```

The host establishes the execution boundary. The model consumes its resulting context, without depending on framework-specific request objects.

## Model Initialization vs Model Execution

Initialization prepares schema associations, logical collection configuration, middleware, defaults, relationship declarations, and model registration.

Execution resolves the effective context, target tenant infrastructure, database and collection, session, operation rules, and any explicit relationship authorization.

```text
STARTUP
  register stable model definition

REQUEST / JOB
  establish execution context
           ↓
  resolve effective ModelContext
           ↓
  validate scope and resolve infrastructure
           ↓
  execute the operation
```

This avoids binding shared model instances to request-specific infrastructure during startup.

## Runtime Overrides

Supported operation-level context may override eligible runtime or model defaults:

```text
Explicit operation context
           ↓
Active AmbitenContext
           ↓
Model defaults
```

These values belong to a per-operation effective context; they should not mutate the globally shared model definition. In particular, an explicit tenant, database, collection, or relationship target must not be treated as a bypass for isolation checks.

## Execution Isolation

Concurrent requests can use a single model definition with separate effective contexts:

```text
Request A                   Request B
 tenant-a                    tenant-b
    ↓                           ↓
 UserModel                   UserModel
    ↓                           ↓
 authorized namespace A      authorized namespace B
```

The model definition is shared; request-specific execution state is not. Tenant-specific mutable state should therefore not be stored directly on shared model instances. Explicit relationship resolution must preserve this separation, including when an authorized operation temporarily accesses a different target tenant.

## Failure Propagation

Validation, middleware, context resolution, relationship authorization, tenant infrastructure, MongoDB, and transaction failures propagate through the model operation to the surrounding execution boundary.

The model must not silently switch to another persistence target or tenant namespace because a requested target failed or was denied. The caller or host decides how to surface the failure.

## What AmbitenModel Does Not Own

`AmbitenModel` does not own HTTP routing, authentication, tenant discovery policy, authorization policy definition, MongoDB cluster availability, process lifecycle, distributed transactions, or coordination with external services.

It **participates in enforcing** supported operation and relationship boundaries, but it does not replace the infrastructure and policy layers that define those boundaries.

## Why This Architecture Matters

Without a context-aware runtime, infrastructure state can leak through application APIs:

```text
Controller
   ↓ tenantId
Service
   ↓ tenantId + session
Repository
   ↓ database
Model
```

Ambiten separates execution state and infrastructure resolution from application intent:

```text
Execution Boundary
       ↓
AmbitenContext
       ↓
Application Service
       ↓
AmbitenModel
       ↓
Authorized Infrastructure Resolution
```

This is particularly useful for multi-tenant services, dynamic tenant configuration, transaction-aware operations, workers, serverless workloads, and explicit cross-tenant relationship workflows.

## Relationship with Other Concepts

<AmbitenModelConceptMap />

## Design Principles

<AmbitenModelPrinciples />

## Recommended Mental Model

Think of `AmbitenModel` as the point where application intent becomes a schema-aware, context-aware, and namespace-constrained persistence operation.

```text
Application intent
       ↓
AmbitenModel
       ↓
Effective ModelContext
       ↓
Schema / Middleware / Validation
       ↓
Scope checks + Infrastructure Resolution
       ↓
MongoDB operation
```

For relationships, an **explicit** population request adds scope verification and, for cross-tenant access, authorization before resolving the target data.

Or, more simply:

> **Context carries execution state. Schema declares behavior. Model coordinates operations. Runtime enforcement protects boundaries. Infrastructure resolves the target. MongoDB performs persistence.**

## Summary

`AmbitenModel` is Ambiten's schema-bound runtime execution surface. It:

- exposes familiar MongoDB-style model operations;
- combines eligible model defaults, active execution state, and explicit operation context into an effective `ModelContext`;
- coordinates schema validation, middleware, and transaction participation;
- delegates tenant infrastructure ownership to `MultiTenantManager` and persistence access to providers and `AmbitenClient`;
- supports explicit relationship resolution through `populateOne()` and `populateMany()`;
- preserves tenant scope through authorization, namespace checks, and context restoration;
- allows tenant-local aggregation without promising direct cross-tenant joins;
- remains independent of the host framework.

**Static model definition. Dynamic runtime execution. Explicit relationship resolution. Enforced tenant boundaries.**

## See Also

- [Defining Models](/models/defining-models)
- [Context Binding](/models/context-binding)
- [Provider Contract](/models/provider-contract)
- [Execution Guarantees](/architecture/execution-guarantees)
- [Runtime Execution Flow](/architecture/runtime-execution-flow)
- [Middleware](/core/middleware)
- [AmbitenClient](/reference/api/ambiten-client)
- [Multi-Tenancy Overview](/multi-tenancy/overview)
- [MultiTenantManager](/multi-tenancy/multi-tenant-manager)
- [Dynamic Tenants](/multi-tenancy/dynamic-tenants)
- [Architecture](/architecture/whitepaper)