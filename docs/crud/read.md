---
title: Read
description: Read schema-bound documents through AmbitenModel using effective ModelContext, configurable lifecycle visibility, tenant-aware infrastructure, transactions, and explicit relationship resolution.
---

# Read

Read operations retrieve documents through `AmbitenModel` without requiring application services to manually forward database, tenant, and transaction resources through every call.

An ordinary `find()` or `findOne()` call can participate in effective `ModelContext` resolution, configured query middleware, soft-delete visibility, tenant-aware infrastructure, compatible transaction sessions, and instrumentation.

> **The model coordinates the query. Runtime boundaries constrain its scope. MongoDB retrieves the permitted documents.**

## Read operations at a glance

| Operation or mechanism | Purpose | Important distinction |
| --- | --- | --- |
| `find()` | Retrieve matching documents | A broad filter may be expensive; results remain scoped to the permitted target |
| `findOne()` | Retrieve one matching document | A missing match must be handled by the caller according to the method's return contract |
| `withDeleted` / `onlyDeleted` | Control visibility under configured soft-delete behavior | Visibility controls do not grant tenant or application access |
| `populateOne()` / `populateMany()` | Explicitly resolve declared relationships where supported | Not automatic joins and not an authorization bypass |
| `AmbitenContext.withTransaction()` | Reuse a compatible transaction session | The enclosing transaction boundary manages completion |

The method and flag names here are retained from the existing Read documentation and relationship architecture. Verify exact overloads, middleware payloads, and return types against the installed `@ambiten/core` version before publishing copy-ready API examples.

## Finding documents

Use `find()` for multiple matching documents:

```ts
const users = await UserModel.find({
  active: true
});
```

A broad `find({})` may be appropriate for a small dataset or a controlled administrative workflow, but ordinary application reads should use meaningful filters and suitable pagination when necessary.

Use `findOne()` when the workflow requires one matching document:

```ts
const user = await UserModel.findOne({
  email: "alice@example.com"
});
```

A result depends on the selected method, model typing, projection, and supported post-operation processing. Do not assume that every read returns a fully hydrated, normalized document or that a missing `findOne()` match produces a document.

## Typical execution flow

<ReadOperationFlow />

The flow describes the **conceptual responsibilities**, not a promise of one universal internal callback order:

```text
Application query
      ↓
AmbitenModel read operation
      ↓
Effective ModelContext
      ↓
Configured query middleware / lifecycle rules
      ↓
Applicable read and namespace constraints
      ↓
Model collection + provider / tenant infrastructure
      ↓
MongoDB query (compatible session, when present)
      ↓
Supported result processing / instrumentation
      ↓
Method-specific output
```

A key requirement is that **the final query and resolved target**, including permitted changes made by pre-hooks, remain within the applicable execution boundary.

## Effective ModelContext

`AmbitenModel` resolves the persistence-facing state from the supported sources described in [Context Binding](/models/context-binding):

```text
Supported explicit operation context
               ↓
Active AmbitenContext
               ↓
Model defaults
               ↓
Effective ModelContext
```

This describes **value precedence, not access permission**. A caller cannot obtain access to another tenant merely by supplying a different `tenantId`, `dbName`, or `collectionName`.

For work outside an adapter-managed request, establish a trusted execution boundary explicitly:

```ts
await AmbitenContext.run(
  { tenantId: "tenant-a", requestId: "read-001" },
  async () => {
    return UserModel.find({ active: true });
  }
);
```

The example assumes the application already established that the executing principal may access `tenant-a`. Never treat an arbitrary user-supplied tenant identifier as authentication or authorization.

Operation-level overrides are useful in controlled workflows **where the public method signature supports them**, but they must still satisfy the runtime isolation contract.

## Middleware around reads

Read middleware can prepare query filters and other persistence-level behavior, such as default constraints, normalization, lifecycle visibility, logging, and instrumentation.

The existing documentation uses this pattern:

```ts
userSchema.pre("find", async (ctx) => {
  ctx.filter = {
    $and: [
      ctx.filter ?? {},
      { active: true }
    ]
  };
});
```

This combines a caller filter with an additional predicate rather than replacing it. The example illustrates the hook style shown in the existing page; confirm the current hook event name and the `ctx.filter` mutation contract before adopting it.

Configured soft-delete policies may instead use model-level hooks such as `beforeFind` and `beforeFindOne`; do not assume every middleware API or model operation shares one callback signature.

### Middleware is not the authorization boundary

An application-added `$match`-like condition or query filter is not, by itself, a substitute for the runtime's tenant and namespace enforcement. In particular:

- A pre-hook must not be able to replace or weaken a protected tenant constraint.
- A caller-supplied `$or`, `$expr`, or other valid MongoDB predicate must not bypass required tenant discrimination in a shared collection.
- The final effective filter and the selected database/collection must be evaluated under the configured access rules.

For a shared-collection design, adding required tenant predicates with an `$and` composition is safer than naively spreading an untrusted filter over a protected field. The actual policy must be enforced by the intended trusted layer, not delegated to arbitrary application middleware.

## Tenant-aware reads and isolation

For a configured tenant-aware model, the active tenant identity may participate in resolving its database or collection infrastructure:

```text
Trusted execution boundary
          ↓
AmbitenContext / effective ModelContext
          ↓
Applicable read authorization and isolation policy
          ↓
Provider / MultiTenantManager
          ↓
Permitted client, database and model collection
          ↓
MongoDB read
```

Tenant-aware routing and tenant authorization are distinct responsibilities. The presence of a `tenantId` in context does not prove that the caller is entitled to read that tenant's data.

### Separate databases versus shared collections

In a **database-per-tenant** architecture, the permitted resolved database provides an important part of the data boundary. In a **shared-collection** architecture, trusted tenant predicates or another enforced partitioning mechanism must also restrict the documents returned.

Do not assume Ambiten automatically injects document-level tenant predicates merely because `tenantId` is available in context. Confirm the configured storage topology and actual query-enforcement path.

### Strict-isolation expectations

Where strict isolation is configured and supported for the read path, an unauthorized tenant or namespace target should be rejected rather than silently redirected. The final effective query must not permit reads beyond the authorized boundary.

These are **requirements to verify against the current implementation**, not a blanket guarantee for every release or every custom provider. Include ordinary reads, reads after middleware mutation, and shared-collection filter composition in regression testing.

## Soft-delete visibility

When a model has **configured** soft-delete behavior, normal reads can exclude deleted documents. A deleted-state field alone does not necessarily activate that policy.

The Read documentation uses these supported intent flags:

```ts
// Normal model visibility under the configured lifecycle policy.
await UserModel.find({});

// Include records that the default deleted-state filter would hide.
await UserModel.find({}, { withDeleted: true });

// Restrict the query to deleted records.
await UserModel.find({}, { onlyDeleted: true });
```

For example, a configured lifecycle hook may interpret these flags by applying an `isDeleted` condition. The actual field names and predicates depend on the configured soft-delete policy.

| Mode | Intended visibility under configured soft-delete behavior |
| --- | --- |
| Default | Normally active documents; deleted documents excluded where configured |
| `withDeleted: true` | Do not apply the default deleted-state exclusion; keep other query criteria |
| `onlyDeleted: true` | Target records in the configured deleted state |

These modes do **not** remove authorization requirements, tenant restrictions, or a caller's other filters. If both flags are supplied, verify the precise precedence implemented by the lifecycle policy rather than assuming universal behavior.

See [Soft Delete](/features/soft-delete) and [Delete](/crud/delete) for lifecycle configuration and restore operations.

## Transaction-aware reads

A read may participate in an active MongoDB transaction when its resolved provider and client are compatible with the active session:

```ts
await AmbitenContext.withTransaction(async () => {
  const user = await UserModel.findOne({
    email: "alice@example.com"
  });

  // Other participating model operations can use the same session.
  return user;
});
```

The transaction boundary owns session management, commit, and abort behavior. `findOne()` does not independently create or complete the enclosing transaction. A transaction session cannot be assumed compatible with an unrelated MongoDB client or an independently selected tenant connection.

Use transactional reads when the application requires the consistency properties of the surrounding MongoDB transaction, not as a default performance strategy for all queries.

## Reading related documents explicitly

The newer Ambiten relationship architecture distinguishes:

| Reference concept | Responsibility |
| --- | --- |
| `ObjectId` | Stores a document identifier interpreted within a relevant namespace |
| `TenantReference<T>` | Expresses a tenant-qualified reference |
| `Relationship<T>` | Declares relationship metadata and its intended scope |

Ordinary `find()` and `findOne()` calls should **not** be described as automatically populating relationship fields. Related records are resolved through explicit, supported `populateOne()` or `populateMany()` operations where configured.

An explicit population request is not automatically authorized because its source document contains a `TenantReference<T>` or its schema declares a cross-tenant relationship. Any allowed cross-tenant resolution must pass the relevant authorization and isolation rules and preserve the calling context after the scoped operation completes or fails.

Do not equate this operation with a raw `$lookup` aggregation stage. MongoDB's join capability does not override the strict namespace rules described in [Aggregate](/crud/aggregate).

See [AmbitenModel](/models/ambiten-model#explicit-relationship-resolution) and [Defining Models](/models/defining-models#defining-relationships). The exact population method signatures belong in the API reference.

## Result processing and response shaping

Configured post-hooks and instrumentation may observe a query's outcome. A read result can reflect the document type, query method, selected fields, and supported post-processing behavior.

For example, `find()` conceptually returns a collection of matching results, while `findOne()` returns a single-result form with a no-match case. The exact types and whether documents are transformed depend on the installed model implementation.

**Do not promise a universal “normalized document” output.** Any normalization must come from an actual configured or documented behavior, not from the fact that a read passes through `AmbitenModel`.

### Caching and related execution paths

Read caching, when explicitly supported and configured for a particular operation, is a separate result-reuse concern. Do not imply that ordinary `find()` calls are cached automatically.

For tenant-aware caches, cache keys and stored result scopes must be partitioned appropriately; one tenant must not receive another tenant's read result because of a shared cache key. A cache hit must not be treated as a way around the applicable authorization policy.

## Query design and performance

MongoDB still determines the cost of query execution. In application code:

- Prefer selective filters and indexes for common lookup, sort, and lifecycle predicates.
- Limit large result sets through supported pagination or batching patterns.
- Use projections when the caller only needs part of the document; verify the exact model option signature first.
- Monitor broad collection scans and the cost of middleware-added predicates.
- Prefer [Aggregate](/crud/aggregate) for genuinely analytical or transformation-heavy workloads rather than forcing them into ordinary reads.

Runtime-aware execution provides consistent context handling; it does not automatically make an unindexed query inexpensive.

## Common read patterns

A normal filtered read:

```ts
const activeUsers = await UserModel.find({ active: true });
```

A single-record lookup:

```ts
const user = await UserModel.findOne({
  email: "alice@example.com"
});
```

A read within a trusted background-job boundary:

```ts
await AmbitenContext.run(
  { tenantId: "tenant-a", requestId: "job-read-42" },
  async () => UserModel.find({ status: "queued" })
);
```

A deleted-only read under configured soft-delete behavior:

```ts
const deletedUsers = await UserModel.find(
  {},
  { onlyDeleted: true }
);
```

## Recommended regression checks

Before describing strict isolation as guaranteed in a published release, test the following cases against the actual `@ambiten/core` build:

1. Normal `find()` and `findOne()` within a permitted tenant scope.
2. Rejection of an unauthorized explicit tenant or database override.
3. Shared-collection filters containing `$or` or equivalent expressions that attempt to escape a required tenant predicate.
4. Pre-middleware attempting to alter or remove a protected filter after an earlier check.
5. Correct `withDeleted` and `onlyDeleted` visibility without weakening tenant permissions.
6. Transactional reads using a compatible session; mismatched-client behavior.
7. Concurrent reads for different tenants using the same model definition without context leakage.
8. Explicit relationship population with an authorized target and a rejected unauthorized target.
9. Calling-context preservation after successful or failed cross-tenant relationship resolution.
10. Tenant-specific cache behavior, if a supported read caching path is enabled.

These scenarios are **verification guidance**, not claims that the existing release has passed every case.

## Summary

`AmbitenModel` provides a schema-bound, context-aware surface for reading MongoDB documents. It coordinates ordinary queries with effective `ModelContext`, configured middleware and lifecycle rules, provider resolution, transaction participation, and instrumentation.

The essential boundaries remain separate:

```text
Context establishes execution state.
Model coordinates the read operation.
Runtime policy constrains the permitted scope.
Provider resolves persistence resources.
MongoDB executes the query.
Explicit population resolves related documents where authorized.
```

> **Read queries remain simple. Their execution scope remains explicit and enforceable.**

## Related pages

- [AmbitenModel](/models/ambiten-model)
- [Defining Models](/models/defining-models)
- [Context Binding](/models/context-binding)
- [Provider Contract](/models/provider-contract)
- [Schema](/models/schema)
- [Aggregate](/crud/aggregate)
- [Delete](/crud/delete)
- [Soft Delete](/features/soft-delete)
- [Transactions](/core/transactions)
- [Middleware](/core/middleware)
- [Execution Guarantees](/architecture/execution-guarantees)
