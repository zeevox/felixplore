<script lang="ts">
  import type { Snippet } from "svelte";

  let { children }: { children?: Snippet } = $props();
</script>

<header class="bg-surface-50-950 z-10 md:sticky md:top-0">
  <div
    class="mx-auto flex max-w-6xl flex-col gap-3 px-4 pt-4 pb-3 md:flex-row md:items-center md:gap-8 md:px-8"
  >
    <a href="/" class="nameplate text-3xl">Felixplore</a>
    {@render children?.()}
  </div>
  <div class="mx-auto max-w-6xl px-4 md:px-8"><div class="rule-heavy"></div></div>
</header>
