
<template>
  <div class="context-binding-flow">

    <!-- Ingress -->
    <div
      class="context-binding-flow-stage context-binding-flow-stage-ingress"
    >
      <div class="context-binding-flow-head">
        <span class="context-binding-flow-eyebrow">
          Ingress
        </span>

        <h3>
          Execution enters an Ambiten runtime boundary
        </h3>
      </div>

      <p>
        Execution may begin from an HTTP request, GraphQL operation,
        Lambda invocation, scheduled job, queue consumer, script,
        or another application task.
      </p>
    </div>

    <div class="context-binding-flow-arrow" aria-hidden="true">
      <span></span>
    </div>

    <!-- Scope entry -->
    <div
      class="context-binding-flow-stage context-binding-flow-stage-adapter"
    >
      <div class="context-binding-flow-head">
        <span class="context-binding-flow-eyebrow">
          Scope Entry
        </span>

        <h3>
          An adapter or explicit helper establishes execution context
        </h3>
      </div>

      <p>
        A configured adapter, integration, or
        <code>AmbitenContext.run(...)</code> boundary establishes
        the active execution state. Trusted tenant identification
        and application authorization must be handled by the
        appropriate entry layer.
      </p>

      <div class="context-binding-flow-chips">
        <span>HTTP / Express</span>
        <span>GraphQL</span>
        <span>Lambda</span>
        <span>Worker / Job</span>
        <span>Manual / Script</span>
      </div>

      <p>
        These are example entry environments; a framework-specific
        adapter must be installed and configured where required.
      </p>
    </div>

    <div class="context-binding-flow-arrow" aria-hidden="true">
      <span></span>
    </div>

    <!-- Ambient execution state -->
    <div
      class="context-binding-flow-stage context-binding-flow-stage-context"
    >
      <div class="context-binding-flow-head">
        <span class="context-binding-flow-eyebrow">
          Ambient State
        </span>

        <h3>
          AmbitenContext carries execution-scoped state
        </h3>
      </div>

      <div class="context-binding-flow-grid">
        <div class="context-binding-flow-token">tenantId</div>
        <div class="context-binding-flow-token">dbName</div>
        <div class="context-binding-flow-token">collectionName</div>
        <div class="context-binding-flow-token">session</div>
        <div class="context-binding-flow-token">requestId</div>
        <div class="context-binding-flow-token">logger / metadata</div>
      </div>
    </div>

    <div class="context-binding-flow-arrow" aria-hidden="true">
      <span></span>
    </div>

    <!-- Operation-specific binding -->
    <div
      class="context-binding-flow-stage context-binding-flow-stage-model"
    >
      <div class="context-binding-flow-head">
        <span class="context-binding-flow-eyebrow">
          Effective Operation Context
        </span>

        <h3>
          Supported operation inputs become effective ModelContext
        </h3>
      </div>

      <p>
        <code>AmbitenModel</code> resolves an effective
        <code>ModelContext</code> from permitted operation inputs,
        active <code>AmbitenContext</code>, and model defaults.
        Direct <code>AmbitenClient</code> workflows may instead
        use their supported explicit, ambient, or scoped binding APIs.
      </p>

      <div class="context-binding-flow-grid">
        <div class="context-binding-flow-token">AmbitenModel</div>
        <div class="context-binding-flow-token">ModelContext</div>
        <div class="context-binding-flow-token">AmbitenClient</div>
      </div>

      <pre><code>await UserModel.find({})</code></pre>

      <p>
        Explicit <code>populateOne()</code> and
        <code>populateMany()</code> requests also use the relevant
        effective context; relationship declarations do not
        populate documents automatically.
      </p>
    </div>

    <div class="context-binding-flow-arrow" aria-hidden="true">
      <span></span>
    </div>

    <!-- Runtime boundary enforcement -->
    <div
      class="context-binding-flow-stage context-binding-flow-stage-boundary"
    >
      <div class="context-binding-flow-head">
        <span class="context-binding-flow-eyebrow">
          Boundary Enforcement
        </span>

        <h3>
          Runtime checks protect the permitted tenant and namespace
        </h3>
      </div>

      <p>
        Context precedence is not authorization. Tenant identity,
        database and collection overrides, and relationship scope
        remain subject to runtime isolation and applicable access
        rules. Cross-tenant relationship resolution, where supported,
        requires explicit authorization and must preserve the
        caller's surrounding execution context.
      </p>
    </div>

    <div class="context-binding-flow-arrow" aria-hidden="true">
      <span></span>
    </div>

    <!-- Infrastructure resolution -->
    <div
      class="context-binding-flow-stage context-binding-flow-stage-client"
    >
      <div class="context-binding-flow-head">
        <span class="context-binding-flow-eyebrow">
          Runtime Resolution
        </span>

        <h3>
          Permitted operation scope resolves persistence resources
        </h3>
      </div>

      <p>
        Providers and <code>MultiTenantManager</code> resolve
        the permitted database, collection, MongoDB client,
        tenant resources, and applicable transaction session.
        <code>AmbitenClient</code> provides the database-facing
        execution path without owning request tenant discovery.
      </p>
    </div>

    <div class="context-binding-flow-arrow" aria-hidden="true">
      <span></span>
    </div>

    <!-- Persistence -->
    <div
      class="context-binding-flow-stage context-binding-flow-stage-db"
    >
      <div class="context-binding-flow-head">
        <span class="context-binding-flow-eyebrow">
          Persistence
        </span>

        <h3>
          MongoDB executes in the resolved, permitted operation scope
        </h3>
      </div>

      <p>
        The operation reaches MongoDB using the resolved client,
        database, collection, options, and compatible transaction
        session. Unsupported access fails rather than silently
        switching tenants or persistence targets.
      </p>
    </div>

  </div>
</template>
