
<template>
  <div class="ambiten-model-concept-map">
    <div class="ambiten-model-concept-grid">

      <a
        class="ambiten-model-concept-card"
        href="/models/context-binding"
      >
        <span class="ambiten-model-concept-label">
          Context Binding
        </span>

        <strong class="ambiten-model-concept-title">
          Execution state becomes effective ModelContext.
        </strong>

        <p class="ambiten-model-concept-body">
          Explains how active execution state, tenant identity,
          transaction sessions, operation overrides, and model
          defaults contribute to effective ModelContext resolution
          without bypassing runtime isolation boundaries.
        </p>

        <em class="ambiten-model-concept-link">
          Explore context binding
        </em>
      </a>

      <a
        class="ambiten-model-concept-card"
        href="/models/defining-models"
      >
        <span class="ambiten-model-concept-label">
          Defining Models
        </span>

        <strong class="ambiten-model-concept-title">
          Stable model definitions with dynamic execution.
        </strong>

        <p class="ambiten-model-concept-body">
          Covers schema association, typing, collection configuration,
          middleware, defaults, and relationship declarations that
          remain stable while execution-specific infrastructure
          is resolved at runtime.
        </p>

        <em class="ambiten-model-concept-link">
          Explore model definition
        </em>
      </a>

      <a
        class="ambiten-model-concept-card"
        href="#explicit-relationship-resolution"
      >
        <span class="ambiten-model-concept-label">
          Relationship Resolution
        </span>

        <strong class="ambiten-model-concept-title">
          Explicit relationships with controlled resolution.
        </strong>

        <p class="ambiten-model-concept-body">
          Explains how declared relationships and tenant-qualified
          references are resolved through explicit
          <code>populateOne()</code> and
          <code>populateMany()</code> operations, with tenant scope,
          authorization, and execution-context boundaries preserved.
        </p>

        <em class="ambiten-model-concept-link">
          Explore relationship resolution
        </em>
      </a>

      <a
        class="ambiten-model-concept-card"
        href="/core/middleware"
      >
        <span class="ambiten-model-concept-label">
          Middleware
        </span>

        <strong class="ambiten-model-concept-title">
          Consistent lifecycle behavior around model operations.
        </strong>

        <p class="ambiten-model-concept-body">
          Shows how validation, normalization, auditing,
          operation policies, instrumentation, and result
          processing participate in the model lifecycle while
          observing the effective execution context.
        </p>

        <em class="ambiten-model-concept-link">
          Explore middleware lifecycle
        </em>
      </a>

      <a
        class="ambiten-model-concept-card"
        href="/architecture/execution-guarantees"
      >
        <span class="ambiten-model-concept-label">
          Execution Guarantees
        </span>

        <strong class="ambiten-model-concept-title">
          Tenant boundaries enforced throughout execution.
        </strong>

        <p class="ambiten-model-concept-body">
          Explains the runtime guarantees governing tenant and
          namespace isolation, operation overrides, relationship
          authorization, context preservation, and the rejection
          of unsupported cross-tenant access paths.
        </p>

        <em class="ambiten-model-concept-link">
          Explore execution guarantees
        </em>
      </a>

      <a
        class="ambiten-model-concept-card"
        href="/models/provider-contract"
      >
        <span class="ambiten-model-concept-label">
          Provider Contract
        </span>

        <strong class="ambiten-model-concept-title">
          Runtime context resolves concrete persistence bindings.
        </strong>

        <p class="ambiten-model-concept-body">
          Describes how providers consume effective operation
          context to resolve database, collection, client, and
          session bindings without owning tenant identification
          or application authorization policy.
        </p>

        <em class="ambiten-model-concept-link">
          Explore provider resolution
        </em>
      </a>

      <a
        class="ambiten-model-concept-card"
        href="/multi-tenancy/multi-tenant-manager"
      >
        <span class="ambiten-model-concept-label">
          MultiTenantManager
        </span>

        <strong class="ambiten-model-concept-title">
          Tenant infrastructure resolution and lifecycle.
        </strong>

        <p class="ambiten-model-concept-body">
          Explains tenant registration, configuration, dynamic
          discovery, lazy client activation, and tenant resource
          management without coupling model definitions to
          individual tenant connections.
        </p>

        <em class="ambiten-model-concept-link">
          Explore tenant infrastructure
        </em>
      </a>

      <a
        class="ambiten-model-concept-card"
        href="/reference/api/ambiten-client"
      >
        <span class="ambiten-model-concept-label">
          AmbitenClient
        </span>

        <strong class="ambiten-model-concept-title">
          The persistence bridge between Ambiten and MongoDB.
        </strong>

        <p class="ambiten-model-concept-body">
          Explains how resolved clients, databases, collections,
          sessions, and operation options reach the MongoDB driver
          while preserving MongoDB semantics and the applicable
          runtime execution contract.
        </p>

        <em class="ambiten-model-concept-link">
          Explore MongoDB client access
        </em>
      </a>

    </div>
  </div>
</template>
