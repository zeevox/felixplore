<script lang="ts">
  import Search from "@lucide/svelte/icons/search";
  import { enhance } from "$app/forms";
  import { goto } from "$app/navigation";
  import { ARTICLES_PER_PAGE } from "$lib/config";
  import ArticleCard from "$lib/components/ArticleCard.svelte";
  import Masthead from "$lib/components/Masthead.svelte";
  import LoaderCircle from "@lucide/svelte/icons/loader-circle";
  import ServerCrash from "@lucide/svelte/icons/server-crash";
  import AlertTriangle from "@lucide/svelte/icons/alert-triangle";
  import { page } from "$app/state";
  import type { Article } from "$lib/types/article";

  // data can be undefined if load fails very early before returning its structure
  let { data } = $props<{
    articles?: Promise<Article[]>;
    searchQuery?: string;
    currentPage?: number;
    sortOrder?: string; // Should match SortOrder enum values from server
    startYear?: string;
    endYear?: string;
  }>();

  const pageError = $derived(page.error);

  let currentSearchQuery = $state(data?.searchQuery ?? page.url.searchParams.get("query") ?? "");
  let currentPage = $state(data?.currentPage ?? parseInt(page.url.searchParams.get("page") || "1"));
  let serverSortOrder = $state(data?.sortOrder ?? page.url.searchParams.get("sort") ?? "rrf");
  let currentStartYear = $state(data?.startYear ?? page.url.searchParams.get("startYear") ?? "");
  let currentEndYear = $state(data?.endYear ?? page.url.searchParams.get("endYear") ?? "");

  const MIN_YEAR = 1949;
  const MAX_YEAR = 2025;

  const availableYears = $derived(
    Array.from({ length: MAX_YEAR - MIN_YEAR + 1 }, (_, i) => (MIN_YEAR + i).toString()),
  );
  const startYearOptions = $derived(["", ...availableYears]); // Empty string for "Any Year"
  const endYearOptions = $derived(["", ...availableYears]); // Empty string for "Any Year"

  const sortOptions = [
    { value: "rrf", label: "All results" },
    { value: "keyword", label: "Exact match" },
    { value: "vector", label: "Same concept" },
  ];

  function handleNextPage() {
    const newPage = currentPage + 1;
    const params = new URLSearchParams(window.location.search);
    params.set("page", newPage.toString());
    goto(`/search?${params.toString()}`, { keepFocus: true });
  }

  function handleFilterChange() {
    const params = new URLSearchParams(window.location.search);

    params.set("sort", serverSortOrder);
    if (currentStartYear) params.set("startYear", currentStartYear);
    else params.delete("startYear");
    if (currentEndYear) params.set("endYear", currentEndYear);
    else params.delete("endYear");

    params.set("page", "1");
    goto(`/search?${params.toString()}`, { keepFocus: true });
  }
</script>

<svelte:head>
  <title>Search: {pageError ? "Error" : currentSearchQuery || "Archive"}</title>
  {#if currentSearchQuery && !pageError}
    <meta
      name="description"
      content={`Search results for ${currentSearchQuery} in the Felixplore archive.`}
    />
  {/if}
</svelte:head>

<Masthead>
  <form method="POST" use:enhance class="flex flex-1">
    <input type="hidden" name="sortOrder" value={serverSortOrder} />
    <input type="hidden" name="startYear" value={currentStartYear} />
    <input type="hidden" name="endYear" value={currentEndYear} />
    <label for="query" class="sr-only">Search the archive</label>
    <input
      id="query"
      type="search"
      name="searchQuery"
      bind:value={currentSearchQuery}
      class="field flex-1"
      placeholder="Search the archive…"
    />
    <button type="submit" class="btn-ink">Search</button>
  </form>
</Masthead>

<main class="mx-auto max-w-6xl px-4 py-6 md:px-8">
  {#if pageError}
    <div class="border-error-500 text-error-700-300 border p-8 text-center">
      <ServerCrash size={48} class="mx-auto mb-6 opacity-75" />
      <p class="mb-2 text-xl font-bold">
        {#if page.status === 503}
          Search Service Error
        {:else if page.status >= 500}
          Server Error
        {:else if page.status >= 400}
          Input Error
        {:else}
          Error
        {/if}
        ({page.status})
      </p>
      <p class="text-sm">{pageError.message}</p>
      <a href="/" class="btn-ink mt-6 inline-block">Go to Homepage</a>
    </div>
  {:else if data?.searchQuery || currentSearchQuery}
    <div
      class="meta border-surface-950-50 flex flex-wrap items-center gap-x-6 gap-y-2 border-b pb-3"
    >
      <select
        id="sort-order-select"
        bind:value={serverSortOrder}
        onchange={handleFilterChange}
        class="field py-1 pr-8"
        aria-label="Sort order"
      >
        {#each sortOptions as option (option.value)}
          <option value={option.value}>{option.label}</option>
        {/each}
      </select>
      <label class="flex items-center gap-2">
        From
        <select
          bind:value={currentStartYear}
          onchange={handleFilterChange}
          class="field py-1 pr-8"
          aria-label="Start year for search filter"
        >
          <option value="">All time</option>
          {#each startYearOptions as year (year)}
            {#if year}
              <option value={year}>{year}</option>
            {/if}
          {/each}
        </select>
      </label>
      <label class="flex items-center gap-2">
        to
        <select
          bind:value={currentEndYear}
          onchange={handleFilterChange}
          class="field py-1 pr-8"
          aria-label="End year for search filter"
        >
          <option value="">All time</option>
          {#each endYearOptions as year (year)}
            {#if year}
              <option value={year}>{year}</option>
            {/if}
          {/each}
        </select>
      </label>
      <a
        href={"/trends?query=" + encodeURIComponent(currentSearchQuery)}
        class="ml-auto font-bold underline"
      >
        Trend over time →
      </a>
    </div>

    {#await data.articles}
      <div class="meta flex flex-col items-center pt-16">
        <LoaderCircle size={40} class="mb-4 animate-spin" />
        <p class="text-lg">Loading articles…</p>
      </div>
    {:then articles}
      {#if articles && articles.length > 0}
        <ol class="divide-surface-400-600 max-w-3xl divide-y">
          {#each articles as article (article.id)}
            <li><ArticleCard {article} /></li>
          {/each}
        </ol>

        {#if articles.length === ARTICLES_PER_PAGE}
          <div class="flex justify-center pt-8">
            <button type="button" class="btn-ink" onclick={handleNextPage}>Next page</button>
          </div>
        {/if}
      {:else}
        <div class="flex flex-col items-center pt-12 text-center">
          <Search size={40} class="meta mb-6" />
          <p class="mb-2 text-xl">
            No articles found for "{currentSearchQuery}"
            {#if currentStartYear || currentEndYear}
              <span class="meta block text-base">
                (between {currentStartYear || "start"} and {currentEndYear || "end"})
              </span>
            {/if}
          </p>
          {#if currentPage > 1}
            <p class="meta mb-4">You are on page {currentPage}.</p>
          {/if}
          <p class="meta">
            Try refining your search, check for typos, or adjust the filters above.
          </p>
        </div>
      {/if}
    {:catch error}
      <div class="border-error-500 text-error-700-300 mt-6 border p-8 text-center">
        <AlertTriangle size={48} class="mx-auto mb-6 opacity-75" />
        <p class="mb-2 text-xl font-bold">Error Loading Articles</p>
        <p class="text-sm">
          {error.body?.message ||
            error.message ||
            "An unexpected error occurred while fetching articles."}
        </p>
        <button class="btn-ink mt-6" onclick={() => window.location.reload()}>Try again</button>
      </div>
    {/await}
  {:else}
    <div class="meta flex flex-col items-center pt-16 text-center">
      <Search size={56} class="mb-4" />
      <p class="text-lg">Enter a term to search the Felix archive.</p>
    </div>
  {/if}
</main>
