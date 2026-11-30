<script lang="ts">
  import "../app.css";
  import regular from "@ksilvennoinen/urw-classicsans/files/URWClassicSans-Regular.woff2?url";
  import bold from "@ksilvennoinen/urw-classicsans/files/URWClassicSans-Bold.woff2?url";

  let { children } = $props();
</script>

<svelte:head>
  <link rel="preload" href={regular} as="font" type="font/woff2" crossorigin="anonymous" />
  <link rel="preload" href={bold} as="font" type="font/woff2" crossorigin="anonymous" />
</svelte:head>

{@render children()}

<footer class="meta mx-auto max-w-6xl px-4 py-8 text-xs md:px-8">
  Set in URW Classic Sans, used under the
  <a class="underline" href="/licences/AFPL.txt">Aladdin Free Public License</a>.
</footer>
