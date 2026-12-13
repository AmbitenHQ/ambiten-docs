---
title: Delete
description: Delete, soft-delete, restore, and permanently remove documents with AmbitenModel while preserving execution context, tenant boundaries, and MongoDB transaction behavior.
---

# Delete

Delete operations remove MongoDB documents or transition them into a deleted state through the `AmbitenModel` runtime.

Depending on the model's soft-delete configuration and the operation's supported controls, a deletion can be **recoverable** or **permanent**. Both paths may participate in effective `ModelContext`, schema middleware, tenant-aware infrastructure, transaction sessions, and instrumentation.

> **The model coordinates the deletion. Runtime policy constrains its scope. MongoDB performs the permitted write.**

## Delete operations at a glance

| Operation | Intent | Important distinction |
| --- | --- | --- |
| `deleteOne()` | Affect one matching document | May use soft-delete behavior when configured |
| `deleteMany()` | Affect multiple matching documents | Broad filters can cause extensive changes |
| `findOneAndDelete()` | Delete a matching document and return a method-specific document result | Verify result semantics in the configured soft-delete path |
| `restoreOne()` | Restore a soft-deleted document | Requires a compatible soft-delete configuration and a recoverable record |
| `hardDelete: true` | Request permanent removal through a supported delete method | An explicit persistence control, **not** an authorization grant |

The examples preserve the API names and `hardDelete` control in the existing Ambiten documentation. Verify the installed `@ambiten/core` method signatures and configuration behavior before relying on them as unconditional guarantees.

## Basic deletion

Use `deleteOne()` to act on at most one matching document:

```ts
await UserModel.deleteOne({
  email: "alice@example.com"
});
```

Whether this performs a soft or hard delete depends on the applicable model and schema settings. A successful call does not necessarily mean that a document matched; inspect the method's returned result where the workflow needs to distinguish no match from an affected record.

For a result that includes the affected document according to the method's contract:

```ts
const deleted = await UserModel.findOneAndDelete({
  email: "alice@example.com"
});
```

Do not assume that `findOneAndDelete()` always returns the same document shape, or that it physically removed the document, when soft-delete behavior is configured. Confirm method-specific return behavior in the installed version.

For multiple matching records:

```ts
await UserModel.deleteMany({
  status: "expired"
});
```

A broad filter deserves explicit review before a destructive operation is run. The effective tenant scope and deletion policy must still be enforced even when the caller supplies an empty or overly broad filter.

## Typical execution flow

<DeleteOperationFlow />

The diagram is a **conceptual lifecycle** rather than a claim about the exact internal order of every implementation:

```text
Delete filter + method-specific controls
                ↓
AmbitenModel delete operation
                ↓
Effective ModelContext
                ↓
Configured pre-hooks + lifecycle preparation
                ↓
Applicable tenant / namespace / deletion-policy checks
                ↓
Model collection + provider infrastructure
                ↓
MongoDB soft-delete update or hard delete
                ↓
Supported post-hooks + instrumentation
                ↓
Method-specific result
```

Runtime checks must apply to the **final effective filter and deletion path**, including any changes made by configured middleware. A rejected operation should not reach MongoDB as an unauthorized write. Actual enforcement coverage depends on the enabled runtime features and should be verified in tests.

## Effective context and deletion controls

A model operation may combine supported explicit operation values, the active `AmbitenContext`, and model defaults into an effective `ModelContext`:

```text
Supported operation-level values
                ↓
Active AmbitenContext
                ↓
Model defaults
                ↓
Effective ModelContext
```

This is a **precedence model, not an authorization model**. Supplying a `tenantId`, `dbName`, `collectionName`, or `hardDelete` value does not independently establish permission to use that target or perform that action.

For ordinary request-aware execution, prefer an established execution boundary:

```ts
await AmbitenContext.run(
  { tenantId: "tenant-a", requestId: "delete-001" },
  async () => {
    return UserModel.deleteOne({
      email: "alice@example.com"
    });
  }
);
```

The trusted entry boundary identifies the tenant; the model coordinates the operation; providers and `MultiTenantManager` resolve the permitted infrastructure. See [Context Binding](/models/context-binding) and [Provider Contract](/models/provider-contract).

## Soft-delete behavior

When configured, soft deletion updates a document's lifecycle state instead of physically removing it. An implementation may represent this using fields such as:

```ts
{
  isDeleted: true,
  deletedAt: new Date()
}
```

These are **illustrative fields**, not a universal schema guarantee. Use the configured soft-delete field names and behavior in your application.

Soft-delete workflows are useful for recovery, delayed cleanup, support operations, and retention periods. Depending on the model and supported context controls, ordinary reads may exclude deleted records while other operations can include or target them.

Existing Ambiten documentation identifies the controls:

```text
withDeleted
onlyDeleted
hardDelete
```

Their exact method applicability, defaults, and argument positions should be checked against the installed release. Do not assume `withDeleted` or `onlyDeleted` automatically authorizes access to another tenant's records.

Soft deletion retains the underlying document. It is **not** an audit log or a backup, and it does not guarantee recoverability after a later purge. Consider how uniqueness constraints, related records, and retention jobs behave while a document remains soft-deleted.

## Explicit hard deletion

Where supported by the delete method, an explicit `hardDelete` control can request physical removal:

```ts
await UserModel.deleteOne(
  { email: "alice@example.com" },
  { hardDelete: true }
);
```

This is the operation-context style shown by the existing documentation. It should be used only after verifying the current method signature and active runtime policy.

Permanent removal should be restricted to appropriate administrative, retention, purge, or compliance workflows. An explicit hard-delete flag **does not bypass** authentication, authorization, protected tenant boundaries, or the caller's permitted collection scope.

Permanently deleted records cannot be restored through `restoreOne()`. Recovery, if available, would instead require an independent backup or archival system.

## Restoring a soft-deleted document

Where soft deletion and restoration are supported:

```ts
await UserModel.restoreOne({
  email: "alice@example.com"
});
```

Restoration moves a matching recoverable record back to an active state according to the model's lifecycle configuration. The runtime still needs to resolve the permitted tenant, database, and collection.

A restore operation is a **write**, not merely a read with `withDeleted`. In particular, restoring a record may conflict with uniqueness rules if another active document has taken the same unique value during the deleted period. Handle those conflicts explicitly; do not assume every soft-deleted record can always be restored successfully.

## Middleware and deletion policy

Configured middleware can observe or prepare a deletion before MongoDB receives it. The existing schema-hook style is:

```ts
userSchema.pre("deleteOne", async (ctx) => {
  // Persistence-level checks or instrumentation.
  // Avoid logging sensitive filter values indiscriminately.
  console.log("Delete requested");
});
```

This example follows the existing `deleteOne` pre-hook registration pattern. Confirm the current callback context shape for any code that reads or changes `ctx.filter` or other hook fields.

Middleware may support audit metadata, lifecycle checks, soft-delete policy, and instrumentation. But authentication, user-level authorization, retention approval, and legal policy must still be enforced by the appropriate application and runtime boundaries.

**Important:** if middleware changes the deletion filter or effective operation controls, subsequent isolation checks must constrain the **resulting** operation. Merely validating the original filter before mutable pre-hooks is not sufficient to guarantee a protected write.

Normal post-hooks may observe an outcome when they are configured and reached. Do not assume rejected operations, validation failures, or every soft-delete rewrite executes identical post-hook callbacks.

## Tenant-aware deletion and strict isolation

A shared model definition can execute under separate tenant contexts:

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
Permitted deletion
```

**Tenant-aware routing** and **tenant authorization/isolation** are different responsibilities. The presence of `tenantId` in context does not authenticate a user or prove permission to delete that tenant's records.

For an opt-in strict-isolation configuration, conflicting tenant or namespace scopes should fail closed. This includes conflicting database or collection overrides, unauthorized hard-delete requests, or a filter mutated after earlier checks. Exact enforcement coverage is implementation- and configuration-dependent; do not describe it as universal until verified against Core and integration tests.

### Shared-collection layouts

Where tenants share a collection, a resolved database alone cannot separate their documents. The final delete predicate must be constrained by a **trusted tenant condition** where that storage topology requires one:

```text
Trusted tenant scope
        ↓
Tenant-constrained final filter
        ↓
Permitted soft / hard delete
        ↓
Shared MongoDB collection
```

Do not rely on a user-supplied tenant predicate as the sole isolation guard. In separate-database configurations, tenant separation may instead be established through the resolved infrastructure. The appropriate policy follows the configured topology.

## Relationship boundaries and cascading behavior

Ambiten v1.3.0 documentation distinguishes ordinary `ObjectId` references, tenant-qualified `TenantReference<T>` values, and declared relationships. Deleting a document **does not by itself imply** that Ambiten will:

- automatically delete related documents;
- traverse cross-tenant relationships;
- perform implicit population or joins;
- cascade restoration to related records.

Relationship resolution through `populateOne()` or `populateMany()` is explicit and separate from deletion. If an application requires cascading cleanup, orphan handling, or restoration of related records, define and authorize those workflows deliberately. Cross-tenant relationship metadata is not a grant to delete another tenant's data.

See [Schema](/models/schema) and [AmbitenModel](/models/ambiten-model).

## Deletion inside transactions

A delete can participate in the transaction session available through the effective execution context when the relevant provider and MongoDB client are compatible:

```ts
await AmbitenContext.withTransaction(async () => {
  await UserModel.deleteOne({
    email: "alice@example.com"
  });

  await AuditLogModel.create({
    action: "USER_DELETED"
  });
});
```

The surrounding transaction boundary owns session lifecycle, commit, and abort. A compatible MongoDB transaction can roll back participating writes together. It does **not** automatically roll back email delivery, external API requests, queue publications, filesystem actions, or other side effects outside MongoDB.

If durable notification is needed after commit, consider a transactional outbox or another explicitly coordinated publication mechanism. Avoid assuming that a database transaction spans different tenant clients or unrelated MongoDB deployments.

## Results, recoverability, and operational effects

Delete methods have different output expectations. `deleteOne()` and `deleteMany()` usually provide write-oriented results; `findOneAndDelete()` is intended for a document-oriented result. Verify the exact Ambiten return types, empty-match behavior, and soft-delete overrides before treating them as interchangeable.

A successful soft delete retains data but may affect visibility in subsequent reads. A hard delete removes data from its collection, subject to the configured transaction and database semantics. Neither operation automatically guarantees audit retention, regulatory erasure across backups, or cleanup of external references.

For high-impact deletion workflows, consider the affected-document count, operational logging, backup retention, associated artifacts, and whether restoration remains possible.

## Recommended regression tests

Before publishing strict-isolation guarantees for the delete path, validate the following against the current `@ambiten/core` build:

1. Tenant A cannot delete tenant B's records through an explicit context override.
2. Conflicting database/collection overrides fail before an unauthorized write.
3. Pre-hooks cannot broaden the final filter beyond the permitted scope.
4. `deleteMany({})` cannot escape tenant restrictions in shared storage.
5. `hardDelete: true` does not bypass protected scopes or authorization.
6. Soft-deleted records follow the configured read visibility rules.
7. `restoreOne()` only restores an eligible record in an authorized scope; conflicts are handled.
8. The correct transaction session is used; aborted writes roll back together.
9. Deletion does not implicitly cascade across declared relationships or tenants.
10. Method-specific results and hook behavior agree with the published API.

These are **verification cases**, not claims that each test has already passed.

## Best practices

Use selective filters and treat `deleteMany()` as a high-impact operation. Prefer soft deletion when recovery or retention requires it; reserve permanent deletion for deliberate, authorized workflows. Keep lifecycle behavior close to the persistence boundary, but keep user authorization and compliance approval explicitly enforced. Use transactions for related MongoDB writes when the same compatible transaction can cover them, and maintain separate audit or backup mechanisms when they are required.

Most importantly, **do not treat context propagation, a hard-delete flag, or relationship metadata as authorization**.

## Summary

Deletion is a runtime-aware model operation with distinct soft-delete, hard-delete, and restore paths:

```text
Application intent
       ↓
AmbitenModel + effective ModelContext
       ↓
Configured middleware + runtime policy
       ↓
Permitted tenant, collection, and lifecycle scope
       ↓
Provider / MultiTenantManager
       ↓
MongoDB write (optional compatible session)
       ↓
Method-specific result
```

> **The model coordinates the deletion. The runtime constrains its scope. MongoDB applies the permitted lifecycle change.**

## Related pages

- [Create](/crud/create)
- [Read](/crud/read)
- [Update](/crud/update)
- [Aggregate](/crud/aggregate)
- [AmbitenModel](/models/ambiten-model)
- [Context Binding](/models/context-binding)
- [Execution Guarantees](/architecture/execution-guarantees)
- [Transactions](/core/transactions)
- [Middleware](/core/middleware)
- [Schema](/models/schema)
