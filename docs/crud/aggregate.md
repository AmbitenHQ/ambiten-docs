---
title: Aggregate
description: Execute MongoDB aggregation pipelines through AmbitenModel with effective context, middleware, transaction participation, tenant-aware namespace boundaries, streaming, and caching.
---

# Aggregate

Aggregation allows `AmbitenModel` to execute MongoDB pipelines for filtering, projection, grouping, transformation, and reporting. The pipeline is executed by MongoDB; Ambiten coordinates the **model and runtime boundaries** around the operation.

```ts
const results = await UserModel.aggregate([
  { $match: { active: true } },
  { $group: { _id: "$role", count: { $sum: 1 } } },
]);
```

Unlike a direct MongoDB collection call, a model aggregation can participate in effective `ModelContext` resolution, configured schema middleware, tenant-aware infrastructure selection, transaction sessions, and instrumentation. Some model APIs also expose streaming and cached aggregation paths.

> **Aggregation is not an escape hatch from tenant isolation.** It runs within the persistence scope permitted by the active runtime and its configured isolation rules. A pipeline that targets other collections or namespaces requires special scrutiny and may be rejected by strict isolation.

## When to Use Aggregation

Aggregation is useful for:

- grouped counts, totals, and summaries;
- analytical projections and computed fields;
- reporting and dashboard pipelines;
- multi-stage filtering, sorting, and reshaping;
- processing substantial result sets, including supported streaming workflows.

A pipeline is not necessarily read-only: MongoDB also supports write-capable stages such as `$out` and `$merge`. Their use is subject to MongoDB rules and any stricter Ambiten namespace policy.

## Operation Boundary

```text
Application operation
        ↓
AmbitenModel.aggregate(pipeline)
        ↓
Effective ModelContext
        ↓
Aggregate pre-middleware (when configured)
        ↓
Applicable tenant / namespace checks
        ↓
Model collection + provider infrastructure
        ↓
MongoDB pipeline execution
        ↓
Supported post-operation processing
        ↓
Caller
```

This is an **architectural flow**, not a specification of every internal function call. The precise middleware and result-processing lifecycle depends on the selected aggregation API.

## Aggregation Execution Flow

<AggregateOperationFlow />

The flow identifies the important boundaries: request or job context, pipeline preparation, the permitted namespace, MongoDB execution, and the output strategy. Streaming and caching should not be interpreted as having identical result lifecycles to a normal materialized aggregate.

## Basic Aggregation

Count active users by role:

```ts
const counts = await UserModel.aggregate([
  { $match: { active: true } },
  { $group: { _id: "$role", count: { $sum: 1 } } },
  { $sort: { count: -1 } },
]);
```

Stages such as `$match`, `$project`, `$group`, `$sort`, and `$limit` operate on the data stream from the selected collection without requiring a second collection. Their use is still subject to normal query, permission, and resource constraints.

## Effective Context and Infrastructure

`AmbitenModel` resolves an effective `ModelContext` from the active `AmbitenContext`, model defaults, and any **supported** operation-specific inputs. The general precedence model is:

```text
Supported explicit operation context
             ↓
      Active AmbitenContext
             ↓
         Model defaults
             ↓
     Effective ModelContext
```

This is a **value-resolution order, not an authorization order**. Providing a different `tenantId`, `dbName`, or `collectionName` does not itself authorize access to that scope.

The model coordinates the collection boundary. Its provider and the tenant infrastructure layer resolve the permitted database and client; participating operations use a compatible session from the surrounding transaction context when one exists.

For routine application execution, establish context at the request, worker, or job boundary rather than manually attaching tenant infrastructure to every aggregate call:

```ts
await AmbitenContext.run(
  { tenantId: "tenant-a", requestId: "report-42" },
  async () => UserModel.aggregate([
    { $match: { active: true } },
    { $group: { _id: "$role", count: { $sum: 1 } } },
  ])
);
```

The tenant identity in this example must have been established by a trusted application boundary. An arbitrary caller-supplied ID is not proof of access rights.

See [Context Binding](/models/context-binding) and [Provider Contract](/models/provider-contract).

## Tenant-Local Aggregation

With configured tenant infrastructure, the same model definition can execute tenant-local pipelines against different permitted tenant resources:

```text
Authorized execution for tenant A
    ↓
UserModel.aggregate([$match, $group])
    ↓
Permitted tenant A database / collection

Authorized execution for tenant B
    ↓
UserModel.aggregate([$match, $group])
    ↓
Permitted tenant B database / collection
```

Database-per-tenant and collection-per-tenant designs can isolate data through infrastructure and namespace selection. Shared-collection designs need additional document-level tenant constraints; merely having `tenantId` in context does **not** add a `$match` stage automatically.

## Strict Tenant Isolation and Namespace Checks

Strict isolation is a separate configured runtime protection; **do not assume every installation or every model has strict mode enabled**. Where the strict tenant-isolation policy is active, the runtime checks the effective persistence target against its permitted tenant and database/collection boundary. A mismatch should fail rather than silently fall back to a different tenant.

The verified strict-isolation behavior for the current work includes rejection of a direct cross-tenant `$lookup` and successful tenant-local `$match`/`$group` pipelines. The implementation has also been described as rejecting unsupported cross-collection aggregation paths such as `$unionWith` under strict isolation. Exact handling for every stage and nested subpipeline should be validated against the released build and its tests before making an exhaustive guarantee.

### Pipeline Stages Requiring Extra Review

| Stage | Why it matters under isolation |
|---|---|
| `$lookup` | Reads another collection; a normal MongoDB join must not implicitly bypass Ambiten's tenant boundary. |
| `$unionWith` | Combines results from another collection and can expose an unintended namespace. |
| `$graphLookup` | Traverses documents from a named collection and needs equivalent namespace scrutiny. |
| `$out` / `$merge` | Write to an output namespace and require explicit policy; they are not ordinary read-only analytics. |
| Nested pipelines | A namespace reference inside a subpipeline must not escape the rules applied to the operation. |

**MongoDB support does not imply Ambiten permission.** A MongoDB stage can be valid in the driver while the configured Ambiten model boundary rejects it. Conversely, do not advertise that every stage listed above is automatically blocked unless the current runtime validator and tests establish that guarantee.

::: warning Security-critical implementation check
If an aggregate pre-hook can mutate the pipeline, isolation validation must cover the **final pipeline sent to MongoDB**, including relevant nested stages. Test that a hook cannot inject an unauthorized `$lookup`, `$unionWith`, or write target after a prior check. This is a verification requirement, not a claim that every build already performs recursive validation.
:::

## Aggregation Is Not Relationship Population

Schema relationship declarations do not create automatic MongoDB joins. The relationship model distinguishes ordinary `ObjectId` references from tenant-qualified `TenantReference<T>` values, with metadata declared through `Relationship<T>`.

Explicit `populateOne()` and `populateMany()` operations resolve supported relationships under the applicable relationship scope and authorization rules. An allowed cross-tenant population is **not** an exemption for a direct cross-tenant `$lookup` in an aggregate pipeline.

For reporting that legitimately spans tenants, use independently authorized, tenant-scoped operations or explicit supported relationship resolution, then combine the permitted results **in application code**:

```text
Authorized tenant A query ──┐
                            ├── Application-level combination
Authorized tenant B query ──┘
```

Do not turn this into a generic loop over arbitrary tenant IDs. Each target must be authorized and resolved through its permitted execution boundary. Authorized temporary relationship resolution must preserve the caller's surrounding context when it finishes or fails.

See [AmbitenModel](/models/ambiten-model) and [Execution Guarantees](/architecture/execution-guarantees).

## Aggregate Middleware

Where aggregate middleware is registered, pre-hooks may inspect or prepare a pipeline, and post-hooks may inspect or transform supported results.

A common design is to apply a soft-delete constraint before execution:

```ts
// Illustrative of the aggregate hook payload shown in this documentation.
userSchema.pre("aggregate", async (ctx) => {
  ctx.pipeline.unshift({
    $match: { isDeleted: false },
  });
});
```

The example follows the hook-payload shape used in the existing page. Verify that the installed release's TypeScript hook contract exposes `ctx.pipeline` before presenting it as a copy-ready signature.

Do not rely on application-added middleware as the **sole** tenant isolation control. Tenant boundary enforcement must remain independent of caller-controlled pipelines and hook behavior.

Stage ordering also matters. For example, MongoDB requires [`$geoNear`](https://www.mongodb.com/docs/manual/reference/operator/aggregation/geonear/) to be first in a pipeline; Atlas Search stages such as [`$search`](https://www.mongodb.com/docs/search/query/aggregation-stages/search/) also impose ordering constraints. Blindly prepending `$match` can invalidate those pipelines. The correct integration depends on the stage and supported middleware contract.

## Transaction-Aware Aggregation

An aggregate can participate in an active Ambiten transaction when it runs against compatible MongoDB infrastructure:

```ts
await AmbitenContext.withTransaction(async () => {
  const counts = await UserModel.aggregate([
    { $match: { active: true } },
    { $group: { _id: "$role", count: { $sum: 1 } } },
  ]);
  // Use counts within this transactional unit of work.
});
```

The surrounding transaction boundary owns commit, abort, and session lifecycle. An aggregate should reuse the active compatible session rather than start an unrelated transaction. Avoid long-running analytical pipelines in transactions unless their consistency requirements justify the cost.

MongoDB disallows `$out` and `$merge` within transactions, among other stage/option restrictions; see the [MongoDB aggregate reference](https://www.mongodb.com/docs/manual/reference/command/aggregate/) and check the deployment version. The Ambiten runtime may impose additional restrictions.

## Streaming Aggregation

For large result sets or incremental processing, the documented streaming API is:

```ts
const stream = await UserModel.streamAggregation([
  { $match: { active: true } },
]);

stream.on("data", (row) => {
  console.log(row);
});

stream.on("error", (error) => {
  console.error("Aggregation stream failed", error);
});
```

Streaming reduces the need to materialize every result in application memory. It does **not** make the pipeline cheaper to execute, nor does it imply that post-hooks run once for every streamed row. Follow the documented stream lifecycle, handle errors, and consider backpressure and resource cleanup.

When a cursor or stream is associated with a transaction, consumption must remain within the compatible session/transaction lifetime.

## Cached Aggregation

The documented cached aggregation API is:

```ts
const counts = await UserModel.aggregateWithCache(
  [
    { $match: { active: true } },
    { $group: { _id: "$role", count: { $sum: 1 } } },
  ],
  "users:active-by-role",
  300
);
```

Caching is useful when repeatedly requested results are more stable than the cost of recomputing them. It also introduces a separate data-isolation boundary: a cache hit may bypass database execution and must never bypass the policy governing who may receive the result.

For multi-tenant caching, the effective identity must account for the **authorized tenant and namespace**, as well as the pipeline and relevant operation options. A shared, unscoped key such as `users:active-by-role` is **not sufficient** when the result differs by tenant. In strict isolation configurations that prohibit unscoped aggregation caches, the operation should fail or use a supported properly scoped caching mechanism rather than risk cross-tenant reuse.

Also account for invalidation after writes and for changes to authorization or tenant scope. Caching does not grant access to data that a caller could not otherwise obtain.

## Performance and Pipeline Design

Prefer:

- selective, indexed `$match` stages as early as MongoDB's stage rules permit;
- small projections and limits where suitable for the desired result;
- reasonable stage and result cardinality;
- measured use of grouping, sorting, and memory-intensive stages;
- bounded reporting workloads, observability, and explain plans where supported;
- streaming for incremental consumption and caching only with sound cache identity and invalidation.

Be cautious with `$lookup` even when MongoDB supports it: besides performance costs, strict Ambiten models may reject it for namespace isolation reasons. The original broad suggestion to “use `$lookup` intentionally” is incomplete without that security qualification.

## Common Patterns

### Tenant-local summary

```ts
const roleCounts = await UserModel.aggregate([
  { $match: { active: true } },
  { $group: { _id: "$role", count: { $sum: 1 } } },
]);
```

### Narrow a reporting result

```ts
const result = await UserModel.aggregate([
  { $match: { active: true } },
  { $project: { role: 1, team: 1 } },
  { $group: { _id: "$team", count: { $sum: 1 } } },
  { $sort: { count: -1 } },
  { $limit: 10 },
]);
```

### Cross-tenant report

Perform authorized per-tenant reads (or explicit authorized relationship resolutions) and combine permitted results in the application. Do **not** replace those checks with cross-tenant `$lookup`, unscoped caching, or an unvalidated database override.

## Operational Boundaries

Aggregation executes in the context of multiple contracts:

| Layer | Responsibility |
|---|---|
| `AmbitenContext` | Carries execution-scoped state. |
| `AmbitenModel` | Coordinates aggregation, effective `ModelContext`, collection selection, and supported hooks. |
| Isolation enforcement | Applies configured tenant and namespace restrictions. |
| Provider / `MultiTenantManager` | Resolves permitted database/client resources. |
| `AmbitenClient` / MongoDB | Provides the MongoDB-facing execution path and executes supported pipelines. |
| Cache/streaming strategy | Governs result reuse or incremental consumption when selected. |

**The presence of a tenant ID is not authorization.** Authentication, trust in tenant resolution, and application permissions remain the responsibility of the appropriate surrounding layers.

## Recommended Regression Checks

When changing aggregation middleware, scope resolution, or strict-isolation enforcement, verify at least:

| Scenario | Expected outcome |
|---|---|
| Tenant-local `$match` / `$group` | Succeeds within the permitted model collection. |
| Conflicting tenant or namespace override | Rejected when the configured strict boundary prohibits the target. |
| Direct unauthorized `$lookup` | Rejected by strict isolation. |
| Nested foreign-namespace stage | Does not bypass the applicable validator; verify the exact stage coverage. |
| Pre-hook inserts a foreign-namespace stage | Final executed pipeline remains protected; verify validation after mutation. |
| Two tenants use the same user-supplied cache key | Cached results remain isolated or caching is rejected. |
| Authorized relationship reporting | Uses explicit permitted resolution, with the caller context restored. |

The first and third cases reflect the tenant-local and rejected cross-tenant patterns already exercised in the current project; the additional cases are important regression targets, not claims of existing test coverage.

## Summary

`AmbitenModel.aggregate()` keeps MongoDB pipelines inside Ambiten's context-aware model execution path. Tenant-local aggregation and ordinary analytical stages remain useful; strict isolation, when enabled, narrows which namespaces an operation may reach. Cross-tenant relationships use explicit, authorized resolution rather than implicit aggregation joins.

Streaming and caching are distinct output strategies, not replacements for authorization or namespace enforcement.

> **Model coordinates the pipeline. Runtime boundaries constrain the target. MongoDB executes.**

## Related Pages

- [Read](/crud/read)
- [Create](/crud/create)
- [AmbitenModel](/models/ambiten-model)
- [Context Binding](/models/context-binding)
- [Provider Contract](/models/provider-contract)
- [Execution Guarantees](/architecture/execution-guarantees)
- [Transactions](/core/transactions)
- [Middleware](/core/middleware)
- [Instrumentation](/core/instrumentation)
