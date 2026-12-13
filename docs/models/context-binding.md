---
title: Context Binding
description: Understand how AmbitenContext, effective ModelContext, permitted operation overrides, tenant boundaries, transaction sessions, and infrastructure resolution work together during AmbitenModel and AmbitenClient execution.
---

# Context Binding

Context binding connects **the execution state established at a runtime boundary** to **the persistence operation that needs it**. In Ambiten, an application can use a reusable `AmbitenModel` without passing a tenant identifier, database selection, transaction session, or request metadata through every service method.

```ts
await UserModel.find({});
```

The call is simple because the operation resolves the state available to it through Ambiten's context and infrastructure contracts. For model operations, that resolved state is an **effective `ModelContext`**.

> **The boundary establishes execution. `AmbitenContext` carries state. `AmbitenModel` resolves effective operation context. Runtime enforcement determines which persistence scope is permitted.**

Context binding is not limited to models: supported direct `AmbitenClient` workflows may also use ambient context, explicit context, or deliberately scoped client helpers. The model-specific merging and schema behavior described here apply when an operation enters through `AmbitenModel`.

## Why Context Binding Exists

Without execution-scoped context, infrastructure details can spread through an application's interfaces:

```ts
createUser(tenantId, dbName, session, requestId, data);
```

Every controller, service, and repository may then need to pass the same values onward, even when that layer does not use them. This is especially fragile when applications introduce transactions, workers, framework adapters, or more than one tenant.

Ambiten instead allows an execution boundary to establish state once:

```ts
await AmbitenContext.run(
  { tenantId: "tenant-a", requestId: "req-123" },
  async () => UserModel.create(data)
);
```

Downstream code can focus on application behavior. Context binding provides **state propagation**, while infrastructure resolution and runtime enforcement decide how—and whether—that state can be used for a persistence operation.

## The Binding Model

```text
Application / External Event
             ↓
Execution Boundary (adapter or explicit helper)
             ↓
AmbitenContext (ambient execution state)
             ↓
AmbitenModel (model operation)
             ↓
Effective ModelContext
             ↓
Runtime scope and authorization checks
             ↓
Provider / MultiTenantManager
             ↓
AmbitenClient
             ↓
MongoDB
```

<ContextBindingFlow />

Each layer has a different responsibility:

| Layer | Responsibility |
| --- | --- |
| Execution boundary | Establishes the execution scope and relevant trusted input. |
| `AmbitenContext` | Carries execution-scoped state across supported asynchronous work. |
| `AmbitenModel` | Coordinates schema-aware operations and resolves effective `ModelContext`. |
| Runtime enforcement | Applies supported tenant, namespace, relationship-scope, and authorization rules. |
| Provider | Resolves permitted persistence bindings for the operation. |
| `MultiTenantManager` | Manages tenant configuration, registration, and client resources. |
| `AmbitenClient` | Provides direct context-aware database access and the MongoDB-facing execution bridge. |
| MongoDB | Executes the permitted database operation. |

This is a conceptual model, not a claim that every operation executes each layer in the same sequence. For example, direct `AmbitenClient` usage does not first pass through `AmbitenModel`.

## Establishing an Execution Boundary

### Adapter-Managed Entry

A configured adapter can establish an Ambiten boundary for a host environment before application code runs:

```text
HTTP / GraphQL / Other Host
           ↓
Configured Adapter or Integration
           ↓
AmbitenContext
           ↓
Application Logic
           ↓
AmbitenModel
```

Express, GraphQL, workers, Lambda handlers, and other framework environments are possible entry points. **The availability of a particular adapter depends on the packages and integrations actually installed**; naming an environment does not imply that Ambiten automatically supplies an adapter for it.

The adapter or integration is responsible for converting permitted ingress information into runtime state. A model should not inspect an Express request, GraphQL resolver context, or Lambda event to discover the tenant itself.

### Explicit Entry

Workers, jobs, scripts, and custom runtimes can establish context explicitly:

```ts
await AmbitenContext.run(
  {
    tenantId: "tenant-a",
    requestId: "job-42",
  },
  async () => {
    await UserModel.find({});
  }
);
```

Explicitly establishing a tenant identity is **not proof that the caller is authorized** to use that tenant. Authentication, trusted tenant selection, and application authorization must be handled by the appropriate surrounding layer, and runtime access checks still apply.

### Transaction Entry

A supported transaction boundary can make an active MongoDB session available to participating operations:

```ts
await AmbitenContext.withTransaction(async () => {
  await UserModel.create(data);
  await AuditModel.create(log);
});
```

The transaction boundary owns session and completion behavior; the individual model calls participate in it.

## Ambient Execution State

`AmbitenContext` may carry execution-scoped values such as:

```text
tenantId
requestId
dbName
collectionName
session
logger / debug metadata
custom runtime metadata
```

Values may originate from an adapter, a trusted resolver, explicit execution setup, or supported transaction helpers. Not every boundary must contain every field, and not every field is necessarily meaningful for each operation.

For example:

```ts
const { tenantId, requestId } = AmbitenContext.get();
```

These values identify the current execution state. They do not themselves provide a MongoDB connection, prove access rights, or determine the physical tenant topology.

## Effective ModelContext Resolution

`AmbitenModel` does not merely copy `AmbitenContext`. It resolves the **effective `ModelContext`** applicable to a particular operation.

The general precedence model is:

```text
Explicit operation context (where supported)
                    ↓
Active AmbitenContext
                    ↓
Model defaults
                    ↓
Effective ModelContext
```

Higher-precedence values take priority **only for fields that the public operation contract allows to be overridden**. The diagram describes how permitted inputs are combined; it is not a blanket authorization rule.

For example, a model may define a logical `users` collection while the current execution provides `tenantId` and a transaction session. A supported operation-specific value may supplement that context. The resolved state then informs middleware, provider resolution, and persistence.

```text
Shared UserModel
     ├── Request A → ModelContext A → permitted tenant A target
     ├── Request B → ModelContext B → permitted tenant B target
     └── Worker C  → ModelContext C → permitted worker target
```

The model's structural definition does not mutate as these operations run.

## Precedence Does Not Override Isolation

Context precedence and access control answer **different questions**:

- **Precedence:** Which supported value should an operation use when multiple values are present?
- **Authorization and isolation:** Is the resulting tenant, database, collection, or related target permitted for this operation?

An explicit `tenantId`, `dbName`, or `collectionName` must not be treated as an unrestricted selector. A valid-looking context value cannot bypass protected namespace rules, and relationship metadata cannot authorize a cross-tenant read by itself.

```text
Explicit / Ambient / Default Values
                 ↓
       Effective ModelContext
                 ↓
       Runtime Boundary Checks
          ┌──────┴──────┐
      Permitted       Rejected
          ↓              ↓
    Resolve target    Propagate error
```

Rejected operations should not silently fall back to another tenant or persistence target. For the wider contract, see [Execution Guarantees](/architecture/execution-guarantees).

## Tenant Identity vs Tenant Infrastructure

Tenant identity is established upstream of model execution:

```text
Trusted TenantResolver / Explicit Authorized Boundary
                        ↓
                 AmbitenContext
                  tenantId
                        ↓
                   AmbitenModel
                        ↓
               Effective ModelContext
                        ↓
           Provider / MultiTenantManager
                        ↓
              Permitted Tenant Resources
```

`AmbitenContext` may contain `tenantId: "tenant-a"` without containing the tenant's URI, `MongoClient`, database handle, or connection state. Those belong to runtime infrastructure.

The responsibilities are distinct:

```text
TenantResolver       → identifies a tenant for an execution
AmbitenContext       → carries that identity
AmbitenModel         → coordinates the model operation
Runtime enforcement  → guards permitted access
MultiTenantManager   → owns tenant resources
Provider             → resolves the permitted persistence binding
```

The exact MongoDB topology is a configuration decision, not something implied by a tenant ID alone.

## Dynamic Tenants and Lazy Infrastructure

A model operation can use the same API for a tenant registered during startup or one discovered through a configured runtime resolver:

```ts
await UserModel.find({});
```

If dynamic discovery is enabled, infrastructure resolution may consult `TenantConfigResolver` and register a permitted tenant with `MultiTenantManager`. If lazy activation is configured, a registered tenant's client may connect only when persistence requires it.

```text
Effective tenant identity
           ↓
MultiTenantManager
     ├── registered tenant → resolve client
     └── unknown tenant → configured resolver (if allowed)
                            ↓
                       register / resolve client
           ↓
Permitted tenant database
```

Neither dynamic discovery nor lazy connection means arbitrary tenant IDs are accepted. Tenant registration, resource activation, and authorization remain separate concerns.

## Provider and AmbitenClient Binding

A provider may consume the effective operation context to resolve a permitted database, collection, client, and applicable transaction session. Conceptually:

```ts
const db = await provider.db(ctx);
```

This is an illustration of the provider relationship, not a requirement that every provider expose an identical public call signature. The provider does not discover the request's tenant identity or independently grant access to another tenant.

`AmbitenClient` bridges the resolved execution to MongoDB. Its direct static and instance APIs can also be useful without a schema-bound model. Depending on the supported API, direct workflows may use explicit `ModelContext`, ambient context-aware helpers, or scoped clients.

```text
Model path:  AmbitenContext → AmbitenModel → Provider → AmbitenClient
Direct path: AmbitenContext / Explicit Scope → AmbitenClient
```

Direct client access does **not** automatically gain the schema validation and middleware behavior of `AmbitenModel`. It must still follow the applicable context and access contracts.

## Scoped Providers and Explicit Tenant Binding

A supported scoped-client helper may intentionally bind infrastructure to a known tenant outside an adapter-managed request:

```ts
const tenantProvider = client.withTenant("tenant-a");
```

When used as a model provider, that binding represents an intentional infrastructure configuration. It is **not the same as discovering the tenant of each incoming request**, and calling a scoping helper should not be interpreted as an authorization bypass.

Use explicitly scoped providers when the application deliberately wants that binding. For ordinary multi-tenant request execution, prefer the established `AmbitenContext` and `MultiTenantManager` path.

## Transaction Session Binding

Participating model operations can obtain the active transaction session through effective context rather than manually passing it through services:

```text
withTransaction()
       ↓
Active session S1 in context
       ├── UserModel operation → session S1
       └── AuditModel operation → session S1
       ↓
Transaction boundary completes
```

The transaction boundary owns commit, abort, and session lifecycle. An individual model operation does not independently commit the surrounding transaction.

Session continuity is subject to MongoDB's transaction and client compatibility constraints. **Context binding does not create a distributed transaction across unrelated MongoDB clients, tenant deployments, or external services.** Nor does it make every independently resolved persistence target participate in the same transaction.

A configured adapter may establish the transaction boundary, or application code may establish it explicitly. The model consumes the supported active session regardless of how the boundary was created.

## Middleware and Schema Binding

Model middleware and schema behavior can observe the effective execution state for the operation they surround:

```text
AmbitenContext
       ↓
Effective ModelContext
       ↓
Schema / before middleware
       ↓
Permitted model operation
       ↓
After middleware / result handling
```

Depending on configuration, this supports validation, normalization, lifecycle behavior, auditing, logging, instrumentation, and result shaping. Middleware does not replace mandatory tenant and namespace checks, and access checks should not rely solely on application-defined hooks.

## Context Binding During Relationship Resolution

Ambiten v1.3.0 separates **relationship declaration** from **relationship resolution**:

- `AmbitenSchema` declares relationships through `Relationship<T>` and their intended scope.
- `ObjectId` identifies a document without independently naming another tenant.
- `TenantReference<T>` describes a tenant-qualified target; helpers such as `createTenantRef()` and `isTenantRef()` work with these values.
- `AmbitenModel` participates in explicit `populateOne()` and `populateMany()` resolution rather than automatically joining related data on ordinary reads.

Context binding matters because each explicit relationship operation must determine its target **without unintentionally replacing the caller's execution identity**.

```text
Calling execution: tenant-a
           ↓
Explicit populateOne() / populateMany()
           ↓
Declared scope + effective ModelContext
           ↓
Target authorization and isolation checks
           ↓
Permitted same-tenant or temporary cross-tenant read
           ↓
Return result under calling execution: tenant-a
```

A relationship declared `cross-tenant` describes intent, **not permission**. Where supported, a cross-tenant read requires the applicable authorization before the target's infrastructure is accessed. Both successful and failed resolution must preserve the surrounding caller context rather than leaving later operations pointed at the related tenant.

A temporary, authorized relationship resolution is not permission to mutate a shared model's tenant state or change the entire request's active tenant permanently. See [Explicit Relationship Resolution](/models/ambiten-model#explicit-relationship-resolution) and [Relationship Isolation and Context Restoration](/models/ambiten-model#relationship-isolation-and-context-restoration).

## Aggregation and Bound Namespaces

The operation's bound namespace continues to matter for MongoDB aggregation. Ordinary permitted aggregation can execute within its tenant-local namespace; aggregation must not be treated as an alternative way to escape isolation rules.

Under the strict isolation contract described in the current architecture, unsupported namespace-crossing stages such as `$lookup` and `$unionWith` are rejected rather than enabling direct cross-tenant joins. Where an application needs information from multiple authorized tenant scopes, resolve each permitted scope through the supported runtime path and combine authorized results at the application layer.

See [Aggregation and Namespace Boundaries](/models/ambiten-model#aggregation-and-namespace-boundaries).

## Request Metadata, Logging, and Instrumentation

Context binding also carries correlation metadata that does not directly select persistence targets:

```text
AmbitenContext
  ├── tenantId
  ├── requestId
  ├── debug / logger metadata
  └── custom metadata
            ↓
  Model middleware / instrumentation / logging
```

This allows telemetry and application logs to correlate work across supported asynchronous execution without adding the same parameters to every business-service interface. Log delivery, monitoring retention, and external telemetry guarantees belong to the corresponding backend contracts.

## Concurrent Execution Isolation

A single model definition can serve concurrent operations with different context values:

```text
Request A                         Request B
  tenant-a                          tenant-b
     ↓                                 ↓
  UserModel                        UserModel
     ↓                                 ↓
  ModelContext A                   ModelContext B
     ↓                                 ↓
  permitted target A               permitted target B
```

The shared model definition stays stable; the execution state remains scoped. Avoid storing current tenant, session, or request metadata as mutable process-global variables or instance fields on a shared model.

Supported async context propagation is essential, but it should not be described as a blanket guarantee for arbitrary user-created asynchronous work outside the established execution boundary.

## Common Anti-Patterns

### Passing Infrastructure Through Every Service

Avoid requiring every service to accept `tenantId`, `dbName`, `session`, and `requestId` **solely** to forward them to a model. Inside a valid runtime boundary, prefer ordinary operations:

```ts
await UserModel.create(data);
```

Pass explicit operation context only when its public contract allows an intentional override or a particular API requires it.

### Treating Context Fields as Authorization

Avoid interpreting a supplied tenant ID, database name, or collection name as permission to access arbitrary infrastructure. Resolve the appropriate trusted identity upstream and enforce access rules at the runtime boundary.

### Changing Shared Model State Per Request

Do not store request-specific tenant or transaction state on shared model instances or singletons. Concurrent requests should resolve separate effective contexts.

### Assuming Relationship Metadata Automatically Joins Data

Relationship declarations do not automatically populate references, perform cross-tenant joins, or authorize another namespace. Use explicit, supported resolution and preserve the caller context.

### Assuming Transactions Span Unrelated Clients

An active session is not automatically valid for every tenant client or external service. Follow the supported transaction contract and fail when a requested operation cannot safely participate.

## What Context Binding Does Not Guarantee

Context binding does **not** mean:

- that tenant discovery is equivalent to tenant authorization;
- that an explicit operation override can bypass isolation;
- that a tenant identity determines a fixed physical database topology;
- that every operation shares one provider or connection;
- that a cross-tenant `TenantReference<T>` grants access;
- that relationship declarations trigger implicit population;
- that the current transaction spans unrelated clients or services;
- that external middleware, logging, or network effects are universally deterministic.

It means the runtime provides a well-defined way for supported operations to consume execution-specific state and resolve permitted infrastructure without mutating shared definitions.

## Runtime Relationship

<SignalFlow
  aria-label="Context binding runtime relationship"
  :items='[
    "Execution Boundary",
    "AmbitenContext",
    "AmbitenModel",
    "Boundary Enforcement",
    "Infrastructure Resolution",
    "MongoDB"
  ]'
/>

The abbreviated model path is:

```text
Execution Boundary
       ↓
AmbitenContext
       ↓
AmbitenModel → Effective ModelContext
       ↓
Runtime Boundary Enforcement
       ↓
Provider / MultiTenantManager
       ↓
AmbitenClient
       ↓
MongoDB
```

Direct `AmbitenClient` workflows have their own supported binding path and are not required to instantiate a model.

## Recommended Mental Model

```text
Boundary       → establishes trusted execution state
AmbitenContext → carries ambient state
AmbitenModel   → resolves effective ModelContext for a model operation
Enforcement    → checks the permitted scope and target
Infrastructure → supplies permitted persistence resources
AmbitenClient  → executes MongoDB-facing operations
```

> **Context carries execution. Model binds context to an operation. Runtime rules protect the boundary. Infrastructure determines where a permitted operation runs.**

## Summary

Context binding keeps application APIs focused on application behavior while allowing model operations to consume tenant identity, request metadata, transaction sessions, and permitted overrides from an established execution boundary.

An effective `ModelContext` describes the operation's runtime inputs. It does **not** bypass authorization or namespace isolation. Providers and `MultiTenantManager` resolve permitted infrastructure, while explicit relationship operations may resolve an authorized target without replacing the caller's ambient context.

The same principle supports direct `AmbitenClient` usage where the public client API provides explicit or context-aware bindings.

> **Static model definition. Dynamic runtime execution. Enforced scope boundaries.**

## See Also

- [AmbitenModel](/models/ambiten-model)
- [Defining Models](/models/defining-models)
- [Provider Contract](/models/provider-contract)
- [Context](/core/context)
- [Transactions](/core/transactions)
- [Middleware](/core/middleware)
- [Runtime Execution Flow](/architecture/runtime-execution-flow)
- [Execution Guarantees](/architecture/execution-guarantees)
- [Multi-Tenancy Overview](/multi-tenancy/overview)
- [Tenant Resolution](/multi-tenancy/tenant-resolution)
- [MultiTenantManager](/multi-tenancy/multi-tenant-manager)
- [Dynamic Tenants](/multi-tenancy/dynamic-tenants)
- [AmbitenClient](/reference/api/ambiten-client)
