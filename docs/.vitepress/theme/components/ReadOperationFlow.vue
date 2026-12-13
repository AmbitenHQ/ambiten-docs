
<template>
  <div class="crud-flow crud-flow-read">
    <!-- Query input -->
    <div class="crud-flow-step crud-flow-step-input">
      <span class="crud-flow-eyebrow">Input</span>
      <strong>
        Read filter and supported query options enter the model boundary
      </strong>
    </div>

    <div class="crud-flow-arrow" aria-hidden="true">→</div>

    <!-- Effective context -->
    <div class="crud-flow-step crud-flow-step-context">
      <span class="crud-flow-eyebrow">Effective Context</span>
      <strong>
        Permitted inputs, ambient state, and model defaults resolve
      </strong>
    </div>

    <div class="crud-flow-arrow" aria-hidden="true">→</div>

    <!-- Query preparation -->
    <div class="crud-flow-step crud-flow-step-pre">
      <span class="crud-flow-eyebrow">Query Preparation</span>
      <strong>
        Configured pre-hooks and soft-delete rules shape the query
      </strong>
    </div>

    <div class="crud-flow-arrow" aria-hidden="true">→</div>

    <!-- Scope enforcement -->
    <div class="crud-flow-step crud-flow-step-guard">
      <span class="crud-flow-eyebrow">Boundary Enforcement</span>
      <strong>
        Applicable tenant, namespace, and read constraints protect the final query
      </strong>
    </div>

    <div class="crud-flow-arrow" aria-hidden="true">→</div>

    <!-- Infrastructure resolution -->
    <div class="crud-flow-step crud-flow-step-provider">
      <span class="crud-flow-eyebrow">Runtime Resolution</span>
      <strong>
        Model and provider resolve the permitted collection, client, and session
      </strong>
    </div>

    <div class="crud-flow-arrow" aria-hidden="true">→</div>

    <!-- MongoDB execution -->
    <div class="crud-flow-step crud-flow-step-db">
      <span class="crud-flow-eyebrow">Execution</span>
      <strong>
        MongoDB retrieves documents within the resolved operation scope
      </strong>
    </div>

    <div class="crud-flow-arrow" aria-hidden="true">→</div>

    <!-- Post-operation -->
    <div class="crud-flow-step crud-flow-step-post">
      <span class="crud-flow-eyebrow">Post-Operation</span>
      <strong>
        Supported hooks and instrumentation observe or process results
      </strong>
    </div>

    <div class="crud-flow-arrow" aria-hidden="true">→</div>

    <!-- Method-specific output -->
    <div class="crud-flow-step crud-flow-step-result">
      <span class="crud-flow-eyebrow">Output</span>
      <strong>
        Method-specific query results return to the caller
      </strong>
    </div>

    <p class="crud-flow-note">
      Conceptual read path. Strict-isolation enforcement applies
      where configured and supported. Soft-delete visibility
      depends on model lifecycle policy. Explicit relationship
      population is a separate, authorized resolution step,
      not an automatic part of every find() or findOne() call.
    </p>
  </div>
</template>
