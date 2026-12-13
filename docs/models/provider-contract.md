---
title: Provider Contract
description: Understand how DbProvider resolves MongoDB database, client, and session infrastructure for AmbitenModel, scoped execution, and tenant-aware runtime operations.
---

# Provider Contract

The provider contract defines how `AmbitenModel` obtains the MongoDB infrastructure required to execute an operation. It separates the **model's operation and collection responsibilities** from the **database, client, and session resources** needed to execute them.

A provider is an initialized object implementing `DbProvider`. In most applications, this is an `AmbitenClient` or a provider scoped through supported helpers such as `withTenant(...)`, `withDatabase(...)`, or `withScope(...)`.

> **Models coordinate persistence operations and select their collection boundary. Providers resolve database infrastructure. Runtime rules determine which scopes are permitted.**

A provider does not define the model's collection, authenticate the caller, or grant permission to cross tenant boundaries. The `DbProvider` interface remains deliberately small; explicit relationship resolution and tenant-isolation rules do not require relationship-specific provider methods.

<DocOverviewCards
  eyebrow="Infrastructure Boundary"
  title="Providers resolve infrastructure; models coordinate operations."
  description="DbProvider gives AmbitenModel a stable database, client, and session contract. AmbitenClient can serve beneath a model or be used directly through its supported context-aware APIs."
  accent="#6d5dfc"
  :signals='[
    "Database resolution",
    "MongoDB client access",
    "Session support",
    "Effective ModelContext",
    "Scoped infrastructure"
  ]'
  :cards='[
    {
      "label": "Separation",
      "title": "Operation behavior stays with the model",
      "text": "The model owns collection selection, schema participation, middleware, and operation coordination. The provider supplies MongoDB database, client, and session capabilities."
    },
    {
      "label": "Context-Aware",
      "title": "Infrastructure follows an effective operation scope",
      "text": "Tenant identity and supported context overrides influence resolution, but context values and scoped providers are not authorization grants."
    },
    {
      "label": "Progressive",
      "title": "One client supports direct and model-driven usage",
      "text": "AmbitenClient remains a supported direct execution surface and can also implement DbProvider for schema-bound AmbitenModel operations."
    }
  ]'
  :flow='[
    {
      "label": "Model",
      "title": "Coordinates operation and collection"
    },
    {
      "label": "Provider",
      "title": "Resolves database / client / session"
    },
    {
      "label": "Client",
      "title": "Provides MongoDB access"
    },
    {
      "label": "MongoDB",
      "title": "Executes persistence"
    }
  ]'
/>

## Core Responsibility

A provider resolves infrastructure that an operation is allowed to use. Its responsibilities may include:

- returning a MongoDB `Db` for the effective database scope,
- exposing the corresponding `MongoClient` when needed,
- creating a `ClientSession` when the runtime establishes a compatible transaction boundary,
- applying supported fixed, database-scoped, or tenant-scoped infrastructure configuration.

`AmbitenModel` retains responsibility for:

- its configured collection and supported collection overrides,
- schema behavior, validation, and middleware,
- preparing and coordinating model operations,
- executing operations and processing results,
- explicit relationship resolution through its supported model APIs.

The separation is conceptual, not an additional network hop:

```text
AmbitenModel
    ↓ effective operation context
DbProvider
    ↓ database / client / session
MongoDB infrastructure
    ↓ model-selected collection and operation
MongoDB
```

## Contract Shape

The provider contract remains:

```ts
export interface DbProvider {
  db(ctx?: ModelContext): Promise<Db>;
  client?(ctx?: ModelContext): Promise<MongoClient>;
  startSession?(ctx?: ModelContext): Promise<ClientSession>;
}
```

| Capability | Role |
| --- | --- |
| `db(ctx?)` | Required. Resolves the MongoDB database associated with the supplied scope. |
| `client?(ctx?)` | Optional. Exposes the corresponding MongoDB client when required by the runtime. |
| `startSession?(ctx?)` | Optional. Creates a session when the provider supports session-dependent execution. |

`DbProvider` does not declare `populateOne()`, `populateMany()`, collection-specific query APIs, authorization checks, or tenant discovery. Those functions belong to the relevant model and runtime layers.

An implementation that omits an optional capability should not be assumed to support the corresponding operation. In particular, transaction support depends on compatible client and session capabilities, not on the existence of `db()` alone.

## Why the Contract Is Small

`AmbitenModel` can depend on one stable contract whether a provider represents:

- a fixed database,
- a context-aware `AmbitenClient`,
- a database-scoped or tenant-scoped provider view,
- infrastructure resolved dynamically through `MultiTenantManager`,
- a custom `DbProvider` implementation.

The interface describes *what infrastructure can be obtained*, not every policy that decides whether an operation should proceed.

## ModelContext and Provider Resolution

`ModelContext` carries operation-specific information relevant to model execution and infrastructure resolution. Depending on the operation, this can include `tenantId`, `requestId`, `dbName`, `collectionName`, `session`, and supported model controls.

Conceptually, the model derives its effective context from:

```text
supported explicit operation inputs
            ↓
active AmbitenContext
            ↓
model configuration / defaults
            ↓
effective ModelContext
```

Higher-precedence values take effect only where the public operation contract permits an override. **Precedence is not permission:** supplying a value does not automatically authorize access to another tenant, database, or collection.

During model execution, the provider receives the relevant effective context:

```ts
// Conceptual infrastructure resolution inside the model runtime
const db = await provider.db(ctx);
```

For an explicitly scoped infrastructure workflow, a provider may also be called directly:

```ts
const db = await provider.db({
  tenantId: "tenant-a",
  dbName: "tenant_a_db"
});
```

This illustrates the contract, not an authentication or authorization mechanism. An application should establish a trusted execution boundary and enforce its access rules before allowing arbitrary scope changes.

See [Context Binding](/models/context-binding) for the effective-context model.

## Context Resolution Before the Provider

The provider is not responsible for discovering the tenant of an incoming request.

```text
TenantResolver / trusted explicit execution
            ↓
AmbitenContext
            ↓
AmbitenModel
            ↓
Effective ModelContext
            ↓
Runtime scope validation / enforcement
            ↓
DbProvider
            ↓
MongoDB infrastructure
```

The division is:

- **TenantResolver:** identifies the tenant at the execution boundary.
- **AmbitenContext:** carries execution-scoped state.
- **AmbitenModel:** resolves the effective model-operation context and coordinates operation behavior.
- **Runtime enforcement:** determines which tenant and namespace scopes are permitted under the configured rules.
- **DbProvider:** resolves infrastructure satisfying that permitted scope.
- **MultiTenantManager:** owns registered and dynamically resolved tenant infrastructure when tenancy is configured.

A provider should not inspect framework request objects to independently determine the caller's tenant.

## How Models Use Providers

A model receives a provider as part of its structural definition:

```ts
const client = new AmbitenClient({
  uri: process.env.MONGODB_URI,
  options: {
    dbName: "pdf-saas"
  }
});

await client.connect();

const UserModel = new AmbitenModel({
  collectionName: "users",
  schema: userSchema,
  provider: client
});
```

The example follows the documented `AmbitenClient` initialization pattern; applications should validate required environment configuration before constructing the client.

The model definition remains stable across operations:

```ts
await UserModel.find({});
```

Conceptually, execution combines provider resolution with the model's collection boundary:

```ts
// Illustrative internal flow, not an additional public API
const db = await provider.db(ctx);
const collection = db.collection(
  ctx.collectionName ?? modelCollectionName
);
```

The runtime must first validate that any explicit database or collection override is supported and permitted. A provider's ability to return a `Db` is not by itself proof that an override is authorized.

## Collection Ownership

The provider resolves the database; the model selects the collection for its operation.

```text
AmbitenModel
  ├── collectionName: "users"
  ├── schema and middleware
  └── operation coordination

DbProvider
  ├── database
  ├── MongoDB client (optional)
  └── session creation (optional)
```

A supported `ModelContext.collectionName` override can affect the operation's effective collection. It does **not** redefine the model or create an unrestricted path to any protected namespace.

Collection selection remains subject to runtime rules. Custom providers should not silently remap an operation into a different tenant's database or substitute an unrelated persistence target when resolution fails.

## AmbitenClient as a Provider and Direct Execution Surface

`AmbitenClient` serves two distinct purposes.

**Provider role:** it supplies infrastructure beneath a model:

```text
Application
    ↓
AmbitenModel
    ↓
DbProvider (AmbitenClient)
    ↓
MongoDB
```

**Direct runtime role:** its supported context-aware static and instance APIs allow direct database workflows without requiring schema-bound models:

```text
Application / AmbitenContext
    ↓
AmbitenClient
    ↓
MongoDB
```

Direct client usage is valid for tutorials, scripts, small services, maintenance operations, and gradual adoption. It does not automatically mean that the full `AmbitenModel` schema, middleware, or explicit relationship-resolution lifecycle has executed.

## Fixed, Scoped, and Runtime-Aware Providers

### Static Infrastructure

A straightforward application can use a provider tied to an initialized database connection:

```ts
const client = await createAppClient();

const UserModel = new AmbitenModel({
  collectionName: "users",
  schema: userSchema,
  provider: client
});
```

Here, `createAppClient()` represents an application-defined initialization helper, not a required Ambiten export.

There is no requirement to introduce multi-tenancy before the model API is useful.

### Database-Scoped Providers

A supported scoped helper can bind a provider view to a known database:

```ts
const provider = client.withDatabase("analytics");
```

This is useful for explicitly separated databases. Its scope should still be consistent with application access rules and any active runtime boundary.

### Tenant-Scoped Providers

A provider can intentionally be scoped for work that targets a known tenant:

```ts
const tenantProvider = client.withTenant("tenant-a");

const UserModel = new AmbitenModel({
  collectionName: "users",
  schema: userSchema,
  provider: tenantProvider
});
```

This pattern is useful for controlled jobs, scripts, maintenance tasks, and dedicated tenant workers. `withTenant(...)` selects a tenant-scoped infrastructure view; **it does not authenticate a caller or grant permission to that tenant**.

### Additional Scoped Configuration

Where supported, `withScope(...)` can express a broader predefined infrastructure scope:

```ts
const provider = client.withScope(/* supported scope */);
```

Use the current API reference for the exact scope input shape. A scoped view should not be mistaken for an exception to tenant or namespace isolation.

### Runtime-Aware Providers

A model can also use a provider that resolves infrastructure from the effective context at operation time:

```text
Request / job
    ↓
AmbitenContext
    ↓
AmbitenModel
    ↓ effective ModelContext
DbProvider
    ↓
Tenant / database infrastructure
```

The model need not be recreated for each request, tenant, or transaction.

## Tenant-Aware Infrastructure

When `tenantId` is present in a permitted effective context, infrastructure may be resolved through `MultiTenantManager`:

```text
Effective ModelContext.tenantId
            ↓
MultiTenantManager
            ↓
registered tenant?
    ├── yes → existing configuration
    └── no  → TenantConfigResolver (if configured)
                    ↓
                registration
            ↓
tenant client and database
```

A missing or unresolved tenant must not silently fall back to another tenant's database. Tenant discovery and connection lifecycle belong to the multi-tenant runtime, not the `DbProvider` interface itself.

See [MultiTenantManager](/multi-tenancy/multi-tenant-manager) and [Dynamic Tenants](/multi-tenancy/dynamic-tenants).

## Provider Resolution and Tenant Isolation

The ability to request `db({ tenantId, dbName })` is not an authorization capability. Tenant identity, a configured scoped provider, and a relationship declaration all describe *intended scope*, not independently granted access.

A protected execution path must apply the runtime's isolation rules before using the resolved persistence resources. That includes validation of supported database and collection overrides and rejection of unauthorized cross-tenant or protected-namespace access.

```text
Effective ModelContext
       ↓
Validate permitted tenant / database / collection scope
       ├── denied → reject operation
       └── allowed
             ↓
          DbProvider
             ↓
          MongoDB
```

A custom provider can return arbitrary MongoDB handles; the `DbProvider` TypeScript interface alone cannot guarantee secure isolation. An application integrating custom providers must preserve the runtime's access checks and must not expose raw provider methods as an unrestricted tenant-switching API.

## Provider Participation in Relationship Resolution

Ambiten relationship metadata can distinguish ordinary `ObjectId` references from tenant-qualified `TenantReference<T>` values. Declared `Relationship<T>` metadata describes the intended relationship; it does not automatically perform population, joins, or cascading changes.

Explicit model operations such as `populateOne()` and `populateMany()` may require infrastructure for a permitted related-data scope. The model/runtime relationship-resolution path determines whether the reference is valid and whether that scope is authorized; providers supply database and client infrastructure only after the applicable rules have been satisfied.

```text
Explicit relationship resolution
             ↓
Reference metadata + effective ModelContext
             ↓
Tenant / relationship authorization and scope checks
       ├── denied → reject
       └── allowed
             ↓
Provider resolution for permitted target
             ↓
Related document retrieval
             ↓
Return to caller's execution scope
```

Where supported cross-tenant resolution temporarily enters a different execution scope, the surrounding caller context must be preserved and restored. The provider does not decide which relationships may cross tenant boundaries and needs no `populate` method in its interface.

Normal aggregation and relationship resolution are not interchangeable. Protected namespaces and cross-tenant access restrictions must not be bypassed through direct aggregation joins or provider-level database switching.

## Transaction Sessions

The optional `startSession(ctx?)` capability exposes a way for the surrounding transaction runtime to create a MongoDB session:

```ts
const session = await provider.startSession?.(ctx);
```

This is a capability illustration, not a recommendation to create a session for every model operation. When a compatible session is already active, participating operations should use it through their effective context.

```text
Transaction boundary
        ↓
Compatible ClientSession
        ↓
AmbitenContext / effective ModelContext
        ↓
Model A → Model B
        ↓
Transaction boundary completes or aborts
```

A MongoDB session belongs to the client that created it. Operations in a transaction must use compatible client and session bindings. A tenant or provider change cannot be assumed to share the same transaction across different MongoDB clients or deployments.

`AmbitenModel` participates in the transaction. The enclosing transaction boundary owns commit, abort, and session lifecycle; `DbProvider.startSession()` does not by itself promise distributed or cross-tenant transactions.

See [Transactions](/core/transactions).

## Custom Provider Implementations

Applications may implement `DbProvider` directly, provided they satisfy its required database contract:

```ts
export interface DbProvider {
  db(ctx?: ModelContext): Promise<Db>;
  client?(ctx?: ModelContext): Promise<MongoClient>;
  startSession?(ctx?: ModelContext): Promise<ClientSession>;
}
```

When developing a custom provider:

- Implement `db(ctx?)` and expose optional client/session capabilities only when supported.
- Resolve resources consistently for the effective and authorized scope.
- Do not substitute another tenant's resources when configuration or resolution fails.
- Ensure any `ClientSession` belongs to the compatible MongoDB client.
- Keep tenant discovery, authentication, and authorization in their designated runtime or application layers.
- Preserve model collection ownership and do not absorb schema, query, or business behavior.

The interface establishes substitutability for infrastructure resolution; it is not a complete security or transaction implementation.

## Common Anti-Patterns

### Creating a MongoDB Client Per Operation

Avoid treating each call to `db(ctx?)` as a reason to create a new connection. Client resources are generally reusable, while `ModelContext` is operation-scoped. Tenant registration and lazy connection activation should be coordinated by the appropriate runtime manager.

### Putting Collection and Query Logic in the Provider

Avoid implementations that inspect all model schemas or choose collections based on hidden rules. The provider should resolve infrastructure; models own collection selection and operation behavior.

### Determining Request Identity in the Provider

Avoid passing raw Express, Fastify, GraphQL, or Lambda request objects into `DbProvider` merely to discover a tenant. Resolve and validate identity at the execution boundary.

### Treating Scope Helpers as Authorization

Avoid assuming that `withTenant(...)`, `withDatabase(...)`, `withScope(...)`, or an explicit `ModelContext` override gives arbitrary access to another tenant or protected namespace. Permission and infrastructure selection are distinct concerns.

### Changing Persistence Targets on Failure

An unresolved tenant or unavailable database should not silently route to a default or unrelated target. Fail through the appropriate runtime boundary instead.

### Assuming a Session Works Across Different Clients

A session from one MongoDB client is not a universal cross-client transaction handle. Preserve the transaction's client and scope compatibility.

### Treating Direct AmbitenClient Usage as Incorrect

Direct client usage is an intentional Ambiten execution path. Introduce `AmbitenModel` when schema binding, middleware, model policies, or explicit model relationship operations are useful.

## Runtime Relationship

<SignalFlow
  aria-label="Provider contract runtime relationship"
  :items='[
    "AmbitenModel",
    "DbProvider",
    "AmbitenClient",
    "MongoDB"
  ]'
/>

The model-based path is:

```text
Execution Boundary
      ↓
AmbitenContext
      ↓
AmbitenModel
      ↓
Effective ModelContext + runtime scope checks
      ↓
DbProvider / MultiTenantManager
      ↓
AmbitenClient
      ↓
MongoDB
```

The direct context-aware path remains:

```text
Application / AmbitenContext
      ↓
AmbitenClient
      ↓
MongoDB
```

Direct client access follows the applicable client/runtime contract; it should not be described as automatically traversing the model's schema or relationship-resolution lifecycle.

## Mental Model

```text
AmbitenModel
→ operation, schema behavior, and collection boundary

ModelContext
→ effective state for this operation, not authorization

DbProvider
→ database / client / optional session capabilities

MultiTenantManager
→ tenant configuration and infrastructure lifecycle

Runtime isolation rules
→ which tenant / namespace scopes are permitted

AmbitenClient
→ direct context-aware MongoDB access and provider capability

MongoDB
→ persistence
```

> **The model defines the operation. The runtime enforces the permitted scope. The provider resolves infrastructure. MongoDB executes the operation.**

## Summary

`DbProvider` remains a narrow infrastructure contract: `db(ctx?)`, optional `client(ctx?)`, and optional `startSession(ctx?)`. It supports fixed, scoped, and runtime-aware infrastructure while keeping model definitions stable.

For Ambiten v1.3.0, the important clarification is not a larger provider interface. It is the separation between **context-based resolution**, **explicit relationship operations**, and **authorization / tenant-isolation enforcement**. Authorized relationship resolution may reuse provider infrastructure, but provider methods do not grant permission or replace model-level relationship semantics.

`AmbitenClient` continues to support both direct context-aware usage and provider-backed model operations. Transaction participation must respect compatible MongoDB client and session boundaries.

> **Stable provider contract. Dynamic infrastructure resolution. Enforced execution boundaries.**

## Related Pages

- [AmbitenModel](/models/ambiten-model)
- [Defining Models](/models/defining-models)
- [Context Binding](/models/context-binding)
- [AmbitenSchema](/models/schema)
- [AmbitenClient](/reference/api/ambiten-client)
- [Transactions](/core/transactions)
- [Multi-Tenancy Overview](/multi-tenancy/overview)
- [Tenant Resolution](/multi-tenancy/tenant-resolver)
- [MultiTenantManager](/multi-tenancy/multi-tenant-manager)
- [Dynamic Tenants](/multi-tenancy/dynamic-tenants)
- [Execution Guarantees](/architecture/execution-guarantees)
- [Runtime Execution Flow](/architecture/runtime-execution-flow)
