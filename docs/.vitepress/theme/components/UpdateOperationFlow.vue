<template>
  <div class="crud-flow crud-flow-update">
    <!-- Operation input -->
    <div class="crud-flow-step crud-flow-step-input">
      <span class="crud-flow-eyebrow">Input</span>
      <strong>Selection filter and mutation enter the model boundary</strong>
    </div>

    <div class="crud-flow-arrow" aria-hidden="true">→</div>

    <!-- Context resolution -->
    <div class="crud-flow-step crud-flow-step-context">
      <span class="crud-flow-eyebrow">Effective Context</span>
      <strong>Permitted inputs, ambient state, and model defaults resolve</strong>
    </div>

    <div class="crud-flow-arrow" aria-hidden="true">→</div>

    <!-- Middleware and preparation -->
    <div class="crud-flow-step crud-flow-step-pre">
      <span class="crud-flow-eyebrow">Mutation Preparation</span>
      <strong>Configured pre-hooks can inspect or shape the filter and update</strong>
    </div>

    <div class="crud-flow-arrow" aria-hidden="true">→</div>

    <!-- Isolation and mutation boundaries -->
    <div class="crud-flow-step crud-flow-step-guard">
      <span class="crud-flow-eyebrow">Boundary Enforcement</span>
      <strong>Applicable tenant, namespace, and mutation rules constrain the final write</strong>
    </div>

    <div class="crud-flow-arrow" aria-hidden="true">→</div>

    <!-- Provider and target resolution -->
    <div class="crud-flow-step crud-flow-step-provider">
      <span class="crud-flow-eyebrow">Runtime Resolution</span>
      <strong>Model and provider resolve the permitted collection, client, and session</strong>
    </div>

    <div class="crud-flow-arrow" aria-hidden="true">→</div>

    <!-- MongoDB write -->
    <div class="crud-flow-step crud-flow-step-db">
      <span class="crud-flow-eyebrow">Execution</span>
      <strong>MongoDB performs the permitted update or upsert</strong>
    </div>

    <div class="crud-flow-arrow" aria-hidden="true">→</div>

    <!-- Result processing -->
    <div class="crud-flow-step crud-flow-step-post">
      <span class="crud-flow-eyebrow">Post-Operation</span>
      <strong>Supported hooks and instrumentation process outcomes</strong>
    </div>

    <div class="crud-flow-arrow" aria-hidden="true">→</div>

    <!-- Method-specific output -->
    <div class="crud-flow-step crud-flow-step-result">
      <span class="crud-flow-eyebrow">Output</span>
      <strong>Write result or method-specific document result returns</strong>
    </div>

    <p class="crud-flow-note">
      Conceptual operation path. In configured strict-isolation mode, rejected writes must not reach
      MongoDB. Validation and enforcement may involve additional internal
      stages. An upsert also has a conditional insert path.
    </p>
  </div>
</template>
