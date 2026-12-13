<template>
  <div class="crud-flow crud-flow-delete">
    <!-- Operation input -->
    <div class="crud-flow-step crud-flow-step-input">
      <span class="crud-flow-eyebrow">Input</span>
      <strong>Delete filter and lifecycle controls enter the model boundary</strong>
    </div>

    <div class="crud-flow-arrow" aria-hidden="true">→</div>

    <!-- Effective context -->
    <div class="crud-flow-step crud-flow-step-context">
      <span class="crud-flow-eyebrow">Effective Context</span>
      <strong>Supported inputs, ambient state, and model defaults resolve</strong>
    </div>

    <div class="crud-flow-arrow" aria-hidden="true">→</div>

    <!-- Preparation and middleware -->
    <div class="crud-flow-step crud-flow-step-pre">
      <span class="crud-flow-eyebrow">Lifecycle Preparation</span>
      <strong>Configured pre-hooks can inspect or prepare deletion behavior</strong>
    </div>

    <div class="crud-flow-arrow" aria-hidden="true">→</div>

    <!-- Scope enforcement -->
    <div class="crud-flow-step crud-flow-step-guard">
      <span class="crud-flow-eyebrow">Boundary Enforcement</span>
      <strong>Applicable tenant, namespace, and delete-policy rules constrain the final operation</strong>
    </div>

    <div class="crud-flow-arrow" aria-hidden="true">→</div>

    <!-- Infrastructure resolution -->
    <div class="crud-flow-step crud-flow-step-provider">
      <span class="crud-flow-eyebrow">Runtime Resolution</span>
      <strong>Model and provider resolve the permitted collection, client, and session</strong>
    </div>

    <div class="crud-flow-arrow" aria-hidden="true">→</div>

    <!-- Persisted lifecycle effect -->
    <div class="crud-flow-step crud-flow-step-db">
      <span class="crud-flow-eyebrow">Execution</span>
      <strong>MongoDB applies the configured soft-delete or permanent-delete path</strong>
    </div>

    <div class="crud-flow-arrow" aria-hidden="true">→</div>

    <!-- Post operation -->
    <div class="crud-flow-step crud-flow-step-post">
      <span class="crud-flow-eyebrow">Post-Operation</span>
      <strong>Supported hooks and instrumentation observe the outcome</strong>
    </div>

    <div class="crud-flow-arrow" aria-hidden="true">→</div>

    <!-- Method-specific result -->
    <div class="crud-flow-step crud-flow-step-result">
      <span class="crud-flow-eyebrow">Output</span>
      <strong>Write result or method-specific document result returns</strong>
    </div>

    <p class="crud-flow-note">
      Conceptual delete-operation path. Strict-isolation checks apply where
      configured; rejected operations must not perform unauthorized writes.
      Restore operations follow a related lifecycle with a different write effect.
      The exact hooks and result shape depend on the method and configuration.
    </p>
  </div>
</template>
