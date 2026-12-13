
<template>
  <div class="ambiten-model-principles">
    <div class="ambiten-model-principles-card">

      <span class="ambiten-model-principles-eyebrow">
        Runtime Design Principles
      </span>

      <div class="ambiten-model-principles-grid">

        <div class="ambiten-model-principle">
          <strong>
            Context-aware execution
          </strong>

          <p>
            Model operations resolve an effective
            <code>ModelContext</code> from supported operation
            inputs, active execution state, and model defaults.
            Tenant identity, transaction sessions, and request
            metadata participate without being manually propagated
            through every application layer.
          </p>
        </div>

        <div class="ambiten-model-principle">
          <strong>
            Separation of execution and infrastructure
          </strong>

          <p>
            <code>AmbitenModel</code> coordinates schema-aware
            operations while providers resolve persistence
            bindings and <code>MultiTenantManager</code>
            manages tenant infrastructure. Model behavior
            remains independent of connection ownership
            and tenant discovery mechanisms.
          </p>
        </div>

        <div class="ambiten-model-principle">
          <strong>
            Predictable operation orchestration
          </strong>

          <p>
            Effective context resolution, middleware ordering,
            and operation preparation follow defined runtime
            contracts. Equivalent inputs and runtime conditions
            produce consistent execution paths without assuming
            that external infrastructure or middleware side
            effects are universally deterministic.
          </p>
        </div>

        <div class="ambiten-model-principle">
          <strong>
            Static structure, dynamic execution
          </strong>

          <p>
            Model definitions, schemas, middleware, and relationship
            declarations remain stable while execution context,
            tenant infrastructure, transaction sessions, and
            authorized persistence targets vary across requests,
            workers, and other runtime boundaries.
          </p>
        </div>

        <div class="ambiten-model-principle">
          <strong>
            Explicit relationship resolution
          </strong>

          <p>
            Declared relationships do not automatically populate
            related documents or create implicit joins.
            <code>populateOne()</code> and
            <code>populateMany()</code> coordinate relationship
            resolution using the effective execution context,
            declared relationship scope, and applicable
            authorization rules.
          </p>
        </div>

        <div class="ambiten-model-principle">
          <strong>
            Tenant isolation by enforced boundaries
          </strong>

          <p>
            Tenant identity and relationship declarations do not
            independently authorize access. Runtime enforcement
            protects tenant and namespace boundaries, rejects
            unsupported cross-tenant operations, and requires
            explicit authorization for permitted cross-tenant
            relationship resolution while preserving the
            calling execution context.
          </p>
        </div>

      </div>
    </div>
  </div>
</template>
