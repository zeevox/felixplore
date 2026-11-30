<script lang="ts">
  import ArticleCard from "$lib/components/ArticleCard.svelte";
  import ArticleDisplay from "$lib/components/ArticleDisplay.svelte";
  import Masthead from "$lib/components/Masthead.svelte";
  import type { PageData } from "./$types";

  let { data }: { data: PageData } = $props();
</script>

<Masthead>
  <form action="/search" method="GET" role="search" class="flex flex-1">
    <label for="query" class="sr-only">Search the archive</label>
    <input
      id="query"
      type="search"
      name="query"
      class="field flex-1"
      placeholder="Search the archive…"
    />
    <button type="submit" class="btn-ink">Search</button>
  </form>
</Masthead>

<div class="mx-auto flex max-w-6xl flex-col gap-12 px-4 py-8 md:px-8 lg:flex-row lg:gap-0">
  <main class="lg:w-2/3 lg:pr-10">
    {#if data.article}
      <ArticleDisplay article={data.article} />
    {:else}
      <p class="text-error-500 text-xl">Article could not be loaded.</p>
    {/if}
  </main>

  {#if data.recommendedArticles && data.recommendedArticles.length > 0}
    <aside class="border-surface-950-50 lg:w-1/3 lg:border-l lg:pl-10">
      <h2 class="kicker border-surface-950-50 border-b pb-2">More like this</h2>
      <ol class="divide-surface-400-600 divide-y">
        {#each data.recommendedArticles as recommendedArticle (recommendedArticle.id)}
          <li><ArticleCard article={recommendedArticle} /></li>
        {/each}
      </ol>
    </aside>
  {/if}
</div>
