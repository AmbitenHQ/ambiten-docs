
<template>
  <div class="ambiten-schema-principles">
    <div class="ambiten-schema-principles-card">
      <span class="ambiten-schema-principles-eyebrow">
        Design Principles
      </span>

      <div class="ambiten-schema-principles-grid">

        <div class="ambiten-schema-principle">
          <strong>
            Behavior aligned to the data boundary
          </strong>

          <p>
            Validation, normalization, defaults, lifecycle configuration,
            and middleware remain close to the schema instead of being
            duplicated across application services. The schema defines
            how documents are structured and prepared for persistence.
          </p>
        </div>

        <div class="ambiten-schema-principle">
          <strong>
            Execution-aware through ModelContext
          </strong>

          <p>
            Schema and middleware behavior participate in the effective
            <code>ModelContext</code> resolved by <code>AmbitenModel</code>.
            Tenant identity, transaction sessions, and operation-specific
            state can influence execution without becoming part of the
            static schema definition.
          </p>
        </div>

        <div class="ambiten-schema-principle">
          <strong>
            Centralized schema-level behavior
          </strong>

          <p>
            Validation rules, defaults, indexes, middleware, and lifecycle
            options are declared once and reused across model operations.
            Schema-level behavior remains consistent without assuming
            responsibility for runtime authorization or tenant isolation.
          </p>
        </div>

        <div class="ambiten-schema-principle">
          <strong>
            Explicit, scope-aware relationships
          </strong>

          <p>
            Relationships distinguish ordinary
            <code>ObjectId</code> references from
            <code>TenantReference</code> values and declare their
            intended tenant scope. Relationship metadata does not
            automatically trigger population, joins, cascading updates,
            or deletions. Resolution remains explicit through
            <code>populateOne()</code> and
            <code>populateMany()</code>.
          </p>
        </div>

        <div class="ambiten-schema-principle">
          <strong>
            Tenant isolation by enforced boundaries
          </strong>

          <p>
            Relationship declarations and execution context do not
            independently authorize cross-tenant access. Namespace
            isolation and relationship resolution remain subject to
            runtime enforcement, with cross-tenant operations requiring
            explicit authorization rather than implicit traversal.
          </p>
        </div>

        <div class="ambiten-schema-principle">
          <strong>
            Stable definitions, context-sensitive execution
          </strong>

          <p>
            Schema definitions remain stable while execution state
            changes across requests, tenants, and transactions.
            Runtime defaults are evaluated when documents are created,
            while middleware and persistence behavior operate against
            the effective execution context.
          </p>
        </div>

      </div>
    </div>
  </div>
</template>