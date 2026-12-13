# Update

Update operations modify documents through the `AmbitenModel` runtime rather than bypassing the context, schema, and infrastructure boundaries surrounding persistence.

An update combines a **selection filter** with a **mutation**. Depending on the method and configuration, execution may involve update middleware, schema-aware checks, effective `ModelContext`, tenant-aware infrastructure, transaction participation, and instrumentation.

> **The model coordinates the mutation. Runtime policy constrains its scope. MongoDB performs the write.**

## Update operations at a glance

| Method | Purpose | Result considerations |
| --- | --- | --- |
| `updateOne()` | Modify at most one matching document | Returns an update/write result rather than the updated document |
| `updateMany()` | Apply a mutation to matching documents | May affect multiple records; use carefully scoped filters |
| `findOneAndUpdate()` | Find and modify a single document | The returned document's before/after behavior depends on the method's supported options |
| `findOneAndUpsert()` | Find and update, or create when no match exists | May take a create path; understand the method's configured return and validation behavior |

The examples below retain the method names used in Ambiten's existing Update documentation. Verify option signatures against the installed `@ambiten/core` version before adding new positional arguments or driver options.

## Basic update

Use `updateOne()` when the application needs a targeted mutation:

```ts
await UserModel.updateOne(
  { email: "alice@example.com" },
  { $set: { name: "Updated" } }
);
```

A successful write call does not necessarily mean a document matched or that its stored values changed. Check the returned update result when the workflow depends on those distinctions.

Use `findOneAndUpdate()` when the workflow also needs a document result:

```ts
const result = await UserModel.findOneAndUpdate(
  { email: "alice@example.com" },
  { $set: { name: "Updated" } }
);
```

Do not assume the returned document is *after* the update without confirming the method's supported return-document option and default for the installed version.

For a deliberate multi-document mutation:

```ts
await UserModel.updateMany(
  { status: "pending" },
  { $set: { status: "processed" } }
);
```

A broad filter can affect far more data than intended. Authorization and tenant scope must be enforced independently of whether the filter looks selective.

## Typical execution flow

<UpdateOperationFlow />

The diagram shows a **conceptual** model-operation path, not a promise that every implementation uses the same internal function ordering:

```text
Application filter + mutation
           ↓
AmbitenModel update method
           ↓
Effective ModelContext
           ↓
Applicable middleware / mutation preparation
           ↓
Tenant, namespace, and mutation-boundary checks
           ↓
Model collection + provider infrastructure
           ↓
MongoDB write (compatible session when active)
           ↓
Supported post-operation hooks / instrumentation
           ↓
Method-specific write or document result
```

Validation, policy checks, and infrastructure resolution may have additional internal steps. A rejected operation should fail **before an unauthorized write reaches MongoDB**. Policy must apply to the final effective filter and mutation, including changes made by configured middleware.

## Effective context and runtime scope

`AmbitenModel` can combine supported operation inputs, the active `AmbitenContext`, and model defaults to resolve an effective `ModelContext`.

```text
Supported operation-level values
                ↓
Active AmbitenContext
                ↓
Model defaults
                ↓
Effective ModelContext
```

This represents **precedence**, not permission. An explicit `tenantId`, `dbName`, or `collectionName` value must still comply with applicable tenant and namespace isolation rules.

For ordinary request-aware execution, let the established runtime boundary carry the scope:

```ts
await AmbitenContext.run(
  { tenantId: "tenant-a", requestId: "update-001" },
  async () => {
    return UserModel.updateOne(
      { email: "alice@example.com" },
      { $set: { name: "Updated" } }
    );
  }
);
```

The `TenantResolver` or trusted entry boundary establishes identity; `AmbitenModel` does not authenticate the caller by inspecting the incoming HTTP or framework request. The provider and `MultiTenantManager` resolve the permitted database and client infrastructure. The model resolves its collection according to the effective operation contract.

See [Context Binding](/models/context-binding) and [Provider Contract](/models/provider-contract).

## Middleware and mutation preparation

Configured pre-middleware may normalize or enrich update operations. For example, the existing schema-hook pattern can maintain an `updatedAt` field:

```ts
userSchema.pre("updateOne", async (ctx) => {
  ctx.update.$set = {
    ...(ctx.update.$set || {}),
    updatedAt: new Date()
  };
});
```

This example assumes the existing `updateOne` hook context exposes a mutable `ctx.update` object, as documented in the original page. Confirm that hook shape for the installed release before applying it to other methods or update-pipeline forms.

Middleware is suitable for persistence-level concerns such as timestamps, normalization, auditing, and operation metadata. But **middleware modification must not make a mutation exempt from isolation checks**.

In particular, if pre-middleware alters a filter, changes a tenant identity field, or introduces an additional update operator, the final operation must still meet the applicable tenant and namespace policy.

Post-middleware can observe successful operation results and instrumentation can record timing or outcomes where configured. Do not assume every failed validation or rejected operation reaches the normal post-hook path.

## Update validation is not create validation

An update typically contains operators, not an entire replacement document:

```ts
{
  $set: { name: "Updated" }
}
```

Schema validation during creation does not imply that every partial update validates the entire resulting stored document. Distinguish:

- **Document validation:** checks a new or complete document against schema expectations.
- **Mutation validation:** checks the fields and operators being changed, as supported by the model/schema path.
- **Runtime boundary enforcement:** checks the permitted tenant, namespace, and protected identity constraints; it must not rely solely on optional validation hooks.

Check what each update method validates in the current implementation. In particular, updates involving `$unset`, `$rename`, update pipelines, or nested fields may have different supported handling from a simple `$set`.

## Tenant-aware update execution

A model definition can be reused across tenant-scoped operations:

```text
Trusted tenant identity
          ↓
AmbitenContext
          ↓
Effective ModelContext
          ↓
Applicable tenant / namespace policy
          ↓
Provider + MultiTenantManager
          ↓
Tenant database + model collection
          ↓
MongoDB update
```

Two distinct concerns must not be conflated:

1. **Tenant-aware routing** chooses the relevant infrastructure for the resolved tenant.
2. **Tenant isolation enforcement** rejects an operation that attempts to escape the permitted tenant or namespace.

In Ambiten's **opt-in strict-isolation configuration**, trusted tenant/database/collection mappings and mutation identity checks are intended to prevent conflicting scopes from reaching persistence. A mismatch may surface as `TenantIsolationError`. The precise checks depend on which strict-isolation features are enabled and the operation path; ordinary context propagation by itself is not a security guarantee.

A model must not silently switch to another tenant database because a mutation failed or a caller supplied a conflicting override.

### Shared-collection layouts

When multiple tenants share a collection, a tenant-aware database connection alone does not isolate their documents. The effective update filter must be constrained by a trusted tenant predicate, and protected tenant identity fields must not be changed by an unauthorized mutation.

Conceptually:

```text
Trusted tenant scope
        ↓
Tenant-constrained selection
        ↓
Validated final mutation
        ↓
Shared collection write
```

An application-supplied filter such as `{ email: "alice@example.com" }` is not automatically tenant-safe in shared storage. Application-controlled `$or` conditions, middleware edits, and other filter transformations must not bypass enforced tenant predicates.

Separate-database or otherwise isolated topologies may enforce tenant separation at the infrastructure boundary instead. Do not add a tenant `$set` or `$match` convention blindly to every storage model.

## Protected identity and reference fields

Mutation policy must account for both **which document is selected** and **what the update can change**.

Depending on the schema and configured isolation policy, sensitive mutation cases include:

- changing or unsetting a document's tenant identifier;
- changing a protected tenant-qualified reference;
- altering a nested reference or identity field through an operator;
- creating a document through upsert with a conflicting tenant identity.

Ambiten's relationship declarations distinguish ordinary `ObjectId` references from tenant-qualified `TenantReference<T>` values. Updating a stored reference does **not** automatically call `populateOne()` or `populateMany()`, authorize a different tenant, or imply cascading writes. Explicit relationship resolution remains separate from mutation semantics.

The earlier v1.3.0 smoke tests established relationship population and aggregation boundaries; they do **not by themselves prove** that every update operator performs deep relationship-reference authorization. Verify the update path before documenting that as an unconditional guarantee.

See [AmbitenSchema](/models/schema) and [Execution Guarantees](/architecture/execution-guarantees).

## Upsert behavior

An upsert combines an update path with a conditional creation path:

```ts
await UserModel.findOneAndUpsert(
  { email: "alice@example.com" },
  { $set: { name: "Alice" } }
);
```

When no match exists, a document may be inserted according to the method's supported semantics. An upsert therefore deserves both **selection** and **creation** policy checks:

```text
Tenant-scoped filter
        ↓
Existing match? ─── Yes → permitted update
        │
        No
        ↓
Validated insert candidate
        ↓
Permitted insert / otherwise reject
```

Do not assume an upsert is idempotent merely because it can insert a missing document. Concurrent upserts can race unless logical identity is protected by appropriate unique indexes and retry/conflict handling. Include tenant identity in uniqueness design where the storage topology requires it.

For MongoDB operator-based upserts, `$setOnInsert` can be useful for fields initialized only on insertion. Verify whether the installed Ambiten method supports the exact desired operator and options contract.

## Transaction-aware updates

Updates can participate in an active MongoDB transaction when resolved infrastructure and the session are compatible:

```ts
await AmbitenContext.withTransaction(async () => {
  await UserModel.updateOne(
    { email: "alice@example.com" },
    { $set: { name: "Updated" } }
  );

  await AuditLogModel.create({
    action: "USER_UPDATED"
  });
});
```

The surrounding transaction boundary manages commit/abort and session lifecycle. A model operation does not independently commit the enclosing transaction. Both operations must be eligible to share the active session and participating MongoDB transaction; a transaction is not a mechanism for bypassing tenant or database policy.

Transactions cover participating MongoDB operations, **not** arbitrary external side effects such as emails, webhooks, filesystem operations, or queue deliveries.

See [Transactions](/core/transactions).

## Concurrent updates and result interpretation

Runtime context does not eliminate concurrency conflicts. Use appropriate MongoDB techniques where correctness depends on the previously stored state: conditional filters, atomic update operators, version checks, uniqueness constraints, or transactions.

An update result can distinguish a matched document from a modified document. A zero-match outcome is not always an error; applications should interpret it according to their own workflow (for example, a missing record versus a failed optimistic-concurrency condition).

For `findOneAndUpdate()`, confirm the supported before/after return behavior. For `findOneAndUpsert()`, confirm which result is returned after either branch. Avoid assuming every successful call returns a newly persisted document.

## Common anti-patterns

**Relying on context as authorization.** A populated `tenantId` identifies execution scope; it does not prove the caller is permitted to write to it.

**Checking only the original filter.** Middleware can alter filters and mutations; final effective inputs must still satisfy applicable isolation rules.

**Allowing tenant identity mutation.** A document must not be moved into a different tenant through unrestricted `$set`, `$unset`, or equivalent operators.

**Using unqualified filters in shared storage.** Filters based only on email, name, or other non-tenant-unique attributes can select the wrong record unless isolation is enforced.

**Treating upsert as inherently safe or idempotent.** The conditional insert path may need additional validation and unique indexes.

**Assuming entire-document validation on partial updates.** Verify the actual method and schema behavior.

**Storing request-specific state on shared models.** Keep tenant/session state in execution scope, not mutable singleton model properties.

## Recommended regression tests

For a release that advertises strict update isolation, test the actual configured implementation for:

1. Same-tenant `updateOne()`, `updateMany()`, `findOneAndUpdate()`, and upsert behavior.
2. Rejection of mismatched tenant/database/collection overrides in strict mode.
3. Rejection of unauthorized tenant-identity changes through supported update operators.
4. Tenant-constrained selection in shared collections, including broad filters and middleware rewrites.
5. Upsert's insert branch with matching versus conflicting tenant fields.
6. Active transaction session compatibility and rollback of participating MongoDB writes.
7. Correct write-result and return-document behavior on no-match and successful updates.
8. Permitted and denied updates involving tenant-qualified relationship fields, if supported by the implementation.

These are **verification cases**, not claims that every case has already passed in v1.3.0.

## Summary

An Ambiten update is a context-aware model mutation coordinated with the schema, configured middleware, runtime infrastructure, and MongoDB write semantics.

```text
Application mutation
        ↓
AmbitenModel + effective ModelContext
        ↓
Configured middleware and mutation preparation
        ↓
Applicable tenant / namespace enforcement
        ↓
Resolved model collection and DbProvider
        ↓
MongoDB write + optional transaction session
        ↓
Supported result handling
```

> **Define the mutation. Preserve the execution context. Enforce the permitted write boundary.**

## Related pages

- [Create](/crud/create)
- [Read](/crud/read)
- [Aggregate](/crud/aggregate)
- [AmbitenModel](/models/ambiten-model)
- [Context Binding](/models/context-binding)
- [Provider Contract](/models/provider-contract)
- [Transactions](/core/transactions)
- [Middleware](/core/middleware)
- [Execution Guarantees](/architecture/execution-guarantees)
- [Schema](/models/schema)
