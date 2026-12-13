<template>
  <div class="crud-flow crud-flow-create">

    <!-- Document input -->
    <div class="crud-flow-step crud-flow-step-input">
      <span class="crud-flow-eyebrow">Input</span>
      <strong>
        Document payload enters the model boundary
      </strong>
    </div>

    <div class="crud-flow-arrow" aria-hidden="true">→</div>

    <!-- Effective operation context -->
    <div class="crud-flow-step crud-flow-step-context">
      <span class="crud-flow-eyebrow">Effective Context</span>
      <strong>
        Supported inputs, ambient state, and model defaults resolve
      </strong>
    </div>

    <div class="crud-flow-arrow" aria-hidden="true">→</div>

    <!-- Document preparation -->
    <div class="crud-flow-step crud-flow-step-pre">
      <span class="crud-flow-eyebrow">Schema / Pre Hooks</span>
      <strong>
        Configured defaults, normalization, and pre-hooks prepare the write
      </strong>
    </div>

    <div class="crud-flow-arrow" aria-hidden="true">→</div>

    <!-- Document checks -->
    <div class="crud-flow-step crud-flow-step-validate">
      <span class="crud-flow-eyebrow">Validation</span>
      <strong>
        Applicable schema rules and final document constraints are checked
      </strong>
    </div>

    <div class="crud-flow-arrow" aria-hidden="true">→</div>

    <!-- Runtime isolation -->
    <div class="crud-flow-step crud-flow-step-guard">
      <span class="crud-flow-eyebrow">Boundary Enforcement</span>
      <strong>
        Tenant, namespace, identity, and reference rules constrain the final write
      </strong>
    </div>

    <div class="crud-flow-arrow" aria-hidden="true">→</div>

    <!-- Persistence resources -->
    <div class="crud-flow-step crud-flow-step-provider">
      <span class="crud-flow-eyebrow">Runtime Resolution</span>
      <strong>
        Model and provider resolve the permitted collection, client, and session
      </strong>
    </div>

    <div class="crud-flow-arrow" aria-hidden="true">→</div>

    <!-- MongoDB insert -->
    <div class="crud-flow-step crud-flow-step-db">
      <span class="crud-flow-eyebrow">Persistence</span>
      <strong>
        MongoDB inserts the document within the resolved operation scope
      </strong>
    </div>

    <div class="crud-flow-arrow" aria-hidden="true">→</div>

    <!-- Post-operation processing -->
    <div class="crud-flow-step crud-flow-step-post">
      <span class="crud-flow-eyebrow">Post-Operation</span>
      <strong>
        Supported post-hooks and instrumentation observe the outcome
      </strong>
    </div>

    <div class="crud-flow-arrow" aria-hidden="true">→</div>

    <!-- Method-specific result -->
    <div class="crud-flow-step crud-flow-step-result">
      <span class="crud-flow-eyebrow">Output</span>
      <strong>
        Method-specific persisted result returns to the caller
      </strong>
    </div>

    <p class="crud-flow-note">
      Conceptual create lifecycle. Actual schema-validation and pre-hook
      ordering depends on the implementation. In configured strict-isolation
      mode, the final document and persistence scope must pass applicable
      checks before the insert. Bulk insertion may use a distinct lifecycle.
    </p>

  </div>
</template>
