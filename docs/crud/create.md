---
title: Create
description: Create and bulk-insert schema-bound documents with AmbitenModel using runtime defaults, validation, middleware, authorized tenant scope, and compatible MongoDB transactions.
---

# Create

Create operations insert new documents through `AmbitenModel` while participating in the active Ambiten execution boundary.

A call such as `UserModel.create(data)` can be more than a raw MongoDB insert: where configured, the model coordinates schema preparation, defaults, validation, middleware, effective `ModelContext`, tenant-aware infrastructure, transaction participation, and instrumentation.

> **The schema defines document rules. The model coordinates creation. Runtime boundaries constrain the write. MongoDB persists it.**

## Create operations at a glance

| Operation | Purpose | Important distinction |
| --- | --- | --- |
| `create()` | Insert a document through the model | Schema and middleware behavior depend on configuration |
| `bulkInsert()` | Insert a batch of documents | Do not assume it runs the same hooks or validations as repeated `create()` calls |
| `AmbitenContext.run()` | Establish execution-scoped state around a creation workflow | Context identity alone is not authorization |
| `AmbitenContext.withTransaction()` | Execute compatible writes within a transaction boundary | The boundary owns commit and abort, not `create()` |

The method names above are preserved from the existing Create documentation. Argument overloads, hook payloads, and bulk-write behavior should be verified against the installed `@ambiten/core` release before publication.

## Basic creation

```ts
await UserModel.create({
  name: "Alice",
  email: "alice@example.com"
});
```

The model uses its configured schema and collection definition, resolves the effective operation context, and uses the provider path to reach MongoDB. Depending on the configured runtime path, defaults, middleware, validation, and instrumentation can participate.

A model definition remains shared across operations. It does **not** need to be recreated when the current tenant, request, or transaction changes.

## Typical execution flow

<CreateOperationFlow />

The diagram is a **conceptual** description, not a guarantee of the internal order of every hook or validation callback:

```text
Document input
     ↓
AmbitenModel.create()
     ↓
Effective ModelContext
     ↓
Schema preparation / runtime defaults / configured pre-hooks
     ↓
Applicable validation and final write checks
     ↓
Tenant, namespace, and protected-field enforcement
     ↓
Model collection + provider infrastructure
     ↓
MongoDB insert (compatible transaction session, if any)
     ↓
Supported post-hooks / instrumentation
     ↓
Method-specific result
```

A critical security property is that the **final effective document and persistence target** must satisfy the applicable write constraints. If pre-hooks can mutate a document, an earlier check of the original input is not by itself sufficient. The exact order and coverage must be verified in the implementation and regression tests.

## Schema validation and document preparation

`AmbitenSchema` defines the structural contract used by the model. A creation path can apply configured rules such as:

- Required fields and field-type validation.
- Normalization and schema-level defaults.
- Synchronous or asynchronous validators, where supported.
- Persistence-oriented middleware and lifecycle settings.

For example, with a schema that requires `name` and `email`, an incomplete payload should be handled according to the model's actual validation contract:

```ts
await UserModel.create({
  name: "Alice",
  email: "alice@example.com"
});
```

**Do not assume** that every `create()` path always invokes every asynchronous validator or that a `bulkInsert()` has identical validation semantics. Those guarantees depend on the installed implementation and the configured schema behavior.

### Runtime-evaluated defaults

Where the schema supports runtime defaults, the value is resolved for the document's creation execution rather than treated as a single static value captured when the shared schema was declared.

For example, a generated timestamp, identifier, or value derived from the active execution context may need to vary between created documents. The exact `$runtime` syntax and default-evaluation ordering belong in the [Schema](/models/schema) reference; do not assume those defaults run on every raw MongoDB insertion path.

## Middleware around creation

Creation is a natural boundary for timestamp enrichment, normalization, and other persistence-oriented behavior. The existing documentation uses this hook pattern:

```ts
userSchema.pre("create", async (ctx) => {
  if (ctx.doc) {
    ctx.doc.createdAt = new Date();
  }
});
```

A post-hook may observe the operation's result:

```ts
userSchema.post("create", async (ctx) => {
  console.log("Create operation completed", ctx.result);
});
```

These samples retain the original documented hook names and properties; check the current middleware callback contract before relying on the exact shape of `ctx.doc` or `ctx.result`.

**Security note:** application authorization should not depend solely on mutable pre-hook behavior. If a hook changes tenant-identifying fields, reference values, or other protected data, the final persisted document still needs to satisfy the applicable runtime policy. A post-hook does not by itself make the database write reversible or guarantee delivery of an external side effect.

## Effective ModelContext

The existing model architecture describes supported context precedence as:

```text
Supported explicit operation context
               ↓
Active AmbitenContext
               ↓
Model defaults
               ↓
Effective ModelContext
```

Precedence describes how supported values are resolved; **it is not a permission model**. Supplying `tenantId`, `dbName`, or `collectionName` does not independently authorize a write to that tenant or namespace.

For request-driven execution, the trusted adapter or application boundary should establish the appropriate context before calling the model. Outside a framework adapter, the same pattern can be established explicitly:

```ts
await AmbitenContext.run(
  { tenantId: "tenant-a", requestId: "seed-001" },
  async () => {
    return UserModel.create({
      name: "Alice",
      email: "alice@example.com"
    });
  }
);
```

An explicitly supplied operation context may be useful in scripts or administration workflows **where the method signature supports it**. Prefer the established execution boundary when the tenant and transaction state are already available. See [Context Binding](/models/context-binding).

## Tenant-aware creation and isolation

The same model can participate in writes for different tenants without maintaining mutable request state on the shared model instance:

```text
Trusted execution boundary
          ↓
AmbitenContext / effective ModelContext
          ↓
Applicable authorization and isolation policy
          ↓
Provider / MultiTenantManager
          ↓
Permitted tenant database + model collection
          ↓
MongoDB insert
```

**Tenant-aware routing is distinct from tenant authorization.** The model's use of a tenant-specific database or client does not prove that the caller is entitled to write to that tenant.

Where strict isolation is enabled and supported by the operation path, write enforcement should reject attempts to target a conflicting tenant, protected database, or collection. It should also protect any tenant identity embedded within the document. An unauthorized operation must not be rerouted silently to a different target.

### Shared-collection and separate-database layouts

In a **separate-database** topology, permitted tenant infrastructure and namespace resolution can provide a key part of the isolation boundary. In a **shared-collection** topology, the inserted document also needs a trusted tenant identity or other enforced partitioning mechanism: choosing a shared database does not prevent one tenant from supplying another tenant's identity in a new document.

Applications should not rely on the caller's raw `tenantId` field as proof of ownership. The actual stored identity must be reconciled with the trusted execution scope under the configured security rules.

The exact strict-isolation enforcement points are implementation-dependent. Confirm that the current `create()` and bulk insertion paths apply them, including after middleware and default processing.

## Relationship fields on creation

A schema may declare relationship metadata or fields that store references to other documents. The updated model architecture distinguishes:

| Type | Meaning on a newly created document |
| --- | --- |
| `ObjectId` | An ordinary document identifier interpreted within an applicable collection/tenant scope |
| `TenantReference<T>` | A reference that explicitly identifies a document together with its tenant |
| `Relationship<T>` | Schema metadata describing a relationship and its intended scope |

A `TenantReference<T>` is **not** an authorization token. Declaring a `same-tenant` or `cross-tenant` relationship does not automatically authorize access to its target, resolve it, create the related document, or cascade a future update/delete.

Creation persists reference data according to the schema and configured write rules. Reading related records is a separate, explicit operation through the supported `populateOne()` or `populateMany()` APIs. For details, see [Defining Models](/models/defining-models#defining-relationships) and [AmbitenModel](/models/ambiten-model#explicit-relationship-resolution).

When references or protected ownership fields can be modified by middleware or document defaults, validate their final values against the applicable isolation rules before persistence. Whether foreign-reference existence is checked during creation is a **separate contract** and should not be assumed without an explicit implementation guarantee.

## Transaction-aware creation

Create operations may participate in a MongoDB transaction when an active transaction boundary and compatible infrastructure are available:

```ts
await AmbitenContext.withTransaction(async () => {
  await UserModel.create({
    name: "Alice",
    email: "alice@example.com"
  });

  await AuditLogModel.create({
    action: "USER_CREATED"
  });
});
```

Participating operations use the active session according to Ambiten's transaction contract. The enclosing boundary manages commit, abort, and session lifecycle; an individual `create()` call does not commit independently.

The session must be compatible with the MongoDB client and deployment used by the participating writes. **Do not infer distributed atomicity across unrelated tenant clients, external systems, message queues, or email delivery.** A transaction rollback only covers the participating transactional MongoDB operations.

See [Transactions](/core/transactions).

## Bulk insertion

For batch-oriented creation, the existing documentation exposes `bulkInsert()`:

```ts
await UserModel.bulkInsert([
  { name: "Alice", email: "alice@example.com" },
  { name: "Bob", email: "bob@example.com" }
]);
```

Batch insertion can be appropriate for seeding, importing, migration work, and worker jobs. However, a bulk method is **not automatically equivalent** to calling `create()` once for each document.

Confirm the method's actual rules for:

- Per-document schema defaults and validation, including asynchronous checks.
- Pre/post middleware and operation-specific hooks.
- Partial success, ordering, and errors when one insert fails.
- Transaction-session support and result shape.
- Tenant/namespace enforcement for every document, not only the batch's first item.

A bulk insert by itself is not necessarily an all-or-nothing transaction. Use a supported transaction boundary where atomicity across multiple writes is required and permitted by the deployment.

## Returned result and error behavior

The Create page previously illustrated a returned document such as:

```json
{
  "_id": "64f...",
  "name": "Alice",
  "email": "alice@example.com"
}
```

Treat this as **illustrative**. The actual method return type may reflect normalized values, generated identifiers, or implementation-specific wrapping. Do not promise that `create()` always returns exactly the original document or a fully populated relationship graph.

Creation may fail before or during persistence because of schema validation, middleware errors, denied runtime scope, connection failures, duplicate-key constraints, transaction errors, or MongoDB write errors. The caller should handle the method's actual error contract rather than interpreting every rejection as a validation problem.

In particular, retries must account for possible prior completion: a network error does not always prove that MongoDB never accepted the write. Unique constraints, stable identifiers, or an application idempotency strategy may be needed for retryable workflows.

## Best practices

- Define reusable document rules in `AmbitenSchema`; use model creation rather than duplicating persistence logic across services.
- Ensure runtime defaults and middleware changes produce a valid final document and do not escape trusted tenant boundaries.
- Treat `ModelContext` as execution state, not authentication or authorization.
- Prefer explicit, trusted tenant boundaries for workers, scripts, and requests; avoid attaching arbitrary tenant overrides to each call.
- Keep relationship declarations distinct from reference resolution and access permissions.
- Use `bulkInsert()` when its distinct error, validation, and hook semantics suit the workload.
- Use transactions for compatible MongoDB writes that must succeed or fail as a unit, and design external side effects separately.
- Use appropriate unique indexes and idempotency controls for concurrent or retried creation.

## Recommended regression checks

Before presenting the newer isolation behavior as guaranteed, verify at least the following paths against the installed `@ambiten/core` release:

1. A valid single-document create uses the permitted tenant database and model collection.
2. Explicit database/collection/tenant overrides cannot escape a configured strict boundary.
3. A supplied document tenant identity that conflicts with trusted context is rejected in shared storage.
4. A pre-hook cannot change a previously valid payload into an unauthorized final write.
5. Runtime defaults are evaluated per document, including within bulk insertion if the API promises that behavior.
6. Allowed and denied `TenantReference<T>` values follow the configured creation policy; a declaration alone does not authorize access.
7. Transactional create operations use a compatible session and abort with the enclosing transaction when appropriate.
8. Bulk insertion validates and enforces isolation for every document, with documented partial-failure semantics.
9. Duplicate-key conflicts and retries do not silently produce logically duplicated records.

These are **verification scenarios**, not claims that every check already passes or that every policy is enabled by default.

## Summary

`AmbitenModel.create()` is the schema-bound entry point for a new document. It may combine configured defaults, validation, middleware, an effective `ModelContext`, tenant-aware infrastructure, and transaction participation before MongoDB persists the write.

```text
Application intent
       ↓
AmbitenModel.create()
       ↓
Effective context + schema behavior
       ↓
Applicable validation and boundary enforcement
       ↓
Provider / tenant infrastructure
       ↓
MongoDB insert
       ↓
Supported result processing
```

> **Define the document contract once. Resolve execution per operation. Persist only within the permitted scope.**

## Related pages

- [Schema](/models/schema)
- [AmbitenModel](/models/ambiten-model)
- [Defining Models](/models/defining-models)
- [Context Binding](/models/context-binding)
- [Provider Contract](/models/provider-contract)
- [Read](/crud/read)
- [Update](/crud/update)
- [Delete](/crud/delete)
- [Transactions](/core/transactions)
- [Middleware](/core/middleware)
- [Execution Guarantees](/architecture/execution-guarantees)
