<script lang="ts">
  import "../app.css";
  import regular from "@ksilvennoinen/urw-classicsans/files/URWClassicSans-Regular.ttf?url";
  import bold from "@ksilvennoinen/urw-classicsans/files/URWClassicSans-Bold.ttf?url";

  let { children } = $props();
</script>

<svelte:head>
  <link rel="preload" href={regular} as="font" type="font/ttf" crossorigin="anonymous" />
  <link rel="preload" href={bold} as="font" type="font/ttf" crossorigin="anonymous" />
</svelte:head>

{@render children()}
