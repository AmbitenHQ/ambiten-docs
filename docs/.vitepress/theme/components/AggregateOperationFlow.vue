<template>
  <div class="crud-flow crud-flow-aggregate">
    <!-- Pipeline input -->
    <div class="crud-flow-step crud-flow-step-input">
      <span class="crud-flow-eyebrow">Input</span>
      <strong>Aggregation pipeline enters the model boundary</strong>
    </div>

    <div class="crud-flow-arrow" aria-hidden="true">→</div>

    <!-- Effective model context -->
    <div class="crud-flow-step crud-flow-step-context">
      <span class="crud-flow-eyebrow">Effective Context</span>
      <strong>Supported inputs, ambient state, and model defaults resolve</strong>
    </div>

    <div class="crud-flow-arrow" aria-hidden="true">→</div>

    <!-- Aggregate middleware -->
    <div class="crud-flow-step crud-flow-step-pre">
      <span class="crud-flow-eyebrow">Pre Hooks</span>
      <strong>Configured middleware may inspect or prepare the pipeline</strong>
    </div>

    <div class="crud-flow-arrow" aria-hidden="true">→</div>

    <!-- Applicable runtime isolation -->
    <div class="crud-flow-step crud-flow-step-guard">
      <span class="crud-flow-eyebrow">Namespace Boundary</span>
      <strong>Applicable isolation rules constrain the executed pipeline and target</strong>
    </div>

    <div class="crud-flow-arrow" aria-hidden="true">→</div>

    <!-- Infrastructure -->
    <div class="crud-flow-step crud-flow-step-provider">
      <span class="crud-flow-eyebrow">Runtime Resolution</span>
      <strong>Model collection and provider resolve permitted MongoDB resources</strong>
    </div>

    <div class="crud-flow-arrow" aria-hidden="true">→</div>

    <!-- Database execution -->
    <div class="crud-flow-step crud-flow-step-db">
      <span class="crud-flow-eyebrow">Execution</span>
      <strong>MongoDB executes the pipeline in the resolved operation scope</strong>
    </div>

    <div class="crud-flow-arrow" aria-hidden="true">→</div>

    <!-- Operation-dependent result handling -->
    <div class="crud-flow-step crud-flow-step-post">
      <span class="crud-flow-eyebrow">Result Processing</span>
      <strong>Supported post-hooks and instrumentation observe operation outcomes</strong>
    </div>

    <div class="crud-flow-arrow" aria-hidden="true">→</div>

    <!-- Output strategy -->
    <div class="crud-flow-step crud-flow-step-result">
      <span class="crud-flow-eyebrow">Output Strategy</span>
      <strong>Materialized results, a stream, or scoped cached data return as supported</strong>
    </div>

    <p class="crud-flow-note">
      Conceptual execution path for a cache miss. A permitted cache hit can
      return earlier; streams use their own incremental consumption lifecycle.
    </p>
  </div>
</template>
